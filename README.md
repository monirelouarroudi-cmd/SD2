# Vacances — Séance 2 : Géométrie dans l'espace (vecteurs, droites, plans, sections, repère)

**Séance 2 sur 5** (prévue le vendredi 25 décembre, 14h)
**Programme :** TG‑05 à TG‑10, DM 2
**Objectif :** 7,5 → 12 de moyenne, bac blanc fin janvier

> Séance construite sur les intitulés de ton planning (vecteurs, droites, plans, sections, repère). Je n'ai pas les feuilles TG‑05 à 10 : si un point de ces feuilles manque, dis‑le‑moi.

**Repère utilisé pour le cube $`ABCDEFGH`$ dans toute la séance :**

$$A(0;0;0)\ B(1;0;0)\ C(1;1;0)\ D(0;1;0)\ E(0;0;1)\ F(1;0;1)\ G(1;1;1)\ H(0;1;1)$$

---

## 🗺️ Le plan des 5 séances (où on en est)

```mermaid
flowchart LR
    S1["SÉANCE 1<br/>Mer 23 déc · 19h<br/>Récurrence, suites, limites"]:::done
    S2["SÉANCE 2<br/>Ven 25 déc · 14h<br/>Géométrie : vecteurs,<br/>droites, plans, sections<br/>⬅ CETTE SÉANCE"]:::today
    S3["SÉANCE 3<br/>Mar 29 déc · 19h<br/>Produit scalaire,<br/>projeté, sphère"]
    S4["SÉANCE 4<br/>Mer 30 déc · 19h<br/>Dénombrement<br/>+ loi binomiale"]
    S5["SÉANCE 5<br/>Sam 2 janv · 19h<br/>Continuité, TVI,<br/>dérivées, convexité"]
    S1 --> S2 --> S3 --> S4 --> S5
    S5 --> BB["BAC BLANC<br/>fin janvier"]:::goal
    classDef today fill:#1f6feb,color:#ffffff,stroke:#0b3d91,stroke-width:3px
    classDef done fill:#6e7781,color:#ffffff,stroke:#424a53
    classDef goal fill:#2da44e,color:#ffffff,stroke:#116329,stroke-width:3px
```

## 🎯 Ce qu'on fait aujourd'hui

```mermaid
flowchart TD
    T["SÉANCE 2 — 2 heures"] --> A1["1. Fiche règles<br/>20 min"]
    A1 --> A2["2. Schémas astuces<br/>10 min"]
    A2 --> A3["3. Exercices faciles<br/>20 min"]
    A3 --> A4["4. Exercices moyens<br/>30 min"]
    A4 --> A5["5. Exercices difficiles<br/>25 min"]
    A5 --> A6["6. Très difficile : section du cube<br/>15 min"]
    A6 --> Z["7. Bilan + devoir"]
```

## 🧭 La carte du chapitre

```mermaid
flowchart TD
    M["GÉOMÉTRIE DANS L'ESPACE"] --> V["VECTEURS<br/>Coordonnées, milieu, colinéarité,<br/>COPLANARITÉ"]
    M --> D["DROITES<br/>Représentation paramétrique,<br/>position relative"]
    M --> P["PLANS<br/>Intersections, parallélisme,<br/>théorème du toit"]
    M --> S["SECTIONS<br/>Cube coupé par un plan"]
    V --> V1["AD = a·AB + b·AC"]
    D --> D1["Parallèles, sécantes,<br/>non coplanaires"]
    P --> P1["Droite/plan, plan/plan"]
    S --> S1["Relier, parallèles,<br/>prolonger"]
```

---

# 1. Fiche règles

## 1.1 Vecteurs de l'espace

- $`\overrightarrow{AB}(x_B-x_A;\ y_B-y_A;\ z_B-z_A)`$, milieu $`I\left(\frac{x_A+x_B}2;\frac{y_A+y_B}2;\frac{z_A+z_B}2\right)`$.
- $`AB=\sqrt{(x_B-x_A)^2+(y_B-y_A)^2+(z_B-z_A)^2}`$ (repère orthonormé).
- **Colinéaires :** $`\vec v=k\vec u`$.
- $`ABCD`$ parallélogramme $`\iff\overrightarrow{AB}=\overrightarrow{DC}`$.
- **Relation de Chasles :** $`\overrightarrow{AB}+\overrightarrow{BC}=\overrightarrow{AC}`$.

