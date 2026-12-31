---
title: Isometrie locali e rivestimenti
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/06-hori-coverings.md
source_hash: "1c8491eb"
translator: agent
reviewed_by: ""
---

Sia $F \colon M \to N$ un'isometria locale tra varietà della stessa dimensione $n$. Trasforma geodetiche in geodetiche. Può non essere suriettiva, come mostra l'inclusione del disco unitario aperto nel piano. Lì una geodetica del disco si ferma mentre la sua immagine prosegue. Se $M$ è completa, questo non può accadere.

::: theorem thm:hori-covering (Isometrie locali da varietà complete)
Sia $M$ una varietà riemanniana completa non vuota, sia $N$ una varietà riemanniana connessa e sia $F \colon M \to N$ un'isometria locale. Allora $N$ è completa e $F$ è un rivestimento da $M$ su $N$.
:::

::: proof
*Sollevamenti delle geodetiche.* Sia $x \in M$ e sia $\sigma$ una geodetica di $N$ con $\sigma(0) = F(x)$. Sia $v \in T_xM$ il vettore tale che $dF_x v = \sigma'(0)$. La geodetica $\gamma_v$ è definita per tutti i tempi e $F \circ \gamma_v$ è una geodetica di $N$ con lo stesso punto e la stessa velocità di $\sigma$ in $0$. Quindi $\sigma$ si estende a tutti i tempi, $\sigma = F \circ \gamma_v$, e $\gamma_v$ è l'unico sollevamento di $\sigma$ a geodetica da $x$. Quindi $\exp_{F(x)}$ è definita su tutto $T_{F(x)}N$ e
$$ F(\exp_x v) = \exp_{F(x)}(dF_x v) \qquad (v \in T_xM) . $$ {#eq:hori-lift}

*$N$ è completa e $F$ è suriettiva.* Fissa $x \in M$ e poni $y = F(x)$. Poiché $\exp_y$ è definita su tutto $T_yN$ e $N$ è connessa, il @thm:hori-hopf-rinow si applica con il solo punto $y$. Il teorema dice che $N$ è completa e che ogni punto di $N$ è della forma $\exp_y w$ per qualche $w$. Per l'@eq:hori-lift tale punto è $F(\exp_x v)$ con $dF_x v = w$.

*I fogli.* Sia $q \in N$ e sia $B = \exp_q(B_\varepsilon(0))$ una palla normale. Per $\alpha \in F^{-1}(q)$ sia $U_\alpha = \exp_\alpha(B_\varepsilon(0))$, con la palla $B_\varepsilon(0) \subset T_\alpha M$. Mostriamo che $B$ è uniformemente rivestita con i fogli $U_\alpha$.

*Ogni foglio va su $B$.* Per l'@eq:hori-lift, $F \circ \exp_\alpha = \exp_q \circ \, dF_\alpha$. Su $B_\varepsilon(0)$ il secondo membro è un diffeomorfismo su $B$, poiché $dF_\alpha$ manda la palla in $T_\alpha M$ sulla palla in $T_qN$. Quindi $\exp_\alpha$ è iniettiva su $B_\varepsilon(0)$ e la sua derivata è invertibile lì. Quindi $U_\alpha$ è aperto, $\exp_\alpha \colon B_\varepsilon(0) \to U_\alpha$ è un diffeomorfismo, e allo stesso modo $F \colon U_\alpha \to B$.

*I fogli ricoprono $F^{-1}(B)$.* Sia $F(x) \in B$. Allora $F(x) = \exp_q w$ con $|w| < \varepsilon$. Sia $\sigma(t) = \exp_q((1 - t)w)$ la geodetica da $F(x)$ a $q$. Il suo sollevamento $\tilde{\sigma}$ da $x$ ha l'estremo $\alpha = \tilde{\sigma}(1) \in F^{-1}(q)$. La geodetica $t \mapsto \tilde{\sigma}(1 - t)$ parte da $\alpha$, ha velocità $|w| < \varepsilon$ e arriva in $x$ al tempo $1$. Quindi $x \in U_\alpha$ (@fig:hori-covering).

*I fogli sono disgiunti.* Sia $x \in U_\alpha \cap U_\beta$, quindi $x = \exp_\alpha v = \exp_\beta v'$ con $|v|, |v'| < \varepsilon$. Per l'@eq:hori-lift, $\exp_q(dF_\alpha v) = \exp_q(dF_\beta v')$, quindi $dF_\alpha v = dF_\beta v' = w$. Le geodetiche $\exp_\alpha((1 - t)v)$ e $\exp_\beta((1 - t)v')$ partono tutte e due da $x$ e sono sollevamenti di $\sigma(t) = \exp_q((1 - t)w)$. Esiste un solo sollevamento di questo tipo, quindi i loro estremi coincidono: $\alpha = \beta$.
:::

