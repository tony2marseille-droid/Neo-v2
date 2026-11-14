# Architecture technique de Néo

> Source de vérité condensée. Détails d'exploitation : `docs/SECURITE.md`,
> `docs/SKILLS.md`, `docs/DEPLOIEMENT.md`.

## 1. Vue d'ensemble

- **Serveur Rust** `localai-server` (axum) sur `:8320` — API REST + SSE,
  frontend servi depuis `dist/` (`index.html` en no-store). Mesure du
  11/11/2026 sur `/api/health` : 9,3 Mo de RAM, 0,11 ms médian, 9 733 req/s
  sur 8 connexions, exécutable de 12,4 Mo.
- **Pont Python** (`pybridge.rs` + `worker.rs`) : interpréteur du venv
  `<racine>\.venv` (ex. `E:\ia\.venv`). Un **worker résident**
  (`backend/worker.py`, lancé au premier appel, relancé s'il tombe) exécute
  les appels courts : lectures d'état, table des agents, routage
  (`py_json_chaud`, délai 25 s) et outils dont le délai est ≤ 30 s. Repli
  automatique sur le pont classique : un sous-processus `python -c` par appel
  (cwd racine, `kill_on_drop`, arbre de processus tué au délai ; 300 s par
  défaut). Un outil à effet de bord déjà envoyé au worker n'est jamais rejoué
  par le pont (pas de double exécution).
- **Services Python permanents**, lancés et surveillés par `localai-watch`
  (`config/services.json`) : rerank `:8322` (`rerank_server.py`), API vidéo
  et fichiers `:8321` (`serve_video.py`), toolshim `:8330`.
- **Ollama** `:11434` (`OLLAMA_URL` ; le gabarit `services.exemple.json` fait
  passer le serveur par le toolshim `:8330`) — `OLLAMA_MODELS` ;
  `OLLAMA_FLASH_ATTENTION=1` et `OLLAMA_KV_CACHE_TYPE=q8_0` sont des réglages
  d'environnement recommandés (`docs/DEPLOIEMENT.md`). Modèle de Néo :
  **Gemma 4 12B** (`gemma4:12b`, num_ctx 16 384) pour la conversation (sinon
  `qwen3:14b`, puis `qwen3:8b`), la vision (sinon `qwen2.5vl:7b`) et les agents
  outillés autres que `dev` (réglage `agents_modele_conversation`).
  `default_model` (réglage, sinon `LOCALAI_MODEL`, défaut
  `localai-prog-latest`) sert à l'agent `dev` et de repli quand un modèle
  refuse les outils. RAG : `nomic-embed-text` à l'origine, réindexation
  vers `qwen3-embedding:4b` (réglage `modele_plongement`).
- **Frontend** React 19 + Vite (thème Matrix : pluie canvas, anneau 3D de
  dossiers, HUD live) → `dist/` servi par le Rust.

## 2. Crates Rust

| Crate | Rôle |
|---|---|
| `localai-core` | config (LOCALAI_ROOT, `neo.toml`), SQLite WAL (db.rs : conversations, messages, memories, documents, tool_traces…), client Ollama, fournisseurs cloud, secrets chiffrés |
| `localai-server` | **le serveur** : routes (health, logs, auth, chat, feedback, onboarding, connecteurs, outil, conversations, models, system, settings, public_apis, memory, tts, documents+RAG, benchmark, voice, video, sd, studio, style_collab, extras, security, comms, fournisseurs, conseil, veille, finetune, openai, mcp), tools.rs (14 tours max, précheck sandbox, délais par outil), pybridge.rs, worker.rs, telegram.rs |
| `localai-pipeline` | CLI cycles : status / bench / promote |
| `localai-watch` | superviseur SYSTEM : lance et relance les services de `config/services.json` (Ollama, toolshim, rerank, vidéo, serveur…), disque < 30 Go, SMART, GPU > 85 °C, alertes |
| `neo-silencieux` | lanceur sans fenêtre console pour les tâches planifiées |

## 3. Boucle chat (`routes/chat.rs`)

`chat.rs` (≈950 lignes) ne garde que le routeur et l'orchestration ; les
responsabilités annexes vivent dans des sous-modules :

| Fichier | Rôle |
|---|---|
| `routes/chat/prompt.rs` | estimation de tokens, format des messages Ollama, `NUM_CTX`, troncature des sorties d'outils |
| `routes/chat/images.rs` | extraction et vérification des chemins d'images (garde-fou anti-hallucination) |
| `routes/chat/stream.rs` | réponses locales et cloud en SSE, bascule quota → local |
| `routes/chat/vision.rs` | sanitisation base64, limite de corps, modèles et prompt vision, enregistrement des images jointes, `/api/vision/faces` |
| `routes/chat/persona.rs` | identité de Néo, choix du modèle de conversation, réflexion, intention transmise à l'agent, suite d'une image |

1. Persistance conversation + historique (40 derniers).
2. **Routage** : agent explicite, sinon `route_agent` (Python) décide, seul — voir
   « Architecture des agents » ci-dessous.
3. Images jointes : base64 nettoyé (préfixe data URL retiré) et envoyé au
   modèle vision (`gemma4:12b`, sinon `qwen2.5vl:7b`) ; quand des outils
   tournent, elles sont aussi enregistrées dans `input/` (format par octets
   magiques) et leurs chemins donnés à l'agent. Intention d'édition → agent
   image (`edit_image`).
4. Prompt système combiné : identité de Néo (fiche `config/neo_persona.md`, ou
   identité courte pour un agent outillé, avec date et heure) + consigne vision
   + fiches de connaissances pertinentes (2 au plus) + consigne de l'agent et
   intention reconnue + RAG (agent `docs` ou RAG demandé : `modele_plongement`
   + reformulations + cosinus + RRF + tri bge, 4 extraits) + mémoires
   utilisateur (20 dernières, tags techniques exclus) + chemins des images
   jointes.
5. Image : l'agent appelle `generate_image` avec la demande telle quelle ; la recherche de
   référence (`find_reference_image`) est réservée aux sujets réels nommés.
6. Boucle outils (14 tours max) : exécution via `tools::execute` (précontrôle
   Rust, worker ou pont), détection de refus, traces (`tool_traces` status
   ok/denied/compact, durée, tentatives, dépassement de délai), troncature
   4 000 car., compactage au-delà de 80 % de num_ctx. Un agent `bureau` ou
   `cad3d` qui répond sans appeler d'outil est relancé une fois.
7. Fin : garde-fou des chemins d'images (chemin mort remplacé, images produites
   ajoutées), fiche de connaissance en tâche de fond après une recherche web,
   persistance, événement `done`.

