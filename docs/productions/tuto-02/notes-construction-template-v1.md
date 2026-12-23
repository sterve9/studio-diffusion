# Notes de construction — CRM Prospection, Template v1

Construit et vérifié le **13/09/2026**, avant tout tournage.

---

## Pourquoi ce fichier

Le tuto 02 est **en pause** (décision du 13/09) : on construit le produit d'abord, on
filme ensuite. Filmer une pièce qu'on est encore en train de concevoir, c'est se
condamner à re-tourner.

Ces notes existent pour une raison précise : **pouvoir refaire ce fichier seul, et
l'expliquer sans bafouiller.** Ce qu'on ne sait pas ré-expliquer, on ne sait pas le
dépanner — et un produit qu'on ne sait pas dépanner n'est pas vendable.

⚠️ Le fichier construit est **neuf** : `CRM Prospection — Template v1`. Ce n'est pas le
sheet d'Ingrid, qui est en production avec ses vrais prospects.

---

## L'architecture retenue

> **Un prospect n'existe qu'à UN seul endroit, et il ne bouge jamais.**

| Onglet | Rôle | Contient des données ? |
|---|---|---|
| `Paramètres` | Le tiroir à réglages. On l'ouvre pour changer un chiffre. | oui (le tableau de règles) |
| `Prospects` | La seule feuille où vit un prospect, de son arrivée à sa fin. | **oui — la source unique** |
| `Relance` | La liste du jour. | **non — une formule, le reste est un reflet** |
| `Dashboard` | *à construire* | |
| *(vue)* `🔍 À trier` | La pile de tri. **Ce n'est pas un onglet** : une vue filtrée sur `Prospects`. | non — même tableau, lignes masquées |

**Ce qui a changé par rapport au 09/09 :** les colonnes de relance ont déménagé sur la
feuille du prospect, et l'onglet Relance ne stocke plus rien.

**Et l'onglet `CRM Client` a été renommé `Prospects`** : il contient des gens à trier,
des rejetés, des jamais contactés et des perdus. Des clients, il y en a deux sur
cinquante. Le nom mentait.

---

## La décision centrale : le statut fait tout

**Le mur technique.** On ne peut pas écrire dans le résultat d'une formule. Un onglet
nourri par une formule est en lecture seule, définitivement. Donc **un seul onglet peut
contenir les données** ; tous les autres ne peuvent être que des fenêtres. Et aucune
formule ne déplace une ligne : une formule affiche, elle ne déménage pas.

Le design d'origine (À trier et CRM Client, deux tableaux vivants, des lignes qui passent
de l'un à l'autre) était donc **impossible sans code**.

**Trois routes étaient possibles, une a été retenue le 13/09 :**

| Route | Pourquoi écartée / retenue |
|---|---|
| Apps Script déplace vraiment la ligne | ❌ Chaque acheteuse devrait autoriser le script via l'écran Google « application non validée », qui fait fuir les non-techniques. Et du code à maintenir et dépanner à distance. |
| Deux tableaux, copier-coller à la main | ❌ Geste manuel répété, et un copier-coller finit par se décaler d'une colonne. |
| **Le statut fait tout** | ✅ **Retenue.** Zéro code, rien à autoriser, rien à désynchroniser. |

**Le principe :** un prospect naît au statut `À trier` et vit toute sa vie sur la même
ligne. Valider, c'est le passer de `À trier` à `À contacter`. Il quitte alors la pile de
tri et entre dans le pipeline **sans jamais bouger** — c'est la fenêtre qui cesse de le
voir. Exactement le tour de passe-passe déjà utilisé pour l'onglet Relance.

⚠️ Il n'y a **pas** d'état « Validé » : « validé » et « à contacter » désignent la même
chose (je l'ai gardé, je ne l'ai pas encore appelé). Un concept en moins à expliquer.

**Le cycle de vie complet :**

