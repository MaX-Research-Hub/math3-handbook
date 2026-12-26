---
title: Torsione e annullatori
source: content/A4-rings/08-modules/07-modh-torsion.md
source_hash: "5637bf4a"
translator: agent
reviewed_by: ""
---

## Annullatori

In uno spazio vettoriale, $cv = 0$ con $c \neq 0$ impone $v = 0$. In un modulo questo non vale: $3 \cdot 2 = 0$ in $\mathbb{Z}/6$. Gli scalari che annullano un elemento formano un ideale.

Per un elemento $m$ di un $R$-modulo $M$, il suo *annullatore* è
$$ \operatorname{Ann}(m) = \{ r \in R : rm = 0 \} , $$
e l'annullatore di $M$ è $\operatorname{Ann}(M) = \{ r \in R : rm = 0 \text{ per ogni } m \in M \}$. Entrambi sono ideali di $R$: se $rm = sm = 0$, allora $(ar + s)m = a(rm) + sm = 0$ per ogni $a \in R$. Non va confuso con l'annullatore di un sottospazio nello spazio duale di A2, Capitolo 3, che è un insieme di forme lineari.

::: proposition prop:modh-cyclic (Moduli ciclici)
Sia $m$ un elemento di un $R$-modulo. Allora $Rm \cong R / \operatorname{Ann}(m)$. Quindi un modulo ciclico è isomorfo a $R/I$ per un ideale $I$, e $I$ è il suo annullatore.
:::

::: proof
L'applicazione $\varphi: R \to Rm$, $\varphi(r) = rm$, è un omomorfismo suriettivo, e il suo nucleo è $\operatorname{Ann}(m)$. Applichiamo il primo teorema di isomorfismo. L'annullatore del modulo $R/I$ è $I$, poiché $r(a + I) = I$ per ogni $a$ esattamente quando $r \cdot 1 \in I$.
:::

::: lean prop:modh-cyclic
:::

Per $R = \mathbb{Z}$ questo è l'enunciato di A3 secondo cui un gruppo ciclico è $\mathbb{Z}/n$ oppure $\mathbb{Z}$. Per un operatore $T$ e un vettore $v$, afferma che il sottospazio ciclico generato da $v, Tv, T^2 v, \dots$ è isomorfo a $F[x]/(p)$, dove $p$ è il polinomio monico di minimo grado tale che $p(T)v = 0$.

## Torsione

D'ora in poi in questa sezione $R$ è un dominio d'integrità.

::: definition def:modh-torsion (Torsione)
Sia $R$ un dominio d'integrità e $M$ un $R$-modulo. Un elemento $m \in M$ è un **elemento di torsione di un modulo** quando $rm = 0$ per un certo $r \neq 0$ in $R$, cioè quando $\operatorname{Ann}(m) \neq 0$. L'insieme degli elementi di torsione di $M$ si scrive $M_{\mathrm{tors}}$. Il modulo $M$ è un **modulo di torsione** quando $M_{\mathrm{tors}} = M$, ed è *privo di torsione* quando $M_{\mathrm{tors}} = 0$.
:::

::: lean def:modh-torsion
:::

Per $R = \mathbb{Z}$ questi sono gli elementi di torsione e il sottogruppo di torsione di un gruppo abeliano (A3, @def:fab-torsion).

::: proposition prop:modh-torsion-submodule (Il sottomodulo di torsione)
Sia $R$ un dominio d'integrità e $M$ un $R$-modulo. Allora $M_{\mathrm{tors}}$ è un sottomodulo di $M$, e $M / M_{\mathrm{tors}}$ è privo di torsione.
:::

::: proof
L'elemento $0$ è di torsione, poiché $1 \cdot 0 = 0$. Siano $m, n$ di torsione, con $am = 0$ e $bn = 0$ per $a, b \in R$ non nulli. Allora $ab \neq 0$, poiché $R$ è un dominio d'integrità, e per ogni $r \in R$,
$$ ab(rm + n) = rb(am) + a(bn) = 0 . $$
Quindi $rm + n$ è di torsione, e $M_{\mathrm{tors}}$ supera il criterio di sottomodulo.

Sia $m + M_{\mathrm{tors}}$ un elemento di torsione del quoziente, con $r(m + M_{\mathrm{tors}}) = 0$ e $r \neq 0$. Allora $rm$ è di torsione: $s(rm) = 0$ per un certo $s \neq 0$. Quindi $(sr)m = 0$ con $sr \neq 0$, e $m$ è di torsione. Quindi $m + M_{\mathrm{tors}}$ è $0$ nel quoziente.
:::

::: lean prop:modh-torsion-submodule
:::

::: pitfall pit:modh-torsion-domain (Torsione su un anello con divisori dello zero)
La dimostrazione richiede $ab \neq 0$. Su $R = \mathbb{Z}/6$, prendiamo $M = R$. Gli elementi $2$ e $3$ sono di torsione, poiché $3 \cdot 2 = 0$ e $2 \cdot 3 = 0$. La loro somma $5$ non lo è: è un elemento invertibile, e $r \cdot 5 = 0$ impone $r = 0$. Quindi gli elementi di torsione di $M$ non formano un sottomodulo.
:::

::: example ex:modh-torsion (Sottomoduli di torsione)
1. In $\mathbb{Z} \oplus \mathbb{Z}/4$, l'elemento $(a, b)$ è di torsione esattamente quando $a = 0$. Quindi il sottomodulo di torsione è $0 \oplus \mathbb{Z}/4$, e il quoziente è $\mathbb{Z}$.
2. Ogni elemento di $\mathbb{Q}/\mathbb{Z}$ è di torsione: $b \cdot (a/b + \mathbb{Z}) = 0$. Quindi $\mathbb{Q}/\mathbb{Z}$ è un $\mathbb{Z}$-modulo di torsione, benché sia infinito.
3. Sia $V$ uno spazio vettoriale di dimensione $n$ su $F$ e $T$ un operatore su $V$. Ogni $v$ è di torsione in $V_T$: gli $n + 1$ vettori $v, Tv, \dots, T^n v$ sono linearmente dipendenti, il che fornisce un $f$ non nullo di grado al più $n$ con $f \cdot v = 0$. Quindi $V_T$ è un $F[x]$-modulo di torsione. Il suo annullatore è l'ideale generato dal polinomio minimo di $T$.
4. Un modulo libero su un dominio d'integrità è privo di torsione. Se $r \sum_i r_i e_i = \sum_i (r r_i) e_i = 0$ con $r \neq 0$, allora tutti gli $r r_i$ sono $0$, quindi tutti gli $r_i$ sono $0$.
:::

Il viceversa del punto 4 non vale: $\mathbb{Q}$ è un $\mathbb{Z}$-modulo privo di torsione che non è libero (@prop:modh-q-not-free). Il Capitolo 9 mostra che vale per i moduli finitamente generati su un dominio a ideali principali. Lì ogni modulo finitamente generato è la somma diretta del suo sottomodulo di torsione e di un modulo libero. Il punto 1 dell'esempio è un caso particolare.

::: check chk:modh-torsion
1. Trova il sottomodulo di torsione di $\mathbb{Z}/6 \oplus \mathbb{Z}^2$, come $\mathbb{Z}$-modulo.
2. Trova $\operatorname{Ann}(\mathbb{Z}/4 \oplus \mathbb{Z}/6)$, come ideale di $\mathbb{Z}$.
3. Sia $T(a, b) = (b, 0)$ su $\mathbb{R}^2$. Trova $\operatorname{Ann}((1, 0))$ e $\operatorname{Ann}((0, 1))$ in $\mathbb{R}[x]$.
:::
