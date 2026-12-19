# Optimiseur de Découpe SINDEN — Manuel d'utilisation

**Langue:** [English](./MANUAL.md) | [Español](./MANUAL.es.md) | [Português](./MANUAL.pt.md) | **Français** | [Deutsch](./MANUAL.de.md) | [Italiano](./MANUAL.it.md)

_Guide complet de chaque écran, bouton, case, avertissement et paramètre_

## Sommaire

- [1. Espace de travail et démarrage rapide](#primeros-pasos) — Organisation des 3 colonnes, séparateurs redimensionnables, unités et premier plan de découpe.
- [2. Barre supérieure et menu principal](#barra-superior) — Chaque bouton de l'en-tête et toutes les actions du menu à trois points (⋮).
- [3. Tableaux Pièces et Panneaux](#tablas-entradas) — Saisie rapide, cases d'activation, réorganisation, colonnes masquées (+N) et menus par ligne.
- [4. Panneau Options de coupe](#opciones-corte) — Trait de scie (kerf) et les 6 interrupteurs enregistrés dans chaque projet.
- [5. Avertissements, couleurs de lignes et validation](#avisos-y-colores) — Signification de chaque couleur, triangle d'alerte, icône et bandeau — avant et après le calcul.
- [6. Plan de découpe et cadenas de plans](#visor-y-candados) — Zoom, déplacement, Tout voir, rotation, palettes et verrouillage par cadenas avant de recalculer.
- [7. Résumé et Séquence de coupes guidée](#resumen-y-cortes) — Comprendre les indicateurs de rendement, le détail des chutes et les coupes guidées étape par étape.
- [8. Fenêtre Paramètres](#configuracion) — Référence détaillée des onglets Général, Optimisation et Performances.
- [9. Import, Export et Étiquettes QR](#importar-exportar-etiquetas) — Importation Excel/CSV, fiches d'atelier PDF/PNG/SVG/Excel et impression d'étiquettes QR calibrées.
- [10. Raccourcis clavier, confidentialité et mises à jour](#atajos-y-soporte) — Tous les raccourcis clavier, fonctionnement 100 % hors ligne, journal de diagnostic et mises à jour.

---

<a id="primeros-pasos"></a>
## 1. Espace de travail et démarrage rapide

_Organisation des 3 colonnes, séparateurs redimensionnables, unités et premier plan de découpe._

L'Optimiseur de Découpe SINDEN calcule des plans de découpe 2D en coupes droites (guillotine) pour les matériaux en panneaux (bois, MDF, mélaminé, acrylique, verre, métal) 100 % hors ligne sur votre ordinateur. Chaque projet est enregistré en interne en millimètres (mm), tout en vous permettant de travailler librement en millimètres (mm), centimètres (cm) ou pouces (in).

> **Espace de travail en trois colonnes avec séparateurs ajustables** — À gauche : Pièces, Panneaux et Options de coupe. Au centre : Plan de découpe interactif. À droite : Résumé et Séquence de coupes.

| Zone | Contenu | Comment l'ajuster |
| --- | --- | --- |
| Colonne gauche (Données) | Panneaux repliables pour Pièces, Panneaux et Options. | Faites glisser le séparateur vertical entre la gauche et le centre. Double-cliquez dessus (ou appuyez sur Entrée lorsqu'il est sélectionné) pour réinitialiser. |
| Colonne centrale (Plan de découpe) | Barre d'outils, plans de panneaux à l'échelle, cotes, étiquettes, chutes et mise en évidence de la coupe active. | Conserve toujours une largeur minimale visible afin que le plan ne disparaisse jamais. |
| Colonne droite (Résultats) | Panneaux repliables pour Résumé (onglets Total / Paramètres) et Séquence de coupes. | Faites glisser le séparateur vertical entre le centre et la droite. La largeur des colonnes est mémorisée automatiquement. |

- Démarrage en 3 étapes : (1) Saisissez le format de vos panneaux bruts dans Panneaux, (2) Saisissez les pièces à débiter dans Pièces, (3) Cliquez sur le bouton vert Calculer dans la barre supérieure.
- Envie d'essayer immédiatement ? Cliquez sur Charger un cas d'exemple dans la zone centrale vide pour ouvrir un projet de démonstration de 40 pièces.
- Une nouvelle installation démarre en anglais et en mm par défaut. Votre langue et l'unité choisie (mm, cm ou in) sont ensuite mémorisées à chaque ouverture.

> [!TIP]
> **Travailler en pouces (in):** Lorsque les pouces sont sélectionnés dans Paramètres, vous pouvez saisir des nombres décimaux (24.5 ou 0.125) ou des fractions (24 1/2, 24-1/2, 3/8, 5/16"). Les fractions sont converties automatiquement en quittant la cellule, et les surfaces du Résumé s'affichent en in² et ft².

---

<a id="barra-superior"></a>
## 2. Barre supérieure et menu principal

_Chaque bouton de l'en-tête et toutes les actions du menu à trois points (⋮)._

> **Disposition de la barre supérieure** — À gauche : Nom du projet et actions principales. À droite : Annuler/Rétablir, Langue, Thème, Paramètres, Manuel (?) et Menu principal (⋮).

### Boutons de la barre supérieure

| Bouton / Contrôle | Description |
| --- | --- |
| **Calculer (vert)** | Lance l'optimisation complète depuis zéro avec toutes les pièces actives, les panneaux actifs, les options et les paramètres. Si des plans sont verrouillés par cadenas, une confirmation est demandée avant de les déverrouiller. |
| **Recalculer (N libres)** | Actif uniquement lorsqu'au moins un plan de découpe est verrouillé par cadenas. Conserve les plans verrouillés intacts et réoptimise seulement les pièces restantes sur les plans libres. |
| **Enregistrer / Enregistrer sous…** (`Ctrl+S / Ctrl+Maj+S`) | Enregistre le projet au format ouvert .json (pièces, panneaux, options de coupe, paramètres d'optimisation et dernier calcul). Un point à côté du nom signale des modifications non enregistrées. Cliquez sur la flèche pour Enregistrer sous… |
| **Annuler** (`Ctrl+Z`) | Annule la dernière modification du projet (jusqu'à 100 étapes), y compris la saisie de cellules, le réordonnancement de lignes, les importations, le vidage de tableau et Nouveau projet vierge. |
| **Rétablir** (`Ctrl+Y / Ctrl+Maj+Z`) | Réapplique une modification précédemment annulée. |
| **Langue (FR / EN / ES)** | Bascule instantanément toute l'interface, les textes du plan, les exports et ce manuel entre les langues installées. |
| **Thème (Clair / Sombre / Windows)** | Alterne entre le mode Clair, le mode Sombre ou le suivi automatique du thème Windows. |
| **Paramètres (engrenage)** | Ouvre la fenêtre Paramètres (Unités, ordre des dimensions, décimales, règles d'optimisation, placement des pièces, rognage et cœurs CPU). |
| **Manuel d'utilisation (?)** (`F1`) | Ouvre ce manuel intégré hors ligne à tout moment. |
| **Menu principal (⋮)** | Regroupe les actions de fichier, import/export, étiquettes, diagnostic, mises à jour et soutien. |

| Option du menu (⋮) | Fonction |
| --- | --- |
| Nouveau projet vierge | Vide le projet en cours pour repartir de zéro. Demande confirmation en cas de modifications non enregistrées, et reste annulable avec Ctrl+Z. |
| Ouvrir un projet (Ctrl+O) | Ouvre un fichier projet SINDEN .json enregistré et restaure pièces, panneaux, options, paramètres d'optimisation et dernier résultat (réinitialise l'historique d'annulation). |
| Importer (CSV / Excel)… | Ouvre l'assistant d'importation depuis Excel (.xlsx), CSV/TSV ou collage direct depuis Excel vers Pièces ou Panneaux. |
| Exporter… | Ouvre la fenêtre d'export pour générer des rapports PDF, images PNG, vecteurs SVG ou classeurs Excel (.xlsx). |
| Imprimer les étiquettes de pièces | Ouvre le générateur d'étiquettes adhésives avec code QR (planches PDF + page de test de calibrage à 100 %). |
| Manuel d'utilisation (F1) | Ouvre ce manuel intégré. |
| Signaler un problème | Exporte un fichier texte local de diagnostic (dernières actions et erreurs techniques) pour aider à résoudre un incident. Rien n'est envoyé automatiquement sur Internet. |
| À propos | Affiche la version du logiciel, les informations de licence et le bouton Rechercher des mises à jour (interroge GitHub uniquement lorsque vous cliquez dessus). |
| ♥ Soutenir le projet | Ouvre une courte fenêtre de remerciement avec un lien de don volontaire via PayPal (s'ouvre dans votre navigateur). Toutes les 100 ouvertures, un rappel discret vous invite à soutenir le projet sans bloquer votre travail. |

---

<a id="tablas-entradas"></a>
## 3. Tableaux Pièces et Panneaux

_Saisie rapide, cases d'activation, réorganisation, colonnes masquées (+N) et menus par ligne._

Les tableaux Pièces et Panneaux fonctionnent comme une feuille de saisie rapide. Appuyez sur Entrée pour passer facilement à la cellule suivante ; sur la dernière ligne, Entrée ajoute automatiquement une nouvelle ligne. Le badge dans l'en-tête de chaque panneau indique le total d'unités actives (somme des quantités des lignes cochées et valides).

| Colonne / Contrôle | Emplacement | Fonction |
| --- | --- | --- |
| Case d'en-tête | Pièces et Panneaux | Coche ou décoche toutes les lignes du tableau en un seul clic. |
| Case de ligne | Pièces et Panneaux | Inclut (cochée) ou exclut temporairement (décochée) la ligne du calcul sans la supprimer. Les lignes désactivées n'affichent aucune couleur de résultat. |
| Long. / Larg. | Pièces et Panneaux | Cotes dans l'unité active (mm, cm ou in). L'ordre peut être inversé en Largeur × Longueur dans Paramètres. Accepte le point ou la virgule décimale, ainsi que les fractions en pouces. |
| Qté (Quantité) | Pièces et Panneaux | Nombre entier (minimum 1). Survolez ou sélectionnez le champ pour afficher les flèches haut/bas, ou utilisez les touches ↑ / ↓. La molette de la souris est bloquée pour éviter toute modification accidentelle. |
| Prio. (Priorité) | Pièces uniquement (si activé) | Entier de 1 à 99 où 1 correspond à la priorité LA PLUS ÉLEVÉE (pièce placée en premier sur les premiers panneaux). Utilise les mêmes flèches haut/bas. |
| Étiquette | Pièces uniquement (si activé) | Nom personnalisé (ex. Côté gauche, Porte A) affiché sur le plan, la séquence de coupes, les exports et les étiquettes QR. |
| Matériau | Pièces et Panneaux (si activé) | Nom du matériau avec saisie semi-automatique basée sur les valeurs du projet. Les pièces sont placées UNIQUEMENT sur des panneaux portant exactement le même matériau. |
| Chants | Pièces uniquement (si activé) | Sélecteur de placage de chants sur 4 bords (Haut, Droit, Bas, Gauche). Dessiné par des traits épais sur le plan, les PDF et les étiquettes QR. |
| Fil | Pièces uniquement (si activé) | Détermine si la pièce peut pivoter de 90° : Libre (rotation autorisée), Selon la longueur (fil horizontal) ou Selon la largeur (fil vertical). |

### Boutons d'action des tableaux et des lignes

| Bouton / Contrôle | Description |
| --- | --- |
| **Ajouter une ligne (+)** | Ajoute une nouvelle ligne vide au bas du tableau Pièces ou Panneaux. |
| **Import rapide** | Ouvre la fenêtre Importer en ciblant directement ce tableau (Pièces ou Panneaux). |
| **Vider le tableau (corbeille)** | Supprime toutes les lignes du tableau après une boîte de confirmation indiquant le nombre de lignes concernées. Toujours annulable avec Ctrl+Z. |
| **Poignée de glissement** | Glissez verticalement pour réorganiser les lignes. Vous pouvez aussi utiliser Monter / Descendre dans le menu de ligne. |
| **Dupliquer la ligne** | Crée une copie identique juste en dessous (dans le menu ⋮ de chaque ligne). |
| **Inverser Long. ↔ Larg.** | Échange la longueur et la largeur de la ligne en un clic (dans le menu ⋮ de chaque ligne). |

> [!NOTE]
> **Colonnes masquées (indicateur +N) lorsque la colonne gauche est étroite:** Chaque ligne reste toujours proprement sur une seule rangée. Si vous réduisez la largeur de la colonne gauche avec plusieurs options actives, les colonnes se masquent dans cet ordre : Fil → Chants → Étiquette → Matériau → Priorité (la case, Long., Larg. et Qté ne sont jamais masquées). Un badge +N apparaît dans l'en-tête ainsi qu'un petit point sur chaque ligne (mis en surbrillance lorsqu'un champ masqué contient une valeur). Cliquez sur ce point ou sur le menu ⋮ de la ligne pour modifier les champs masqués sans élargir le panneau.

---

<a id="opciones-corte"></a>
## 4. Panneau Options de coupe

_Trait de scie (kerf) et les 6 interrupteurs enregistrés dans chaque projet._

Le panneau Options, en bas de la colonne gauche, regroupe les règles de débit enregistrées dans chaque fichier projet.

> **Chants (4 côtés) et Sens du fil** — Chants indique quels bords reçoivent un placage de chant ; Sens du fil verrouille l'orientation de la pièce par rapport au fil du panneau.

| Option | Par défaut | Effet |
| --- | --- | --- |
| Trait de scie (kerf) | 0 mm | Épaisseur de matière enlevée par la lame à chaque passe de scie (ex. 3 mm ou 1/8 in). Stockée en mm et convertie dans votre unité active. |
| Tout placer sur un panneau | Désactivé | Limite l'optimisation à 1 seul panneau au maximum. Les pièces qui ne tiennent pas sur cet unique panneau sont signalées comme non placées. |
| Étiquettes de pièces | Désactivé | Affiche la colonne Étiquette dans Pièces pour nommer chaque élément et retrouver ces noms sur les plans, exports et étiquettes QR. |
| Matériaux | Désactivé | Affiche la colonne Matériau dans Pièces et Panneaux. Chaque matériau est optimisé séparément et indiqué à côté du titre de chaque panneau. |
| Chants | Désactivé | Affiche le sélecteur de chants sur 4 bords dans Pièces afin de repérer les chants plaqués sur le plan, les PDF et les étiquettes. |
| Sens du fil | Désactivé | Affiche la colonne Fil dans Pièces (Libre / Selon la longueur / Selon la largeur). Les pièces à fil fixe ne pivotent pas à contre-fil du panneau. |
| Priorité des pièces | Désactivé | Affiche la colonne Prio. (1 = plus haute, 99 = plus basse). Désactivé, toutes les pièces ont la même priorité et le moteur principal le plus rapide (PackingSolver) est utilisé. Activé avec des priorités différentes, le moteur place d'abord la priorité 1 puis comble les espaces restants. |

> [!WARNING]
> **Convention de priorité (1 = en premier):** Plus le chiffre est petit, PLUS la priorité est haute : les pièces de priorité 1 sont placées en premier sur les premiers panneaux, puis 2, 3, etc. Laissez Priorité des pièces désactivée si vous n'avez pas besoin d'imposer un ordre particulier, car à priorité égale le moteur principal obtient le meilleur rendement matière.

---

<a id="avisos-y-colores"></a>
## 5. Avertissements, couleurs de lignes et validation

_Signification de chaque couleur, triangle d'alerte, icône et bandeau — avant et après le calcul._

> **États visuels des lignes dans le tableau Pièces** — Avertissement avant calcul (bordure pointillée) comparé aux couleurs après calcul (vert, ambre, rouge ou neutre si désactivée).

### Signification des icônes et états de ligne

| Bouton / Contrôle | Description |
| --- | --- |
| **Avertissement avant calcul (bordure pointillée + triangle jaune)** | Apparaît en direct AVANT de cliquer sur Calculer lorsqu'une pièce active présente un problème évident : cote vide ou nulle, aucun panneau actif de ce matériau, ou pièce trop grande pour la zone utile des panneaux (en tenant compte de la rotation, du fil et du rognage). Survolez l'icône pour lire le motif exact. Le calcul reste autorisé. |
| **Ligne verte (toutes placées, ex. 4/4)** | Tous les exemplaires demandés de cette pièce ont été placés dans le calcul actuel. |
| **Ligne ambre (placement partiel, ex. 2/4)** | Seule une partie des exemplaires a pu être placée. Survolez ou consultez la note en ligne pour voir le motif. |
| **Ligne rouge (aucune placée, ex. 0/4)** | Aucun exemplaire de cette pièce n'a pu être placé. Survolez la ligne ou cliquez sur l'alerte du Résumé pour voir la cause. |
| **Barre de progression et bouton Annuler** | S'affiche sous la barre supérieure pendant l'optimisation avec l'avancement (%) et le nombre de cœurs actifs. Annuler stoppe proprement le calcul sans perdre votre dernier résultat valide. |

| Motif de pièce non placée | Cause | Comment corriger |
| --- | --- | --- |
| Plus grande que tous les panneaux | La pièce dépasse la zone utile de chaque panneau actif (après déduction du rognage haut/bas/gauche/droite et en respectant le sens du fil). | Ajoutez un panneau plus grand, réduisez le rognage dans Paramètres ou autorisez la rotation (Fil = Libre). |
| Aucun panneau pour ce matériau | L'option Matériaux est active et aucun panneau actif ne porte exactement le même nom de matériau. | Ajoutez un panneau actif avec ce matériau ou corrigez une différence d'orthographe. |
| Ne tient pas sur un seul panneau | L'option Tout placer sur un panneau est activée et le panneau est plein. | Désactivez Tout placer sur un panneau dans Options ou réduisez les quantités. |
| Plus aucun panneau disponible | Tous les panneaux saisis dans le tableau Panneaux ont déjà été utilisés. | Augmentez la quantité (Qté) de vos panneaux dans le tableau Panneaux. |

> [!NOTE]
> **Pourquoi les couleurs disparaissent dès que vous modifiez une donnée:** Dès que vous modifiez une pièce, un panneau, une option ou un paramètre d'optimisation, toutes les couleurs vert/ambre/rouge s'effacent aussitôt et le Plan / Résumé signalent que les données ont changé. Vous ne risquez ainsi jamais de confondre un ancien calcul avec vos nouvelles saisies. Cliquez sur Calculer pour actualiser.

Astuce : lorsque le haut du panneau Résumé affiche l'alerte « N pièces n'ont pas été placées », cliquez sur n'importe quelle pièce de cette liste pour déplier automatiquement Pièces (s'il était réduit), faire défiler jusqu'à sa ligne et la mettre en évidence.

---

<a id="visor-y-candados"></a>
## 6. Plan de découpe et cadenas de plans

_Zoom, déplacement, Tout voir, rotation, palettes et verrouillage par cadenas avant de recalculer._

### Barre d'outils du plan de découpe

| Bouton / Contrôle | Description |
| --- | --- |
| **Verrouiller / Déverrouiller la vue** | Fige le zoom et le déplacement du canevas afin d'éviter tout mouvement involontaire. NE verrouille PAS les plans pendant le calcul (utilisez le cadenas de chaque panneau pour cela). |
| **Réinitialiser la vue** | Rétablit le zoom par défaut et recentre le plan du panneau. |
| **Tout voir** | Affiche tous les plans distincts en même temps dans une vue d'ensemble défilable. Cliquez sur une carte ou utilisez les flèches pour isoler un seul plan. |
| **Ajuster à la largeur** | Met le plan à l'échelle pour occuper proprement toute la largeur disponible de la fenêtre. |
| **Zoom avant (+) / Zoom arrière (−)** | Règle le grossissement. Vous pouvez aussi utiliser Ctrl + molette pour zoomer sur le curseur, ou la molette seule pour faire défiler les plans. |
| **Taille du texte (+ / −)** | Agrandit ou réduit la taille de police des cotes et étiquettes sur le dessin. |
| **Palette de couleurs** | Fait défiler les palettes de couleurs intégrées (adaptées aux modes clair et sombre). |
| **Afficher / Masquer les cotes** | Active ou masque les dimensions des pièces et les cotes extérieures rouges de débit. |
| **Afficher / Masquer les étiquettes** | Affiche ou masque les étiquettes sur le plan (pratique lorsque de nombreuses petites pièces sont regroupées). |
| **Pivoter la vue à 90°** | Fait pivoter l'affichage du panneau entre orientation horizontale et verticale. Toutes les cotes, étiquettes et mentions de chutes restent droites et lisibles. |
| **Export rapide** | Raccourci pour ouvrir la fenêtre Exporter (PDF, PNG, SVG, Excel). |
| **Étiquettes QR rapide** | Raccourci pour ouvrir la fenêtre d'impression d'étiquettes QR. |

> **Verrouiller des plans au cadenas et recalculer les plans libres** — Les plans verrouillés restent figés ; Recalculer réoptimise uniquement les pièces restantes sur les plans libres.

### Cadenas de plans (protéger les plans validés)

| Bouton / Contrôle | Description |
| --- | --- |
| **Plan libre** | Cliquez sur l'icône de cadenas ouvert sur une carte pour figer exactement ce plan de découpe. |
| **Plan verrouillé** | Protégé contre toute modification. Lorsque vous cliquez sur Recalculer (N libres) dans la barre supérieure, les plans verrouillés restent intacts et seules les autres pièces sont réoptimisées. |

> [!NOTE]
> **Panneaux identiques (badge ×N) et bandeau d'économie sans cadenas:** Lorsque Grouper les panneaux au plan identique est actif, les panneaux identiques sont réunis sur une seule carte avec un badge ×N (ex. ×3 signifie débiter ce plan exactement 3 fois). Après un Recalcul avec cadenas, SINDEN compare en arrière-plan avec une optimisation entièrement libre : si retirer les cadenas permettait d'économiser des panneaux ou une perte importante, un bandeau d'information s'affiche en haut pour vous laisser choisir entre garder vos cadenas ou cliquer sur Calculer depuis zéro.

---

<a id="resumen-y-cortes"></a>
## 7. Résumé et Séquence de coupes guidée

_Comprendre les indicateurs de rendement, le détail des chutes et les coupes guidées étape par étape._

La colonne de droite contient deux panneaux repliables : Résumé (avec les onglets Total et Paramètres) et Séquence de coupes.

| Indicateur du Résumé | Signification |
| --- | --- |
| Barre et badge d'utilisation (%) | Pourcentage de la surface totale de panneaux converti en pièces utiles par rapport aux chutes et pertes. |
| Panneaux utilisés | Nombre total de panneaux physiques nécessaires (en comptant les répétitions ×N). |
| Surface des pièces | Surface cumulée des pièces placées en mm², cm² ou in². Survolez pour voir l'équivalent en m² (ou ft² en pouces). |
| Surface des chutes / pertes | Surface de panneau non occupée par des pièces, détaillée ci-dessous en Chutes réutilisables (au-dessus de la chute minimale), Chutes étroites (pertes) et Trait de scie et rognage. |
| Nombre de coupes et Longueur de coupe | Nombre total de passes de scie guillotine et distance linéaire totale parcourue par la lame. |
| Pièces débitées | Nombre de pièces placées par rapport au total demandé (ex. 40 / 40). |
| Chutes générées | Nombre total de rectangles de chutes produits sur l'ensemble des panneaux. |

> **Séquence de coupes guidée étape par étape** — Sélectionner une ligne — ou cliquer sur Démarrer — met en surbrillance le trait pointillé #N directement sur le plan.

- Chaque ligne de la Séquence de coupes indique : # (numéro d'étape), Pièce (format de la bande ou pièce coupée), Coupe (axe et cote exacte depuis le bord) et Résultat (pièce ou chute obtenue).
- Cliquez sur n'importe quelle ligne du tableau pour afficher ce trait de coupe exact sur le plan central avec son repère #N.
- Cliquez sur Démarrer pour lancer le mode guidé pas à pas : une carte compacte présente la coupe en cours avec les boutons Précédent, Suivant et Arrêter, et passe automatiquement au panneau suivant une fois terminé.
- L'onglet Paramètres du Résumé donne un récapitulatif en lecture seule de l'unité, du trait de scie, du placement et des règles appliquées au calcul.

---

<a id="configuracion"></a>
## 8. Fenêtre Paramètres

_Référence détaillée des onglets Général, Optimisation et Performances._

| Onglet | Paramètre | Options et effet |
| --- | --- | --- |
| Général | Unité d'affichage et de saisie | Millimètres (mm), Centimètres (cm) ou Pouces (in). Le stockage interne est toujours exact en mm. L'unité choisie est mémorisée au redémarrage. En pouces, décimales et fractions (24 1/2, 3/8) sont acceptées. |
| Général | Ordre des dimensions | Longueur × Largeur ou Largeur × Longueur. Met à jour les colonnes des tableaux, les légendes du plan et les exports. |
| Général | Décimales affichées | 0, 1, 2 ou 3 décimales pour l'affichage des cotes et surfaces calculées (les champs de saisie conservent jusqu'à 4 décimales pour ne jamais tronquer vos valeurs). |
| Général | Langue | Change immédiatement la langue de l'interface et du manuel (anglais par défaut sur une nouvelle installation ; extensible à d'autres langues). |
| Général | Apparence (Thème) | Clair, Sombre ou Suivre le thème de Windows. |
| Optimisation | Grouper les panneaux au plan identique | Auto (regroupe les plans identiques avec ×N), Oui ou Non (affiche chaque panneau individuellement). |
| Optimisation | Priorité d'optimisation | Moins de pertes (privilégie moins de panneaux et de grandes chutes regroupées) ou Moins de coupes (privilégie des schémas plus simples avec moins de passes de scie). |
| Optimisation | Placement des pièces | Automatique (laisse la plus grande chute possible, quel que soit le côté), Tasser contre le grand côté (laisse une bande de chute sur toute la longueur opposée) ou Tasser contre le petit côté (laisse un grand bloc rectangulaire de chute sur le petit côté opposé). |
| Optimisation | Dimension minimale de chute | Plus petit côté qu'une chute doit mesurer pour être comptée comme chute réutilisable plutôt que comme perte étroite. |
| Optimisation | Rognage des bords (Haut / Bas / Gauche / Droite) | Marge délignée sur chaque bord des panneaux bruts avant le débit des pièces (utile pour les chants d'usine abîmés). Déduite automatiquement de la zone utile. |
| Performances | Cœurs CPU | Nombre de fils parallèles utilisés pendant le calcul (par défaut la moitié des cœurs disponibles). Davantage de cœurs testent plusieurs ordres simultanément sur les gros débits. |

> **Modes de placement des pièces (côtés physiques du panneau)** — Grand côté et Petit côté désignent toujours les bords physiques du panneau, même si vous pivotez l'affichage à l'écran.

> [!TIP]
> **Le placement des pièces ne consomme jamais de panneau supplémentaire:** Dans les trois modes (Automatique, grand côté et petit côté), le programme calcule d'abord le nombre de panneaux puis réorganise uniquement le panneau comportant le plus de chute de chaque matériau (et ses copies identiques ×N) : changer de mode ne change pas le nombre de panneaux. Le mode Automatique garde la plus grande chute ; avec la priorité « moins de coupes », les coupes passent d'abord.

Utilisez Rétablir les valeurs par défaut en bas à gauche de Paramètres pour revenir aux réglages d'origine.

---

<a id="importar-exportar-etiquetas"></a>
## 9. Import, Export et Étiquettes QR

_Importation Excel/CSV, fiches d'atelier PDF/PNG/SVG/Excel et impression d'étiquettes QR calibrées._

### Formats pris en charge

| Bouton / Contrôle | Description |
| --- | --- |
| **Importer (Excel .xlsx, CSV/TSV ou Coller)** | Choisissez la destination (Pièces ou Panneaux) et l'unité source (mm, cm ou in). Glissez-déposez un fichier ou collez directement des cellules depuis Excel. Les colonnes sont détectées automatiquement et ajustables dans l'aperçu. |
| **Exporter un rapport PDF** | PDF vectoriel prêt à imprimer : en-tête personnalisable, logo optionnel (PNG/JPG), page Résumé optionnelle, 1 / 2 / 4 / 6 panneaux par page, orientation (Auto / Paysage / Portrait), dessin en haut ou centré, taille du texte, tableaux de coupes, date et numérotation. |
| **Exporter une image PNG** | Image nette sur fond blanc du plan actif ou de tous les plans en résolution Normale (1600 px) ou Haute (2400 px). |
| **Exporter un vecteur SVG** | Plan vectoriel redimensionnable du plan actif ou de tous les plans, idéal pour la CAO, les logiciels vectoriels ou l'impression grand format sans perte. |
| **Exporter en Excel (.xlsx)** | Classeur mis en forme contenant jusqu'à 3 feuilles au choix : Résumé général, Pièces et panneaux, et Séquence numérotée des coupes et chutes. |
| **Imprimer les étiquettes de pièces (PDF QR)** | Génère une étiquette par pièce débitée avec code QR vectoriel, dimensions, numéro de panneau, matériau, schéma des chants et ordre de fabrication optionnel. |
| **Page de test de calibrage (100 %)** | Disponible avant même le premier calcul. Imprime la grille d'étiquettes avec repères d'angle et règles physiques exactes de 100 mm × 50 mm. |

> [!NOTE]
> **Importer dans un tableau déjà rempli : Fusionner ou Remplacer:** Si le tableau cible contient déjà des lignes, cliquer sur Importer vous demande si vous souhaitez Fusionner (ajouter les nouvelles lignes à la suite), Remplacer (effacer les lignes existantes et ne garder que l'import) ou Annuler. Toutes les colonnes supplémentaires détectées (Étiquettes, Matériaux, Chants, Fil, Priorité) s'activent automatiquement, et l'import complet s'annule en un coup avec Ctrl+Z.

> **Calibrer vos planches d'étiquettes avec la Page de test (100 %)** — Imprimez à l'échelle 100 % (Taille réelle), superposez la page de test sur votre planche adhésive face à une lumière et réglez le décalage X/Y par pas de 0,5 mm.

- Les formats prédéfinis incluent 7 planches standard A4 et Letter type Avery (3×7, 3×8, 2×7, 2×4, 3×10, 2×5, Letter 3×7) ainsi qu'une grille entièrement Personnalisée.
- Cliquez sur n'importe quelle case dans le schéma de la première planche pour commencer l'impression à l'étiquette #N (afin de réutiliser des planches déjà entamées sans gaspillage).
- Choisissez l'ordre des étiquettes : Panneau par panneau, Par pièce, Par matériau ou Par taille.
- Votre décalage d'imprimante X/Y (en mm, valeurs négatives acceptées) est enregistré automatiquement sur votre ordinateur.

---

<a id="atajos-y-soporte"></a>
## 10. Raccourcis clavier, confidentialité et mises à jour

_Tous les raccourcis clavier, fonctionnement 100 % hors ligne, journal de diagnostic et mises à jour._

| Raccourci | Action |
| --- | --- |
| F1 | Ouvrir ou fermer ce Manuel d'utilisation. |
| Ctrl + S | Enregistrer le projet actuel (ou ouvrir Enregistrer sous… s'il est nouveau). |
| Ctrl + Maj + S | Enregistrer le projet dans un nouveau fichier .json. |
| Ctrl + O | Ouvrir un fichier projet .json existant. |
| Ctrl + Z | Annuler la dernière modification du projet (jusqu'à 100 étapes). |
| Ctrl + Y  ou  Ctrl + Maj + Z | Rétablir une modification annulée. |
| Ctrl + Molette | Zoomer ou dézoomer le plan de découpe centré sur le curseur. |
| Molette (sur le plan) | Faire défiler fluidement les plans de découpe. |
| Entrée (dans les tableaux) | Passer à la cellule suivante ; sur la dernière ligne, ajouter une nouvelle ligne. |
| Flèches ↑ / ↓ (Qté / Prio.) | Augmenter ou diminuer la valeur entière de 1. |
| Échap | Fermer toute fenêtre modale ou menu déroulant ouvert. |

> [!NOTE]
> **100 % hors ligne et respect de la vie privée:** Tous les calculs de découpe, importations, exports PDF/Excel et créations d'étiquettes QR s'exécutent localement sur votre PC. Rien n'est envoyé dans le cloud. L'application se connecte à Internet UNIQUEMENT lorsque vous cliquez explicitement sur Rechercher des mises à jour (dans À propos) ou Faire un don via PayPal (qui ouvre votre navigateur).

| Outil d'assistance | Emplacement | À savoir |
| --- | --- | --- |
| Exporter le journal de diagnostic | Menu principal (⋮) → Signaler un problème | Enregistre un fichier texte brut sur votre PC contenant les dernières actions d'interface et erreurs techniques. Il exclut les étiquettes et noms de projet, mais inclut les cotes des calculs récents : vérifiez-le avant de le partager. |
| Rechercher des mises à jour | Menu principal (⋮) → À propos | Vérifie sur la page officielle publique GitHub Releases si un installateur Windows signé plus récent est disponible. Enregistrez toujours votre projet avant d'installer une mise à jour. |
| Soutien volontaire | Menu principal (⋮) → ♥ Soutenir le projet | L'Optimiseur de Découpe SINDEN est gratuit et le restera. Les dons sont entièrement volontaires via PayPal dans votre navigateur. |