### Architecture des agents (revue du 11/11/2026)

Trois questions, trois endroits, sans doublon :

| Question | Où | Fichier |
|---|---|---|
| **Qui répond ?** | le routeur, seul | `backend/core/router.py` (`route_agent`) |
| **Avec quelle consigne et quels outils ?** | la table des agents | `backend/core/agents.py` + `backend/core/consignes/<id>.md` |
| **Que fait un outil ?** | le registre | `backend/tools/registry.py` (`execute_tool`) |

Le serveur Rust ne décide rien de tout cela : il relit la table à chaque message
(`tools.rs` : `agent_system`, `agent_tools`, `route_agent_full`), conduit la boucle d'outils et
ajoute l'identité de Néo. Il ne garde que deux corrections locales : la suite d'une image
(« plus sombre », `persona::suite_d_image`) et « écris-moi du code » sans fichier, que Néo
traite lui-même.

| Agent | Rôle | Choisi quand |
|---|---|---|
| `general` | Néo lui-même, sans outil ; sa consigne est le persona `config/neo_persona.md` | par défaut |
| `image` | images à créer, retoucher, montrer ; vidéo | verbe de création + sujet visuel, « Une photo de… », « montre-moi… » |
| `web` | actualité et faits récents, avec sources | « cherche sur le web… », marqueur d'actualité (résultat d'un match, cours, dernière version…) |
| `bureau` | fichiers Word, PDF, Excel | verbe de rédaction + format de fichier |
| `systeme` | météo, change, adresses, état du PC | mots-clés dédiés |
| `cad3d` | conception et impression 3D | vocabulaire 3D (STL, OpenSCAD, « imprimer en 3D »…) |
| `docs` | réponse depuis les documents indexés | « dans mes documents… » |
| `dev`, `depot` | code avec fichiers et terminal ; dépôt Git | action de développement ; opérations Git |

