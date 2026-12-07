# Tech Hebdo

Diaporama hebdomadaire des news tech : GitHub, open source, grandes news tech —
et quelques memes légers. Généré automatiquement chaque lundi à 19h.

**Démo : https://unetassedecafe.github.io/tech-hebdo/**

## Format

Un seul fichier `index.html`, autonome (pas de dépendance externe) :

- navigation aux flèches ← →, à la souris (clic gauche/droite), Espace, Home/End
- barre de progression en haut, compteur en bas
- theme sombre façon GitHub

## Déploiement

GitHub Pages via GitHub Actions (`.github/workflows/pages.yml`) : chaque push
sur `main` redéploie le site. Le workflow active Pages lui-même
(`actions/configure-pages` avec `enablement: true`) — si ce n'est pas le cas,
l'activer une fois dans Settings → Pages → Source : **GitHub Actions**.

## Historique des éditions

| Date | Fichier | Slides |
|------|---------|--------|
| 2026-12-07 (v2, condensé) | `index.html` | GitHub (3 brèves), Linux 7.5 QUIC, crypto/PQC (Anthropic+OpenAI, NSA, OpenSSH, Chrome), modèles ouverts (Qwen, DeepSeek, NixOS), sécurité (DoorDash, TeamViewer, Intel), big tech, memes. |
| 2026-12-07 (v1, 12 slides) | `slides/2026-12-07-v1.html` | Première édition, remplacée par la version condensée. |
