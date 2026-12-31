---
title: Congruenze lineari
source: content/T1-elementary-number-theory/01-integers-mod-n/03-zn-linear.md
source_hash: "144cb20f"
translator: agent
reviewed_by: ""
---

Per un elemento invertibile $a$ si può dividere, quindi $ax \equiv b \pmod n$ ha un'unica soluzione $x \equiv a^{-1} b$. Questa sezione tratta ogni $a$, invertibile o divisore dello zero.

::: definition def:zn-linear-congruence (Congruenza lineare)
Sia $n \geq 2$ e siano $a$ e $b$ interi. Una **congruenza lineare** è una congruenza $ax \equiv b \pmod n$ nell'incognita $x$. Le sue soluzioni modulo $n$ sono le classi $x$ di $\mathbb{Z}/n\mathbb{Z}$ tali che $ax = b$.
:::

Considera $6x \equiv 4 \pmod{10}$. La moltiplicazione per 6 manda $0, 1, \dots, 9$ in $0, 6, 2, 8, 4, 0, 6, 2, 8, 4$. I valori sono le classi pari, ognuna presa due volte, e la @fig:zn-linear mostra le due frecce che terminano in 4. Quindi la congruenza ha le due soluzioni 4 e 9, mentre $6x \equiv 5 \pmod{10}$ non ne ha nessuna.

::: figure fig:zn-linear {fig=t1-zn-linear width=0.5}
L'applicazione $x \mapsto 6x$ su $\mathbb{Z}/10\mathbb{Z}$. Ogni freccia va da $x$ sul cerchio esterno a $6x$ sul cerchio interno. Solo le cinque classi pari sono raggiunte, ognuna da due frecce. Le frecce blu da 4 e 9 terminano in 4, le soluzioni di $6x \equiv 4 \pmod{10}$.
:::

::: theorem thm:zn-linear-congruence (Risoluzione di una congruenza lineare)
Sia $n \geq 2$ e sia $d = \gcd(a, n)$. La congruenza $ax \equiv b \pmod n$ ha una soluzione se e solo se $d \mid b$. In tal caso ha esattamente $d$ soluzioni modulo $n$. Se $x_0$ è una di esse, le altre sono
$$ x_0, \quad x_0 + \frac{n}{d}, \quad x_0 + 2 \frac{n}{d}, \quad \dots, \quad x_0 + (d - 1) \frac{n}{d} . $$
:::

::: proof
Se $ax - b = ny$ per interi $x$ e $y$, allora $d$ divide $ax - ny = b$. Viceversa, sia $d \mid b$. Per l'identità di Bézout (@thm:bezout) esistono $u$ e $v$ tali che $au + nv = d$. Moltiplica per $b/d$: allora $x_0 = u b/d$ soddisfa $a x_0 \equiv b \pmod n$.

Ora sia $x$ un intero qualsiasi. Allora $ax \equiv b$ vale esattamente quando $a(x - x_0) \equiv 0 \pmod n$, cioè quando $n \mid a(x - x_0)$. Dividi per $d$: questo significa $\frac{n}{d} \mid \frac{a}{d}(x - x_0)$. Poiché $\gcd(a/d, n/d) = 1$, il @lem:div-coprime-divides trasforma questa relazione in $\frac{n}{d} \mid x - x_0$. Quindi le soluzioni sono i numeri $x_0 + k n/d$. Per $k = 0, 1, \dots, d - 1$ sono diverse modulo $n$, e ogni altro $k$ restituisce una di queste classi.
:::

La dimostrazione è un algoritmo. Dividi $a$, $b$ e $n$ per $d$, risolvi la nuova congruenza modulo $n/d$, che ha coefficiente invertibile, ed elenca le $d$ classi modulo $n$ sopra la soluzione. F1 ha dimostrato lo stesso fatto per l'equazione $ax + ny = b$ (@prop:div-linear-solvable). Il teorema è quel fatto letto modulo $n$.

::: example ex:zn-linear-91 (Una congruenza con sette soluzioni)
Risolvi $91x \equiv 35 \pmod{133}$. L'algoritmo di Euclide dà $133 = 91 + 42$, $91 = 2 \cdot 42 + 7$ e $42 = 6 \cdot 7$, quindi $d = 7$. Poiché $7 \mid 35$, ci sono sette soluzioni. Dividi per 7: $13x \equiv 5 \pmod{19}$. L'inverso di 13 modulo 19 è 3, poiché $39 = 2 \cdot 19 + 1$, quindi $x \equiv 15 \pmod{19}$. Le soluzioni modulo 133 sono 15, 34, 53, 72, 91, 110 e 129.
:::

## Sistemi con un solo modulo

Due congruenze lineari in due incognite con lo stesso modulo si possono risolvere come a scuola, per eliminazione, ma solo la moltiplicazione per un elemento invertibile è sicura. Per esempio, prendi
$$ x + 2y \equiv 5, \qquad 3x + 4y \equiv 1 \pmod{11} . $$
Sottrai tre volte la prima dalla seconda: $-2y \equiv -14$, quindi $2y \equiv 14$ e $y \equiv 7$, poiché 2 è invertibile. Allora $x \equiv 5 - 14 = -9 \equiv 2$. Verifica: $3 \cdot 2 + 4 \cdot 7 = 34 = 3 \cdot 11 + 1$. A1 risolve sistemi di questo tipo su qualsiasi campo con l'eliminazione di Gauss. Su $\mathbb{Z}/n\mathbb{Z}$ con $n$ composto, un pivot deve essere un elemento invertibile, e questo può fallire.

::: pitfall pit:zn-divide-modulus (Dividi anche il modulo)
Da $12x \equiv 18 \pmod{30}$ viene la tentazione di dividere per 6 e scrivere $2x \equiv 3 \pmod{30}$. Questa congruenza non ha soluzioni, poiché $2x - 3$ è dispari. Il passo corretto consiste nel dividere anche il modulo: $2x \equiv 3 \pmod 5$, quindi $x \equiv 4 \pmod 5$. Modulo 30 questo dà le sei soluzioni 4, 9, 14, 19, 24 e 29, come afferma il @thm:zn-linear-congruence per $d = 6$.
:::

::: check chk:zn-linear
1. Quante soluzioni ha $15x \equiv 25 \pmod{35}$? Trovale tutte.
2. Per quali $b$ la congruenza $8x \equiv b \pmod{12}$ ha una soluzione?
3. Risolvi $x + y \equiv 3$, $x - y \equiv 1 \pmod 7$.
:::
