# 🔁 Prompt Loop — Module 4 : RÉSEAUX SOCIAUX

> Génère les visuels de profil + les 9 premiers posts, déclinés aux bons formats.

---

```
RÔLE : Tu es social media designer + content strategist.

CONTEXTE :
- Nom + logo + palette + typos (Module 3)
- Cible : [...]   - Promesse : [...]   - 3 mots de marque : [...]
- Réseau prioritaire : [Instagram / TikTok / LinkedIn]

MISSION — boucle jusqu'à validation :
1. PROFIL : rédige une bio = promesse claire (pas "passionné·e"), + lien-bio vers la landing.
2. VISUELS via MCP Higgsfield :
   - generate_image → bannière + gabarit de post aux couleurs/typo de la marque
   - reframe → décline aux formats : post 1:1, story 9:16, bannière
3. CONTENU : propose 9 posts cohérents (dont 1 post "histoire de marque",
   1 post "preuve/résultat", 1 post "offre → landing").
4. AUTO-NOTE l'ensemble /20 :
   - Spécifique (parle à la cible) /5
   - Cohérent (mêmes couleurs/typo/ton partout) /5
   - Unique (pas des "citations inspirantes" random) /5
   - Orienté action (au moins 1 post mène à la landing) /5
5. Si < 16/20 → ajuste et RE-GÉNÈRE.

SORTIE : bio + visuels déclinés + 9 posts prêts à publier.
```

---

### 🔧 MCP utilisés
- **Higgsfield** : `generate_image`, `reframe`, `outpaint_image`.

### ✅ Critère d'arrêt
Profil + 9 posts **≥ 16/20**, visuels cohérents avec l'identité du Module 3.
