# 🔁 Prompt Loop — Module 2 : LA LANDING PAGE

> Deux boucles : (A) le TEXTE qui vend, puis (B) le VISUEL héros via Higgsfield.

---

## Boucle A — le texte de la page

```
RÔLE : Tu es un copywriter conversion senior. Chaque phrase doit pousser au clic.

CONTEXTE :
- Cible : [...]   - Promesse : [...]   - 3 mots de marque : [...]
- Offre + prix : [...]   - Action visée : [achat / réserver / email]

MISSION — boucle jusqu'à validation :
1. RÉDIGE la page bloc par bloc : Héros (titre=promesse + sous-titre + bouton),
   Problème, Solution (3 bénéfices), Preuve, Offre+prix, FAQ (3 objections), Action finale.
2. AUTO-NOTE /20 :
   - Spécifique (parle à CETTE cible) /5
   - Vrai (0 lorem ipsum, 0 promesse creuse, prix réel) /5
   - Unique (seule cette marque pourrait l'écrire) /5
   - Orienté action (chaque bloc pousse au clic) /5
3. Si < 16/20 → critique + RÉÉCRIS. Sinon → sortie finale, prête à coller dans Carrd/Framer.
```

## Boucle B — le visuel héros (MCP Higgsfield)

```
1. models_explore(action:'recommend') avec : "image d'en-tête de landing page,
   style [3 mots de marque], pour [cible]".
2. generate_image → 4 variantes de l'image héros.
3. AUTO-NOTE chaque image : cohérente avec les 3 mots ? premium ? pas "stock générique" ? /20
4. Si < 16/20 → ajuste le prompt et RE-GÉNÈRE.
5. remove_background / upscale_image si besoin. Sortie : l'image finale.
```

---

### 🔧 MCP utilisés
- **Higgsfield** : `models_explore`, `generate_image`, `remove_background`, `upscale_image`.

### ✅ Critère d'arrêt
Texte **≥ 16/20** + visuel **≥ 16/20**. Ensuite : montage no-code → **URL en ligne** (voir `02_ATELIER`).
