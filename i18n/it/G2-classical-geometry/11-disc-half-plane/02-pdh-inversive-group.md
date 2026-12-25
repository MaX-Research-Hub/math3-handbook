---
title: Il gruppo delle inversioni
source: content/G2-classical-geometry/11-disc-half-plane/02-pdh-inversive-group.md
source_hash: "9e7b3154"
translator: agent
reviewed_by: ""
---

Due riflessioni rispetto a rette danno una rotazione o una traslazione (@prop:ipl-two-reflections). In questa sezione ci chiediamo che cosa danno due inversioni e troviamo tutte le applicazioni generate dalle inversioni.

::: definition def:pdh-inversive-group (Gruppo delle inversioni) {lean="none: the definition uses inversions of the extended complex plane, which this library has not defined yet"}
Il **gruppo delle inversioni** è il gruppo delle biiezioni di $\mathbb{C} \cup \{ \infty \}$ generate dalle inversioni rispetto a tutte le circonferenze generalizzate, dove le riflessioni valgono come inversioni rispetto a rette (@def:cos-generated).
:::

Il gruppo contiene ogni isometria del piano, poiché ogni isometria è un prodotto di riflessioni (@thm:ipl-three-reflections). Contiene anche ogni omotetia $z \mapsto k z$ con $k > 0$, poiché
$$\iota_{0,\sqrt{k}}(\iota_{0,1}(z)) = \frac{k}{\overline{1 / \overline{z}}} = k z.$$
Quindi contiene tutte le similitudini.

## Due inversioni

Per la formula della @sec:pdh-inversion, ogni inversione ha la forma $z \mapsto M(\overline{z})$, dove
$$M(w) = \frac{a w + b}{c w + d}, \qquad \begin{pmatrix} a & b \\ c & d \end{pmatrix} = \begin{pmatrix} -B & -C \\ A & \overline{B} \end{pmatrix}.$$
Il determinante di questa matrice è $AC - |B|^2 < 0$. Un'applicazione $z \mapsto (az + b)/(cz + d)$ con coefficienti complessi e $ad - bc \ne 0$ è un'applicazione di Möbius. Due matrici che differiscono per un fattore danno la stessa applicazione, e il prodotto di due applicazioni di Möbius è l'applicazione di Möbius del prodotto delle matrici. Quindi le applicazioni di Möbius agiscono su $\mathbb{C} \cup \{ \infty \}$ come il gruppo proiettivo $\mathrm{PGL}_2(\mathbb{C})$ agisce sulla retta proiettiva $\mathbf{P}^1(\mathbb{C})$ (@def:pmap-pgl), con $z$ il punto $[z : 1]$ e $\infty = [1 : 0]$. Un'applicazione $z \mapsto M(\overline{z})$ con $M$ applicazione di Möbius è un'applicazione anti-Möbius.

::: theorem thm:pdh-inversive-mobius (Il gruppo delle inversioni) {lean="none: the statement uses the inversive group, which this library has not defined yet"}
Il gruppo delle inversioni è composto dalle applicazioni di Möbius e dalle applicazioni anti-Möbius. Le applicazioni di Möbius sono i prodotti di un numero pari di inversioni e conservano l'orientamento.
:::

::: proof
Siano $f(z) = M(\overline{z})$ e $g(z) = N(\overline{z})$. Indichiamo con $\overline{N}$ l'applicazione di Möbius la cui matrice ha gli elementi coniugati, in modo che $\overline{N(w)} = \overline{N}(\overline{w})$. Allora
$$f(g(z)) = M\big(\overline{N(\overline{z})}\big) = M(\overline{N}(z)),$$
un'applicazione di Möbius. Allo stesso modo, un'applicazione di Möbius seguita da un'applicazione anti-Möbius è anti-Möbius, e così via. Quindi le applicazioni di Möbius e anti-Möbius formano un gruppo, i prodotti di un numero pari di inversioni sono applicazioni di Möbius, e i prodotti di un numero dispari sono applicazioni anti-Möbius.