```
À trier ──► Rejeté                                    (fin)
À trier ──► À contacter ──► Contacté ──► En discussion ──► Client
                                                        └► Perdu
```

---

## L'état vérifié au 13/09

### Onglet `Paramètres`

| | A | B — *Délai de relance (jours) — 0 = aucune relance* |
|---|---|---|
| 2 | À trier | 0 |
| 3 | Rejeté | 0 |
| 4 | À contacter | 0 |
| 5 | Contacté | 3 |
| 6 | En discussion | 7 |
| 7 | Client | 0 |
| 8 | Perdu | 0 |

Ce tableau est la **source unique** : il alimente à la fois la liste déroulante des
statuts ET le calcul du délai. Ajouter un statut = ajouter une ligne ici, et les deux
suivent.

### Onglet `Prospects`

| Col | En-tête | Qui la remplit |
|---|---|---|
| A | Entreprise | l'humain |
| B | Nom du contact | l'humain |
| C | Téléphone | l'humain |
| D | Email | l'humain |
| E | Ville | l'humain |
| F | Statut | l'humain, liste déroulante |
| G | Dernier contact | l'humain, une date |
| H | Prochaine relance | **la feuille** |
| I | À relancer | **la feuille** |
| J | Notes | l'humain |

- Ligne 1 figée (`Affichage → Figer → 1 ligne`).
- Liste déroulante sur la colonne F : `Données → Validation des données`, critère
  **« Liste depuis une plage »** → `Paramètres!A2:A` (**sans numéro de fin**, voir piège 10).