Ce que la revue a corrigé :
- **Consignes sorties du code** : chaque agent a son fichier `consignes/<id>.md`, lisible et
  modifiable sans toucher au Python (texte strictement identique à l'ancien, vérifié agent par
  agent). `agents.py` n'est plus qu'une table.
- **Contrôle de cohérence** (`agents.incoherences()`, test `test_agents.py`) : un agent ne cite
  que des outils qu'il possède, et ne possède que des outils qui existent. Il a trouvé l'agent
  `depot`, dont la consigne citait `code_edit` sans l'avoir.
- **Un seul routeur** : le serveur avait son propre repli 3D par sous-chaîne, qui contredisait
  le routeur (« mon imprimante ne marche plus », « un film en 3D » partaient en conception 3D).
  Supprimé. Côté routeur, « une tranche de pain perdu » n'est plus de la 3D.
- **Agent `web`** : la recherche web était logée dans l'agent image. Elle a son agent, et les
  questions d'actualité y vont d'elles-mêmes (avant, Néo répondait de mémoire).
- **Agent `bureau` enfin choisi** : il existait mais aucune règle n'y menait (« fais-moi un CV
  au format Word » partait à l'agent image).
- **L'intention reconnue est transmise à l'agent** (`persona::consigne_intention`) : le routeur
  savait que « Une photo d'un boulanger devant son four » était une image à créer, mais
  l'agent image l'ignorait et cherchait d'abord une photo existante.
- **Agent `bureau` : chemin de fichier** : le modèle inventait un chemin (`/home/user/…`),
  l'outil refusait, six appels de suite puis un fichier annoncé qui n'existait pas. Un chemin
  absent ou inutilisable mène maintenant à `workspace\documents` (`t_docs._chemin_document`).
- **Rendu des documents** (`backend/tools/t_docs.py`) : le premier PDF produit en production
  montrait des astérisques à la place du gras, le bloc d'adresse sur une seule ligne et un nom
  de fichier en guise de titre. Le convertisseur rend maintenant le gras, l'italique, les
  retours à la ligne forcés et les tableaux (PDF, Word), n'écrit plus le titre deux fois, et
  met de vrais nombres dans les cellules d'un tableur (« 2 400,50 € » devient 2400,5).
  Tests : `tests_unit/test_documents_rendu.py`.
- **Code mort retiré** : `router.wants_web`, opérations `agent_info` et `route` du worker (le
  serveur ne les appelait plus), ancienne consigne de `general` jamais envoyée.

## 4. Pipeline images (`t_image.py` + `sdgen.py`)

- **Studio** (`tool_generate_image`) : brief de direction artistique
  (`direction.brief` : demande corrigée, cadrage paysage/portrait/carré,
  éléments obligatoires, prompt anglais) → génération → vérification par la
  vision (`direction.verifier`). S'il manque un élément essentiel, seconde
  prise avec l'autre modèle (Z-Image ↔ FLUX schnell) ; la meilleure prend le
  nom principal. 1 à 3 variantes.
- **Sélection modèle** : Z-Image-Turbo d'abord (avec son encodeur Qwen3-4B),
  sinon FLUX schnell (Q8 si VRAM ≥ 14 Go, sinon Q4/Q5), kontext jamais par
  défaut (exige une référence), turbo ≤ 12 steps.
