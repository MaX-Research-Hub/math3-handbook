---
title: "Un termine di uno sviluppo"
source: content/S21-counting-and-probability/05-binomial-expansion/03-bnt-terms.md
source_hash: "91641513"
translator: agent
reviewed_by: ""
---

Lo sviluppo di $(2x - 3)^8$ ha 9 termini. Spesso ne serve solo uno, come il termine con $x^5$. Non è necessario scrivere gli altri otto.

## Il termine generale

::: definition def:bnt-general (Il termine generale)
Nello sviluppo $(a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k$, il termine
$$ \binom{n}{k} a^{n-k} b^k, \qquad 0 \le k \le n, $$
è il **termine generale**. Con $k = 0, 1, 2, \dots, n$ fornisce tutti i termini dello sviluppo, da sinistra a destra.
:::

Per trovare un termine, scrivi il termine generale per il binomio in questione, raccogli le potenze di $x$ e trova il $k$ che dà la potenza voluta.

::: example ex:bnt-coefficient (Il coefficiente di $x^5$ in $(2x - 3)^8$)
Poni $a = 2x$ e $b = -3$. Il termine generale è
$$ \binom{8}{k} (2x)^{8-k} (-3)^k = \binom{8}{k} 2^{8-k} (-3)^k x^{8-k}. $$
La potenza di $x$ è 5 quando $8 - k = 5$, quindi $k = 3$. Il termine è $\binom{8}{3} \cdot 2^5 \cdot (-3)^3 x^5 = 56 \cdot 32 \cdot (-27) x^5 = -48\,384 x^5$. Il coefficiente è $-48\,384$.
:::

::: example ex:bnt-constant (Il termine senza $x$)
Trova il termine di $\left(x^2 - \frac{1}{x}\right)^9$ che non contiene $x$. Poni $a = x^2$ e $b = -\frac{1}{x} = -x^{-1}$. Il termine generale è
$$ \binom{9}{k} (x^2)^{9-k} (-x^{-1})^k = (-1)^k \binom{9}{k} x^{18 - 2k - k} = (-1)^k \binom{9}{k} x^{18 - 3k}. $$
Non c'è $x$ quando $18 - 3k = 0$, quindi $k = 6$. Il termine è $(-1)^6 \binom{9}{6} = 84$. Lo stesso metodo mostra che lo sviluppo non ha un termine con $x^1$: l'equazione $18 - 3k = 1$ non ha soluzione intera $k$.
:::

::: pitfall pit:bnt-off-by-one (Il quarto termine ha $k = 3$)
I termini iniziano con $k = 0$. Quindi il primo termine ha $k = 0$ e il quarto termine ha $k = 3$. Per esempio, il quarto termine di $(x + 2)^7$ è $\binom{7}{3} x^4 \cdot 2^3 = 280x^4$, non $\binom{7}{4} x^3 \cdot 2^4 = 560x^3$. In questo caso la seconda risposta è il quinto termine.
:::

## Stime con i primi termini

Quando $b$ è piccolo, le potenze $b^k$ diventano piccole rapidamente e i primi termini dello sviluppo forniscono una buona stima.

::: example ex:bnt-estimate (Stima di $1.02^{10}$)
Scrivi $1.02 = 1 + 0.02$ e usa il @cor:bnt-special:
$$ 1.02^{10} = 1 + \binom{10}{1} 0.02 + \binom{10}{2} 0.02^2 + \binom{10}{3} 0.02^3 + \dots = 1 + 0.2 + 0.018 + 0.00096 + \dots $$
I primi quattro termini danno $1.21896$. Il termine successivo è $\binom{10}{4} 0.02^4 = 210 \cdot 0.00000016 \approx 0.00003$ e i termini che seguono sono ancora più piccoli. Quindi $1.02^{10} \approx 1.2190$ con quattro cifre decimali. Una calcolatrice dà $1.218994\dots$. Questa è la crescita di un capitale al tasso del 2% per 10 anni, come in S18: il capitale cresce di circa il 22%, non del 20%.
:::

## Dove i coefficienti sono massimi

La @fig:bnt-row-ten rappresenta la riga 10 del triangolo di Tartaglia. I coefficienti crescono fino al centro e poi decrescono, in modo simmetrico. Un breve calcolo spiega questo fatto e fornisce anche un metodo rapido per scrivere una riga.

::: figure fig:bnt-row-ten {fig=s21-bnt-row-ten width=0.85}
I coefficienti $\binom{10}{k}$ di $(a + b)^{10}$ come barre. Crescono da 1 fino a $\binom{10}{5} = 252$ al centro e poi decrescono di nuovo. Le due metà sono simmetriche, perché $\binom{10}{k} = \binom{10}{10 - k}$.
:::

::: proposition prop:bnt-rise (Da un coefficiente al successivo)
Per $0 \le k \le n - 1$,
$$ \binom{n}{k+1} = \binom{n}{k} \cdot \frac{n - k}{k + 1}. $$
Quindi i numeri della riga $n$ crescono finché $k < \frac{n - 1}{2}$ e poi decrescono. Se $n$ è pari, il numero massimo della riga $n$ è $\binom{n}{n/2}$. Se $n$ è dispari, i due numeri centrali $\binom{n}{(n-1)/2}$ e $\binom{n}{(n+1)/2}$ sono uguali e massimi.
:::

::: proof
Per la formula del Capitolo 3,
$$ \binom{n}{k+1} = \frac{n!}{(k + 1)!\,(n - k - 1)!} = \frac{n!}{k!\,(n - k)!} \cdot \frac{n - k}{k + 1} = \binom{n}{k} \cdot \frac{n - k}{k + 1}, $$
poiché $(k + 1)! = k! \,(k + 1)$ e $(n - k)! = (n - k - 1)! \,(n - k)$. Il fattore $\frac{n - k}{k + 1}$ è maggiore di 1 quando $n - k > k + 1$, cioè quando $k < \frac{n - 1}{2}$. È uguale a 1 quando $k = \frac{n - 1}{2}$, e questo accade solo per $n$ dispari, ed è minore di 1 quando $k > \frac{n - 1}{2}$.
:::

Con la proposizione possiamo scrivere la riga 10 da sinistra con una moltiplicazione e una divisione a ogni passo:
$$ 1, \quad 1 \cdot \tfrac{10}{1} = 10, \quad 10 \cdot \tfrac{9}{2} = 45, \quad 45 \cdot \tfrac{8}{3} = 120, \quad 120 \cdot \tfrac{7}{4} = 210, \quad 210 \cdot \tfrac{6}{5} = 252, $$
e il resto per simmetria.

::: check chk:bnt-terms
1. Trova il coefficiente di $x^3$ in $(x + 3)^6$ e il coefficiente di $x^2$ in $(1 - 2x)^7$.
2. Trova il quinto termine di $(a - b)^9$.
3. Trova il termine senza $x$ in $\left(x + \frac{2}{x}\right)^6$.
4. Stima $1.01^{6}$ con quattro cifre decimali usando i primi tre termini.
5. Scrivi la riga 8 del triangolo di Tartaglia con la @prop:bnt-rise, partendo da 1.
:::
