---
title: Reti
source: content/G1-topology/08-filters-nets/02-fil-nets.md
source_hash: "b7f36b9a"
translator: agent
reviewed_by: ""
---

Una successione è una funzione su $\mathbb{N}$, e il suo limite dipende solo dall'ordine di $\mathbb{N}$: i termini con indice grande devono stare vicino al limite. Una rete conserva questa idea, e come insieme di indici accetta ogni insieme in cui due indici hanno sempre un indice comune che viene dopo.

::: definition def:fil-directed-set (Insieme diretto)
Un **insieme diretto** è un insieme non vuoto $D$ con una relazione $\le$ riflessiva e transitiva, tale che due elementi $d, e \in D$ hanno sempre un maggiorante comune: qualche $f \in D$ con $d \le f$ e $e \le f$.
:::

::: lean def:fil-directed-set
:::

La relazione può non essere antisimmetrica, e due indici possono non essere confrontabili. Ecco alcuni insiemi diretti.

- $\mathbb{N}$ con il suo ordine, e ogni insieme totalmente ordinato, come $[0, \omega_1)$.
- La famiglia $\mathcal{N}(x)$ degli intorni di un punto $x$, con $N \le M$ quando $M \subseteq N$. L'insieme $N \cap M$ è un maggiorante di $N$ e $M$. Questo è l'ordine della @fig:fil-opening.
- I sottoinsiemi finiti di un insieme $I$, ordinati per inclusione. L'unione è un maggiorante.
- Le partizioni marcate di $[a, b]$: punti $a = t_0 < t_1 < \dots < t_k = b$ con un punto scelto $s_i \in [t_{i-1}, t_i]$ in ogni intervallo. Una partizione $Q$ viene dopo $P$ quando ogni punto di $P$ è un punto di $Q$. Due partizioni hanno come maggiorante l'unione dei loro punti, con punti scelti qualsiasi. Due partizioni con gli stessi punti ma punti scelti diversi vengono ognuna dopo l'altra, quindi l'ordine non è antisimmetrico.
- Il prodotto $D \times E$ di due insiemi diretti, con $(d, e) \le (d', e')$ quando $d \le d'$ ed $e \le e'$.

La @fig:fil-directed ne disegna tre.

::: figure fig:fil-directed {fig=g1-fil-directed width=1.0}
Tre insiemi diretti. (a) I numeri naturali, una catena. (b) I sottoinsiemi di $\{ 1, 2, 3 \}$ ordinati per inclusione; gli insiemi $\{ 1 \}$ e $\{ 2 \}$ non sono confrontabili, e $\{ 1, 2 \}$ è un maggiorante di tutti e due. (c) Tre partizioni di $[0, 1]$; le due superiori non sono confrontabili, e quella più bassa, con i punti di tutte e due, viene dopo tutte e due.
:::

::: definition def:fil-net (Rete)
Una **rete** in uno spazio $X$ è una funzione $x \colon D \to X$ da un insieme diretto $D$. Scrivi $x_d$ per $x(d)$ e $(x_d)_{d \in D}$ per la rete. La rete è *definitivamente* in un insieme $A$ quando esiste un $d_0 \in D$ con $x_d \in A$ per ogni $d \ge d_0$. È *frequentemente* in $A$ quando per ogni $d_0$ esiste un $d \ge d_0$ con $x_d \in A$.
:::

::: lean def:fil-net
:::

Una rete che è definitivamente in $A$ ed definitivamente in $B$ è definitivamente in $A \cap B$: se $d_1$ va bene per $A$ e $d_2$ per $B$, un maggiorante di $d_1$ e $d_2$ va bene per tutti e due. Questo passo usa i maggioranti di un insieme diretto, e le dimostrazioni che seguono lo usano più volte.

::: definition def:fil-net-limit (Limite di una rete)
Una rete $(x_d)_{d \in D}$ in $X$ *converge* a $x \in X$, e si scrive $x_d \to x$, quando è definitivamente in ogni intorno di $x$. Allora $x$ è un *limite* della rete.
:::

::: lean def:fil-net-limit
:::

Per $D = \mathbb{N}$ questa è la convergenza delle successioni (@def:tsp-convergence). La famiglia $(\alpha)_{\alpha < \omega_1}$, con $x_\alpha = \alpha$, è una rete in $[0, \omega_1]$ indicizzata da $[0, \omega_1)$. Converge a $\omega_1$: un intorno di $\omega_1$ contiene un intervallo $(\gamma, \omega_1]$, e $x_\alpha$ sta in questo intervallo per ogni $\alpha \ge \gamma + 1$.

