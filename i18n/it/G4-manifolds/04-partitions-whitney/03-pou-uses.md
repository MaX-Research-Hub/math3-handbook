---
title: Usi delle partizioni dell'unità
source: content/G4-manifolds/04-partitions-whitney/03-pou-uses.md
source_hash: "45bff0ac"
translator: agent
reviewed_by: ""
---

Una partizione dell'unità trasforma costruzioni locali in costruzioni globali. Questa sezione presenta quattro usi di cui il resto del libro ha bisogno: funzioni a gobba per insiemi chiusi, prolungamenti di funzioni lisce, funzioni di esaustione e insiemi chiusi come insiemi di zeri. Alla fine esaminiamo quali oggetti si possono incollare e quali no.

## Funzioni a gobba per insiemi chiusi

::: proposition prop:pou-cutoff (Esistenza delle funzioni a gobba)
Sia $M$ una varietà liscia, $A \subseteq M$ chiuso e $U \supseteq A$ aperto. Esiste allora una funzione a gobba per $A$ con supporto contenuto in $U$. In particolare, se $A$ e $B$ sono insiemi chiusi disgiunti, esiste una funzione liscia $\psi \colon M \to [0, 1]$ con $\psi = 1$ su $A$ e $\psi = 0$ su $B$.
:::

::: proof
Gli insiemi aperti $U$ e $M \setminus A$ coprono $M$. Prendi una partizione dell'unità liscia $(\psi_U, \psi_0)$ subordinata a questo ricoprimento per il @thm:pou-partition-exists, e poni $\psi = \psi_U$. Allora $\operatorname{supp} \psi \subseteq U$. Su $A$ si ha $\psi_0 = 0$, poiché $\operatorname{supp} \psi_0 \subseteq M \setminus A$, quindi $\psi = 1 - \psi_0 = 1$. Per la seconda affermazione prendi $U = M \setminus B$.
:::

::: lean prop:pou-cutoff
:::

Questa è la forma liscia del lemma di Urysohn di G1. In Mathlib è `exists_contMDiffMap_zero_one_of_isClosed` (@exr:pou-lean).

## Prolungare funzioni lisce

Una funzione su un insieme chiuso $A \subseteq M$ è liscia su $A$ quando ogni punto $p \in A$ ha un intorno aperto $W_p$ in $M$ e una funzione liscia su $W_p$ che coincide con $f$ su $A \cap W_p$. Per una sottovarietà chiusa questo equivale alla liscezza di $f$ come applicazione tra varietà, per le carte adattate del Capitolo 3.

::: proposition prop:pou-extension (Prolungamento di funzioni lisce) {lean="none: this library has smooth partitions of unity, but not this result"}
Sia $A \subseteq M$ chiuso, sia $f \colon A \to \mathbb{R}^k$ liscia su $A$ e sia $U \supseteq A$ aperto. Esiste allora una funzione liscia $F \colon M \to \mathbb{R}^k$ con $F = f$ su $A$ e $\operatorname{supp} F \subseteq U$.
:::

::: proof
Per ogni $p \in A$ scegli $W_p$ e una funzione liscia $\tilde{f}_p$ su $W_p$ che coincide con $f$ su $A \cap W_p$. Possiamo sostituire $W_p$ con $W_p \cap U$. Gli insiemi $W_p$, con $p \in A$, e $M \setminus A$ formano un ricoprimento aperto di $M$. Prendi una partizione dell'unità liscia $(\psi_p)_{p \in A}$, $\psi_0$ subordinata ad esso, e poni
$$ F = \sum_{p \in A} \psi_p \tilde{f}_p , $$
dove ogni termine è $0$ fuori da $W_p$. Ogni termine è liscio su $M$ per la regola di incollamento dei supporti, e la somma è localmente finita, quindi $F$ è liscia. Per $x \in A$, $\psi_0(x) = 0$ e $\tilde{f}_p(x) = f(x)$ ogni volta che $\psi_p(x) \ne 0$, quindi $F(x) = \sum_p \psi_p(x) f(x) = f(x)$. Il supporto di $F$ è contenuto nell'unione dei supporti delle $\psi_p$, che è chiusa per la finitezza locale e contenuta in $U$.
:::

L'insieme $A$ deve essere chiuso. Su $A = (0, \infty) \subseteq \mathbb{R}$, che non è chiuso, la funzione liscia $f(x) = 1/x$ non ha un prolungamento continuo a $\mathbb{R}$.

