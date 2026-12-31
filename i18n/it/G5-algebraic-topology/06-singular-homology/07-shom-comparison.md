---
title: Simpliciale e singolare
source: content/G5-algebraic-topology/06-singular-homology/07-shom-comparison.md
source_hash: "2384dbc6"
translator: agent
reviewed_by: ""
---

Ora abbiamo due teorie di omologia. L'omologia simpliciale è finita e calcolabile, ma dipende da un complesso Delta. L'omologia singolare dipende solo dallo spazio, ma le sue catene hanno basi non numerabili. Questa sezione mette in relazione la prima con la seconda, afferma che l'applicazione è un isomorfismo e trae le conseguenze: i numeri di Betti e la caratteristica di Eulero sono invarianti dello spazio.

## L'applicazione di confronto

Sia $X$ un complesso Delta con spazio $|X|$. Ogni $n$-simplesso $x$ ha la sua applicazione caratteristica $\sigma_x \colon \Delta^n \to |X|$, un simplesso singolare di $|X|$. Definisci $\theta \colon C^\Delta_n(X) \to C_n(|X|)$ sulla base ponendo $\theta(x) = \sigma_x$.

::: lemma lem:shom-comparison-chain-map (L'applicazione di confronto è un'applicazione di catene) {lean="none: the statement uses the space of a Delta complex, which this library has not defined yet"}
Per ogni $n$-simplesso $x$ e ogni $i$, $\sigma_x \circ \delta_i = \sigma_{d_i x}$. Quindi $\theta$ è un'applicazione di catene e induce omomorfismi $\theta_* \colon H^\Delta_n(X) \to H_n(|X|)$.
:::

::: proof
Per $t \in \Delta^{n-1}$, la relazione della @def:shom-delta-complex dà $\sigma_x(\delta_i t) = [x, \delta_i t] = [d_i x, t] = \sigma_{d_i x}(t)$. Quindi
$$ \partial \theta(x) = \sum_i (-1)^i \sigma_x \circ \delta_i = \sum_i (-1)^i \sigma_{d_i x} = \theta(\partial x) , $$
e la @prop:shom-chain-map-homology dà $\theta_*$.
:::

::: theorem thm:shom-simplicial-singular (L'omologia simpliciale e quella singolare coincidono) {lean="none: the statement uses the space of a Delta complex, which this library has not defined yet"}
Per ogni complesso Delta $X$ e ogni $n$, l'applicazione $\theta_* \colon H^\Delta_n(X) \to H_n(|X|)$ è un isomorfismo.
:::

La Sezione 7.3 dimostra il teorema. La dimostrazione richiede la successione esatta lunga di una coppia e l'escissione, che confrontano l'omologia di $|X|$ con quella dei suoi scheletri. Il primo caso è già visibile ora. Per $n = 0$, i vertici di $X$ che sono uniti da una catena di lati hanno la stessa classe in $H^\Delta_0(X)$, e queste classi sono le componenti per archi di $|X|$. Quindi $H^\Delta_0(X) \cong H_0(|X|)$ per il @thm:shom-h0. Per $n = 1$ e un $X$ connesso, il @thm:shom-hurewicz e la @prop:cw-presentation danno $H_1(|X|)$ a partire dallo $2$-scheletro, e la forma normale di Smith dà lo stesso gruppo a partire dai bordi simpliciali.

## Conseguenze

Con il teorema possiamo leggere l'omologia singolare da qualsiasi struttura di complesso Delta. Dall'@ex:shom-tetrahedron, dalla @prop:shom-torus, dalla @prop:shom-rp2 e dalla @prop:shom-klein,
$$ H_n(S^2) \cong \mathbb{Z}, 0, \mathbb{Z} , \qquad H_n(T^2) \cong \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z} , $$
$$ H_n(\mathbb{R}P^2) \cong \mathbb{Z}, \mathbb{Z}/2, 0 , \qquad H_n(K) \cong \mathbb{Z}, \mathbb{Z} \oplus \mathbb{Z}/2, 0 $$
per $n = 0, 1, 2$, e $H_n = 0$ per $n \ge 3$. In particolare $S^2$ non è contraibile, poiché $H_2(S^2) \ne 0$, e $S^2$, $T^2$, $\mathbb{R}P^2$ e $K$ hanno quattro tipi omotopici diversi. Il Capitolo 3 ha trovato lo stesso risultato con $\pi_1$, ma qui i gruppi sono abeliani e vengono da matrici.

