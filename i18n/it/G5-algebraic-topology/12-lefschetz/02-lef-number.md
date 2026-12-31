---
title: Il numero di Lefschetz
source: content/G5-algebraic-topology/12-lefschetz/02-lef-number.md
source_hash: "4f2d579b"
translator: agent
reviewed_by: ""
---

Gli esempi della Sezione 12.1 suggeriscono un numero per ogni applicazione. Questa sezione lo definisce, mostra che dipende solo dalla classe di omotopia e lo calcola a partire dalle celle.

## La definizione

L'omologia a coefficienti in $\mathbb{Q}$ è quella della Sezione 9.2. Se $X$ è un complesso CW finito, ogni $H_k(X; \mathbb{Q})$ è uno spazio vettoriale di dimensione finita, ed è $0$ per $k > \dim X$. Per il @thm:coh-uct-homology e $\operatorname{Tor}(A, \mathbb{Q}) = 0$, questo spazio è $H_k(X) \otimes \mathbb{Q}$, e la sua dimensione è il numero di Betti $b_k(X)$ (@def:shom-betti). Lo stesso vale per un retratto $X$ di un complesso CW finito $Y$. Infatti $r i = \mathrm{id}$ fa di $H_k(X)$ un addendo diretto di $H_k(Y)$, per l'inclusione $i$ e la retrazione $r$.

