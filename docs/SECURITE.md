# Sécurité de Néo

## 1. Sandbox double couche (fichiers & commandes)

1. **Précontrôle Rust** (`tools.rs::precheck`) AVANT le pont :
   - `read_file`, `list_dir`, `write_file` : refus de `..` (traversée), des
     chemins réseau (UNC) et des chemins absolus hors racines autorisées ;
   - `run_command` : liste blanche d'exécutables (git, openscad, dir, type,
     findstr ; python et node n'en font plus partie), liste noire (del, rmdir,
     format, reg, schtasks, net, sc, powershell, pwsh, cmd, curl, wget, ssh,
     scp, taskkill), refus des caractères `| & ; > < \`` et des retours à la
     ligne, et de la substitution `$()` ;
   - racines : écriture = `<racine>\workspace` (`NEO_ESPACE_TRAVAIL`) ;
     lecture = workspace + `<racine>\data\documents` (`<racine>` = `E:\ia` sur
     la machine de référence). Configurables dans `data/security_rules.json`
     (`sandbox_root`, `sandbox_read_roots`, `cmd_allow`, `cmd_deny`).
2. **Sandbox Python** (`t_files.py`, `common.py`) : résolution anti-junction,
   extensions interdites, exécution sans shell, timeout 60 s, sortie tronquée
   à 20 000 caractères, journal des refus.
