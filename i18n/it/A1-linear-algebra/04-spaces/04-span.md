---
title: Sottospazio generato
source: content/A1-linear-algebra/04-spaces/04-span.md
source_hash: "a3ffe5ec"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha definito il sottospazio generato da vettori in $\mathbb{R}^n$ come l'insieme delle loro combinazioni lineari (@def:span), e ha mostrato che è chiuso rispetto a somme e multipli (@prop:span-closed). Una combinazione lineare richiede solo somme e multipli, quindi la stessa definizione funziona in qualsiasi spazio vettoriale.

::: definition def:span-subspace (Sottospazio generato in uno spazio vettoriale)
Siano $\mathbf{w}_1, \dots, \mathbf{w}_k$ vettori di uno spazio vettoriale $V$. Una combinazione lineare di essi è un vettore $c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k$ con numeri reali $c_1, \dots, c_k$. Il sottospazio generato da essi è l'insieme di tutte le loro combinazioni lineari:
$$ \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k) = \{\, c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k : c_1, \dots, c_k \in \mathbb{R} \,\}. $$
Il sottospazio generato dalla lista vuota, con $k = 0$, è $\{\mathbf{0}\}$.
:::

La convenzione per la lista vuota è coerente con il resto: una somma senza termini è $\mathbf{0}$. Se $\operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k) = S$, diciamo che i vettori generano $S$, oppure che $S$ è generato da essi.

::: theorem thm:span-smallest (Il sottospazio generato è il più piccolo sottospazio)
Siano $\mathbf{w}_1, \dots, \mathbf{w}_k$ vettori di uno spazio vettoriale $V$. Allora $\operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k)$ è un sottospazio di $V$ che contiene ogni $\mathbf{w}_i$. Ogni sottospazio di $V$ che contiene ogni $\mathbf{w}_i$ contiene l'intero sottospazio generato.
:::

::: proof
Indichiamo con $W$ il sottospazio generato. Contiene $\mathbf{0} = 0\mathbf{w}_1 + \dots + 0\mathbf{w}_k$, e contiene $\mathbf{w}_i$, la combinazione con $c_i = 1$ e tutti gli altri $c_j = 0$. La somma di due combinazioni è una combinazione,
$$ (c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k) + (d_1\mathbf{w}_1 + \dots + d_k\mathbf{w}_k) = (c_1 + d_1)\mathbf{w}_1 + \dots + (c_k + d_k)\mathbf{w}_k , $$
per le regole 1, 2 e 8, e $a(c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k) = (ac_1)\mathbf{w}_1 + \dots + (ac_k)\mathbf{w}_k$ per le regole 6 e 7. Quindi $W$ è un sottospazio per il @thm:subspace-test. Se un sottospazio $S$ contiene ogni $\mathbf{w}_i$, allora contiene ogni combinazione lineare di essi, come mostrato nella @sec:subspaces, quindi $W \subseteq S$.
:::

Quindi il sottospazio generato da una lista è il più piccolo sottospazio che contiene la lista: è un sottospazio, ed è contenuto in ogni sottospazio che contiene la lista. Per descrivere un sottospazio spesso basta indicare alcuni vettori che lo generano.

