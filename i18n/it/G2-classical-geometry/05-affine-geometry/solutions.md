---
title: Soluzioni
source: content/G2-classical-geometry/05-affine-geometry/solutions.md
source_hash: "e1287c92"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:afg-spaces
1. $2P - Q$ è un punto (somma dei pesi $1$), $P + Q - 2R = (P - R) + (Q - R)$ è un vettore (somma $0$), e $P + Q$ non è né l'uno né l'altro (somma $2$).
2. $(1 - 2 - 3, 2, 3) = (-4, 2, 3)$.
3. Il punto medio di $AB$.
:::

::: answer chk:afg-subspaces
1. La direzione è il piano $x + y + z = 0$ e la dimensione è $2$.
2. No. Tutti e quattro i punti appartengono al piano $x + y + z = 1$.
3. No. Non si incontrano, poiché $z = 0$ su $\ell$ e $z = 1$ su $m$, e le loro direzioni sono diverse. Le rette sono sghembe e $\ell \vee m = \mathbb{R}^3$ ha dimensione $3$.
:::

::: answer chk:afg-maps
1. $f(x, y) = (x + 2y, \ y)$, una biiezione.
2. $(M, t)(N, s) = (2I, (1, 2))$ e $(N, s)(M, t) = (2I, (1, 1))$. Non commutano.
3. $C - B = (C - A) - (B - A) = 2 (B - A)$, quindi il rapporto è $2$.
:::

::: answer chk:afg-fundamental
1. No. La retta $y = x$ viene mandata sulla curva $x = y^3$.
2. Le immagini $f(S_0) \subset \dots \subset f(S_k)$ sono sottospazi affini, ciascuno sottoinsieme proprio del successivo, quindi le dimensioni aumentano a ogni passo a partire da $0$.
3. $(x, y) \mapsto (x^3, y^3)$ manda la retta $y = mx$ sulla retta $y = m^3 x$.
:::

::: answer chk:afg-ceva-menelaus
1. $\overline{AR}/\overline{RB} = 1/2$, quindi $R = \tfrac23 A + \tfrac13 B$.
2. $\overline{AR}/\overline{RB} = -1/2$, quindi $R = 2A - B$.
3. No: la somma dei pesi di $(1 : 1 : -2)$ è $0$. $(1 : 1 : -1)$ è il punto $A + B - C$.
:::

::: answer chk:afg-convexity
1. Sì, sta sopra il grafico di $1/x$. No: contiene $(1, 1)$ e $(-1, -1)$ ma non $(0, 0)$.
2. $\{ (0, 0), (2, 2) \}$ e $\{ (2, 0), (0, 2) \}$, che si incontrano in $(1, 1)$.
3. Sì, per il @thm:afg-helly. Nello spazio no: prendi le facce di un tetraedro.
:::

::: answer chk:afg-compute
1. $2 \cdot 3 - 1 \cdot 1 = 5 > 0$, quindi girano in senso antiorario.
2. $(2/5, 2/5, 1/5)$.
3. $(0, 0)$, $(2, 0)$, $(1, 1)$. Il test con $\le 0$ elimina $(1, 0)$, che sta su un lato.
:::

## Esercizi

::: solution exr:afg-centroid-incentre
Il baricentro è $(4/3, 1)$. Con $a = 5$, $b = 3$, $c = 4$, l'incentro è $(3B + 4C)/12 = (1, 1)$, alla distanza $1$ dalle tre rette dei lati.
:::

::: solution exr:afg-triangle-map
$f(x, y) = (-2x + 2, \ 2x + 2y - 2)$, e $f(0, 0) = (2, -2)$.
:::

::: solution exr:afg-span-three
Le differenze rispetto a $P = (1, 0, 0)$ sono $(-1, 1, 1)$ e $(1, 1, 0)$, che sono indipendenti. Lo spazio generato è il piano $x - y + 2z = 1$.
:::

::: solution exr:afg-medians
Nel triangolo equilatero il punto $G = (1, \sqrt3 / 3)$ appartiene alle tre mediane per simmetria, e la mediana da $A$ termina in $M = (3/2, \sqrt3/2)$ con $M - G = \tfrac12 (G - A)$. La biiezione affine verso un altro triangolo manda mediane in mediane e conserva il rapporto $2$ per la @prop:afg-ratio-kept.
:::

::: solution exr:afg-varignon-area
Il doppio dell'area di $ABCD$ è
$$ (B - A) \times (C - A) + (C - A) \times (D - A) = (C - A) \times (D - A) - (C - A) \times (B - A) = (C - A) \times (D - B) . $$
Per la @prop:afg-varignon, $L - K = \tfrac12 (C - A)$ e $N - K = \tfrac12 (D - B)$, quindi il parallelogramma ha area $\tfrac14 |(C - A) \times (D - B)|$, che è la metà dell'area di $ABCD$.
:::

