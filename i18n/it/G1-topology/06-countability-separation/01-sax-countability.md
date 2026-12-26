---
title: Assiomi di numerabilità
source: content/G1-topology/06-countability-separation/01-sax-countability.md
source_hash: "95feb8e9"
translator: agent
reviewed_by: ""
---

In uno spazio metrico le palle $B(x, 1/n)$ attorno a un punto $x$ formano una famiglia numerabile di intorni, e ogni intorno di $x$ ne contiene una. Molte dimostrazioni sugli spazi metrici usano questa famiglia, come fa N3 per le successioni e la continuità. In uno spazio topologico una famiglia così può non esistere, e il Capitolo 2 ha mostrato che allora le successioni non bastano per la continuità (@ex:tmap-cocountable).

::: definition def:sax-first-countable (spazio primo numerabile)
Una famiglia $\mathcal{B}_x$ di intorni di un punto $x$ è una base di intorni in $x$ quando ogni intorno di $x$ contiene un insieme di $\mathcal{B}_x$. Uno spazio $X$ è uno **spazio primo numerabile** quando ogni punto di $X$ ha una base di intorni numerabile.
:::

::: lean def:sax-first-countable
:::

::: definition def:sax-second-countable (spazio secondo numerabile)
Uno spazio è uno **spazio secondo numerabile** quando la sua topologia ha una base numerabile (@def:tsp-basis).
:::

::: lean def:sax-second-countable
:::

Uno spazio metrico è primo numerabile, con le palle $B(x, 1/n)$. Lo spazio $\mathbb{R}^n$ è secondo numerabile: le palle con centri e raggi razionali formano una base numerabile. Un sottospazio di uno spazio secondo numerabile è secondo numerabile, poiché le intersezioni $B \cap A$ di una base numerabile formano una base del sottospazio $A$ (@def:spq-subspace).

N3 chiama separabile uno spazio metrico quando ha un sottoinsieme denso numerabile (@def:mtop-separable). Le stesse parole hanno senso in ogni spazio topologico: un insieme $D \subseteq X$ è denso quando $\overline{D} = X$, e $X$ è uno [[separable-space|spazio separabile]] quando ha un sottoinsieme denso numerabile. L'ultima proprietà di numerabilità è più debole della compattezza.

::: definition def:sax-lindelof (Spazio di Lindelöf)
Uno spazio $X$ è uno **spazio di Lindelöf** quando ogni ricoprimento aperto di $X$ ha un sottoricoprimento numerabile.
:::

::: lean def:sax-lindelof
:::

Uno spazio compatto è uno spazio di Lindelöf, e allo stesso modo uno spazio numerabile. Un insieme non numerabile con la topologia discreta non lo è: il ricoprimento formato dagli insiemi $\{ x \}$ non ha un sottoricoprimento numerabile.

Il primo assioma permette di usare di nuovo le successioni. Scrivi $\overline{A}$ per la chiusura di $A$ (@def:tsp-closure).

::: theorem thm:sax-sequence-lemma (Successioni in uno spazio primo numerabile)
Sia $X$ uno spazio primo numerabile.

1. Sia $A \subseteq X$. Un punto $x$ appartiene a $\overline{A}$ esattamente quando qualche successione di punti di $A$ converge a $x$.
2. Un'applicazione $f \colon X \to Y$ è continua esattamente quando $x_n \to x$ implica $f(x_n) \to f(x)$ per ogni successione convergente di $X$.
:::

::: proof
1. Se $a_n \to x$ con $a_n \in A$, allora ogni intorno di $x$ contiene qualche $a_n$, quindi $x \in \overline{A}$. Questa metà vale in ogni spazio. Viceversa, sia $x \in \overline{A}$ e sia $B_1, B_2, \dots$ una base di intorni in $x$. Poni $V_n = B_1 \cap \dots \cap B_n$. Gli insiemi $V_n$ sono intorni di $x$, si restringono al crescere di $n$, e ogni intorno di $x$ contiene qualche $V_N$. Ogni $V_n$ incontra $A$, quindi possiamo scegliere $a_n \in V_n \cap A$. Un intorno di $x$ contiene qualche $V_N$, quindi contiene $a_n$ per ogni $n \ge N$. Quindi $a_n \to x$.
2. Un'applicazione continua conserva i limiti per la @prop:tmap-sequential. Viceversa, supponi che $f$ conservi i limiti e sia $F \subseteq Y$ chiuso. Sia $x \in \overline{f^{-1}(F)}$. Per la parte 1 esistono $x_n \in f^{-1}(F)$ con $x_n \to x$. Allora $f(x_n) \to f(x)$, e $f(x) \in \overline{F} = F$ per la prima metà della parte 1. Quindi $x \in f^{-1}(F)$, e $f^{-1}(F)$ è chiuso. Per il @thm:tmap-equivalent-forms, $f$ è continua.
:::