Due reti vengono dall'analisi. Sia $f \colon [a, b] \to \mathbb{R}$ continua. La somma di Riemann $\sum_i f(s_i)(t_i - t_{i-1})$ di una partizione marcata è una rete indicizzata dalle partizioni marcate, e converge a $\int_a^b f$ (@exr:fil-riemann). Sia $(a_i)_{i \in I}$ una famiglia di numeri reali. La somma parziale $\sum_{i \in K} a_i$ è una rete indicizzata dagli insiemi finiti $K \subseteq I$. Per $I = \mathbb{N}$ questa rete converge esattamente quando la serie $\sum a_n$ converge assolutamente. Questi limiti portarono E. H. Moore e H. L. Smith alle reti nel 1922 [@moore1922].

## Chiusura, continuità e limiti

Il primo teorema completa il @thm:sax-sequence-lemma per ogni spazio.

::: theorem thm:fil-closure-nets (Chiusura con le reti)
Sia $A \subseteq X$. Un punto $x$ appartiene a $\overline{A}$ se e solo se qualche rete di punti di $A$ converge a $x$.
:::

::: proof
Sia $x \in \overline{A}$. Ogni $N \in \mathcal{N}(x)$ contiene un intorno aperto di $x$, e questo insieme incontra $A$ per la @prop:tsp-closure-limit-points. Scegli un punto $x_N \in N \cap A$ per ogni $N$. Questo dà una rete indicizzata da $\mathcal{N}(x)$. Se $N_0$ è un intorno di $x$ e $N \ge N_0$, allora $x_N \in N \subseteq N_0$. Quindi $x_N \to x$.

Viceversa, sia $x_d \to x$ con ogni $x_d \in A$. Ogni intorno aperto di $x$ contiene qualche $x_d$, quindi incontra $A$, e $x \in \overline{A}$.
:::

::: lean thm:fil-closure-nets
:::

La dimostrazione sceglie un punto in ogni intorno, quindi usa l'assioma di scelta. In $[0, \omega_1]$ la rete $(\alpha)_{\alpha < \omega_1}$ qui sopra raggiunge $\omega_1$ senza fare scelte, e in $\mathbb{R}_c$ l'@exr:fil-cocountable-net dà una rete in $[0, 1]$ che converge a $2$.

::: theorem thm:fil-continuity-nets (Continuità con le reti)
Un'applicazione $f \colon X \to Y$ è continua in $x$ esattamente quando $f(x_d) \to f(x)$ per ogni rete $(x_d)$ con $x_d \to x$. Quindi $f$ è continua esattamente quando conserva i limiti di tutte le reti.
:::

::: proof
Sia $f$ continua in $x$, sia $x_d \to x$, e sia $V$ un intorno di $f(x)$. Esiste un intorno $U$ di $x$ con $f(U) \subseteq V$, la rete è definitivamente in $U$, e quindi $f(x_d)$ è definitivamente in $V$.

Supponi che $f$ non sia continua in $x$. Allora esiste un intorno $V$ di $f(x)$ con $f(N) \not\subseteq V$ per ogni $N \in \mathcal{N}(x)$. Scegli $x_N \in N$ con $f(x_N) \notin V$. Come nel @thm:fil-closure-nets, $x_N \to x$, e $f(x_N)$ non è mai in $V$. L'ultima affermazione segue dal @thm:tmap-equivalent-forms, perché essere continua vuol dire essere continua in ogni punto.
:::

::: lean thm:fil-continuity-nets
:::

::: theorem thm:fil-hausdorff-nets (La proprietà di Hausdorff con le reti)
Uno spazio $X$ è uno spazio di Hausdorff esattamente quando ogni rete in $X$ ha al più un limite.
:::

::: proof
L'@exr:fil-unique-limit dimostra che in uno spazio di Hausdorff una rete ha al più un limite. Viceversa, siano $x \ne y$ due punti che nessuna coppia di aperti disgiunti separa. Allora $N \cap M$ non è vuoto per $N \in \mathcal{N}(x)$ e $M \in \mathcal{N}(y)$, poiché $N$ e $M$ contengono intorni aperti di $x$ e $y$. Costruisci una rete indicizzata dall'insieme diretto $\mathcal{N}(x) \times \mathcal{N}(y)$, e scegli $z_{(N, M)} \in N \cap M$. Per un intorno $N_0$ di $x$, ogni indice $(N, M) \ge (N_0, X)$ ha $z_{(N, M)} \in N \subseteq N_0$. Quindi $z \to x$, nello stesso modo $z \to y$, e la rete ha due limiti.
:::

::: lean thm:fil-hausdorff-nets
:::

Le successioni non bastano per la proprietà di Hausdorff. In $\mathbb{R}_c$ una successione ha al più un limite, poiché, se converge, è costante da un certo indice in poi. Ma due insiemi aperti non vuoti di $\mathbb{R}_c$ hanno complementari numerabili, quindi si incontrano, e $\mathbb{R}_c$ non è uno spazio di Hausdorff.

## sottoreti e punti di accumulazione

Una successione ha le sue sottosuccessioni. Una rete ha le sue sottoreti, e i loro indici possono venire da un nuovo insieme diretto.

