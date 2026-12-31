---
title: Il teorema di Borsuk-Ulam
source: content/G5-algebraic-topology/10-cup-products/06-cup-borsuk-ulam.md
source_hash: "b4b057be"
translator: agent
reviewed_by: ""
---

In ogni istante ci sono due punti antipodali sulla Terra con la stessa temperatura e la stessa pressione. Questo è il caso $n = 2$ di un teorema di Borsuk sulle applicazioni da $S^n$ a $\mathbb{R}^n$. La sua dimostrazione usa il fatto, visto nella Sezione 10.5, che $\alpha^n \ne 0$ in $H^n(\mathbb{R}P^n; \mathbb{Z}/2)$.

Un'applicazione $g \colon S^n \to S^m$ è dispari se $g(-x) = -g(x)$ per ogni $x$, cioè se commuta con le applicazioni antipodali.

::: theorem thm:cup-borsuk-ulam (Il teorema di Borsuk-Ulam) {lean="none: Mathlib has no Borsuk-Ulam theorem"}
Sia $n \ge 1$.

1. Non esiste un'applicazione dispari $S^n \to S^{n-1}$.
2. Per ogni applicazione $f \colon S^n \to \mathbb{R}^n$ esiste un punto $x$ tale che $f(x) = f(-x)$.
:::

Il nome **teorema di Borsuk-Ulam** si riferisce alla parte 2, che segue dalla parte 1. Nella @fig:cup-borsuk-ulam l'applicazione è la coppia temperatura e pressione sulla sfera.

::: figure fig:cup-borsuk-ulam {fig=g5-cup-borsuk-ulam width=0.9}
Un'applicazione $f \colon S^2 \to \mathbb{R}^2$ e una coppia di punti antipodali $x$ e $-x$ con $f(x) = f(-x)$. Le due curve sulla sfera sono gli insiemi in cui la prima e la seconda coordinata di $f(x) - f(-x)$ si annullano. Tutte e due sono simmetriche rispetto a $x \mapsto -x$, e si incontrano in una coppia di questo tipo.
:::

## L'applicazione indotta tra spazi proiettivi

