---
title: Esercizi
source: content/F3-set-theory/06-cardinals/exercises.md
source_hash: "0cca03e8"
translator: agent
reviewed_by: ""
---

::: exercise exr:crd-compute {level=1}
Calcola ogni cardinale.

1. $5 + 7$, $5 \cdot 7$, $2^5$ e $5^2$
2. $\aleph_0 + 5$, $\aleph_0 \cdot 5$, $5^{\aleph_0}$ e $\aleph_0^5$
3. $\aleph_1 + \aleph_3$, $\aleph_1 \cdot \aleph_3$ e $\aleph_\omega + \aleph_2$
4. $0^0$, $0^{\aleph_0}$ e $1^{\aleph_1}$
:::

::: exercise exr:crd-familiar-sizes {level=1}
Trova il cardinale di ogni insieme: $\mathbb{Z}$; $\mathbb{Q} \times \mathbb{Q}$; l'insieme dei sottoinsiemi finiti di $\omega$; $\mathbb{R} \setminus \mathbb{Q}$; l'intervallo $[0, 1]$; l'insieme ${}^{\omega}\omega$ delle successioni di numeri naturali; $\mathcal{P}(\mathbb{Q})$.
:::

::: exercise exr:crd-which-cardinals {level=1}
Quali di questi ordinali sono cardinali? Per ciascuno che non lo è, indica il suo cardinale.

$0$, $1$, $100$, $\omega$, $\omega + 1$, $\omega \cdot \omega$, $\omega^\omega$, $\varepsilon_0$, $\omega_1$, $\omega_1 + \omega$, $\omega_1 \cdot 2$, $\omega_2$, $\omega_\omega$.
:::

::: exercise exr:crd-ordinal-or-cardinal {level=1}
Per ogni coppia, calcola l'ordinale del Capitolo 5 e il cardinale di questo capitolo.

1. $\omega + \omega$ e $\aleph_0 + \aleph_0$
2. $1 + \omega$, $\omega + 1$, e $1 + \aleph_0$, $\aleph_0 + 1$
3. $\omega \cdot 2$, $2 \cdot \omega$, e $\aleph_0 \cdot 2$, $2 \cdot \aleph_0$
4. $2^\omega$ e $2^{\aleph_0}$
:::

::: exercise exr:crd-double {level=2}
Sia $\kappa$ un cardinale infinito. Usa $\kappa \cdot \kappa = \kappa$, e non la @prop:crd-max, per dimostrare che $\kappa + \kappa = \kappa$. Poi dimostra che ogni insieme di grandezza $\kappa$ è l'unione di due insiemi disgiunti di grandezza $\kappa$.
:::

::: exercise exr:crd-aleph-zero-n {level=2}
Dimostra che $\aleph_0^n = \aleph_0$ per ogni numero naturale $n \ge 1$, per induzione su $n$, usando la funzione di accoppiamento di Cantor e senza usare il @thm:crd-hessenberg. Dai una biiezione esplicita da $\omega \times \omega \times \omega$ a $\omega$.
:::

::: exercise exr:crd-plane {level=2}
Dimostra che $|\mathbb{R} \times \mathbb{R}| = |\mathbb{R}|$ in due modi.

1. Con la @prop:crd-continuum e le leggi della @prop:crd-power-laws.
2. Con una biiezione esplicita da $\mathcal{P}(\omega) \times \mathcal{P}(\omega)$ a $\mathcal{P}(\omega)$.
:::

::: exercise exr:crd-power-laws {level=2}
1. Scrivi esplicitamente la biiezione del punto 3 della @prop:crd-power-laws, e dimostra che è una biiezione.
2. Dimostra che il punto 4 non vale per $\kappa = \lambda = \kappa' = 0$ e $\lambda' = 1$.
3. Dimostra che $(\kappa^\lambda)^\mu$ e $\kappa^{(\lambda^\mu)}$ possono essere diversi, con cardinali finiti.
:::

::: exercise exr:crd-pairings {level=2 compute=true}
Usa il pacchetto `examples/F3/pairing`, oppure calcola a mano.

1. Trova le posizioni di $(7, 3)$ e di $(3, 7)$ nell'enumerazione di Cantor e nell'ordine canonico.
2. Trova le coppie nelle posizioni $100$ e $1000$ in ciascun ordine.
3. Quali coppie $(x, y)$ con $x, y \le 4$ hanno la stessa posizione in entrambi gli ordini?
:::