## 1.2 Coplanarité

Trois vecteurs $`\vec u,\vec v,\vec w`$ avec $`\vec u,\vec v`$ non colinéaires sont **coplanaires** si et seulement si il existe $`a,b`$ tels que

$$\vec w=a\vec u+b\vec v$$

Quatre points $`A,B,C,D`$ sont coplanaires $`\iff\overrightarrow{AD}=a\overrightarrow{AB}+b\overrightarrow{AC}`$ (avec $`A,B,C`$ non alignés).

## 1.3 Représentation paramétrique d'une droite

Droite passant par $`A`$ de vecteur directeur $`\vec u(a;b;c)`$ :

$$x=x_A+ta\quad y=y_A+tb\quad z=z_A+tc\qquad(t\in\mathbb R)$$

## 1.4 Positions relatives

**Deux droites** $`d`$ (vecteur $`\vec u`$) et $`d'`$ (vecteur $`\vec u'`$) :

| $`\vec u,\vec u'`$ | Cas |
|---|---|
| colinéaires | parallèles (confondues si un point commun, sinon strictement parallèles) |
| non colinéaires, système en $`t,s`$ avec **une** solution | sécantes |
| non colinéaires, système **sans** solution | **non coplanaires** |

**Droite et plan :** une droite est soit contenue dans le plan, soit parallèle (aucun point commun), soit sécante (un seul point).

**Deux plans :** parallèles ou sécants selon une droite.

## 1.5 Parallélisme : théorèmes à connaître

- **Droites parallèles :** si $`d\parallel d'`$ et $`d'\parallel d''`$ alors $`d\parallel d''`$.
- **Théorème du toit :** si $`P`$ et $`Q`$ sont deux plans sécants, $`d\subset P`$, $`d'\subset Q`$ et $`d\parallel d'`$, alors l'intersection $`P\cap Q`$ est **parallèle** à $`d`$ et $`d'`$.
- **Plans parallèles :** si deux plans sont parallèles, tout plan qui coupe l'un coupe l'autre et les intersections sont **parallèles**.

## 1.6 Sections d'un solide par un plan : règles de construction

1. Deux points d'un plan situés sur **une même face** : on les relie (le segment est dans la section).
2. Faces **parallèles** : les traces de la section sont des segments **parallèles**.
3. Pour obtenir un nouveau point : **prolonger** deux droites coplanaires (l'une dans le plan de coupe, l'autre dans une face) jusqu'à leur intersection.
4. En coordonnées : calculer l'équation du plan, puis intersecter avec les **arêtes** (le plan coupe une arête si le signe de l'expression change entre ses deux extrémités).

---

# 2. 💡 Astuces en schémas : les exercices qui reviennent

## Astuce 1 — « Montrer que A, B, C, D sont coplanaires »

```mermaid
flowchart TD
    Q["A, B, C, D coplanaires ?"] --> V["Vérifier que AB et AC ne sont pas colinéaires"]
    V --> P["Poser AD = a·AB + b·AC"]
    P --> E["Écrire les 3 équations (x), (y), (z)"]
    E --> R["Résoudre avec DEUX équations<br/>pour trouver a et b"]
    R --> T{"La 3ᵉ équation est-elle vérifiée ?"}
    T -->|"Oui"| OK["COPLANAIRES"]
    T -->|"Non"| KO["NON COPLANAIRES"]
    E --> PAR["Avec un paramètre m :<br/>la 3ᵉ équation donne la valeur de m"]
