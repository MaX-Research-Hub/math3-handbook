---
title: Il teorema di Peter e Weyl
source: content/G12-lie-groups/07-peter-weyl-theorem/04-pewe-theorem.md
source_hash: "cd663ec9"
translator: agent
reviewed_by: ""
---

Finora non sappiamo se un gruppo compatto ammetta rappresentazioni irriducibili oltre a quella banale. Gli autospazi degli operatori $T_k$ ne forniranno abbastanza. Per prima cosa mostriamo che ogni funzione in un tale autospazio è un coefficiente matriciale.

::: lemma lem:pewe-finite (Spazi di funzioni a dimensione finita) {lean="none: this library has not stated it yet"}
Sia $F$ uno spazio a dimensione finita di funzioni continue su $G$ con $R_aF \subseteq F$ per ogni $a \in G$. Allora ogni $f \in F$ è un coefficiente matriciale di una rappresentazione di $G$ su $F$.
:::

::: proof
L'applicazione $a \mapsto R_ah$ è continua rispetto alla norma suprema, quindi $a \mapsto R_a|_F$ è una rappresentazione. È unitaria rispetto al prodotto scalare di $L^2(G)$, che è definito positivo sulle funzioni continue. La forma lineare $h \mapsto h(e)$ su $F$ è della forma $h(e) = \langle v, h \rangle$ per un opportuno $v \in F$. Quindi
$$ f(g) = (R_gf)(e) = \langle v, R_gf \rangle . $$ {#eq:pewe-evaluation}
:::

Per un gruppo compatto il **teorema di Peter-Weyl** consta di tre parti.

::: theorem thm:pewe-peter-weyl (Peter e Weyl) {lean="none: the proof needs the spectral theorem for compact self-adjoint operators, which Mathlib does not have"}
Sia $G$ un gruppo compatto.

1. $\mathcal{R}(G)$ è denso in $C(G)$ rispetto alla norma suprema.
2. $\mathcal{R}(G)$ è denso in $L^2(G)$.
3. Per ogni $g \ne e$ in $G$ esiste una rappresentazione irriducibile di $G$ in cui $g$ non agisce come identità.
:::

::: proof
1\. Sia $f \in C(G)$ e $\varepsilon > 0$. Per il @lem:pewe-narrow esiste una funzione reale continua $k$ con $k(g^{-1}) = k(g)$ e $\lVert k * f - f \rVert_\infty \le \varepsilon$. L'operatore $T_k$ è compatto e autoaggiunto (@lem:pewe-compact). Siano $\lambda_1, \lambda_2, \dots$ i suoi autovaluri distinti diversi da $0$, in numero finito o infinito, con autospazi rispettivamente $E_1, E_2, \dots$. Per il @thm:cst-spectral ogni $E_j$ ha dimensione finita, e
$$ f = f_0 + \sum_j f_j , \qquad T_kf_0 = 0 , \quad f_j \in E_j , $$ {#eq:pewe-expansion}
dove la serie converge in $L^2(G)$.

Lo spazio $E_j$ consta di funzioni continue, poiché $f_j = \lambda_j^{-1}\,k * f_j$. È invariante per ogni $R_a$, perché $T_k$ commuta con $R_a$. Quindi $E_j \subseteq \mathcal{R}(G)$ per il @lem:pewe-finite.

Sia $s_n = f_0 + f_1 + \dots + f_n$. Allora $T_ks_n = \lambda_1f_1 + \dots + \lambda_nf_n$ appartiene a $\mathcal{R}(G)$. Non affermiamo che $s_n$ converga uniformemente. Ma la parte 1 della @prop:pewe-convolution dà
$$ \lVert k * f - T_ks_n \rVert_\infty = \lVert k * (f - s_n) \rVert_\infty \le \lVert k \rVert\,\lVert f - s_n \rVert \to 0 . $$
Quindi $\lVert f - T_ks_n \rVert_\infty \le 2\varepsilon$ per $n$ sufficientemente grande. Se gli autovaluri sono in numero finito, prendi l'ultimo $s_n$.

2\. $C(G)$ è denso in $L^2(G)$ per il @thm:rmk-cc-dense, e $\lVert \cdot \rVert \le \lVert \cdot \rVert_\infty$.

3\. Supponi che $g$ agisca come identità su ogni rappresentazione irriducibile. Allora esso agisce come identità su ogni rappresentazione, e $\varphi(g) = \varphi(e)$ per ogni $\varphi \in \mathcal{R}(G)$. Per la parte 1 ottieni $f(g) = f(e)$ per ogni $f \in C(G)$. La distanza da $e$ è una funzione continua, quindi $g = e$.
:::

Ogni funzione rappresentante è una somma di coefficienti di rappresentazioni irriducibili. Quindi $\mathcal{R}(G)$ è la somma degli spazi $\mathcal{M}(V)$ al variare di $V \in \widehat G$. Per il @thm:pewe-orthogonality questi spazi sono ortogonali a due a due. La parte 2 afferma che la loro somma è densa in $L^2(G)$ (@fig:pewe-blocks).

::: figure fig:pewe-blocks {fig=g12-pewe-blocks width=0.95}
Lo spazio $L^2(G)$ come una successione di blocchi quadrati, un blocco per ogni $V \in \widehat G$, di lato $d_V$. I quadratini di un blocco sono le funzioni $\sqrt{d_V} \, \langle e_i, ge_j \rangle$. In alto: $G = U(1)$. In basso: $G = SU(2)$ con $V_0, V_1, V_2, V_3, \dots$.
:::

::: example ex:pewe-circle-theorem (La circonferenza)
Per $G = U(1)$ le funzioni rappresentanti sono i polinomi trigonometrici (@ex:pewe-circle-coefficients). Quindi il teorema afferma che sono densi nelle funzioni continue di periodo $2\pi$ e in $L^2$. Questo è il teorema di Weierstrass (@cor:sw-trigonometric), e è la ragione per cui le funzioni $e^{imt}$ sono complete (@thm:hilb-trig-complete).
:::

::: example ex:pewe-p-adic (I numeri $p$-adici interi)
Per $a \in \mathbb{Z}$ e $n \ge 0$ l'applicazione $x \mapsto e^{2\pi iax/p^n}$ è un omomorfismo $\mathbb{Z}_p \to U(1)$, dove $x$ conta modulo $p^n$. Questi funzioni generano le funzioni costanti sulle classi laterali dei sottogruppi $p^n\mathbb{Z}_p$. Sono tutte le rappresentazioni irriducibili, perché un'ulteriore rappresentazione sarebbe ortogonale a un sottospazio denso. Ogni rappresentazione di $\mathbb{Z}_p$ è banale su qualche $p^n\mathbb{Z}_p$.
:::

::: remark rem:pewe-matrix-groups (Gruppi di matrici)
Sia $G$ un sottogruppo chiuso di $U(n)$. Gli elementi della matrice $g$ sono coefficienti di $\mathbb{C}^n$ e separano i punti di $G$. Per la @prop:pewe-algebra $\mathcal{R}(G)$ è un'algebra contenente le costanti e chiusa rispetto al coniugio. Quindi il @thm:sw-complex dà subito la parte 1. La nostra dimostrazione non ha bisogno di matrici predate.
:::

::: check chk:pewe-theorem
1. Dove la dimostrazione usa che l'autovalore $0$ è stato escluso?
2. Sia $G$ infinito. Dimostra che $G$ ha infinite rappresentazioni irriducibili a due a due non isomorfe.
3. Sia $f \in C(G)$ ortogonale a tutti i coefficienti matriciali. Che cos'è $f$?
:::