::: solution exr:afg-area-ratio
I vettori lato $u$, $v$ di un triangolo vengono mandati in $Mu$, $Mv$, e $Mu \times Mv = \det M \, (u \times v)$. Quindi le aree vengono moltiplicate per $|\det M|$. Per le mediane, mandiamo il triangolo in uno equilatero, dove i sei triangolini sono congruenti.
:::

::: solution exr:afg-agl-line
Ci sono $p(p - 1)$ applicazioni $x \mapsto ax + b$ con $a \ne 0$. Per la @prop:afg-semidirect, $|\mathrm{AGL}_2(\mathbb{F}_q)| = q^2 (q^2 - 1)(q^2 - q)$, che vale $24$ per $q = 2$.
:::

::: solution exr:afg-helly-nonconvex
Prendi tre dischi disgiunti e le tre unioni di due di essi. Per quattro insiemi connessi, siano $p_1, p_2, p_3, p_4$ i vertici di un quadrato in ordine, e sia $S_i$ il cammino lungo i due lati del quadrato che non terminano in $p_i$. Allora $S_1 \cap S_3 = \{ p_2, p_4 \}$ e $S_2 \cap S_4 = \{ p_1, p_3 \}$. La dimostrazione richiede che $C_k$ sia convesso per concludere $\operatorname{conv} \{ X_i : i \in I \} \subseteq C_k$.
:::

::: hint exr:afg-fundamental-rationals
I passi da 1 a 3 usano solo le operazioni del campo e $2 \ne 0$, quindi valgono su $\mathbb{Q}$. Il passo 3 dà un automorfismo $\varphi$ di $\mathbb{Q}$. Allora $\varphi(1) = 1$ e $q \varphi(p/q) = \varphi(p) = p$, quindi $\varphi$ è l'identità.
:::

::: hint exr:afg-caratheodory
I $k \ge n + 2$ punti soddisfano una dipendenza con alcuni $c_i > 0$. Sia $t$ il minimo tra i $\lambda_i / c_i$ con $c_i > 0$. I pesi $\lambda_i - t c_i$ danno $X$, e uno di essi è $0$.
:::

::: hint exr:afg-helly-infinite
(1) Per intervalli $[a_i, b_i]$ che si incontrano a due a due, ogni $a_i \le$ ogni $b_j$, quindi $\max_i a_i$ appartiene a tutti. (2) Fissa $K$ nella famiglia. Gli insiemi $K \cap C$ sono chiusi nel compatto $K$, e per il @thm:afg-helly un numero finito qualsiasi di essi ha un punto comune. (3) Nessun numero è almeno $k$ per ogni $k$.
:::

::: hint exr:afg-f2-bijections
(1) Ci sono $4! = 24$ biiezioni e $24$ biiezioni affini. (2) L'applicazione fissa la base affine $(0, 1, 0)$, $(0, 0, 1)$, $(1, 1, 0)$, $(0, 1, 1)$ e non è l'identità. (3) Su $\mathbb{F}_2$ ogni insieme contiene la retta passante per due qualsiasi dei suoi punti, e il passo 1 divide per $2$. I quattro punti di un piano hanno somma $0$. L'immagine del piano $x = 0$ ha somma $(1, 0, 0)$.
:::

::: hint exr:afg-helly-discs
Se i dischi si incontrano, il punto comune più a sinistra è il punto più a sinistra di un disco o un incrocio di due circonferenze. Verifica questi punti rispetto a tutti i dischi, con una piccola tolleranza.
:::

::: hint exr:afg-mobius-areas
(1) Scriviamo $X_i = A + y_i (B - A) + z_i (C - A)$ e sviluppa $(X_2 - X_1) \times (X_3 - X_1)$. (2) Le ceviane si incontrano a due a due in $(4 : 1 : 2)$, $(2 : 4 : 1)$ e $(1 : 2 : 4)$, e il determinante è $49 = 7^3 / 7$.
:::

::: hint exr:afg-helly-sharp
Sia $v_0, \dots, v_n$ una base affine di $\mathbb{R}^n$ e sia $F_i$ l'inviluppo convesso di tutti i $v_j$ con $j \ne i$, la faccia opposta a $v_i$. $n$ facce qualsiasi si incontrano in un vertice. Un punto appartenente a tutte le facce ha tutte le coordinate baricentriche nulle.
:::

::: hint exr:afg-radon-sharp
Una partizione di Radon dà una dipendenza $\sum_i c_i X_i = 0$ con $\sum_i c_i = 0$. Per quattro punti, a tre a tre non allineati, le dipendenze formano una retta e nessun $c_i$ è $0$, quindi i segni determinano la partizione. Tre segni di un tipo e uno dell'altro danno (a), e due di ciascun tipo danno (b).
:::