```

## Astuce 2 — Position relative de deux droites : toujours dans cet ordre

```mermaid
flowchart TD
    A["Deux droites d (vecteur u) et d' (vecteur u')"] --> B{"u et u' colinéaires ?"}
    B -->|"Oui"| C{"Un point de d est-il sur d' ?"}
    C -->|"Oui"| C1["CONFONDUES"]
    C -->|"Non"| C2["STRICTEMENT PARALLÈLES"]
    B -->|"Non"| D["Égaler les 3 coordonnées<br/>(système en t et s)"]
    D --> E["Résoudre avec 2 équations<br/>puis VÉRIFIER la 3ᵉ"]
    E --> F{"La 3ᵉ est-elle vérifiée ?"}
    F -->|"Oui"| F1["SÉCANTES<br/>(donner le point)"]
    F -->|"Non"| F2["NON COPLANAIRES"]
```

## Astuce 3 — Intersection droite / plan et point sur une droite

```mermaid
flowchart TD
    A["Droite (x = xA + ta, y = yA + tb, z = zA + tc)<br/>et plan ax + by + cz + d = 0"] --> B["Remplacer x, y, z par leurs expressions en t<br/>dans l'équation du plan"]
    B --> C["Obtenir une équation en t"]
    C --> D{"Combien de solutions ?"}
    D -->|"Une valeur t0"| D1["UN POINT<br/>le calculer avec t0"]
    D -->|"0 = k avec k non nul"| D2["PARALLÈLE<br/>aucun point commun"]
    D -->|"0 = 0"| D3["DROITE CONTENUE<br/>dans le plan"]
    X["M est-il sur la droite ?"] --> Y["Trouver t avec la 1ʳᵉ coordonnée"] --> Z["VÉRIFIER les deux autres"]
```

## Astuce 4 — Intersection de deux plans (droite)

```mermaid
flowchart LR
    A["Deux plans P et Q<br/>normales non colinéaires"] --> B["POINT : poser une coordonnée<br/>(z = 0 par exemple)<br/>et résoudre le système 2 × 2"]
    B --> C["DIRECTION : vecteur u orthogonal<br/>aux deux normales<br/>(poser une inconnue égale à 1 ou à une valeur simple)"]
    C --> D["Écrire la droite<br/>(point + t·u)"]
    D --> E["CONTRÔLE : remplacer dans P et dans Q"]
```

## Astuce 5 — Section d'un cube par un plan

```mermaid
flowchart TD
    A["Placer les 3 points donnés<br/>sur le cube"] --> B{"Deux points sur<br/>une MÊME face ?"}
    B -->|"Oui"| B1["Les relier : segment de la section"]
    B -->|"Non"| C["Prolonger deux droites coplanaires<br/>jusqu'à leur point d'intersection"]
    B1 --> D{"Faces opposées<br/>(parallèles) ?"}
    D -->|"Oui"| D1["Les traces sont PARALLÈLES<br/>tracer la parallèle"]
    D -->|"Non"| E["Continuer avec les points<br/>sur les autres faces"]
    C --> E
    D1 --> F["Fermer le polygone"]
    E --> F
    F --> G["CONTRÔLE : chaque côté est dans une face"]
    H["En coordonnées : équation du plan,<br/>signe sur les 8 sommets,<br/>point sur chaque arête où le signe change"]
```

**Astuce 6 — Centre de gravité et milieu.**

| Objet | Coordonnées |
|---|---|
| Milieu de $`[AB]`$ | moyenne des coordonnées des 2 points |
| Centre de gravité de $`ABC`$ | moyenne des coordonnées des 3 points |
| Isobarycentre de $`ABCD`$ | moyenne des coordonnées des 4 points |

---

# 3. Exercices

## 🟢 Niveau facile

**F1.** $`A(1;2;3)`$ et $`B(4;-1;0)`$. Calculer $`\overrightarrow{AB}`$, $`AB`$ et le milieu de $`[AB]`$.

**F2.** $`\vec u(1;2;-1)`$, $`\vec v(-2;-4;2)`$, $`\vec w(1;2;0)`$. Quels vecteurs sont colinéaires ?

**F3.** $`\vec u(1;0;1)`$, $`\vec v(0;1;1)`$. Les vecteurs $`\vec w(1;1;2)`$ et $`\vec w'(1;1;3)`$ sont‑ils coplanaires avec $`\vec u`$ et $`\vec v`$ ?

