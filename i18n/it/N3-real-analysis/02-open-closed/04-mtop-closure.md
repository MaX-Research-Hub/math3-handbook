---
title: Interno, chiusura e bordo
source: content/N3-real-analysis/02-open-closed/04-mtop-closure.md
source_hash: "8d5aa5ca"
translator: agent
reviewed_by: ""
---

Ogni insieme si trova tra un insieme aperto e un insieme chiuso. Il più grande insieme aperto contenuto in esso è il suo interno, e il più piccolo insieme chiuso che lo contiene è la sua chiusura. N2 ha definito questi insiemi in $\mathbb{R}^n$ con le palle, e le stesse definizioni valgono in ogni spazio metrico.

::: definition def:mtop-interior (Interno)
Sia $A \subseteq X$. Un punto $x$ è un punto interno di $A$ quando qualche palla $B(x, r)$ è contenuta in $A$. L'insieme dei punti interni di $A$ è l'**interno** di $A$, scritto $\operatorname{int} A$.
:::

::: lean def:mtop-interior
:::

::: definition def:mtop-closure (Chiusura)
Sia $A \subseteq X$. La **chiusura** di $A$ è l'insieme $\overline{A}$ dei punti $x \in X$ con $d(x, A) = 0$. In altri termini, $x \in \overline{A}$ quando ogni palla $B(x, r)$ contiene un punto di $A$.
:::

::: lean def:mtop-closure
:::

::: definition def:mtop-boundary (Bordo)
Il **bordo** di $A \subseteq X$ è l'insieme $\partial A = \overline{A} \setminus \operatorname{int} A$. Un punto $x$ appartiene a $\partial A$ quando ogni palla centrata in $x$ contiene un punto di $A$ e un punto di $X \setminus A$.
:::

::: lean def:mtop-boundary
:::

Le due definizioni della chiusura coincidono, poiché $d(x, A) = \inf_{a \in A} d(x, a)$ è uguale a 0 esattamente quando ci sono punti di $A$ vicini a $x$ quanto si vuole (@def:ms-distance-to-set). Le due definizioni del bordo coincidono, poiché $x \notin \operatorname{int} A$ significa che ogni palla centrata in $x$ incontra $X \setminus A$. Per un insieme del piano, la @fig:mtop-interior-closure-boundary disegna i tre insiemi.

::: figure fig:mtop-interior-closure-boundary {fig=n3-mtop-interior-closure-boundary width=1}
Un insieme $A$ del piano e i tre insiemi costruiti da esso. Nel primo riquadro $A$: una regione con il bordo superiore in $A$ (tratto pieno) e il bordo inferiore fuori da $A$ (tratteggiato), e una fila di punti di $A$ che tende a un punto $p$ fuori da $A$. Nel secondo l'interno, cioè la regione aperta dentro il bordo. Nel terzo la chiusura, cioè la regione con tutto il suo bordo, la fila di punti e $p$. Nel quarto il bordo di $A$, cioè tutto il contorno, la fila di punti e $p$.
:::

::: theorem thm:mtop-closure-limits (Chiusura, interno e limiti)
Sia $A \subseteq X$.

1. La chiusura $\overline{A}$ è l'insieme dei limiti delle successioni convergenti di punti di $A$. È anche l'unione di $A$ e dei suoi punti di accumulazione.
2. La chiusura $\overline{A}$ è chiusa ed è contenuta in ogni insieme chiuso che contiene $A$. Quindi $A$ è chiuso esattamente quando $A = \overline{A}$.
3. L'interno $\operatorname{int} A$ è aperto e contiene ogni insieme aperto contenuto in $A$. Quindi $A$ è aperto esattamente quando $A = \operatorname{int} A$.
4. Il complementare della chiusura è l'interno del complementare: $X \setminus \overline{A} = \operatorname{int} (X \setminus A)$.
:::

::: proof
Per il punto 1, se $x \in \overline{A}$, scegliamo $a_n \in A$ con $d(a_n, x) < 1/n$; allora $a_n \to x$. Viceversa, se $a_n \in A$ e $a_n \to x$, ogni palla centrata in $x$ contiene qualche $a_n$, quindi $x \in \overline{A}$. Un punto di $\overline{A}$ o appartiene ad $A$, o ogni palla centrata in esso contiene un punto di $A$ diverso da esso, e allora è un punto di accumulazione.

Il punto 4 segue dalle definizioni. Un punto $x$ non sta in $\overline{A}$ esattamente quando qualche palla centrata in $x$ non incontra $A$, cioè sta in $X \setminus A$.

Per il punto 3, sia $x \in \operatorname{int} A$, con $B(x, r) \subseteq A$. Ogni punto $y$ di $B(x, r)$ ha una palla $B(y, s)$ contenuta in $B(x, r)$ per la @prop:mtop-ball-open, quindi $y$ è un punto interno di $A$. Dunque $B(x, r) \subseteq \operatorname{int} A$, e $\operatorname{int} A$ è aperto. Se $U \subseteq A$ è aperto, ogni punto di $U$ ha una palla contenuta in $U$, quindi contenuta in $A$, e $U \subseteq \operatorname{int} A$.