## Funzioni di esaustione

::: definition def:pou-exhaustion (Funzione di esaustione)
Una funzione continua $f \colon M \to \mathbb{R}$ è una **funzione di esaustione** quando ognuno dei suoi sottolivelli $f^{-1}\big( (-\infty, c] \big)$, $c \in \mathbb{R}$, è compatto.
:::

::: lean def:pou-exhaustion
:::

Su una varietà compatta ogni funzione continua è una funzione di esaustione. Su $\mathbb{R}^n$, $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2$ è una funzione di esaustione, con le palle chiuse come sottolivelli. Sull'intervallo aperto $(0, 1)$, $f(x) = 1/x + 1/(1 - x)$ è una funzione di esaustione: tende a $\infty$ a tutti e due gli estremi. Una funzione di esaustione è grande lontano, verso l'infinito di $M$. Misura quanto un punto è lontano da un compatto fisso, senza avere una distanza su $M$.

Una funzione di esaustione è un'applicazione propria nel senso di G1 (@def:tcpt-proper). Un compatto $K \subseteq \mathbb{R}$ è contenuto in qualche $(-\infty, c]$, quindi $f^{-1}(K)$ è un sottoinsieme chiuso del compatto $f^{-1}\big( (-\infty, c] \big)$, ed è compatto. Il viceversa richiede una limitazione dal basso: una funzione propria limitata inferiormente è una funzione di esaustione. La funzione $x \mapsto x$ su $\mathbb{R}$ è propria ma non è una funzione di esaustione, poiché $(-\infty, 0]$ non è compatto. La funzione $x \mapsto e^x$ non è propria, poiché la controimmagine di $[0, 1]$ è $(-\infty, 0]$.

::: proposition prop:pou-exhaustion (Esistenza delle funzioni di esaustione) {lean="none: this library has smooth partitions of unity, but not this result"}
Ogni varietà liscia $M$ ammette una funzione di esaustione liscia $f \colon M \to [1, \infty)$.
:::

::: proof
Come nella dimostrazione del @lem:pou-compact-exhaustion, esiste una quantità numerabile di insiemi aperti $V_1, V_2, \dots$ con chiusura compatta che coprono $M$. Prendi una partizione dell'unità liscia $(\psi_j)$ subordinata a $(V_j)$, e poni
$$ f = \sum_{j \ge 1} j \, \psi_j . $$
La somma è localmente finita, quindi $f$ è liscia, e $f \ge \sum_j \psi_j = 1$. Sia $c \in \mathbb{R}$ e prendi un intero $N \ge c$. Se $p \notin \bar{V}_1 \cup \dots \cup \bar{V}_N$, allora $\psi_j(p) = 0$ per $j \le N$, quindi $f(p) = \sum_{j > N} j \psi_j(p) \ge (N + 1) \sum_{j > N} \psi_j(p) = N + 1 > c$. Quindi il sottolivello $f^{-1}\big( (-\infty, c] \big)$ è contenuto nel compatto $\bar{V}_1 \cup \dots \cup \bar{V}_N$. È chiuso, poiché $f$ è continua, ed è quindi compatto.
:::

I sottolivelli $f^{-1}\big( (-\infty, j] \big)$ di una funzione di esaustione liscia formano un'esaustione compatta, e il teorema di Sard della @sec:pou-sard renderà i loro bordi lisci per quasi tutti i livelli. La @sec:pou-whitney usa una funzione di esaustione per realizzare una varietà non compatta come sottoinsieme chiuso di $\mathbb{R}^N$.

## Insiemi chiusi come insiemi di zeri

Su $\mathbb{R}$ un insieme chiuso può essere frastagliato, come l'insieme di Cantor. Ciononostante, ogni insieme chiuso è l'insieme degli zeri di una funzione liscia.

::: proposition prop:pou-zero-set (Gli insiemi chiusi sono insiemi di zeri)
Sia $A$ un sottoinsieme chiuso di una varietà liscia $M$. Esiste allora una funzione liscia $f \colon M \to [0, 1]$ con $f^{-1}(0) = A$.
:::

