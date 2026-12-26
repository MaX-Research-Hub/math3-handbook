---
title: Successioni esatte e diagrammi
source: content/A6-modules/02-exact-sequences/01-exsq-diagrams.md
source_hash: "d4190ed3"
translator: agent
reviewed_by: ""
---

## Successioni esatte di moduli

Sia $R$ un anello, non necessariamente commutativo. Una successione di omomorfismi di $R$-moduli sinistri
$$ \cdots \to M_{i-1} \xrightarrow{\ f_{i-1}\ } M_i \xrightarrow{\ f_i\ } M_{i+1} \to \cdots $$
è esatta in $M_i$ quando $\operatorname{im} f_{i-1} = \ker f_i$, ed è [[exact-sequence|esatta]] quando è esatta in ogni termine interno. Questa è la definizione di A2 (@def:quo-exact-sequence) e di A4, Capitolo 8, e usa solo nuclei e immagini, quindi vale alla lettera su qualsiasi anello. L'esattezza in $M_i$ ha due metà: $f_i f_{i-1} = 0$ dice che l'immagine sta nel nucleo, e l'altra metà dice che ogni elemento annullato da $f_i$ proviene da $M_{i-1}$.

::: example ex:exsq-two (Moltiplicazione per due)
La successione $0 \to \mathbb{Z} \xrightarrow{\ 2\ } \mathbb{Z} \xrightarrow{\ \pi\ } \mathbb{Z}/2 \to 0$, con $\pi$ la riduzione modulo $2$, è esatta. Nel primo $\mathbb{Z}$: la moltiplicazione per $2$ è iniettiva. Nel secondo $\mathbb{Z}$: l'immagine della prima applicazione è $2\mathbb{Z}$, i numeri pari, e questi sono i numeri che si riducono a $0$. In $\mathbb{Z}/2$: $\pi$ è suriettiva. La @fig:exsq-sequence segue gli elementi.
:::

::: figure fig:exsq-sequence {fig=a6-exsq-sequence width=0.85}
La successione $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ sugli interi da $-2$ a $2$ e da $-4$ a $4$. Ogni $n$ va in $2n$, e ogni $m$ va in $m$ modulo $2$. I numeri pari colorati sono l'immagine della prima applicazione e il nucleo della seconda.
:::

## Nuclei e conuclei

Il nucleo di $f: M \to N$ misura quanto $f$ è lontana dall'essere iniettiva. Il conucleo misura quanto è lontana dall'essere suriettiva: $\operatorname{coker} f = N / \operatorname{im} f$. Entrambi sono $R$-moduli sinistri, e la successione
$$ 0 \to \ker f \to M \xrightarrow{\ f\ } N \to \operatorname{coker} f \to 0 $$ {#eq:exsq-four-term}
è esatta, con l'inclusione a sinistra e l'applicazione quoziente a destra. Quindi $f$ è un isomorfismo esattamente quando il suo nucleo e il suo conucleo sono entrambi nulli.

Per un'applicazione lineare $A: V \to V$ di uno spazio vettoriale di dimensione finita, @eq:exsq-four-term diventa $0 \to \ker A \to V \to V \to \operatorname{coker} A \to 0$. Tagliala all'altezza dell'immagine: $0 \to \ker A \to V \to \operatorname{im} A \to 0$ e $0 \to \operatorname{im} A \to V \to \operatorname{coker} A \to 0$ sono successioni esatte brevi. Per A2 (@cor:quo-alternating-sum), $\dim V = \dim \ker A + \dim \operatorname{im} A$ e $\dim V = \dim \operatorname{im} A + \dim \operatorname{coker} A$. Quindi $\dim \ker A = \dim \operatorname{coker} A$. Lo stesso taglio funziona per qualsiasi successione esatta $0 \to V_1 \to \cdots \to V_n \to 0$ di spazi di dimensione finita, e dà $\sum_i (-1)^i \dim V_i = 0$ (@exr:exsq-alternating).

## Diagrammi commutativi

Un diagramma di moduli ha moduli nei suoi vertici e omomorfismi sulle sue frecce. Seguendo le frecce una dopo l'altra si ottiene un cammino, e ogni cammino dà un'applicazione composta.

::: definition def:exsq-commutative-diagram (Diagramma commutativo)
Un diagramma di moduli e omomorfismi è un *diagramma commutativo* quando due cammini qualsiasi con lo stesso inizio e la stessa fine danno la stessa composizione.
:::

::: lean def:exsq-commutative-diagram
:::

Per un quadrato con $f: A \to B$, $g: C \to D$ in alto e in basso e $a: A \to C$, $b: B \to D$ sui lati, la condizione è $bf = ga$. Un'applicazione tra successioni esatte brevi è un diagramma commutativo
$$ \begin{array}{ccccccccc} 0 & \to & A & \xrightarrow{f} & B & \xrightarrow{g} & C & \to & 0 \\ & & \downarrow a & & \downarrow b & & \downarrow c & & \\ 0 & \to & A' & \xrightarrow{f'} & B' & \xrightarrow{g'} & C' & \to & 0 \end{array} $$ {#eq:exsq-ses-map}
con righe esatte. Afferma $bf = f'a$ e $cg = g'b$.

::: example ex:exsq-multiplication (Moltiplicazione per un elemento del centro)
Sia $z$ un elemento del centro di $R$ (@def:rng-center). Per un modulo sinistro $M$, la moltiplicazione per $z$ è un omomorfismo $\mu_z: M \to M$, poiché $z(rm) = r(zm)$. Per qualsiasi omomorfismo $f: M \to N$, $f(zm) = zf(m)$, quindi $f\mu_z = \mu_z f$. Quindi la moltiplicazione per $z$ su ogni termine di una successione esatta breve dà un'applicazione tra successioni esatte brevi. Per $R = \mathbb{Z}$ e la successione $0 \to \mathbb{Z} \xrightarrow{m} \mathbb{Z} \to \mathbb{Z}/m \to 0$, la moltiplicazione per $n$ dà il diagramma della @sec:exsq-snake. Su $M_2(k)$, la moltiplicazione per una matrice che non è scalare non è un omomorfismo delle colonne, poiché non commuta con tutte le matrici di $M_2(k)$.
:::

## Diagrammi in una categoria {#sec:exsq-diagrams-link link=F6}

F6 definisce un [[commutative-diagram|diagramma commutativo]] in qualsiasi categoria (@def:cat-commutative-diagram), con oggetti nei vertici e morfismi sulle frecce. Gli $R$-moduli sinistri e i loro omomorfismi formano una categoria, e la @def:exsq-commutative-diagram è il caso di questa categoria. Il resto del capitolo ha bisogno solo della definizione qui sopra.

::: check chk:exsq-diagrams
1. La successione $0 \to \mathbb{Z}/2 \xrightarrow{f} \mathbb{Z}/4 \xrightarrow{g} \mathbb{Z}/4$, con $f(x) = 2x$ e $g(x) = 2x$, è esatta?
2. Trova il nucleo e il conucleo della moltiplicazione per $6$ su $\mathbb{Z}/9$.
3. Un quadrato ha $f = g = 2$ su $\mathbb{Z}$ e $a = 3$. Quale applicazione $b: \mathbb{Z} \to \mathbb{Z}$ lo rende commutativo?
:::
