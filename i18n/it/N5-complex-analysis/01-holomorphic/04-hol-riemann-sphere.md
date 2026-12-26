---
title: La sfera di Riemann
source: content/N5-complex-analysis/01-holomorphic/04-hol-riemann-sphere.md
source_hash: "43a8b6d9"
translator: agent
reviewed_by: ""
---

La funzione $1/z$ non è definita in $0$, e $|1/z|$ cresce senza limite per $z \to 0$. È utile attribuire un valore a questo comportamento. Aggiungiamo un punto $\infty$ al piano e rendiamo il risultato uno spazio metrico compatto, una sfera.

## Il piano esteso

::: definition def:hol-extended-plane (Piano esteso)
Il **piano complesso esteso** è l'insieme $\hat{\mathbb{C}} = \mathbb{C} \cup \{ \infty \}$, dove $\infty$ è un nuovo punto.
:::

::: lean def:hol-extended-plane
:::

Usiamo le regole $z + \infty = \infty$ per $z \in \mathbb{C}$, $z \cdot \infty = \infty$ e $z / 0 = \infty$ per $z \neq 0$, e $z / \infty = 0$ per $z \in \mathbb{C}$. Le espressioni $\infty + \infty$, $0 \cdot \infty$, $0/0$ e $\infty/\infty$ restano non definite. C'è un solo punto $\infty$, non un punto $+\infty$ e un punto $-\infty$: nel piano ogni direzione porta allo stesso punto all'infinito.

## Proiezione stereografica

Sia $S = \{ X \in \mathbb{R}^3 : X_1^2 + X_2^2 + X_3^2 = 1 \}$ la sfera unitaria, e sia $N = (0, 0, 1)$ il suo polo nord. Collochiamo $\mathbb{C}$ in $\mathbb{R}^3$ come il piano $X_3 = 0$, con $z = x + iy$ nel punto $(x, y, 0)$. La retta per $N$ e $(x, y, 0)$ incontra $S$ in un solo altro punto. La @fig:hol-stereographic lo mostra in una sezione per $N$ e l'asse reale.

::: figure fig:hol-stereographic {fig=n5-hol-stereographic width=0.55}
Una sezione della sfera per $N$ e l'asse reale. La retta da $N$ per il punto $2$ incontra la sfera in $(0.8, 0.6)$, nella semisfera superiore; la retta per $\tfrac12$ la incontra in $(0.8, -0.6)$, nella semisfera inferiore. I punti esterni alla circonferenza unitaria vanno nella semisfera superiore, quelli interni nella semisfera inferiore.
:::