::: figure fig:hori-covering {fig=g8-hori-covering width=1.0}
Il rivestimento di un toro piatto da parte del piano, nella dimostrazione del @thm:hori-covering. (a) Quattro fogli sopra la palla $B$. Il sollevamento di $\sigma$ da $x$ termina in $\alpha$, quindi $x$ appartiene al foglio $U_\alpha$. (b) La palla $B$ attorno a $q$ e la geodetica $\sigma$ da $F(x)$ a $q$.
:::

::: corollary cor:hori-covering-complete (Rivestimenti di varietà complete)
Sia $\pi \colon \tilde{M} \to M$ un rivestimento e un'isometria locale, con $M$ connessa e $\tilde{M}$ non vuota. Allora $\tilde{M}$ è completa esattamente quando $M$ è completa.
:::

::: proof
Se $\tilde{M}$ è completa, allora lo è anche $M$ per il teorema. Supponi che $M$ sia completa e sia $\tilde{\gamma}$ una geodetica di $\tilde{M}$ con $\tilde{\gamma}(0) = x$. La geodetica $\gamma$ di $M$ che contiene $\pi \circ \tilde{\gamma}$ è definita per tutti i tempi. Per il @cor:covr-path-lifting ha un sollevamento da $x$ definito su $\mathbb{R}$. Questo sollevamento è una geodetica, poiché $\pi$ è un'isometria locale, e si prolunga a $\tilde{\gamma}$.
:::

Quindi il rivestimento universale di una varietà riemanniana compatta è completo, con la metrica della @prop:rmet-covering-metric.

::: example ex:hori-hyperbolic-cylinder (Il cilindro iperbolico)
Per $\lambda > 1$ le applicazioni $z \mapsto \lambda^k z$, $k \in \mathbb{Z}$, sono isometrie del semipiano $\mathbb{H}^2$ con la metrica $(dx^2 + dy^2)/y^2$. Il quoziente $C_\lambda$ è una superficie per la @prop:rmet-covering-metric ed è completa per il @cor:hori-covering-complete. Nelle coordinate $z = e^{s + i\varphi}$ con $s \in \mathbb{R}$ e $0 < \varphi < \pi$ la metrica è
$$ \frac{ds^2 + d\varphi^2}{\sin^2\varphi} , $$ {#eq:hori-cylinder}
e $C_\lambda$ si ottiene identificando $s$ con $s + \log\lambda$. È quindi diffeomorfo a $S^1 \times \mathbb{R}$. La Sezione 6.7 determina la sua geodetica chiusa.
:::

Se $N$ è semplicemente connessa e $M$ è connessa, allora un rivestimento $M \to N$ è un omeomorfismo (@cor:covr-simply-connected-lift). In tal caso $F$ nel @thm:hori-covering è un'isometria. Il Capitolo 8 usa questo fatto per l'applicazione esponenziale di una varietà con curvatura $K \le 0$ e il Capitolo 10 per le varietà complete a curvatura costante.

::: check chk:hori-coverings
1. Perché la dimostrazione usa il @thm:hori-hopf-rinow nella forma con un solo punto?
2. Supponi che $M$ abbia due componenti. La $F$ del teorema può avere un numero diverso di fogli su ognuna?
3. Il teorema vale se $N$ è completa e $M$ non lo è?
:::
