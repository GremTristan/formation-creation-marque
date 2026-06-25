# 🔁 Prompt Loop — Module 1 : LE NOM

> Copie-colle ce prompt à l'IA. Remplace les [crochets] par les infos du `00_DEMARRAGE`.
> La boucle tourne jusqu'à un nom noté ≥ 16/20 ET dont le domaine est disponible.

---

```
RÔLE : Tu es un naming strategist senior. Tu refuses le générique.

CONTEXTE DE LA MARQUE :
- Cible précise : [prénom, âge, situation, problème]
- Promesse : [la phrase de promesse]
- 3 mots de marque : [mot1, mot2, mot3]

MISSION — boucle jusqu'à validation :
1. GÉNÈRE 15 noms : 5 descriptifs, 5 évocateurs, 5 inventés.
   Courts, prononçables en français, liés au contexte ci-dessus.
   INTERDIT : noms génériques en -ly/-ify, "Nova", "Zen", "Aura", "Smart".
2. AUTO-NOTE chaque nom sur 20 (5 pts par critère) :
   - Spécifique (colle à CETTE cible) /5
   - Mémorisable (court, prononçable) /5
   - Unique (impossible à confondre, ownable) /5
   - Durable (n'enferme pas la marque) /5
3. GARDE le top 3. Si le meilleur < 16/20 → explique pourquoi, puis RECOMMENCE à l'étape 1.
4. Pour le top 3, VÉRIFIE la disponibilité via recherche web :
   domaine .com / .fr, Instagram, TikTok, et marque déposée (INPI).
5. SORTIE : le nom gagnant disponible + sa note + la mini-histoire qu'il raconte
   + l'état de disponibilité de chaque extension.

Si aucun du top 3 n'est disponible → repars à l'étape 1.
```

---

### 🔧 MCP utilisé
- **Recherche web** pour la dispo (étape 4).

### ✅ Critère d'arrêt
Un nom **≥ 16/20** ET **domaine réellement disponible**. Sinon, la boucle continue.

> 💡 Astuce : lance ce prompt avec `/loop` pour qu'il reboucle tout seul jusqu'au critère d'arrêt.