**F4.** $`A(1;0;0)`$, $`B(2;1;1)`$, $`C(4;2;2)`$. Déterminer $`D`$ pour que $`ABCD`$ soit un parallélogramme.

**F5.** Dans le cube, dire (avec justification) si les droites suivantes sont parallèles, sécantes ou non coplanaires : a) $`(AB)`$ et $`(GH)`$ ; b) $`(AE)`$ et $`(BC)`$ ; c) $`(AC)`$ et $`(EG)`$.

<details>
<summary><b>Corrections faciles</b></summary>

**F1.** $`\overrightarrow{AB}(3;-3;-3)`$, $`AB=\sqrt{9+9+9}=3\sqrt3`$, milieu $`\left(\frac52;\frac12;\frac32\right)`$.

**F2.** $`\vec v=-2\vec u`$ : $`\vec u`$ et $`\vec v`$ colinéaires. $`\vec w`$ n'est colinéaire à aucun des deux (3ᵉ coordonnée $`0`$ contre $`-1`$ et $`2`$).

**F3.** On cherche $`a,b`$ avec $`\vec w=a\vec u+b\vec v`$ : $`x`$ : $`a=1`$ ; $`y`$ : $`b=1`$ ; $`z`$ : $`a+b=2`$ ✔ pour $`\vec w(1;1;2)`$ : coplanaires. Pour $`\vec w'(1;1;3)`$ : $`a=b=1`$ donne $`z=2\ne3`$ : **non coplanaires**.

**F4.** $`\overrightarrow{AB}=\overrightarrow{DC}`$ : $`\overrightarrow{AB}(1;1;1)`$ donc $`D=C-\overrightarrow{AB}=(3;1;1)`$.

**F5.** a) $`\overrightarrow{AB}(1;0;0)`$ et $`\overrightarrow{GH}(-1;0;0)`$ : colinéaires, droites **parallèles**. b) $`(AE)`$ : $`(0;0;t)`$, $`(BC)`$ : $`(1;s;0)`$, directions $`(0;0;1)`$ et $`(0;1;0)`$ non colinéaires, pas de point commun ($`x=0`$ contre $`x=1`$) : **non coplanaires**. c) $`\overrightarrow{AC}(1;1;0)=\overrightarrow{EG}`$ : **parallèles**.
</details>

---

## 🟡 Niveau moyen

**M1.** $`A(1;2;0)`$ et $`B(3;-1;2)`$.

1. Donner une représentation paramétrique de $`(AB)`$.
2. $`C(5;-4;4)`$ et $`D(-1;5;-2)`$ sont‑ils sur $`(AB)`$ ?
3. Déterminer l'intersection de $`(AB)`$ avec le plan $`z=1`$.

**M2.** Position relative des droites (donner le point d'intersection s'il existe) :

$$d_1:\ (t;\ 1+t;\ 2-t)\qquad d_2:\ (1+2s;\ 3+2s;\ 1-2s)\qquad d_3:\ (1+s;\ s;\ 1+2s)\qquad d_4:\ (1+s;\ 2-s;\ 1)$$

Étudier $`d_1/d_2`$, $`d_1/d_3`$ et $`d_1/d_4`$.

**M3.** $`A(1;2;3)`$, $`B(2;3;5)`$, $`D(3;5;7)`$ et $`C(0;1;m)`$. Pour quelle valeur de $`m`$ les points $`A,B,C,D`$ sont‑ils coplanaires ?

**M4.** $`D(0;0;0)`$, $`A(1;0;0)`$, $`B(0;1;0)`$, $`C(0;0;1)`$. Soit $`K`$ l'isobarycentre de $`A,B,C,D`$ et $`G`$ celui de $`A,B,C`$. Montrer que $`D`$, $`K`$, $`G`$ sont alignés et préciser $`\overrightarrow{DK}`$ en fonction de $`\overrightarrow{DG}`$.

