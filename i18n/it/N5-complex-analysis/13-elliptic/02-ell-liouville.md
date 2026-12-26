---
title: I teoremi di Liouville
source: content/N5-complex-analysis/13-elliptic/02-ell-liouville.md
source_hash: "3bb9ffe1"
translator: agent
reviewed_by: ""
---

I teoremi di questa sezione seguono tutti da due strumenti dei capitoli precedenti: il teorema di Liouville per le funzioni intere e il teorema dei residui sul bordo di un parallelogramma fondamentale. In tutta la sezione, $\Lambda$ è un reticolo con base $(\omega_1, \omega_2)$ e $P_a$ è il parallelogramma fondamentale della @def:ell-fundamental-parallelogram.

## Nessun polo, nessuna variazione

::: theorem thm:ell-liouville-constant (Primo teorema di Liouville)
Una funzione ellittica senza poli è costante.
:::

::: proof
Sia $f$ ellittica senza poli. Allora $f$ è intera e in particolare continua sul compatto $\bar P_0$, quindi qui $|f| \le C$. Ogni valore di $f$ è un valore assunto su $P_0$, quindi $|f| \le C$ su $\mathbb{C}$. Per il teorema di Liouville (@thm:cif-liouville) $f$ è costante.
:::

::: lean thm:ell-liouville-constant
:::

::: corollary cor:ell-same-poles (Parti principali uguali)
Due funzioni ellittiche rispetto a $\Lambda$ che hanno gli stessi poli con le stesse parti principali differiscono per una costante.
:::

::: proof
La loro differenza è ellittica e in ogni polo le parti principali si cancellano, quindi la differenza ha solo singolarità eliminabili (@thm:laur-riemann-removable). Per il @thm:ell-liouville-constant è costante.
:::

::: lean cor:ell-same-poles
:::

## I residui hanno somma zero

Sia $f$ ellittica. I suoi poli sono isolati (@def:laur-meromorphic), quindi il parallelogramma chiuso $\bar P_a$ ne contiene solo un numero finito. Possiamo scegliere $a$ in modo che nessun polo stia sul bordo di $P_a$. Infatti i poli in $\bar P_0$ stanno su un numero finito di rette parallele a $\omega_1$ e su un numero finito di rette parallele a $\omega_2$, e un piccolo spostamento $a$ allontana il bordo da tutti i poli. Allora $\partial P_a$ è il poligono chiuso per $a$, $a + \omega_1$, $a + \omega_1 + \omega_2$, $a + \omega_2$, percorso in senso antiorario quando $\operatorname{Im}(\omega_2 / \omega_1) > 0$. D'ora in poi assumiamo questa orientazione; altrimenti si scambiano $\omega_1$ e $\omega_2$. La @fig:ell-parallelogram-contour mostra la curva.

::: figure fig:ell-parallelogram-contour {fig=n5-ell-parallelogram-contour width=0.55}
Il bordo di $P_a$, percorso in senso antiorario, con tre poli all'interno. La traslazione per $\omega_2$ porta il lato inferiore in quello superiore, che il bordo percorre in verso opposto. La traslazione per $\omega_1$ fa lo stesso per il lato sinistro e quello destro.
:::

::: lemma lem:ell-opposite-sides (I lati opposti si cancellano)
Sia $g$ continua su $\partial P_a$ e periodica rispetto a $\Lambda$ dove è definita vicino a $\partial P_a$. Allora $\int_{\partial P_a} g(z) \, dz = 0$.
:::

::: proof
Come mostra la @fig:ell-parallelogram-contour, il lato inferiore è $z = a + t \omega_1$, $0 \le t \le 1$, e il lato superiore è lo stesso percorso traslato di $\omega_2$ e percorso in verso opposto. Quindi i due integrali sono $\int_0^1 g(a + t\omega_1) \omega_1 \, dt$ e $-\int_0^1 g(a + \omega_2 + t\omega_1) \omega_1 \, dt$. Si cancellano, poiché $g(z + \omega_2) = g(z)$. I lati sinistro e destro si cancellano nello stesso modo, con $\omega_1$ al posto di $\omega_2$.
:::

::: lean lem:ell-opposite-sides
:::

::: theorem thm:ell-residue-sum (Secondo teorema di Liouville) {lean="none: rests on thm:res-residue-theorem"}
Sia $f$ ellittica e supponi che nessun polo di $f$ stia su $\partial P_a$. Allora la somma dei residui di $f$ nei suoi poli in $P_a$ è $0$.
:::

::: proof
Per il teorema dei residui (@thm:res-residue-theorem), $2\pi i$ volte la somma dei residui interni è $\int_{\partial P_a} f(z) \, dz$, e questo integrale è $0$ per il @lem:ell-opposite-sides.
:::

::: corollary cor:ell-no-order-one (Nessun polo semplice singolo) {lean="none: rests on thm:ell-residue-sum"}
Nessuna funzione ellittica ha un solo polo in $P_a$, se questo polo è semplice.
:::

::: proof
Un polo semplice ha residuo $\ne 0$ (@prop:res-simple-pole), quindi la somma dei residui non sarebbe $0$.
:::

