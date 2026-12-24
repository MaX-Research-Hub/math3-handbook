---
title: Esercizi
source: content/S21-counting-and-probability/05-binomial-expansion/exercises.md
source_hash: "f548b943"
translator: agent
reviewed_by: ""
---

::: exercise exr:bnt-expand {level=1}
Sviluppa (a) $(x + 1)^4$, (b) $(x - 2)^4$, (c) $(2 + y)^5$.
:::

::: exercise exr:bnt-six {level=1}
Scrivi la riga 6 del triangolo di Tartaglia, e sviluppa $(a + b)^6$ e $(a - b)^6$.
:::

::: exercise exr:bnt-coefficients {level=1}
Trova (a) il coefficiente di $x^4$ in $(x + 3)^7$, (b) il coefficiente di $x^2$ in $(1 - 2x)^6$.
:::

::: exercise exr:bnt-third {level=1}
Trova il terzo termine di $(x - 2)^{10}$.
:::

::: exercise exr:bnt-estimate-two {level=1}
Stima $1.01^8$ e $0.98^5$ con quattro cifre decimali usando i primi termini di uno sviluppo. Poi verifica con una calcolatrice.
:::

::: exercise exr:bnt-hundred-one {level=1}
Calcola $101^4$ e $1001^3$ con il teorema binomiale, senza calcolatrice.
:::

::: exercise exr:bnt-no-x {level=2}
Trova il termine senza $x$ in (a) $\left(x + \frac{1}{x}\right)^8$, (b) $\left(2x - \frac{1}{x^2}\right)^6$.
:::

::: exercise exr:bnt-plus-minus {level=2}
Semplifica $(a + b)^4 + (a - b)^4$. Poi trova $\left(\sqrt{2} + 1\right)^4 + \left(\sqrt{2} - 1\right)^4$ senza calcolatrice.
:::

::: exercise exr:bnt-find-n {level=2}
(a) In $(1 + x)^n$ il coefficiente di $x^2$ è 45. Trova $n$. (b) In $(1 + 2x)^n$ il coefficiente di $x$ è 24. Trova $n$ e il coefficiente di $x^2$.
:::

::: exercise exr:bnt-middle {level=2}
Trova il termine centrale di $\left(x - \frac{1}{x}\right)^{10}$.
:::

::: exercise exr:bnt-largest {level=2}
Quali coefficienti di $(1 + x)^{15}$ sono i più grandi? Trova il loro valore.
:::

::: exercise exr:bnt-three {level=2}
Dimostra che $\sum_{k=0}^{n} \binom{n}{k} 2^k = 3^n$ con il teorema binomiale. Poi dimostralo contando i modi di dare a ciascuno di $n$ studenti un distintivo rosso, bianco o blu.
:::

::: exercise exr:bnt-odd-committee {level=2}
Un club ha 10 membri. Quanti comitati con un numero dispari di membri può formare?
:::

::: exercise exr:bnt-two-chairs {level=3}
Dimostra che $\sum_{k=2}^{n} k(k - 1) \binom{n}{k} = n(n - 1) 2^{n-2}$ per ogni $n \ge 2$, con un conteggio.
:::

::: exercise exr:bnt-thousand {level=3}
$1.01^{1000}$ è maggiore di 1000? Decidi senza calcolatrice.
:::

::: exercise exr:bnt-divisible {level=3}
Usa il teorema binomiale per dimostrare che $6^n - 1$ è divisibile per 5 e che $9^n - 1$ è divisibile per 8, per ogni numero intero $n \ge 1$.
:::

::: exercise exr:bnt-last-digits {level=3}
Trova le ultime due cifre di $11^{10}$ e di $9^{10}$ senza calcolatrice.
:::

::: exercise exr:bnt-vandermonde {level=4}
Siano $m, n, r$ numeri interi con $r \le m$ e $r \le n$. Confronta i coefficienti di $x^r$ nei due membri di $(1 + x)^m (1 + x)^n = (1 + x)^{m+n}$, e dimostra che
$$ \sum_{k=0}^{r} \binom{m}{k} \binom{n}{r - k} = \binom{m + n}{r}. $$
Dai una seconda dimostrazione con un comitato di $r$ persone scelte tra $m$ donne e $n$ uomini. Poi dimostra che $\sum_{k=0}^{n} \binom{n}{k}^2 = \binom{2n}{n}$.
:::

::: exercise exr:bnt-root-three {level=4}
Dimostra che $\left(2 + \sqrt{3}\right)^n + \left(2 - \sqrt{3}\right)^n$ è un numero intero pari per ogni $n \ge 1$. Ricavane che $\left(2 + \sqrt{3}\right)^n$ è di poco minore di un numero intero, e trova questo numero per $n = 5$.
:::

## Parliamone

1. Le potenze di 11 mostrano le righe del triangolo di Tartaglia fino alla riga 4. Le potenze di 101 le mostrano a blocchi di due cifre, per esempio $101^2 = 10201$. Fino a quale riga funzionano? Perché?
2. Il capitolo dimostra il teorema binomiale due volte, contando stringhe e per induzione. Quale dimostrazione ti aiuta di più a ricordare la formula? Spiega a un amico la dimostrazione per conteggio usando le stringhe di lunghezza 3.
3. Un amico scrive $(a + b)^2 = a^2 + b^2$ «perché l'esponente entra nella parentesi». Quale esempio con numeri, e quale figura, useresti per convincerlo?

4. Progetto. La stima $1.05^n \approx 1 + 0.05n + \frac{n(n - 1)}{2} 0.05^2$ usa i primi tre termini del teorema binomiale. Costruisci una tabella con $n = 1, 2, \dots, 20$, la stima e il valore calcolato con una calcolatrice. Da quale $n$ in poi la stima sbaglia di più dell'1%? Spiega perché la stima è sempre troppo piccola.
