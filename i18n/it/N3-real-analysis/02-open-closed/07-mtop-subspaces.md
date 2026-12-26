---
title: Sottospazi
source: content/N3-real-analysis/02-open-closed/07-mtop-subspaces.md
source_hash: "be50b856"
translator: agent
reviewed_by: ""
---

Un sottoinsieme $Y$ di uno spazio metrico $X$ è uno spazio metrico con la metrica indotta (@def:ms-subspace-metric), quindi ha i propri insiemi aperti. Questi differiscono dagli insiemi aperti di $X$. L'intervallo $[0, 1)$ non è aperto in $\mathbb{R}$, ma nello spazio $Y = [0, 1]$ la palla $B_Y(0, \tfrac12) = [0, \tfrac12)$ centrata in $0$ è contenuta in $[0, 1)$, e $[0, 1)$ è aperto in $Y$ (@fig:mtop-relative-open).

::: definition def:mtop-relatively-open (Insieme relativamente aperto)
Sia $Y \subseteq X$ munito della metrica indotta. Un insieme $U \subseteq Y$ è **aperto in** $Y$, o **relativamente aperto** in $Y$, quando è un insieme aperto dello spazio metrico $Y$. Un insieme è chiuso in $Y$ quando il suo complementare in $Y$ è aperto in $Y$.
:::

::: lean def:mtop-relatively-open
:::

Una palla di $Y$ è la traccia su $Y$ di una palla di $X$ con lo stesso centro: $B_Y(y, r) = Y \cap B(y, r)$, poiché entrambi gli insiemi contengono i punti di $Y$ a distanza minore di $r$ da $y$. Questo permette di ricavare gli insiemi aperti di $Y$ da quelli di $X$.

::: proposition prop:mtop-relatively-open (Insiemi aperti di un sottospazio)
Sia $Y \subseteq X$. Un insieme $U \subseteq Y$ è aperto in $Y$ esattamente quando $U = Y \cap V$ per un insieme $V$ aperto in $X$. Un insieme $C \subseteq Y$ è chiuso in $Y$ esattamente quando $C = Y \cap F$ per un insieme $F$ chiuso in $X$.
:::

::: proof
Se $V$ è aperto in $X$ e $y \in Y \cap V$, allora una palla $B(y, r)$ è contenuta in $V$, quindi $B_Y(y, r) = Y \cap B(y, r)$ è contenuta in $Y \cap V$. Dunque $Y \cap V$ è aperto in $Y$. Viceversa, sia $U$ aperto in $Y$. Per ogni $y \in U$ scegliamo $r_y > 0$ tale che $B_Y(y, r_y) \subseteq U$, e sia $V$ l'unione delle palle $B(y, r_y)$ di $X$. Allora $V$ è aperto in $X$, e $Y \cap V$ è l'unione degli insiemi $Y \cap B(y, r_y) = B_Y(y, r_y)$, che è $U$.

Per gli insiemi chiusi si prendono i complementari: $Y \setminus (Y \cap V) = Y \cap (X \setminus V)$.
:::

::: lean prop:mtop-relatively-open
:::

::: figure fig:mtop-relative-open {fig=n3-mtop-relative-open width=0.8}
L'intervallo $[0, 1)$ è aperto in $Y = [0, 1]$, poiché è la traccia su $Y$ dell'intervallo aperto $(-1, 1)$ di $\mathbb{R}$. La palla di $Y$ centrata in $0$ di raggio $\tfrac12$ è $[0, \tfrac12)$, metà della palla $(-\tfrac12, \tfrac12)$ di $\mathbb{R}$.
:::

