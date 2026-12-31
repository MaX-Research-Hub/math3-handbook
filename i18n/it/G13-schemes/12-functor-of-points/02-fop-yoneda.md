---
title: Gli schemi come funtori
source: content/G13-schemes/12-functor-of-points/02-fop-yoneda.md
source_hash: "5cbac9bd"
translator: agent
reviewed_by: ""
---

## Il funtore di uno schema

Fissa uno schema di base $S$. Tutti gli schemi di questa sezione sono schemi su $S$, e $X(T)$ è l'insieme degli $S$-morfismi $T \to X$. Per $S = \operatorname{Spec}\mathbb{Z}$ non c'è alcuna condizione, poiché ogni schema ha esattamente un morfismo in $\operatorname{Spec}\mathbb{Z}$.

::: definition def:fop-points (Funtore dei punti)
Il **funtore dei punti** di uno schema $X$ su $S$ è il funtore contravariante $h_X$ dagli schemi su $S$ agli insiemi definito da
$$ h_X(T) = X(T) = \operatorname{Hom}_S(T, X) . $$ {#eq:fop-points}
Esso manda un $S$-morfismo $g : T' \to T$ nell'applicazione $X(T) \to X(T')$, $s \mapsto s \circ g$.
:::

::: lean def:fop-points
:::

Per $S = \operatorname{Spec} k$ con $k$ anello scrivi anche $X(A) = X(\operatorname{Spec} A)$ per le $k$-algebre $A$. Un omomorfismo $A \to B$ dà un morfismo $\operatorname{Spec} B \to \operatorname{Spec} A$ e quindi un'applicazione $X(A) \to X(B)$. Quindi sugli anelli il funtore è covariante. Vale una convenzione in tutto il capitolo: i funtori sugli schemi sono contravarianti, i funtori sugli anelli sono covarianti e, per lo stesso $X$, differiscono solo per $\operatorname{Spec}$.

::: example ex:fop-vectors (Vettori, unità e matrici)
1. Un morfismo da $T$ a $\operatorname{Spec} B$ è un omomorfismo $B \to \Gamma(T, \mathcal{O}_T)$ (@thm:aff-adjunction). Quindi $\mathbb{A}^n(T) = \Gamma(T, \mathcal{O}_T)^n$ e $\mathbb{A}^n(A) = A^n$.
2. $\operatorname{Spec}\mathbb{Z}[x, x^{-1}]$ ha come punti a valori in $A$ gli elementi di $A^\times$. L'anello $\mathbb{Z}[x_{ij}, 1/\det]$ in $n^2$ variabili dà uno schema $\operatorname{GL}_n$, e $\operatorname{GL}_n(A)$ è il gruppo delle matrici invertibili su $A$.
3. Sia $U = \mathbb{A}^n \setminus \{ 0 \}$ il sottoschema aperto di $\mathbb{A}^n_{\mathbb{Z}}$ che è l'unione degli insiemi $D(x_i)$. Un vettore $a \in A^n$ è un morfismo in $\mathbb{A}^n$, e la controimmagine di $D(x_i)$ è $D(a_i)$. Quindi il morfismo ha valori in $U$ esattamente quando gli insiemi $D(a_i)$ ricoprono $\operatorname{Spec} A$. Quindi $U(A)$ è l'insieme dei vettori unimodulari.
4. Per un anello locale $A$, l'insieme $\mathbb{P}^n(A)$ è formato dai vettori unimodulari a meno di unità (@thm:schm-local-points). Per altri anelli possono esserci più punti, come mostra l'@exr:schm-class-group.
5. L'insieme $(X \times_S Y)(T)$ è l'insieme delle coppie in $X(T) \times Y(T)$, per l'@eq:fpr-functor-base.
:::

## I morfismi sono applicazioni naturali

Un $S$-morfismo $f : X \to Y$ dà un'applicazione $X(T) \to Y(T)$, $s \mapsto f \circ s$, per ogni $T$. Queste applicazioni sono compatibili con tutti i morfismi $T' \to T$. In altre parole, formano una [[natural-transformation|trasformazione naturale]] $h_X \to h_Y$ (@fig:fop-yoneda). Il lemma di Yoneda (@thm:yon-lemma, @cor:yon-hom) dice che non ce ne sono altre: ogni trasformazione naturale $\alpha : h_X \to h_Y$ proviene da un unico morfismo, l'elemento $\alpha_X(\operatorname{id}_X)$ di $Y(X)$. Più in generale, per ogni funtore contravariante $F$ dagli schemi su $S$ agli insiemi, le trasformazioni naturali $h_X \to F$ sono gli elementi di $F(X)$. La categoria degli schemi non è piccola, e il lemma non lo richiede.

::: figure fig:fop-yoneda {fig=g13-fop-yoneda width=0.95}
Un morfismo $f : X \to Y$ e il suo effetto sui punti. Per ogni schema di prova $T$ è un'applicazione di insiemi $X(T) \to Y(T)$, e i quadrati con le applicazioni di un morfismo $T' \to T$ commutano. Qui $f$ è $x \mapsto x^2$ sulla retta affine, $T = \operatorname{Spec}\mathbb{Z}/4$ e $T' = \operatorname{Spec}\mathbb{Z}/2$. L'elemento $3$ va in $1$ per tutte e due le strade.
:::

In particolare, due schemi con funtori isomorfi sono isomorfi, e l'isomorfismo tra gli schemi è unico una volta dato l'isomorfismo tra i funtori (@cor:yon-iso).

## Gli anelli bastano

Per dare un morfismo serve un'applicazione $X(T) \to Y(T)$ per ogni schema $T$. Spesso puoi descrivere $X(A)$ per un anello $A$, mentre $X(T)$ è meno chiaro. Il teorema seguente dice che gli anelli bastano. Questo è più forte del lemma di Yoneda, poiché $X$ può non essere lo spettro di un anello. Quindi $\operatorname{id}_X$ non è uno dei punti di prova ammessi.

::: theorem thm:fop-rings (I punti a valori negli anelli determinano un morfismo) {lean="none: the proof is long and is left to a later pass"}
Sia $k$ un anello e siano $X$ e $Y$ schemi su $k$. L'applicazione che manda $f$ nella famiglia delle applicazioni $X(A) \to Y(A)$, $s \mapsto f \circ s$, è una biiezione dai $k$-morfismi $X \to Y$ alle trasformazioni naturali tra i funtori $A \mapsto X(A)$ e $A \mapsto Y(A)$ sulle $k$-algebre.
:::

::: proof
Per un aperto affine $U = \operatorname{Spec} B$ di $X$, sia $i_U \in X(B)$ l'inclusione $U \to X$.

*Costruzione di $f$.* Sia $\alpha$ una trasformazione naturale e poni $f_U = \alpha_B(i_U) : U \to Y$. Sia $V = \operatorname{Spec} B' \subseteq U$ un aperto affine più piccolo. L'omomorfismo $B \to B'$ manda $i_U$ in $i_V$. Quindi $f_V = f_U|_V$, perché $\alpha$ è naturale. Siano ora $U$ e $U'$ due aperti affini qualsiasi. Gli aperti affini $V \subseteq U \cap U'$ ricoprono $U \cap U'$ (@prop:schm-basis) e su ognuno di essi $f_U$ e $f_{U'}$ coincidono con $f_V$. Quindi $f_U = f_{U'}$ su $U \cap U'$. Per la @prop:lrs-glue-morphisms esiste un unico morfismo $f : X \to Y$ tale che $f|_U = f_U$ per ogni $U$. È un $k$-morfismo, poiché gli $f_U$ lo sono.

*Il morfismo $f$ restituisce $\alpha$.* Sia $s \in X(A)$. Le controimmagini degli aperti affini di $X$ ricoprono $\operatorname{Spec} A$. Quindi esistono $a_1, \dots, a_m \in A$ che generano l'ideale unità tali che $s$ manda $D(a_j)$ in un aperto affine $U_j = \operatorname{Spec} B_j$. Sia $t_j : D(a_j) \to U_j$ la restrizione, quindi $s|_{D(a_j)} = i_{U_j} \circ t_j$. Usa che $\alpha$ è naturale per $A \to A_{a_j}$ e poi per l'omomorfismo $B_j \to A_{a_j}$ dato da $t_j$:
$$ \alpha(s)|_{D(a_j)} = \alpha(i_{U_j} \circ t_j) = f_{U_j} \circ t_j = (f \circ s)|_{D(a_j)} . $$ {#eq:fop-local-test}
Quindi $\alpha(s)$ e $f \circ s$ coincidono su un ricoprimento aperto di $\operatorname{Spec} A$, e sono uguali.

*Unicità.* Se $f$ e $g$ danno le stesse applicazioni, allora $f|_U = f \circ i_U = g \circ i_U = g|_U$ per ogni aperto affine $U$, quindi $f = g$.
:::

Le $k$-algebre formano una classe propria, ma una trasformazione naturale è determinata dai suoi valori sugli elementi $i_U$. Quindi queste trasformazioni formano un insieme.

::: example ex:fop-formulas (Le formule sono morfismi)
1. La regola $(a_0, \dots, a_n) \mapsto [a]$ del @lem:schm-vector-map manda un vettore unimodulare in un punto di $\mathbb{P}^n(A)$, ed è compatibile con gli omomorfismi di anelli. Quindi è un morfismo $\mathbb{A}^{n + 1} \setminus \{ 0 \} \to \mathbb{P}^n$. Non servono carte.
2. Una regola che assegna un elemento di $A$ a ogni matrice invertibile su $A$, compatibile con tutti gli omomorfismi $A \to B$, è un morfismo $\operatorname{GL}_n \to \mathbb{A}^1$. Quindi è un elemento di $\mathbb{Z}[x_{ij}, 1/\det]$: un polinomio negli elementi della matrice e in $1/\det$, a coefficienti interi, che funziona per tutti gli anelli.
:::

::: pitfall pit:fop-fields (I campi non bastano)
Gli schemi $\operatorname{Spec} k$ e $\operatorname{Spec} k[\varepsilon]$ su un campo $k$ hanno gli stessi punti in ogni $k$-algebra $K$ che è un campo: un solo punto, poiché $\varepsilon$ deve andare in $0$. Ma gli schemi sono diversi. L'anello $A = k[\varepsilon]$ se ne accorge. Lì il secondo schema ha i punti $\varepsilon \mapsto c\varepsilon$ con $c \in k$. Servono anelli di prova con elementi nilpotenti.
:::

::: check chk:fop-yoneda
1. Quali regole $A \to A$, una per ogni anello $A$, sono compatibili con tutti gli omomorfismi di anelli? Trova due esempi e una regola non compatibile.
2. Quanti sono i punti a valori in $\mathbb{Z}/6$ dello schema $\mathbb{A}^2 \setminus \{ 0 \}$?
3. Sia $X = \operatorname{Spec}\mathbb{Z}[x, y]/(xy)$. Confronta $X(\mathbb{Z}/6)$ con l'unione dei due assi coordinati in $(\mathbb{Z}/6)^2$.
4. Nella dimostrazione del @thm:fop-rings, dove si usa che $Y$ è uno schema, o almeno uno spazio verso cui i morfismi si incollano?
:::
