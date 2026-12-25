---
title: "Aree sotto la curva normale standard"
source: content/S22-statistics/04-normal-curve/03-nor-areas.md
source_hash: "9467fd85"
translator: agent
reviewed_by: ""
---

Un'area sotto una curva di densità è una proporzione. Per la curva normale standard non esiste una formula per queste aree con le funzioni di scuola, quindi le leggiamo da una tabella. Una sola tabella delle aree a sinistra è sufficiente, perché la simmetria della curva permette di ricavarne tutte le altre aree.

## La funzione $\Phi$

::: definition def:nor-cdf (L'area a sinistra)
Per un numero reale $z$, il numero $\Phi(z)$ è l'area sotto la curva normale standard a sinistra di $z$. La tabella dei valori di $\Phi$ è la **tabella della normale standard**. Il simbolo $\Phi$ è la phi maiuscola.
:::

La @fig:nor-areas(a) mostra $\Phi(1)$ come area colorata. Per la @prop:nor-point non importa se il punto $z$ stesso appartiene alla regione. La tabella seguente dà $\Phi(z)$ per $z$ da 0 a 2.9 con passi di 0.1. I valori sono stati calcolati al computer. Le calcolatrici e i fogli di calcolo danno $\Phi(z)$ per qualsiasi $z$, spesso con il nome «distribuzione normale» con media 0 e deviazione standard 1.

| $z$ | $\Phi(z)$ | $z$ | $\Phi(z)$ | $z$ | $\Phi(z)$ |
| --- | --- | --- | --- | --- | --- |
| 0.0 | 0.5000 | 1.0 | 0.8413 | 2.0 | 0.9772 |
| 0.1 | 0.5398 | 1.1 | 0.8643 | 2.1 | 0.9821 |
| 0.2 | 0.5793 | 1.2 | 0.8849 | 2.2 | 0.9861 |
| 0.3 | 0.6179 | 1.3 | 0.9032 | 2.3 | 0.9893 |
| 0.4 | 0.6554 | 1.4 | 0.9192 | 2.4 | 0.9918 |
| 0.5 | 0.6915 | 1.5 | 0.9332 | 2.5 | 0.9938 |
| 0.6 | 0.7257 | 1.6 | 0.9452 | 2.6 | 0.9953 |
| 0.7 | 0.7580 | 1.7 | 0.9554 | 2.7 | 0.9965 |
| 0.8 | 0.7881 | 1.8 | 0.9641 | 2.8 | 0.9974 |
| 0.9 | 0.8159 | 1.9 | 0.9713 | 2.9 | 0.9981 |

Altri tre valori sono usati spesso: $\Phi(1.645) = 0.9500$, $\Phi(1.96) = 0.9750$ e $\Phi(3) = 0.9987$.

::: figure fig:nor-areas {fig=s22-nor-areas width=0.95}
(a) L'area $\Phi(1) = 0.8413$ a sinistra di $z = 1$. (b) L'area a sinistra di $-1$ e l'area a destra di $1$ sono simmetriche, quindi entrambe valgono $1 - \Phi(1) = 0.1587$.
:::

## Le regole per le aree

La tabella non ha valori negativi di $z$: non servono.

::: proposition prop:nor-rules (Regole per le aree)
Sia $z$ un numero reale e $a < b$. Allora:

1. l'area a destra di $z$ è $1 - \Phi(z)$;
2. l'area tra $a$ e $b$ è $\Phi(b) - \Phi(a)$;
3. $\Phi(-z) = 1 - \Phi(z)$, e $\Phi(0) = \frac12$;
4. per $z > 0$, l'area tra $-z$ e $z$ è $2\Phi(z) - 1$.
:::

::: proof
Usiamo l'area totale 1 dell'@rem:nor-area-one, e il fatto che una retta ha area 0 (@prop:nor-point).

1. La retta verticale in $z$ divide la regione sotto la curva nella parte a sinistra di $z$ e la parte a destra. Le loro aree hanno somma 1. Quindi l'area a destra è $1 - \Phi(z)$.

2. La regione a sinistra di $b$ è formata dalla regione a sinistra di $a$ e dalla regione tra $a$ e $b$. Quindi $\Phi(b) = \Phi(a) + (\text{area tra } a \text{ e } b)$.

3. La riflessione rispetto all'asse $y$ manda il punto $(x, y)$ in $(-x, y)$. Per il @thm:nor-shape, punto 2, manda la curva in se stessa. Manda la regione sotto la curva a sinistra di $-z$ nella regione sotto la curva a destra di $z$. Una riflessione conserva le aree, quindi $\Phi(-z)$ è l'area a destra di $z$, che è $1 - \Phi(z)$ per il punto 1. Per $z = 0$ questo dice $\Phi(0) = 1 - \Phi(0)$, quindi $\Phi(0) = \frac12$.

4. Per le punti 2 e 3, l'area è $\Phi(z) - \Phi(-z) = \Phi(z) - \big(1 - \Phi(z)\big) = 2\Phi(z) - 1$.
:::

Il valore $\Phi(0) = \frac12$ conferma che 0 è la mediana della curva. Al crescere di $z$, la regione a sinistra di $z$ cresce, quindi $\Phi$ è crescente. I suoi valori sono compresi tra 0 e 1.

::: example ex:nor-areas (Quattro aree)
(a) L'area a sinistra di $1.3$ è $\Phi(1.3) = 0.9032$.

(b) L'area a destra di $0.8$ è $1 - \Phi(0.8) = 1 - 0.7881 = 0.2119$.

(c) L'area a sinistra di $-1.5$ è $\Phi(-1.5) = 1 - \Phi(1.5) = 1 - 0.9332 = 0.0668$.

(d) L'area tra $-0.5$ e $2$ è $\Phi(2) - \Phi(-0.5) = 0.9772 - (1 - 0.6915) = 0.9772 - 0.3085 = 0.6687$.
:::

Fai uno schizzo prima di calcolare. Colora l'area che ti interessa e stabilisci se è maggiore o minore di $\frac12$. In (b) l'area si trova a destra di un numero positivo, quindi deve essere minore di $\frac12$, e 0.2119 lo è.

::: example ex:nor-middle (Il centro della curva)
Per il punto 4, l'area tra $-1$ e 1 è $2 \times 0.8413 - 1 = 0.6826$. L'area tra $-2$ e 2 è $2 \times 0.9772 - 1 = 0.9544$, e tra $-3$ e 3 è $2 \times 0.9987 - 1 = 0.9974$. Con più cifre di $\Phi$ queste aree sono $0.6827$, $0.9545$ e $0.9973$. Quindi circa due terzi dell'area si trovano entro 1 dal centro, e solo circa lo 0.3% è fuori da $[-3, 3]$. L'area tra $-1.96$ e $1.96$ è $2 \times 0.975 - 1 = 0.95$, un numero che ritorna nel Capitolo 9.
:::

::: pitfall pit:nor-right-tail (A sinistra o a destra?)
La tabella dà l'area a sinistra. Uno studente che vuole l'area a destra di $z = 1.2$ legge $0.8849$ e si ferma. Ma questa è l'area a sinistra, e la risposta è $1 - 0.8849 = 0.1151$. Lo schizzo rivela l'errore: la coda a destra oltre un numero positivo è minore della metà.
:::

Tra i valori della tabella, $\Phi$ varia lentamente, quindi il valore più vicino in tabella è spesso sufficiente. Per $z = 1.25$, la tabella dà 0.8849 a 1.2 e 0.9032 a 1.3. A metà strada tra questi numeri c'è circa 0.894, e il valore esatto è 0.8944.

::: check chk:nor-areas
1. Trova l'area sotto la curva normale standard a sinistra di $-0.4$, a destra di $-0.4$, e tra $-0.4$ e $1.1$.
2. Trova l'area esterna all'intervallo $[-2.5, 2.5]$.
3. Senza la tabella, spiega perché $\Phi(0.3) + \Phi(-0.3) = 1$.
:::
