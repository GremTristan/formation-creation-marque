# 🎯 Formation « Créer une marque digitale » — Documentation complète

> **Une formation en ligne qui ne fait pas la leçon : elle FABRIQUE la marque.**
> À chaque module, l'entrepreneur repart avec un **actif numérique réel et utilisable**.
> Qualité visée : niveau agence (~10 000 €). Prix cible : ~100 €. **Règle absolue : zéro IA-slop.**

---

## 1. Le projet en une phrase

Un système clé-en-main qui transforme un entrepreneur sans marque en propriétaire
d'une **identité digitale complète** (nom + domaine, landing page en ligne, logo, identité
visuelle, réseaux, brand kit), grâce à des **outils branchés (MCP)** et une **boucle de qualité (Prompt Loop)**
qui empêche le contenu générique.

---

## 2. La philosophie : produire, pas enseigner

| Formation classique | Cette formation |
|---|---|
| Donne du savoir | Donne des **livrables réels** |
| « Voici comment faire un logo » | **Génère** le fichier du logo (SVG/PNG) |
| Le client apprend, puis abandonne | Le client **repart avec sa marque finie** |
| Résultat théorique | Résultat **en ligne, vendable** |

> Le client n'a pas « appris des choses ». Il a une marque qui existe pour de vrai.

---

## 3. Architecture du projet (nomenclature)

```
formation-creation-marque/
│
├── README.md                      ← CE document (doc complète)
├── STANDARD-PRO_anti-slop.md      ← 🛡️ garde-fou qualité (transversal)
│
├── 00_DEMARRAGE/                  ← fondation : cible + promesse + 3 mots
│   └── 00_START-ICI.md
│
├── 01_Livrable-NOM/               ← LIVRABLE : nom réel + domaine
│   ├── 01_LECON_nom.md
│   └── 01_ATELIER_generer-le-nom.md
│
├── 02_Livrable-LANDING-PAGE/      ← LIVRABLE : page en ligne qui vend
│   ├── 02_LECON_landing-page.md
│   └── 02_ATELIER_construire-la-landing.md
│
├── 03_Livrable-IDENTITE-VISUELLE/ ← LIVRABLE : logo SVG/PNG + palette + typo
│   └── 03_OBJECTIF.md
│
├── 04_Livrable-RESEAUX-SOCIAUX/   ← LIVRABLE : profils + 9 posts
│   └── 04_OBJECTIF.md
│
├── 05_Livrable-BRAND-KIT-FINAL/   ← LIVRABLE : le dossier de marque complet
│   └── 05_OBJECTIF.md
│
├── MOTEUR-AUTO/                   ← ⚙️ le moteur MCP + Prompt Loop
│   ├── 00_COMMENT-CA-MARCHE.md
│   ├── MAPPING-MCP.md
│   ├── PROMPT-LOOP_01-nom.md
│   ├── PROMPT-LOOP_02-landing.md
│   ├── PROMPT-LOOP_03-identite-visuelle.md
│   └── PROMPT-LOOP_04-reseaux.md
│
├── MODELES/                       ← gabarits à dupliquer
│   ├── MODELE_charte-graphique.md
│   └── MODELE_fiche-marque-1page.md
│
├── RESSOURCES/
│   └── outils-et-IA.md            ← les vrais outils par module
│
└── LIVRAISON-CLIENT/
    └── CHECKLIST_livraison.md     ← validation finale = marque livrable
```

### Règles de nommage
| Élément | Sens |
|---|---|
| `00_` → `05_` | ordre du parcours |
| `Livrable-XXX/` | un dossier = un actif réel produit |
| `LECON_` | comprendre l'essentiel (court) |
| `ATELIER_` | produire le livrable, étape par étape |
| `OBJECTIF_` | livrable défini, à détailler en LECON+ATELIER |
| `PROMPT-LOOP_` | prompt IA prêt à coller |
| `MODELE_` | gabarit à copier |
| `MAJUSCULES/` | dossiers « système » (transversaux, hors parcours) |

Format de fichier : `[NUMÉRO]_[TYPE]_[sujet].md`

---

## 4. Le parcours (flux de travail)

```
00 Fondation (cible + promesse + 3 mots)   ← carburant du moteur
   ↓
01 NOM réel + domaine
   ↓
02 LANDING PAGE en ligne                    ← premier vrai résultat visible 🚀
   ↓
03 IDENTITÉ VISUELLE  →  on ré-habille la landing
   ↓
04 RÉSEAUX SOCIAUX prêts
   ↓
05 BRAND KIT FINAL  →  LIVRAISON-CLIENT 🎁
```

Rythme de chaque module : **LECON (comprendre) → ATELIER (produire) → checklist QUALITÉ (anti-slop).**
On ne passe au module suivant que si la checklist qualité est **100 % cochée**.

---

## 5. Le garde-fou qualité : `STANDARD-PRO_anti-slop.md`