- **Sans référence** : base 16:9 1536×864 (portrait 864×1536, carré
  1152×1152), puis passe haute résolution 2560×1440 dans le même processus
  (sigmas imposés 0,30 → 0) pour schnell et Z-Image.
- **Avec référence (sujet réel)** : FLUX Kontext en **2 passes**
  (1 : « the same subject as in the reference… » ; 2 : « keep the subject
  exactly identical… ») — euler, cfg 1.0, guidance 3.5, base 1280×720.
- **Retouche** (`edit_image`) : FLUX.2-klein s'il est installé, sinon Kontext.
- **4K** : master 3840 px sur le grand côté ; agrandissement Lanczos +
  accentuation par défaut, mélange Real-ESRGAN / Lanczos si
  `LOCALAI_SD_AGRANDISSEMENT=esrgan`.
- **Préchauffage cache** : lecture séquentielle des modèles (~290 Mo/s) avant
  le lancement de sd-cli — les mmap à froid sur SSD QLC chutent à ~20 Mo/s.
- **Verrou GPU global** (msvcrt/fcntl) : une génération à la fois.
- **`_liberer_vram()`** : décharge les modèles Ollama avant SD/vision.

## 5. API jobs (tâches longues)

- `routes/outil.rs` : **jobs asynchrones** — `POST /api/outil/execute`
  `{"tool","args"}` → `{"job","outil","etat"}` ; `GET /api/outil/job/:id` (+ `?attendre=1`
  long-poll 880 s, refais un GET après). Jobs gardés en mémoire (200 au plus,
  les plus anciens finis purgés).
- L'outil passe par `tools::execute` : délai par outil (600 s pour image,
  vidéo, 3D, recherche approfondie, tests ; 30 s pour les lectures ; 120 s
  sinon), outils courts dans le worker résident, longs dans un sous-processus.

## 6. Base de données (SQLite WAL)

`conversations`, `messages`, `memories`, `documents`, `document_chunks`,
`document_chunks_fts`, `learned_knowledge`, `prompts`, `tool_traces`,
`telegram_sessions`, `app_settings`, `feedback`, `auto_evals`, `ameliorations`,
`provider_usage`, `fiches`.

### Mémoire : deux natures de lignes

La colonne `memories.tag` sépare deux usages qui étaient confondus :