La somma nel @thm:ell-residue-sum non dipende da $a$. Ogni polo in $P_a$ è congruente a esattamente un polo in $P_b$, e i residui in poli congruenti coincidono, poiché $f(z + \omega) = f(z)$ dà la stessa serie di Laurent attorno a $z_0$ e $z_0 + \omega$.

## L'ordine

::: definition def:ell-order (Ordine di una funzione ellittica)
L'**ordine di una funzione ellittica** $f$ è il numero dei suoi poli in un parallelogramma fondamentale $P_a$, ciascuno contato con il proprio ordine (@def:laur-order).
:::

::: lean def:ell-order
:::

L'ordine non dipende da $a$, con lo stesso ragionamento fatto per i residui. Una costante ha ordine $0$, e per il @thm:ell-liouville-constant è l'unico tipo di funzione ellittica di ordine $0$. Per il @cor:ell-no-order-one non esiste alcuna funzione ellittica di ordine $1$. Quindi una funzione ellittica non costante ha ordine almeno $2$.

::: theorem thm:ell-zeros-poles (Terzo teorema di Liouville) {lean="none: rests on thm:argp-argument-principle"}
Sia $f$ una funzione ellittica non costante di ordine $n$ e sia $c \in \mathbb{C}$. Allora l'equazione $f(z) = c$ ha esattamente $n$ soluzioni in $P_a$, ciascuna contata con la propria molteplicità.
:::

::: proof
La funzione $g = f - c$ è ellittica con gli stessi poli e gli stessi ordini di $f$, e non è la funzione nulla. Quindi $g'/g$ è ellittica. Scegli $a$ in modo che nessuno zero e nessun polo di $g$ stia su $\partial P_a$; il conteggio non dipende da $a$, con lo stesso ragionamento fatto per i residui. Per il principio dell'argomento (@thm:argp-argument-principle),
$$ \frac{1}{2\pi i} \int_{\partial P_a} \frac{g'(z)}{g(z)} \, dz = Z - N , $$
dove $Z$ è il numero degli zeri e $N = n$ il numero dei poli in $P_a$, contati con la molteplicità. L'integrale è $0$ per il @lem:ell-opposite-sides, quindi $Z = n$.
:::

## La relazione di Abel

::: theorem thm:ell-abel (Relazione di Abel) {lean="none: rests on thm:argp-argument-principle"}
Sia $f$ una funzione ellittica non costante. Siano $a_1, \dots, a_n$ i suoi zeri e $b_1, \dots, b_n$ i suoi poli in $P_a$, ciascuno elencato tante volte quante è la sua molteplicità, e nessuno su $\partial P_a$. Allora
$$ a_1 + \dots + a_n - (b_1 + \dots + b_n) \in \Lambda . $$ {#eq:ell-abel}
:::

::: proof
La funzione $z f'(z) / f(z)$ ha residuo $k z_0$ in uno zero o in un polo $z_0$ di ordine $\pm k$, poiché $f'/f$ vi ha residuo $\pm k$ (@prop:argp-log-derivative-residues). Quindi per il teorema dei residui
$$ \frac{1}{2\pi i} \int_{\partial P_a} z \frac{f'(z)}{f(z)} \, dz = \sum_j a_j - \sum_j b_j . $$
Il fattore $z$ non è periodico, quindi i lati non si cancellano più. Sul lato inferiore e su quello superiore, $z$ e $z + \omega_2$ differiscono di $\omega_2$, mentre $f'/f$ assume gli stessi valori. I due integrali danno
$$ -\omega_2 \int_a^{a + \omega_1} \frac{f'(z)}{f(z)} \, dz . $$
Lungo il segmento da $a$ a $a + \omega_1$, l'integrale di $f'/f$ è la variazione di un logaritmo continuo di $f$. I valori $f(a)$ e $f(a + \omega_1)$ coincidono, quindi la variazione è $2\pi i k$ per un intero $k$. I lati sinistro e destro danno $2\pi i l \, \omega_1$ per un intero $l$ nello stesso modo. Dividendo per $2\pi i$, la somma $\sum a_j - \sum b_j$ è $l \omega_1 - k \omega_2 \in \Lambda$.
:::

::: example ex:ell-order-two (Ordine due)
Sia $f$ di ordine $2$ con due poli semplici $b_1, b_2$ in $P_a$. Per il @thm:ell-residue-sum i loro residui sono $r$ e $-r$. Per il @thm:ell-zeros-poles, per ogni $c$ l'equazione $f = c$ ha due soluzioni $z_1, z_2$, e per il @thm:ell-abel $z_1 + z_2 \equiv b_1 + b_2$. Quindi le soluzioni vengono a coppie $z$ e $b_1 + b_2 - z$, e $f(b_1 + b_2 - z) = f(z)$ per ogni $z$.
:::

::: check chk:ell-liouville
Sia $f$ ellittica di ordine $3$. (a) Quante soluzioni ha $f(z) = 5$ in $P_a$? (b) Se i poli in $P_a$ sono un polo triplo in $b$, che cosa puoi dire della somma dei tre zeri? (c) Può $f$ avere un polo doppio in $b_1$ e un polo semplice in $b_2$, con residuo $1$ in $b_2$ e residuo $0$ in $b_1$?
:::
