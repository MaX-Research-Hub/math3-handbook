---
title: Verità e gerarchia
source: content/F5-computability/10-arithmetical-hierarchy/07-ahier-truth.md
source_hash: "ad8b921e"
translator: agent
reviewed_by: ""
---

F2 ha dimostrato che l'insieme $\mathrm{Tr}$ dei codici degli enunciati veri non è definibile in $\mathfrak{N}$ (@thm:inc-tarski). La gerarchia fornisce una seconda dimostrazione.

Sia $n \ge 1$. Un enunciato $\Sigma_n$ è un enunciato con $n$ blocchi alternati di quantificatori non limitati, il primo $\exists$, davanti a una formula limitata. Sia
$$ \mathrm{Tr}_{\Sigma_n} = \{ \ulcorner \sigma \urcorner : \sigma \text{ è un enunciato } \Sigma_n \text{ e } \mathfrak{N} \models \sigma \} $$
con la numerazione di Gödel della @def:inc-godel-number.

::: proposition prop:ahier-truth (Verità per livelli) {lean="none: the statement uses a numbering of the sentences of arithmetic, which Mathlib does not have"}
1. Per ogni $n \ge 1$, $\mathrm{Tr}_{\Sigma_n}$ è $\Sigma_n$-completo.
2. Un insieme è aritmetico se e solo se è definibile in $\mathfrak{N}$ (@def:dfn-definable).
3. $\mathrm{Tr}$ non è aritmetico.
:::

::: proof
1. È decidibile se $x$ codifica un enunciato $\Sigma_n$. Sia $\mathrm{Sat}(\sigma, a_1, \dots, a_n)$ la relazione che dice che la parte limitata di $\sigma$ è vera quando le variabili del blocco $i$ prendono i valori della sequenza codificata da $a_i$ (@thm:rgm-sequence-coding). È decidibile per l'@alg:pa-delta-zero, e
$$ x \in \mathrm{Tr}_{\Sigma_n} \iff x \text{ codifica un enunciato } \Sigma_n \text{, } \sigma \wedge \exists a_1 \, \forall a_2 \cdots \mathsf{Q} a_n \, \mathrm{Sat}(\sigma, a_1, \dots, a_n), $$
che è $\Sigma_n$ per il @thm:ahier-closure. Ora sia $B$ un insieme $\Sigma_n$, definito da una formula $\beta(x)$ come nella parte 2 della @prop:ahier-contraction. Allora $x \in B \iff \ulcorner \beta(\bar{x}) \urcorner \in \mathrm{Tr}_{\Sigma_n}$, e l'applicazione $x \mapsto \ulcorner \beta(\bar{x}) \urcorner$ è calcolabile.
2. Per la parte 2 della @prop:ahier-contraction un insieme $\Sigma_n$ è definibile. Viceversa, una formula che definisce l'insieme è logicamente equivalente a una formula prenessa (@thm:fol-prenex) con una matrice priva di quantificatori e un certo numero $m$ di blocchi. Per la parte 2 della @prop:ahier-contraction essa definisce un insieme $\Sigma_m$ o $\Pi_m$, dunque un insieme $\Sigma_{m + 1}$.
3. Per la parte 2 questo è il @thm:inc-tarski. Una dimostrazione senza il lemma diagonale: supponiamo che $\mathrm{Tr}$ sia $\Sigma_n$. L'applicazione che manda il codice di un enunciato $\Sigma_{n + 1}$ in sé stesso e ogni altro numero in $\ulcorner 0 = S(0) \urcorner$ riduce $\mathrm{Tr}_{\Sigma_{n + 1}}$ a $\mathrm{Tr}$. Quindi $\mathrm{Tr}_{\Sigma_{n + 1}}$ è $\Sigma_n$ per il @thm:ahier-closure. Per la parte 1 lo è anche $\emptyset^{(n + 1)}$, che sarebbe allora $\Pi_{n + 1}$, in contraddizione con il @thm:ahier-proper.
:::

La @fig:ahier-truth ordina alcuni enunciati veri.

::: figure fig:ahier-truth {fig=f5-ahier-truth width=1.0}
Enunciati veri ordinati per livello dall'@alg:ahier-classify. Ciascun $\mathrm{Tr}_{\Sigma_n}$ è aritmetico. L'insieme $\mathrm{Tr}$ incontra ogni livello e non appartiene a nessuno.
:::

## Teorie e livelli

Ogni teoria $T \supseteq \mathsf{Q}$ dimostra gli enunciati $\Sigma_1$ veri (@thm:ginc-sigma-one-complete); le teorie differiscono sugli enunciati $\Pi_1$ e $\Pi_2$. $\mathsf{PA}$ dimostra l'enunciato $\Pi_1$ vero $\forall x \, (\bar{0} + x = x)$, mentre $\mathsf{Q}$ non lo fa (@exr:ginc-pi-one). La totalità della funzione di Ackermann (@def:prec-ackermann) è equivalente a un enunciato $\Pi_2$ vero, per mezzo di una formula $\Sigma_1$ per il suo grafo (@thm:ginc-ce-sigma-one). Per una scelta naturale di questa formula, $\mathsf{PA}$ dimostra l'enunciato per induzione annidata.

::: check chk:ahier-truth
1. $\mathrm{Tr}_{\Sigma_1}$ è r.e.? Il suo complementare è r.e.?
2. Perché l'applicazione $x \mapsto \ulcorner \beta(\bar{x}) \urcorner$ della dimostrazione è iniettiva?
3. $\{ \ulcorner \sigma \urcorner : \sigma \text{ è un enunciato vero } \Pi_2 \}$ è aritmetico?
:::