- Colonnes H et I : **fond gris clair** + plage `H2:I1000` protégée en mode
  **avertissement** (jamais « restreindre » : l'acheteuse est propriétaire de son fichier).

**H2** — la prochaine relance :

```
=ARRAYFORMULA(SI(G2:G="";"";SI(SIERREUR(RECHERCHEV(F2:F;Paramètres!$A$2:$B;2;FAUX);0)=0;"";G2:G+RECHERCHEV(F2:F;Paramètres!$A$2:$B;2;FAUX))))
```

Trois questions dans l'ordre : la date de dernier contact est-elle vide ? → rien. Le
délai de ce statut vaut-il 0 ? → rien. Sinon → date + délai.

**I2** — la traduction en ordre :

```
=ARRAYFORMULA(SI(H2:H="";"";SI(H2:H<=AUJOURDHUI();"À RELANCER";"")))
```

**Mise en forme conditionnelle** sur `A2:J1000`, formule personnalisée :

```
=$I2="À RELANCER"
```

→ fond orange franc, texte gras. **Colonne figée, ligne libre** : le `$` devant le I
empêche la référence de glisser vers la droite ; l'absence de `$` devant le 2 permet à
chaque ligne de regarder SA propre colonne I.

### Vue filtrée `🔍 À trier`

`Données → Créer une vue filtrée`, puis **Enregistrer la vue** (c'est seulement après
l'enregistrement que le nom devient modifiable).

- **Plage : `A1:J1000`** — à corriger à la main, voir piège 11.
- Filtre sur **Statut** : cocher **(Vides)** et **À trier** uniquement.
- Filtre sur **Entreprise** : condition **N'est pas vide** — voir piège 12.

Les filtres de plusieurs colonnes se combinent avec un **ET** : *« il y a une entreprise,
ET le statut est vide ou À trier »*.

**Pourquoi une vue filtrée et pas une formule :** une vue filtrée n'est pas un résultat
de calcul, c'est le même tableau avec des lignes masquées. **On peut donc écrire
dedans** — et c'est exactement ce qui permet de trier. Message de Google à la première
ouverture : *« Seule votre vue a changé… la modification des données s'applique à tout le
monde. »* Autrement dit : **ce qu'on voit est personnel, ce qu'on écrit est réel.**

**Pourquoi (Vides) :** l'acheteuse collera vingt-cinq prospects d'un coup sans remplir le
statut. Sans cette case, ces lignes seraient invisibles dans le tri **et** dans Relance —
donc invisibles partout. La règle posée est : **pas de statut = pas encore trié.**

### Onglet `Relance`

En-têtes en ligne 1 : Entreprise, Nom du contact, Téléphone, Email, Ville, Statut,
Dernier contact, Prochaine relance.

**A2**, seule formule de tout l'onglet :

```
=SIERREUR(SORT(FILTER('Prospects'!A2:H; 'Prospects'!I2:I="À RELANCER"); 8; VRAI); "Personne à relancer aujourd'hui ✅")
```

- On ne rapatrie pas la colonne I : elle dirait « À RELANCER » partout.
- On garde H : elle dit **depuis combien de temps** on est en retard.
- `SORT(… ; 8 ; VRAI)` → le plus en retard remonte en haut.
- Colonnes G et H à passer en `Format → Nombre → Date` (piège 5).

### Jeu de test

Cinq lignes qui couvrent toutes les branches :

| Entreprise | Statut | Dernier contact | Attendu |
|---|---|---|---|
| Test | Contacté | 01/09/2026 | 04/09 · À RELANCER · allumé |
| Test 2 | Contacté | 05/09/2026 | 08/09 · À RELANCER · allumé |
| Test 3 | À contacter | 10/09/2026 | H et I vides · éteint |
| Test 4 | À trier | — | vides · éteint · **visible dans la vue de tri** |
| Test 5 | *(aucun)* | — | vides · éteint · **visible dans la vue de tri** |

⚠️ **À relire après chaque modification.** C'est ce jeu qui a détecté le piège 13.

⚠️ **À SUPPRIMER AVANT LIVRAISON.**

---

### Onglet `Dashboard` (le plus à gauche, celui qu'on ouvre en premier)

Ligne 1 figée. Aucune saisie : tout est calculé.

**Bloc du haut — `🎯 À FAIRE MAINTENANT`**

| Cellule | Libellé | Formule |
|---|---|---|
| B2 | Prospects à trier | `=NB.SI.ENS(Prospects!$A$2:$A;"<>";Prospects!$F$2:$F;"À trier")+NB.SI.ENS(Prospects!$A$2:$A;"<>";Prospects!$F$2:$F;"")` |
| B3 | À relancer aujourd'hui | `=NB.SI(Prospects!I2:I;"À RELANCER")` |
| B4 | Total prospects | `=NBVAL(Prospects!A2:A)` |

B2 compte **deux cas** : le statut « À trier » ET le statut vide. Un prospect qui arrive
sans statut est à trier lui aussi — sinon il disparaît du radar.

**Bloc du bas — `📊 MON PIPELINE`** (ligne 7 = en-têtes Statut / Nombre)

| Cellule | Contenu |
|---|---|
| A8 / B8 | `Sans statut` écrit **en dur**, et `=NB.SI.ENS(Prospects!$A$2:$A;"<>";Prospects!$F$2:$F;"")` |
| A9 | `=FILTER(Paramètres!A2:A;Paramètres!A2:A<>"")` |
| B9 | `=ARRAYFORMULA(SI(A9:A="";"";NB.SI(Prospects!$F$2:$F;A9:A)))` |

La liste des statuts n'est pas recopiée : elle est **lue dans `Paramètres`**. Ajouter un
statut là-bas le fait apparaître ici tout seul.

**Le contrôle de cohérence intégré :** la somme de la colonne B du pipeline doit être égale
à `Total prospects` (B4). Si elle est inférieure, un prospect est tombé dans un trou.

**Le graphique** — source `A8:B20`, type Colonnes, titre « Répartition des prospects ».

---

## Les décisions, et pourquoi

**Le délai dépend du statut — et la raison n'est pas le nombre de jours, c'est à qui
appartient le silence.**
`Contacté` = il n'a pas répondu, il ne t'a pas vu, tu n'existes pas encore : relancer à
3 jours n'est pas insister, c'est exister une deuxième fois, et le risque est nul.
`En discussion` = il a répondu, le silence est du temps dont il a besoin (budget,
décision, associé) : à 3 jours tu deviens le vendeur qui harcèle, à 7 tu es le
prestataire sérieux. **Plus la relation est engagée, plus on laisse de temps.**

**3 et 7 ne sont pas scientifiques** — et c'est exactement pour ça qu'ils vivent dans un
tableau et pas dans une formule. Un chiffre qui se discute doit être un chiffre qui se
change.

**0 plutôt qu'une case vide.** Une case vide, personne ne sait si c'est un oubli ou un
zéro. Un 0 avec l'en-tête qui l'explique, c'est un tableau qui se lit tout seul.

**ARRAYFORMULA plutôt que recopier vers le bas.** Avec une formule par ligne, une ligne
cassée au milieu de mille cesse de réfléchir **en silence**. Avec une seule formule, si
on la casse, **toute la colonne se vide d'un coup** : visible, bruyant, réparable en
trente secondes. *Entre une panne bruyante et une panne silencieuse, pour un produit
qu'on dépanne à distance, choisir toujours la bruyante.*

**Le gris compte plus que la protection.** L'avertissement peut être coupé pour cinq
minutes d'un clic ; la couleur, elle, ne se coche pas. Elle prévient AVANT le geste au
lieu de râler après.

---

## Les pièges rencontrés en construisant

### 1. Le fuseau horaire vide

`Paramètres régionaux → France` ne suffit pas : le **fuseau horaire** doit être mis sur
Paris. Tout repose sur « est-ce qu'on est après la date de relance ? ». Une feuille qui
se croit en Californie a neuf heures de retard.

### 2. Rien ne distingue une colonne calculée

Écraser une formule est **définitif et silencieux** : la cellule affiche une date qui a
l'air normale, mais la ligne a cessé de réfléchir et personne ne le sait.
→ Fond gris + protection en avertissement.

### 3. L'avertissement de protection ne dit pas pourquoi

Message générique de Google, et **la description saisie n'y apparaît pas** (vérifié). Il
peut en plus être coupé pour cinq minutes. Voir fiche SAV 1.

### 4. RECHERCHEV sur une cellule vide renvoie 0, pas du vide

C'est pour ça que la formule teste `=0`, et pour ça que le tableau de règles contient des
0 explicites.

### 5. `46271` — le format ne voyage pas avec la valeur

Rencontré **deux fois, pour deux causes différentes** : une colonne qui a **perdu** son
format en changeant de contenu, et une colonne qui n'en a **jamais eu** (feuille neuve).
**La date, c'est le nombre ; le format, c'est le costume — et le costume reste dans le
placard de départ.**
→ **Règle : chaque fois qu'une date arrive quelque part pour la première fois, vérifier
son format.** Ça reviendra sur le Dashboard.

### 5 bis. Le piège du format de date a frappé TROIS fois le même jour

Le 14/09, `46269` / `46271` est réapparu à trois endroits différents :

1. Dans `Prospects!H2`, après avoir recollé l'ARRAYFORMULA
2. Dans l'onglet `Relance`, quand il a été construit
3. Dans le nouvel onglet `📥 À trier`, colonne `Dernier contact`

La note du 09/09 disait « le format ne voyage pas avec la valeur ». C'est juste mais trop étroit.
Version complète :

→ **RÈGLE : une formule transporte la VALEUR, jamais le FORMAT. Dès qu'une formule ramène une
date dans une colonne neuve, cette colonne doit être formatée en Date. À chaque fois, sans
exception.**

C'est pour ça que le `Dashboard` n'est jamais touché : il ne transporte que des nombres. Mais
**tout onglet qui recopie une date l'est**, systématiquement.

→ **Réflexe à adopter : chaque fois que j'écris une nouvelle formule qui ramène une date, je
formate la colonne dans la foulée — avant même de tester.**

### 6. FILTER sans correspondance renvoie `#N/A`

Pour l'utilisatrice, n'avoir personne à relancer est la **bonne nouvelle du jour**. Un
outil qui affiche une erreur pour dire que tout va bien ne donne pas confiance.
→ `SIERREUR(… ; "Personne à relancer aujourd'hui ✅")`.

### 7. `SIERREUR` peut mentir

Il avale **toutes** les erreurs. Voir fiche SAV 3.
⚠️ Les deux `SIERREUR` du fichier n'ont pas le même rôle : celui de la colonne H masque
une vraie anomalie, celui de Relance traduit une situation normale que Sheets appelle
abusivement une erreur. Même fonction, intentions opposées.

### 8. `TRIER` n'existe pas

**Rencontré en vrai le 13/09**, trouvé grâce à la fiche SAV 3 écrite dix minutes plus tôt.
La famille des fonctions de tableau **ne se traduit pas** : `FILTER`, `SORT`, `UNIQUE`,
`QUERY`, `ARRAYFORMULA` restent en anglais, alors que `SI`, `RECHERCHEV`, `SIERREUR` et
`AUJOURDHUI` sont en français.
→ Cela **corrige le piège n°3 des notes du 09/09** : il ne faut pas lire « les noms de
fonctions se traduisent », mais **certaines fonctions ne se traduisent pas du tout**.

### 9. Le chiffre magique du tri

Le `8` de `SORT(… ; 8 ; …)` compte les colonnes **dans le résultat du FILTER**, pas dans
la feuille. Si la plage du FILTER change, ce 8 pointera ailleurs **sans rien dire**.

### 10. Les plages fermées finissent par mentir

`$A$2:$B$6` a suffi tant qu'il y avait cinq statuts. En en ajoutant deux, un statut hors
plage n'aurait pas été trouvé → `SIERREUR` → 0 → **ce prospect n'aurait jamais été
relancé**, sans erreur, sans rien.
→ Écrire `$A$2:$B` et `Paramètres!A2:A`, **sans numéro de fin**.

### 11. La vue filtrée choisit sa plage toute seule, et elle la choisit trop petite

À la création, Sheets a proposé `A1:J5` — la taille des données du moment. La vue
n'aurait **jamais regardé au-delà de la ligne 5** : vingt-cinq prospects collés, vingt
invisibles, aucun message.
→ Corriger la plage à la main dans la barre de la vue : `A1:J1000`.

### 12. « (Vides) » ramène aussi les 995 lignes vierges

Cocher (Vides) sur le statut fait apparaître toutes les lignes vides de la feuille : « 996
sur 999 lignes affichées ». Inutilisable.
→ Parade : ajouter un **second filtre** sur `Entreprise` → **N'est pas vide**. Les filtres
de plusieurs colonnes se combinent avec un ET.

### 13. Une insertion décale une colonne et pas sa voisine

En ajoutant deux statuts dans `Paramètres`, la colonne A a glissé et la colonne B est
restée : chaque statut a récupéré le délai de son voisin. `Contacté` donnait +7,
`À contacter` donnait +3 et s'allumait.
**Aucune erreur, aucune cellule rouge** — la formule marchait parfaitement, elle lisait
simplement la mauvaise case.
→ C'est **le piège n°4 du 09/09 dans une autre tenue** (suppression hier, insertion
aujourd'hui) : même famille, même silence. C'est visiblement le piège récurrent du projet.
→ **C'est le jeu de test qui l'a trouvé**, le jour même où il a été écrit.

### 14. Deux détails d'interface qui piègent

**La ligne ne disparaît pas tout de suite** quand on change le statut dans la vue : Google
évite de faire s'évaporer la ligne sous le curseur. Elle part quand on ré-applique le
filtre ou qu'on rouvre la vue. L'acheteuse posera la question. Voir fiche SAV 4.

**Le bouton « Ajouter 1000 lignes en bas »** apparaît dès que la vue est vide. Il n'a rien
à voir avec le tri : il double la taille de la feuille. Voir fiche SAV 5.

**Et le menu a bougé :** « Vues filtrées » n'existe plus sous ce nom. Pour rouvrir une vue
enregistrée : `Données → Modifier la vue ▸`.

---

### 15. Le statut vide n'est pas le statut « À trier »

Le pipeline affichait `À trier = 0` pendant que le compteur du haut affichait `1`. Et la
somme du pipeline faisait 4 au lieu de 5 : **un prospect manquait à l'appel**.

Cause : une ligne sans statut n'est comptée par aucun `NB.SI` sur un libellé. Elle existe,
mais aucune case du tableau de bord ne la réclame.

Correctif : une ligne `Sans statut` écrite en dur, avec son propre compteur.

→ **Règle générale : un tableau de bord doit additionner au total. Si la somme des parties
est inférieure au tout, il existe une catégorie qu'on a oublié de nommer.**

### 16. Ne jamais rien écrire sous une formule qui grandit

La ligne `Sans statut` a été placée **au-dessus** de la liste dynamique, pas en dessous.

Si elle était en dessous, le jour où un statut est ajouté dans `Paramètres`, le `FILTER`
descendrait d'un cran et écraserait la ligne — ou pire, renverrait `#REF!` et le bloc
entier disparaîtrait.

Même famille que le piège 10 (les plages fermées) : **tout ce qui grandit a besoin de vide
en dessous de lui.**

### 17. Un affichage incohérent se recharge avant de se réparer

Les lignes 2 à 5 de `Prospects` étaient invisibles. Pas de filtre dans le menu `Données`.
Pas d'« Afficher les lignes » dans le clic droit. Forcer la hauteur à 21 px : aucun effet.

Ce n'était pas la feuille. C'était un **reste d'affichage de vue filtrée resté coincé dans
le navigateur**. `F5` a tout remis en place.

→ **Règle : quand un affichage de Sheets est incohérent, on recharge la page AVANT de
chercher à réparer.** Dix minutes ont été perdues à réparer quelque chose qui n'était pas
cassé.

### 18. Le coussin du graphique ne crée pas de trous — vérifié

La plage du graphique est `A8:B20` alors que le pipeline ne fait que 8 lignes. On
pouvait craindre 12 colonnes vides à droite.

**Vérifié sur écran : l'axe affiche exactement 8 étiquettes, de `Sans statut` à `Perdu`.**
Un graphique Sheets ignore les lignes dont l'étiquette est vide. Le coussin est donc gratuit
— et il garantit qu'un statut ajouté plus tard entrera dans le graphique tout seul.

À l'inverse, une plage collée au plus juste (`A8:B15`) aurait exclu ce futur statut **sans
rien signaler**.

---

### 19. 🔴 Supprimer la LIGNE 2 tue tout le système, en silence

**Le piège le plus grave du produit. Trouvé le 14/09, en préparant la copie de livraison.**

Après avoir supprimé le jeu de test — `clic droit → Supprimer les lignes` sur les lignes 2 à 6 —
`H2` et `I2` étaient **vides**. Plus une seule formule.

Pourquoi : `ARRAYFORMULA` vit dans la cellule **H2**, donc **dans la ligne 2**. Supprimer la ligne
supprime le moteur. Le reste de la feuille est intact — validation, protection, gris, mise en
forme conditionnelle : tout survit. **Seules les deux formules disparaissent.**

**Et voilà comment ça ment.** Les six points de contrôle passaient tous au vert :

- `Relance` affichait « Personne à relancer aujourd'hui ✅ » → faux, la formule n'avait rien à lire
- `Dashboard` affichait 0 partout → normal dans un fichier vide, donc invisible
- Menus déroulants, protection, graphique, vue filtrée : tous intacts

**Le produit était mort et tout avait l'air parfait.** C'est la fiche de SAV 3 en vrai : *ce n'est
pas que tout va bien, c'est que la formule est cassée.*

**Seul le test vivant l'a vu** — taper une ligne et vérifier que l'orange s'allume. C'est l'étape
que tout le monde saute.

→ **RÈGLE : on ne supprime JAMAIS la ligne 2. On efface son contenu.**
`Sélectionner A2:G2 → Suppr`, jamais `clic droit → Supprimer la ligne`.

→ **Et ça vaut surtout pour l'acheteuse.** Le jour où elle fera le ménage dans son fichier, elle
fera exactement ce geste. **Ça doit être en gros dans le mode d'emploi**, et c'est la fiche de
SAV 8.

→ Même famille que les pièges 10 et 16 : **tout ce qui grandit part d'une cellule, et cette
cellule est fragile.**

*Piste de durcissement à étudier (offre 1 v2) : déplacer les ARRAYFORMULA en ligne 1, en leur
faisant écrire l'en-tête elles-mêmes — personne ne supprime la ligne 1.*

---

### 20. 🔴 `Créer une copie` ne conserve PAS les vues filtrées

**Trouvé le 14/09, en testant le fichier que l'acheteuse reçoit réellement.**

Fait établi sur les trois fichiers :

| Fichier | Vue `🔍 À trier` |
|---|---|
| Master | ✅ présente |
| LIVRAISON (copie du master) | ❌ perdue |
| Copie de LIVRAISON (via `/copy`) | ❌ perdue |

Tout le reste survit : validation, protection, gris, mise en forme conditionnelle, graphique,
formules. **Seules les vues filtrées disparaissent.** Et rien ne le signale : le menu
`Données → Modifier la vue ▸` cesse simplement d'exister.

→ **Une vue filtrée ne peut pas faire partie d'un produit qu'on livre par copie.** Ce n'est pas
réparable, c'est une limite de Google.

**La correction — et elle rend le produit meilleur.** L'onglet `📥 À trier` devient une feuille
normale avec **une seule formule**, exactement comme `Relance` :

```
=SIERREUR(FILTER(Prospects!A2:G;(Prospects!A2:A<>"")*((Prospects!F2:F="À trier")+(Prospects!F2:F="")));"Rien à trier ✅")
```

`*` = ET · `+` = OU. Le `Prospects!A2:A<>""` est obligatoire : sans lui, les milliers de lignes
vides remontent (c'est le piège 12).

**Ce qu'on y gagne :**

- La vue filtrée était **la seule pièce qui ne respectait pas la règle d'architecture** (« les
  autres onglets ne stockent rien, ils regardent »). Elle s'est cassée toute seule.
- **Les fiches de SAV 4 et 5 deviennent sans objet** — elles décrivaient toutes les deux des
  bizarreries de la vue filtrée. Deux questions client qui n'existeront jamais.
- Une formule dans une cellule survit à tout.

**Ce qu'on y perd :** l'acheteuse voit sa pile dans un onglet, mais change le statut dans
`Prospects`. En pratique les nouveaux prospects arrivent en bas, donc ils sont groupés.

→ **RÈGLE GÉNÉRALE : ce qui vit dans une cellule voyage. Ce qui vit dans un réglage de
l'interface ne voyage pas.** À vérifier pour toute nouvelle pièce du produit.

---

## Le réflexe de dépannage : enlever le masque

Quand un `SIERREUR` cache quelque chose, on le retire temporairement pour voir le vrai
visage de l'erreur.

C'est LE geste à enseigner au client : *« ça n'affiche rien » → enlève le SIERREUR et
dis-moi ce que tu vois.*

---

## Fiches de SAV déjà écrites

**1 — « Un message d'avertissement apparaît quand je tape quelque part. »**
Tu es dans une colonne calculée (les grises). Sors de là : la feuille fait le travail à ta
place. Si tu passes outre, tu effaces la formule définitivement.

**2 — « Mes dates affichent des nombres comme 46271. »**
Ce ne sont pas des erreurs, c'est le nombre de jours depuis l'origine du tableur : la
colonne a perdu son format. Sélectionne-la, puis `Format → Nombre → Date`.

**3 — « L'onglet Relance dit "personne à relancer" alors que j'ai des lignes oranges. »**
Ce n'est pas que tout va bien : la formule est cassée. Enlève le `SIERREUR` de la formule
en A2 et regarde l'erreur réelle.

**4 — ⚠️ SANS OBJET depuis le 14/09** *(la vue filtrée a été remplacée par l'onglet `📥 À trier`, voir piège 20)*
« J'ai validé un prospect mais il est toujours dans ma pile à trier. »
Normal : la vue ne se réévalue pas pendant que tu écris dedans, sinon la ligne
s'évaporerait sous ton curseur. Ferme la vue et rouvre-la, il sera parti.

**5 — ⚠️ SANS OBJET depuis le 14/09** *(même raison, voir piège 20)*
« Ma pile à trier est vide et Google me propose d'ajouter 1000 lignes. »
Une pile vide est une bonne nouvelle : tout est trié. Ne clique pas sur ce bouton, il
ajouterait mille lignes vides à ta feuille. *(Le compteur « 0 sur 999 » a l'air d'un
échec ; on ne peut pas y afficher de message rassurant comme sur l'onglet Relance — une
vue filtrée n'accepte pas de texte personnalisé.)*

**6 — « Des lignes ont disparu de ma feuille et je ne trouve aucun filtre. »**
Recharge la page (`F5`) avant toute chose. C'est presque toujours un reste d'affichage
d'une vue filtrée, pas un problème dans tes données. Ne touche à rien tant que tu n'as pas
rechargé.

**7 — « Les chiffres de mon pipeline ne font pas le total affiché en haut. »**
C'est le contrôle de cohérence qui parle. Regarde la ligne `Sans statut` : un prospect est
entré sans qu'on lui donne de statut. Ouvre `Prospects`, trouve-le, donne-lui un statut, et
la somme redevient juste.

**8 — « Mon fichier ne s'allume plus, plus rien ne se calcule. »**
Tu as probablement supprimé la ligne 2 en faisant du ménage. Les deux colonnes calculées
(Prochaine relance, À relancer) vivent dans cette ligne : la supprimer efface le moteur.
**Pour vider ton fichier : sélectionne les cellules et appuie sur Suppr. Ne supprime jamais la
ligne.** Pour réparer, recopie les deux formules en H2 et I2 (elles sont dans le mode d'emploi),
puis remets la colonne H au format Date.

---

## Reste à construire

- [x] Onglet **Dashboard** avec les 3 compteurs du haut et le pipeline
- [x] Compteur « X prospects à trier » (la vue de tri étant cachée dans un menu)
- [x] Graphique de répartition
- [ ] Vérifier l'orange sur un écran de téléphone (le pâle disparaît — note du 09/09)
- [ ] **Supprimer le jeu de test** (Test, Test 2, Test 3, Test 4, Test 5) avant livraison
- [ ] Écrire le mode d'emploi (les 7 fiches de SAV en sont le noyau)
- [ ] Décider le prix de l'offre 1
- [ ] Commiter + pousser ce fichier depuis VS Code
- [ ] Rouvrir le fichier à froid, en se mettant à la place de l'acheteuse qui l'ouvre pour
      la première fois : est-ce qu'elle sait quoi faire en 10 secondes sans explication ?

---

## Ce qui ne doit jamais entrer dans la promesse de l'offre 1

Les chiffres de la démo Caen (25 leads, 2 minutes, 2,37 $, ~0,10 $/lead) appartiennent au
**flux n8n + Apify, qui est l'offre 2**. L'offre 1, c'est le fichier : il organise le suivi,
il n'alimente pas la liste. Mélanger les deux, c'est vendre une promesse qu'on ne tient pas.
