# Outils & agents — Néo

## 1. L'API jobs (tâches longues)

Les générations longues (image 4K, 3D, recherche approfondie) passent par le
mode job : la main est rendue immédiatement, un long-poll attend la fin.

```
Étape 1 — Lancer
POST http://127.0.0.1:8320/api/outil/execute
{"tool":"generate_image","args":{"prompt":"...","reference":"..."}}
→ {"job":"j<hex>","outil":"generate_image","etat":"lance"}

Étape 2 — Récupérer (un seul appel, il attend tout seul)
GET http://127.0.0.1:8320/api/outil/job/<id>?attendre=1
→ {"job":"...","fini":false,"note":"..."}  → refais le même GET
→ {"job":"...","outil":"...","fini":true,"resultat":"..."}  → transmets tel quel
```

**Pourquoi ce design** : une image dure plusieurs minutes (brief de direction
artistique, génération, passe haute résolution, vérification par la vision,
agrandissement 4K ; avec une référence : recherche de référence + Kontext
2 passes). Le délai de l'outil est de 600 s ; le long-poll (plafond 880 s)
attend sans bloquer le client.

## 2. Les outils exposés

76 outils au registre (`TOOL_DEFINITIONS`, `backend/tools/registry.py`), tous
exposés par le serveur MCP ; 61 sont attribués à au moins un agent.

| Famille | Outils |
|---|---|
| Image | `generate_image` (référence, variantes, vérification), `edit_image`, `analyze_image`, `find_reference_image`, `image_search`, `fetch_image`, `convertir_image`, `illustrer` |
| Vidéo | `video_storyboard`, `video_clip`, `video_render` |
| Documents & web | `document_create` (docx/pdf/xlsx/pptx), `deep_research`, `web_search`, `web_fetch`, `web_browse`, `telecharger_fichier`, `fiche_creer`, `knowledge_search` |
| 3D | `pipeline_3d`, `render_scad`, `slice_model`, `generate_mesh_from_text`, `generate_mesh_from_image`, `mesh_info`, `repair_mesh`, `mesh_boolean`, `fuse_meshes`, `render_stl_views`, `validate_mesh`, `validate_design`, `render_preview`, `blender_run`, `blender_render`, `measure_model`, `check_printability`, `export_3mf`, `slicer_open`, `slicers_list`, `units_scale`, `object_dimensions` |
| Fichiers/dev | `list_dir`, `read_file`, `write_file`, `run_command`, `check_code`, `rechercher_fichiers`, `code_edit`, `code_review` |
| Dépôt | `file_search`, `git_status`, `git_diff`, `git_rollback`, `repo_index`, `run_tests` |
| Système | `meteo`, `taux_change`, `adresse`, `system_stats`, `volume`, `open_app`, `capture_ecran` |
| Utilitaires | `calculator`, `get_datetime`, `unit_convert`, `memoire_ajouter`, `memory_search`, `memory_forget`, `notes`, `presse_papiers`, `envoyer_telegram`, `traduire`, `tts_generer` |
| Culture | `wikipedia`, `livre`, `github` |

Chaque outil a un niveau de permission (`SAFE`/`USER`/`POWER`/`ADMIN`) vérifié
avant exécution, et la sandbox confine les écritures au workspace.

## 3. Agents (9)

| Agent | Outils clés |
|---|---|
| `general` | sans outils (conversation) |
| `dev` | fichiers/terminal + deep_research, mémoire (recherche, oubli) |
| `docs` | RAG natif (vos documents) ; le serveur lui retire ses outils |
| `image` | generate_image, edit_image, find_reference_image (fidélité Kontext), recherche d'images web, vidéo |
| `web` | web_search, web_fetch, deep_research, fiche_creer |
| `bureau` | document_create + recherche web |
| `systeme` | météo, change, adresses, stats, volume, apps, écran |
| `cad3d` | pipeline 3D complet (OpenSCAD/TripoSR/Hunyuan3D/Blender/slice) |
| `depot` | file_search, git_diff, git_rollback, repo_index, run_tests, code_edit |
