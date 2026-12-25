---
title: Il lemma del limite
source: content/F5-computability/10-arithmetical-hierarchy/06-ahier-limit.md
source_hash: "2ccc16eb"
translator: agent
reviewed_by: ""
---

Una seconda descrizione degli insiemi $\Delta_2$ non richiede un oracolo: un programma fa una congettura e cambia idea un numero finito di volte.

::: definition def:ahier-limit-computable (Funzione calcolabile al limite)
Una funzione totale $f \colon \mathbb{N} \to \mathbb{N}$ è **calcolabile al limite** se esiste una funzione calcolabile totale $g \colon \mathbb{N}^2 \to \mathbb{N}$ tale che $f(x) = \lim_{s \to \infty} g(x, s)$ per ogni $x$. Un insieme è calcolabile al limite se la sua funzione indicatrice lo è.
:::

::: lean def:ahier-limit-computable
:::

L'insieme di arresto è calcolabile al limite. Sia $g(e, s) = 1$ se $P_e$ si ferma su $e$ entro $s$ passi, e $g(e, s) = 0$ altrimenti. La congettura cambia al massimo una volta, e il suo limite è $\chi_K(e)$.

::: theorem thm:ahier-limit (Lemma del limite) {lean="none: the proof needs the use principle, which this library has not stated yet"}
Per un insieme $A \subseteq \mathbb{N}$ sono equivalenti:

1. $A$ è $\Delta_2$;
2. $A \le_T \emptyset'$;
3. $A$ è calcolabile al limite.
:::

::: proof
($1 \Leftrightarrow 2$) È la parte 3 del @thm:ahier-post per $n = 1$.

($2 \Rightarrow 3$) Per la @prop:ahier-empty-jump e la @prop:ahier-preorder, $A \le_T K$; sia $e$ un programma con oracolo che calcola $\chi_A$ con l'oracolo $K$. Sia $K[s]$ l'insieme dei $d < s$ tali che $P_d$ si ferma su $d$ entro $s$ passi. Questi insiemi finiti crescono e la loro unione è $K$. Sia $g(x, s)$ l'uscita del programma $e$ su $x$ con l'oracolo $K[s]$ se si ferma entro $s$ passi, e $0$ altrimenti. Fissato $x$, l'esecuzione con l'oracolo $K$ si ferma in $t$ passi e interroga solo numeri minori di un certo $u$. Esiste un $s_0 \ge t$ tale che $K[s] \cap \{ 0, \dots, u - 1 \} = K \cap \{ 0, \dots, u - 1 \}$ per ogni $s \ge s_0$. Per tali $s$, $g(x, s) = \chi_A(x)$ per la @prop:ahier-use.

($3 \Rightarrow 1$) Se $\chi_A = \lim_s g(\cdot, s)$, allora
$$ x \in A \iff \exists s \, \forall t \ge s \; g(x, t) = 1, \qquad x \notin A \iff \exists s \, \forall t \ge s \; g(x, t) = 0 . $$
Quindi $A$ è $\Sigma_2$ e $\Pi_2$.
:::

## Congetture per un insieme $\Pi_2$

$\mathrm{Tot}$ non è $\Delta_2$ (@sec:ahier-post), quindi per esso nessuna congettura converge. Esiste però una congettura di un altro tipo. Sia $\ell(e, s)$ il più grande $n \le s$ tale che $P_e$ si ferma entro $s$ passi su ogni ingresso $x < n$. Una fase $s \ge 1$ è *espansiva* se $\ell(e, s) > \ell(e, s - 1)$.

::: algorithm alg:ahier-limit (Congettura sulla totalità)
Ingresso: un programma $P_e$ e una fase $s$. Uscita: $1$ oppure $0$.

1. Calcola $\ell(e, s)$ e $\ell(e, s - 1)$, eseguendo $P_e$ sugli ingressi $0, 1, 2, \dots$ finché uno non si ferma in tempo.
2. Restituisci $1$ se $s \ge 1$ e $\ell(e, s) > \ell(e, s - 1)$, e $0$ altrimenti.
:::

```go file=examples/F5/hier/limit.go region=guess
if s > 0 && Length(p, s) > Length(p, s-1) {
    return 1
}
return 0
```

::: proposition prop:ahier-expansionary (Fasi espansive) {lean="none: the proof is long and is left to a later pass"}
$e \in \mathrm{Tot}$ se e solo se la congettura dell'@alg:ahier-limit è $1$ in infinite fasi.
:::

::: proof
La lunghezza $\ell(e, s)$ non decresce mai al crescere di $s$. Se $P_e$ è totale e $n$ è dato, sia $s \ge n$ un limite superiore dei tempi di arresto sugli ingressi minori di $n$. Allora $\ell(e, s) \ge n$, quindi $\ell$ è illimitata e cresce in infinite fasi. Se $P_e$ non si ferma su $x_0$, allora $\ell(e, s) \le x_0$, quindi cresce al massimo $x_0$ volte.
:::

Questa è la forma $\Pi_2$ $\forall s \, \exists t > s \, g(e, t) = 1$. La @fig:ahier-limit confronta i due tipi di congettura. Il programma di conto alla rovescia $P_{1298} = \mathrm{dec}(1, 3), \mathrm{dec}(0, 1)$ si ferma su $x$ dopo $2x + 1$ passi, quindi la sua congettura è $1$ nelle fasi dispari. Il programma `Three` $= \mathrm{dec}(1, 5), \mathrm{dec}(1, 5), \mathrm{dec}(1, 5), \mathrm{dec}(0, 4)$ si ferma su $0$, $1$ e $2$ dopo $1$, $2$ e $3$ passi e va in ciclo sugli ingressi maggiori.

::: figure fig:ahier-limit {fig=f5-ahier-limit width=1.0}
In alto: congetture per $e \in K$; $P_2$ passa a $1$ nella fase $1$, $P_{374}$ nella fase $749$, e $P_{22}$ resta a $0$. In basso: congetture sulla totalità per $P_{1298}$ e `Three`.
:::

::: check chk:ahier-limit
1. Trova una congettura per $\overline{K}$. Quante volte può cambiare?
2. Quanto vale $\ell(22, s)$ per $P_{22} = \mathrm{dec}(0, 1)$?
3. Perché la dimostrazione del @thm:ahier-limit sceglie $s_0 \ge t$?
:::
