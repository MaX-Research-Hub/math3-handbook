---
title: Insiemi compatti
source: content/N2-multivariable-calculus/02-open-sets-continuity/03-top-compact.md
source_hash: "924b474e"
translator: agent
reviewed_by: ""
---

Sulla retta reale, un intervallo chiuso $[a, b]$ ha una proprietà che gli intervalli aperti e la retta intera non hanno: ogni successione in esso ammette una sottosuccessione convergente a un punto dell'intervallo. N1 usò questa proprietà per dimostrare il teorema di Weierstrass. Questa sezione determina tutti gli insiemi di $\mathbb{R}^n$ con la stessa proprietà.

Un insieme $A \subseteq \mathbb{R}^n$ è [limitato]{.idx} se è contenuto in una palla $B(\mathbf{0}, R)$. Una successione è limitata se l'insieme dei suoi termini è limitato. Per l'@eq:rn-coordinate-bound e l'@eq:rn-norm-inequalities, un insieme è limitato esattamente quando ogni coordinata è limitata su di esso, cioè quando è contenuto in una scatola $[-R, R]^n$.

::: theorem thm:bolzano-weierstrass-rn (Teorema di Bolzano-Weierstrass in $\mathbb{R}^n$)
Ogni successione limitata in $\mathbb{R}^n$ ammette una sottosuccessione convergente.
:::

::: proof
I termini sono contenuti in un cubo $Q_0 = [-R, R]^n$ di lato $L = 2R$. Dimezziamo ogni lato di $Q_0$. Questo suddivide $Q_0$ in $2^n$ cubi chiusi di lato $L/2$, come nella @fig:top-boxes-bw. Infiniti indici $k$ hanno $\mathbf{x}_k$ in $Q_0$, quindi infiniti hanno $\mathbf{x}_k$ in uno dei $2^n$ cubi più piccoli. Chiamiamo quel cubo $Q_1$. Dimezziamo $Q_1$ nello stesso modo e scegliamo un cubo $Q_2$ di lato $L/4$ che contiene $\mathbf{x}_k$ per infiniti $k$. Procedendo così, si ottengono cubi $Q_0 \supseteq Q_1 \supseteq Q_2 \supseteq \cdots$, con $Q_j$ di lato $L/2^j$ e con infiniti termini in ciascuno di essi.

Scegliamo $k_1$ con $\mathbf{x}_{k_1} \in Q_1$, poi $k_2 > k_1$ con $\mathbf{x}_{k_2} \in Q_2$, e così via. Questo è possibile perché ogni $Q_j$ contiene termini con indici arbitrariamente grandi. Per ogni coordinata $i$, i lati dei cubi nella direzione $i$ formano intervalli chiusi incapsulati le cui lunghezze tendono a 0. Per la @prop:reals-nested-intervals essi hanno esattamente un punto comune $a_i$. Il punto $\mathbf{a} = (a_1, \dots, a_n)$ appartiene a ogni cubo $Q_j$. Due punti di un cubo di lato $s$ distano al più $\sqrt{n} \, s$, la lunghezza della sua diagonale. Quindi
$$ \lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert \le \sqrt{n} \, \frac{L}{2^j} \to 0 , $$
e la sottosuccessione $(\mathbf{x}_{k_j})$ converge a $\mathbf{a}$.
:::

::: lean thm:bolzano-weierstrass-rn
:::

::: figure fig:top-boxes-bw {fig=n2-boxes-bw width=0.65}
La dimostrazione del @thm:bolzano-weierstrass-rn nel piano. Il quadrato $Q_0$ è suddiviso in quattro quadrati, e $Q_1$ è uno di quelli che contiene infiniti termini della successione. Poi $Q_1$ è suddiviso in quattro, e così via. I quadrati incapsulati $Q_0 \supseteq Q_1 \supseteq Q_2 \supseteq Q_3$ si riducono a un punto $\mathbf{a}$, il limite di una sottosuccessione.
:::

