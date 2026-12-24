---
title: "Scegliere che cosa escludere"
source: content/S21-counting-and-probability/03-choosing-subsets/03-cmb-symmetry.md
source_hash: "c1ddff82"
translator: agent
reviewed_by: ""
---

Una classe ha 30 studenti e 28 di loro partono per una gita. In quanti modi l'insegnante può scegliere i 28 studenti? La formula dà $\binom{30}{28} = \frac{30!}{28! \, 2!}$. Ma c'è un modo più breve per vedere la risposta. Scegliere i 28 studenti che partono equivale a scegliere i 2 studenti che restano. Quindi la risposta è $\binom{30}{2} = \frac{30 \cdot 29}{2} = 435$.

::: theorem thm:cmb-symmetry (Simmetria)
Sia $0 \le k \le n$. Allora
$$ \binom{n}{k} = \binom{n}{n - k}. $$
:::

::: proof
La prima dimostrazione usa un conteggio. Sia $S$ un insieme di $n$ oggetti. Mettiamo in corrispondenza ogni sottoinsieme $A$ di $k$ elementi con il sottoinsieme degli oggetti che non sono in $A$. Questo secondo sottoinsieme ha $n - k$ elementi. Sottoinsiemi $A$ diversi escludono oggetti diversi, quindi sottoinsiemi diversi corrispondono a sottoinsiemi diversi. Ogni sottoinsieme $B$ di $n - k$ elementi corrisponde al sottoinsieme degli oggetti che non sono in $B$. Quindi la corrispondenza è biunivoca e i sottoinsiemi dei due tipi sono tanti gli uni quanti gli altri.

La seconda dimostrazione è algebrica. Per il @thm:cmb-formula,
$$ \binom{n}{n - k} = \frac{n!}{(n - k)! \, \bigl(n - (n - k)\bigr)!} = \frac{n!}{(n - k)! \, k!} = \binom{n}{k}. $$
:::

La @fig:cmb-symmetry mostra la corrispondenza per $n = 5$ e $k = 2$. Ogni colonna di 5 punti mostra un sottoinsieme di 2 elementi in colore. Gli altri 3 punti della colonna formano il sottoinsieme corrispondente di 3 elementi.

::: figure fig:cmb-symmetry {fig=s21-cmb-symmetry width=1}
I 10 sottoinsiemi di 2 elementi di $\{1, 2, 3, 4, 5\}$, con i 2 punti scelti in colore. I punti vuoti in ogni colonna formano un sottoinsieme di 3 elementi. Quindi $\binom{5}{2} = \binom{5}{3} = 10$.
:::

::: example ex:cmb-short (Usa il numero più piccolo)
$\binom{100}{98} = \binom{100}{2} = \frac{100 \cdot 99}{2} = 4950$. Inoltre $\binom{20}{17} = \binom{20}{3} = \frac{20 \cdot 19 \cdot 18}{6} = 1140$.
:::

## Tutti i sottoinsiemi

Per il @thm:mpr-subsets un insieme di $n$ elementi ha $2^n$ sottoinsiemi. Ognuno di essi ha un certo numero $k$ di elementi, da 0 a $n$. Se dividiamo i sottoinsiemi secondo il loro numero di elementi, il principio di addizione dà una nuova identità.

::: corollary cor:cmb-sum (La somma dei coefficienti binomiali)
Per ogni numero intero $n \ge 0$,
$$ \binom{n}{0} + \binom{n}{1} + \binom{n}{2} + \dots + \binom{n}{n} = 2^n. $$
:::

::: proof
Dividiamo i sottoinsiemi di un insieme di $n$ elementi in gruppi secondo il loro numero di elementi. Il gruppo dei sottoinsiemi con $k$ elementi ha $\binom{n}{k}$ membri, e ogni sottoinsieme appartiene esattamente a un gruppo. Per il @thm:mpr-addition il totale è la somma a sinistra. Per il @thm:mpr-subsets il totale è $2^n$.
:::

Per $n = 4$ l'identità dice $1 + 4 + 6 + 4 + 1 = 16$. Il Capitolo 5 dimostra la stessa identità per via algebrica, con il teorema binomiale (@prop:bnt-row-sum).

::: pitfall pit:cmb-not-fraction ($\binom{n}{k}$ non è una frazione)
Il simbolo $\binom{6}{2}$ non ha una linea tra 6 e 2. Non è $\frac{6}{2} = 3$. È il numero dei sottoinsiemi di 2 elementi di un insieme di 6 elementi, e $\binom{6}{2} = 15$. Inoltre, $\binom{n}{k}$ non è $\binom{k}{n}$: il numero più grande sta in alto.
:::

::: check chk:cmb-symmetry
1. Calcola $\binom{50}{48}$ e $\binom{15}{12}$.
2. Una pizzeria ha 10 ingredienti, e una pizza ne ha 7. In quanti modi puoi scegliere i ingredienti? Ragiona sugli ingredienti che escludi.
3. Verifica il @cor:cmb-sum per $n = 5$.
4. Quanti sottoinsiemi di $\{1, 2, \dots, 7\}$ hanno un numero dispari di elementi? Usa la simmetria, e confronta i sottoinsiemi con $k$ elementi con quelli con $7 - k$ elementi.
:::
