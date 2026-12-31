---
title: Il teorema di Gauss-Bonnet globale
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/03-ggb-theorem.md
source_hash: "9a5d4b02"
translator: agent
reviewed_by: ""
---

Taglia la sfera unitaria nei quattro triangoli del tetraedro. Ogni triangolo $T$ ha lati geodetici, e per il @thm:lgb-gauss-bonnet i suoi tre angoli esterni $\theta_1, \theta_2, \theta_3$ soddisfano $\iint_T K\,dA + \theta_1 + \theta_2 + \theta_3 = 2\pi$. In ogni vertice si incontrano tre triangoli, e ognuno di essi ha lì l'angolo interno $\frac{2\pi}{3}$, quindi ogni angolo esterno è $\frac{\pi}{3}$. Quindi ogni triangolo ha $\iint_T K\,dA = 2\pi - \pi = \pi$, e i quattro triangoli insieme danno $4\pi$, l'area della sfera. Hanno fatto tutto gli angoli nei vertici: attorno a ogni vertice la loro somma è $2\pi$. La dimostrazione del teorema globale è questo conteggio, fatto per una triangolazione qualsiasi. La @fig:ggb-proof mostra i due fatti che lo rendono possibile.

::: figure fig:ggb-proof {fig=g3-ggb-proof width=1.0}
Cinque triangoli di una triangolazione attorno a un vertice interno $\mathbf{v}$, disegnati nel piano. I triangoli $T_1$ e $T_2$ hanno in comune lo spigolo da $\mathbf{v}$ a $\mathbf{p}_1$. Ognuno ha il suo bordo orientato positivamente, con il triangolo alla sua sinistra. Lungo lo spigolo comune le due frecce puntano in versi opposti, quindi gli integrali di $\kappa_g$ lungo lo spigolo si cancellano. Gli archi in $\mathbf{v}$ segnano gli angoli interni dei cinque triangoli, che riempiono il giro completo $2\pi$.
:::

## Il teorema per una regione

Nel teorema seguente, $\int_{C_i} \kappa_g\,ds$ è la somma degli integrali della curvatura geodetica lungo i lati di $C_i$, e $\theta_1, \dots, \theta_m$ sono gli angoli esterni in tutti i vertici di tutte le curve $C_i$.