::: proof
Sia dapprima $M = \mathbb{R}^n$ e $W = \mathbb{R}^n \setminus A$. L'aperto $W$ è unione numerabile di palle aperte $B_j = B_{r_j}(\mathbf{a}_j)$, per esempio le palle a centro e raggio razionali contenute in $W$. Poni $b_j(\mathbf{x}) = g\big( r_j^2 - \lVert \mathbf{x} - \mathbf{a}_j \rVert^2 \big)$, con la funzione piatta $g$ dell'@eq:pou-flat. È liscia, positiva su $B_j$ e $0$ fuori da $B_j$. Sia $c_j$ il massimo valore assoluto di una derivata parziale di $b_j$ di ordine al più $j$; è finito, poiché queste derivate sono continue e si annullano fuori dalla palla compatta $\bar{B}_j$. Poni
$$ f = \sum_{j \ge 1} \frac{b_j}{2^j (1 + c_j)} . $$
Per ogni multi-indice $\alpha$, la serie delle derivate parziali $\partial^\alpha$ dei termini è dominata da $\sum 2^{-j}$ a partire da $j = \lvert \alpha \rvert$, quindi converge uniformemente. Per il @thm:uniform-limit-derivative, applicato a una variabile alla volta, $f$ è liscia e le sue derivate sono le somme delle derivate dei termini. La funzione $f$ è positiva esattamente sull'unione delle $B_j$, che è $W$. Inoltre $f \le \sum 2^{-j} \le 1$.

Ora sia $M$ una varietà. Prendi un ricoprimento aperto di $M$ dato dai domini delle carte $(U_i, \varphi_i)$ e una partizione dell'unità liscia $(\psi_i)$ subordinata ad esso. L'insieme $\varphi_i(U_i \setminus A)$ è aperto in $\mathbb{R}^n$, quindi il primo passo fornisce una funzione liscia $f_i \colon \mathbb{R}^n \to [0, 1]$ positiva esattamente su di esso. Poni $f = \sum_i \psi_i \, (f_i \circ \varphi_i)$, con ogni termine posto a $0$ fuori da $U_i$. È liscia e a valori in $[0, 1]$. Se $p \in A$, ogni termine si annulla in $p$. Se $p \notin A$, qualche $\psi_i(p) > 0$, quindi $p \in U_i \setminus A$ e $f_i(\varphi_i(p)) > 0$. Quindi $f(p) > 0$.
:::

::: lean prop:pou-zero-set
:::

Su una varietà, gli insiemi chiusi sono esattamente gli insiemi degli zeri delle funzioni lisce. Gli insiemi degli zeri delle funzioni analitiche sono molto più speciali: su $\mathbb{R}$ sono discreti o tutto $\mathbb{R}$.

## Incollaggio

Una partizione dell'unità incolla oggetti locali ogni volta che gli oggetti possono essere sommati con pesi in $[0, 1]$ e la proprietà che si desidera sopravvive a queste somme. Il Capitolo 7 usa questo fatto per costruire una metrica riemanniana, un prodotto scalare su ogni spazio tangente che varia in modo liscio con il punto. In una carta $(U_\alpha, \varphi_\alpha)$ si ha il prodotto scalare di $\mathbb{R}^n$, trasportato su $T_pM$ con $d(\varphi_\alpha)_p$. Chiamiamolo $\langle \cdot, \cdot \rangle_\alpha$. Allora
$$ \langle v, w \rangle_p = \sum_\alpha \psi_\alpha(p) \, \langle v, w \rangle_{\alpha, p} $$
è di nuovo un prodotto scalare su $T_pM$: è simmetrico e bilineare, e $\langle v, v \rangle_p > 0$ per $v \ne 0$, poiché ogni termine è almeno $0$ e qualche termine con $\psi_\alpha(p) > 0$ è positivo. Le combinazioni convesse di prodotti scalari sono prodotti scalari.

Non ogni proprietà sopravvive. Un campo vettoriale senza zeri esiste in ogni carta di $S^2$, come campo costante. Una somma di vettori non nulli con pesi positivi può dare $0$, quindi incollare questi campi può creare zeri. G3 ha dimostrato che ogni campo vettoriale su $S^2$ ha uno zero, quindi a questo non c'è rimedio. Essere non nullo non è una condizione convessa, e le partizioni dell'unità incollano solo condizioni convesse.

::: check chk:pou-uses
1. Trova una funzione a gobba su $\mathbb{R}$ per $[-1, 1]$ con supporto contenuto in $(-2, 2)$, con lo scalino $h$.
2. $f(x, y) = x^2 + y^4$ è una funzione di esaustione su $\mathbb{R}^2$? E $f(x, y) = x^2$?
3. Dimostra che una funzione di esaustione liscia su una varietà non compatta non è limitata superiormente.
:::
