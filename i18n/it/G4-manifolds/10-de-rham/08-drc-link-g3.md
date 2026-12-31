---
title: La caratteristica di Eulero e Gauss-Bonnet
source: content/G4-manifolds/10-de-rham/08-drc-link-g3.md
source_hash: "912fe1a8"
translator: agent
reviewed_by: ""
---

G3 ha definito la caratteristica di Eulero di una superficie compatta come $V - E + F$ per una triangolazione, ha dimostrato che non dipende dalla triangolazione e ha calcolato la curvatura totale $\int K \, dA = 2\pi\chi$. Questa sezione mostra che $V - E + F$ è la somma alternata dei numeri di Betti e legge il teorema di Gauss-Bonnet come un enunciato su una classe in $H^2$.

## Due caratteristiche di Eulero {#sec:drc-link-g3-euler link=G3}

::: proposition prop:drc-euler (Le due caratteristiche di Eulero coincidono) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
Sia $S$ una superficie compatta con una triangolazione $\mathcal{T}$ che ha $V$ vertici, $E$ spigoli e $F$ facce. Allora
$$ V - E + F = b_0(S) - b_1(S) + b_2(S) = \chi(S) . $$ {#eq:drc-euler}
:::

::: proof
1. Sia $n_0 = V$, $n_1 = E$, $n_2 = F$, siano $\partial_k$ le matrici di bordo di $\mathcal{T}$ su $\mathbb{R}$ e siano $r_k$ i loro ranghi, con $r_0 = r_3 = 0$. I numeri di Betti simpliciali sono $\beta_k = n_k - r_k - r_{k+1}$, come nell'@alg:drc-betti. Allora
$$ \beta_0 - \beta_1 + \beta_2 = (n_0 - r_1) - (n_1 - r_1 - r_2) + (n_2 - r_2) = n_0 - n_1 + n_2 , $$
poiché i ranghi si cancellano a coppie.
2. L'omologia simpliciale di $\mathcal{T}$ su $\mathbb{R}$ è l'omologia singolare di $S$ [@hatcher2002, Teorema 2.27]. Per il @thm:drc-de-rham, $H^k(S) \cong \operatorname{Hom}(H_k(S; \mathbb{R}), \mathbb{R})$, quindi $\beta_k = b_k(S)$.
:::

La parte 1 è algebra lineare e vale per ogni complesso finito. La parte 2 si fonda su due teoremi che abbiamo solo enunciato. Il risultato dà una nuova dimostrazione del fatto che $V - E + F$ non dipende dalla triangolazione (@thm:ggb-chi-invariant), poiché il secondo membro dell'@eq:drc-euler non dipende da $\mathcal{T}$. Estende anche la caratteristica di Eulero della @def:ggb-euler-characteristic alle superfici non orientabili, che G3 non tratta, con $\chi(\mathbb{R}P^2) = 1$ e $\chi = 0$ per la bottiglia di Klein.

## Gauss-Bonnet come enunciato su una classe {#sec:drc-link-g3-class link=G3}

Sia $S$ una superficie compatta, connessa e orientata con una metrica riemanniana, e sia $dA$ la sua forma d'area. La forma $K \, dA$ è una $2$-forma, quindi è chiusa. Per l'iniettività nella parte 1 del @thm:drc-top-cohomology, che abbiamo enunciato senza dimostrazione, la sua classe è determinata dall'integrale. Per $S = T^2$, la @prop:drc-torus lo dimostra. Sia $\mu$ una qualsiasi $2$-forma con $\int_S \mu = 1$. Allora il teorema di Gauss-Bonnet (@thm:ggb-gauss-bonnet) dice
$$ [K \, dA] = 2\pi\chi(S) \, [\mu] \quad \text{in } H^2(S) . $$ {#eq:drc-gauss-bonnet-class}
Cambia la metrica. Allora $K$ e $dA$ cambiano, ma la classe no, poiché l'integrale resta $2\pi\chi(S)$. Il Capitolo 9 ha mostrato di più: localmente, $K \, dA = -d\theta$ per la forma di connessione $\theta$ di un riferimento (@eq:stk-connection-curvature). Quindi $K \, dA$ è esatta su ogni insieme che ammette un riferimento, e la sua classe è un ostacolo all'esistenza di un riferimento su tutta $S$. La classe di $K \, dA / 2\pi$ è la classe di Eulero del fibrato tangente, e il suo integrale è $\chi(S)$. G9 costruisce classi analoghe per tutti i fibrati vettoriali, a partire dalla curvatura di una connessione.

Per una superficie $S \subset \mathbb{R}^3$, il pullback della forma d'area di $S^2$ con l'applicazione di Gauss $N \colon S \to S^2$ è $K \, dA$. Quindi l'@eq:drc-gauss-map dà $\deg N \cdot 4\pi = 2\pi\chi(S)$, e
$$ \deg N = \tfrac{1}{2}\chi(S) = 1 - g $$ {#eq:drc-gauss-map-degree}
per la superficie di genere $g$. La sfera ha $\deg N = 1$, il toro $0$, e la superficie di genere $2$ ha $-1$. L'applicazione di Gauss del toro è suriettiva, ma le parti esterna e interna si cancellano nel conteggio dell'@eq:drc-degree-count.

## La palla pelosa, due volte {#sec:drc-link-g3-hairy link=G3}

G3 ha dimostrato che ogni campo vettoriale su una superficie compatta orientata con $\chi \ne 0$ ha uno zero (@thm:ggb-hairy-ball). La dimostrazione sommava gli indici degli zeri e usava il teorema di Poincaré-Hopf (@thm:ggb-poincare-hopf). La @prop:drc-hairy-ball dimostra il caso $S^2$ in un altro modo. Un campo privo di zeri renderebbe l'applicazione antipodale omotopa all'identità, in contraddizione con $\deg a = -1$. La dimostrazione con il grado funziona su tutte le sfere pari $S^{2k}$, e il caso $k = 1$ è la sfera di G3. La dimostrazione con gli indici funziona su tutte le superfici con $\chi \ne 0$. Hopf unì le due idee: su ogni varietà compatta la somma degli indici di un campo con zeri isolati è $\chi(M)$ dell'@eq:drc-euler-characteristic [@hopf1927]. G5 lo dimostra con il grado di questo capitolo.

::: check chk:drc-link-g3
1. Una triangolazione della bottiglia di Klein ha $V = 16$ e $E = 48$. Trova $F$ dalla @prop:drc-euler e dai numeri di Betti $1, 1, 0$.
2. Trova $\deg N$ per la superficie di genere $3$ in $\mathbb{R}^3$.
3. Perché la classe dell'@eq:drc-gauss-bonnet-class è $0$ per il toro, benché lì $K \, dA$ non sia $0$?
:::