::: definition def:fil-subnet (Sottorete)
Sia $(x_d)_{d \in D}$ una rete. Una rete $(y_e)_{e \in E}$ è una sua **sottorete** quando $y_e = x_{\varphi(e)}$ per un'applicazione $\varphi \colon E \to D$ con la proprietà seguente: per ogni $d_0 \in D$ esiste un $e_0 \in E$ tale che $\varphi(e) \ge d_0$ per ogni $e \ge e_0$.
:::

::: lean def:fil-subnet
:::

L'applicazione $\varphi$ può non essere iniettiva né crescente. Deve soltanto mandare gli indici avanzati di $E$ in indici avanzati di $D$. Una sottosuccessione è una sottorete, con $E = \mathbb{N}$ e $\varphi(k) = n_k$. Una sottorete di una successione può non essere una sottosuccessione, come mostra la @fig:fil-subnet. Una sottorete di una rete che converge a $x$ converge a $x$. Infatti, se la rete è in $N$ per $d \ge d_0$, allora la sottorete è in $N$ per $e \ge e_0$.

::: figure fig:fil-subnet {fig=g1-fil-subnet width=1.0}
(a) La successione $x_n = (-1)^n (1 + 1/n)$, che non ha limite. (b) La sottorete $y_t = x_{2 \lfloor t \rfloor}$, indicizzata dai numeri reali $t \ge 1$ con il loro ordine. L'applicazione $\varphi(t) = 2 \lfloor t \rfloor$ ha $\varphi(t) \ge n$ per $t \ge n$. La sottorete converge a $1$ (la linea tratteggiata), e non è una sottosuccessione, poiché il suo insieme di indici non è $\mathbb{N}$.
:::

::: definition def:fil-cluster-point (Punto di accumulazione di una rete)
Un punto $x$ è un **punto di accumulazione** di una rete quando la rete è frequentemente in ogni intorno di $x$.
:::

::: lean def:fil-cluster-point
:::

Un limite è un punto di accumulazione. La successione della @fig:fil-subnet ha i due punti di accumulazione $1$ e $-1$, e nessun limite.

::: theorem thm:fil-cluster-subnet (Punti di accumulazione e sottoreti)
Un punto $x$ è un punto di accumulazione di una rete $(x_d)_{d \in D}$ esattamente quando qualche sottorete della rete converge a $x$.
:::

::: proof
Sia $x$ un punto di accumulazione. Sia $E$ l'insieme delle coppie $(d, N)$ con $d \in D$, $N \in \mathcal{N}(x)$ e $x_d \in N$. Poni $(d, N) \le (d', N')$ quando $d \le d'$ e $N' \subseteq N$. L'insieme $E$ è diretto. Siano $(d_1, N_1)$ e $(d_2, N_2)$ in $E$, sia $d_3$ un maggiorante di $d_1$ e $d_2$, e sia $N = N_1 \cap N_2$. La rete è frequentemente in $N$, quindi esiste un $d \ge d_3$ con $x_d \in N$, e $(d, N)$ è un maggiorante in $E$.

Sia $\varphi(d, N) = d$. Per $d_0 \in D$ la coppia $(d_0, X)$ è in $E$, e per ogni $(d, N) \ge (d_0, X)$ vale $\varphi(d, N) \ge d_0$. Quindi $y_{(d, N)} = x_d$ è una sottorete. Sia $N_0 \in \mathcal{N}(x)$. Esiste un $d$ con $x_d \in N_0$, e per ogni $(d', N') \ge (d, N_0)$ vale $x_{d'} \in N' \subseteq N_0$. Quindi la sottorete converge a $x$.

Viceversa, supponi che una sottorete $(x_{\varphi(e)})_{e \in E}$ converga a $x$. Sia $N \in \mathcal{N}(x)$ e $d_0 \in D$. Esistono un $e_1$ con $\varphi(e) \ge d_0$ per $e \ge e_1$, e un $e_2$ con $x_{\varphi(e)} \in N$ per $e \ge e_2$. Un maggiorante $e$ di $e_1$ ed $e_2$ dà l'indice $d = \varphi(e) \ge d_0$ con $x_d \in N$.
:::

::: lean thm:fil-cluster-subnet
:::

Per le successioni il teorema non vale. La successione dell'@exr:tcpt-not-sequential ha un punto di accumulazione, poiché sta in uno spazio compatto (@thm:fil-compact-nets), e non ha sottosuccessioni convergenti. La sottorete costruita dalla dimostrazione ha come insieme di indici $E$, che può essere molto più grande di $\mathbb{N}$.

::: check chk:fil-nets
1. L'insieme degli intervalli aperti che contengono $0$, ordinato per inclusione inversa, è un insieme diretto? È totalmente ordinato?
2. Sia $x_n = n$ in $\mathbb{R}$ per $n \ge 1$. È $y_t = x_{\lfloor t \rfloor}$, per $t \ge 1$ reale, una sottorete? Converge?
3. Nella dimostrazione del @thm:fil-cluster-subnet, perché $(d_0, X)$ sta in $E$ per ogni $d_0$?
:::
