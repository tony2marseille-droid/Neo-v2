# Déploiement de Néo sur Windows

> Cible : Windows 10 (1809) ou 11, 64 bits ; GPU NVIDIA ≥ 8 Go conseillé,
> 32 Go RAM conseillés, SSD.

## 0. Installation par l'archive (installateur)

L'archive `Neo-<version>-windows-x64.zip` (assemblée par
`code/installateur/assembler.ps1`, publiée par `.github/workflows/version.yml`
sur les étiquettes `v*`) s'installe sans droits administrateur :

```powershell
powershell -ExecutionPolicy Bypass -File installer.ps1
```

1. **Système** — Windows 10 1809 (build 17763) ou plus récent, 64 bits,
   PowerShell 5.1+ ; 15 Go libres sur le disque d'installation (4 Go avec
   `-SansModeles` ou `-SansOllama`).
2. **Matériel** — carte NVIDIA (`nvidia-smi`) et mémoire. Palier T3 dès 22 Go
   de VRAM, T2 dès 10 Go, T1 sinon. Modules : `voix` et `trois_d` toujours,
   `rerank` dès 16 Go de RAM, `finetune` dès 16 Go de VRAM. Sous 8 Go de VRAM,
   avertissement : petits modèles, ni studio image ni vidéo.
3. **Python 3.12+ et Ollama** — proposés via `winget` s'ils manquent.
4. **Environnement Python** — `.venv`, puis `requirements\base.txt` et un
   fichier par module (un module en échec est ignoré ; la base est obligatoire).
5. **Réglages** — `neo.toml` (depuis `config\neo.exemple.toml`) et
   `config\services.json` (depuis `config\services.exemple.json` : `video` et
   `comfyui` désactivés, `rerank` selon le module, `ollama` seulement si Ollama
   est présent). Un fichier existant est conservé tel quel.
6. **Modèles** — ceux du palier, via `ollama pull` (sauf `-SansModeles`) : voir § 2.
7. **Raccourcis** « Neo » (Bureau, menu Démarrer) vers `Demarrer-Neo.ps1`,
   puis démarrage.

