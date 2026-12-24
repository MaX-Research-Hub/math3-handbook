---
title: Le proprietà delle potenze
source: content/S15-polynomials-and-quadratic-equations/01-exponents/02-exp-laws.md
source_hash: "78141f2c"
translator: agent
reviewed_by: ""
---

Quanto vale $2^3 \cdot 2^4$? Potremmo calcolare $8 \cdot 16 = 128$. Ma possiamo anche contare i fattori. La potenza $2^3$ ha 3 fattori uguali a 2, e $2^4$ ne ha 4. Insieme formano un prodotto di $3 + 4 = 7$ fattori uguali a 2 (@fig:exp-product). Quindi $2^3 \cdot 2^4 = 2^7 = 128$, e non abbiamo bisogno di moltiplicare 8 per 16.

::: figure fig:exp-product {fig=s15-exp-product width=0.9}
Il prodotto $2^3 \cdot 2^4$ scritto per esteso. I 3 fattori di $2^3$ e i 4 fattori di $2^4$ stanno su un'unica riga di $3 + 4 = 7$ fattori, quindi il prodotto è $2^7$.
:::

Regole come questa sono le **proprietà delle potenze**. Sono cinque. In questa sezione gli esponenti $m$ e $n$ sono numeri interi con $m, n \ge 1$, e $a$ e $b$ sono numeri qualsiasi. Ogni dimostrazione conta i fattori e usa le proprietà commutativa e associativa della moltiplicazione: in un prodotto di più fattori possiamo cambiare l'ordine dei fattori e la posizione delle parentesi.

## Prodotti e potenze di potenze

::: proposition prop:exp-product (Prodotto di potenze con la stessa base)
Per tutti i numeri interi $m, n \ge 1$,
$$ a^m \cdot a^n = a^{m+n}. $$
:::

::: proof
Per la @def:exp-power, $a^m$ è un prodotto di $m$ fattori uguali ad $a$ e $a^n$ è un prodotto di $n$ fattori uguali ad $a$. Quindi $a^m \cdot a^n$ è un prodotto di $m$ fattori uguali ad $a$ seguiti da $n$ fattori uguali ad $a$. Per la proprietà associativa possiamo eliminare le parentesi attorno ai due gruppi e otteniamo un unico prodotto di $m + n$ fattori uguali ad $a$. Per la @def:exp-power, questo è $a^{m+n}$.
:::

::: proposition prop:exp-power (Potenza di una potenza)
Per tutti i numeri interi $m, n \ge 1$,
$$ \left(a^m\right)^n = a^{mn}. $$
:::

::: proof
La potenza $\left(a^m\right)^n$ è un prodotto di $n$ fattori, e ciascuno di essi è $a^m$, un prodotto di $m$ fattori uguali ad $a$. Scrivi gli $n$ gruppi come $n$ righe, ciascuna con $m$ fattori uguali ad $a$ (@fig:exp-power-grid). Le righe contengono in tutto $n \cdot m$ fattori uguali ad $a$, e per la proprietà associativa l'intero prodotto è $a^{mn}$.
:::

::: figure fig:exp-power-grid {fig=s15-exp-power-grid width=0.9}
(a) La potenza $\left(a^4\right)^3$: tre righe, e ogni riga è un fattore $a^4$. La griglia contiene $3 \cdot 4 = 12$ fattori uguali ad $a$. (b) La potenza $(ab)^3$: i fattori $a$ e $b$ stanno in coppie, e raccogliamo le $a$ in una riga e le $b$ in un'altra, quindi $(ab)^3 = a^3 b^3$.
:::

::: proposition prop:exp-product-base (Potenza di un prodotto)
Per ogni numero intero $n \ge 1$,
$$ (ab)^n = a^n b^n. $$
:::

::: proof
La potenza $(ab)^n$ è un prodotto di $n$ fattori uguali ad $ab$. Contiene $n$ fattori uguali ad $a$ e $n$ fattori uguali a $b$. Per le proprietà commutativa e associativa, mettiamo prima tutti i fattori uguali ad $a$ e poi tutti i fattori uguali a $b$ (@fig:exp-power-grid, pannello (b)). Il prodotto degli $n$ fattori uguali ad $a$ è $a^n$, e il prodotto degli $n$ fattori uguali a $b$ è $b^n$. Quindi $(ab)^n = a^n b^n$.
:::