::: theorem thm:ggb-gauss-bonnet-region (Il teorema di Gauss-Bonnet per una regione)
Sia $R$ una regione regolare di una superficie orientata $S$, con curve di bordo orientate positivamente $C_1, \dots, C_n$ e angoli esterni $\theta_1, \dots, \theta_m$ nei loro vertici. Sia $\mathcal{T}$ una triangolazione di $R$. Allora
$$ \sum_{i=1}^{n} \int_{C_i} \kappa_g\,ds + \iint_R K\,dA + \sum_{l=1}^{m} \theta_l = 2\pi\chi(\mathcal{T}) . $$ {#eq:ggb-gauss-bonnet-region}
:::

::: proof
Siano $T_1, \dots, T_F$ i triangoli. Ogni $T_j$ è una regione semplice, con tre angoli esterni $\theta_{j1}, \theta_{j2}, \theta_{j3}$. Per il @thm:lgb-gauss-bonnet,
$$ \int_{\partial T_j} \kappa_g\,ds + \iint_{T_j} K\,dA + \sum_{k=1}^{3} \theta_{jk} = 2\pi , $$
dove $\partial T_j$ è il bordo orientato positivamente di $T_j$. Sommiamo queste $F$ uguaglianze e guardiamo una per volta le tre somme al primo membro.

Gli integrali di $K$. Due triangoli si incontrano al più lungo uno spigolo, e uno spigolo ha area $0$. Quindi $\sum_j \iint_{T_j} K\,dA = \iint_R K\,dA$.

Gli integrali di $\kappa_g$. Sia $e$ uno spigolo che non sta sul bordo di $R$. Per la condizione 3 della @def:ggb-triangulation è uno spigolo di esattamente due triangoli, e lo percorrono in versi opposti (@sec:ggb-triangulations). Se $\boldsymbol{\alpha}(s)$ percorre $e$ con la lunghezza d'arco $s \in [0, \ell]$, allora $\tilde{\boldsymbol{\alpha}}(s) = \boldsymbol{\alpha}(\ell - s)$ lo percorre in senso inverso, con $\tilde{\boldsymbol{\alpha}}' = -\boldsymbol{\alpha}'$ e $\tilde{\boldsymbol{\alpha}}'' = \boldsymbol{\alpha}''$. Per l'@eq:lgb-algebraic la curvatura geodetica $\boldsymbol{\alpha}'' \cdot (\mathbf{N} \times \boldsymbol{\alpha}')$ cambia segno. Quindi i due integrali lungo $e$ si cancellano. Uno spigolo che sta sul bordo di $R$ è uno spigolo di esattamente un triangolo. Questo triangolo sta in $R$ e alla sinistra del suo bordo, quindi lo percorre nel verso del bordo orientato positivamente di $R$. Questi spigoli formano le curve $C_i$, quindi la somma di tutti gli integrali di $\kappa_g$ è $\sum_i \int_{C_i} \kappa_g\,ds$.

Gli angoli. Sia $\iota_{jk} = \pi - \theta_{jk}$ l'angolo interno del triangolo, e raggruppiamo questi angoli per vertice. Chiamiamo vertice interno un vertice dentro $R$ e vertice di bordo un vertice su una curva $C_i$. Siano $V_i$ e $V_b$ i loro numeri. In un vertice interno $\mathbf{p}$ i triangoli che hanno il vertice $\mathbf{p}$ coprono un intorno di $\mathbf{p}$, e i loro spigoli escono da $\mathbf{p}$ in direzioni diverse di $T_{\mathbf{p}}S$. Quindi i loro angoli interni in $\mathbf{p}$ hanno somma $2\pi$. In un vertice di bordo i triangoli riempiono l'angolo fra i due spigoli di bordo dalla parte di $R$. Questo angolo è $\pi - \theta$, dove $\theta$ è l'angolo esterno della curva di bordo in quel punto, e $\theta = 0$ se il punto non è un vertice della curva di bordo. Un vertice di una curva $C_i$ è sempre un vertice di $\mathcal{T}$, poiché uno spigolo di un triangolo è di classe $C^2$ e non può passare per un punto angoloso. Quindi
$$ \sum_{j, k} \iota_{jk} = 2\pi V_i + \pi V_b - \sum_{l=1}^{m} \theta_l , \qquad \sum_{j, k} \theta_{jk} = 3\pi F - 2\pi V_i - \pi V_b + \sum_{l=1}^{m} \theta_l . $$
Ora contiamo le coppie formate da un triangolo e uno dei suoi spigoli. Ce ne sono $3F$, e per la condizione 3 anche $2E_i + E_b$, dove $E_i$ e $E_b$ sono i numeri degli spigoli interni e degli spigoli di bordo. Su ogni curva chiusa $C_i$ vertici e spigoli si alternano, quindi $E_b = V_b$. Quindi
$$ 3\pi F = 2\pi E_i + \pi E_b = 2\pi E - \pi E_b = 2\pi E - \pi V_b , $$
e
$$ \sum_{j, k} \theta_{jk} = 2\pi E - 2\pi V_b - 2\pi V_i + \sum_{l=1}^{m} \theta_l = 2\pi E - 2\pi V + \sum_{l=1}^{m} \theta_l . $$

Quindi la somma delle $F$ uguaglianze è
$$ \sum_{i=1}^{n} \int_{C_i} \kappa_g\,ds + \iint_R K\,dA + 2\pi E - 2\pi V + \sum_{l=1}^{m} \theta_l = 2\pi F , $$
cioè l'@eq:ggb-gauss-bonnet-region.
:::

Nel primo membro dell'@eq:ggb-gauss-bonnet-region $\mathcal{T}$ non compare. Se $R$ è una regione semplice, il primo membro vale $2\pi$ per il teorema locale, quindi ogni triangolazione di una regione semplice ha $\chi = 1$.

## Il teorema per una superficie compatta

::: theorem thm:ggb-gauss-bonnet (Il teorema di Gauss-Bonnet globale)
Sia $S$ una superficie compatta orientata, e sia $\mathcal{T}$ una triangolazione di $S$. Allora
$$ \iint_S K\,dA = 2\pi\chi(\mathcal{T}) . $$ {#eq:ggb-gauss-bonnet}
:::

::: proof
È il @thm:ggb-gauss-bonnet-region con $R = S$, che ha $n = 0$ curve di bordo e $m = 0$ vertici di bordo.
:::

L'@eq:ggb-gauss-bonnet è il **teorema di Gauss-Bonnet globale**. Il suo primo membro è la curvatura totale della @def:gcv-total-curvature, un numero calcolato dalla forma di $S$. Il suo secondo membro è $2\pi$ volte un intero che abbiamo trovato contando.

::: example ex:ggb-ellipsoid (L'ellissoide)
Sia $S$ l'ellissoide $x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$. La proiezione radiale $\mathbf{p} \mapsto \mathbf{p}/\lVert \mathbf{p} \rVert$ manda $S$ sulla sfera unitaria, e la sua inversa manda i quattro triangoli del tetraedro su $S^2$ in quattro triangoli su $S$ che formano una triangolazione con $\chi = 2$. Quindi $\iint_S K\,dA = 4\pi$ per ogni $a, b, c > 0$. Un ellissoide allungato ha un $K$ grande vicino alle due estremità e un $K$ piccolo lungo la parte centrale, e le due parti danno sempre $4\pi$.
:::

::: example ex:ggb-torus-check (Il toro)
Per il toro di rotazione la griglia della @sec:ggb-triangulations ha $\chi = 0$, quindi $\iint K\,dA = 0$. È la @prop:gcv-torus-total, che il Capitolo 6 ha ricavato dall'integrale $\int_0^{2\pi} \cos v\,dv = 0$. La metà esterna del toro, con $K > 0$, e la metà interna, con $K < 0$, hanno curvature totali $4\pi$ e $-4\pi$.
:::

::: example ex:ggb-region-worked (Un esempio svolto: una fascia e una calotta)
Sia $S^2$ la sfera unitaria con la normale esterna, e, con la latitudine $v$, sia $R$ la fascia $v_1 \le v \le v_2$, con $-\frac{\pi}{2} < v_1 < v_2 < \frac{\pi}{2}$. Le sue curve di bordo non hanno vertici. La fascia sta a nord del parallelo inferiore, quindi questo è percorso verso est (@sec:ggb-triangulations), e per l'@ex:lgb-latitude ha $\kappa_g = \tan v_1$ e lunghezza $2\pi\cos v_1$. Il parallelo superiore è percorso verso ovest, e il segno cambia: $\kappa_g = -\tan v_2$, con lunghezza $2\pi\cos v_2$. L'area della fascia è $2\pi(\sin v_2 - \sin v_1)$. Il primo membro dell'@eq:ggb-gauss-bonnet-region è
$$ 2\pi\sin v_1 - 2\pi\sin v_2 + 2\pi(\sin v_2 - \sin v_1) = 0 , $$
quindi ogni triangolazione della fascia ha $\chi = 0$, come nella parte 4 dell'@ex:ggb-chi-values. La calotta $v \ge v_1$ è una regione semplice, e il suo primo membro è $2\pi\sin v_1 + 2\pi(1 - \sin v_1) = 2\pi$, quindi $\chi = 1$. La sfera è la calotta $v \ge v_1$ insieme alla calotta $v \le v_1$, e i loro due bordi sono lo stesso parallelo, percorso in versi opposti. I termini con $\kappa_g$ si cancellano, e $1 + 1 = 2$.
:::

::: pitfall pit:ggb-orientation-boundary
Il segno di ogni integrale di $\kappa_g$ dipende dal verso in cui percorriamo la curva di bordo, e una regione con due curve di bordo le percorre in versi opposti, visti dall'esterno. Se percorriamo verso est tutti e due i paralleli della fascia, il primo membro diventa $4\pi\sin v_2$, che per quasi tutti i valori di $v_2$ non è un multiplo di $2\pi$. La regola è quella della @def:ggb-regular-region: la regione sta alla sinistra di ognuna delle sue curve di bordo.
:::

::: check chk:ggb-theorem
1. L'emisfero superiore della sfera unitaria viene tagliato in quattro triangoli dall'equatore, diviso da quattro punti, e da quattro quarti di meridiano dal polo nord. Trova $V$, $E$ e $F$, e verifica l'@eq:ggb-gauss-bonnet-region.
2. Una superficie compatta $S$ ha una triangolazione con $V = 10$, $E = 30$ e $F = 20$. Quanto vale $\iint_S K\,dA$?
3. Una regione regolare $R$ su una superficie con $K = 0$ ha curve di bordo geodetiche senza vertici. Quanto può valere $\chi(\mathcal{T})$?
:::
