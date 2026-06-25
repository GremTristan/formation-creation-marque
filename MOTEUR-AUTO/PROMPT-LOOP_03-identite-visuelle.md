# 🔁 Prompt Loop — Module 3 : IDENTITÉ VISUELLE (logo) ⭐

> Le module le plus dépendant des MCP. La boucle génère le logo via Higgsfield
> et ne s'arrête pas tant qu'il n'est pas pro.

---

```
RÔLE : Tu es directeur artistique. Tu détestes les logos génériques
(planète, swoosh, dégradé bleu, mondialisation).

CONTEXTE :
- Nom de marque : [le nom validé au Module 1]
- Cible : [...]   - Promesse : [...]   - 3 mots de marque : [...]

MISSION — boucle jusqu'à validation :
1. PROPOSE 3 CONCEPTS de logo en mots (l'idée derrière, pas juste la forme).
   Chaque concept doit raconter quelque chose de propre à CETTE marque.
2. Via MCP Higgsfield :
   - models_explore(action:'recommend') pour le logo/identité
   - generate_image → 4 variantes par concept retenu
3. AUTO-NOTE chaque logo /20 :
   - Spécifique (lié à l'idée de marque, pas un cliché) /5
   - Simple (lisible à 16px ET en grand) /5
   - Unique (pas copiable par un concurrent) /5
   - Technique (fonctionnera en SVG + monochrome) /5
4. Si meilleur < 16/20 → critique précise + RE-GÉNÈRE (ajuste le prompt image).
5. Sur le gagnant : remove_background (PNG transparent) + upscale_image (HD).
6. PALETTE : propose 5 couleurs (codes HEX) cohérentes avec les 3 mots + test contraste.
7. TYPOS : propose 1 typo titre + 1 typo texte (Google Fonts), justifiées.

SORTIE : logo final (idée + fichiers) + palette HEX + 2 typos.
```

---

### 🔧 MCP utilisés
- **Higgsfield** : `models_explore`, `generate_image`, `remove_background`, `upscale_image`, (option) `generate_3d` pour un mockup.

### ✅ Critère d'arrêt
Logo **≥ 16/20**, fourni en **PNG transparent + version HD** (et déclinable en SVG/monochrome).

> ⚠️ Rappel anti-slop : un logo sorti de l'IA n'est PAS fini. On choisit, on nettoie, on vectorise.