Esiste una seconda dimostrazione, che usa solo il teorema di N1. Le prime coordinate $x_{k,1}$ formano una successione limitata di numeri, quindi una sottosuccessione di $(\mathbf{x}_k)$ ha le prime coordinate convergenti (@thm:bolzano-weierstrass). Prendiamo una sottosuccessione di quella sottosuccessione le cui seconde coordinate convergono, e così via per $n$ passi. Una sottosuccessione di una successione convergente ha lo stesso limite, quindi dopo $n$ passi tutte le coordinate convergono. La dimostrazione per cubi è quella che ritroveremo con le scatole dell'integrale nel Capitolo 10.

::: definition def:compact-rn (Insieme compatto)
Un insieme $K \subseteq \mathbb{R}^n$ è **compatto** se ogni successione di punti di $K$ ammette una sottosuccessione convergente a un punto di $K$.
:::

::: lean def:compact-rn
:::

::: theorem thm:heine-borel (Teorema di Heine-Borel)
Un insieme $K \subseteq \mathbb{R}^n$ è compatto se e solo se è chiuso e limitato.
:::

::: proof
Sia $K$ chiuso e limitato, e sia $(\mathbf{x}_k)$ una successione in $K$. Essa è limitata, quindi per il @thm:bolzano-weierstrass-rn ammette una sottosuccessione convergente a un certo $\mathbf{a}$. I termini appartengono all'insieme chiuso $K$, quindi $\mathbf{a} \in K$ per la @prop:top-closed-sequences. Dunque $K$ è compatto.

Viceversa, sia $K$ compatto. Se $K$ non fosse limitato, esisterebbero punti $\mathbf{x}_k \in K$ con $\lVert \mathbf{x}_k \rVert > k$. Ogni sottosuccessione sarebbe allora non limitata, ma una successione convergente è limitata (la dimostrazione della @prop:convergent-bounded funziona con la norma). Quindi nessuna sottosuccessione converge, una contraddizione. Se $K$ non fosse chiuso, esisterebbe una successione in $K$ convergente a un punto $\mathbf{a} \notin K$, per la @prop:top-closed-sequences. Anche ogni sua sottosuccessione converge a $\mathbf{a}$, quindi nessuna converge a un punto di $K$, ancora una contraddizione.
:::

::: lean thm:heine-borel
:::

::: example ex:top-compact-sets (Insiemi compatti e insiemi non compatti)
1. Le palle chiuse $\overline{B}(\mathbf{a}, r)$, le scatole chiuse $[a_1, b_1] \times \dots \times [a_n, b_n]$, le sfere $\{\lVert \mathbf{x} \rVert = r\}$ e gli insiemi finiti sono chiusi e limitati, quindi sono compatti.
2. La palla aperta $B(\mathbf{0}, 1)$ è limitata ma non chiusa. La successione $(1 - 1/k) \mathbf{e}_1$ al suo interno converge a $\mathbf{e}_1$, che è esterno alla palla, quindi nessuna sottosuccessione ha il suo limite nella palla.
3. L'iperbole $\{(x, y) : xy = 1\}$ è chiusa ma non limitata. La successione $(k, 1/k)$ al suo interno non ammette sottosuccessioni convergenti.
:::

::: remark rem:top-open-covers (Compattezza tramite coperture aperte)
Molti testi definiscono la compattezza in un altro modo. Una famiglia di insiemi aperti la cui unione contiene $K$ è una [copertura aperta]{.idx} di $K$. L'insieme $K$ è compatto in quel senso se ogni copertura aperta di $K$ ammette una sottofamiglia finita che copre $K$. In $\mathbb{R}^n$ le due definizioni coincidono, ed entrambe significano chiuso e limitato. L'@exr:top-lebesgue-number dimostra una metà di questo fatto. Negli spazi dei volumi successivi, come gli spazi di funzioni, la definizione tramite coperture è quella che funziona in generale, e gli insiemi chiusi e limitati non sono sempre compatti.
:::

::: check chk:top-compact
Quali di questi insiemi sono compatti: il quadrato $[0, 1]^2$; la retta $y = 2x$; l'insieme $\{(x, y) : x^2 + 4y^2 \le 4\}$; l'insieme $\{1/k : k \ge 1\}$ in $\mathbb{R}$?
:::
