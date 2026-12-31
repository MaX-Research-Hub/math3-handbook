---
title: Fibrati
source: content/G9-differential-topology/05-tubular-neighbourhoods/08-tubn-ehresmann.md
source_hash: "8469b2e3"
translator: agent
reviewed_by: ""
---

Una submersione assomiglia a una proiezione vicino a ogni punto della suo dominio. È una proiezione vicino a ogni punto del suo codominio? Questo richiede una struttura di prodotto vicino a un'intera fibra, e una fibra può essere grande. Le fibre compatte non bastano nemmeno, poiché un pezzo del dominio può mancare lì vicino. La condizione giusta è che sia propria.

## Submersioni proprie

Ricorda che $p \colon E \to B$ è un'[[proper-map|applicazione propria]] se la controimmagine di ogni insieme compatto è compatta. Un'applicazione propria verso una varietà è chiusa: se $p(x_j) \to b$, gli $x_j$ stanno nella controimmagine di un insieme compatto, quindi una successione converge a un punto sopra $b$.

::: theorem thm:tubn-ehresmann (Teorema di fibrazione di Ehresmann) {lean="none: Mathlib has fibre bundles, and no theorem on proper submersions"}
Sia $B$ una varietà connessa senza bordo e sia $E \neq \emptyset$ una varietà con o senza bordo. Sia $p \colon E \to B$ una submersione propria liscia la cui restrizione a $\partial E$ è anch'essa una submersione.

1. Ogni $b \in B$ ha un intorno $U$ e un diffeomorfismo $\Psi \colon p^{-1}(b) \times U \to p^{-1}(U)$ con $p(\Psi(x, u)) = u$.
2. L'applicazione $p$ è suriettiva. Le sue fibre sono varietà compatte, con bordo $p^{-1}(b) \cap \partial E$, e tutte sono diffeomorfe tra loro.
:::

Questo è il **teorema di fibrazione di Ehresmann**. La parte 1 afferma che $p$ è un fibrato liscio.

::: proof
*Fibre.* Sia $F = p^{-1}(b)$. È compatta e, poiché $p$ e $p|_{\partial E}$ sono submersioni, è una varietà con bordo $F \cap \partial E$, per il @thm:trnv-preimage-boundary applicata al punto $\{b\}$.

