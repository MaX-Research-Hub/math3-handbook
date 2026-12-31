---
title: La dimostrazione
source: content/G8-riemannian-geometry/09-comparison-theorems/05-rtop-proof.md
source_hash: "f5140cd4"
translator: agent
reviewed_by: ""
---

*Piano.* Sia $\ell(t) = d(p, c(t))$ e $y = \mathrm{md}_k \circ \ell$. Dove $\ell$ è liscia, l'@eq:rtop-md-hessian dà $y'' + ky \le 1$. Nel modello vale l'uguaglianza (@eq:rtop-model-ode). Quindi la differenza $w$ delle due funzioni soddisfa $w'' + kw \le 0$, con $w(0) = 0$ e $w'(0) \le 0$, e l'idea di Sturm dà $w \le 0$. Il problema è che $c$ può attraversare il luogo di taglio di $p$. Lì $y$ non è liscia. Ma una funzione liscia la tocca da sopra, e questo basta.

## Una disuguaglianza per funzioni non lisce

Sia $y$ una funzione continua su un intervallo aperto, e siano $k, m \in \mathbb{R}$. Diciamo che $y'' + ky \le m$ *nel senso delle funzioni di supporto* se vale quanto segue per ogni $t_0$ e ogni $\varepsilon > 0$. Esiste una funzione $z$ di classe $C^2$ vicino a $t_0$ tale che
$$ z \ge y , \qquad z(t_0) = y(t_0) , \qquad z''(t_0) + kz(t_0) \le m + \varepsilon . $$ {#eq:rtop-support}
Per una funzione $y$ di classe $C^2$ questa è la disuguaglianza abituale: allora $z - y$ ha un minimo in $t_0$, quindi $y''(t_0) \le z''(t_0)$. Se $h$ è $C^2$ con $h'' + kh = m_1$, allora $y - h$ soddisfa la disuguaglianza con $m - m_1$ al posto di $m$.

::: lemma lem:rtop-minimum (Principio di minimo)
Sia $0 < t_1 < D_k$, e sia $u$ continua su $[0, t_1]$ con $u(0) \ge 0$, $u(t_1) \ge 0$ e $u'' + ku \le 0$ su $(0, t_1)$ nel senso delle funzioni di supporto. Allora $u \ge 0$.
:::

::: proof
Scegli $k_1 > k$ vicino a $k$ e un piccolo $\tau > 0$ con $t_1 + \tau < D_{k_1}$. Allora $s(t) = \mathrm{sn}_{k_1}(t + \tau)$ è positiva su $[0, t_1]$, e $s'' = -k_1 s$. Supponi che $u$ sia negativa da qualche parte. Allora $\frac{u}{s}$ ha un minimo $-\mu < 0$ in un punto $t_0 \in (0, t_1)$. Sia $z$ come nell'@eq:rtop-support per $u$, $t_0$ e $\varepsilon$. Vicino a $t_0$ si ha $z + \mu s \ge u + \mu s \ge 0$, con uguaglianza in $t_0$. Quindi
$$ 0 \le (z + \mu s)''(t_0) \le \varepsilon - kz(t_0) - \mu k_1 s(t_0) = \varepsilon - \mu (k_1 - k) s(t_0) . $$
Per $\varepsilon$ piccolo il secondo membro è negativo. Questa è una contraddizione.
:::

## La distanza lungo una geodetica

::: proposition prop:rtop-support (La funzione distanza lungo una geodetica)
Sia $M$ completa e connessa, $n \ge 2$, $K \ge k$ e $p \in M$. Sia $c \colon [0, b] \to M$ una geodetica di velocità unitaria e sia $\ell(t) = d(p, c(t))$; supponi che $\ell < D_k$. Allora $y = \mathrm{md}_k \circ \ell$ soddisfa $y'' + ky \le 1$ su $(0, b)$ nel senso delle funzioni di supporto.
:::

::: proof
Sia $0 < t_0 < b$ e $\ell_0 = \ell(t_0)$.

*Il caso $\ell_0 = 0$.* Allora $c(t_0) = p$, e $\ell(t) = |t - t_0|$ vicino a $t_0$. Quindi $y(t) = \mathrm{md}_k(t - t_0)$, che è liscia con $y'' + ky = 1$.

*Un punto più vicino.* Sia $\ell_0 > 0$. Sia $\sigma \colon [0, \ell_0] \to M$ una geodetica minima di velocità unitaria da $p$ a $x_0 = c(t_0)$. Sia $0 < \delta < \ell_0$, $p_1 = \sigma(\delta)$ e $r_1 = d(p_1, \cdot)$ (@fig:rtop-support). La geodetica $\sigma$ è minima da $p_1$ a $x_0$. Se $x_0$ fosse il punto di taglio di $p_1$ lungo $\sigma$, allora $p_1$ sarebbe il punto di taglio di $x_0$ lungo $\sigma$ invertita (@exr:svar-cut-symmetric). Ma $\sigma$ invertita è minima fino a $p$, che sta dietro $p_1$. Quindi $x_0$ viene prima del punto di taglio di $p_1$ lungo $\sigma$. Per il @thm:svar-cut-domain $x_0 \notin \operatorname{Cut}(p_1)$, e $r_1$ è liscia vicino a $x_0$.

*La funzione di supporto.* Per la disuguaglianza triangolare $\ell(t) \le \delta + r_1(c(t))$ vicino a $t_0$, con uguaglianza in $t_0$. Quindi $z(t) = \mathrm{md}_k(\delta + r_1(c(t)))$ è liscia vicino a $t_0$, $z \ge y$ e $z(t_0) = y(t_0)$.

*La sua derivata seconda.* Sia $\rho = \ell_0 - \delta = r_1(x_0)$ e $\lambda = (r_1 \circ c)'(t_0) = \langle \operatorname{grad} r_1, c'(t_0) \rangle$. Per il @thm:rtop-hessian $(r_1 \circ c)''(t_0) \le \frac{\mathrm{cs}_k(\rho)}{\mathrm{sn}_k(\rho)} (1 - \lambda^2)$. Quindi
$$ z''(t_0) \le \mathrm{cs}_k(\ell_0) \lambda^2 + \mathrm{sn}_k(\ell_0) \frac{\mathrm{cs}_k(\rho)}{\mathrm{sn}_k(\rho)} (1 - \lambda^2) , $$
e $\mathrm{sn}_k(\ell_0) \, \mathrm{cs}_k(\rho) = \mathrm{cs}_k(\ell_0) \, \mathrm{sn}_k(\rho) + \mathrm{sn}_k(\ell_0 - \rho)$ per la formula di addizione. Con l'@eq:rtop-cs si ottiene
$$ z''(t_0) + kz(t_0) \le \mathrm{cs}_k(\ell_0) + k \, \mathrm{md}_k(\ell_0) + \frac{\mathrm{sn}_k(\delta)}{\mathrm{sn}_k(\ell_0 - \delta)} = 1 + \frac{\mathrm{sn}_k(\delta)}{\mathrm{sn}_k(\ell_0 - \delta)} . $$ {#eq:rtop-error}
L'ultimo termine è il prezzo del punto più vicino. Tende a $0$ con $\delta$.
:::

::: figure fig:rtop-support {fig=g8-rtop-support width=1.0}
(a) Il cilindro piatto $\mathbb{R}^2/(\mathbb{Z} \times \{0\})$, con $p = (0, 0)$ e la geodetica $c(t) = (t, 0.3)$. In $t_0 = \frac12$ incontra il luogo di taglio di $p$ (tratteggiato), e due geodetiche minime conducono a $c(t_0)$. Il punto $p_1$ sta su una delle due. (b) La funzione $y = \frac12 d(p, c(t))^2$ (linea spessa) ha un angolo in $t_0$. Vicino a $t_0$ le funzioni $z$ per $\delta = 0.1$ e $\delta = 0.2$ sono lisce, toccano $y$ in $t_0$ e non sono mai più piccole.
:::

In un punto di taglio l'angolo di $y$ punta verso l'alto, come in figura. Ecco perché esiste un supporto dall'alto. Per $K \le k$ servirebbe un supporto dal basso, e in un punto di taglio non ce n'è.

## La fine della dimostrazione

::: proof (Dimostrazione del @thm:rtop-toponogov)
Per la @sec:rtop-statement basta la parte 1. Siano $p$, $q$, $\gamma$, $c$, $a$, $b$, $\alpha$ come là, e $\ell(t) = d(p, c(t))$. Se $a = 0$, allora $p = q$, e $\ell(b) \le b = \operatorname{side}_k(0, b, \alpha)$. Quindi sia $a > 0$.

*Passo 1. Prima supponi che $a$, $b$ e $\ell$ siano minori di $D_k$.* Sia $y = \mathrm{md}_k \circ \ell$, sia $\hat{y}(t) = \mathrm{md}_k(\operatorname{side}_k(a, t, \alpha))$ e $w = y - \hat{y}$. Per la @prop:rtop-support e per l'@eq:rtop-model-ode si ha $w'' + kw \le 0$ su $(0, b)$ nel senso delle funzioni di supporto, e $w(0) = 0$. Affermiamo che $w \le 0$.

*La pendenza iniziale.* Sia $0 < s < \min(a, \operatorname{inj}(q))$. Allora $q \notin \operatorname{Cut}(\gamma(s))$ (@exr:svar-cut-symmetric). Quindi per $t$ piccolo la funzione $\eta(t) = d(\gamma(s), c(t))$ è liscia, e $\eta'(0) = -\cos\alpha$, poiché il gradiente di $d(\gamma(s), \cdot)$ in $q$ è $-\gamma'(0)$. Il resto di $\gamma$ da $\gamma(s)$ a $p$ ha lunghezza $a - s$. Quindi
$$ \ell(t) \le (a - s) + \eta(t) = a - t \cos\alpha + O(t^2) . $$ {#eq:rtop-initial}
Quindi $y(t) \le \mathrm{md}_k(a) - t \, \mathrm{sn}_k(a) \cos\alpha + O(t^2)$. Per l'@eq:rtop-model-ode esiste una costante $C$ tale che $w(t) \le Ct^2$ per $t$ piccolo.

*Il confronto.* Supponi che $w(t_1) > 0$ per qualche $t_1 \in (0, b]$. Sia $\mu = w(t_1)/\mathrm{sn}_k(t_1) > 0$ e $u = w - \mu \, \mathrm{sn}_k$ su $[0, t_1]$. Allora $u(0) = u(t_1) = 0$ e $u'' + ku \le 0$ nel senso delle funzioni di supporto. Per il @lem:rtop-minimum $u \ge 0$. Quindi $\mu \, \mathrm{sn}_k(t) \le w(t) \le Ct^2$ per $t$ piccolo. Questo è falso, poiché $\mathrm{sn}_k(t) = t + O(t^3)$.

Quindi $\mathrm{md}_k(\ell(b)) \le \mathrm{md}_k(\operatorname{side}_k(a, b, \alpha))$. Poiché $\mathrm{md}_k$ cresce su $[0, D_k]$, questa è la tesi.

*Passo 2. Il caso generale.* Per $k \le 0$ il passo 1 basta. Sia $k > 0$. Per il @thm:svar-bonnet-myers $a \le D_k$ e $\ell \le D_k$, e $b \le D_k$ è un'ipotesi. Sia $0 < k_1 < k$. Allora $K \ge k_1$, e $a$, $b$ e $\ell$ sono minori di $D_{k_1}$. Per il passo 1 e l'@eq:rtop-cosines
$$ \mathrm{md}_{k_1}(\ell(b)) \le \mathrm{md}_{k_1}(a - b) + \mathrm{sn}_{k_1}(a) \, \mathrm{sn}_{k_1}(b) \, (1 - \cos\alpha) . $$
Tutti e due i membri sono continui in $k_1$. Per $k_1 \to k$ ottieni $\mathrm{md}_k(\ell(b)) \le \mathrm{md}_k(\operatorname{side}_k(a, b, \alpha))$, e la tesi segue come prima.
:::

La dimostrazione usa che $\gamma$ è minima solo per $\ell(0) = a$ nell'@eq:rtop-initial, e per $a \le D_k$ se $k > 0$.

::: check chk:rtop-proof
1. Dove la dimostrazione usa $n \ge 2$?
2. Sia $u$ continua su $\mathbb{R}$ con $u'' \le 0$ nel senso delle funzioni di supporto. Dimostra con il @lem:rtop-minimum che $u$ è concava.
3. Nella @prop:rtop-support, perché non si prende $z = \mathrm{md}_k(d(p, c(t)))$ stessa in ogni $t_0$?
:::