C'est le document qui **prime sur tout le reste**. Il définit ce qu'on bannit (le slop)
et impose un niveau pro. Trois mécanismes :

1. **Le test des 4 questions** — passé sur chaque livrable :
   - **Spécifique ?** (parle à la cible précise)
   - **Vrai ?** (réel, en ligne, zéro placeholder)
   - **Unique ?** (impossible à copier-coller pour une autre marque)
   - **Utilisable ?** (vrai fichier / vraie page)
   > Une seule réponse NON = le livrable n'est pas fini.
2. **La règle « l'IA propose, l'humain décide »** — l'IA déblaie, l'humain choisit et finit à la main.
3. **Des standards techniques** — logo en SVG, vraie URL responsive, codes HEX, 2 polices max, 0 lorem ipsum.

---

## 6. Le moteur : comment c'est implémenté (`MOTEUR-AUTO/`)

Le moteur repose sur **deux briques** combinées.

### 🔌 Brique A — Les MCP (outils branchés)

Un **MCP** (Model Context Protocol) est un outil externe que l'IA pilote directement
pour produire du **vrai** (pas décrire un logo → générer le fichier du logo).

**MCP connectés et leur rôle** (détail dans `MOTEUR-AUTO/MAPPING-MCP.md`) :

| MCP connecté | Fonctions utilisées | Sert à | Module |
|---|---|---|---|
| **Higgsfield** | `models_explore`, `generate_image`, `remove_background`, `upscale_image`, `reframe`, `outpaint_image`, `generate_3d` | générer logo, visuel héros, bannières, posts, mockups | 2, 3, 4 |
| **Recherche web** | `WebSearch`, `WebFetch` | vérifier dispo nom / domaine / marque déposée (INPI) | 1 |
| **Google Drive** | dépôt de fichiers | ranger et partager les actifs finis | Livraison |
| **Gmail** | envoi d'email | envoyer le brand kit final au client | Livraison |

> Règles d'usage MCP : toujours injecter le contexte (cible + promesse + 3 mots),
> demander plusieurs variantes, valider à la main, et générer par lots réfléchis (Higgsfield = crédits).

### 🔁 Brique B — Le Prompt Loop (boucle anti-slop)

Le cœur du système. Au lieu de générer une fois (= slop), on **boucle jusqu'à la qualité** :

```
1. CONTEXTE   → injecter cible + promesse + 3 mots (00_DEMARRAGE)
2. GÉNÉRER    → produire N variantes (texte = IA, visuel = Higgsfield)
3. AUTO-NOTER → noter chaque variante /20 sur les 4 questions anti-slop
4. DÉCIDER    → meilleure ≥ 16/20 ? on garde ; sinon → critique + retour en 2
5. FINIR      → raffinage humain + validation
```

- **Critère d'arrêt** : aucun livrable validé sous **16/20**.
- **Automatisation** : la commande **`/loop`** peut relancer le prompt jusqu'au critère d'arrêt.
- **4 prompt-loops prêts à coller** : Nom, Landing, Identité visuelle, Réseaux.

> Synthèse : **le moteur exécute · le standard juge · l'humain valide.**

---

## 7. Comment l'utiliser (pas à pas)

1. Lire `STANDARD-PRO_anti-slop.md`.
2. Remplir `00_DEMARRAGE/00_START-ICI.md` (cible + promesse + 3 mots) = le carburant.
3. Pour chaque module : lire la LECON, puis ouvrir le `PROMPT-LOOP` correspondant dans `MOTEUR-AUTO/`.
4. Coller le prompt à l'IA (les [crochets] remplis avec la fondation). MCP + boucle font le travail.
5. Valider la sortie à la main (le dernier 20 % humain), puis ranger l'actif dans `LIVRAISON-CLIENT/`.
6. À la fin : checklist de `LIVRAISON-CLIENT/` 100 % cochée = marque livrable.

---

## 8. État d'avancement

| Élément | État |
|---|---|
| Structure & nomenclature | ✅ complet |
| Standard anti-slop | ✅ complet |
| Module 1 — NOM (lecon + atelier) | ✅ détaillé |
| Module 2 — LANDING (lecon + atelier) | ✅ détaillé |
| Modules 3-4-5 | 🟡 objectif + livrable définis (à détailler en LECON+ATELIER) |
| Moteur MCP + Prompt Loop | ✅ implémenté (4 loops + mapping MCP) |
| Test sur un cas réel | ⬜ à lancer (besoin du business de l'entrepreneur) |

### Prochaines étapes possibles
1. Dérouler les modules 3-4-5 au niveau de détail des modules 1 & 2.
2. Lancer un **test réel** (fournir cible + promesse) pour exécuter le moteur en live.
3. Habiller le tout pour la vente (page de vente, format Notion/PDF).

---

*Projet généré comme base de travail. Tout est modifiable.*
