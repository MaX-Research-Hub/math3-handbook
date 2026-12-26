---
title: Vettori invarianti e caratteri lineari
source: content/A8-representations-of-finite-groups/01-representations-modules/06-rgal-invariants.md
source_hash: "0fb4322f"
translator: agent
reviewed_by: ""
---

::: definition def:rgal-invariants (Vettori invarianti)
I **vettori invarianti** di una rappresentazione $V$ sono i vettori di $V^G = \{v \in V : \rho(g)v = v \text{ per ogni } g \in G\}$.
:::

::: lean def:rgal-invariants
:::

$V^G$ è una sottorappresentazione, e ogni $g$ vi agisce come identità. Per una rappresentazione di permutazione $k^X$, il vettore $v = \sum_x a_x e_x$ soddisfa $\rho(g)v = \sum_x a_{g^{-1}x} e_x$. Quindi $v$ è invariante esattamente quando $a$ è costante su ogni orbita. Le somme degli $e_x$ lungo le orbite formano una base di $(k^X)^G$, e $\dim (k^X)^G$ è il numero delle orbite. Per la rappresentazione regolare, $k[G]^G$ è la retta di $\sum_{g} g$.

::: theorem thm:rgal-hom-invariants (Le applicazioni equivarianti sono invarianti)
Per rappresentazioni $V$ e $W$ di $G$, $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$. Quindi $\operatorname{Hom}_G(V, W) \cong (V^{*} \otimes W)^G$.
:::

::: proof
Un'applicazione lineare $f$ è invariante quando $\sigma(g)f\rho(g)^{-1} = f$ per ogni $g$, cioè quando $\sigma(g)f = f\rho(g)$ per ogni $g$, che è la definizione di applicazione equivariante. L'equivalenza $\Phi$ della @prop:rgal-dual-tensor-hom è un'applicazione equivariante, quindi manda i vettori invarianti di $V^{*} \otimes W$ su quelli di $\operatorname{Hom}(V, W)$.
:::

::: lean thm:rgal-hom-invariants
:::

Con $V = k$ banale, un'applicazione $f: k \to W$ è determinata da $w = f(1)$, ed è un'applicazione equivariante esattamente quando $w \in W^G$. Quindi $\operatorname{Hom}_G(k, W) \cong W^G$. Il Capitolo 2 calcola $\dim V^G$ tramite le tracce, e il Capitolo 3 calcola $\dim \operatorname{Hom}_G(V, W)$ nello stesso modo.

## Caratteri lineari

::: definition def:rgal-linear-character (Carattere lineare)
Un **carattere lineare** di $G$ su $k$ è un omomorfismo $\chi: G \to k^{\times}$, cioè una rappresentazione di grado $1$.
:::

::: lean def:rgal-linear-character
:::

Le rappresentazioni banale e segno, le applicazioni $g^j \mapsto \zeta^{mj}$ di $C_n$, e $g \mapsto \det\rho(g)$ per qualsiasi rappresentazione $\rho$ (@exr:rgal-determinant) sono caratteri lineari. Poiché $k^{\times}$ è abeliano, un carattere lineare non può vedere i commutatori di $G$. Sia $G'$ il sottogruppo dei commutatori.

::: proposition prop:rgal-linear-abelianization (Caratteri lineari e abelianizzazione)
Ogni carattere lineare $\chi$ di $G$ soddisfa $G' \subseteq \ker \chi$. L'applicazione $\bar\chi \mapsto \bar\chi \circ \pi$, con $\pi: G \to G/G'$ l'applicazione quoziente, è una biiezione dai caratteri lineari di $G/G'$ a quelli di $G$.
:::

::: proof
Per $x, y \in G$, $\chi(xyx^{-1}y^{-1}) = \chi(x)\chi(y)\chi(x)^{-1}\chi(y)^{-1} = 1$, poiché $k^{\times}$ è abeliano. Quindi ogni commutatore appartiene a $\ker \chi$, e così pure $G'$, il sottogruppo da essi generato. Per la @prop:hom-abelianization, un omomorfismo il cui nucleo contiene $G'$ si fattorizza come $\chi = \bar\chi \circ \pi$ per un omomorfismo $\bar\chi: G/G' \to k^{\times}$. Questo fornisce l'applicazione inversa, e $\bar\chi$ è unico poiché $\pi$ è suriettiva.
:::

::: lean prop:rgal-linear-abelianization
:::

Per $A_4$, prendi un carattere lineare $\chi$ su $\mathbb{C}$. I tre elementi di ordine $2$ in $V_4$ sono coniugati tramite $(1\ 2\ 3)$, quindi $\chi$ prende un unico valore $\varepsilon$ su di essi. Poiché $(1\ 2)(3\ 4) \cdot (1\ 3)(2\ 4) = (1\ 4)(2\ 3)$, si ottiene $\varepsilon^2 = \varepsilon$, quindi $\varepsilon = 1$ e $V_4 \subseteq \ker\chi$. Il quoziente $A_4/V_4$ è ciclico di ordine $3$, quindi $A_4$ ha tre caratteri lineari, con $\chi((1\ 2\ 3)) = 1$, $\omega$ oppure $\omega^2$.

::: proposition prop:rgal-sign-standard (Rappresentazioni segno e standard)
Sia $n \ge 2$ e sia $k$ un campo con $1 + 1 \ne 0$.

1. Le rappresentazioni banale e segno sono gli unici caratteri lineari di $S_n$ su $k$, e sono diverse.
2. Se la caratteristica di $k$ non divide $n$, allora $k^n = L \oplus V_0$, dove $L$ è la retta di $(1, \dots, 1)$, una rappresentazione banale, e $V_0$ è la rappresentazione standard.
:::

::: proof
1. Sia $\chi$ un carattere lineare. Per una trasposizione $t$, $\chi(t)^2 = \chi(t^2) = 1$, quindi $\chi(t) = \pm 1$. Tutte le trasposizioni sono coniugate in $S_n$ (@thm:alt-conjugacy), e $\chi(xtx^{-1}) = \chi(t)$, quindi $\chi$ prende un unico valore $\varepsilon$ su di esse. Le trasposizioni generano $S_n$ (@prop:alt-transpositions-generate), quindi $\chi = 1$ se $\varepsilon = 1$, e $\chi = \operatorname{sgn}$ se $\varepsilon = -1$. I due sono diversi poiché $-1 \ne 1$ in $k$.
2. Sia $L$ che $V_0$ sono sottorappresentazioni. Un vettore $a(1, \dots, 1)$ di $L$ ha somma delle coordinate $na$, che è $0$ solo per $a = 0$, poiché $n \ne 0$ in $k$. Quindi $L \cap V_0 = 0$, e $\dim L + \dim V_0 = 1 + (n - 1) = n$.
:::

::: lean prop:rgal-sign-standard
:::

Questo spiega la @fig:rgal-matrices. La traccia di $P(g)$ è la traccia su $L$, che è $1$, più la traccia su $V_0$, che è il piano del triangolo. Quando la caratteristica divide $n$, il vettore $(1, \dots, 1)$ appartiene a $V_0$, e la somma non è diretta.

::: check chk:rgal-invariants
1. Calcola $\dim (k^X)^G$ per $S_3$ che agisce sulle $6$ coppie ordinate $(i, j)$ di elementi distinti di $\{1, 2, 3\}$.
2. Calcola $V^G$ per il piano del triangolo.
3. Quanti caratteri lineari ha $C_2 \times C_2$ su $\mathbb{C}$?
:::