::: example ex:exp-laws-use
(a) $x^5 \cdot x^3 = x^8$, per la @prop:exp-product.

(b) $\left(y^3\right)^4 = y^{12}$, per la @prop:exp-power.

(c) $(2x)^3 = 2^3 x^3 = 8x^3$, per la @prop:exp-product-base.

(d) $\left(3a^2 b\right)^2 = 3^2 \left(a^2\right)^2 b^2 = 9a^4 b^2$. Qui usiamo la @prop:exp-product-base per i tre fattori $3$, $a^2$ e $b$, e poi la @prop:exp-power.

(e) $2^{10} \cdot 5^{10} = (2 \cdot 5)^{10} = 10^{10}$. La proprietà della @prop:exp-product-base si usa anche da destra verso sinistra.
:::

::: pitfall pit:exp-multiply-bases ($2^3 \cdot 2^4$ è uguale a $4^7$?)
No. In $a^m \cdot a^n = a^{m+n}$ la base resta la stessa: $2^3 \cdot 2^4 = 2^7 = 128$, mentre $4^7 = 16\,384$. Inoltre gli esponenti si sommano, non si moltiplicano: $2^3 \cdot 2^4$ non è $2^{12}$. Gli esponenti si moltiplicano solo in una potenza di una potenza, come in $\left(2^3\right)^4 = 2^{12}$.
:::

## Quozienti

Per dividere potenze con la stessa base, semplifichiamo i fattori comuni.

::: proposition prop:exp-quotient (Quoziente di potenze con la stessa base)
Sia $a \ne 0$ e siano $m > n \ge 1$ numeri interi. Allora
$$ \frac{a^m}{a^n} = a^{m-n}. $$
:::

::: proof
Poiché $m > n$, il numero $m - n$ è un numero intero con $m - n \ge 1$. Per la @prop:exp-product, $a^{m-n} \cdot a^n = a^{(m-n)+n} = a^m$. Poiché $a \ne 0$, anche $a^n \ne 0$, perché un prodotto di numeri diversi da 0 è diverso da 0. Possiamo quindi dividere entrambi i membri di $a^{m-n} \cdot a^n = a^m$ per $a^n$ e ottenere $a^{m-n} = \frac{a^m}{a^n}$.
:::

La dimostrazione non conta i fattori, ma la @fig:exp-quotient mostra la stessa cosa contando: semplifichiamo gli $n$ fattori uguali ad $a$ del denominatore con $n$ fattori del numeratore, e restano $m - n$ fattori.

::: figure fig:exp-quotient {fig=s15-exp-quotient width=0.8}
Il quoziente $\frac{2^5}{2^3}$. Ognuno dei 3 fattori 2 al denominatore si semplifica con un fattore 2 al numeratore, e restano $5 - 3 = 2$ fattori: $\frac{2^5}{2^3} = 2^2$.
:::

::: proposition prop:exp-quotient-base (Potenza di un quoziente)
Sia $b \ne 0$ e sia $n \ge 1$ un numero intero. Allora
$$ \left(\frac{a}{b}\right)^n = \frac{a^n}{b^n}. $$
:::

::: proof
La potenza $\left(\frac{a}{b}\right)^n$ è un prodotto di $n$ frazioni $\frac{a}{b}$. Per moltiplicare frazioni, moltiplichiamo tra loro i numeratori e tra loro i denominatori. I numeratori danno $n$ fattori uguali ad $a$, cioè $a^n$, e i denominatori danno $n$ fattori uguali a $b$, cioè $b^n$. Quindi il prodotto è $\frac{a^n}{b^n}$.
:::

::: example ex:exp-quotients
(a) $\frac{7^9}{7^7} = 7^2 = 49$.

(b) $\frac{x^{10}}{x^4} = x^6$ per $x \ne 0$.

(c) $\left(\frac{2}{5}\right)^3 = \frac{2^3}{5^3} = \frac{8}{125}$.

