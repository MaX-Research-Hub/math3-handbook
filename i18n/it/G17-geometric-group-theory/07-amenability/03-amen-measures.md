---
title: Misure invarianti per il gruppo
source: content/G17-geometric-group-theory/07-amenability/03-amen-measures.md
source_hash: "28704a9c"
translator: agent
reviewed_by: ""
---

Possiamo scegliere un elemento di $\mathbb{Z}$ in modo casuale, senza preferire nessuno? Una misura di probabilità nel senso usuale non può farlo, perché tutti i numeri avrebbero la stessa probabilità e la somma su tutti i numeri è $1$. Rinunciamo alle somme numerabili e teniamo le somme finite.

::: definition def:amen-measure (Misura finitamente additiva invariante)
Una *misura finitamente additiva* su un insieme $X$ è qui una funzione $\mu$ dall'insieme di tutte le parti di $X$ a $[0, 1]$ tale che $\mu(X) = 1$ e $\mu(A \cup B) = \mu(A) + \mu(B)$ per $A$ e $B$ disgiunti. Una **misura finitamente additiva invariante** su un gruppo $G$ è una misura di questo tipo sull'insieme $X = G$ con $\mu(gA) = \mu(A)$ per ogni $g \in G$ e $A \subseteq G$.
:::

Il gruppo agisce a sinistra. Se $\mu$ è invariante, allora $A \mapsto \mu(A^{-1})$ è invariante per la moltiplicazione a destra, quindi scegliere la sinistra è solo una convenzione.

::: example ex:amen-integers (I numeri interi)
Sia $\mu$ una misura invariante su $\mathbb{Z}$. Dimostriamo nel @thm:amen-measure che esiste. I numeri pari e i numeri dispari sono insiemi traslati l'uno dell'altro, quindi tutti e due hanno misura $\frac12$. Tutti gli insiemi con un elemento hanno la stessa misura $c$, e $nc \leq 1$ per ogni $n$, quindi $c = 0$. Quindi ogni insieme finito ha misura $0$.

La misura non è unica. Sia $A$ l'unione degli intervalli $I_k = [4^k, 2 \cdot 4^k)$ e sia $J_k = [2 \cdot 4^k, 4^{k+1})$. La dimostrazione qui sotto trova una misura invariante nell'intersezione degli insiemi chiusi $M_n$, che contengono le medie su intervalli lunghi. Aggiungi la condizione $\mu(A) = 1$ a ogni $M_n$. Le medie sugli insiemi $I_k$ la soddisfano, quindi l'intersezione resta non vuota ed esiste una misura invariante con $\mu(A) = 1$. Con gli insiemi $J_k$ ne otteniamo una con $\mu(A) = 0$.
:::

## L'integrale

Possiamo integrare ogni funzione limitata rispetto a una misura finitamente additiva. Sia $\ell^\infty(X)$ lo spazio delle funzioni limitate $f \colon X \to \mathbb{R}$ con la norma $\|f\|_\infty = \sup |f|$.

::: lemma lem:amen-integral (Integrale delle funzioni limitate)
Sia $\mu$ una misura finitamente additiva su $X$. Esiste esattamente un'applicazione lineare $f \mapsto \int f \, d\mu$ da $\ell^\infty(X)$ in $\mathbb{R}$ tale che $\int 1_A \, d\mu = \mu(A)$ per ogni $A \subseteq X$ e $\int f \, d\mu \leq \sup f$ per ogni $f$. Se $\mu$ è una misura invariante su un gruppo, allora $\int f(gx) \, d\mu(x) = \int f \, d\mu$ per ogni $g$.
:::

::: proof
Una funzione con un numero finito di valori è $f = \sum c_i 1_{A_i}$ per una partizione di $X$ in insiemi $A_i$. Poni $\int f \, d\mu = \sum c_i \mu(A_i)$. Se dividiamo gli $A_i$ in parti più piccole, la somma non cambia, perché $\mu$ è additiva. Per due funzioni usiamo una partizione comune, quindi l'integrale è lineare. È al più $\sup f$, poiché $\sum \mu(A_i) = 1$. Con $-f$ ottieni $|\int f \, d\mu| \leq \|f\|_\infty$.

