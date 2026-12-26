---
title: I moduli di Verma di sl2
source: content/A9-lie-algebras/11-highest-weight-modules/05-hwm-sl2.md
source_hash: "586bba71"
translator: agent
reviewed_by: ""
---

Per $\mathfrak{g} = \mathfrak{sl}_2$ si ha $H = \mathbb{C}h$, e un peso $\lambda$ è determinato dal numero $\lambda(h)$. In questa sezione scriviamo $\lambda$ per questo numero. La radice positiva è $\alpha = 2$, e $\mathfrak{n}^+ = \mathbb{C}e$, $\mathfrak{n}^- = \mathbb{C}f$. C'è una sola radice positiva, quindi $p(i\alpha) = 1$ per ogni intero $i \geq 0$. I pesi di $M(\lambda)$ sono $\lambda, \lambda - 2, \lambda - 4, \dots$, tutti con molteplicità $1$.

## Tutti i sottomoduli

::: proposition prop:hwm-sl2-verma (Moduli di Verma di $\mathfrak{sl}_2$) {lean="none: Mathlib has no Verma modules"}
Sia $\lambda \in \mathbb{C}$. Poniamo $v_i = f^iv_\lambda/i!$ per $i \geq 0$ e $v_{-1} = 0$.

1. I vettori $v_0, v_1, v_2, \dots$ formano una base di $M(\lambda)$, e
$$ hv_i = (\lambda - 2i)v_i, \qquad fv_i = (i + 1)v_{i+1}, \qquad ev_i = (\lambda - i + 1)v_{i-1} . $$ {#eq:hwm-sl2-action}
2. Se $\lambda$ non è un intero $\geq 0$, allora $M(\lambda)$ è irriducibile e $L(\lambda) = M(\lambda)$.
3. Sia $\lambda = m$ un intero $\geq 0$. Il sottospazio $N$ generato da $v_{m+1}, v_{m+2}, \dots$ è un sottomodulo isomorfo a $M(-m - 2)$. Il quoziente $M(m)/N = L(m)$ è isomorfo a $V(m)$. I sottomoduli di $M(m)$ sono $0$, $N$ e $M(m)$.
:::

::: proof
1. Per la @prop:hwm-verma-free i vettori $f^iv_\lambda$ formano una base, e lo sono anche i $v_i$. Il vettore $v_0 = v_\lambda$ è un vettore primitivo di peso $\lambda$. Quindi le formule sono quelle dell'@eq:sltw-action del @thm:sltw-classification.

2. Per il punto 1, $M(\lambda)$ è il modulo della @prop:sltw-infinite, ed è irriducibile per questi $\lambda$.

3. Nella formula per $ev_i$ il fattore $m - i + 1$ è $0$ esattamente per $i = m + 1$. Quindi $ev_{m+1} = 0$, e $v_{m+1}$ ha peso $m - 2(m + 1) = -m - 2$. Per la @prop:hwm-verma-universal esiste un omomorfismo
$$ \varphi : M(-m - 2) \to M(m), \qquad v_{-m-2} \mapsto v_{m+1} . $$
Esso manda $f^iv_{-m-2}$ in $f^iv_{m+1}$, che è un multiplo non nullo di $v_{m+1+i}$. Quindi $\varphi$ manda una base in multipli non nulli di vettori della base distinti. È iniettiva e la sua immagine è $N$.

Il quoziente $M(m)/N$ ha dimensione $m + 1$. Una sua base è l'insieme delle classi di $v_0, \dots, v_m$, e la classe di $v_0$ è un vettore primitivo di peso $m$. Per il @thm:sltw-classification il quoziente è irriducibile ed è isomorfo a $V(m)$. Quindi $N$ è un sottomodulo massimale e, per il @thm:hwm-structure, contiene ogni sottomodulo $W \neq M(m)$. Il numero $-m - 2$ è negativo, quindi $N \cong M(-m - 2)$ è irriducibile per il punto 2. Dunque $W$ è $0$ oppure $N$.
:::

Il sottomodulo $N$ è generato da $v_{m+1}$, che è un vettore di peso massimo di $M(m)$ che non lo genera. La @fig:hwm-verma-sl2 mostra il caso $m = 3$.

::: figure fig:hwm-verma-sl2 {fig=a9-hwm-verma-sl2 width=0.95}
Il modulo di Verma $M(3)$ di $\mathfrak{sl}_2$, con i pesi sotto i vettori della base. L'operatore $e$ manda $v_4$ in $0$, quindi nessuna freccia conduce dalla parte colorata verso sinistra. La parte colorata è il sottomodulo $M(-3 - 2) = M(-5)$ e il quoziente è $V(3)$.
:::

::: example ex:hwm-sl2-zero (Il peso 0)
Il modulo $M(0)$ ha il sottomodulo $N \cong M(-2)$, e $M(0)/N$ è il modulo banale $V(0)$. Questo è il modulo dell'@ex:ssla-infinite. Il sottomodulo $N$ non ha un complemento, perché la proposizione elenca tutti i sottomoduli. Quindi il teorema di Weyl non vale per $M(0)$.
:::

## Pesi con uno scalare comune

L'operatore $c = ef + fe + \tfrac12h^2$ commuta con l'azione (la @prop:sltw-c-scalar ne dà il valore su $V(m)$). Su $M(\lambda)$ esso manda $v_0$ in $(h + 2fe + \tfrac12h^2)v_0 = \tfrac12\lambda(\lambda + 2)v_0$. Quindi agisce come questo numero su tutto $M(\lambda)$. I numeri $\tfrac12\lambda(\lambda + 2)$ e $\tfrac12\mu(\mu + 2)$ coincidono esattamente quando $(\lambda - \mu)(\lambda + \mu + 2) = 0$. Quindi un omomorfismo non nullo $M(\mu) \to M(\lambda)$ può esistere solo per $\mu = \lambda$ oppure $\mu = -\lambda - 2$. L'applicazione $\lambda \mapsto -\lambda - 2$ è la riflessione della retta nel punto $-1$.

## Una radice semplice di un'algebra più grande

Il passaggio da $v_0$ a $v_{m+1}$ funziona anche dentro un modulo di Verma di $\mathfrak{g}$.

::: lemma lem:hwm-simple-step (Vettori di peso massimo da una radice semplice) {lean="none: needs Verma modules and the triangular decomposition, which Mathlib does not have"}
Sia $V$ un $\mathfrak{g}$-modulo con un vettore di peso massimo $v$ di peso $\lambda$. Sia $\alpha$ una radice semplice con la terna $e_\alpha, h_\alpha, f_\alpha$ dell'@eq:rtsp-triple. Supponiamo che $m = \lambda(h_\alpha)$ sia un intero $\geq 0$. Allora $f_\alpha^{m+1}v$ è $0$ oppure un vettore di peso massimo di peso $\lambda - (m + 1)\alpha$. In $M(\lambda)$ il vettore $f_\alpha^{m+1}v_\lambda$ non è $0$.
:::

::: proof
Sia $w = f_\alpha^{m+1}v$. Ha peso $\lambda - (m + 1)\alpha$. Per l'@eq:sltw-commutation, $e_\alpha w = (m + 1)f_\alpha^m(h_\alpha - m)v + f_\alpha^{m+1}e_\alpha v = 0$.

Sia $\beta \neq \alpha$ un'altra radice positiva e sia $x \in L_\beta$. Poiché $\beta$ non è un multiplo di $\alpha$ (per il @thm:rtsp-dim-one), essa ha coefficiente positivo in una radice semplice diversa da $\alpha$. Il vettore $xw$ sta nel modulo $U(\mathfrak{g})v$ e ha peso $\mu = \lambda - (m + 1)\alpha + \beta$. Questo peso non è $\leq \lambda$, perché il coefficiente di $\lambda - \mu$ in quella radice semplice è negativo. Per il @thm:hwm-structure, $xw = 0$. Quindi $\mathfrak{n}^+w = 0$.

In $M(\lambda)$ scegliamo $f_\alpha$ come uno dei $y_j$. Allora $f_\alpha^{m+1}v_\lambda$ è un vettore della base della @prop:hwm-verma-free.
:::

Quindi se $\lambda(h_\alpha)$ è un intero $\geq 0$ per una radice semplice $\alpha$, allora $M(\lambda)$ non è irriducibile.

::: check chk:hwm-sl2
1. Per quali $\lambda$ il modulo $M(\lambda)$ è un sottomodulo di un modulo di Verma più grande di $\mathfrak{sl}_2$?
2. Trova la dimensione del nucleo di $e$ su $M(\lambda)$ per ogni $\lambda$.
3. Siano $\mathfrak{g} = \mathfrak{sl}_3$ e $\lambda = 2\varepsilon_1$. Trova i due vettori di peso massimo di $M(\lambda)$ che il @lem:hwm-simple-step fornisce, e i loro pesi.
:::