::: definition def:lef-number (Numero di Lefschetz)
Sia $X$ uno spazio i cui gruppi di omologia razionale $H_k(X; \mathbb{Q})$ hanno dimensione finita e si annullano per $k$ abbastanza grande. Il **numero di Lefschetz** di un'applicazione $f \colon X \to X$ è
$$ L(f) = \sum_{k \ge 0} (-1)^k \operatorname{tr} \big( f_* \colon H_k(X; \mathbb{Q}) \to H_k(X; \mathbb{Q}) \big) . $$ {#eq:lef-number}
:::

Sia $F_k = H_k(X) / T_k$ per il sottogruppo di torsione $T_k$, un gruppo libero di rango $b_k$. L'applicazione $f_*$ manda $T_k$ in $T_k$, quindi induce un'applicazione di $F_k$, con una matrice a coefficienti interi in una base di $F_k$. Quella base è anche una base di $H_k(X) \otimes \mathbb{Q}$, dove $f_*$ ha la stessa matrice. Quindi $L(f)$ è la somma alternata delle tracce di $f_*$ sulle parti libere di $H_k(X)$, ed è un intero.

::: proposition prop:lef-homotopy-invariance (Regole del numero di Lefschetz) {lean="none: this library has not stated it yet"}
Siano $X$ e $Y$ come nella @def:lef-number.

1. Se $f \simeq g \colon X \to X$, allora $L(f) = L(g)$.
2. $L(\mathrm{id}_X) = \sum_k (-1)^k b_k(X)$, che è $\chi(X)$ per un complesso CW finito $X$.
3. Se $X$ è connesso per archi e $f$ è omotopa a un'applicazione costante, allora $L(f) = 1$.
4. Per le applicazioni $h \colon X \to Y$ e $g \colon Y \to X$, $L(g h) = L(h g)$.
:::

::: proof
La parte 1 vale perché $f_* = g_*$ (@thm:shom-homotopy-invariance), e la stessa dimostrazione funziona con coefficienti in $\mathbb{Q}$. Nella parte 2 ogni traccia è $\operatorname{tr} \mathrm{id} = b_k$, e l'@eq:cell-euler-betti dà $\chi(X)$. Nella parte 3 un'applicazione costante $c$ passa per un punto, quindi $c_* = 0$ su $H_k$ per $k > 0$. Su $H_0(X; \mathbb{Q}) \cong \mathbb{Q}$, generato dalla classe di un punto, $c_*$ è l'identità. Quindi $L(c) = 1$, e la parte 1 dà $L(f) = 1$. La parte 4 è la regola 1 della Sezione 12.1, $\operatorname{tr}(g_* h_*) = \operatorname{tr}(h_* g_*)$, in ogni grado.
:::

Per le applicazioni della Sezione 12.1, $L(f_d) = 1 - d$, $L(\rho) = 2$, $L(a) = 0$ e $L(\tau) = 0$. Per un'applicazione $f \colon S^n \to S^n$ con $n \ge 1$,
$$ L(f) = 1 + (-1)^n \deg f . $$ {#eq:lef-sphere}
Per la bottiglia di Klein $K$, $H_1(K; \mathbb{Q}) \cong \mathbb{Q}$ e $H_2(K; \mathbb{Q}) = 0$, per la @prop:shom-klein. Quindi $L(f) = 1 - t$, dove $f$ moltiplica $H_1(K; \mathbb{Q})$ per $t$, e $L(\mathrm{id}_K) = 0 = \chi(K)$.

## La formula di traccia di Hopf

La definizione usa l'omologia. I gruppi di catene sono spesso più comodi, poiché un'applicazione agisce lì con matrici esplicite. Il lemma che segue è algebra lineare.

::: lemma lem:lef-chain-trace (Tracce in un complesso di catene) {lean="none: this library has not stated it yet"}
Sia $C$ un complesso di catene di spazi vettoriali su $\mathbb{Q}$, con $\dim C_k < \infty$ per ogni $k$ e $C_k = 0$ per $k < 0$ e $k > N$. Sia $\varphi \colon C \to C$ un'applicazione di catene, e $\varphi_*$ l'applicazione indotta su $H_k(C)$. Allora
$$ \sum_{k=0}^{N} (-1)^k \operatorname{tr} \varphi_k = \sum_{k=0}^{N} (-1)^k \operatorname{tr} \varphi_* |_{H_k(C)} . $$ {#eq:lef-chain-trace}
:::

::: proof
Sia $Z_k = \ker \partial_k$ e $B_k = \operatorname{im} \partial_{k+1}$, quindi $B_k \subseteq Z_k \subseteq C_k$ e $H_k(C) = Z_k / B_k$. Poiché $\partial \varphi = \varphi \partial$, l'applicazione $\varphi_k$ manda $Z_k$ in $Z_k$ e $B_k$ in $B_k$. Per la regola 2 della Sezione 12.1, applicata a $Z_k \subseteq C_k$ e a $B_k \subseteq Z_k$,
$$ \operatorname{tr} \varphi_k = \operatorname{tr} \varphi_k |_{B_k} + \operatorname{tr} \varphi_* |_{H_k(C)} + \operatorname{tr} \bar{\varphi}_k , $$
dove $\bar{\varphi}_k$ è l'applicazione indotta su $C_k / Z_k$. Il bordo $\partial_k$ induce un isomorfismo $C_k / Z_k \to B_{k-1}$, e $\partial_k \varphi_k = \varphi_{k-1} \partial_k$. Quindi $\bar{\varphi}_k$ e $\varphi_{k-1}|_{B_{k-1}}$ sono coniugate, e hanno la stessa traccia. Scrivi $\beta_k = \operatorname{tr} \varphi_k |_{B_k}$, con $\beta_{-1} = \beta_N = 0$. Allora $\operatorname{tr} \varphi_k = \operatorname{tr} \varphi_* |_{H_k(C)} + \beta_k + \beta_{k-1}$. Nella somma alternata ogni $\beta_k$ compare con i segni $(-1)^k$ e $(-1)^{k+1}$, quindi si cancella.
:::

Sia $X$ un complesso CW finito e $f \colon X \to X$ un'applicazione cellulare. Per la @def:cell-cellular-map, $f$ induce un'applicazione di catene $f_k$ del complesso di catene cellulare $C^{\mathrm{CW}}(X)$, e le sue applicazioni in omologia sono $f_*$ con l'isomorfismo del @thm:cell-cellular-singular. Scegli un orientamento di ogni cella, in modo che $C^{\mathrm{CW}}_k(X) = \mathbb{Z}^{c_k}$ e $f_k$ sia una matrice a coefficienti interi.

::: theorem thm:lef-hopf-trace (La formula di traccia di Hopf) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
Sia $X$ un complesso CW finito di dimensione $N$, e sia $f \colon X \to X$ un'applicazione cellulare. Allora
$$ L(f) = \sum_{k=0}^{N} (-1)^k \operatorname{tr} \big( f_k \colon C^{\mathrm{CW}}_k(X) \to C^{\mathrm{CW}}_k(X) \big) . $$ {#eq:lef-hopf-trace}
:::

::: proof
Sia $C = C^{\mathrm{CW}}(X) \otimes \mathbb{Q}$, con l'applicazione di catene $f_k \otimes 1$. Le sue matrici sono quelle di $f_k$, quindi il primo membro dell'@eq:lef-chain-trace è il secondo membro dell'@eq:lef-hopf-trace. Il complesso $C^{\mathrm{CW}}(X)$ è libero, quindi il @thm:coh-uct-homology dà $H_k(C) \cong H_k^{\mathrm{CW}}(X) \otimes \mathbb{Q}$, naturalmente, poiché il termine Tor si annulla. Con il @thm:cell-cellular-singular questo è $H_k(X) \otimes \mathbb{Q} \cong H_k(X; \mathbb{Q})$, e le applicazioni corrispondono a $f_*$. Quindi il secondo membro dell'@eq:lef-chain-trace è $L(f)$.
:::

Nella matrice di $f_k$, l'elemento sulla diagonale nel posto di una $e$-cella è il grado con cui $f$ manda $e$ su se stessa. Quindi $L(f)$ vede solo le celle che $f$ manda su se stesse. Ecco il calcolo come procedura.

::: algorithm alg:lef-number (Numero di Lefschetz di un'applicazione cellulare)
1. In ingresso: le matrici di bordo $D_1, \ldots, D_N$ di un complesso di catene finito di gruppi liberi, e le matrici a coefficienti interi $F_0, \ldots, F_N$ di un'applicazione di catene $F$
2. verifica che $D_k F_k = F_{k-1} D_k$ per $1 \le k \le N$, e fermati se una verifica fallisce
3. restituisci $\sum_{k=0}^{N} (-1)^k \operatorname{tr} F_k$
:::

La funzione `Number` in `examples/G5/lefschetz/lefschetz.go` segue l'@alg:lef-number. La funzione `HomologyTraces` calcola la stessa somma a partire da basi dell'omologia razionale. Sul complesso cellulare di $S^2$ con una $0$-cella e una $2$-cella, l'identità ha le matrici $(1)$ e $(1)$, e `Number` restituisce $2$.

::: example ex:lef-rp2-cells (Applicazioni del piano proiettivo)
Assegna a $\mathbb{R}P^2$ le sue celle $e_0$, $e_1$, $e_2$, con $d_1 = 0$ e $d_2 = 2$ (@prop:cell-rpn). Un'applicazione cellulare $f$ ha $f_0 = (1)$, $f_1 = (m)$ e $f_2 = (n)$ per interi $m$ e $n$. La relazione $d_2 f_2 = f_1 d_2$ diventa $2 n = 2 m$, quindi $m = n$. Allora l'@eq:lef-hopf-trace dà $L(f) = 1 - m + m = 1$, poiché $H_k(\mathbb{R}P^2; \mathbb{Q})$ è $\mathbb{Q}$ per $k = 0$ e $0$ altrimenti.
:::

::: check chk:lef-number
1. Calcola $L(f)$ per $f \colon S^1 \vee S^1 \to S^1 \vee S^1$ che manda il laccio $a$ in $a b$ e il laccio $b$ in $b$, con il punto base fisso.
2. Dimostra che $L(f) = 1 - \deg f$ per ogni applicazione $f$ di $S^1$, con l'@eq:lef-sphere.
3. Dimostra che $L(f)$ è lo stesso per tutte le applicazioni di uno spazio contraibile $X$.
:::