::: example ex:mtop-subspace-examples (Insiemi aperti e chiusi di sottospazi)
1. In $Y = [0, 1]$, l'insieme $[0, 1) = Y \cap (-1, 1)$ è aperto. L'insieme $(\tfrac12, 1]$ è aperto in $Y$, e l'insieme $[0, \tfrac12]$ è chiuso in $Y$.
2. In $Y = \mathbb{Q}$, l'insieme $A = \{ q \in \mathbb{Q} : q^2 < 2 \}$ è aperto e chiuso. È $\mathbb{Q} \cap (-\sqrt2, \sqrt2)$ e anche $\mathbb{Q} \cap [-\sqrt2, \sqrt2]$, poiché $\pm\sqrt2$ non sono razionali. Quindi $\mathbb{Q}$ si spezza in due pezzi aperti, $A$ e il suo complementare, e nel linguaggio del Capitolo 6 $\mathbb{Q}$ non è connesso.
3. In $Y = \mathbb{Z}$, ogni insieme $\{n\} = \mathbb{Z} \cap (n - \tfrac12, n + \tfrac12)$ è aperto. Quindi ogni sottoinsieme di $\mathbb{Z}$ è aperto in $\mathbb{Z}$, come in uno spazio discreto.
:::

Se $Y$ è aperto in $X$, allora un sottoinsieme di $Y$ è aperto in $Y$ esattamente quando è aperto in $X$, poiché $Y \cap V$ è allora intersezione di due insiemi aperti di $X$. Allo stesso modo, se $Y$ è chiuso in $X$, gli insiemi chiusi in $Y$ sono gli insiemi chiusi in $X$ che sono contenuti in $Y$. La chiusura di $A \subseteq Y$ in $Y$ è $Y \cap \overline{A}$, dove $\overline{A}$ è la chiusura in $X$. Quindi $\mathbb{Q}$ è denso in $\mathbb{R}$, e la sua chiusura nel sottospazio $\mathbb{Q}$ è $\mathbb{Q}$ stesso.

::: check chk:mtop-subspaces
1. $(0, 1]$ è aperto in $Y = [-1, 1]$? È aperto in $Y = [0, 1]$? È chiuso in $Y = (0, 2)$?
2. Dimostra che ogni insieme con un solo punto è aperto nel sottospazio $\{ 1/n : n \ge 1 \}$ di $\mathbb{R}$, e che $\{0\}$ non è aperto in $\{0\} \cup \{ 1/n : n \ge 1 \}$.
3. Nel sottospazio $\{ x \in \mathbb{R}^2 : x_2 = 0 \}$ del piano, descrivi gli insiemi aperti.
:::

## Da $\mathbb{R}^n$ agli spazi metrici {#sec:mtop-link-n2 link=N2}

N2, Capitolo 2, ha costruito gli insiemi aperti di $\mathbb{R}^n$ a partire dalle palle. Alcuni dei suoi risultati usano solo la disuguaglianza triangolare, e questo capitolo li ha dimostrati in ogni spazio metrico. Altri usano le coordinate o la completezza di $\mathbb{R}$, e non valgono in alcuni spazi metrici.

I risultati che valgono in ogni spazio metrico sono questi. Le palle sono aperte e le palle chiuse sono chiuse (@prop:top-balls-open, qui la @prop:mtop-ball-open). Le regole per unioni e intersezioni valgono (@prop:top-unions-intersections, qui il @thm:mtop-open-set-algebra). L'interno è il più grande insieme aperto contenuto in un insieme, e la chiusura il più piccolo insieme chiuso che lo contiene (@prop:top-interior-closure, qui il @thm:mtop-closure-limits). Un insieme è chiuso esattamente quando contiene i limiti delle successioni convergenti che vi appartengono (@prop:top-closed-sequences, qui il @thm:mtop-closed-sequential).

I risultati che richiedono $\mathbb{R}^n$ sono questi. La convergenza di ogni coordinata dà la convergenza nella metrica (@prop:coordinatewise-convergence), e $\ell^\infty$ mostra che ciò non vale con infinite coordinate. Ogni successione limitata ammette una sottosuccessione convergente (@thm:bolzano-weierstrass-rn), e la successione $e^{(n)}$ di $\ell^\infty$ mostra che ciò non vale. Ogni successione di Cauchy converge (@prop:top-cauchy-complete), e ciò non vale in $\mathbb{Q}$, come mostra il Capitolo 3. Gli insiemi chiusi e limitati sono i compatti (@thm:heine-borel), e il Capitolo 4 mostra che ciò non vale in $\ell^\infty$ e in $C[0, 1]$. La chiusura di una palla è la palla chiusa, e l'@ex:mtop-discrete-closure mostra che ciò non vale in uno spazio discreto.