::: definition def:hol-stereographic (Proiezione stereografica)
La **proiezione stereografica** è l'applicazione $P \colon \hat{\mathbb{C}} \to S$ con $P(\infty) = N$ e
$$ P(z) = \frac{1}{|z|^2 + 1} \big( 2x, \; 2y, \; |z|^2 - 1 \big) \qquad \text{per } z = x + iy \in \mathbb{C} . $$ {#eq:hol-stereographic}
:::

::: lean def:hol-stereographic
:::

La formula deriva dalla retta $N + t((x, y, 0) - N) = (tx, ty, 1 - t)$, che appartiene a $S$ quando $t^2|z|^2 + (1 - t)^2 = 1$, cioè per $t = 0$ e per $t = 2/(|z|^2 + 1)$. L'applicazione $P$ è una biiezione da $\hat{\mathbb{C}}$ su $S$. La sua inversa manda $N$ in $\infty$ e un punto $X \neq N$ di $S$ in
$$ P^{-1}(X) = \frac{X_1 + i X_2}{1 - X_3} . $$ {#eq:hol-stereographic-inverse}
La circonferenza unitaria resta fissa, il disco $\mathbb{D}$ va nella semisfera inferiore di $S$, e $0$ va al polo sud.

::: definition def:hol-riemann-sphere (Sfera di Riemann)
La **sfera di Riemann** è il piano esteso $\hat{\mathbb{C}}$ con la distanza $\chi(z, w) = |P(z) - P(w)|$, la distanza euclidea delle immagini su $S$. La distanza $\chi$ è la **distanza cordale**.
:::

::: lean def:hol-riemann-sphere
:::

La distanza cordale è una metrica, poiché $P$ è iniettiva e la distanza euclidea è una metrica. Un calcolo con l'@eq:hol-stereographic dà
$$ \chi(z, w) = \frac{2 |z - w|}{\sqrt{1 + |z|^2} \sqrt{1 + |w|^2}}, \qquad \chi(z, \infty) = \frac{2}{\sqrt{1 + |z|^2}} . $$ {#eq:hol-chordal}
Quindi $\chi(z, w) \le 2|z - w|$, e su ogni insieme limitato di $\mathbb{C}$ la distanza cordale e la distanza $|z - w|$ hanno le stesse successioni convergenti. Una successione $z_n$ di $\mathbb{C}$ tende a $\infty$ nella distanza cordale esattamente per $|z_n| \to \infty$.

::: proposition prop:hol-sphere-compact (La sfera di Riemann è compatta)
Lo spazio metrico $(\hat{\mathbb{C}}, \chi)$ è compatto.
:::

::: proof
Per definizione $P$ è una [[isometry|isometria]] da $(\hat{\mathbb{C}}, \chi)$ su $S$ con la distanza euclidea. La sfera $S$ è chiusa e limitata in $\mathbb{R}^3$, quindi è compatta per il teorema di Heine-Borel (@thm:cpt-heine-borel). La compattezza si conserva per isometrie.
:::

::: lean prop:hol-sphere-compact
:::

Quindi ogni successione di numeri complessi ha una sottosuccessione che converge in $\hat{\mathbb{C}}$, verso un numero complesso o a $\infty$. Un limite $f(z) \to L$ per $z \to \infty$ significa $f(1/w) \to L$ per $w \to 0$, e $f(z) \to \infty$ significa $|f(z)| \to \infty$.

## Le circonferenze vanno in circonferenze

Una circonferenza su $S$ è l'insieme dei punti in cui $S$ incontra un piano a distanza minore di $1$ dal centro $0$. Contiamo le rette di $\mathbb{C}$ come circonferenze per $\infty$, quindi una retta $L$ sta per $L \cup \{\infty\}$. La @fig:hol-sphere-circles mostra una retta e una circonferenza del piano e le loro immagini su $S$.

::: figure fig:hol-sphere-circles {fig=n5-hol-sphere-circles width=0.6}
La sfera $S$ sopra il piano $X_3 = 0$. La retta $x = \tfrac12$ va in una circonferenza su $S$ per $N$, contenuta nel piano $X_1 + X_3/2 = \tfrac12$. La circonferenza $|z - \tfrac32| = \tfrac12$ va in una circonferenza che non passa per $N$. Le parti dietro la sfera sono tratteggiate.
:::

::: theorem thm:hol-stereographic-circles (Circonferenze e rette vanno in circonferenze)
La proiezione stereografica manda ogni circonferenza di $\mathbb{C}$ in una circonferenza di $S$ che non passa per $N$, e ogni retta di $\mathbb{C}$, con $\infty$, in una circonferenza di $S$ per $N$. Ogni circonferenza su $S$ si ottiene in uno di questi modi.
:::

::: proof
Sia $\Pi$ il piano $a_1 X_1 + a_2 X_2 + a_3 X_3 = a_0$ con $(a_1, a_2, a_3) \neq 0$. Per $z = x + iy \in \mathbb{C}$, sostituisci l'@eq:hol-stereographic nell'equazione di $\Pi$ e moltiplica per $|z|^2 + 1$. Allora $P(z) \in \Pi$ esattamente quando
$$ (a_3 - a_0)(x^2 + y^2) + 2a_1 x + 2a_2 y - (a_3 + a_0) = 0 . $$ {#eq:hol-circle-equation}
Se $a_3 \neq a_0$, cioè se $N \notin \Pi$, questa è l'equazione di una circonferenza, di un punto o dell'insieme vuoto. Se $a_3 = a_0$, cioè se $N \in \Pi$, è l'equazione di una retta, poiché $(a_1, a_2) \neq 0$ in tal caso (altrimenti $\Pi$ sarebbe $X_3 = 1$, che incontra $S$ solo in $N$). Quindi l'immagine tramite $P^{-1}$ della circonferenza $\Pi \cap S$ è una circonferenza o una retta di $\mathbb{C}$; non è un punto né vuota, poiché $P^{-1}$ è una biiezione e $\Pi \cap S$ è infinito.

Viceversa, una circonferenza $|z - c|^2 = \rho^2$ con $c = c_1 + ic_2$ e $\rho > 0$ ha equazione $x^2 + y^2 - 2c_1 x - 2c_2 y + |c|^2 - \rho^2 = 0$. È l'@eq:hol-circle-equation con $a_1 = -c_1$, $a_2 = -c_2$, e $a_3, a_0$ con $a_3 - a_0 = 1$ e $a_3 + a_0 = \rho^2 - |c|^2$. Una retta $2a_1 x + 2a_2 y = 2a_0$ è l'@eq:hol-circle-equation con $a_3 = a_0$. In entrambi i casi $P$ manda la curva in $\Pi \cap S$, e per la prima parte $P^{-1}(\Pi \cap S)$ è una circonferenza o una retta con la stessa equazione, quindi l'immagine è tutto $\Pi \cap S$.
:::

::: lean thm:hol-stereographic-circles
:::

Il Capitolo 9 usa il @thm:hol-stereographic-circles per trattare circonferenze e rette come un'unica famiglia. Sulla sfera, l'inversione $z \mapsto 1/z$ è una rotazione di angolo $\pi$ attorno all'asse reale (@exr:hol-inversion-sphere).

::: check chk:hol-riemann-sphere
1. Calcola $P(i)$, $P(1 + i)$ e $P^{-1}(0, -\tfrac35, \tfrac45)$.
2. Calcola $\chi(0, \infty)$, $\chi(1, -1)$ e $\chi(1, i)$.
3. Quale insieme di $\mathbb{C}$ va all'equatore di $S$, e quale alla circonferenza $X_1 = 0$?
:::