Per $k \ge 1$ sia $\pi \colon S^k \to \mathbb{R}P^k$ l'applicazione quoziente, un rivestimento a $2$ fogli. Sia $\alpha_k$ un generatore di $H^1(\mathbb{R}P^k; \mathbb{Z}/2) \cong \mathbb{Z}/2$. Per la @prop:coh-h1-hom è un omomorfismo non nullo $\pi_1(\mathbb{R}P^k) \to \mathbb{Z}/2$. Per la @prop:covr-injective e la @prop:covr-sheets, i lacci i cui sollevamenti a $S^k$ sono chiusi formano un sottogruppo di indice $2$. La funzione che vale $0$ su questo sottogruppo e $1$ fuori da esso è un omomorfismo non nullo, ed è l'unico. Quindi
$$ \alpha_k (\ell) = \begin{cases} 0 & \text{se il sollevamento di } \ell \text{ a } S^k \text{ è chiuso,} \\ 1 & \text{se va da un punto al suo antipodale.} \end{cases} $$ {#eq:cup-alpha-loop}

::: lemma lem:cup-odd-map (Le applicazioni dispari conservano la classe di grado uno) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Sia $g \colon S^n \to S^m$ dispari, con $n, m \ge 1$. Allora $g$ induce un'applicazione $\bar{g} \colon \mathbb{R}P^n \to \mathbb{R}P^m$ con $\bar{g} \pi = \pi g$, e $\bar{g}^* \alpha_m = \alpha_n$.
:::

::: proof
L'applicazione $\pi g$ assume lo stesso valore in $x$ e $-x$, quindi si fattorizza attraverso il quoziente $\mathbb{R}P^n$. Sia $\omega$ un cammino in $S^n$ da $x$ a $-x$. La sua immagine $\pi \omega$ è un laccio con $\alpha_n(\pi \omega) = 1$. Il laccio $\bar{g} \pi \omega = \pi g \omega$ ha sollevamento $g \omega$, che va da $g(x)$ a $g(-x) = -g(x)$. Quindi $\bar{g}^* \alpha_m$ vale $1$ su $\pi \omega$, e per l'@eq:cup-alpha-loop coincide con $\alpha_n$.
:::

::: proof (Dimostrazione del @thm:cup-borsuk-ulam)
*Parte 1.* Per $n = 1$, un'applicazione dispari $S^1 \to S^0 = \{ \pm 1 \}$ assume tutti e due i valori, ma $S^1$ è connesso. Sia $n \ge 2$ e sia $g \colon S^n \to S^{n-1}$ dispari. Per il @lem:cup-odd-map, $\bar{g}^* \alpha_{n-1} = \alpha_n$. Allora
$$ \alpha_n^{\, n} = \bar{g}^* (\alpha_{n-1}^{\, n}) = 0 , $$
poiché $\alpha_{n-1}^{\, n}$ sta in $H^n(\mathbb{R}P^{n-1}; \mathbb{Z}/2) = 0$. Questo contraddice il @thm:cup-projective.

*Parte 2.* Supponi che $f(x) \ne f(-x)$ per ogni $x$. Allora
$$ g(x) = \frac{f(x) - f(-x)}{| f(x) - f(-x) |} $$
è un'applicazione $S^n \to S^{n-1}$, e $g(-x) = -g(x)$. Questo contraddice la parte 1.
:::

Per $n = 1$ la parte 2 segue dal teorema dei valori intermedi applicato a $f(x) - f(-x)$, e per $n = 2$ è il @thm:fgrp-borsuk-ulam-two. Per la parte 2, nessun sottoinsieme di $\mathbb{R}^n$ è omeomorfo a $S^n$.

## Il teorema del panino con il prosciutto

Sia $A \subseteq \mathbb{R}^n$ un insieme limitato misurabile secondo Lebesgue. Un iperpiano affine $L$ taglia $A$ a metà se i due semispazi chiusi con bordo $L$ incontrano $A$ in insiemi di volume uguale.

::: corollary cor:cup-ham-sandwich (Il teorema del panino con il prosciutto) {lean="none: the proof needs the Borsuk-Ulam theorem, which Mathlib does not have"}
Siano $A_1, \ldots, A_n$ insiemi limitati misurabili in $\mathbb{R}^n$. Esiste un iperpiano affine che taglia ogni $A_i$ a metà.
:::

::: proof
Per $u = (u_0, u') \in S^n \subseteq \mathbb{R} \times \mathbb{R}^n$ sia $S_u = \{ x \in \mathbb{R}^n : u' \cdot x \le u_0 \}$, e sia
$$ f(u) = \big( \operatorname{vol}(A_1 \cap S_u), \ldots, \operatorname{vol}(A_n \cap S_u) \big) \in \mathbb{R}^n . $$
L'applicazione $f$ è continua (@exr:cup-ham-sandwich). Per il @thm:cup-borsuk-ulam esiste un $u$ con $f(u) = f(-u)$. Se $u' \ne 0$, allora $S_u$ e $S_{-u} = \{ u' \cdot x \ge u_0 \}$ sono i due semispazi chiusi dell'iperpiano $u' \cdot x = u_0$. Un iperpiano ha volume $0$, quindi ogni $A_i$ incontra ogni semispazio in metà del suo volume. Se $u' = 0$, allora $u = (\pm 1, 0)$, e uno tra $S_u$, $S_{-u}$ è $\mathbb{R}^n$ e l'altro è vuoto. Allora $f(u) = f(-u)$ impone che ogni $\operatorname{vol}(A_i) = 0$, e ogni iperpiano taglia tutti gli $A_i$ a metà.
:::

Per $n = 3$ gli insiemi sono due fette di pane e una fetta di prosciutto, e un solo taglio li divide tutti a metà (@fig:cup-ham-sandwich). Per $n = 2$ una retta divide a metà due regioni del piano.

::: figure fig:cup-ham-sandwich {fig=g5-cup-ham-sandwich width=0.85}
Tre solidi nello spazio e un piano che taglia ognuno in due parti di volume uguale. Il piano viene da un punto $u \in S^3$ con $f(u) = f(-u)$.
:::

::: check chk:cup-borsuk-ulam
1. Trova tutti i punti $x \in S^1$ con $f(x) = f(-x)$ per $f(x, y) = x^2 + y$.
2. Dai un'applicazione dispari $S^{n-1} \to S^n$. Perché non contraddice il @thm:cup-borsuk-ulam?
3. Esiste un'applicazione $f \colon S^2 \to \mathbb{R}^3$ con $f(x) \ne f(-x)$ per ogni $x$?
:::