::: exercise exr:crd-hartogs-bound {level=3}
Sia $A$ un insieme. Senza l'assioma della scelta, dai un'iniezione da $h(A)$ in $\mathcal{P}(\mathcal{P}(A \times A))$. Suggerimento: manda $\alpha$ in ll'insieme dei buoni ordinamenti $R \subseteq A \times A$ di tipo $\alpha$.
:::

::: exercise exr:crd-omega-one-square {level=3}
1. Mostra direttamente che l'ordine canonico su $\omega_1 \times \omega_1$ ha tipo $\omega_1$: ogni coppia ha un'infinità numerabile di predecessori.
2. Mostra che il prodotto ordinale $\omega_1 \cdot \omega_1$ del Capitolo 5 è maggiore di $\omega_1$, e che il suo cardinale è $\aleph_1$.
:::

::: exercise exr:crd-monotone {level=3}
Dimostra che l'insieme delle funzioni non decrescenti da $\mathbb{R}$ a $\mathbb{R}$ ha grandezza $\mathfrak{c}$. Usa il fatto che una tale funzione ha al più un'infinità numerabile di punti di discontinuità, e che è determinata dai suoi valori su $\mathbb{Q}$ e in quei punti.
:::

::: exercise exr:crd-countable-subsets {level=3}
1. Dimostra che $\mathbb{R}$ ha esattamente $\mathfrak{c}$ sottoinsiemi numerabili.
2. Dimostra che $\omega_1$ ha esattamente $2^{\aleph_0}$ sottoinsiemi numerabili.
:::

::: exercise exr:crd-aleph-omega-power {level=3}
Dimostra che $\aleph_\omega^{\aleph_0} > \aleph_\omega$ mediante un ragionamento diagonale. Supponiamo che $(g_\xi)_{\xi < \omega_\omega}$ elenchi tutte le funzioni da $\omega$ a $\omega_\omega$. Costruisci una funzione $h$ da $\omega$ a $\omega_\omega$ tale che $h(n)$ sia diverso da $g_\xi(n)$ per ogni $\xi < \omega_n$.
:::

::: exercise exr:crd-aleph-fixed-point {level=3}
Sia $\kappa_0 = \omega$, sia $\kappa_{n + 1} = \omega_{\kappa_n}$ e sia $\kappa = \sup_n \kappa_n$.

1. Dimostra che $\aleph_\kappa = \kappa$.
2. Dimostra che $\kappa$ è il più piccolo cardinale tale che $\aleph_\kappa = \kappa$.
3. Dimostra che un insieme di grandezza $\kappa$ è l'unione di un'infinità numerabile di insiemi di grandezza minore.
:::

::: exercise exr:crd-hessenberg-paper {level=4 source=hessenberg1906}
Leggi la parte dei *Grundbegriffe der Mengenlehre* di Hessenberg [@hessenberg1906] che tratta il prodotto di un aleph con sé stesso. Come dimostra Hessenberg che $\aleph_\alpha \cdot \aleph_\alpha = \aleph_\alpha$? Quale ordine sulle coppie usa, e come si confronta con l'ordine canonico della @def:crd-canonical-order e con la dimostrazione del @thm:crd-hessenberg?
:::

::: exercise exr:crd-hartogs-paper {level=4 source=hartogs1915}
Leggi l'articolo di Hartogs del 1915 [@hartogs1915]. Hartogs non aveva né gli ordinali di von Neumann né l'assioma di rimpiazzamento. Come costruisce un insieme ben ordinato che non si inietta in un dato insieme? Poi dimostra il suo secondo risultato: se due insiemi qualsiasi sono confrontabili rispetto a $\preceq$, allora ogni insieme ammette un buon ordinamento. Usa il @thm:crd-hartogs.
:::

::: exercise exr:crd-cantor-1878 {level=4 source=cantor1878}
Leggi l'articolo di Cantor del 1878 [@cantor1878]. Come mostra che un quadrato e un segmento hanno la stessa potenza? Una dimostrazione che intreccia le cifre di due numeri reali deve tenere conto dei reali che hanno due sviluppi. Come affronta il problema l'articolo? Confronta il suo risultato con la @prop:crd-continuum e con l'@exr:crd-plane.
:::
