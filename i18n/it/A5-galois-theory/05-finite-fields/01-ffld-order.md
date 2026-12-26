---
title: Campi con $p^n$ elementi
source: content/A5-galois-theory/05-finite-fields/01-ffld-order.md
source_hash: "5345081a"
translator: agent
reviewed_by: ""
---

I campi $\mathbb{F}_p = \mathbb{Z}/p\mathbb{Z}$ sono i campi finiti di A2 e di A4. Questa sezione mostra che ogni campo finito ha un numero di elementi pari alla potenza di un primo, e costruisce i primi campi la cui cardinalità non è un numero primo.

## La cardinalità di un campo finito

::: definition def:ffld-finite-field (Campo finito)
Un **campo finito** è un campo con un numero finito di elementi. Un campo finito è chiamato anche **campo di Galois**.
:::

::: lean def:ffld-finite-field
:::

Un campo finito $F$ non può contenere $\mathbb{Q}$, quindi la sua caratteristica è un numero primo $p$, e il suo campo primo è $\mathbb{F}_p$. Allora $F$ è uno spazio vettoriale su $\mathbb{F}_p$ di qualche dimensione finita $n$, e ha $p^n$ elementi. Questo è l'enunciato della @prop:fld-finite-field-size di A2. Nel linguaggio del Capitolo 1, $F/\mathbb{F}_p$ è un'estensione finita di grado $n$.

Quindi nessun campo ha 6, 10 o 12 elementi. Resta la domanda inversa: per quali potenze di primi $q = p^n$ esiste un campo con $q$ elementi, e quanti sono? La @sec:ffld-exist risponde: esattamente uno per ogni $q$, a meno di isomorfismo.

## Costruire un campo da un polinomio irriducibile

Sia $f \in \mathbb{F}_p[x]$ irriducibile di grado $n$. Per il Capitolo 1, il quoziente $\mathbb{F}_p[x]/(f)$ è un campo, e i suoi elementi sono le classi dei polinomi di grado minore di $n$. Ce ne sono $p^n$, una per ogni scelta degli $n$ coefficienti. A4 ha dimostrato che esistono polinomi irriducibili di ogni grado (@cor:irrt-exists), quindi esiste un campo con $p^n$ elementi per ogni $p$ e $n$. La @sec:ffld-exist fornisce una seconda dimostrazione che non richiede conteggi.

::: example ex:ffld-f4 (Il campo con quattro elementi)
L'unico polinomio di secondo grado irriducibile su $\mathbb{F}_2$ è $x^2 + x + 1$, poiché $x^2$, $x^2 + 1 = (x + 1)^2$ e $x^2 + x$ hanno radici. Sia $\alpha$ la classe di $x$ in $\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$. Gli elementi sono $0, 1, \alpha, \alpha + 1$, e $\alpha^2 = \alpha + 1$. Quindi
$$ \alpha \cdot \alpha = \alpha + 1, \quad \alpha(\alpha + 1) = \alpha^2 + \alpha = 1, \quad (\alpha + 1)^2 = \alpha^2 + 1 = \alpha . $$
Il gruppo $\mathbb{F}_4^\times = \{1, \alpha, \alpha^2\}$ è ciclico di ordine 3, e $\alpha^2 = \alpha + 1 = \alpha^{-1}$.
:::

