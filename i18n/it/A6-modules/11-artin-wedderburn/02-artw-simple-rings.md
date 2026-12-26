---
title: Anelli semplici
source: content/A6-modules/11-artin-wedderburn/02-artw-simple-rings.md
source_hash: "a0d360fc"
translator: agent
reviewed_by: ""
---

## Gli ideali bilateri di un anello di matrici

In $M_2(\mathbb{Z})$ le matrici a elementi pari formano un ideale bilatero $M_2(2\mathbb{Z})$. Quindi $M_2(\mathbb{Z})$ non è semplice. Gli ideali $M_2(n\mathbb{Z})$ sono tutti gli ideali bilateri di $M_2(\mathbb{Z})$, per la @prop:artw-matrix-ideals. La dimostrazione del @thm:artw-matrix-simple non si applica qui, poiché $a_{kl}$ non è invertibile su $\mathbb{Z}$.

::: proposition prop:artw-matrix-ideals (Ideali bilateri di un anello di matrici)
Sia $R$ un anello e $n \geq 1$. Gli ideali bilateri di $M_n(R)$ sono gli insiemi $M_n(I)$, dove $I$ è un ideale bilatero di $R$, e ideali $I$ distinti danno ideali distinti. In particolare $M_n(R)$ è semplice esattamente quando $R$ è semplice.
:::

::: proof
Per un ideale bilatero $I$ di $R$, l'insieme $M_n(I)$ è chiuso rispetto all'addizione, e gli elementi di $BA$ e $AB$ sono somme di prodotti con un fattore in $I$. Quindi $M_n(I)$ è un ideale bilatero. Determina $I$, che è l'insieme dei suoi elementi in posizione $(1, 1)$.

Sia $J$ un ideale bilatero di $M_n(R)$ e sia $I = \{ a \in R : a E_{11} \in J \}$. Allora $I$ è un ideale bilatero, poiché $(rE_{11})(aE_{11})(sE_{11}) = ras E_{11}$. Per $A \in J$,
$$ E_{1k} \, A \, E_{l1} = a_{kl} E_{11} \in J , $$
quindi ogni elemento di $A$ appartiene a $I$, e $J \subseteq M_n(I)$. Viceversa, per $A \in M_n(I)$ ogni termine di $A = \sum_{k,l} E_{k1}(a_{kl} E_{11}) E_{1l}$ appartiene a $J$, quindi $M_n(I) \subseteq J$.
:::

::: lean prop:artw-matrix-ideals
:::

Quindi gli ideali bilateri di $M_2(\mathbb{Z})$ sono gli $M_2(n\mathbb{Z})$ con $n \geq 0$, e sono ordinati come gli ideali di $\mathbb{Z}$ (@fig:artw-two-sided). Gli ideali sinistri sono molti di più. Le matrici le cui righe appartengono a $\mathbb{Z} \cdot (1, 2)$ formano un ideale sinistro, per il ragionamento della @prop:artw-left-ideals, e non è della forma $M_2(I)$.

::: figure fig:artw-two-sided {fig=a6-artw-two-sided width=0.9}
Gli ideali di $\mathbb{Z}$ che contengono $12\mathbb{Z}$ e gli ideali bilateri di $M_2(\mathbb{Z})$ che contengono $M_2(12\mathbb{Z})$. Una linea unisce ogni ideale ai più grandi ideali contenuti in esso. L'applicazione $I \mapsto M_2(I)$ della @prop:artw-matrix-ideals mette in corrispondenza i due diagrammi.
:::

## L'algebra di Weyl

Un anello semplice non è necessariamente artiniano. Sia $k$ un campo di caratteristica $0$ e sia $A_1 = A_1(k)$ l'algebra di Weyl della @def:lmod-weyl-algebra, generata da $X$ e $\partial$ con $\partial X - X \partial = 1$ (@eq:lmod-weyl). Sulla base $x^m$ di $k[x]$, l'operatore $X$ sale di un passo e $\partial$ scende di un passo moltiplicando per il fattore $m$ (@fig:artw-weyl).

::: figure fig:artw-weyl {fig=a6-artw-weyl width=0.9}
L'azione di $X$ e $\partial$ su $1, x, \dots, x^4$. Ogni freccia verso destra è la moltiplicazione per $x$. Ogni freccia verso sinistra è la derivata, che manda $x^m$ in $m x^{m-1}$; la sua etichetta è $m$. In caratteristica $0$ nessuna etichetta è $0$, quindi $\partial^m x^m = m!$ è una costante non nulla.
:::