::: lean thm:sax-sequence-lemma
:::

La retta conumerabile dell'@ex:tmap-cocountable non è primo numerabile, poiché la parte 2 non vale. Anche la parte 1 non vale: $0$ appartiene alla chiusura di $\mathbb{R} \setminus \{ 0 \}$, e per la @prop:tsp-cocountable-sequences nessuna successione di punti non nulli converge a $0$.

::: theorem thm:sax-second-countable (Spazi secondo numerabili)
1. Uno spazio secondo numerabile è primo numerabile, separabile e di Lindelöf.
2. Per uno spazio metrico $X$ queste tre proprietà sono equivalenti: $X$ è secondo numerabile, $X$ è separabile, $X$ è uno spazio di Lindelöf.
:::

::: proof
La parte 1 è l'@exr:sax-second-countable-proof. Per la parte 2, uno spazio metrico separabile è secondo numerabile per l'@exr:mtop-countable-base, e la parte 1 dà le altre implicazioni. Resta da dimostrare che uno spazio metrico di Lindelöf è separabile. Per ogni $n \ge 1$ le palle $B(x, 1/n)$ con $x \in X$ ricoprono $X$, quindi una quantità numerabile di queste ricopre $X$. Sia $D_n$ l'insieme dei loro centri e sia $D$ l'unione di tutti gli insiemi $D_n$. Allora $D$ è numerabile. Sia $y \in X$ e $\varepsilon > 0$, e prendi $n$ con $1/n < \varepsilon$. Qualche palla $B(c, 1/n)$ con $c \in D_n$ contiene $y$, quindi $d(c, y) < \varepsilon$. Quindi $D$ è denso.
:::

::: lean thm:sax-second-countable
:::

La retta di Sorgenfrey $\mathbb{R}_{\ell}$ dell'@ex:tsp-sorgenfrey ha gli intervalli $[a, b)$ come base. Mostra che la parte 2 non vale senza una metrica.

::: proposition prop:sax-sorgenfrey (La retta di Sorgenfrey)
La retta di Sorgenfrey è primo numerabile, separabile e di Lindelöf. Non è secondo numerabile.
:::

::: proof
Gli intervalli $[x, x + 1/n)$ formano una base di intorni numerabile in $x$. Ogni intervallo $[a, b)$ con $a < b$ contiene un numero razionale, quindi $\mathbb{Q}$ è denso.

Sia $\mathcal{B}$ una base. Per ogni $x$ l'insieme $[x, x + 1)$ è aperto e contiene $x$, quindi esiste un $B_x \in \mathcal{B}$ con $x \in B_x \subseteq [x, x + 1)$. Allora $x$ è il minimo elemento di $B_x$, quindi punti diversi $x$ danno insiemi $B_x$ diversi. Quindi $\mathcal{B}$ non è numerabile.

Sia $\mathcal{U}$ un ricoprimento aperto. Per ogni $x$ scegli $U_x \in \mathcal{U}$ e $b_x > x$ con $[x, b_x) \subseteq U_x$. Sia $W$ l'unione degli intervalli aperti $(x, b_x)$. Con la topologia usuale, come sottospazio di $\mathbb{R}$, è secondo numerabile, e una quantità numerabile di intervalli $(x_k, b_{x_k})$ ricopre $W$ per la parte 1 del @thm:sax-second-countable. Sia $C = \mathbb{R} \setminus W$. Per $x < x'$ in $C$ vale $b_x \le x'$, poiché $x' \notin (x, b_x)$. Quindi gli intervalli $(x, b_x)$ con $x \in C$ sono a due a due disgiunti. Ognuno contiene un numero razionale, quindi $C$ è numerabile. Gli insiemi $U_{x_k}$ ricoprono $W$, e gli insiemi $U_x$ con $x \in C$ ricoprono $C$. Insieme formano un sottoricoprimento numerabile.
:::

Quindi la retta di Sorgenfrey non è metrizzabile: per la parte 2 del @thm:sax-second-countable, uno spazio metrico separabile è secondo numerabile.

::: check chk:sax-countability
1. Dimostra che un sottospazio di uno spazio primo numerabile è primo numerabile.
2. Quali di questi spazi sono spazi di Lindelöf: $\mathbb{R}$, la retta di Sorgenfrey, un insieme non numerabile con la topologia discreta?
3. Nella retta di Sorgenfrey, la successione $1/n$ converge a $0$? La successione $-1/n$?
:::
