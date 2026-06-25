# ⚙️ Le Moteur — MCP + Prompt Loop (lis ça d'abord)

> But : que la formation **fabrique** les livrables, au lieu de demander au client de tout faire seul.
> Deux briques, expliquées simplement.

---

## Brique 1 — Les MCP (des outils branchés directement)

Un **MCP**, c'est un outil externe connecté à l'IA, qu'elle peut utiliser pour produire du **vrai** :
pas décrire un logo, mais **générer le fichier du logo**.

Dans cette formation, on branche surtout :

| MCP | Sert à | Module |
|---|---|---|
| **Higgsfield** | générer logo, visuels, bannières, mockups (vraies images) | 2, 3, 4 |
| **Recherche web** | vérifier dispo du nom / domaine / marque déposée | 1 |
| **Google Drive** | ranger et partager les actifs finis | Livraison |
| **Gmail** | envoyer le brand kit au client | Livraison |

➡️ Détail complet : `MAPPING-MCP.md`.

---

## Brique 2 — Le Prompt Loop (la boucle anti-slop)

C'est le cœur du système. Au lieu de générer **une fois** (= slop), on **boucle** :

```
 ┌─────────────────────────────────────────────┐
 │ 1. CONTEXTE  → cible + promesse + 3 mots      │  (depuis 00_DEMARRAGE)
 │ 2. GÉNÉRER   → produire N variantes           │
 │ 3. AUTO-NOTER→ noter chacune /20 sur les       │
 │               4 questions anti-slop            │
 │ 4. DÉCIDER   → meilleure ≥ 16/20 ? → on garde  │
 │               sinon → critique + retour en 2   │ ─┐
 │ 5. FINIR     → raffinage humain + validation   │  │
 └─────────────────────────────────────────────┘  │
        ▲                                           │
        └───────────── on reboucle ─────────────────┘
```

**La règle :** la boucle ne s'arrête JAMAIS sur un livrable < 16/20.
C'est ce qui garantit le « zéro slop » du `STANDARD-PRO_anti-slop.md`.

> 🔁 Pour automatiser le rebouclage, on peut utiliser la commande **`/loop`** :
> elle relance le même prompt jusqu'à ce que le critère d'arrêt soit atteint.

---

## Comment on s'en sert (concrètement)

1. Remplir `00_DEMARRAGE` (cible + promesse + 3 mots) → c'est le carburant du moteur.
2. Ouvrir le prompt-loop du module (ex. `PROMPT-LOOP_03-identite-visuelle.md`).
3. Copier-coller le prompt à l'IA. Le MCP fait le travail, la boucle assure la qualité.
4. Valider la sortie finale à la main (le dernier 20 % humain).
5. Ranger l'actif dans `LIVRAISON-CLIENT`.

---

*Le moteur exécute. Le standard anti-slop juge. L'humain valide.*
