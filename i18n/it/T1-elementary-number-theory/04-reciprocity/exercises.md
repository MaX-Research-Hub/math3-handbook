---
title: Esercizi
source: content/T1-elementary-number-theory/04-reciprocity/exercises.md
source_hash: "2c0b39a2"
translator: agent
reviewed_by: ""
---

::: exercise exr:rcp-compute {level=1}
Usa la reciprocità quadratica e le leggi supplementari per calcolare $\left(\frac{17}{101}\right)$, $\left(\frac{71}{73}\right)$ e $\left(\frac{-21}{31}\right)$. Tutti e tre i moduli sono primi.
:::

::: exercise exr:rcp-minus-three {level=1}
Dimostra che $\left(\frac{-3}{p}\right) = \left(\frac{p}{3}\right)$ per ogni primo $p > 3$. Elenca i primi minori di 50 per cui $-3$ è un quadrato.
:::

::: exercise exr:rcp-gauss-five {level=1}
Sia $\zeta = e^{2\pi i/5}$. Dimostra che $g = \zeta - \zeta^2 - \zeta^3 + \zeta^4 = 2\cos 72^\circ - 2\cos 144^\circ$, e usa $\cos 72^\circ = (\sqrt 5 - 1)/4$ per dimostrare che $g = \sqrt 5$.
:::

::: exercise exr:rcp-eisenstein-compute {level=1}
Usa il lemma di Eisenstein per calcolare $\left(\frac{5}{11}\right)$ e $\left(\frac{3}{13}\right)$. Verifica ogni risposta con una radice quadrata.
:::

::: exercise exr:rcp-seven {level=2}
Dimostra che $\left(\frac{7}{p}\right) = 1$ per un primo dispari $p \neq 7$ se e solo se $p \equiv \pm 1, \pm 3, \pm 9 \pmod{28}$.
:::

::: exercise exr:rcp-ten {level=2}
Trova le classi di $p$ modulo 40 per cui 10 è un quadrato modulo il primo $p$.
:::

::: exercise exr:rcp-jacobi-compute {level=2}
Il numero 10007 è primo. Calcola $\left(\frac{2024}{10007}\right)$ con l'@alg:rcp-jacobi, ed elenca le coppie $(a, n)$ di ogni giro. 2024 è un quadrato modulo 10007?
:::

::: exercise exr:rcp-jacobi-21 {level=2}
Elenca gli elementi invertibili $a$ modulo 21 con $\left(\frac{a}{21}\right) = 1$, e gli elementi invertibili che sono quadrati modulo 21. Quali elementi invertibili sono nel primo elenco ma non nel secondo?
:::

::: exercise exr:rcp-8k3 {level=2}
Siano $p_1, \dots, p_r$ primi $\equiv 3 \pmod 8$ e sia $N = (p_1 \cdots p_r)^2 + 2$. Dimostra che ogni fattore primo $q$ di $N$ soddisfa $\left(\frac{-2}{q}\right) = 1$, quindi $q \equiv 1$ o $3 \pmod 8$. Deduci che ci sono infiniti primi $\equiv 3 \pmod 8$.
:::

::: exercise exr:rcp-5k4 {level=2}
Sia $n \geq 2$ e $N = 5 (n!)^2 - 1$. Dimostra che ogni fattore primo $q$ di $N$ soddisfa $\left(\frac{5}{q}\right) = 1$, quindi $q \equiv \pm 1 \pmod 5$. Deduci che qualche fattore primo di $N$ è $\equiv 4 \pmod 5$ e supera $n$, e che ci sono infiniti primi $\equiv 4 \pmod 5$.
:::

::: exercise exr:rcp-test-pairs {level=2 compute=true}
Scrivi un programma che verifichi la reciprocità quadratica per tutte le coppie di primi dispari distinti minori di 1000, con il criterio di Eulero per ogni simbolo. Quante coppie hanno $p \equiv q \equiv 3 \pmod 4$? Confronta il tuo programma con il test in `examples/T1/qres/jacobi_test.go`.
:::

::: exercise exr:rcp-gauss-square-direct {level=3}
Questo esercizio dimostra $g^2 = \left(\frac{-1}{p}\right) p$ con i numeri complessi. Sia $g_b = \sum_a \left(\frac{a}{p}\right) \zeta^{ab}$, quindi $g_b = \left(\frac{b}{p}\right) g$ per la @prop:rcp-shift.

