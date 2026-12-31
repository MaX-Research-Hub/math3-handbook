---
title: Esercizi
source: content/G5-algebraic-topology/06-singular-homology/exercises.md
source_hash: "cdd3c7c4"
translator: agent
reviewed_by: ""
---

::: exercise exr:shom-dd-triangle {level=1}
Sia $X$ il complesso simpliciale ordinato di tutti i sottoinsiemi non vuoti di $\{ 0, 1, 2 \}$.

1. Scrivi $\partial [0, 1, 2]$ e $\partial \partial [0, 1, 2]$ termine per termine, e verifica che ogni vertice compare due volte con segni opposti.
2. Scrivi le matrici $D_1$ e $D_2$ di $\partial_1$ e $\partial_2$ nelle basi dell'@ex:shom-triangle, e verifica che $D_1 D_2 = 0$.
3. Trova l'omologia di $X$, e spiega la risposta con il @cor:shom-contractible.
:::

::: exercise exr:shom-three-points {level=1}
Sia $X = \{ p, q, r \}$ con la topologia discreta.

1. Descrivi tutti gli $n$-simplessi singolari di $X$, e dimostra che $C(X)$ è la somma diretta di tre copie del complesso di un punto.
2. Trova $H_n(X)$ e $\tilde{H}_n(X)$ per ogni $n$.
3. Trova $H_0(\mathbb{Q})$, dove $\mathbb{Q}$ ha la topologia di sottospazio di $\mathbb{R}$.
:::

::: exercise exr:shom-triangle-boundary {level=1}
Il bordo di un triangolo è una circonferenza.

1. Calcola l'omologia simpliciale del complesso con vertici $0$, $1$, $2$ e lati $[0, 1]$, $[0, 2]$, $[1, 2]$, con l'@alg:shom-homology.
2. Fai lo stesso per il complesso Delta della circonferenza con un vertice e un lato.
3. Fai lo stesso per il complesso Delta con due vertici $u$, $w$ e due lati, tutti e due da $u$ a $w$. Dai un generatore di $H^\Delta_1$ in ogni caso.
:::

::: exercise exr:shom-euler-count {level=1}
Calcola $V - E + F$ per l'icosaedro e per il cilindro $S^1 \times I$ diviso in $6$ triangoli con $6$ vertici. Usa i numeri di Betti di $S^2$ e di $S^1$, e l'@eq:shom-euler, per spiegare tutti e due i valori.
:::

::: exercise exr:shom-lean-triangle {level=1 lean=true}
Dimostra in Lean che $D_1 D_2 = 0$ per il bordo del triangolo $[0, 1, 2]$. Le righe di `d1` sono i vertici $0$, $1$, $2$ e le colonne i lati $[0, 1]$, $[0, 2]$, $[1, 2]$. La colonna `d2` è $\partial [0, 1, 2] = [1, 2] - [0, 2] + [0, 1]$.

```lean
import Mathlib.LinearAlgebra.Matrix.Notation

def d1 : Matrix (Fin 3) (Fin 3) ℤ := !![-1, -1, 0; 1, 0, -1; 0, 1, 1]

def d2 : Matrix (Fin 3) (Fin 1) ℤ := !![1; -1; 1]

example : d1 * d2 = 0 := by
  sorry
```
:::

::: exercise exr:shom-wedge {level=2}
Dai a $S^1 \vee S^1$ la struttura di complesso Delta con un vertice $v$ e due lati $a$ e $b$.

1. Calcola la sua omologia simpliciale.
2. Dagli una struttura di complesso simpliciale, con il minor numero possibile di vertici, e ricalcola con l'@alg:shom-homology.
3. Usa il @cor:shom-h1-examples per verificare $H_1$. Quali elementi di $\pi_1$ stanno nel nucleo dell'omomorfismo di Hurewicz?
:::

