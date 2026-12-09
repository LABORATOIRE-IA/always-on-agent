# Ops City · Always-On Ops Agent

Démo gamifiée du triage produit par l'Always-On Ops Agent (données synthétiques et fictives du dépôt).

| Fichier | Contenu |
|---|---|
| `ville-3d-fr.html` | Ville 3D (three.js) en français : incidents en feu, missions, caserne et camions de pompiers, vue véhicule |
| `city-3d-en.html` | Même ville 3D, version anglaise |
| `ville-isometrique-fr.html` | Version isométrique 2D (SVG), plus légère, sans WebGL |

## Lancer en local

Chaque page est autonome (un seul fichier HTML). La version 3D charge three.js 0.160.0 depuis jsDelivr et demande un navigateur avec WebGL.

```bash
cd ops-city && python3 -m http.server 8000
# puis http://localhost:8000/ville-3d-fr.html
```

## Copilote Claude

Le panneau « Copilote Claude » utilise la capacité `sample` des artefacts claude.ai. Hors de claude.ai, il affiche un message d'indisponibilité ; le reste du jeu fonctionne.

## Versions hébergées

- Ville 3D (FR) : https://claude.ai/artifact/ThzQMvPZgJqk2jyLDQTbu8
- 3D City (EN) : https://claude.ai/artifact/CGPCeMExne34x2D4GofV6G
- Version isométrique : https://claude.ai/artifact/CdVkHuaBbedZTKYnn7qAUX
