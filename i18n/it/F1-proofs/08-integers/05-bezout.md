---
title: L'identità di Bézout
source: content/F1-proofs/08-integers/05-bezout.md
source_hash: "09089e4a"
translator: agent
reviewed_by: ""
---

Un negozio ha una bilancia e due tipi di pesi, da 5 grammi e da 3 grammi, quanti ne vuole. Può pesare 1 grammo di zafferano? Metti due pesi da 5 grammi su un piatto e tre pesi da 3 grammi sull'altro: la differenza è $2 \cdot 5 - 3 \cdot 3 = 1$ grammo. Con pesi da 4 grammi e da 6 grammi non si può: ogni somma o differenza di tali pesi è pari. La domanda è quali interi si possono scrivere come $ax + by$ con $x$ e $y$ interi, negativi ammessi. La risposta è: esattamente i multipli di $\gcd(a, b)$. Questa sezione lo dimostra e dà un algoritmo che trova $x$ e $y$.

## L'identità

::: theorem thm:bezout (Identità di Bézout)
Siano $a$ e $b$ interi, non entrambi 0. Esistono interi $x$ e $y$ tali che
$$ ax + by = \gcd(a, b) . $$
Inoltre, $\gcd(a, b)$ è il più piccolo intero positivo della forma $ax + by$ con $x, y \in \mathbb{Z}$.
:::

::: lean thm:bezout
:::

L'equazione $ax + by = \gcd(a, b)$ è l'**identità di Bézout**, e $x$ e $y$ sono coefficienti di Bézout. Per esempio, $\gcd(5, 3) = 1 = 5 \cdot 2 + 3 \cdot (-1)$, che è la pesata dello zafferano, e $\gcd(30, 12) = 6 = 30 \cdot 1 + 12 \cdot (-2)$.

La dimostrazione usa di nuovo il principio del buon ordinamento, come la dimostrazione del @thm:division-algorithm. Prendiamo la combinazione positiva più piccola di $a$ e $b$ e mostriamo che è il massimo comun divisore.

::: proof
Sia $S = \{ax + by \mid x, y \in \mathbb{Z} \text{ e } ax + by \geq 1\}$, un insieme di numeri naturali. Non è vuoto: con $x = a$ e $y = b$ si ottiene $a^2 + b^2 \geq 1$, poiché $a$ e $b$ non sono entrambi 0. Per il @thm:well-ordering, $S$ ha un elemento minimo $d = ax_0 + by_0$.

Per prima cosa, $d$ divide $a$. Dividiamo: $a = qd + r$ con $0 \leq r < d$. Allora
$$ r = a - q(ax_0 + by_0) = a(1 - qx_0) + b(-qy_0) $$
è una combinazione intera di $a$ e $b$. Se $r \geq 1$, allora $r \in S$ e $r < d$, il che contraddice la scelta di $d$. Quindi $r = 0$ e $d \mid a$. Allo stesso modo $d \mid b$. Quindi $d$ è un divisore comune e $d \leq \gcd(a, b)$.

In secondo luogo, $g = \gcd(a, b)$ divide $a$ e $b$, quindi divide $ax_0 + by_0 = d$, per la @prop:divides-rules, punto 3. Sia $g$ sia $d$ sono positivi, quindi $g \leq d$ per il punto 4. Quindi $d = g$.
:::

La dimostrazione mostra che il massimo comun divisore ha la forma $ax + by$, ma non dice come trovare $x$ e $y$. Ci arriviamo tra poco. Prima, una conseguenza: il massimo comun divisore è il più grande non solo per grandezza, ma anche per divisibilità.

::: corollary cor:div-divides-gcd (I divisori comuni dividono il massimo comun divisore)
Ogni divisore comune di $a$ e $b$ divide $\gcd(a, b)$.
:::

::: proof
Se $a = b = 0$, allora $\gcd(a, b) = 0$, e ogni intero divide 0. Altrimenti scrivi $\gcd(a, b) = ax + by$. Un divisore comune di $a$ e $b$ divide $ax + by$, per la @prop:divides-rules, punto 3.
:::

## L'algoritmo esteso

Per trovare $x$ e $y$, esegui l'algoritmo di Euclide e tieni traccia di ogni resto come combinazione intera di $a$ e $b$. I primi due numeri sono $a = a \cdot 1 + b \cdot 0$ e $b = a \cdot 0 + b \cdot 1$. Ogni nuovo resto è $r_{k+1} = r_{k-1} - q r_k$, quindi i suoi coefficienti sono i coefficienti di $r_{k-1}$ meno $q$ volte quelli di $r_k$. Questo è l'**algoritmo di Euclide esteso**. Eccolo per $a = 252$ e $b = 198$, di cui abbiamo trovato il massimo comun divisore nella @sec:gcd:

| resto | quoziente | $x$ | $y$ | verifica |
| --- | --- | --- | --- | --- |
| 252 | | 1 | 0 | $252 = 252 \cdot 1 + 198 \cdot 0$ |
| 198 | 1 | 0 | 1 | $198 = 252 \cdot 0 + 198 \cdot 1$ |
| 54 | 3 | 1 | $-1$ | $54 = 252 - 198$ |
| 36 | 1 | $-3$ | 4 | $36 = 198 - 3 \cdot 54$ |
| 18 | 2 | 4 | $-5$ | $18 = 54 - 36$ |
| 0 | | $-11$ | 14 | $0 = 36 - 2 \cdot 18$ |

Il quoziente in una riga è il quoziente del resto della riga precedente diviso per il resto di questa riga, e serve a costruire la riga successiva. La riga dell'ultimo resto non nullo dà $18 = 252 \cdot 4 + 198 \cdot (-5)$. Verifica: $1008 - 990 = 18$.

::: algorithm alg:extended-euclid (L'algoritmo di Euclide esteso)
1. dati $a, b \in \mathbb{N}$
2. poni $(r_0, x_0, y_0) = (a, 1, 0)$ e $(r_1, x_1, y_1) = (b, 0, 1)$
3. finché $r_1 \neq 0$
4. | poni $q$ uguale al quoziente di $r_0$ diviso per $r_1$
5. | poni $(r_0, x_0, y_0, r_1, x_1, y_1) = (r_1, x_1, y_1, r_0 - q r_1, x_0 - q x_1, y_0 - q y_1)$
6. restituisci $(r_0, x_0, y_0)$
:::

I numeri $r_0$ e $r_1$ cambiano come nell'@alg:euclid, quindi l'algoritmo si ferma, e alla fine $r_0 = \gcd(a, b)$. L'invariante del ciclo è $r_0 = a x_0 + b y_0$ e $r_1 = a x_1 + b y_1$. Vale all'inizio, e un passo lo mantiene, poiché
$$ r_0 - q r_1 = (a x_0 + b y_0) - q (a x_1 + b y_1) = a (x_0 - q x_1) + b (y_0 - q y_1) . $$
Quindi alla fine $\gcd(a, b) = a x_0 + b y_0$. Questo dimostra il @thm:bezout una seconda volta, per i numeri naturali, con un metodo che calcola $x$ e $y$. Le stesse righe in Go:

```go file=examples/F1/euclid/euclid.go region=extended
// Invariant: r0 = a*x0 + b*y0 and r1 = a*x1 + b*y1.
r0, x0, y0 := a, int64(1), int64(0)
r1, x1, y1 := b, int64(0), int64(1)
for r1 != 0 {
    q := r0 / r1
    r0, r1 = r1, r0-q*r1
    x0, x1 = x1, x0-q*x1
    y0, y1 = y1, y0-q*y1
}
return r0, x0, y0
```

I coefficienti di Bézout non sono unici. Da $18 = 252 \cdot 4 + 198 \cdot (-5)$ e $0 = 252 \cdot (-11) + 198 \cdot 14$ si ottiene $18 = 252 \cdot (4 - 11t) + 198 \cdot (-5 + 14t)$ per ogni intero $t$. L'@exr:div-all-solutions mostra che queste sono tutte le soluzioni.

## Quali equazioni hanno soluzioni

::: proposition prop:div-linear-solvable (Soluzioni intere di un'equazione lineare)
Siano $a$ e $b$ interi, non entrambi 0, e sia $c$ un intero. L'equazione $ax + by = c$ ha una soluzione con $x$ e $y$ interi se e solo se $\gcd(a, b) \mid c$.
:::

::: proof
Sia $g = \gcd(a, b)$. Se $ax + by = c$, allora $g$ divide $c$, poiché divide $a$ e $b$. Viceversa, sia $c = gk$. Per il @thm:bezout, $g = ax_0 + by_0$. Allora $c = a(kx_0) + b(ky_0)$.
:::

La @fig:bezout-line mostra le soluzioni come punti. L'equazione $ax + by = c$ è una retta nel piano, e una soluzione intera è un punto della retta con coordinate intere. La retta $3x + 5y = 1$ passa per punti così, distanti l'uno dall'altro un passo $(5, -3)$. La retta $4x + 6y = 1$ non passa per nessuno, poiché $\gcd(4, 6) = 2$ non divide 1.

::: figure fig:bezout-line {fig=f1-bezout-line width=1.0}
Punti interi su rette. (a) La retta $3x + 5y = 1$ passa per i punti interi $(-3, 2)$, $(2, -1)$ e $(7, -4)$. (b) La retta $4x + 6y = 1$ passa tra i punti interi e non ne incontra nessuno; la retta tratteggiata $4x + 6y = 2$ passa per i punti vuoti $(-1, 1)$ e $(2, -1)$.
:::

## Interi coprimi

::: definition def:coprime (Interi coprimi)
Due interi $a$ e $b$ sono **coprimi**, o primi tra loro, se $\gcd(a, b) = 1$.
:::

Quindi 15 e 28 sono coprimi, mentre 12 e 18 non lo sono. Due interi consecutivi sono coprimi (@ex:div-consecutive), e lo sono anche i numeri di Fibonacci consecutivi (@exr:div-fibonacci-coprime). Per il @thm:bezout e la @prop:div-linear-solvable, $a$ e $b$ sono coprimi se e solo se $ax + by = 1$ ha una soluzione intera. La @fig:visible-points dà un'immagine: un punto $(x, y)$ con coordinate intere positive ha $\gcd(x, y) = 1$ esattamente quando nessun altro punto intero sta sul segmento che lo unisce all'origine.

::: figure fig:visible-points {fig=f1-visible-points width=0.5}
I punti interi $(x, y)$ con $1 \leq x, y \leq 12$. I punti pieni hanno $\gcd(x, y) = 1$, e i punti vuoti no. Il raggio per $(6, 4)$ incontra prima $(3, 2)$; visto dall'origine, $(3, 2)$ nasconde $(6, 4)$, $(9, 6)$ e $(12, 8)$.
:::

Il prossimo lemma è il motivo principale per cui i numeri coprimi sono utili. È lo strumento che serve al Capitolo 9 per l'unicità della scomposizione in primi.

::: lemma lem:div-coprime-divides (Eliminare un fattore coprimo)
Siano $a$, $b$ e $c$ interi con $a \mid bc$ e $\gcd(a, b) = 1$. Allora $a \mid c$.
:::

::: proof
Per il @thm:bezout esistono $x$ e $y$ tali che $ax + by = 1$. Moltiplichiamo per $c$: $c = acx + bcy$. Ora $a$ divide $acx$, e $a$ divide $bcy$ perché $a \mid bc$. Quindi $a$ divide la loro somma, $c$.
:::

Questo completa l'@ex:div-combination. Avevamo $7 \mid 2(5n + 4)$, e $\gcd(7, 2) = 1$, quindi $7 \mid 5n + 4$. L'ipotesi $\gcd(a, b) = 1$ è necessaria: $6 \mid 4 \cdot 3$, ma $6 \nmid 3$.

::: corollary cor:div-coprime-product (Divisori coprimi)
Se $a \mid c$, $b \mid c$ e $\gcd(a, b) = 1$, allora $ab \mid c$.
:::

::: proof
Scriviamo $c = ak$. Allora $b \mid ak$ e $\gcd(b, a) = 1$, quindi $b \mid k$ per il @lem:div-coprime-divides. Scriviamo $k = bl$. Allora $c = abl$.
:::

Per esempio, un intero divisibile per 3 e per 4 è divisibile per 12. Il corollario non vale senza l'ipotesi: 12 è divisibile per 4 e per 6, ma non per 24.

## Il minimo comune multiplo

::: definition def:lcm (Minimo multiplo comune)
Siano $a$ e $b$ interi. Un intero $m$ con $a \mid m$ e $b \mid m$ è un **multiplo comune** di $a$ e $b$. Se $a$ e $b$ sono entrambi non nulli, il **minimo comune multiplo** $\operatorname{lcm}(a, b)$ è il più piccolo multiplo comune positivo. Poniamo anche $\operatorname{lcm}(a, 0) = \operatorname{lcm}(0, b) = 0$.
:::

I multipli comuni positivi di $a$ e $b$ includono $\lvert ab \rvert$, quindi per il principio del buon ordinamento ce n'è uno minimo. Per esempio, i multipli di 4 sono $4, 8, 12, 16, 20, 24, \dots$ e quelli di 6 sono $6, 12, 18, 24, \dots$, quindi $\operatorname{lcm}(4, 6) = 12$. Il minimo comune multiplo è il denominatore comune che usi per sommare le frazioni: $\frac14 + \frac16 = \frac{3}{12} + \frac{2}{12} = \frac{5}{12}$.

::: proposition prop:div-lcm-divides (I multipli comuni sono multipli del minimo comune multiplo)
Ogni multiplo comune di $a$ e $b$ è un multiplo di $\operatorname{lcm}(a, b)$.
:::

::: proof
Se $a$ o $b$ è 0, l'unico multiplo comune è 0, che è un multiplo di 0. Altrimenti sia $l = \operatorname{lcm}(a, b)$, sia $m$ un multiplo comune, e dividiamo: $m = ql + r$ con $0 \leq r < l$. Allora $r = m - ql$ è un multiplo comune, poiché $a$ e $b$ dividono sia $m$ sia $l$. Se $r \geq 1$, è un multiplo comune positivo minore di $l$, il che non è possibile. Quindi $r = 0$, e $l \mid m$.
:::

Il massimo comun divisore e il minimo comune multiplo sono collegati da una formula.

::: proposition prop:gcd-times-lcm (Il prodotto di massimo comun divisore e minimo comune multiplo)
Per interi positivi $a$ e $b$, $\gcd(a, b) \cdot \operatorname{lcm}(a, b) = ab$.
:::

::: proof
Sia $d = \gcd(a, b)$, e scriviamo $a = da'$ e $b = db'$. Da $d = ax + by$ si ottiene $d = d(a'x + b'y)$, quindi $a'x + b'y = 1$, e $a'$ e $b'$ sono coprimi. Sia $L = da'b'$. Allora $L = ab' = a'b$ è un multiplo comune di $a$ e $b$.

Sia $m$ un multiplo comune positivo, $m = ak = da'k$. Poiché $b = db'$ divide $m = da'k$, semplificando $d$ si ottiene $b' \mid a'k$. Essendo $\gcd(b', a') = 1$, il @lem:div-coprime-divides dà $b' \mid k$, diciamo $k = b't$ con $t \geq 1$. Allora $m = da'b't = Lt \geq L$. Quindi $L$ è il più piccolo multiplo comune positivo: $L = \operatorname{lcm}(a, b)$. Infine $d \cdot L = da' \cdot db' = ab$.
:::

Per $a = 252$ e $b = 198$ questo dà $\operatorname{lcm}(252, 198) = 252 \cdot 198 / 18 = 14 \cdot 198 = 2772$. Per calcolare un minimo comune multiplo, calcola il massimo comun divisore con l'algoritmo di Euclide e dividi; non serve un elenco di multipli.

Il massimo comun divisore e il minimo comune multiplo sono anche i due estremi del Capitolo 6. Ordina i divisori positivi di 60 per divisibilità, come nel diagramma di Hasse della @fig:hasse-divisors-12. Nella @fig:divisor-lattice-60 i divisori comuni di 12 e 20 sono i divisori sotto entrambi, e per il @cor:div-divides-gcd il più grande di essi in questo ordine è $\gcd(12, 20) = 4$. I multipli comuni sono gli elementi sopra entrambi, e per la @prop:div-lcm-divides il più piccolo di essi è $\operatorname{lcm}(12, 20) = 60$. Nelle parole del Capitolo 6, il minimo comune multiplo è l'estremo superiore (@def:least-upper-bound) di $\{a, b\}$ rispetto alla divisibilità, e il massimo comun divisore è l'estremo inferiore.

::: figure fig:divisor-lattice-60 {fig=f1-divisor-lattice-60 width=0.5}
I dodici divisori positivi di 60, ordinati per divisibilità: un segmento va da $d$ a $pd$ per un primo $p$. I divisori 12 e 20 sono in colore. Il loro massimo comun divisore 4 è il divisore più grande sotto entrambi, e il loro minimo comune multiplo 60 è quello più piccolo sopra entrambi.
:::

::: pitfall pit:div-bezout-converse
Da $ax + by = c$ puoi concludere che $\gcd(a, b)$ divide $c$, ma non che $\gcd(a, b) = c$. Per esempio, $3 \cdot 2 + 4 \cdot (-1) = 2$, ma $\gcd(3, 4) = 1$. Il viceversa vale solo per $c = 1$: se $ax + by = 1$, allora $\gcd(a, b)$ divide 1, quindi è 1. Per dimostrare che $d = \gcd(a, b)$, mostra che $d$ è un divisore comune e che $d = ax + by$ per certi interi $x$ e $y$.
:::

::: check chk:div-bezout
1. Trova interi $x$ e $y$ tali che $21x + 13y = 1$, con l'algoritmo esteso.
2. L'equazione $6x + 15y = 9$ ha una soluzione intera? E $6x + 15y = 10$?
3. Calcola $\operatorname{lcm}(21, 6)$ con la @prop:gcd-times-lcm.
4. Dimostra che se $\gcd(a, b) = 1$, allora $\gcd(a, a + b) = 1$.
:::
