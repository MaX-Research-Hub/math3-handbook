---
title: Il lemma di Fatou
source: content/N6-measure/06-convergence-theorems/03-mct-fatou.md
source_hash: "d8abd9f4"
translator: agent
reviewed_by: ""
---

Quando una successione non converge, possiamo comunque confrontare l'integrale del suo limite inferiore con i suoi integrali. La @fig:mct-fatou mostra una successione che salta tra due quadrati: $f_n = \mathbf{1}_{[0, 1]}$ per $n$ dispari e $f_n = \mathbf{1}_{[1, 2]}$ per $n$ pari.

::: figure fig:mct-fatou {fig=n6-mct-fatou width=0.85}
Le funzioni $f_n$ si alternano tra $\mathbf{1}_{[0, 1]}$ (quadrato a sinistra) e $\mathbf{1}_{[1, 2]}$ (quadrato a destra). Ognuna ha integrale $1$. Il loro limite inferiore $\liminf_n f_n$ vale $1$ solo nel punto $1$ (il punto), dove i quadrati si incontrano, e $0$ altrove, quindi il suo integrale è $0$.
:::

Ogni $\int f_n = 1$. In un punto $x \ne 1$ la successione $f_n(x)$ assume il valore $0$ infinite volte, quindi $\liminf_n f_n(x) = 0$, e $\int \liminf_n f_n = 0 < 1 = \liminf_n \int f_n$.

## Il lemma

::: theorem thm:mct-fatou (Lemma di Fatou)
Siano $f_1, f_2, \dots$ funzioni misurabili $X \to [0, \infty]$. Allora
$$ \int \liminf_{n \to \infty} f_n \, d\mu \le \liminf_{n \to \infty} \int f_n \, d\mu . $$ {#eq:mct-fatou}
:::

Questa disuguaglianza è il **lemma di Fatou**. Non richiede alcuna convergenza: il limite inferiore esiste per ogni successione.

::: proof
Poni $g_k = \inf_{n \ge k} f_n$. Queste sono misurabili per il @thm:mfn-limits, e crescono verso $\liminf_n f_n$. Per ogni $n \ge k$ si ha $g_k \le f_n$, quindi $\int g_k \le \int f_n$, e dunque $\int g_k \le \inf_{n \ge k} \int f_n$. Per il @thm:mct-monotone,
$$ \int \liminf_n f_n = \lim_k \int g_k \le \lim_k \inf_{n \ge k} \int f_n = \liminf_n \int f_n . $$
:::

A parole: nel limite la massa può perdersi ma non guadagnarsi. Le tre successioni della @sec:mct-escape danno una disuguaglianza stretta, $0 < 1$, e così la successione della @fig:mct-fatou, che nemmeno converge.

## Due usi

Il lemma viene spesso usato in questa forma.

::: corollary cor:mct-fatou-bound
Siano $f_n \ge 0$ e $f$ misurabili, con $f_n \to f$ quasi ovunque e $\int f_n \le C$ per ogni $n$. Allora $\int f \le C$.
:::

::: proof
Quasi ovunque $f = \liminf_n f_n$, quindi $\int f = \int \liminf_n f_n \le \liminf_n \int f_n \le C$ per la @prop:lint-zero-ae e il @thm:mct-fatou.
:::

Per esempio, un limite quasi ovunque di densità di probabilità $f_n$ su $\mathbb{R}$ soddisfa $\int f \le 1$. Può essere minore: le densità $\frac1n \mathbf{1}_{[0, n]}$ tendono a $0$.

La disuguaglianza non può essere invertita, e la condizione $f_n \ge 0$ non può essere eliminata. Per $f_n = -t_n = -n \mathbf{1}_{(0, 1/n)}$ si ha $\liminf_n f_n = 0$ ma $\int f_n = -1$, quindi $\int \liminf_n f_n = 0 > -1$. E proprio per i picchi $t_n$, $\int \limsup_n t_n = 0 < 1 = \limsup_n \int t_n$. Nemmeno il $\limsup$ recupera la massa persa.

::: check chk:mct-fatou
1. Siano $f_n = \mathbf{1}_{[0, 1]}$ per $n$ pari e $f_n = 2 \cdot \mathbf{1}_{[0, 1/2]}$ per $n$ dispari. Calcola entrambi i membri dell'@eq:mct-fatou.
2. Nella dimostrazione, perché $g_k$ è misurabile anche quando $f_n$ non converge?
3. Dai una successione $f_n \ge 0$ che tende a $0$ in ogni punto e tale che $\int f_n = n$.
:::
