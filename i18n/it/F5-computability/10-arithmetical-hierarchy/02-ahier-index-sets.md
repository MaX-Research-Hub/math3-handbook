---
title: Insiemi di indici nella gerarchia
source: content/F5-computability/10-arithmetical-hierarchy/02-ahier-index-sets.md
source_hash: "3a163251"
translator: agent
reviewed_by: ""
---

Il Capitolo 8 ha mostrato che $\mathrm{Tot}$, $\overline{\mathrm{Tot}}$ e $\mathrm{Fin} = \{ e : W_e \text{ è finito} \}$ non sono r.e. (@prop:cenum-tot). Questa sezione determina i loro livelli.

::: definition def:ahier-complete (Insieme completo)
Sia $\Gamma$ una delle classi $\Sigma_n$ o $\Pi_n$. Un insieme $A$ in $\Gamma$ è **$\Gamma$-completo** se $B \le_m A$ per ogni $B$ in $\Gamma$.
:::

::: lean def:ahier-complete
:::

Per l'@exr:rice-k-complete, $K$ è $\Sigma_1$-completo, quindi $\overline{K}$ è $\Pi_1$-completo. Con $\mathrm{Cof} = \{ e : W_e \text{ è cofinito} \}$,
$$ \begin{aligned} e \in \mathrm{Tot} &\iff \forall x \, \exists s \, T(e, x, s), \\ e \in \mathrm{Fin} &\iff \exists n \, \forall x \, \forall s \, (x < n \vee \neg T(e, x, s)), \\ e \in \mathrm{Cof} &\iff \exists n \, \forall x \, \exists s \, (x < n \vee T(e, x, s)). \end{aligned} $$
Quindi $\mathrm{Tot}$ è $\Pi_2$, $\mathrm{Fin}$ è $\Sigma_2$ dopo contrazione, e $\mathrm{Cof}$ è $\Sigma_3$.

::: theorem thm:ahier-tot (La totalità è $\Pi_2$-completa) {lean="none: the proof is long and is left to a later pass"}
$\mathrm{Tot}$ è $\Pi_2$-completo. Quindi $\overline{\mathrm{Tot}}$ è $\Sigma_2$-completo.
:::

::: proof
Sia $A$ un insieme $\Pi_2$, con $x \in A \iff \forall y \, \exists z \, R(x, y, z)$ e $R$ decidibile. La funzione parziale $\psi(x, y) = \mu z \, R(x, y, z)$ è calcolabile. Per il teorema s-m-n (@thm:halt-smn) esiste una funzione calcolabile totale $f$ con $\varphi_{f(x)}(y) \simeq \psi(x, y)$. Allora $\varphi_{f(x)}$ è totale esattamente quando $x \in A$, quindi $A \le_m \mathrm{Tot}$ tramite $f$.
:::

La @fig:ahier-tot esegue la dimostrazione con $R(x, y, z) \iff x \cdot z = y$.

::: figure fig:ahier-tot {fig=f5-ahier-tot width=1.0}
La riga $x$ mostra $\varphi_{f(x)}(y)$, il più piccolo $z$ con $x \cdot z = y$, per $y = 0, \dots, 7$. Per $x = 1$ ogni ricerca termina. Per $x = 0$ e $x = 2$ la ricerca in $y = 1$ non termina mai.
:::

::: proposition prop:ahier-fin (La finitezza è $\Sigma_2$-completa) {lean="none: the proof is long and is left to a later pass"}
$\mathrm{Fin}$ è $\Sigma_2$-completo, e $\overline{\mathrm{Fin}}$ è $\Pi_2$-completo.
:::

::: proof
Sia $A$ un insieme $\Sigma_2$, con $x \in A \iff \exists y \, \forall z \, R(x, y, z)$ e $R$ decidibile. Per il teorema s-m-n esiste una funzione calcolabile totale $g$ tale che $P_{g(x)}$ sull'ingresso $n$ cerca, per $y = 0, 1, \dots, n$, uno dopo l'altro, uno $z$ con $\neg R(x, y, z)$, e si ferma quando tutte le ricerche sono terminate. Quindi $n \in W_{g(x)}$ esattamente quando $\forall y \le n \, \exists z \, \neg R(x, y, z)$.

Se $x \in A$, prendiamo $y_0$ con $\forall z \, R(x, y_0, z)$. Per $n \ge y_0$ la ricerca relativa a $y_0$ non termina mai, quindi $W_{g(x)} \subseteq \{ 0, \dots, y_0 - 1 \}$ è finito. Se $x \notin A$, ogni $y$ ha uno $z$ con $\neg R(x, y, z)$, quindi $W_{g(x)} = \mathbb{N}$. Quindi $x \in A \iff g(x) \in \mathrm{Fin}$.
:::

::: proposition prop:ahier-cof (Cofinitezza) {lean="none: the proof is long and is left to a later pass"}
$\mathrm{Cof}$ è $\Sigma_3$-completo.
:::

La forma qui sopra colloca $\mathrm{Cof}$ in $\Sigma_3$. La dimostrazione che ogni insieme $\Sigma_3$ si riduce a esso costruisce $W_{g(x)}$ per fasi; vedi [@soare2016]. Il fatto che $\mathrm{Tot}$ non sia $\Sigma_2$ richiede che la gerarchia sia propria (@sec:ahier-post).

::: check chk:ahier-index-sets
1. Scrivi $E = \{ e : W_e = \emptyset \}$ con quantificatori. Qual è il suo livello?
2. Nella dimostrazione della @prop:ahier-fin, cos'è $W_{g(x)}$ quando $R(x, y, z)$ è falso per ogni $y$ e $z$?
3. Perché la dimostrazione del @thm:ahier-tot non mostra che $\mathrm{Tot}$ è anche $\Sigma_2$-completo?
:::