Viceversa, ogni applicazione di Möbius è un prodotto di inversioni. Una similitudine $z \mapsto a z + b$ lo è, come abbiamo visto sopra. L'applicazione $z \mapsto 1/z$ è $\iota_{0,1}$ seguita dalla riflessione $z \mapsto \overline{z}$. Se $c \ne 0$,
$$\frac{a z + b}{c z + d} = \frac{a}{c} - \frac{ad - bc}{c} \cdot \frac{1}{cz + d},$$
che è una similitudine, poi $w \mapsto 1/w$, poi una similitudine. Un'applicazione anti-Möbius è un'applicazione di Möbius seguita dalla riflessione $z \mapsto \overline{z}$. Per il @thm:pdh-inversion-angles ogni inversione inverte l'orientamento, quindi un prodotto di un numero pari lo conserva.
:::

Ogni applicazione del gruppo trasforma circonferenze generalizzate in circonferenze generalizzate (@thm:pdh-inversion-circles) e conserva gli angoli (@thm:pdh-inversion-angles).

::: example ex:pdh-two-inversions (Due inversioni concentriche)
L'inversione rispetto a $|z| = 1$ seguita dall'inversione rispetto a $|z| = 2$ dà $z \mapsto 4 z$. L'inversione rispetto a $|z| = 1$ seguita dalla riflessione rispetto alla retta $\operatorname{Re} z = 1/2$, che è $z \mapsto 1 - \overline{z}$, dà $z \mapsto 1 - 1/z = (z - 1)/z$. Questa applicazione ha matrice con righe $(1, -1)$ e $(1, 0)$, e traccia $1$. Il suo cubo è $-I$, quindi ha ordine $3$, e permuta ciclicamente $0$, $\infty$ e $1$.
:::

## Tre punti e il birapporto

::: proposition prop:pdh-three-points (Tre punti determinano un'applicazione di Möbius) {lean="none: the statement uses Möbius maps of the extended complex plane, which this library has not defined yet"}
Per due terne di punti distinti $(z_1, z_2, z_3)$ e $(w_1, w_2, w_3)$ di $\mathbb{C} \cup \{ \infty \}$ esiste esattamente un'applicazione di Möbius $T$ tale che $T(z_i) = w_i$. Quattro punti distinti stanno su una circonferenza generalizzata esattamente quando il loro birapporto è reale.
:::

::: proof
La prima affermazione è il @thm:pmap-three-points per il campo $\mathbb{C}$. Le applicazioni di Möbius conservano il birapporto (@thm:pmap-cross-ratio-invariant). Siano $z_1, z_2, z_3, z_4$ distinti e sia $T$ l'applicazione di Möbius che manda $z_2$, $z_3$, $z_4$ in $1$, $0$, $\infty$. In una carta,
$$(z_1, z_2; z_3, z_4) = (T z_1, 1; 0, \infty) = \frac{0 - T z_1}{0 - 1} = T z_1.$$
L'applicazione $T$ trasforma la circonferenza generalizzata per $z_2$, $z_3$, $z_4$ nella circonferenza generalizzata per $1$, $0$, $\infty$, che è l'asse reale con $\infty$. Quindi $z_1$ appartiene alla prima esattamente quando $T z_1$ è reale.
:::

Un'applicazione anti-Möbius manda il birapporto nel suo coniugato complesso, poiché $z \mapsto \overline{z}$ lo fa. Quindi le inversioni conservano i birapporti reali e con essi le circonferenze generalizzate.

::: check chk:pdh-inversive-group
1. Scrivi l'inversione rispetto alla circonferenza $|z - 1| = 1$ nella forma $z \mapsto M(\overline{z})$ e scrivi la matrice di $M$.
2. Trova l'applicazione di Möbius che manda $0$, $1$, $\infty$ in $1$, $i$, $-1$.
3. I punti $1$, $i$, $-1$ e $2i$ stanno su una circonferenza?
:::
