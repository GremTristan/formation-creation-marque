# 🔌 Mapping MCP — quel outil pour quel livrable

> Quels MCP brancher, à quel moment, et pour produire quoi exactement.

---

## Module 1 — NOM
- **Recherche web (WebSearch / WebFetch)**
  - Vérifier si le nom / domaine est déjà pris
  - Vérifier une marque déposée (INPI)
- *(Génération de pistes de noms : pas besoin de MCP, l'IA le fait en texte.)*

## Module 2 — LANDING PAGE
- **Higgsfield → `generate_image`**
  - Visuel « héros » de la page (image d'en-tête sur-mesure)
  - `remove_background` si on veut un visuel détouré
  - `upscale_image` pour une image nette en grand
- *(Le texte de la page : prompt loop en texte, pas de MCP.)*

## Module 3 — IDENTITÉ VISUELLE ⭐ (le plus gros usage MCP)
- **Higgsfield → `models_explore(action:'recommend')`** d'abord, pour choisir le bon modèle
- **`generate_image`** → propositions de logo / symboles
- **`remove_background`** → logo sur fond transparent (PNG pro)
- **`upscale_image`** → version haute résolution
- **`generate_3d`** (option) → mockup 3D du logo sur un objet
- Palette & typo : générées en texte (codes HEX, Google Fonts)

## Module 4 — RÉSEAUX SOCIAUX
- **Higgsfield → `generate_image`** → bannières, visuels des 9 posts
- **`reframe`** → décliner un visuel aux bons formats (post carré, story 9:16, bannière)
- **`outpaint_image`** → étendre une image pour une bannière large

## Livraison — BRAND KIT
- **Google Drive** → créer un dossier, y déposer logo + charte + visuels
- **Gmail** → envoyer le brand kit final au client avec un message propre

---

## ⚠️ Règles d'usage MCP (anti-slop + bon sens)
1. **Toujours** injecter le contexte (cible + promesse + 3 mots) dans le prompt MCP.
2. Demander **plusieurs variantes**, jamais une seule.
3. Un visuel généré n'est PAS fini : on le passe au test des 4 questions, on retravaille.
4. Higgsfield consomme des **crédits** → on génère par lots réfléchis, pas au hasard.
5. Avant d'envoyer/déposer chez le client (Gmail/Drive) : **validation humaine obligatoire**.
