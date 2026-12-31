---
title: Regolare e liscio
source: content/G13-schemes/10-smooth-morphisms/07-smo-regular.md
source_hash: "63617c6c"
translator: agent
reviewed_by: ""
---

## Schemi regolari

Una varietà su un campo algebricamente chiuso è liscia in un punto se il suo spazio tangente ha la dimensione giusta (@def:tspc-smooth). Ci sono due modi per dire questo per uno schema. Uno di essi non menziona una base.

::: definition def:smo-regular (Schema regolare)
Uno schema localmente noetheriano $X$ è *regolare* in un punto $x$ se $\mathcal{O}_{X,x}$ è un anello locale regolare (@def:rlr-regular-local). È uno **schema regolare** se è regolare in ogni punto.
:::

::: lean def:smo-regular
:::

Quindi $\operatorname{Spec} A$ è regolare esattamente quando $A$ è un anello regolare (@def:rlr-regular-ring). Per un teorema di Serre, i punti chiusi bastano su uno schema noetheriano. A7 enuncia questo teorema senza dimostrazione (@sec:rlr-regular-rings) e noi non lo usiamo.

Gli schemi $\operatorname{Spec}\mathbb{Z}$, $\mathbb{A}^n_{\mathbb{Z}}$ e $\mathbb{A}^n_k$ sono regolari (@prop:rlr-polynomial). «Regolare» è una proprietà dello schema $X$. «Liscio» è una proprietà di un morfismo $X \to S$. Su un campo puoi confrontarle, con il numero $\operatorname{rk}_x\Omega_{X/k} = \dim_{\kappa(x)}\Omega_{X/k} \otimes \kappa(x)$.

::: theorem thm:smo-regular (Liscio e regolare su un campo) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema localmente di tipo finito su un campo $k$, e sia $x \in X$.

