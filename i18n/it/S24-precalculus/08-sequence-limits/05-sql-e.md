---
title: "I numeri e e π come limiti"
source: content/S24-precalculus/08-sequence-limits/05-sql-e.md
source_hash: "2c425758"
translator: agent
reviewed_by: ""
---

In S18 abbiamo incontrato il numero $e$ come l'unico numero che si trova in tutti gli intervalli tra $a_n = \left(1 + \frac1n\right)^n$ e $b_n = \left(1 + \frac1n\right)^{n+1}$. In S19 abbiamo incontrato $\pi$ come la metà della lunghezza della circonferenza goniometrica. Ora possiamo dire entrambi i fatti nel linguaggio dei limiti, misurare quanto rapidamente le successioni si avvicinano ai loro limiti e dimostrare che $e$ non è una frazione.

## Il limite che definisce e

::: proposition prop:sql-e-limit (L'interesse composto tende a e)
$$ \lim_{n \to \infty} \left(1 + \frac1n\right)^n = e \qquad \text{e} \qquad \lim_{n \to \infty} \left(1 + \frac1n\right)^{n+1} = e. $$
:::

::: proof
Per la @def:enum-e, $a_n \le e \le b_n$ per ogni $n$. Inoltre $b_n - a_n = a_n\left(1 + \frac1n - 1\right) = \frac{a_n}{n}$, e $a_n < 3$ per la @prop:enum-between. Quindi
$$ 0 \le e - a_n \le b_n - a_n < \frac{3}{n}, \qquad 0 \le b_n - e \le b_n - a_n < \frac3n. $$
I termini agli estremi tendono a 0, e il teorema del confronto @thm:sql-squeeze dà i due limiti.
:::

Gli stessi intervalli danno un limite con il segno meno. Per $n \ge 2$, poni $m = n - 1$. Allora
$$ \left(1 - \frac1n\right)^n = \left(\frac{n - 1}{n}\right)^n = \frac{1}{\left(\frac{m + 1}{m}\right)^{m+1}} = \frac{1}{b_m}. $$
Al crescere di $n$ cresce anche $m$, e $b_m \to e$. Per la regola del quoziente, $\left(1 - \frac1n\right)^n \to \frac1e = 0.367\,879\ldots$ Un capitale che per $n$ volte perde la frazione $\frac1n$ del suo valore conserva circa il 37% del valore iniziale quando $n$ è grande.

::: pitfall pit:sql-one-power (Uno elevato a infinito)
«La base $1 + \frac1n$ tende a 1, e ogni potenza di 1 è 1, quindi $\left(1 + \frac1n\right)^n \to 1$.» È sbagliato, perché mentre la base scende verso 1 l'esponente cresce. Le regole del @thm:sql-rules riguardano un prodotto di un numero fisso di fattori, mentre qui il numero di fattori cresce con $n$. Una calcolatrice può commettere lo stesso errore. Per $n = 10^{16}$ memorizza $1 + 10^{-16}$ come 1 e mostra $\left(1 + \frac1n\right)^n = 1$.
:::

## Quanto è veloce

La stima $e - a_n < \frac3n$ dice la verità sulla velocità: l'errore di $a_n$ si riduce come $\frac1n$, e non più rapidamente.

| $n$ | 1 | 10 | 100 | 1000 |
|---|---|---|---|---|
| $a_n$ | 2 | 2.593\,742 | 2.704\,814 | 2.716\,924 |
| $e - a_n$ | 0.718 | 0.124\,5 | 0.013\,47 | 0.001\,358 |
| $n(e - a_n)$ | 0.718 | 1.245 | 1.347 | 1.358 |

L'ultima riga sembra tendere a $1.359 = \frac{e}{2}$, quindi $e - a_n$ è circa $\frac{e}{2n}$. Ogni nuova cifra decimale corretta richiede dieci volte più capitalizzazioni. Le somme di S18 vanno molto meglio. Poni $s_n = 1 + 1 + \frac{1}{2!} + \dots + \frac{1}{n!}$. Per il @thm:enum-series,
$$ 0 < e - s_n \le \frac{1}{n! \cdot n}, $$
quindi $s_n \to e$ per il teorema del confronto, con un errore che si riduce più rapidamente di $b^{-n}$ per ogni $b > 1$, per la @prop:sql-ladder. Già $s_{10} = 2.718\,281\,801$ ha sette decimali corretti. La @fig:sql-e-speed confronta i due errori.

::: figure fig:sql-e-speed {fig=s24-sql-e-speed width=0.9}
Gli errori $e - \left(1 + \frac1n\right)^n$ e $e - s_n$ su scala logaritmica. Il primo diminuisce lentamente, come $\frac{e}{2n}$. Il secondo diminuisce più rapidamente di ogni successione geometrica, ed è inferiore a $10^{-9}$ per $n = 12$.
:::

## Il numero e è irrazionale

La serie veloce fa di più che calcolare $e$. Il suo errore è così piccolo che $e$ non può essere una frazione.

::: theorem thm:sql-e-irrational (Il numero e è irrazionale)
Il numero $e$ non è un quoziente $\frac{p}{q}$ di due numeri interi.
:::

::: proof
Supponiamo che $e = \frac{p}{q}$ con numeri interi $p$ e $q \ge 1$. Poiché $2 < e < 3$, $e$ non è un numero intero, quindi $q \ge 2$. Prendiamo $j = q$ nel @thm:enum-series:
$$ s_q < e \le s_q + \frac{1}{q! \cdot q}. $$
Moltiplichiamo per $q!$. Il numero $M = q!\,s_q = q! + q! + \frac{q!}{2!} + \dots + \frac{q!}{q!}$ è intero, poiché ogni $\frac{q!}{k!}$ con $k \le q$ è intero. Anche il numero $q!\,e = (q - 1)!\,p$ è intero. Ma
$$ M < q!\,e \le M + \frac{1}{q} \le M + \frac12, $$
e nessun numero intero si trova strettamente sopra $M$ e al massimo $M + \frac12$. Quindi $e$ non è una frazione.
:::

La dimostrazione funziona perché la serie converge rapidamente. Per la lenta successione $a_n$ la stessa idea non funziona: il suo errore $\frac{e}{2n}$ è troppo grande per arrivare a una contraddizione con i numeri interi.

## π come limite di poligoni

Archimede calcolò $\pi$ a partire da poligoni regolari inscritti e circoscritti a una circonferenza. Dentro la circonferenza goniometrica, un poligono regolare con $n$ lati ha i lati tutti uguali, e a ciascuno corrisponde l'angolo al centro $\frac{2\pi}{n}$. La metà di un lato è $\sin\frac{\pi}{n}$, quindi il semiperimetro è
$$ p_n = n\sin\frac{\pi}{n}. $$
L'esagono dà $p_6 = 6 \cdot \frac12 = 3$, e il poligono con 12 lati dà $p_{12} = 3.105\,8\ldots$ (@fig:sql-polygon).

::: figure fig:sql-polygon {fig=s24-sql-polygon width=0.8}
Poligoni regolari con 6 e 12 lati inscritti nella circonferenza goniometrica. Il semiperimetro è $p_n = n\sin\frac{\pi}{n}$, e i poligoni riempiono il cerchio sempre meglio.
:::

::: proposition prop:sql-pi (I poligoni tendono alla circonferenza)
Per ogni numero intero $n \ge 3$,
$$ \pi - \frac{\pi^3}{2n^2} \le n\sin\frac{\pi}{n} < \pi, \qquad \text{quindi} \qquad \lim_{n \to \infty} n\sin\frac{\pi}{n} = \pi. $$
:::

::: proof
Poniamo $x = \frac{\pi}{n}$, quindi $0 < x < \frac{\pi}{2}$. Per il @thm:nfo-sinc, $\cos x < \frac{\sin x}{x} < 1$. Moltiplichiamo per $\pi = nx$: $\pi\cos x < n\sin x < \pi$. Per la formula di duplicazione e $|\sin u| \le |u|$,
$$ 1 - \cos x = 2\sin^2\frac{x}{2} \le 2 \cdot \frac{x^2}{4} = \frac{x^2}{2}. $$
Quindi $\pi\cos x \ge \pi - \frac{\pi x^2}{2} = \pi - \frac{\pi^3}{2n^2}$. I due estremi tendono a $\pi$, e il teorema del confronto dà il limite.
:::

Archimede raddoppiò il numero di lati da 6 a 12, 24, 48 e 96. Il poligono inscritto con 96 lati dà $p_{96} = 3.141\,03\ldots$, e il poligono circoscritto gli diede la stima dall'alto. Trovò che $\pi$ si trova tra $3\frac{10}{71}$ e $3\frac17$. La stima della proposizione mostra perché raddoppiare aiuta: ogni raddoppio divide per 4 la stima dell'errore.

::: check chk:sql-e
1. Trova $\lim_{n \to \infty} \left(1 + \frac{1}{2n}\right)^{2n}$ e $\lim_{n \to \infty} \left(1 + \frac1n\right)^{n+5}$.
2. Usa la tabella per stimare quanto deve essere grande $n$ perché $\left(1 + \frac1n\right)^n$ dia $e$ con quattro decimali.
3. Quale $n$ basta perché, per $s_n$, la stima dell'errore $\frac{1}{n! \cdot n}$ sia inferiore a $10^{-6}$?
4. Calcola $p_4 = 4\sin\frac{\pi}{4}$ e $p_8$, e confrontali con la stima della @prop:sql-pi.
:::
