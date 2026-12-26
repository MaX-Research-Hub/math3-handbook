---
title: Quozienti di spazi vettoriali e di gruppi
source: content/A4-rings/02-quotient-rings/07-rquo-linear.md
source_hash: "bef1bed3"
translator: agent
reviewed_by: ""
---

## Quozienti di spazi vettoriali e di gruppi {#sec:rquo-linear-link link=A2}

Questa sezione collega il capitolo ai quozienti di A2 e A3, e il resto del libro non dipende da essa. A2, Capitolo 2 costruisce lo [[quotient-space|spazio quoziente]] $V/W$ di uno spazio vettoriale rispetto a un sottospazio. A3, Capitolo 3 costruisce il gruppo quoziente $G/N$ di un gruppo rispetto a un sottogruppo normale. Questo capitolo costruisce l'[[quotient-ring|anello quoziente]] $R/I$ di un anello rispetto a un ideale. Tutti e tre sono la stessa costruzione.

In ogni caso le classi sono le classi laterali di un sottogruppo, e la struttura aggiuntiva passa alle classi grazie a una proprietà del sottogruppo. Per i gruppi è la normalità (@prop:hom-quotient-group), per gli spazi vettoriali è la chiusura rispetto agli scalari (@prop:quo-well-defined), e per gli anelli è la proprietà di assorbimento degli ideali (@prop:rquo-well-defined).

I teoremi si corrispondono poi uno a uno. Ogni dimostrazione in questo capitolo applica il teorema per i gruppi a $(R, +)$ e aggiunge una riga sui prodotti, così come ogni dimostrazione in A2 aggiunge una riga sugli scalari.

| A3, Capitolo 3 | A2, Capitolo 2 | Questo capitolo |
| --- | --- | --- |
| @prop:hom-universal | @thm:quo-universal | @prop:rquo-universal |
| @thm:hom-first-isomorphism | @thm:quo-first-isomorphism | @thm:rquo-first-isomorphism |
| @thm:hom-second-isomorphism | @thm:quo-second-isomorphism | @prop:rquo-second-isomorphism |
| @thm:hom-third-isomorphism | @thm:quo-third-isomorphism | @prop:rquo-third-isomorphism |
| @thm:hom-correspondence | @thm:quo-correspondence | @thm:rquo-correspondence |

I sotto-oggetti differiscono in un punto. In uno spazio vettoriale ogni sottospazio è un nucleo. In un gruppo solo i sottogruppi normali sono nuclei. In un anello i nuclei sono gli ideali, e un ideale non è quasi mai un sottoanello: un sottoanello contiene $1$, e un ideale che contiene $1$ è l'intero anello.

## L'anello generato da un operatore

Sia $T$ un operatore lineare su uno spazio vettoriale $V$ di dimensione finita su $F$. La valutazione in $T$, $p \mapsto p(T)$, è un omomorfismo di anelli da $F[x]$ all'anello degli operatori su $V$ (i [[polynomial-of-operator|polinomi in un operatore]] di A2). La sua immagine è l'anello $F[T]$ di tutti i polinomi in $T$. Il suo nucleo è l'insieme dei polinomi che annullano $T$, cioè l'ideale $(m_T)$ dei multipli del polinomio minimo, per il @thm:minp-minimal-polynomial. Quindi il @thm:rquo-first-isomorphism dà
$$ F[T] \cong F[x]/(m_T) . $$
Per la @prop:rquo-irreducible-maximal, l'anello $F[T]$ è un campo esattamente quando $m_T$ è irriducibile.

::: example ex:rquo-rotation (Una rotazione e una proiezione)
Sia $J$ il quarto di giro di $\mathbb{R}^2$. Allora $J^2 = -I$ e $m_J = x^2 + 1$. Quindi $\mathbb{R}[J] = \{aI + bJ\} \cong \mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$, e le matrici $aI + bJ$ si moltiplicano come i numeri complessi.

Sia $P$ una proiezione di $\mathbb{R}^2$ su una retta, quindi $P^2 = P$ e $m_P = x^2 - x = x(x - 1)$. Questo non è irriducibile, e $\mathbb{R}[P] \cong \mathbb{R}[x]/(x(x - 1))$ ha divisori dello zero: $P(P - I) = 0$ con $P \neq 0$ e $P \neq I$. Il Capitolo 7 mostra che questo anello è $\mathbb{R} \times \mathbb{R}$.
:::

::: check chk:rquo-linear
1. Sia $T$ l'operatore su $\mathbb{Q}^2$ definito da $T(x, y) = (y, 2x)$. Trova $m_T$ e stabilisci se $\mathbb{Q}[T]$ è un campo.
2. Sia $T$ una proiezione di $\mathbb{R}^3$ su un piano. $\mathbb{R}[T]$ è un dominio d'integrità?
:::