1. Vale
$$ \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa(x) \le \operatorname{rk}_x\Omega_{X/k} . $$ {#eq:smo-jacobian-criterion}
L'uguaglianza vale esattamente quando $X$ è liscio su $k$ in $x$. Allora i due membri sono la dimensione relativa in $x$.
2. Se $X$ è liscio su $k$ in $x$, allora $X$ è regolare in $x$.
3. Se $k$ è perfetto e $X$ è regolare in $x$, allora $X$ è liscio su $k$ in $x$.
:::

::: proof
Puoi prendere $X = \operatorname{Spec} P/J$ con $P = k[x_1, \dots, x_n]$. Sia $\mathfrak{q} \supseteq J$ il primo di $x$ in $P$, e sia $R = P_{\mathfrak{q}}$ con l'ideale massimale $\mathfrak{m}$ e $\kappa = \kappa(x)$. L'anello $R$ è regolare (@prop:rlr-polynomial). La sua dimensione è $n - \operatorname{trdeg}_k\kappa$ (@prop:mph-dimension). Per $f \in \mathfrak{m}$ sia $D(f) \in \kappa^n$ il vettore dei valori di $\partial f/\partial x_i$ in $x$. La regola del prodotto mostra che $D$ è $0$ su $\mathfrak{m}^2$, e che $D : \mathfrak{m}/\mathfrak{m}^2 \to \kappa^n$ è $\kappa$-lineare.

*Parte 1.* Sia $\rho$ la dimensione dello spazio generato da tutti i $D(f)$ con $f \in J$. Per la @prop:smo-jacobian si ha $\operatorname{rk}_x\Omega_{X/k} = n - \rho$. Scegli $f_1, \dots, f_\rho \in J$ tali che i vettori $D(f_i)$ siano linearmente indipendenti. Allora le classi degli $f_i$ in $\mathfrak{m}/\mathfrak{m}^2$ sono anch'esse linearmente indipendenti. Per la @prop:rlr-quotient l'anello $R' = R/(f_1, \dots, f_\rho)$ è regolare di dimensione $n - \operatorname{trdeg}_k\kappa - \rho$. L'anello $\mathcal{O}_{X,x} = R/JR$ è un quoziente di $R'$. Questo dimostra la disuguaglianza.

Supponi che valga l'uguaglianza. L'anello $R'$ è un dominio (@thm:rlr-domain), e un quoziente proprio di un dominio locale di dimensione finita ha dimensione minore. Quindi $\mathcal{O}_{X,x} = R'$, cioè $JR = (f_1, \dots, f_\rho)R$. Poiché $J$ è finitamente generato, $J$ e $(f_1, \dots, f_\rho)$ coincidono dopo aver invertito qualche $h \in P \setminus \mathfrak{q}$. Intorno a $x$ lo schema $X$ è quindi un pezzo aperto di $\operatorname{Spec} P/(f_1, \dots, f_\rho)$, e un minore $\rho \times \rho$ non è $0$ in $x$. Per il @lem:smo-minor lo schema $X$ è liscio in $x$ di dimensione relativa $n - \rho$.

Viceversa, sia $X$ liscio in $x$. Allora puoi prendere una presentazione standard, $J = (f_1, \dots, f_r)$, con un minore $r \times r$ diverso da $0$ in $x$. Quindi $\rho = r$, gli elementi $f_1, \dots, f_r$ sono una scelta come quella di prima, e $\mathcal{O}_{X,x} = R'$. Quindi vale l'uguaglianza.

*Parte 2.* Nell'ultimo passaggio $\mathcal{O}_{X,x} = R'$ è regolare.

*Parte 3.* Applica l'@eq:smo-second a $k \to \mathcal{O}_{X,x} \to \kappa$, e scrivi $\mathfrak{m}_x$ per l'ideale massimale di $\mathcal{O}_{X,x}$. La successione $\mathfrak{m}_x/\mathfrak{m}_x^2 \to \kappa \otimes \Omega_{X/k} \to \Omega_{\kappa/k} \to 0$ è esatta. Il primo spazio ha dimensione $\dim\mathcal{O}_{X,x}$, poiché $X$ è regolare in $x$. L'ultimo ha dimensione $\operatorname{trdeg}_k\kappa$ per la @prop:smo-fields, poiché $k$ è perfetto. Quindi $\operatorname{rk}_x\Omega_{X/k} \le \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa$. Con la parte 1 ottieni l'uguaglianza, e $X$ è liscio in $x$.
:::

La parte 1 è il criterio jacobiano su un campo qualsiasi, in un punto qualsiasi. Sia $k$ algebricamente chiuso e $X$ una varietà con un punto chiuso $p$. Allora $\kappa(p) = k$, e $\Omega_{X/k} \otimes \kappa(p)$ è il duale di $T_pX$, per l'@eq:smo-universal con $M = \kappa(p)$ e il @thm:tspc-cotangent. Quindi $X$ è liscio in $p$ nel senso di questo capitolo esattamente quando $\dim T_pX = \dim\mathcal{O}_{X,p}$. Questa è la @def:tspc-smooth.

## Regolare ma non liscio

::: example ex:smo-regular-not-smooth (Due schemi su $\mathbb{F}_p(t)$)
Sia $k = \mathbb{F}_p(t)$. Il polinomio $x^p - t$ è irriducibile su $k$ (A5, @ex:sepn-xp-t).

1. Sia $X = \operatorname{Spec} k[x]/(x^p - t)$. Questo è lo spettro del campo $K = k(t^{1/p})$, quindi $X$ è regolare di dimensione $0$. Ma $\Omega_{X/k} = K\,dx$ ha rango $1$. Quindi $X$ non è liscio su $k$.
2. Sia $p$ dispari e $X = \operatorname{Spec} k[x, y]/(f)$ con $f = y^2 - x^p + t$. Questo polinomio in $y$ è irriducibile per il criterio di Eisenstein con l'elemento primo $x^p - t$ di $k[x]$, quindi $X$ è integro. Le derivate di $f$ sono $0$ e $2y$. Quindi $X$ è liscio in ogni punto con $y \neq 0$, anche nel suo punto generico, e lì è regolare. Per $y = 0$ si ha $x^p = t$. Questo è un punto chiuso $z$ con $\kappa(z) = k(t^{1/p})$. Lì $\operatorname{rk}_z\Omega_{X/k} = 2$, e $X$ ha dimensione $1$. Quindi $X$ non è liscio in $z$.

    Sia $R$ l'anello locale del piano in $z$. Il suo ideale massimale $\mathfrak{m}$ è generato da $y$ e $x^p - t$, e $\dim R = 2$. Quindi questi due elementi sono una base di $\mathfrak{m}/\mathfrak{m}^2$. Si ha $f = y^2 - (x^p - t) \notin \mathfrak{m}^2$. Per il @cor:rlr-hypersurface l'anello $\mathcal{O}_{X,z} = R/(f)$ è regolare. Quindi $X$ è regolare in ogni punto.
:::

Il campo di base è la ragione. Su $k' = k(s)$ con $s^p = t$ il primo schema diventa $(x - s)^p = 0$, e il secondo diventa $y^2 = (x - s)^p$. Il primo non è ridotto, e il secondo ha un punto singolare in $(s, 0)$. La liscezza sopravvive a ogni cambio di base (@prop:smo-permanence), la regolarità no. La @fig:smo-regular confronta quattro casi.

::: figure fig:smo-regular {fig=g13-smo-regular width=0.95}
Quattro schemi su un campo perfetto e su $\mathbb{F}_p(t)$, con $p$ dispari. Le colonne indicano se lo schema è regolare, se è liscio, e che cosa diventa sulla chiusura algebrica del campo di base.
:::

Nei due esempi prendi ora $t$ come coordinata su $\mathbb{F}_p$. Il primo dà la retta con coordinata $x$, e $t = x^p$. Nel secondo l'equazione $t = x^p - y^2$ descrive il piano affine con coordinate $x$ e $y$, che è liscio su $\mathbb{F}_p$. Ma la proiezione sulla retta $t$ non è liscia in nessun punto della curva $y = 0$, e questa curva viene mandata sulla retta $t$. In caratteristica $0$ questo non può accadere per un'applicazione da una varietà liscia (G7, @thm:tspc-generic-smooth).

::: check chk:smo-regular
1. $\operatorname{Spec}\mathbb{Z}[x]/(x^2 - 5)$ è regolare nel punto sopra $2$? Lì è liscio su $\mathbb{Z}$?
2. Sia $X$ liscio su $k$. Dimostra che $X$ è ridotto, e che $X$ è integro se è anche connesso e noetheriano. Usa il @thm:rlr-domain.
3. Sia $k = \mathbb{F}_2(t)$. In quale punto la curva $y^2 = x^3 + tx$ non è liscia su $k$? Dimostra che lì è regolare.
4. In quale punto la dimostrazione della parte 3 del @thm:smo-regular non funziona per $x^p = t$?
:::