Options : `-Oui` (aucune question), `-SansModeles`, `-SansOllama`,
`-SansDemarrage`, `-SansRaccourcis`, `-Reseau` (écrit `hote = "0.0.0.0"` dans
le `neo.toml` qu'il crée), `-DemarrageAuto` (clé `Run` de HKCU),
`-DossierModeles <dossier>` (dossier des modèles d'Ollama),
`-Modules voix,trois_d,rerank,finetune` (impose les modules),
`-Desinstaller` (`-Tout` : supprime aussi `data` et `workspace`).
Journal : `logs\installation.log`.

`Demarrer-Neo.ps1` lance `bin\localai-watch.exe` (le superviseur, § 4) puis
ouvre `http://127.0.0.1:8320/` ; `Arreter-Neo.ps1` arrête superviseur, serveur
et services Python (pas Ollama). Ce mode n'utilise aucune tâche planifiée.

## 1. Prérequis (construction depuis les sources)

| Composant | Version | Usage |
|---|---|---|
| [Ollama](https://ollama.com) | ≥ 0.4 | inférence LLM |
| Rust (rustup) | ≥ 1.89 | build serveur |
| Python | 3.12+ | kernels/outils |
| Node.js | ≥ 20 | build frontend |
| Git | — | sources |

Réglages de la machine : `neo.toml` à la racine d'installation (gabarit
commenté : `code/config/neo.exemple.toml`) ; une variable d'environnement déjà
définie l'emporte toujours. Machine de référence, variables (HKCU) :
```
LOCALAI_ROOT=E:\ia
OLLAMA_MODELS=E:\LocalAI-Modeles
OLLAMA_FLASH_ATTENTION=1
OLLAMA_KV_CACHE_TYPE=q8_0
```
(`OLLAMA_FLASH_ATTENTION` et `OLLAMA_KV_CACHE_TYPE` sont lues par Ollama, pas
par Néo.)

## 2. Modèles (Ollama)

```
ollama pull gemma4:12b          # conversation et vision (premier choix)
ollama pull qwen3:8b            # modèle rapide (réglage model_rapide), repli conversation
ollama pull qwen2.5vl:7b        # vision (repli)
ollama pull nomic-embed-text    # embeddings RAG (réglage modele_plongement)
# fine-tune maison (optionnel) : importer le GGUF via un Modelfile
```

La conversation prend le premier modèle installé parmi `gemma4:12b`,
`qwen3:14b`, `qwen3:8b` (`routes/chat/persona.rs` ; le réglage
`modele_conversation` en impose un) ; la vision, `gemma4:12b` puis
`qwen2.5vl:7b` (`routes/chat/vision.rs`).

**Ce que télécharge l'installateur** (étape 6) : la liste
`recommended_pulls(palier)` de `backend/core/hardware.py`, soit tous les modèles
du plan de son palier. Elle ne contient **pas** `gemma4:12b` : sans
téléchargement manuel, la conversation se fait avec `qwen3:14b` ou `qwen3:8b`.

- T1 : `all-minilm`, `gemma3:4b`, `llama3.2-vision:11b`, `nomic-embed-text`,
  `qwen2.5-coder:7b`, `qwen2.5:7b`, `qwen2.5vl:7b`, `qwen3:14b`, `qwen3:4b`,
  `qwen3:8b` ;
- T2 : `deepseek-r1:8b`, `llama3.2-vision:11b`, `mistral-small`,
  `mxbai-embed-large`, `nomic-embed-text`, `oracle-prog-latest:latest`,
  `oracle-prog-v9.2-q5km:latest` (fine-tunes maison « Néo Pro »,
  `config/models.json`), `qwen2.5-coder:14b`, `qwen2.5:14b`, `qwen2.5vl:7b`,
  `qwen3:14b`, `qwen3:30b`, `qwen3:4b`, `qwen3:8b` ;
- T3 : `gemma3:4b`, `mxbai-embed-large`, `nomic-embed-text`,
  `qwen2.5-coder:14b`, `qwen2.5-coder:32b`, `qwen2.5:32b`, `qwen2.5vl:14b`,
  `qwen2.5vl:7b`, `qwen3:14b`, `qwen3:30b`, `qwen3:8b`.

Si la liste ne peut pas être calculée : `gemma3:4b` et `nomic-embed-text`.
L'assistant de premier lancement propose la même liste (§ 7).

Modèles d'image (stable-diffusion.cpp, dossier `<racine>\tools\sd\models`,
surcharge `LOCALAI_SD_DIR` ; copie rapide facultative
`<racine>\tools\sd_ssd\models`, `LOCALAI_SD_RAPIDE`) : par défaut Z-Image-Turbo
s'il est présent avec son encodeur `Qwen3-4B` (GGUF) et `ae.safetensors`, sinon
FLUX.1 schnell (`flux1-schnell-*.gguf`, Q8 à partir de 14 Go de VRAM, Q4/Q5
en dessous) avec `t5xxl-q8_0.gguf`, `clip_l.safetensors`, `ae.safetensors`.
`flux1-kontext-dev-Q6_K.gguf` (fidélité sujet) ne sert qu'avec une image de
référence ; `LOCALAI_SD_MODEL` impose un fichier.

Outils externes : Real-ESRGAN (ncnn-vulkan), OpenSCAD, PrusaSlicer, Blender —
chemins dans `neo.toml` (`[chemins]`, `[outils]`) ou variables `LOCALAI_*`
(`LOCALAI_ESRGAN_DIR`, `LOCALAI_OPENSCAD`, `LOCALAI_SLICER`, `LOCALAI_BLENDER`),
sinon recherche automatique (`backend/tools/common.py`) ; TripoSR est attendu
dans `<racine>\tools\TripoSR` (`backend/tools/t_mesh.py`).

## 3. Build

```bat
cd frontend && npm install && npm run build
cd ..\localai-rs && cargo build --release
target\release\localai-server.exe   → http://localhost:8320
```

Le serveur sert l'interface depuis `<racine>\frontend\dist` (`<racine>` =
`LOCALAI_ROOT`, sinon le dossier de `neo.toml`, sinon celui de l'exécutable).

## 4. Superviseur unique (production)

Sur la machine de référence, une seule tâche planifiée fait tourner Néo :
`LocalAI_watch_rs` (compte SYSTEM, au démarrage, relancée chaque minute si
elle s'arrête). Son binaire, `localai-watch.exe`, est le **superviseur** :

- il lance et surveille les services décrits dans `<racine>\config\services.json`
  (`E:\ia\config\services.json` ; propre à chaque machine, non versionné : le
  gabarit versionné est `code/config/services.exemple.json`) : serveur :8320,
  Ollama :11434, toolshim :8330, rerank :8322, API vidéo :8321, ComfyUI :8188
  (désactivé) ;
- toutes les 15 s, il contrôle la route de santé de chaque service :
  - port fermé → lancement immédiat (sans fenêtre, journal dans `<racine>\logs\`) ;
  - port ouvert mais route de santé en échec à 8 contrôles consécutifs
    (`echecs_avant_arret`, soit 2 min) → arrêt forcé de l'arbre de processus
    puis relance (un serveur occupé par une génération répond toujours à sa
    route de santé) ;
  - relances espacées 10 s, 20 s, 40 s… 5 min ; après 5 échecs, état
    `en_echec` et alerte ;
- un service déjà lancé par ailleurs est adopté, pas relancé ; redémarrer le
  superviseur ne coupe donc aucun service ;
- il surveille aussi la machine : disque d'installation (E: sur la machine de
  référence) < 30 Go, SMART, GPU > 85 °C, refus d'outils en rafale (≥ 5 en
  10 min), entraînement figé. Il alerte une seule fois, quand le problème
  apparaît (journal `logs\watch_rs.log`, et Telegram si `telegram_token` et
  `telegram_alert_chat_id` sont réglés).

L'état est écrit dans `logs\services_etat.json`, exposé par
`GET /api/system/services` et affiché dans le panneau Système de l'interface.
Ajouter un service, ou en désactiver un (`"actif": false`), se fait dans
`services.json` : le fichier est relu à chaud, sans redémarrage.

Les anciennes tâches de lancement et de surveillance (`LocalAI_server_boot`,
`LocalAI_ollama_boot`, `Neo_Toolshim`, `NeoVideoAPI`, `Neo_Rerank`,
`Neo_GardeProd`, `Neo_Toolshim_Watchdog`) sont désactivées par
`code/scripts/superviseur_taches.ps1`, que `deployer.ps1` appelle lui-même.
Leur XML est sauvegardé, et `restaurer_taches.ps1` les remet en place.

| Autres tâches | Déclencheur | Action |
|---|---|---|
| `Ollama_superviseur` | ouverture de session | application Ollama (adoptée par le superviseur) |
| `LocalAI_coach` | dimanche 05:00 | cycle d'auto-amélioration |

⚠️ Désactiver l'auto-update d'Ollama OU prévoir le repair (un update raté
peut laisser une install amputée — symptôme : 500 « llama-server binary not
found » sur tout chat ; solution : `code/scripts/reparer_ollama.ps1`, en
administrateur, qui relance l'installeur déjà téléchargé par Ollama ;
`-SansMiseAJourAuto` désactive en plus les tâches qui lancent l'application
Ollama).

## 5. Client vocal LAN

Le client vocal autonome (mot d'éveil) n'est pas inclus dans ce dépôt. Le
serveur expose la dictée (`POST /api/voice/transcribe`) et la synthèse vocale
(`POST /api/tts`) ; un client du réseau local exige que Néo y soit ouvert
(`-Reseau`) et présente le jeton s'il est défini (voir `docs/SECURITE.md`).

## 6. Vérification post-install

```bash
curl http://localhost:8320/api/health          # {"status":"ok", "version":…}
curl http://localhost:8320/api/agents          # 9 agents
curl http://localhost:11434/api/version        # ollama
# outil test (niveau SAFE) :
curl -X POST http://localhost:8320/api/outil/execute \
  -H "Content-Type: application/json" \
  -d '{"tool":"get_datetime","args":{}}'
# → {"job":"<id>",…} ; puis GET /api/outil/job/<id> jusqu'à fini:true
```

`generate_image` est de niveau `POWER` : au niveau par défaut (`USER`), il
répond `PERMISSION REFUSEE`.

## 7. Premier lancement (Néo)

Au premier demarrage, l'interface ouvre l'assistant de configuration (5 étapes) :

1. **Langue** — FR / EN / ES / DE / IT (interface).
2. **Détection matérielle** — GPU, VRAM, RAM, disque, palier T1/T2/T3, et
   modèles recommandés (même liste que l'installateur), installables en un clic
   (Ollama pull en streaming).
3. **Centres d'intérêt** — sujets que Néo apprendra en priorité.
4. **Accès web** — pseudo et mot de passe (crée le jeton d'accès, voir
   `docs/SECURITE.md`), nom affiché.
5. **Fin** — Néo est prêt ; tout reste modifiable dans Réglages.

Rien n'est impose : « Passer l'installation guidée » reste disponible.