Altre tre conseguenze sono immediate. Prima, due complessi Delta con spazi omeomorfi hanno omologia simpliciale isomorfa, poiché tutti e due sono l'omologia singolare dello spazio. Il toro a $7$ vertici della @fig:shom-snf e il toro con un vertice danno gli stessi gruppi, come ha trovato il programma. Seconda, se $X$ non ha simplessi di dimensione superiore a $d$, allora $H_n(|X|) = 0$ per $n > d$, poiché $C^\Delta_n(X) = 0$. Terza, se $X$ è finito, tutti i gruppi $H_n(|X|)$ sono finitamente generati. La definizione di omologia singolare non mostra nessuno di questi fatti.

## Numeri di Betti

::: definition def:shom-betti (Numero di Betti)
Sia $X$ uno spazio i cui gruppi di omologia sono finitamente generati. Il **numero di Betti di uno spazio** $X$ in grado $n$ è il rango $b_n(X)$ di $H_n(X)$ (@def:fab-rank). I fattori invarianti del sottogruppo di torsione di $H_n(X)$ sono i suoi coefficienti di torsione.
:::

Per il @thm:fab-structure, $H_n(X) \cong \mathbb{Z}^{b_n(X)} \oplus \mathbb{Z}/d_1 \oplus \cdots \oplus \mathbb{Z}/d_k$, con i coefficienti di torsione $d_1 \mid d_2 \mid \cdots \mid d_k$ maggiori di $1$. Questi numeri determinano il gruppo. Il numero di Betti $b_n$ è anche la dimensione dello spazio vettoriale $H_n(X) \otimes \mathbb{Q}$, e il @thm:shom-snf-homology dà $b_n = c_n - r_n - r_{n+1}$ per un complesso finito.

::: proposition prop:shom-euler (La caratteristica di Eulero) {lean="none: this library has not stated it yet"}
Sia $C$ un complesso di catene con $C_n = \mathbb{Z}^{c_n}$, e $c_n = 0$ per $n < 0$ e $n > N$. Allora
$$ \sum_{n=0}^{N} (-1)^n c_n = \sum_{n=0}^{N} (-1)^n \operatorname{rank} H_n(C) . $$
:::

::: proof
Per il @thm:shom-snf-homology, $\operatorname{rank} H_n(C) = c_n - r_n - r_{n+1}$, con $r_0 = r_{N+1} = 0$. Nella somma alternata di $r_n + r_{n+1}$ ogni $r_n$ con $1 \le n \le N$ compare due volte, con i segni $(-1)^n$ e $(-1)^{n-1}$. Quindi si cancella, e la somma di $(-1)^n (r_n + r_{n+1})$ è $0$.
:::