::: exercise exr:shom-klein-again {level=2}
La bottiglia di Klein è anche il quadrato con la parola $a a b b$ (la @prop:cw-klein-rp2 dimostra che è $\mathbb{R}P^2 \# \mathbb{R}P^2$).

1. Dimostra che un taglio del quadrato per una diagonale non dà un complesso Delta: uno dei due triangoli ha le sue tre frecce lungo un ciclo. Taglia invece il quadrato in quattro triangoli con tutte e due le diagonali, con un nuovo vertice al centro, e poni il centro per ultimo in ogni triangolo.
2. Calcola la sua omologia simpliciale, e confronta con la @prop:shom-klein.
3. Trova un $1$-ciclo la cui classe ha ordine $2$, e disegnalo sul quadrato.
:::

::: exercise exr:shom-chain-homotopic {level=2}
Siano $C$ e $D$ complessi di catene.

1. Dimostra che l'omotopia di catene è una relazione di equivalenza sulle applicazioni di catene $C \to D$.
2. Dimostra che se $f \simeq f'$ con $s$ e $g \colon D \to E$ è un'applicazione di catene, allora $g f \simeq g f'$ con $g s$.
3. Sia $C$ il complesso $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0$ nei gradi $1$ e $0$. Dimostra che l'identità di $C$ non è omotopa a $0$ come applicazione di catene, benché tutte e due inducano la stessa applicazione su $H_1(C) = 0$. Quale applicazione inducono su $H_0(C)$?
:::

::: exercise exr:shom-reduced-point {level=2}
1. Scrivi il complesso di catene aumentato di un punto, e dimostra direttamente che è esatto.
2. Dimostra che $\tilde{H}_n(X) = 0$ per ogni $n$ esattamente quando $X$ è connesso per archi e $H_n(X) = 0$ per ogni $n \ge 1$.
3. Sia $x_0 \in X$. Dimostra che $\tilde{H}_n(X)$ è isomorfo all'omologia del complesso quoziente $C(X) / C(\{ x_0 \})$. Usa l'applicazione costante $X \to \{ x_0 \}$, che è una retrazione.
:::

::: exercise exr:shom-mobius {level=2}
Il nastro di Möbius è il quadrato $[0, 1]^2$ con $(0, t) \sim (1, 1 - t)$.

1. Taglialo in due triangoli, e dagli una struttura di complesso Delta.
2. Calcola la sua omologia simpliciale.
3. Confronta con l'omologia di $S^1$ che il @thm:shom-homotopy-invariance e il @cor:shom-h1-examples danno. Quale $1$-ciclo lungo il bordo del nastro è omologo al doppio di un generatore?
:::

::: exercise exr:shom-dunce-hat {level=2}
Il cappello del matto è il triangolo con i suoi tre lati incollati secondo la parola $a a a^{-1}$.

1. Taglia il triangolo in triangoli in modo che il risultato sia un complesso Delta. Usa il minor numero possibile.
2. Calcola la sua omologia simpliciale.
3. Usa il @thm:shom-hurewicz e la @prop:cw-presentation per verificare $H_1$. Il cappello del matto è contraibile. È coerente con la tua risposta?
:::

::: exercise exr:shom-compute-snf {level=2 compute=true}
Usa le funzioni `Boundary`, `SNF` e `Homology` di `examples/G5/homology/homology.go`.

1. Calcola l'omologia del toro a $7$ vertici della @fig:cw-triangulation, del piano proiettivo a $6$ vertici della @sec:shom-simplicial, e del bordo del $4$-simplesso.
2. Stampa i fattori invarianti di ogni matrice di bordo, e verifica l'@eq:shom-euler in ogni caso.
3. Rimuovi un triangolo dal toro a $7$ vertici e ricalcola. Spiega perché $b_2$ scende a $0$ mentre $b_1$ resta $2$.
:::

::: exercise exr:shom-prism-proof {level=3}
Questo esercizio verifica il @thm:shom-homotopy-invariance con il prisma nei gradi bassi.

1. Per $n = 1$, scrivi $P \sigma$ come due $2$-simplessi singolari, ed elenca i sei lati dei loro bordi con i segni. Verifica che $\partial P \sigma + P \partial \sigma = g \circ \sigma - f \circ \sigma$.
2. Per $n = 2$, scrivi $P \sigma$ come tre $3$-simplessi singolari, e verifica la stessa identità. Disegna le dodici facce nella @fig:shom-prism.
3. Deduci il @thm:shom-homotopy-invariance per $H_1$ dalle parti 1 e 2 senza la @prop:shom-prism.
:::

::: exercise exr:shom-hurewicz-proof {level=3}
Sia $X$ connesso per archi, e siano $\Phi$ e $\gamma_x$ come nella dimostrazione del @thm:shom-hurewicz.

1. Dimostra che $\Phi$ ristretto a $Z_1(X)$ induce un omomorfismo $\bar{\Phi} \colon H_1(X) \to \pi_1(X, x_0)^{\mathrm{ab}}$.
2. Dimostra che $\bar{\Phi} \circ \bar{h}$ è l'identità, dove $\bar{h}$ è l'applicazione che $h$ induce sull'abelianizzazione.
3. Dimostra che $\bar{h} \circ \bar{\Phi}$ è l'identità, con il calcolo della dimostrazione che $h$ è suriettiva.
4. Dimostra che $\bar{\Phi}$ non dipende dalla scelta dei cammini $\gamma_x$.
:::

::: exercise exr:shom-torus-ranks {level=3}
Sia $X$ il toro a $7$ vertici della @fig:cw-triangulation, con i triangoli $\{ i, i+1, i+3 \}$ e $\{ i, i+2, i+3 \}$ modulo $7$.

1. Dimostra che $r_1 = 6$, poiché lo $1$-scheletro è un grafo connesso con $7$ vertici.
2. Dimostra che i $2$-cicli formano un gruppo di rango $1$: se un $2$-ciclo ha coefficiente $m$ in un triangolo, allora ha $\pm m$ nei vicini. Concludi che $r_2 = 13$.
3. Deduci $b_1 = 2$, e dimostra che $H_1$ non ha torsione con il @thm:shom-simplicial-singular e il @cor:shom-h1-examples.
:::

::: exercise exr:shom-genus-two {level=3}
La superficie $M_2$ è l'ottagono con la parola $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$.

1. Taglia l'ottagono in $6$ triangoli con le diagonali da un vertice. Dimostra che il risultato, con un vertice, $9$ lati e $6$ triangoli, è un complesso Delta per un opportuno ordine dei vertici di ogni triangolo.
2. Calcola la sua omologia simpliciale.
3. Verifica che $\chi = -2$, e confronta con la tabella della @sec:shom-comparison.
:::

::: exercise exr:shom-poincare1900 {level=4 source=poincare1900}
Poincaré [@poincare1900] calcolò i numeri di Betti dalle matrici di incidenza modulo primi, e trovò i coefficienti di torsione quando i conteggi modulo primi diversi non coincidevano. Sia $C$ un complesso di catene con $C_n = \mathbb{Z}^{c_n}$, e sia $p$ un primo. Riduci le matrici di bordo modulo $p$, e sia $b_n^{(p)}$ la dimensione dell'omologia sul campo $\mathbb{Z}/p$.

1. Dimostra che $b_n^{(p)} = b_n + t_n(p) + t_{n-1}(p)$, dove $t_n(p)$ è il numero di coefficienti di torsione di $H_n(C)$ divisibili per $p$.
2. Trova $b_n^{(2)}$ e $b_n^{(3)}$ per $\mathbb{R}P^2$ e per la bottiglia di Klein.
3. Dimostra che $\sum_n (-1)^n b_n^{(p)} = \sum_n (-1)^n b_n$ per ogni primo $p$.
4. Il piano proiettivo e un punto hanno gli stessi numeri di Betti su $\mathbb{Q}$. Quale primo li distingue?
:::

::: exercise exr:shom-noether1925 {level=4 source=noether1925}
Noether [@noether1925] osservò che i numeri di Betti e i coefficienti di torsione sono invarianti di un gruppo, e che i gruppi contengono più informazione dei numeri. Ecco tre esempi di questa informazione aggiuntiva.

1. Dimostra che l'applicazione $z \mapsto z^2$ di $S^1$ induce la moltiplicazione per $2$ su $H_1(S^1) \cong \mathbb{Z}$. I numeri di Betti delle due circonferenze possono vedere questa applicazione?
2. Sia $i \colon S^1 \to T^2$ l'inclusione della circonferenza $a$ della @fig:shom-torus-delta, e $q \colon T^2 \to S^1$ la proiezione sulla circonferenza $a$. Calcola $i_*$ e $q_*$ su $H_1$.
3. Sia $f \colon K \to S^1$ un'applicazione. Dimostra che $f_*$ è $0$ sulla torsione di $H_1(K)$. Dimostra che esiste un'applicazione $K \to S^1$ con $f_*$ suriettiva, usando la struttura di fibrato in circonferenze della bottiglia di Klein.
4. Spiega perché un enunciato come $H_1(X) \cong \pi_1(X, x_0)^{\mathrm{ab}}$ non può essere espresso solo con i numeri di Betti e i coefficienti di torsione.
:::
