---
title: Il teorema di Post
source: content/F5-computability/10-arithmetical-hierarchy/05-ahier-post.md
source_hash: "743e72c5"
translator: agent
reviewed_by: ""
---

Un $\exists$ in più davanti costa un salto dell'oracolo.

::: lemma lem:ahier-post-step (Un livello) {lean="none: the proof needs the jump theorem, which this library has not stated yet"}
Sia $n \ge 0$ e $B \subseteq \mathbb{N}$. Le seguenti condizioni sono equivalenti:

1. $B$ è $\Sigma_{n + 1}$;
2. $B$ è r.e. in qualche insieme $\Pi_n$;
3. $B$ è r.e. in qualche insieme $\Sigma_n$.
:::

::: proof
($1 \Rightarrow 2$) Sia $x \in B \iff \exists y \, P(x, y)$ con $P$ in $\Pi_n$. L'insieme $C = \{ \pi(x, y) : P(x, y) \}$ è $\Pi_n$ (decidibile se $n = 0$) per la parte 1 del @thm:ahier-closure, applicato a $z \mapsto (\pi_1(z), \pi_2(z))$. Un programma con l'oracolo $C$ cerca $y$ tale che $\pi(x, y) \in C$ e si ferma esattamente su $B$.

($2 \Leftrightarrow 3$) Un insieme r.e. in $C$ è r.e. in $\overline{C}$ (@prop:ahier-preorder), e $\overline{C}$ è $\Sigma_n$ esattamente quando $C$ è $\Pi_n$.

($2 \Rightarrow 1$) Sia $B = W^C_e$ con $C$ in $\Pi_n$. Per il principio dell'uso (@prop:ahier-use),
$$ x \in B \iff \exists t \, \exists \sigma \, \big( D(x, t, \sigma) \wedge \forall i < |\sigma| \, ((\sigma(i) = 1 \wedge i \in C) \vee (\sigma(i) = 0 \wedge i \notin C)) \big), $$
dove $\sigma$ varia tra le stringhe finite e $D(x, t, \sigma)$ afferma che l'esecuzione di $e$ su $x$, con le risposte fornite da $\sigma$, si ferma entro $t$ passi e pone domande solo sotto $|\sigma|$. Questa relazione è decidibile per la @prop:ahier-use. Da sinistra a destra, si prende $t$ come lunghezza dell'esecuzione e $\sigma$ come nella @prop:ahier-use. Da destra a sinistra, il secondo congiunto dice $\sigma \subseteq C$, quindi $D$ verifica l'esecuzione con l'oracolo $C$. Ora $i \in C$ e $i \notin C$ sono $\Sigma_{n + 1}$. Per il @thm:ahier-closure lo è anche $B$.
:::

::: theorem thm:ahier-post (Teorema di Post) {lean="none: the proof needs the jump theorem, which this library has not stated yet"}
Per ogni $n \ge 0$:

1. $\emptyset^{(n + 1)}$ è $\Sigma_{n + 1}$-completo;
2. un insieme $B$ è $\Sigma_{n + 1}$ se e solo se $B$ è r.e. in $\emptyset^{(n)}$;
3. un insieme $B$ è $\Delta_{n + 1}$ se e solo se $B \le_T \emptyset^{(n)}$.
:::

::: proof
Dimostriamo le parti 1 e 2 insieme per induzione su $n$, per tutti gli insiemi $B$ insieme. Fissiamo $n$ e supponiamo che la parte 1 valga per $n - 1$ se $n \ge 1$. Allora $\emptyset^{(n)}$ è $\Sigma_n$ e ogni insieme $\Sigma_n$ $C$ soddisfa $C \le_T \emptyset^{(n)}$. Per $n = 0$ entrambi i fatti valgono leggendo $\Sigma_0$ come decidibile.

Parte 2. Se $B$ è r.e. in $\emptyset^{(n)}$, un insieme $\Sigma_n$, allora $B$ è $\Sigma_{n + 1}$ per il @lem:ahier-post-step. Se $B$ è $\Sigma_{n + 1}$, allora $B$ è r.e. in qualche insieme $\Sigma_n$ $C \le_T \emptyset^{(n)}$, quindi r.e. in $\emptyset^{(n)}$ per la parte 3 della @prop:ahier-preorder.

Parte 1. $\emptyset^{(n + 1)}$ è r.e. in $\emptyset^{(n)}$ per la parte 1 del @thm:ahier-jump, quindi è $\Sigma_{n + 1}$ per la parte 2. Se $B$ è $\Sigma_{n + 1}$, allora $B$ è r.e. in $\emptyset^{(n)}$ per la parte 2, e la parte 3 del @thm:ahier-jump dà $B \le_1 \emptyset^{(n + 1)}$.

Parte 3. Per la parte 2, $B$ è $\Delta_{n + 1}$ esattamente quando $B$ e $\overline{B}$ sono r.e. in $\emptyset^{(n)}$, cioè, per il teorema del complementare con oracolo (@sec:ahier-oracles), quando $B \le_T \emptyset^{(n)}$.
:::

La @fig:ahier-post disegna le due frecce a ogni livello.

::: figure fig:ahier-post {fig=f5-ahier-post width=1.0}
Teorema di Post, livello per livello. Un $\exists$ davanti a una relazione $\Pi_n$ dà un insieme r.e. in $\emptyset^{(n)}$, e il principio dell'uso lo trasforma di nuovo in una relazione $\Sigma_{n + 1}$.
:::

::: theorem thm:ahier-proper (La gerarchia è propria) {lean="none: the proof needs Post's theorem, which this library has not stated yet"}
Per ogni $n \ge 1$, l'insieme $\emptyset^{(n)}$ è $\Sigma_n$ e non $\Pi_n$. Quindi $\Delta_n \subsetneq \Sigma_n$, $\Sigma_n \neq \Pi_n$ e $\Sigma_n \subsetneq \Sigma_{n + 1}$.
:::

::: proof
$\emptyset^{(n)}$ è $\Sigma_n$ per la parte 1 del @thm:ahier-post. Se fosse $\Pi_n$, sarebbe $\Delta_n$, quindi $\emptyset^{(n)} \le_T \emptyset^{(n - 1)}$ per la parte 3 del @thm:ahier-post. Ciò contraddice la parte 2 del @thm:ahier-jump con $A = \emptyset^{(n - 1)}$. Per l'ultima affermazione, $\overline{\emptyset^{(n)}}$ è $\Pi_n$, quindi $\Sigma_{n + 1}$, e non è $\Sigma_n$.
:::

Ora $\mathrm{Tot}$ non è $\Sigma_2$: altrimenti $\overline{\emptyset''}$, un insieme $\Pi_2$, sarebbe $\Sigma_2$ per il @thm:ahier-tot e la parte 1 del @thm:ahier-closure. Allo stesso modo $\mathrm{Fin}$ non è $\Pi_2$ e $\mathrm{Cof}$ non è $\Pi_3$, e $\overline{\mathrm{Tot}} \equiv_m \mathrm{Fin} \equiv_m \emptyset''$.

::: check chk:ahier-post
1. Per il teorema di Post, vale $\mathrm{Tot} \le_T \emptyset''$? Vale $\mathrm{Tot} \le_T \emptyset'$?
2. Nella dimostrazione del @lem:ahier-post-step, perché $\sigma$ deve registrare anche le risposte «no» oltre alle risposte «sì»?
3. Che cosa afferma il @thm:ahier-post per $n = 2$ riguardo agli insiemi calcolabili in $\emptyset''$?
:::