1. Dimostra che $g_b g_{-b} = \left(\frac{-1}{p}\right) g^2$ per $1 \leq b \leq p - 1$.
2. Sviluppa $\sum_{b=1}^{p-1} g_b g_{-b}$ come somma su $a$, $c$ e $b$, e somma prima su $b$.
3. Deduci che $(p - 1) \left(\frac{-1}{p}\right) g^2 = p (p - 1)$.
:::

::: exercise exr:rcp-squares-count {level=3}
Siano $p$ e $q$ primi dispari distinti, e sia $N$ il numero di soluzioni $(x_1, \dots, x_q)$ modulo $p$ di $x_1^2 + \dots + x_q^2 \equiv 1 \pmod p$. Prendi per buono che $N = p^{q-1} + p^{(q-1)/2} \left(\frac{(-1)^{(q-1)/2}}{p}\right)$.

1. Una rotazione delle coordinate trasforma soluzioni in soluzioni. Dimostra che $N \equiv 1 + \left(\frac{q}{p}\right) \pmod q$.
2. Riduci la formula per $N$ modulo $q$ con il criterio di Eulero, e deduci la reciprocità quadratica.
:::

::: exercise exr:rcp-fermat-divisors {level=3}
Sia $m \geq 2$ e sia $q$ un fattore primo di $F_m = 2^{2^m} + 1$. Dimostra che $q \equiv 1 \pmod{2^{m+2}}$. Verificalo per $641 \mid F_5$, e indica quali divisori da provare di $F_5$ restano sotto 700.
:::

::: exercise exr:rcp-composite-test {level=3}
Sia $n > 1$ dispari e non un quadrato. Dimostra che qualche elemento invertibile $a$ modulo $n$ ha $\left(\frac{a}{n}\right) = -1$. Suggerimento: un primo $p$ divide $n$ a una potenza dispari.
:::

::: exercise exr:rcp-eisenstein-even {level=4 source=eisenstein1844}
La nota di Eisenstein usa i numeri pari $u = 2, 4, \dots, p - 1$. Sia $p$ un primo dispari e $p \nmid a$, dove $a$ può essere pari. Scrivi $au = p \lfloor au/p \rfloor + r_u$.

1. Dimostra che i numeri $(-1)^{r_u} r_u$ sono congruenti modulo $p$ ai numeri pari $2, 4, \dots, p - 1$ in qualche ordine.
2. Deduci che $\left(\frac{a}{p}\right) = (-1)^{\sum_u r_u}$, e poi che $\left(\frac{a}{p}\right) = (-1)^{\sum_u \lfloor au/p \rfloor}$.
3. Verifica la formula per $a = 2$ e $p = 7$.
:::

::: exercise exr:rcp-rousseau {level=4 source=rousseau1991}
La dimostrazione di Rousseau confronta due insiemi di elementi invertibili modulo $pq$ che contengono ognuno uno tra $x$ e $-x$ per ogni elemento invertibile $x$. Per il teorema cinese dei resti, un elemento invertibile modulo $pq$ è una coppia di elementi invertibili modulo $p$ e $q$.

1. Sia $T$ l'insieme delle coppie $(a, b)$ con $1 \leq a \leq p - 1$ e $1 \leq b \leq (q - 1)/2$. Dimostra che il prodotto di $T$ è $\left((-1)^{(q-1)/2}, (-1)^{\frac{p-1}{2} \cdot \frac{q+1}{2}}\right)$.
2. Sia $S$ l'insieme degli elementi invertibili $x$ modulo $pq$ con $1 \leq x \leq (pq - 1)/2$. Dimostra che il prodotto di $S$ è $\equiv (-1)^{(q-1)/2} \left(\frac{q}{p}\right) \pmod p$ e $\equiv (-1)^{(p-1)/2} \left(\frac{p}{q}\right) \pmod q$.
3. I prodotti di $S$ e $T$ coincidono a meno di un segno comune. Deduci la reciprocità quadratica.
:::

::: exercise exr:rcp-lemmermeyer {level=4 source=lemmermeyer2000}
Il libro di Lemmermeyer elenca le dimostrazioni note della reciprocità quadratica. Classifica le otto dimostrazioni di Gauss per metodo, e indica quale di esse segue questo capitolo.
:::