| Tag | Injecté dans le prompt de chat ? | Usage |
|---|---|---|
| `user`, `fait`, `preference`, `projet` | **oui** (20 dernières) | Ce que l'utilisateur partage : préférences, faits, projets |
| `outil`, `agent`, `debug`, `trace` | **non** | Notes techniques (échecs d'implémentation, traces) |

Le filtre est appliqué à deux endroits qui doivent rester cohérents :
`routes/chat.rs` (lecture pour le prompt) et `routes/memory.rs` (API).
`POST /api/memory` normalise le tag, tronque à 500 caractères et refuse les
doublons exacts ; `GET /api/memory/stats` expose la répartition et lève
`alerte` quand la mémoire utilisateur est vide alors que des notes
techniques existent.

> **Pourquoi c'est structurant** : l'agent `dev` écrivait ses constats
> d'échec avec le tag `outil`, mais le chat lisait *toutes* les lignes.
> L'assistant présentait donc des erreurs d'outillage comme des faits sur
> l'utilisateur. Aucun agent n'a plus l'outil `memoire_ajouter` : la mémoire
> utilisateur s'écrit par `POST /api/memory` et par l'extraction de faits
> (`extract_facts.py`, `POST /api/memory/extract`).

## 7. Auto-amélioration

- **Feedback utilisateur** : `POST /api/feedback` (rating 1-5).
- **Auto-évaluations** : la table `auto_evals` est créée et lue (coach,
  `GET /api/feedback/stats`), mais aucun code de cette version n'y écrit : le
  juge automatique n'est pas branché.
- **Coach hebdomadaire** (`coach.py`, tâche planifiée dimanche 05:00 via
  `run_coach.bat`, ou `POST /api/selfimprove/coach`) : analyse signaux faibles
  7 jours → 1-5 règles (qwen3:14b, dédoublonnage) → `ameliorations`, listées
  par `GET /api/selfimprove/rules` (20 dernières actives). Le chat ne les
  injecte pas dans le prompt système.
- **Cycles fine-tune** : `racine/pipeline.py` (train LoRA unsloth sur Qwen3-8B,
  refusé si une fuite du holdout est signalée → merge GGUF q8_0 → deploy
  Ollama) → `localai-pipeline bench` (candidat contre modèle en place, juge
  `qwen3:14b`) → `localai-pipeline promote` (alias `localai-prog-latest` +
  `model_registry.json`).

## 8. Performance — principes

- Tout ce qui est chaud en Rust (HTTP, boucle, gardes), lourd en Python
  (worker résident pour les appels courts, sous-processus pour les longs),
  inférence en Ollama.
- Timeouts cohérents de bout en bout : client 900 s ≥ long-poll serveur
  880 s ; l'outil lui-même est borné par son délai (600 s au plus) — si le
  long-poll rend `fini: false`, refaire le GET.
- Préchauffage cache avant tout chargement SD ; réutilisation des modèles
  Ollama déjà chargés (traduction des prompts par un généraliste déjà chargé
  si possible).
- Verrou GPU : évite les OOM concurrents ; file d'attente implicite.

## 9. Premiere installation (onboarding)

- **Route `GET /api/onboarding`** (Rust) : renvoie la langue choisie, l'etat
  d'installation et, via le pont Python (`backend.core.hardware`), le
  materiel detecte et le plan de modeles adapte.
- **Paliers** : `T1` (< 10 Go VRAM ou sans GPU), `T2` (10 a < 22 Go), `T3` (>= 22 Go).
  Chaque palier definit un modele par role (agent_brain, coder, vision,
  teacher, student, embed) ; le premier modele installe gagne.
- **Assistant frontend** (`OnboardingWizard.tsx`) : langue -> detection
  materielle -> modeles recommandes (installation SSE via `/api/models/install`)
  -> fin. L'etat est persiste (`language`, `onboarded`).
- **Langue** : le reglage `language` est enregistre ; le serveur n'ajoute
  aujourd'hui aucune directive de langue au prompt systeme du chat
  (`routes/chat.rs`).

## 10. Passerelle OpenAI (`routes/openai.rs`)

Un module séparé expose le protocole OpenAI sans réutiliser le pipeline
`/api/chat` :

| Route | Traduction interne |
|---|---|
| `GET /v1/models` | `Ollama::tags()` → `{object: "list", data: [...]}` |
| `GET /v1/models/:id` | vérification d'existence, `404` sinon |
| `POST /v1/chat/completions` | corps OpenAI → corps Ollama `/api/chat` |
| `POST /v1/completions` | prompt texte → un seul message `user` |

**Choix assumés :**

- **Pas de RAG, pas d'outils, pas d'agents.** Un client OpenAI (Open WebUI,
  LibreChat, Cursor…) gère son propre contexte et attend une réponse de chat
  pure. Le pipeline complet reste sur `POST /api/chat`.
- **Streaming** : Ollama renvoie du NDJSON, le module le retraduit en SSE
  OpenAI (`data: {...}` puis `data: [DONE]`). Le premier delta porte
  `role: "assistant"`, les suivants seulement `content`.
- **Paramètres** : `max_tokens` et `max_completion_tokens` sont acceptés,
  `stop` peut être une chaîne ou un tableau, `temperature`/`top_p` sont
  bornés, `num_ctx` reste aligné sur le serveur (8192).
- **Authentification** : `/v1/*` est soumis au même middleware Bearer que
  `/api/*` ; les appels loopback passent toujours.
- **`/v1/completions`** répond en une fois même si `stream: true` (API
  legacy, conservée pour compatibilité).

## 11. Serveur MCP (`routes/mcp.rs`)

JSON-RPC 2.0 sur HTTP, sans session ni streaming :

| Méthode | Traitement |
|---|---|
| `initialize` | négociation de version (2025-06-18 / 2025-03-26 / 2024-11-05) |
| `tools/list` | `tools::specs_tous()` → pont Python `TOOL_DEFINITIONS` (76 outils) |
| `tools/call` | `tools::execute()` : précontrôle Rust, permissions, worker ou pont Python |
| `resources/list`, `prompts/list` | listes vides |
| notification (sans `id`) | `202 Accepted`, pas de corps |

La conversion Ollama → MCP est triviale : `{"type":"function","function":
{name, description, parameters}}` devient `{name, description, inputSchema}`.
`isError` est déduit des marqueurs de refus (`PERMISSION REFUSEE`,
`ACCES REFUSE`, `COMMANDE BLOQUEE`, `Erreur…`).

`/mcp` est protégé par le middleware Bearer et compté dans la limitation de
débit. **Limite assumée** : c'est un serveur, pas un client — Néo ne consomme
pas encore les outils d'un serveur MCP tiers.

## 12. Observabilité et limitation de débit

`src/metrics.rs` tient des compteurs atomiques globaux (`OnceLock`) :

| Compteur | Incrémenté par |
|---|---|
| `rag_requetes` / `rag_vides` / `rag_echecs` | `documents::rag_block_detaille` |
| `embed_echecs` | échec de `Ollama::embed` dans le RAG |
| `rerank_ok` / `rerank_repli` | `rag_boost::rerank` |
| `ollama_echecs` | échec de génération (chat, tools, boost) |
| `rate_limited` | middleware de débit |

`/api/health` garde `status: "ok"` (le watchdog ne teste que le HTTP) et
expose `degraded` + `metrics`. `degraded` devient vrai dès qu'un embedding,
un RAG ou une génération a échoué depuis le démarrage.

`src/rate_limit.rs` : fenêtre glissante de 60 s par IP, `Mutex<HashMap<...>>`,
purge opportuniste au-delà de 1024 IP. Seules les routes coûteuses sont comptées
(`/api/chat`, `/api/auth/login`, `/api/outil/execute`, `/v1/chat/completions`,
`/v1/completions`, `/mcp`). La limite vient de `rate_limit_par_minute`
(défaut 300, `0` = désactivé), lue au démarrage.

## 13. Tests

| Niveau | Commande | Portée |
|---|---|---|
| Unitaire Rust (111 tests) | `cargo test --release --workspace` | `chunk_text`, `cosine`, `pack/unpack`, RRF, `rate_limit`, `mcp`, échappement HTML, raisonnement, précontrôle sandbox, authentification, persona, superviseur |
| Intégration | `NEO_LIVE_TESTS=1 cargo test --release -p localai-server documents::` | `embed()` réel + `rag_block()` bout en bout |
| Python (455 tests) | `python -m pytest code/tests_unit` | agents, routeur, sécurité des outils, documents, studio image, vidéo… |
| Frontend | `npx tsc -b` / `npx oxlint` / `npx vitest run` (32 tests) | typage, lint, `src/lib/*.test.ts` |

La CI (`.github/workflows/ci.yml`) lance clippy et les tests Rust, le typage
et le lint du frontend, et seulement `compileall` pour le Python (ni pytest ni
vitest).

Les tests d'intégration sont **désactivés par défaut** pour que la CI et les
machines sans GPU restent vertes ; ils exigent Ollama et
`nomic-embed-text`. Le test `rag_block` pointe volontairement `rerank_url`
vers un port mort : il vérifie que le repli RRF conserve le document — la
panne exacte qui avait rendu le RAG muet en production.
