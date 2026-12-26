---
title: Estensioni di campi e grado
source: content/A5-galois-theory/01-field-extensions/index.md
source_hash: "dd1d15a7"
translator: agent
reviewed_by: ""
---

Prendi le coppie di interi $(a, b)$ con $\lvert a \rvert, \lvert b \rvert \le 3$ e manda ciascuna al numero reale $a + b\sqrt 2$ (@fig:fext-opening). La griglia delle coppie è bidimensionale, ma i numeri stanno su una retta e due coppie diverse non cadono mai sullo stesso numero. I numeri $a + b\sqrt 2$ con $a$ e $b$ razionali formano un campo. Sta dentro $\mathbb{R}$, ma è un piano su $\mathbb{Q}$, con base $1$ e $\sqrt 2$. La sua dimensione, 2, è la prima misura di quanto $\sqrt 2$ è lontano dai razionali.

::: figure fig:fext-opening {fig=a5-fext-opening width=0.95}
A sinistra: le coppie $(a, b)$ con $\lvert a \rvert, \lvert b \rvert \le 3$ come punti di una griglia. A destra: le stesse coppie mandate a $a + b\sqrt 2$ sulla retta reale, con tre di esse segnate in entrambi i pannelli. Coppie diverse danno numeri diversi, perché $\sqrt 2$ è irrazionale. Così il campo $\mathbb{Q}(\sqrt 2)$ è una retta di numeri reali e anche un piano su $\mathbb{Q}$.
:::

La teoria di Galois studia i campi che stanno fra due campi e le simmetrie che fissano quello più piccolo. Prima delle simmetrie servono i campi stessi e un modo di misurarli. Questo capitolo inizia con quattro campi in cui puoi calcolare a mano: $\mathbb{Q}(\sqrt 2, \sqrt 3)$, $\mathbb{Q}(\sqrt[3]{2})$, i campi $\mathbb{Q}(i)$ e $\mathbb{Q}(\omega)$ delle radici dell'unità, e il campo $\mathbb{F}_4$ con quattro elementi. Poi rende precisa la loro forma comune. Un'estensione di campi $L/K$ è un campo $L$ che contiene $K$, e il suo grado $[L : K]$ è la dimensione di $L$ come spazio vettoriale su $K$. Un elemento di $L$ è algebrico quando è radice di un polinomio su $K$, e allora il campo $K(\alpha)$ che genera è $K[x]/(m)$, dove $m$ è il suo polinomio minimo. Per la legge della torre i gradi si moltiplicano, e con questa regola possiamo mostrare che $\sqrt 2 + \sqrt[3]{3}$ ha grado 6 senza calcolare il suo polinomio minimo. Un breve pacchetto Go calcola in questi campi con razionali esatti: prodotti, inversi, norme, tracce e polinomi minimi. Ogni capitolo successivo lo usa.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare somme, prodotti e inversi in campi come $\mathbb{Q}(\sqrt 2, \sqrt 3)$ e $\mathbb{Q}(\sqrt[3]{2})$, a mano e con l'algoritmo di Euclide esteso;
- trovare il polinomio minimo e il grado di un elemento algebrico, e dimostrare che un polinomio è il polinomio minimo;
- calcolare gradi con la legge della torre, e disegnare il reticolo dei campi intermedi di una piccola estensione;
- calcolare la norma e la traccia di un elemento come il determinante e la traccia di una matrice;
- dimostrare che le somme, i prodotti e gli inversi di elementi algebrici sono algebrici.

## Prerequisiti

Da A2 servono i [[field|campi]] e la loro [[characteristic|caratteristica]] (Capitolo 1), il [[extension-degree|grado di un'estensione di campi]] e la legge della torre (Sezione 1.7), il [[minimal-polynomial|polinomio minimo]] di un operatore e gli [[irreducible-polynomial|polinomi irriducibili]] (Capitolo 5), e la [[companion-matrix|matrice compagna]] (Capitolo 7). Da A1 servono i [[determinant|determinanti]] e la [[trace|traccia]] di una matrice. Da A4 serve l'[[polynomial-ring|anello dei polinomi]] $K[x]$, il campo $K[x]/(f)$ di una [[adjoined-root|radice aggiunta]] (Capitolo 2), la [[ring-norm|norma]] su $\mathbb{Z}[\sqrt d]$ (Capitolo 3) e il [[eisenstein-criterion|criterio di Eisenstein]] (Capitolo 6). Da F1 serve l'[[extended-euclidean-algorithm|algoritmo di Euclide esteso]]. Dai volumi scolastici servono i [[algebraic-number|numeri algebrici]].