*Sollevare i campi coordinati.* Sia $O$ un intorno di $b$ che una carta identifica con $\mathbb{R}^m$, con $b = \mathbf{0}$. Siano $\partial_1, \dots, \partial_m$ i campi coordinati. Cerchiamo campi lisci $V_1, \dots, V_m$ su $p^{-1}(O)$ tali che
$$ dp(V_i) = \partial_i , \qquad V_i \text{ tangente a } \partial E \text{ nei punti di } \partial E . $$ {#eq:tubn-lift}
Vicino a un punto interno $x$ di $E$ esistono coordinate in cui $p$ è una proiezione, e prendiamo i campi coordinati. Vicino a un punto $x \in \partial E$ si usa una carta con un semispazio con ultima coordinata $s \geq 0$. La restrizione $p|_{\partial E}$ è una submersione, quindi esistono campi $W_i$ su $\partial E$ vicino a $x$ con $dp(W_i) = \partial_i$. Si prolungano constanti rispetto a $s$. Allora $dp(W_i) = \sum_j A_{ij} \partial_j$ con una matrice liscia $A$ che è l'identità per $s = 0$. Quindi $A$ è invertibile vicino a $x$, e i campi $\sum_j (A^{-1})_{ij} W_j$ soddisfano @eq:tubn-lift. Ora si incollano le soluzioni locali con una partizione dell'unità. Una combinazione convessa di soluzioni dell'@eq:tubn-lift è una soluzione.

*Flussi.* Sia $Q = (-1, 1)^m$ e sia $\chi \colon \mathbb{R}^m \to [0, 1]$ liscia con supporto compatto e $\chi = 1$ su $Q$. Il campo $(\chi \circ p) V_i$, prolungato per zero a $E$, è nullo fuori dall'insieme $p^{-1}(\operatorname{supp} \chi)$, e questo insieme è compatto, poiché $p$ è propria. Per il @lem:tubn-time-flow esso ha un flusso $\theta^i$ per tutti i tempi. Per $x \in p^{-1}(Q)$ il punto $p(\theta^i_s(x))$ si muove nella direzione $\partial_i$ con velocità $1$ finché sta in $Q$. Definisci
$$ \Psi(x, u) = \theta^m_{u_m} \circ \dots \circ \theta^1_{u_1}(x) \qquad \text{per } x \in F, \ u \in Q . $$ {#eq:tubn-trivialization}
Il punto sopra $\mathbf{0}$ si porta in un punto sopra $(u_1, 0, \dots, 0)$, poi in uno sopra $(u_1, u_2, 0, \dots, 0)$, e così via. Quindi $p(\Psi(x, u)) = u$. L'applicazione $\Psi$ è liscia e
$$ y \mapsto \bigl( \theta^1_{-u_1} \circ \dots \circ \theta^m_{-u_m}(y), \ u \bigr) , \qquad u = p(y) , $$ {#eq:tubn-trivialization-inverse}
è un'inversa liscia su $p^{-1}(Q)$. Questo dimostra la parte 1.

*Parte 2.* L'immagine $p(E)$ è aperta, poiché $p$ è una submersione, chiusa, poiché $p$ è propria, e non vuota. Quindi $p(E) = B$. Per la parte 1 l'insieme dei $b'$ la cui fibra è diffeomorfa a $F$ è aperto, e lo è anche il suo complementare. Poiché $B$ è connesso, l'insieme è $B$.
:::

Per una $E$ compatta senza bordo resta una sola condizione: ogni submersione verso una varietà connessa è un fibrato. Se $\dim E = \dim B$, le fibre sono insiemi finiti e $p$ è un rivestimento con un numero finito di fogli.

::: example ex:tubn-hopf-bundle (Di nuovo l'applicazione di Hopf)
L'applicazione di Hopf $S^3 \to S^2$ è una submersione (@prop:sie-hopf-map) e $S^3$ è compatta. Quindi è un fibrato con fibra $S^1$, senza alcun calcolo. Non è un prodotto, poiché $S^3$ è semplicemente connesso e $S^2 \times S^1$ no.
:::

## Che cosa può andare storto

::: example ex:tubn-not-proper (Un'applicazione non propria)
Sia $E = \mathbb{R}^2 \setminus \{(0, 0)\}$ e $p(x, y) = x$. Questa è una submersione su $\mathbb{R}$. La fibra sopra $0$ è un'unione di due semirette, e ogni altra fibra è una retta. Quindi le fibre non sono tutte diffeomorfe e $p$ non è un fibrato vicino a $0$. Nella dimostrazione il sollevamento di $\partial_1$ è $\partial/\partial x$, e la sua linea di flusso da $(-1, 0)$ termina dopo il tempo $1$ nel buco. Nessuna funzione di taglio di $x$ impedisce questo, poiché $p^{-1}([-1, 1])$ non è compatto.
:::

::: example ex:tubn-annulus-projection (La condizione sul bordo)
Sia $E$ l'anello $1 \leq x^2 + y^2 \leq 4$ nel piano e $p(x, y) = x$, sopra l'intervallo $B = (-2, 2)$. L'applicazione $p \colon p^{-1}(B) \to B$ è una submersione propria. Per $|x| < 1$ la fibra ha due componenti, e per $1 < |x| < 2$ ne ha una. La restrizione di $p$ alla circonferenza interna non è una submersione in $(1, 0)$ e $(-1, 0)$, ed è esattamente lì che la fibra cambia. Sopra $(-1, 1)$ e sopra $(1, 2)$ il teorema si applica.
:::

::: pitfall pit:tubn-critical (Punti critici)
Il teorema richiede una submersione in ogni punto di $E$. L'applicazione $z \mapsto z^2$ da $S^1$ a $S^1$ è un rivestimento. L'applicazione $z \mapsto z^2$ della sfera di Riemann è propria e suriettiva, ma è critica in $0$ e $\infty$, dove la fibra è un punto e non due. Togli i valori critici e le loro controimmagini, ed essa diventa un fibrato.
:::

Un'applicazione $f \colon M \to \mathbb{R}$ su una varietà chiusa ha sempre punti critici, quindi non è mai un fibrato. Ma tra due valori critici consecutivi il teorema vale: sopra un intervallo aperto di valori regolari, $f$ è un fibrato. È addirittura un prodotto, poiché il flusso del campo sollevato percorre tutto l'intervallo. Il Capitolo 6 parte da questo fatto e studia cosa accade nei valori critici.

::: check chk:tubn-ehresmann
1. Quale passo della dimostrazione non funziona per una submersione propria se non si suppone che $p|_{\partial E}$ sia una submersione?
2. Esiste una submersione da $S^2$ a $S^1$? Usa un sollevamento a $\mathbb{R}$.
3. Sia $p \colon E \to B$ una submersione propria con $B$ connesso e $\dim E = \dim B$, e supponi che una fibra abbia un punto. Dimostra che $p$ è un diffeomorfismo.
:::