(d) $\frac{12 a^5 b^3}{4 a^2 b} = \frac{12}{4} \cdot \frac{a^5}{a^2} \cdot \frac{b^3}{b} = 3 a^3 b^2$ per $a, b \ne 0$.
:::

## Le cinque proprietà insieme

Raccogliamo le cinque proprietà. Per numeri interi $m, n \ge 1$:

| Proprietà | Nome | Condizione |
| --- | --- | --- |
| $a^m a^n = a^{m+n}$ | prodotto di potenze | nessuna |
| $\left(a^m\right)^n = a^{mn}$ | potenza di una potenza | nessuna |
| $(ab)^n = a^n b^n$ | potenza di un prodotto | nessuna |
| $\frac{a^m}{a^n} = a^{m-n}$ | quoziente di potenze | $a \ne 0$, $m > n$ |
| $\left(\frac{a}{b}\right)^n = \frac{a^n}{b^n}$ | potenza di un quoziente | $b \ne 0$ |

Ogni passaggio di un calcolo con le potenze usa una di queste proprietà. Quando semplifichi, scrivi la proprietà che usi, almeno per i primi esercizi. Nella dimostrazione seguente scriviamo i motivi in una seconda colonna.

::: example ex:exp-two-column
Semplifica $\frac{\left(2x^3\right)^2 \cdot x}{4x^5}$ per $x \ne 0$.

| Passaggio | Motivo |
| --- | --- |
| $\left(2x^3\right)^2 = 2^2 \left(x^3\right)^2$ | potenza di un prodotto |
| $= 4x^6$ | potenza di una potenza, $3 \cdot 2 = 6$ |
| $4x^6 \cdot x = 4x^7$ | prodotto di potenze, $x = x^1$ |
| $\frac{4x^7}{4x^5} = \frac{4}{4} \cdot \frac{x^7}{x^5} = x^2$ | quoziente di potenze, $7 - 5 = 2$ |

Quindi l'espressione è uguale a $x^2$ per ogni $x \ne 0$.
:::

## Due regole false

Nessuna proprietà delle potenze riguarda le somme. Ecco due regole false che sembrano proprietà.

::: pitfall pit:exp-sum-power ($(a + b)^2$ è uguale a $a^2 + b^2$?)
No. La proprietà $(ab)^2 = a^2 b^2$ riguarda un prodotto. Per una somma è falsa: con $a = 3$ e $b = 4$ otteniamo $(3 + 4)^2 = 49$, ma $3^2 + 4^2 = 25$. Il Capitolo 4 mostra che $(a + b)^2 = a^2 + 2ab + b^2$. Un solo esempio con i numeri basta per mostrare che una regola è falsa. Un esempio così si chiama controesempio.
:::

::: pitfall pit:exp-sum-same-base ($2^3 + 2^4$ è uguale a $2^7$?)
No. La proprietà $a^m a^n = a^{m+n}$ riguarda un prodotto. Qui $2^3 + 2^4 = 8 + 16 = 24$, e $2^7 = 128$. È vero invece che $2^3 + 2^4 = 2^3 + 2^3 \cdot 2 = 2^3(1 + 2) = 3 \cdot 2^3$, per la proprietà distributiva.
:::

::: example ex:exp-sum-power-of-two
Dimostra che $2^n + 2^n = 2^{n+1}$ per ogni numero intero $n \ge 1$. Per la proprietà distributiva, $2^n + 2^n = 2 \cdot 2^n$. Per la @prop:exp-product con $2 = 2^1$, questo è $2^{n+1}$. Quindi $2^{10} + 2^{10} = 2^{11}$. Qui una somma di potenze è una potenza, ma solo perché le due potenze sono uguali.
:::

::: check chk:exp-laws
1. Scrivi come un'unica potenza: $a^4 \cdot a^6$, $\left(b^5\right)^3$, $\frac{c^{12}}{c^{4}}$ (con $c \ne 0$) e $3^5 \cdot 3$.
2. Semplifica $(-2a^3)^3$ e $\left(\frac{x^2}{3}\right)^2$.
3. Quale proprietà stabilisce che $5^7 \cdot 2^7 = 10^7$?
4. È vero che $3^2 + 3^2 + 3^2 = 3^3$? È vero che $3^2 + 3^2 = 3^4$?
:::
