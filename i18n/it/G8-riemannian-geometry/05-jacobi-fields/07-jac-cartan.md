---
title: Quando la curvatura determina la metrica
source: content/G8-riemannian-geometry/05-jacobi-fields/07-jac-cartan.md
source_hash: "7f4dedcf"
translator: agent
reviewed_by: ""
---

Il teorema di Minding dice che due superfici con la stessa curvatura costante sono localmente isometriche (@thm:ccs-minding). Qual è l'enunciato corretto per una curvatura non costante, e in dimensione $n$? I campi di Jacobi lungo le semirette da $p$ danno la metrica vicino a $p$ con l'@eq:jac-polar. La loro equazione contiene solo $R$. Quindi $R$ in riferimenti paralleli lungo le semirette dovrebbe determinare la metrica. **Il teorema di Cartan sulle isometrie locali** rende questo preciso.

Siano $M$ e $\bar{M}$ varietà riemanniane della stessa dimensione con tensori di curvatura $R$ e $\bar{R}$. Sia $p \in M$ e $\bar{p} \in \bar{M}$, e sia $L \colon T_pM \to T_{\bar{p}}\bar{M}$ un'isometria lineare. Scegli $\rho > 0$ abbastanza piccolo che $\exp_p$ e $\exp_{\bar{p}}$ mandino in modo diffeomorfo le palle di raggio $\rho$ attorno a $0$ sulle palle normali $B_\rho(p)$ e $B_\rho(\bar{p})$. Allora
$$ \varphi = \exp_{\bar{p}} \circ \, L \circ (\exp_p)^{-1} \colon B_\rho(p) \to B_\rho(\bar{p}) $$ {#eq:jac-cartan-map}
è un diffeomorfismo. Per l'@eq:rgeo-exp-isometry è l'unico candidato per un'isometria con $\varphi(p) = \bar{p}$ e $d\varphi_p = L$.

Per $q = \exp_p(v)$ con $|v| < \rho$ sia $P_q \colon T_pM \to T_qM$ il trasporto parallelo lungo la semiretta $t \mapsto \exp_p(tv)$, $0 \le t \le 1$. Sia $\bar{P}_q \colon T_{\bar{p}}\bar{M} \to T_{\varphi(q)}\bar{M}$ il trasporto lungo la semiretta corrispondente $t \mapsto \exp_{\bar{p}}(tLv)$. Allora
$$ I_q = \bar{P}_q \circ L \circ P_q^{-1} \colon T_qM \to T_{\varphi(q)}\bar{M} $$ {#eq:jac-transport-isometry}
è un'isometria lineare, e $I_p = L$.

::: theorem thm:jac-cartan (Cartan)
Supponi che per ogni $q \in B_\rho(p)$ e ogni $X, Y, Z \in T_qM$
$$ I_q \big( R(X, Y) Z \big) = \bar{R}(I_q X, I_q Y) \, I_q Z . $$ {#eq:jac-cartan}
Allora $\varphi$ è un'isometria da $B_\rho(p)$ a $B_\rho(\bar{p})$, e $d\varphi_q = I_q$ per ogni $q \in B_\rho(p)$.
:::

::: proof
Sia prima $q = \exp_p(v)$ con $0 < |v| < \rho$. Poni $\gamma(t) = \exp_p(tv)$ e $\bar{\gamma}(t) = \exp_{\bar{p}}(tLv)$ per $0 \le t \le 1$, e $I_t = I_{\gamma(t)}$. Per definizione $I_t$ trasporta campi paralleli lungo $\gamma$ in campi paralleli lungo $\bar{\gamma}$. In particolare $I_t \gamma'(t) = \bar{\gamma}'(t)$, poiché tutte e due le velocità sono parallele e $L \gamma'(0) = Lv = \bar{\gamma}'(0)$.

Sia $w \in T_pM$, e sia $J$ il campo di Jacobi lungo $\gamma$ con $J(0) = 0$ e $J'(0) = w$. Sia $V(t) = I_t J(t)$. In un riferimento parallelo $(E_i)$ lungo $\gamma$ scrivi $J = J^i E_i$. Allora $V = J^i \, I_t E_i$ con campi paralleli $I_t E_i$, quindi $V'' = I_t J''$. Con l'@eq:jac-cartan
$$ V'' = -I_t \big( R(J, \gamma')\gamma' \big) = -\bar{R}(V, \bar{\gamma}')\bar{\gamma}' . $$
Quindi $V$ è un campo di Jacobi lungo $\bar{\gamma}$, con $V(0) = 0$ e $V'(0) = Lw$. Per la @prop:jac-dexp
$$ J(1) = d(\exp_p)_v(w) , \qquad V(1) = d(\exp_{\bar{p}})_{Lv}(Lw) . $$
La regola di derivazione composta nell'@eq:jac-cartan-map dà $d\varphi_q(J(1)) = V(1) = I_q(J(1))$. Poiché $d(\exp_p)_v$ è invertibile, ogni vettore di $T_qM$ è $J(1)$ per qualche $w$. Quindi $d\varphi_q = I_q$, e questa è un'isometria lineare.

In $p$ le derivate di $\exp_p$ e $\exp_{\bar{p}}$ in $0$ sono le identità (@prop:rgeo-exp-local), quindi $d\varphi_p = L = I_p$. Così il diffeomorfismo $\varphi$ è un'isometria in ogni punto.
:::

Viceversa, un'isometria trasporta semirette in semirette, campi paralleli in campi paralleli e $R$ in $\bar{R}$. Quindi l'@eq:jac-cartan è anche necessaria. La dimostrazione la usa solo per $Y = Z = \gamma'$, cioè per $R_\gamma$ lungo le semirette.

::: theorem thm:jac-local-isometry (Curvatura costante)
Siano $M$ e $\bar{M}$ della stessa dimensione e con la stessa curvatura costante $k$. Sia $p \in M$, $\bar{p} \in \bar{M}$, e sia $L \colon T_pM \to T_{\bar{p}}\bar{M}$ un'isometria lineare. Per ogni $\rho$ come sopra esiste esattamente un'isometria $\varphi \colon B_\rho(p) \to B_\rho(\bar{p})$ con $\varphi(p) = \bar{p}$ e $d\varphi_p = L$.
:::

::: proof
Per l'@eq:rcur-constant $R(X, Y)Z = k(\langle Y, Z \rangle X - \langle X, Z \rangle Y)$, e la stessa formula vale per $\bar{R}$. Un'isometria lineare $I_q$ conserva i prodotti scalari, quindi l'@eq:jac-cartan vale. Per il @thm:jac-cartan l'applicazione @eq:jac-cartan-map è un'isometria con $d\varphi_p = L$. È l'unica per il @thm:rgeo-isometry-rigidity, poiché una palla è connessa.
:::

Quindi una varietà di curvatura costante $1$, $0$ o $-1$ è localmente isometrica a $S^n$, $\mathbb{R}^n$ o $\mathbb{H}^n$. Per $k = 0$ questo è il @thm:rcur-flat, e per $n = 2$ è il @thm:ccs-minding. Il Capitolo 10 trova tutte le varietà complete di questo tipo.

::: example ex:jac-cartan-product (Quali $L$ sono ammissibili?)
Sia $M = \bar{M} = S^2 \times \mathbb{R}$ e $p = \bar{p}$. La derivata covariante di $R$ è $0$, poiché il tensore è una somma dei tensori dei fattori, e tutti e due hanno curvatura costante. Quindi il trasporto parallelo porta $R$ in $p$ su $R$ in $q$, e l'@eq:jac-cartan vale per ogni $q$ appena vale in $p$. I vettori $X \in T_pM$ con $R(X, \cdot) = 0$ sono i multipli di $\partial_z$. Quindi un'isometria lineare $L$ con l'@eq:jac-cartan in $p$ soddisfa $L\partial_z = \pm\partial_z$, e ogni $L$ di questo tipo è ammissibile. Ogni altra $L$, per esempio una rotazione che cambia la retta di $\partial_z$, dà un'applicazione $\varphi$ che non è un'isometria.
:::

::: pitfall pit:jac-cartan (Numeri uguali non bastano)
Un diffeomorfismo $\varphi$ di superfici con $\bar{K}(\varphi(q)) = K(q)$ per ogni $q$ non è per forza un'isometria. Nel piano ogni diffeomorfismo ha questa proprietà. Il teorema riguarda un'applicazione speciale, l'applicazione dell'@eq:jac-cartan-map.
:::

::: check chk:jac-cartan
1. Scrivi il @thm:jac-cartan per $n = 2$ come condizione sulle funzioni $K$ e $\bar{K}$.
2. Quanti parametri ha la famiglia delle isometrie $\varphi$ nel @thm:jac-local-isometry per $p$ fissato e tutti i $\bar{p}$ vicini a un punto?
3. Perché nella dimostrazione $\exp_p$ deve essere un diffeomorfismo sulla palla?
:::