Per un complesso Delta finito $X$, il numero $\chi(X) = \sum_n (-1)^n c_n$, con $c_n$ il numero di $n$-simplessi, è la caratteristica di Eulero. Per la @prop:shom-euler e il @thm:shom-simplicial-singular,
$$ \chi(X) = \sum_n (-1)^n b_n(|X|) , $$ {#eq:shom-euler}
che dipende solo dallo spazio $|X|$. Questa è la ragione del conteggio di Eulero nella @sec:shom-examples. Ogni triangolazione della sfera ha $V - E + F = b_0 - b_1 + b_2 = 1 - 0 + 1 = 2$. Ogni triangolazione del toro ha $V - E + F = 1 - 2 + 1 = 0$. Lo stesso vale per ogni complesso CW finito con $c_n$ celle di dimensione $n$, cosa che il Capitolo 8 dimostra con l'omologia cellulare. Per una parola di un poligono, l'@eq:shom-euler spiega il numero $\chi(w)$ del Capitolo 5.

## Le superfici

La caratteristica di Eulero dà $b_2$ di ogni superficie chiusa. Poni un nuovo vertice al centro del poligono di $M_g$, con $4 g$ lati, e uniscilo agli angoli. Questo taglia il poligono in $4 g$ triangoli, e ponendo il centro per ultimo in ogni triangolo ottieni un complesso Delta. Ha $2$ vertici, $2 g + 4 g$ lati e $4 g$ triangoli, quindi $\chi = 2 - 2 g$. Con $b_0 = 1$ e $b_1 = 2 g$ dal @cor:shom-h1-examples, l'@eq:shom-euler dà $b_2(M_g) = 1$. Allo stesso modo il poligono di $N_h$ dà $\chi = 2 - 3 h + 2 h = 2 - h$, e con $b_1(N_h) = h - 1$ ottieni $b_2(N_h) = 0$. Poiché $H_2$ di un complesso di dimensione $2$ è il gruppo dei $2$-cicli, un sottogruppo di un gruppo libero, non ha torsione.

| Spazio | $b_0$ | $b_1$ | $b_2$ | Torsione di $H_1$ | $\chi$ |
| --- | --- | --- | --- | --- | --- |
| punto | $1$ | $0$ | $0$ | nessuna | $1$ |
| $S^1$ | $1$ | $1$ | $0$ | nessuna | $0$ |
| $S^2$ | $1$ | $0$ | $1$ | nessuna | $2$ |
| $T^2$ | $1$ | $2$ | $1$ | nessuna | $0$ |
| $M_g$ | $1$ | $2 g$ | $1$ | nessuna | $2 - 2 g$ |
| $\mathbb{R}P^2$ | $1$ | $0$ | $0$ | $\mathbb{Z}/2$ | $1$ |
| $K$ | $1$ | $1$ | $0$ | $\mathbb{Z}/2$ | $0$ |
| $N_h$ | $1$ | $h - 1$ | $0$ | $\mathbb{Z}/2$ | $2 - h$ |

Le superfici orientabili hanno $b_2 = 1$ e nessuna torsione. Le altre hanno $b_2 = 0$ e la torsione $\mathbb{Z}/2$. Il toro e la bottiglia di Klein hanno la stessa caratteristica di Eulero ma differiscono sia in $b_1$ sia nella torsione. Poincaré usò esattamente questi numeri, i numeri di Betti e i coefficienti di torsione, come invarianti di uno spazio. Noether osservò più tardi che sono gli invarianti di un unico oggetto, il gruppo $H_n$, e il passaggio dai numeri ai gruppi è il cambio di prospettiva di questo capitolo.

I numeri di Betti su un campo differiscono da quelli su $\mathbb{Z}$ quando c'è torsione. Su $\mathbb{Z}/2$ il piano proiettivo ha le matrici di bordo della @prop:shom-rp2 ridotte modulo $2$, e il rango di $\partial_2$ scende da $2$ a $1$. Quindi ha i numeri di Betti $1, 1, 1$ modulo $2$, con la somma alternata $1$, lo stesso $\chi$. Il Capitolo 9 precisa questo con l'omologia a coefficienti.

::: check chk:shom-comparison
1. Quali numeri di Betti ha un grafo finito con $V$ vertici, $E$ lati e $k$ componenti?
2. Un complesso Delta ha $c = (1, 3, 2)$ e $b_1 = 1$. Quanto vale $b_2$?
3. Dimostra con la tabella che tra $S^2$, $T^2$, $\mathbb{R}P^2$ e $K$ non ce ne sono due con la stessa omologia.
:::