**M5.** Soit $`D(t;t;t)`$ avec $`A(1;0;0)`$, $`B(0;1;0)`$, $`C(0;0;1)`$. Pour quelle valeur de $`t`$ les quatre points sont‑ils coplanaires ?

<details>
<summary><b>Corrections moyennes</b></summary>

**M1.** $`\overrightarrow{AB}(2;-3;2)`$.

1. $`x=1+2t`$, $`y=2-3t`$, $`z=2t`$.
2. $`C`$ : $`1+2t=5\Rightarrow t=2`$, puis $`y=2-6=-4`$ ✔ et $`z=4`$ ✔ : $`C\in(AB)`$. $`D`$ : $`1+2t=-1\Rightarrow t=-1`$, puis $`y=2+3=5`$ ✔ et $`z=-2`$ ✔ : $`D\in(AB)`$.
3. $`z=1\Rightarrow t=\frac12`$ : $`\left(2;\frac12;1\right)`$.

**M2.**

- $`d_1`$ : $`\vec u_1(1;1;-1)`$. $`d_2`$ : $`\vec u_2(2;2;-2)=2\vec u_1`$ : parallèles. Le point $`(1;3;1)`$ de $`d_2`$ n'est pas sur $`d_1`$ ($`t=1`$ donne $`(1;2;1)`$) : **strictement parallèles**.
- $`d_3`$ : $`\vec u_3(1;1;2)`$ non colinéaire à $`\vec u_1`$. Système : $`t=1+s`$ et $`1+t=s`$ donnent $`2+s=s`$, impossible : **non coplanaires**.
- $`d_4`$ : $`\vec u_4(1;-1;0)`$. $`t=1+s`$ et $`1+t=2-s`$ donnent $`2+s=2-s`$ soit $`s=0`$, $`t=1`$ ; $`z`$ : $`2-1=1`$ ✔. **Sécantes** en $`(1;2;1)`$.

**M3.** $`\overrightarrow{AB}(1;1;2)`$, $`\overrightarrow{AD}(2;3;4)`$, $`\overrightarrow{AC}(-1;-1;m-3)`$. $`\overrightarrow{AC}=a\overrightarrow{AB}+b\overrightarrow{AD}`$ : $`a+2b=-1`$ et $`a+3b=-1`$ donnent $`b=0`$, $`a=-1`$. 3ᵉ équation : $`m-3=-2\Rightarrow`$ **$`m=1`$**.

**M4.** $`K=\left(\frac14;\frac14;\frac14\right)`$ et $`G=\left(\frac13;\frac13;\frac13\right)`$. $`\overrightarrow{DK}=\frac14(1;1;1)`$ et $`\overrightarrow{DG}=\frac13(1;1;1)`$ donc

$$\overrightarrow{DK}=\frac34\overrightarrow{DG}$$

Les points $`D,K,G`$ sont alignés.

**M5.** Le plan $`(ABC)`$ a pour équation $`x+y+z=1`$. $`D`$ y appartient si $`3t=1`$ : **$`t=\frac13`$**.
</details>

---

## 🟠 Niveau difficile

**D1 (intersection de deux plans).** $`P:\ x+y+z=3`$ et $`Q:\ x-y+2z=1`$.

1. Montrer que $`P`$ et $`Q`$ sont sécants.
2. Déterminer une représentation paramétrique de la droite $`d=P\cap Q`$.
3. Le plan $`R:\ 2x-y-z=3`$ coupe $`d`$ en quel point ?

**D2 (cube, diagonales).**

1. Montrer que les droites $`(AG)`$ et $`(BH)`$ sont sécantes et donner leur point d'intersection $`\Omega`$.
2. Montrer que le plan $`(BDE)`$ a pour équation $`x+y+z=1`$ et que $`(AG)`$ le coupe en $`\left(\frac13;\frac13;\frac13\right)`$.