Ogni $f$ limitata è limite uniforme di funzioni con un numero finito di valori: arrotonda $f$ per difetto ai multipli di $\frac1n$. Quindi l'integrale ha un solo prolungamento continuo a $\ell^\infty(X)$, e la maggiorazione per $\sup f$ resta valida. Ogni applicazione lineare con questa maggiorazione è continua, da cui l'unicità.

Per $f = 1_A$ la funzione $x \mapsto f(gx)$ è $1_{g^{-1}A}$ e ha lo stesso integrale di $f$ se $\mu$ è invariante. Per linearità e per limiti questo vale per ogni $f$.
:::

## Le due nozioni coincidono

::: theorem thm:amen-measure (Gruppi amenabili e misure invarianti)
Sia $G$ un gruppo finitamente generato. Allora $G$ è amenabile esattamente quando esiste una misura finitamente additiva invariante su $G$.
:::

La prima metà prende un limite di insiemi finiti. Per la seconda metà dobbiamo trovare insiemi finiti a partire da una misura che non sappiamo scrivere esplicitamente.

::: proof
*Dagli insiemi a una misura.* Sia $h(G, S) = 0$. Per ogni $n \geq 1$ scegli un insieme finito non vuoto $F$ con $|\partial F| \leq \frac1n |F|$ e poni $\mu_n(A) = |A \cap F^{-1}| / |F|$. Questa è una misura finitamente additiva. Per $s \in S$ il numero di elementi di $sA \cap F^{-1}$ è $|A \cap s^{-1}F^{-1}|$, e
$$ |A \cap s^{-1}F^{-1}| - |A \cap F^{-1}| \leq |s^{-1}F^{-1} \setminus F^{-1}| = |Fs \setminus F| \leq |\partial F| . $$
Quindi $\mu_n(sA) - \mu_n(A) \leq \frac1n$ per ogni $s \in S$ e $A \subseteq G$. Con $s^{-1}$ e $sA$ al posto di $s$ e $A$ ottieni $|\mu_n(sA) - \mu_n(A)| \leq \frac1n$.

Una funzione dall'insieme di tutte le parti di $G$ a $[0, 1]$ è un punto di un prodotto di intervalli. Questo prodotto è compatto per il @thm:tych-tychonoff. Sia $M_n$ l'insieme delle misure finitamente additive $\mu$ con $|\mu(sA) - \mu(A)| \leq \frac1n$ per ogni $s$ e $A$. È chiuso, perché ogni sua condizione riguarda solo un numero finito di coordinate. Gli insiemi $M_n$ decrescono e $\mu_n \in M_n$. Quindi la loro intersezione non è vuota. Ogni $\mu$ in essa soddisfa $\mu(sA) = \mu(A)$ per $s \in S$, e poi per tutti gli elementi di $G$.