::: pitfall pit:ffld-not-zmod (Il campo con quattro elementi non è l'anello degli interi modulo 4)
L'anello $\mathbb{Z}/4\mathbb{Z}$ ha anch'esso quattro elementi, ma non è un campo: $2 \cdot 2 = 0$. In $\mathbb{F}_4$ si ha $1 + 1 = 0$, quindi il suo gruppo additivo è $\mathbb{Z}/2 \times \mathbb{Z}/2$, mentre $\mathbb{Z}/4\mathbb{Z}$ ha un elemento di ordine additivo 4. Per $n \geq 2$ il campo $\mathbb{F}_{p^n}$ non è mai $\mathbb{Z}/p^n\mathbb{Z}$.
:::

::: example ex:ffld-f8 (Il campo con otto elementi)
Il polinomio di terzo grado $x^3 + x + 1$ non ha radici in $\mathbb{F}_2$, quindi è irriducibile. In $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ la classe $\alpha$ di $x$ soddisfa $\alpha^3 = \alpha + 1$. Le sue potenze sono
$$ \begin{array}{c|ccccccc} k & 0 & 1 & 2 & 3 & 4 & 5 & 6 \\ \hline \alpha^k & 1 & \alpha & \alpha^2 & \alpha + 1 & \alpha^2 + \alpha & \alpha^2 + \alpha + 1 & \alpha^2 + 1 \end{array} $$
e $\alpha^7 = \alpha^3 + \alpha = 1$. Le sette potenze sono i sette elementi non nulli. I prodotti sono ora somme di esponenti: $(\alpha + 1)(\alpha^2 + 1) = \alpha^3\alpha^6 = \alpha^9 = \alpha^2$. Gli inversi sono differenze: $(\alpha + 1)^{-1} = \alpha^{-3} = \alpha^4 = \alpha^2 + \alpha$. La @fig:ffld-opening è la tabella moltiplicativa completa.
:::

## Un campo con nove elementi

Su $\mathbb{F}_3$ i quadrati sono $0$ e $1$, quindi $-1 = 2$ non è un quadrato e $x^2 + 1$ è irriducibile. Il campo $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$ è $\mathbb{F}_3[i]$ con $i^2 = -1$, un analogo dei numeri complessi. I suoi elementi sono $a + bi$ con $a, b \in \mathbb{F}_3$.

::: example ex:ffld-f9 (Le potenze di 1 + i nel campo con nove elementi)
In $\mathbb{F}_9 = \mathbb{F}_3[i]$, sia $g = 1 + i$. Allora $g^2 = 1 + 2i + i^2 = 2i$ e $g^4 = (2i)^2 = 4i^2 = -4 = 2$. Quindi $g^8 = 4 = 1$, e $g$ ha ordine 8. Le sue potenze sono
$$ 1,\ 1 + i,\ 2i,\ 1 + 2i,\ 2,\ 2 + 2i,\ i,\ 2 + i , $$
tutti gli otto elementi non nulli (@fig:ffld-f9). L'elemento $i$ ha ordine 4, quindi non genera tutti gli elementi non nulli. Il generatore $g$ è una radice di $x^2 + x + 2$, poiché $g^2 + g + 2 = 2i + 1 + i + 2 = 0$. Quindi $\mathbb{F}_3[x]/(x^2 + x + 2)$ è lo stesso campo in altre coordinate.
:::

::: figure fig:ffld-f9 {fig=a5-ffld-f9 width=0.6}
I nove elementi $a + bi$ di $\mathbb{F}_9 = \mathbb{F}_3[i]$, con $a$ lungo le colonne e $b$ lungo le righe. Le frecce seguono le potenze $(1 + i)^k$ per $k = 0, \dots, 7$; esse passano per ogni elemento non nullo e tornano a 1.
:::

In tutti e tre gli esempi un singolo elemento genera gli elementi non nulli tramite la moltiplicazione. La @sec:ffld-cyclic dimostra che ciò accade sempre.

::: check chk:ffld-order
1. Esiste un campo con 15 elementi? Con 25? Con 27?
2. In $\mathbb{F}_8$ dell'@ex:ffld-f8, calcola $(\alpha^2 + \alpha)(\alpha^2 + \alpha + 1)$ e $(\alpha^2 + 1)^{-1}$.
3. Dimostra che $x^2 + 1$ è riducibile su $\mathbb{F}_5$, e quindi che $\mathbb{F}_5[x]/(x^2 + 1)$ non è un campo.
:::