Ogni elemento di $A_1$ ha un'unica forma $P = \sum_{i=0}^{m} f_i(x) \partial^i$. Se una somma di questo tipo è $0$ come operatore, prendiamo il più piccolo $i$ con $f_i \neq 0$ e applichiamo la somma a $x^i$. Il risultato è $i! \, f_i(x) = 0$, una contraddizione. Se $f_m \neq 0$, chiamiamo $m$ l'ordine di $P$. Per induzione su $i$, la relazione dell'@eq:lmod-weyl dà
$$ \partial^i X - X \partial^i = i \, \partial^{i-1} . $$ {#eq:artw-weyl-commutator}

::: proposition prop:artw-weyl-simple (L'algebra di Weyl è semplice e non artiniana) {lean="none: the proof needs the Weyl algebra as a ring of operators on polynomials and a long commutator argument, which are not in Lean yet"}
Sia $k$ un campo di caratteristica $0$. Allora $A_1(k)$ è un anello semplice, e non è né artiniano a sinistra né un anello di matrici su un anello a divisione.
:::

::: proof
Sia $J \neq 0$ un ideale bilatero e sia $P = \sum_{i \leq m} f_i \partial^i \in J$ non nullo di ordine minimo $m$. I polinomi $f_i$ commutano con $X$, quindi per l'@eq:artw-weyl-commutator
$$ PX - XP = \sum_{i=1}^{m} i \, f_i \, \partial^{i-1} \in J . $$
Se $m \geq 1$, questo elemento ha ordine $m - 1$, poiché $m f_m \neq 0$ in caratteristica $0$. Questo contraddice la scelta di $m$. Quindi $m = 0$ e $P = f(x)$ è un polinomio non nullo. Ora $\partial f - f \partial = f'$ come operatori, poiché $(fg)' - fg' = f'g$. Prendiamo questo commutatore $\deg f$ volte. Il risultato è una costante non nulla in $J$, quindi $J = A_1$.

La catena $A_1 \partial \supseteq A_1 \partial^2 \supseteq \cdots$ di ideali sinistri è strettamente decrescente. Se $\partial^m = Q \partial^{m+1}$, applichiamo entrambi i membri a $x^m$: il membro di sinistra dà $m!$ e quello di destra dà $0$. Quindi $A_1$ non è artiniano a sinistra, e non è un anello di matrici su un anello a divisione, per il @thm:artw-matrix-simple.
:::

In caratteristica $p$ la dimostrazione si interrompe all'etichetta $p$ della @fig:artw-weyl, e l'@exr:artw-weyl-char-p mostra che cosa va storto.

## Anelli semplici con un ideale sinistro minimale

Un anello semplice che ha un ideale sinistro minimale è fatto di copie di esso. Questo è il primo passo della sezione successiva.

::: lemma lem:artw-minimal-semisimple (Un anello semplice con un ideale sinistro minimale)
Sia $R$ un anello semplice con un ideale sinistro minimale $L$. Allora $R$ è un anello semisemplice, ${}_R R \cong L^n$ per un certo $n \geq 1$, e ogni $R$-modulo sinistro semplice è isomorfo a $L$.
:::

::: proof
Per $r \in R$ l'applicazione $L \to R$, $x \mapsto xr$, è un'applicazione di moduli sinistri con immagine $Lr$. Il suo nucleo è $0$ oppure $L$, poiché $L$ è semplice. Quindi $Lr$ è $0$ oppure è isomorfo a $L$. La somma $\sum_{r \in R} Lr$ è un ideale sinistro, ed è chiusa rispetto alla moltiplicazione a destra, poiché $(Lr)s = L(rs)$. Quindi è un ideale bilatero. Contiene $L = L \cdot 1 \neq 0$, quindi è $R$. Così ${}_R R$ è una somma di sottomoduli semplici, ciascuno isomorfo a $L$, e $R$ è semisemplice. Per il @thm:ssm-equivalent e il @cor:ssm-ring-finite, $R$ è una somma diretta finita di alcuni degli $Lr$, quindi $R \cong L^n$. L'ultimo enunciato è il @cor:ssm-ring-finite.
:::

::: lean lem:artw-minimal-semisimple
:::

::: check chk:artw-simple-rings
1. Trova l'ideale bilatero di $M_2(\mathbb{Z})$ generato da $\begin{bmatrix} 6 & 0 \\ 0 & 9 \end{bmatrix}$.
2. $M_3(\mathbb{H})$ è un anello semplice? E $M_2(\mathbb{Z}/4)$?
3. Dove nella dimostrazione che $A_1(k)$ è semplice si usa $\operatorname{char} k = 0$?
:::