**D3 (Thalès dans l'espace).** $`ABCD`$ est un tétraèdre ; $`I,J,K`$ vérifient $`\overrightarrow{AI}=\frac13\overrightarrow{AB}`$, $`\overrightarrow{AJ}=\frac13\overrightarrow{AC}`$, $`\overrightarrow{AK}=\frac13\overrightarrow{AD}`$.

1. Exprimer $`\overrightarrow{IJ}`$ en fonction de $`\overrightarrow{BC}`$, et $`\overrightarrow{IK}`$ en fonction de $`\overrightarrow{BD}`$.
2. En déduire que les plans $`(IJK)`$ et $`(BCD)`$ sont parallèles.

<details>
<summary><b>Corrections difficiles</b></summary>

**D1.**

1. Normales $`(1;1;1)`$ et $`(1;-1;2)`$ non colinéaires : plans sécants.

2. En posant $`z=0`$ : $`x+y=3`$ et $`x-y=1`$ donnent $`x=2`$, $`y=1`$ : point $`M(2;1;0)`$. Un vecteur directeur $`\vec u(a;b;c)`$ est orthogonal aux deux normales : $`a+b+c=0`$ et $`a-b+2c=0`$. Avec $`c=-2`$ : $`a+b=2`$ et $`a-b=4`$ donnent $`a=3`$, $`b=-1`$ : $`\vec u(3;-1;-2)`$.

$$d:\ (2+3t;\ 1-t;\ -2t)$$

Contrôle : dans $`P`$ : $`2+3t+1-t-2t=3`$ ✔ ; dans $`Q`$ : $`2+3t-1+t-4t=1`$ ✔.

3. Dans $`R`$ : $`2(2+3t)-(1-t)-(-2t)=3\iff4+6t-1+t+2t=3\iff9t=0`$ donc $`t=0`$ : le point est $`(2;1;0)`$.

**D2.**

1. $`(AG)`$ : $`(t;t;t)`$ ; $`(BH)`$ : $`(1-s;s;s)`$. $`t=s`$ et $`t=1-s`$ donnent $`s=t=\frac12`$ ✔ (3ᵉ coordonnée $`t=s`$ ✔). $`\Omega\left(\frac12;\frac12;\frac12\right)`$ (centre du cube).

2. $`B,D,E`$ vérifient $`x+y+z=1`$ ($`B`$ : $`1`$ ; $`D`$ : $`1`$ ; $`E`$ : $`1`$) et ne sont pas alignés : c'est le plan $`(BDE)`$. $`(t;t;t)`$ : $`3t=1`$ donc $`t=\frac13`$.

**D3.**

1. $`\overrightarrow{IJ}=\overrightarrow{AJ}-\overrightarrow{AI}=\frac13\left(\overrightarrow{AC}-\overrightarrow{AB}\right)=\frac13\overrightarrow{BC}`$. De même $`\overrightarrow{IK}=\frac13\overrightarrow{BD}`$.

2. $`\overrightarrow{IJ}`$ et $`\overrightarrow{IK}`$ sont colinéaires à $`\overrightarrow{BC}`$ et $`\overrightarrow{BD}`$ (vecteurs non colinéaires qui dirigent le plan $`(BCD)`$) : les plans $`(IJK)`$ et $`(BCD)`$ ont les mêmes directions, ils sont **parallèles** (distincts car $`I\notin(BCD)`$).
</details>

---

## 🔴 Très difficile

**TD1 (section du cube par un plan).** $`I`$, $`J`$, $`K`$ sont les milieux de $`[AB]`$, $`[BC]`$, $`[CG]`$.

1. Donner leurs coordonnées et montrer que le plan $`(IJK)`$ a pour équation $`2x-2y+2z-1=0`$.
2. Déterminer les points d'intersection du plan avec les arêtes du cube.
3. Quelle est la nature de la section ? Calculer sa longueur de côté et son aire.

**TD2 (tétraèdre).** $`A(2;0;0)`$, $`B(0;2;0)`$, $`C(0;0;2)`$, $`D(0;0;0)`$.

1. Déterminer les milieux de $`[AB]`$ et $`[CD]`$, puis le milieu de ces deux milieux. Faire de même pour $`([AC],[BD])`$ et $`([AD],[BC])`$. Que remarque‑t‑on ?
2. Montrer que ce point est l'isobarycentre $`G`$ de $`ABCD`$.
3. Équation de $`(ABC)`$ ; point d'intersection de $`(DG)`$ avec $`(ABC)`$ ; que représente ce point pour le triangle $`ABC`$ ?

<details>
<summary><b>Corrections très difficiles</b></summary>

**TD1.**

1. $`I\left(\frac12;0;0\right)`$, $`J\left(1;\frac12;0\right)`$, $`K\left(1;1;\frac12\right)`$. $`\overrightarrow{IJ}\left(\frac12;\frac12;0\right)`$ et $`\overrightarrow{IK}\left(\frac12;1;\frac12\right)`$. Le vecteur $`\vec n(1;-1;1)`$ vérifie $`\vec n\cdot\overrightarrow{IJ}=0`$ et $`\vec n\cdot\overrightarrow{IK}=\frac12-1+\frac12=0`$. Plan : $`x-y+z+d=0`$ avec $`I`$ : $`d=-\frac12`$, soit $`2x-2y+2z-1=0`$.

2. Posons $`f=2x-2y+2z-1`$. Valeurs aux sommets : $`A:-1`$, $`B:+1`$, $`C:-1`$, $`D:-3`$, $`E:+1`$, $`F:+3`$, $`G:+1`$, $`H:-1`$. Le signe change sur $`[AB]`$, $`[BC]`$, $`[AE]`$, $`[CG]`$, $`[EH]`$, $`[GH]`$ (milieux de chacune, car les valeurs sont $`\pm1`$). Points :

$$I\left(\tfrac12;0;0\right)\ J\left(1;\tfrac12;0\right)\ K\left(1;1;\tfrac12\right)\ L\left(\tfrac12;1;1\right)\ M\left(0;\tfrac12;1\right)\ N\left(0;0;\tfrac12\right)$$

3. Six sommets : c'est un **hexagone**. Les côtés valent $`IJ=\sqrt{\frac14+\frac14}=\frac{\sqrt2}2`$ (idem pour $`JK`$, $`KL`$, $`LM`$, $`MN`$, $`NI`$), et le plan passe par le centre du cube $`\left(\frac12;\frac12;\frac12\right)`$ : c'est un **hexagone régulier** de côté $`\frac{\sqrt2}2`$.

$$\mathcal A=\frac{3\sqrt3}{2}\times\left(\frac{\sqrt2}2\right)^2=\frac{3\sqrt3}{4}\approx1{,}30$$

**TD2.**

1. Milieux : $`[AB]\to(1;1;0)`$, $`[CD]\to(0;0;1)`$, milieu : $`\left(\frac12;\frac12;\frac12\right)`$. $`[AC]\to(1;0;1)`$, $`[BD]\to(0;1;0)`$ : même milieu $`\left(\frac12;\frac12;\frac12\right)`$. $`[AD]\to(1;0;0)`$, $`[BC]\to(0;1;1)`$ : même milieu. Les trois segments joignant les milieux d'arêtes opposées sont **concourants** en ce point.

2. $`G=\frac14(A+B+C+D)=\frac14(2;2;2)=\left(\frac12;\frac12;\frac12\right)`$ ✔.

3. $`(ABC):\ x+y+z=2`$ (vérifier avec $`A`$, $`B`$, $`C`$). $`(DG)`$ : $`(t;t;t)`$ donc $`3t=2`$ : $`\left(\frac23;\frac23;\frac23\right)`$, qui est l'isobarycentre de $`A,B,C`$ : le **centre de gravité** du triangle $`ABC`$.
</details>

---

# 4. Bilan de séance

| Compétence | Acquis ? |
|---|---|
| Coplanarité (méthode $`a\vec u+b\vec v`$) | ☐ |
| Position relative de deux droites | ☐ |
| Représentation paramétrique, appartenance d'un point | ☐ |
| Intersection droite / plan, plan / plan | ☐ |
| Théorème du toit, plans parallèles | ☐ |
| Section d'un cube | ☐ |

**Devoir :** refaire M2, M3, D1 et TD1 sans la correction.