Il punto 2 segue dai punti 3 e 4 passando ai complementari. L'insieme $\overline{A}$ è il complementare dell'insieme aperto $\operatorname{int}(X \setminus A)$, quindi è chiuso. Se $F \supseteq A$ è chiuso, allora $X \setminus F$ è un insieme aperto contenuto in $X \setminus A$, quindi sta in $\operatorname{int}(X \setminus A) = X \setminus \overline{A}$, e $\overline{A} \subseteq F$.
:::

::: lean thm:mtop-closure-limits
:::

Per il punto 2 la chiusura di $A$ è l'intersezione di tutti gli insiemi chiusi che contengono $A$, e per il punto 3 l'interno è l'unione di tutti gli insiemi aperti contenuti in $A$. Il bordo $\partial A = \overline{A} \cap \overline{X \setminus A}$ è chiuso, come intersezione di due insiemi chiusi.

::: example ex:mtop-closure-examples (Interni, chiusure e bordi)
1. In $\mathbb{R}$, l'insieme $A = [0, 1)$ ha interno $(0, 1)$, chiusura $[0, 1]$ e bordo $\{0, 1\}$.
2. In $\mathbb{R}$, l'insieme $\mathbb{Q}$ ha interno vuoto, poiché ogni intervallo contiene numeri irrazionali, e chiusura $\mathbb{R}$, poiché ogni intervallo contiene numeri razionali. Il suo bordo è tutto $\mathbb{R}$.
3. In $\mathbb{R}^2$, l'insieme $A = \{ (x, y) : y > 0 \} \cup \{ (0, -1) \}$ ha interno il semipiano superiore aperto, chiusura il semipiano superiore chiuso insieme a $(0, -1)$, e bordo l'asse $x$ insieme a $(0, -1)$.
4. In $C[0, 1]$ con $d_\infty$, l'insieme $F$ dell'@ex:mtop-closed-depends è chiuso e ha interno vuoto. Ogni palla centrata in $f \in F$ contiene $f + \tfrac{r}{2}$, che non sta in $F$.
:::

## La chiusura di una palla

In $\mathbb{R}^n$ la chiusura della palla aperta $B(x, r)$ è la palla chiusa $\overline{B}(x, r)$. Questo spiega la notazione, ma in uno spazio metrico generale può non essere così. La chiusura di una palla aperta è sempre contenuta nella palla chiusa con lo stesso raggio, poiché la palla chiusa è un insieme chiuso che contiene la palla aperta (punto 2). I due insiemi possono essere diversi.

::: example ex:mtop-discrete-closure (Una palla la cui chiusura non è la palla chiusa)
Sia $X$ munito della metrica discreta e con almeno due punti. La palla aperta $B(x, 1)$ è $\{x\}$, ed è chiusa, quindi la sua chiusura è $\{x\}$. La palla chiusa $\overline{B}(x, 1)$ è tutto $X$ (@ex:ms-ball-gallery). Come secondo esempio, sia $X = [0, 1] \cup \{2\}$ con la distanza di $\mathbb{R}$. La palla $B(1, 1)$ è $(0, 1]$, la sua chiusura è $[0, 1]$, e la palla chiusa $\overline{B}(1, 1)$ è $[0, 1] \cup \{2\}$ (@fig:mtop-discrete-closure).
:::

::: figure fig:mtop-discrete-closure {fig=n3-mtop-discrete-closure width=0.85}
A sinistra: un insieme $X$ di cinque punti con la metrica discreta. La palla aperta di raggio 1 centrata in $x$ è $\{x\}$, e lo è anche la sua chiusura, mentre la palla chiusa di raggio 1 è tutto $X$. A destra: lo spazio $X = [0, 1] \cup \{2\}$. La chiusura di $B(1, 1)$ è $[0, 1]$, e la palla chiusa $\overline{B}(1, 1)$ contiene anche il punto $2$.
:::

Perciò scriviamo $\overline{B(x, r)}$ per la chiusura di una palla aperta e $\overline{B}(x, r)$ per la palla chiusa, e i due insiemi possono essere diversi. In uno spazio normato, come $\mathbb{R}^n$, $\ell^\infty$ o $C[a, b]$, coincidono. Se $d(x, y) = r$, i punti $y_t = x + t(y - x)$ con $0 < t < 1$ stanno in $B(x, r)$ e tendono a $y$ per $t \to 1$.

::: check chk:mtop-closure
1. Trova l'interno, la chiusura e il bordo di $\{1/n : n \ge 1\}$ in $\mathbb{R}$.
2. Trova l'interno, la chiusura e il bordo dell'insieme $\{ (x, y) : 0 < x^2 + y^2 \le 1 \}$ nel piano.
3. Dimostra che $\overline{A \cup B} = \overline{A} \cup \overline{B}$ per sottoinsiemi $A$ e $B$ di $X$.
:::
