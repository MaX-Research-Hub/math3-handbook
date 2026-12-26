---
title: Classi laterali
source: content/A2-advanced-linear-algebra/02-quotients/01-quo-cosets.md
source_hash: "5a5173e4"
translator: agent
reviewed_by: ""
---

In questo capitolo $V$ è uno spazio vettoriale su un campo $F$ e $W$ è un sottospazio di $V$. A1 ha già incontrato gli insiemi $v + W$: le soluzioni di un sistema lineare sono una soluzione più lo spazio nullo (@thm:solution-structure). Questa sezione dà un nome a questi insiemi e dimostra che suddividono $V$ in pezzi disgiunti.

## Classi laterali e la relazione che le sottende

::: definition def:quo-coset (Classe laterale)
Per $v$ in $V$, la **classe laterale** di $W$ per $v$ è l'insieme
$$ v + W = \{v + w : w \in W\} . $$
:::

::: lean def:quo-coset
:::

Per una retta $W$ in $\mathbb{R}^2$ le classi laterali sono le rette parallele a $W$, come nella @fig:quo-opening. Per un piano $W$ in $\mathbb{R}^3$ sono i piani paralleli a $W$ (@fig:quo-cosets-planes). La classe laterale $0 + W$ è $W$ stesso.

::: figure fig:quo-cosets-planes {fig=a2-quo-cosets-planes width=0.75}
Le classi laterali del piano $W$ dato da $z = 0$ in $\mathbb{R}^3$ sono i piani $z = c$. I vettori $v$ e $v'$ terminano sullo stesso piano, quindi $v + W = v' + W$. Il piano superiore è $2v + W$.
:::

Scrivi $u \sim v$ quando $u - v$ appartiene a $W$. Questa è una relazione di equivalenza nel senso di F1 (@def:equivalence-relation). È riflessiva, poiché $v - v = 0$ appartiene a $W$. È simmetrica, poiché $v - u = -(u - v)$. È transitiva, poiché $u - x = (u - v) + (v - x)$. Ciascuno di questi passaggi usa una proprietà di un sottospazio: $W$ contiene 0 ed è chiuso rispetto agli opposti e rispetto alle somme. Le classi laterali sono le classi di questa relazione.

::: proposition prop:quo-coset-equal (Classi laterali uguali)
Per $u$ e $v$ in $V$ le seguenti condizioni sono equivalenti: (1) $u + W = v + W$; (2) $u$ appartiene a $v + W$; (3) $u - v$ appartiene a $W$. Due classi laterali sono uguali oppure disgiunte, e le classi laterali di $W$ ricoprono $V$.
:::

::: proof
Se vale (1), allora $u = u + 0$ appartiene a $u + W = v + W$, che è (2). Se vale (2), allora $u = v + w$ per un certo $w$ in $W$, e $u - v = w$, che è (3). Se vale (3), allora $u + W$ è la classe di $u$ rispetto alla relazione $\sim$, $v + W$ è la classe di $v$, e $u \sim v$; quindi le classi sono uguali (@thm:equivalence-partition). Le classi di una relazione di equivalenza sono uguali o disgiunte, e ogni $v$ appartiene alla propria classe $v + W$.
:::

::: lean prop:quo-coset-equal
:::

Quindi una classe laterale ha molti nomi. Ogni vettore della classe laterale è un [rappresentante]{.idx} di essa, e $v + W = v' + W$ esattamente quando $v - v'$ sta in $W$. Nella @fig:quo-cosets-planes i vettori $v$ e $v'$ differiscono di un vettore del piano $z = 0$, quindi designano lo stesso piano.

::: example ex:quo-solution-set (L'insieme delle soluzioni di un sistema)
Sia $A$ una matrice $m \times n$ su $F$, con spazio nullo $N(A)$, e sia $x_p$ una soluzione di $Ax = b$. Per il @thm:solution-structure l'insieme delle soluzioni è la classe laterale $x_p + N(A)$. Per esempio, su $\mathbb{R}$ le soluzioni di $x + y + z = 3$ formano il piano $(1, 1, 1) + W$, dove $W$ è il piano $x + y + z = 0$. Il rappresentante $(3, 0, 0)$ designa la stessa classe laterale, poiché $(3, 0, 0) - (1, 1, 1) = (2, -1, -1)$ sta in $W$.
:::

Una classe laterale di un sottospazio è chiamata anche [sottospazio affine]{.idx}. A1 ha disegnato gli insiemi delle soluzioni di sistemi come rette e piani che non passano per l'origine; questi sono i sottospazi affini.

::: pitfall pit:quo-coset-not-subspace (Una classe laterale è di rado un sottospazio)
La classe laterale $v + W$ è un sottospazio solo quando coincide con $W$. Un sottospazio contiene 0, e 0 appartiene a $v + W$ esattamente quando $-v$, e quindi $v$, appartiene a $W$. Allora $v + W = W$ per la @prop:quo-coset-equal. Il piano $x + y + z = 3$ non è un sottospazio di $\mathbb{R}^3$, ma è un elemento dello spazio quoziente della sezione successiva.
:::

::: check chk:quo-cosets
1. Sia $W$ il sottospazio generato da $(1, 2)$ in $\mathbb{R}^2$. È vero che $(3, 1) + W = (5, 5) + W$? È vero che $(3, 1) + W = (4, 4) + W$?
2. Descrivi le classi laterali della retta generata da $(0, 0, 1)$ in $\mathbb{R}^3$.
3. Su $\mathbb{F}_2$, quante classi laterali ha un sottospazio di dimensione 2 di $\mathbb{F}_2^4$, e quanti vettori contiene ciascuna?
:::
