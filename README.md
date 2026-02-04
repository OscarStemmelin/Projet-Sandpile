# Projet — Modèle du Tas de Sable & Criticalité Auto‑Organisée (SOC)

## Réalisé par  
**Oscar Stemmelin — Cristian Carp — Damien Lebas**

---

## Objectif du projet  
Ce projet explore le **modèle du tas de sable** introduit par **Bak, Tang & Wiesenfeld (1987–1988)**, considéré comme le modèle fondateur de la **Criticalité Auto‑Organisée (Self‑Organized Criticality, SOC)**.  
L’objectif est de :

- comprendre les mécanismes menant spontanément à un **état critique**,  
- simuler le modèle en version **abélienne** (déterministe) et **aléatoire**,  
- analyser les **avalanches** générées par le système,  
- vérifier la présence d’une **loi de puissance** et du **bruit rose 1/f**,  
- relier ces phénomènes à des systèmes naturels comme les **tremblements de terre**.

---

## Structure du projet  

```
Projet-Sandpile/
├── rapport.pdf
├── codes/
│   ├── sandpile_centre.sas
│   ├── sandpile_aleatoire.sas
│   └── regression_loglog.sas
├── figures/
│   ├── avalanches_taille.png
│   ├── avalanches_duree.png
│   ├── fractale_centre.png
│   ├── fractale_4_sommets.png
│   └── fractale_quarts.png
└── README.md
```

---

## Contexte théorique

### Le modèle BTW (Bak–Tang–Wiesenfeld)
Les auteurs introduisent un automate cellulaire simple :

- chaque cellule contient un nombre de grains \( z(x,y) \),
- lorsqu’une cellule dépasse un seuil critique \( z_c = 4 \), elle **s’effondre**,
- elle redistribue 4 grains à ses voisins,
- une succession d’effondrements forme une **avalanche**.

Deux grandeurs sont étudiées :

- **s** : taille de l’avalanche (nombre total d’effondrements),  
- **t** : durée de l’avalanche (nombre d’itérations avant stabilisation).

Les distributions observées suivent des **lois de puissance** :

\[
D(s) \sim s^{-\tau}, \qquad D(t) \sim t^{-\alpha}
\]

avec, en 2D, typiquement :

- \( \tau \approx 1 \)
- \( \alpha \approx 0.4 \)

Ces lois de puissance sont une signature de la **SOC** et du **bruit rose (1/f)**.

---

## Modèles implémentés

### 1. **Modèle abélien (centré)**
- Un grand nombre de grains est déposé au centre de la matrice.
- Le système évolue de manière **déterministe**.
- La configuration finale présente des **motifs fractals** caractéristiques du modèle abélien.

Ce modèle permet surtout de visualiser la structure géométrique du système.

### 2. **Modèle aléatoire**
- À chaque itération, un grain est déposé sur une case **aléatoire**.
- Chaque dépôt peut déclencher une avalanche.
- On enregistre :
  - la taille \( s \),
  - la durée \( t \),
  - les distributions empiriques \( D(s) \) et \( D(t) \).

Ce modèle permet d’étudier les **propriétés statistiques** du système.

---

## Analyse statistique

### Distribution des tailles d’avalanches  
Les histogrammes en échelle log‑log montrent une **droite linéaire**, signe d’une loi de puissance.

Une régression linéaire sur la partie non biaisée (avalanches \( s \leq 90 \)) donne :

\[
\text{pente} = -1.04943
\]

Ce qui confirme :

\[
D(s) \sim s^{-1}
\]

→ signature du **bruit rose** et de la **criticalité auto‑organisée**.

### Distribution des durées  
Même comportement en loi de puissance, avec une pente plus faible (≈ −0.4), cohérente avec la littérature BTW.

---

## Visualisation des motifs abéliens

Le modèle centré génère des **structures fractales** remarquables :

- dépôt au centre → motif radial symétrique,  
- dépôts aux 4 coins → structure en diagonales,  
- dépôts aux centres des quarts → motifs auto‑similaires.

Ces motifs illustrent la **géométrie abélienne** du modèle.

---

## Extension : Tremblements de Terre & SOC  
Le comportement des séismes suit une dynamique similaire :

- accumulation lente d’énergie,  
- libération brutale lors d’une rupture,  
- distribution des magnitudes suivant une **loi de Gutenberg–Richter**,  
- absence d’échelle caractéristique.

Le modèle d’Olami–Feder–Christensen (1992) transpose explicitement le modèle BTW aux failles tectoniques.

---

## Codes fournis  
Les fichiers SAS fournis permettent :

- de simuler le modèle centré,  
- de simuler le modèle aléatoire,  
- de générer les distributions \( D(s) \) et \( D(t) \),  
- d’effectuer la régression linéaire en log‑log.
