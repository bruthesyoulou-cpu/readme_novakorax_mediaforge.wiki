Welcome to the readme_novakorax_mediaforge wiki!
# NOVAKORAX MEDIAFORGE • README & ROADMAP

## 1. À propos du projet

**Novakorax MediaForge** est la suite logicielle unifiée, moderne et hautement performante conçue pour **Novakorax Corporation**. Elle regroupe des outils de conversion multimédia, de traitement de documents et d’intelligence artistique (`Novakorax Music`), fonctionnant majoritairement en local dans le navigateur pour garantir une confidentialité totale.

---

## 2. Ce qui a été fait (Réalisations)

- **Architecture & Stack :**
    - Configuration complète React 18, TypeScript, Vite et Tailwind CSS.
    - Structure des dossiers et scripts PowerShell automatisés pour le démarrage (`start-dev.ps1`).
- **Design & Ergonomie (Charte Novakorax) :**
    - Interface épurée sans dégradé, respectant une direction artistique rigoureuse et professionnelle.
    - Double thème dynamique avec bascule fluide entre le **Bleu de Nuit** (Sombre) et le **Blanc Cassé** (Clair).
    - Design 100% responsive (optimisé mobile, tablette et PC).
- **Module Audio (WebAssembly) :**
    - Conversion locale de fichiers audio (MP3, WAV, FLAC, OGG) via `ffmpeg.wasm`.
- **Module Images & PSD :**
    - Transcodage et compression de formats visuels (PNG, JPG, WEBP, AVIF) et gestion des conteneurs Photoshop (PSD).
- **Module Dev / Docs :**
    - Transformation et formatage de données textuelles et de code (JSON, CSV, HTML, TXT, Markdown).
- **Novakorax Music (Extracteur de Paroles IA) :**
    - Support de la transcription multilingue avec détection **Auto** (Lingala, Français, Anglais).
    - Éditeur interactif en direct permettant à l’artiste de corriger les paroles.
    - Export direct au format **Markdown (`.md`)** pour alimenter son espace de travail (Workspace).
    - Bouton de soumission des paroles pour valider le morceau.
- **Modèle Économique (Freemium) & Modals :**
    - Tâches simples gratuites sans inscription.
    - Formule Pro (7.500 F CFA / an ou 2.500 F CFA / 3 mois) activable par saisie de numéro Wave ou Orange Money (sans friction).
    - Modals intégrées pour “Comment ça marche”, “Conditions d’utilisation” et redirection vers le portail de contact (`Contact-forge.novakorax.com`).

---

## 3. Ce qui reste à faire (Roadmap de Production)

- **Connexion IA Réelle (Backend) :**
    - Remplacer la simulation actuelle de l’extracteur de paroles par une connexion à une **Supabase Edge Function** couplée à l’API **OpenAI Whisper** ou **Google Gemini** pour une transcription audio réelle et automatisée.
- **Passerelle de Paiement Réelle (Webhooks) :**
    - Intégrer les APIs de paiement (Paydunya, Wave API ou Orange Money API) pour valider réellement les transactions et mettre à jour la base de données de façon automatisée.
- **Exports Avancés :**
    - Ajouter l’export des paroles au format synchronisé `.lrc` et `.srt` pour les clips vidéo et les paroles défilantes.
- **Déploiement Cloud :**
    - Configurer le déploiement sur Netlify / Vercel avec les en-têtes HTTP de sécurité requis (`COOP` / `COEP`) pour stabiliser l’exécution de `ffmpeg.wasm` en production.