Una lista può contenere più vettori di quanti ne servano per il sottospazio che genera. Se $\mathbf{w}$ è una combinazione lineare di $\mathbf{w}_1, \dots, \mathbf{w}_k$, allora
$$ \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k, \mathbf{w}) = \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k). $$ {#eq:span-extra}
Il sottospazio generato a destra è contenuto in quello a sinistra, poiché si può dare a $\mathbf{w}$ peso 0. Per l'altro verso, il sottospazio generato a destra è un sottospazio che contiene ogni $\mathbf{w}_i$ e anche $\mathbf{w}$, quindi per il @thm:span-smallest contiene quello a sinistra. La @fig:span-smallest mostra il caso di due vettori in $\mathbb{R}^3$ e la loro somma.

::: figure fig:span-smallest {fig=a1-span-smallest width=0.75}
Il sottospazio generato da $\mathbf{v}_1$ e $\mathbf{v}_2$ in $\mathbb{R}^3$ è il piano per l'origine che li contiene entrambi. La somma $\mathbf{w} = \mathbf{v}_1 + \mathbf{v}_2$ sta nel piano, quindi aggiungere $\mathbf{w}$ alla lista non rende più grande il sottospazio generato.
:::

Il Capitolo 5 elimina i vettori in eccesso da una lista in modo sistematico, e l'@eq:span-extra è il motivo per cui può farlo.

## Sottospazi generati da polinomi

::: example ex:span-p2 (Due liste che generano i polinomi di secondo grado)
I polinomi $1$, $x$ e $x^2$ generano $\mathcal{P}_2$, poiché ogni $p$ in $\mathcal{P}_2$ è $a_0 \cdot 1 + a_1 x + a_2 x^2$. Anche i polinomi $1$, $1 + x$ e $1 + x + x^2$ generano $\mathcal{P}_2$. Infatti, $x^2 = (1 + x + x^2) - (1 + x)$ e $x = (1 + x) - 1$ appartengono al sottospazio da essi generato, e anche $1$. Il sottospazio generato è un sottospazio che contiene $1$, $x$ e $x^2$, quindi per il @thm:span-smallest contiene tutto $\mathcal{P}_2$. Per esempio,
$$ 3 - 2x + 5x^2 = 5(1 + x + x^2) - 7(1 + x) + 5 \cdot 1 . $$
:::

Per stabilire se un polinomio appartiene a un sottospazio generato, si confrontano i coefficienti. Questo trasforma la domanda in un sistema lineare, che l'eliminazione risolve.

::: example ex:span-not (Un polinomio fuori da un sottospazio generato)
$1 + x^2$ appartiene al sottospazio generato da $1 + x$ e $x + x^2$? Una combinazione lineare è
$$ a(1 + x) + b(x + x^2) = a + (a + b)x + bx^2 . $$
È uguale a $1 + x^2$ quando $a = 1$, $a + b = 0$ e $b = 1$. La prima e la terza equazione danno $a + b = 2$, mentre la seconda richiede $0$. Il sistema non ha soluzioni, quindi $1 + x^2$ non appartiene al sottospazio generato. Il sottospazio generato è il piano di $\mathcal{P}_2$ dei polinomi $a_0 + a_1x + a_2x^2$ con $a_1 = a_0 + a_2$.
:::

Nessuna lista finita genera tutto $\mathcal{P}$. Siano $p_1, \dots, p_k$ polinomi e sia $n$ il massimo dei loro gradi. Ogni combinazione lineare di essi ha grado al massimo $n$, quindi $x^{n+1}$ non appartiene al sottospazio da essi generato. Invece $\mathcal{P}_n$ è generato dagli $n + 1$ polinomi $1, x, \dots, x^n$, e $\mathbb{R}^n$ dagli $n$ vettori $\mathbf{e}_1, \dots, \mathbf{e}_n$. Il Capitolo 5 classifica gli spazi vettoriali secondo questa differenza.

La libreria Lean di questo libro definisce il sottospazio generato da una lista finita `w` come l'insieme delle combinazioni `∑ i, c i • w i`, come nel testo. Dimostra che questo insieme è il `Submodule.span` di Mathlib dei vettori, e dimostra il @thm:span-smallest in entrambe le parti.

::: lean thm:span-smallest
:::

::: check chk:span
1. $(1, 2, 3)$ appartiene al sottospazio generato da $(1, 0, 1)$ e $(0, 1, 1)$ in $\mathbb{R}^3$?
2. $1 + x$ e $1 - x$ generano $\mathcal{P}_1$? Scrivi $x$ come combinazione di essi.
3. Quale sottospazio di $\mathbb{R}^{2 \times 2}$ generano le matrici $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$, $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ e $\begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$?
:::
