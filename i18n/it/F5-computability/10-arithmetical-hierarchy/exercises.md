---
title: Esercizi
source: content/F5-computability/10-arithmetical-hierarchy/exercises.md
source_hash: "43334e73"
translator: agent
reviewed_by: ""
---

::: exercise exr:ahier-place {level=1}
Colloca ogni insieme il più in basso possibile nella gerarchia.

1. L'insieme dei primi.
2. L'insieme degli $e$ tali che $W_e$ è infinito.
3. L'insieme degli $e$ tali che $\varphi_e(0) = 7$.
:::

::: exercise exr:ahier-one-quantifier {level=1}
Sia $R$ decidibile. Scrivi $\forall x \, \forall y \, R(x, y, z)$ con un solo quantificatore. Scrivi $\exists x \, \forall y \, \forall z \, \exists w \, R(x, y, z, w)$ con il minor numero possibile di quantificatori e indica il suo livello.
:::

::: exercise exr:ahier-sigma-two {level=1}
Ogni insieme $\Sigma_1$ è $\Sigma_2$? Ogni insieme $\Sigma_2$ è $\Sigma_1$?
:::

::: exercise exr:ahier-both {level=1}
Scrivi un programma con oracolo che restituisce $1$ quando $x \in A$ e $x + 1 \in A$, e $0$ altrimenti.
:::

::: exercise exr:ahier-rec {level=2}
Dimostra che $\{ e : W_e \text{ è decidibile} \}$ è $\Sigma_3$, usando il @thm:cenum-complement.
:::

::: exercise exr:ahier-eq {level=2}
Sia $\mathrm{Eq} = \{ \pi(a, b) : \varphi_a = \varphi_b \}$, come nel Capitolo 7. Dimostra che $\mathrm{Eq}$ è $\Pi_2$-completo, mediante $\mathrm{Tot} \le_m \mathrm{Eq}$.
:::

::: exercise exr:ahier-empty {level=2}
Dimostra che $E = \{ e : W_e = \emptyset \}$ è $\Pi_1$-completo.
:::

::: exercise exr:ahier-delta-two {level=2}
Sia $A = \{ 2x : x \in K \} \cup \{ 2x + 1 : x \notin K \}$. Dimostra che $A$ è $\Delta_2$ e che $A$ non è né r.e. né co-r.e.
:::

::: exercise exr:ahier-once {level=2}
Dimostra che $A$ è r.e. se e solo se esiste una $g$ calcolabile totale con $g(x, 0) = 0$, $\chi_A(x) = \lim_s g(x, s)$, e per ogni $x$ al massimo un cambiamento di $g(x, s)$ al variare di $s$.
:::

::: exercise exr:ahier-pairs-jump {level=2}
Sia $A'_0 = \{ \pi(e, x) : \varphi^A_e(x) \downarrow \}$. Dimostra che $A' \le_1 A'_0$ e $A'_0 \le_1 A'$, come nella @prop:rice-k-k0.
:::

::: exercise exr:ahier-tot-jump {level=2}
Dimostra che $\mathrm{Tot} \equiv_T \emptyset''$.
:::

::: exercise exr:ahier-two-changes {level=3}
Dimostra che $A$ ha una congettura $g$ come nell'@exr:ahier-once ma con al massimo due cambiamenti per ogni $x$ se e solo se $A = C \setminus D$ per insiemi r.e. $C$ e $D$. Dimostra che un tale $A$ è $\Delta_2$.
:::

::: exercise exr:ahier-low {level=3}
Un insieme $A$ è *basso* se $A' \le_T \emptyset'$. Dimostra che ogni insieme decidibile è basso, che ogni insieme basso è $\Delta_2$, e che $\emptyset'$ non è basso.
:::

::: exercise exr:ahier-limit-direct {level=3}
Dimostra ($3 \Rightarrow 2$) del @thm:ahier-limit senza il teorema di Post: da una congettura $g$ per $A$, calcola $\chi_A$ con l'oracolo $K$. Chiedi a $K$ una domanda $\Sigma_1$ per $s = 0, 1, 2, \dots$, una fase alla volta.
:::

::: exercise exr:ahier-kleene1943 {level=4 source=kleene1943}
La via di Kleene evita gli oracoli. Per ogni $n \ge 1$ trova una relazione $U_n(e, x)$ in $\Sigma_n$ tale che ogni insieme $\Sigma_n$ sia $\{ x : U_n(e, x) \}$ per un certo $e$. Usa $\{ x : \neg U_n(x, x) \}$ per dimostrare $\Sigma_n \neq \Pi_n$.
:::

::: exercise exr:ahier-shoenfield1959 {level=4 source=shoenfield1959}
Lemma del limite di Shoenfield: dimostra che $A \le_T B'$ se e solo se $\chi_A(x) = \lim_s g(x, s)$ per una certa $g$ totale calcolabile in $B$. Deduci che $A \le_T \emptyset''$ se e solo se $\chi_A(x) = \lim_s \lim_t h(x, s, t)$ per una $h$ calcolabile totale.
:::

::: exercise exr:ahier-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/hier`.

1. Esegui `KStats(500, 100000)`. Quante congetture per $K$ raggiungono $1$, quante cambiano, e quando avviene l'ultimo cambiamento?
2. Quale programma provoca l'ultimo cambiamento? Spiega il suo tempo di arresto.
3. Esegui `GuessTot` su $P_{1298}$ per $s \le 60$ e su `Three` per $s \le 20$. Conta le fasi con congettura $1$, e i cambiamenti con `Changes`.
:::

::: exercise exr:ahier-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che i codici `c : Nat.Partrec.Code` con `(c.eval 0).Dom` formano un insieme r.e. non calcolabile, usando `ComputablePred.halting_problem_re` e `ComputablePred.halting_problem`. Dove si trova questo insieme nella gerarchia?
:::

::: lean exr:ahier-lean
:::