*Da una misura a funzioni.* Sia $\mu$ una misura invariante. Sia $P$ l'insieme delle funzioni $p \geq 0$ su $G$ con supporto finito e $\sum p(x) = 1$. Per $p \in P$ e $s \in S$ poni $(s \cdot p)(x) = p(s^{-1}x)$. Affermazione: per ogni $\epsilon > 0$ esiste $p \in P$ tale che
$$ \sum_{s \in S} \| s \cdot p - p \|_1 < \epsilon . $$ {#eq:amen-reiter}
Se $G$ è finito, prendi una funzione costante. Sia $G$ infinito, quindi numerabile, e sia $E$ lo spazio delle famiglie $(u_s)_{s \in S}$ in $\ell^1(G)$ con la norma $\sum_s \|u_s\|_1$. I punti $(s \cdot p - p)_{s \in S}$ con $p \in P$ formano un insieme convesso $D$ in $E$. La sua chiusura è ancora convessa. Supponi che $0$ non stia nella chiusura di $D$. Per il @cor:hahn-closed-convex esistono una funzione lineare continua $\varphi$ su $E$ e $c > 0$ con $\varphi(d) \geq c$ per ogni $d \in D$. Per il @thm:bop-dual-ell1 ha la forma $\varphi(u) = \sum_s \sum_x f_s(x) u_s(x)$ con funzioni limitate $f_s$. Ora prendi per $p$ la funzione che vale $1$ in $y$ e $0$ altrove. Allora $s \cdot p$ vale $1$ in $sy$, quindi
$$ \sum_{s \in S} \big( f_s(sy) - f_s(y) \big) \geq c \qquad \text{per ogni } y \in G . $$
Integra rispetto a $\mu$ in $y$. Per il @lem:amen-integral il primo membro diventa $0$, mentre il secondo resta $c$. Questa è una contraddizione, quindi $0$ sta nella chiusura di $D$, e questo dimostra l'affermazione.

*Dalle funzioni agli insiemi.* Sia $p$ come nell'@eq:amen-reiter. Per $t > 0$ poni $F_t = \{ x : p(x) > t \}$. Per numeri $u, v \geq 0$ la lunghezza dell'insieme dei $t > 0$ che stanno sotto esattamente uno dei due è $|u - v|$. Quindi
$$ \sum_{x} p(x) = \int_0^\infty |F_t| \, dt = 1 , \qquad \| s \cdot p - p \|_1 = \int_0^\infty |sF_t \mathbin{\triangle} F_t| \, dt . $$
Per l'@eq:amen-reiter l'integrale di $\epsilon |F_t| - \sum_s |sF_t \mathbin{\triangle} F_t|$ è positivo. Quindi esiste $t$ con $\sum_s |sF_t \mathbin{\triangle} F_t| < \epsilon |F_t|$, e questo $F_t$ è finito e non vuoto. Poni $F = F_t^{-1}$. Allora $|Fs \setminus F| = |s^{-1}F_t \setminus F_t|$. La somma su $s \in S$ è $|\partial F|$ per l'@eq:amen-count, e $s^{-1}$ percorre $S$. Quindi $|\partial F| < \epsilon |F|$ e $h(G, S) = 0$.
:::

Abbiamo usato l'invarianza solo per un integrale, e il teorema di Hahn e Banach ha fatto il resto. Nessuna delle due metà è costruttiva: nessuno può scrivere esplicitamente una misura invariante su $\mathbb{Z}$, ma possiamo calcolarne il valore su ogni insieme periodico.

*Tutti i gruppi.* La definizione con una misura non ha bisogno di generatori. D'ora in poi chiamiamo *amenabile* ogni gruppo che ha una misura finitamente additiva invariante, anche se non è finitamente generato. Per i gruppi finitamente generati questo coincide con il significato precedente.

::: proposition prop:amen-local (Bastano i sottogruppi finitamente generati)
Se ogni sottogruppo finitamente generato di un gruppo $G$ è amenabile, allora $G$ è amenabile.
:::

::: proof
Per un insieme finito $K \subseteq G$ sia $M_K$ l'insieme delle misure finitamente additive $\mu$ su $G$ con $\mu(gA) = \mu(A)$ per ogni $g \in K$ e $A \subseteq G$. È chiuso nel prodotto compatto della dimostrazione precedente. Non è vuoto: sia $\nu$ una misura invariante sul sottogruppo $H$ generato da $K$ e poni $\mu(A) = \nu(A \cap H)$. Per $g \in H$ si ha $gA \cap H = g(A \cap H)$, quindi $\mu \in M_K$. Un numero finito di insiemi $M_{K_1}, \dots, M_{K_r}$ ha un punto comune, perché $M_K$ per $K = K_1 \cup \dots \cup K_r$ è contenuto in tutti. Per compattezza tutti gli $M_K$ hanno un punto comune, e questo è una misura invariante su $G$.
:::

::: check chk:amen-measures
1. Quale misura ha l'insieme dei multipli di $3$ in $\mathbb{Z}$? Quale misura ha l'insieme dei numeri positivi unito all'insieme dei numeri negativi?
2. Quante misure finitamente additive invarianti ha un gruppo finito?
3. In che punto la dimostrazione del @thm:amen-measure non vale per $F_2$, se parti dalle palle $B(n)$?
:::