3. Détection des refus côté chat (résultat commençant par `PERMISSION REFUSEE`,
   `refusé`, `ACCES REFUSE`, `COMMANDE BLOQUEE` ou `Erreur: timeout sandbox`)
   → `tool_traces.status='denied'` + alerte du superviseur (`localai-watch`)
   si ≥ 5 refus/10 min (journal, et Telegram s'il est configuré).
4. Tests : `code/tests_unit/test_security.py` et
   `code/tests_unit/test_tools_securite.py` (Python), tests `precheck_*` de
   `tools.rs` (Rust).

## 2. Permissions d'outils

Chaque outil déclare un niveau : `SAFE` < `USER` < `POWER` < `ADMIN`.
Le niveau courant vient du réglage `tool_level` (défaut `USER`). Un appel
sous le niveau requis est refusé AVANT exécution (message
`PERMISSION REFUSEE`). `run_command`, `write_file` et `generate_image` sont de
niveau `POWER` : refusés au niveau par défaut. Le réglage se change par
`PUT /api/settings` (clé `tool_level`), route soumise aux règles du § 4.

## 3. Verrou GPU global

Fichier lock inter-processus (`msvcrt`/`fcntl`) : **une seule génération SD
à la fois** — évite les OOM (les modèles FLUX chargent ~10 Go). File
d'attente implicite, timeout d'attente 1 h.

## 4. Réseau et authentification

- Serveur Rust : écoute par défaut sur `127.0.0.1:8320` (`config.rs` :
  `LOCALAI_HOST`, `LOCALAI_PORT` ; `neo.toml` : `[reseau] hote`, `port`).
  L'ouverture au réseau local est un choix explicite : `hote = "0.0.0.0"` dans
  `neo.toml`, ou l'option `-Reseau` de l'installateur, qui écrit cette valeur
  dans le `neo.toml` qu'il crée (un `neo.toml` existant est conservé tel quel).
  L'installateur ne crée aucune règle de pare-feu. Aucun service n'expose le
  système de fichiers au-delà des racines sandbox.
- Services du superviseur : toolshim, rerank et ComfyUI écoutent sur
  `127.0.0.1`. L'API vidéo (`serve_video.py`, :8321) écoute sur `0.0.0.0`
  avec la même règle de jeton que le serveur (loopback libre, jeton exigé s'il
  est défini), sans contrôle de l'en-tête `Host` ; l'installateur crée ce
  service désactivé.
- `/api/outil/execute` exécute des outils au niveau configuré — même surface
  que `/api/chat`.

### Jeton Bearer (`api_token`)

Le middleware `main.rs::auth_middleware` protège **`/api/*`, `/v1/*` et
`/mcp`** (l'interface statique n'est pas concernée). Trois routes restent
publiques : `/api/health`, `/api/auth/status`, `/api/auth/login`.

Passent toujours sans jeton les requêtes **locales**, c'est-à-dire venues
d'une adresse **loopback** (`127.0.0.1`, `::1`) **et** dont l'en-tête `Host`
désigne la machine : absent, adresse IP, `localhost` / `*.localhost`, nom de
la machine (`COMPUTERNAME`) ou nom listé dans `NEO_ALLOWED_HOSTS` (séparés par
des virgules). Une requête loopback portant un autre `Host` (page web qui fait
pointer son domaine sur 127.0.0.1, « DNS rebinding ») est traitée comme
distante. L'en-tête `X-Forwarded-For` n'est pas lu : seule compte l'adresse de
la connexion.

**Jeton vide = accès libre depuis le réseau.** Tant que `api_token` n'est pas
défini (installation neuve), le middleware laisse tout passer : si Néo écoute
sur le réseau, tout appareil du réseau local accède à `/api/*`, `/v1/*` et
`/mcp` sans authentification, y compris à `/api/auth/setup`, qui n'exige
aucun ancien mot de passe tant que l'accès n'est pas configuré. Configurer
l'accès avant d'ouvrir Néo au réseau.

Le jeton est accepté en en-tête `Authorization: Bearer <jeton>` ou en
paramètre `?token=<jeton>` (balises `<img>`/`<video>`, liens de
téléchargement), comparé en temps constant. Il est relu **en base à chaque
requête** : l'activer ou le changer ne demande aucun redémarrage.

**Mise en service** (une fois ; l'étape « Accès web » de l'assistant de premier
lancement appelle la même route) :

```powershell
curl.exe -s -X POST http://127.0.0.1:8320/api/auth/setup `
  -H "Content-Type: application/json" `
  -d '{\"user\":\"Camille\",\"pass\":\"...\"}'
```

Pseudo de 2 caractères minimum, mot de passe de 4. La réponse contient
`{"ok":true,"token":"<64 hex>"}`. Le mot de passe est stocké en
`pbkdf2$100000$sel$hash` (PBKDF2-HMAC-SHA256, 100 000 itérations ; un ancien
`sha256$sel$hash` est re-haché à la première connexion réussie). Le jeton est
rangé dans `app_settings` (`api_token`), chiffré au repos comme les autres
secrets (§ 5) — c'est un secret de machine, pas un mot de passe.

**Changement** : renvoyer `setup` avec `old_pass` (l'ancien mot de passe) ; un
nouveau jeton est alors généré et l'ancien ne passe plus. Sans `old_pass`
valide, la réponse est `{"ok":false}`.

**Côté client** : `POST /api/auth/login` avec `{"user","pass"}` renvoie le
jeton ; l'UI le place en `Authorization: Bearer`. Pour un client externe
(Open WebUI, Cursor…) : même en-tête sur chaque appel.

**Vérification** :

```powershell
# Doit répondre 401 depuis une autre machine (jeton défini, Néo ouvert au réseau)
curl.exe -s -o NUL -w "%{http_code}" http://<adresse-de-neo>:8320/api/memory/stats
# Doit répondre 200 avec le jeton
curl.exe -s -o NUL -w "%{http_code}" -H "Authorization: Bearer <jeton>" `
  http://<adresse-de-neo>:8320/api/memory/stats
```

> **Limite connue** : si un reverse-proxy local (ex. `tailscale serve`)
> publiait le port, la requête arriverait depuis `127.0.0.1` ; dès que son
> en-tête `Host` est local (adresse IP, `localhost`, nom de la machine, nom de
> `NEO_ALLOWED_HOSTS`), le bypass loopback s'appliquerait, et
> `X-Forwarded-For` n'est pas lu. Ne pas exposer Néo derrière un proxy local.

### Limitation de débit

Fenêtre glissante de 60 s par IP (`src/rate_limit.rs`), réglable via
`rate_limit_par_minute` (défaut 300, `0` = désactivé). Routes concernées :
`/api/chat`, `/api/auth/login`, `/api/outil/execute`, `/v1/chat/completions`,
`/v1/completions` et `/mcp`. Réponse au-delà du plafond :

```
HTTP/1.1 429 Too Many Requests
Retry-After: <secondes avant la prochaine place, 1 à 60>

{"error":"limite de debit atteinte","limite_par_minute":300,"retry_after":…}
```

Les lectures ne sont pas limitées. Le réglage est lu au démarrage.

> **Attention `/mcp`** : le serveur MCP expose tous les outils déclarés
> (`TOOL_DEFINITIONS`, 76 dans cette version), y compris `run_command` et
> `write_file`, filtrés par le niveau `tool_level` et la sandbox. Ne l'ouvrez
> pas au-delà du tailnet sans jeton.

## 5. Secrets

- Aucune clé cloud requise (météo Open-Meteo sans clé, DuckDuckGo public).
- Les tokens (Telegram/LiveKit) vivent en base (`app_settings`), jamais dans
  le code. Ne jamais versionner `data/localai.db`.
- Elévation : `LocalAccountTokenFilterPolicy=1` est requis pour
  l'administration SSH — à réserver à un LAN de confiance.

### Clés d'API : ajout et suppression (11/11/2026)

Les secrets (jeton d'accès, mot de passe, clés d'API : liste explicite plus
motifs comme `token`, `secret`, `api_key`) sont chiffrés au repos
(ChaCha20-Poly1305, clé machine `data/.neo_keystore`, à côté de la base ; si
cette clé ne peut pas être créée, la valeur reste en clair) et ne sortent
jamais du serveur (lecture masquée). Quatre familles, toutes gérées dans
Réglages :

| Famille | Clés | Ajouter | Supprimer |
|---|---|---|---|
| Réglages | `api_key_elevenlabs`, `api_key_deepl`, `api_key_unsplash`, LiveKit | `PUT /api/settings` | `DELETE /api/settings/:key` |
| Connexions | Meshy (3D), Telegram, Discord | `PUT /api/connecteurs` | `DELETE /api/connecteurs/:service` |
| Fournisseurs cloud | Anthropic, OpenAI, Gemini, Mistral, Groq, OpenRouter | `POST /api/fournisseurs` | `DELETE /api/fournisseurs/:id` |
| API publiques | `pubapi_key.<service>` | `PUT /api/public-apis/keys/:slug` | `DELETE /api/public-apis/keys/:slug` |

- **Supprimer** retire la ligne de la base (`Db::delete_setting`) ; pour les API
  publiques, la valeur est remise à vide. Il ne reste aucune trace de la
  valeur, même chiffrée. Avant, seules les API publiques avaient un bouton ;
  ailleurs il fallait vider un champ, et les connexions comme les fournisseurs
  refusaient un champ vide : leurs clés ne pouvaient pas être retirées. Chaque
  suppression est confirmée dans l'interface.
- `DELETE /api/settings/:key` n'accepte que les secrets de la liste blanche : ni un réglage
  ordinaire, ni `api_token` / `webui_pass` (l'accès à Néo lui-même).
- Supprimer la clé Telegram coupe aussi le bot (`telegram_enabled` = 0).
- **Clé Meshy (3D en ligne)** : elle se saisissait déjà, mais l'outil la lisait directement dans la
  table, donc chiffrée : Meshy la refusait, le moteur n'a jamais pu servir. Elle est maintenant
  lue par `get_setting`. Le moteur se choisit dans le chat (« avec Meshy », paramètre `moteur` de
  `generate_mesh_from_image`) ; sans cette demande la 3D reste locale, et une clé absente est
  signalée avant tout calcul.

## 6. Défender / AV

- Exclusions recommandées (les compilateurs et loaders ML génèrent des faux
  positifs massifs) : `E:\ia`, `E:\LocalAI-Modeles`,
  `E:\localai-rs`, `E:\LocalAI-tmp` + processus `sd-cli.exe`,
  `llama-server.exe`, `ollama.exe`.
- Sans exclusions, les chargements de modèles peuvent chuter à ~20 Mo/s
  (scanning temps réel) — le préchauffage cache n'y remédie pas seul.

## 7. Journalisation

- `data/security_log.jsonl` : accès refusés, outils refusés, événements.
- `tool_traces` (SQLite) : chaque appel d'outil (args, aperçu, statut,
  raison) — base de l'auto-amélioration et de l'audit.
