---
title: "La formula di d'Alembert"
source: content/N9-partial-differential-equations/06-wave-equation/02-pwv-dalembert.md
source_hash: "b6480a16"
translator: agent
reviewed_by: ""
---

## Esistenza, unicità e dipendenza dai dati

Cerchiamo $F$ e $G$ nell'@eq:pwv-two-waves che si adattino ai dati su una corda infinita. Per $t = 0$ serve $F + G = g$ e $c(F' - G') = h$. La seconda condizione dà $F - G = \frac1c H$ con $H$ una primitiva di $h$. Quindi $F = \frac12 g + \frac{1}{2c} H$ e $G = \frac12 g - \frac{1}{2c} H$. La somma delle due onde è la formula del teorema che segue.

::: theorem thm:pwv-dalembert (Formula di d'Alembert)
Sia $c > 0$, $g \in C^2(\mathbb{R})$ e $h \in C^1(\mathbb{R})$. Poni
$$ u(x, t) = \frac{g(x + ct) + g(x - ct)}{2} + \frac{1}{2c} \int_{x - ct}^{x + ct} h(y) \, dy . $$ {#eq:pwv-dalembert}

1. La funzione $u$ è di classe $C^2$ su $\mathbb{R}^2$ e risolve $u_{tt} = c^2 u_{xx}$ con $u(x, 0) = g(x)$ e $u_t(x, 0) = h(x)$.
2. Sia $T > 0$. Su $\mathbb{R} \times [0, T]$ non esiste un'altra soluzione di classe $C^2$ con questi dati.
3. Sia $\tilde u$ la soluzione per i dati $\tilde g \in C^2(\mathbb{R})$ e $\tilde h \in C^1(\mathbb{R})$. Allora per $0 \le t \le T$ e per ogni $x$
$$ |u(x, t) - \tilde u(x, t)| \le \sup_{\mathbb{R}} |g - \tilde g| + T \sup_{\mathbb{R}} |h - \tilde h| . $$ {#eq:pwv-stability}
:::

::: lean thm:pwv-dalembert
:::

L'@eq:pwv-dalembert è la **formula di d'Alembert**. N8 contiene la formula per $c = 1$ (@prop:fpde-dalembert). Qui sono nuove la stima su $[0, T]$ e, più avanti, dati solo continui.

::: proof
*Parte 1.* Le funzioni $F$ e $G$ sopra sono di classe $C^2$, poiché $H' = h$ è di classe $C^1$. Quindi $u = F(x + ct) + G(x - ct)$ è di classe $C^2$ e risolve l'equazione. Per $t = 0$ vale $u = F + G = g$ e $u_t = c(F' - G') = H' = h$.

*Parte 2.* Sia $w$ la differenza di due soluzioni. È di classe $C^2$ su $\mathbb{R} \times [0, T]$ e risolve l'equazione con $w = w_t = 0$ per $t = 0$. La funzione $v = w_t + cw_x$ è di classe $C^1$ e per l'@eq:pwv-factors vale $v_t - cv_x = 0$. Quindi la derivata di $s \mapsto v(x + ct - cs, s)$ è $0$ su $[0, t]$, e
$$ v(x, t) = v(x + ct, 0) = w_t(x + ct, 0) + cw_x(x + ct, 0) = 0 . $$
Perciò $w_t + cw_x = 0$. Ora la derivata di $s \mapsto w(x - ct + cs, s)$ è $0$, e $w(x, t) = w(x - ct, 0) = 0$.

*Parte 3.* Per linearità $u - \tilde u$ è data dall'@eq:pwv-dalembert con $g - \tilde g$ e $h - \tilde h$. La media di due valori è al più l'estremo superiore. L'intervallo di integrazione ha lunghezza $2ct$, quindi il secondo termine è al più $\frac{2ct}{2c} \sup|h - \tilde h|$, e $t \le T$.
:::

La dimostrazione dell'unicità risale lungo due rette fino a $t = 0$. Usa la soluzione solo vicino a queste rette, quindi non richiede nessuna condizione sulla crescita di $u$ per $|x|$ grande. Il fattore $T$ nella parte 3 è necessario: per $g = 0$ e $h = 1$ la soluzione è $u = t$.

::: example ex:pwv-initial-speed (La velocità iniziale 1 su un intervallo)
Sia $c = 1$ e $g = 0$, e sia $h = 1$ su $[-1, 1]$ e $h = 0$ altrove. La formula dà la metà della lunghezza della parte di $[x - t, x + t]$ che cade in $[-1, 1]$. Per $t < 1$ questo dà $u = t$ nella parte centrale $|x| \le 1 - t$. Per $t \ge 1$ vale
$$ u(x, t) = \begin{cases} 1 & \text{se } |x| \le t - 1 , \\ \frac12 (1 + t - |x|) & \text{se } t - 1 \le |x| \le t + 1 , \\ 0 & \text{se } |x| \ge t + 1 . \end{cases} $$
Per esempio $u(3, 2) = 0$, $u(3, 3) = \frac12$ e $u(3, 4) = 1$. La corda in $x = 3$ è a riposo fino al tempo $2$, si muove verso l'alto fino al tempo $4$, e poi resta all'altezza $1$. Non torna indietro. Dopo il passaggio dell'onda, l'altezza è $\frac12 \int_{\mathbb{R}} h$.
:::

## Dati non regolari

La velocità $h$ in questo esempio ha un salto, e la forma di una corda pizzicata ha un punto angoloso. Il teorema non copre dati di questo tipo. In che senso la formula dà una soluzione per questi dati?

::: proposition prop:pwv-generalized (Dati continui) {lean="none: Mathlib has no weak or generalized solutions of the wave equation with continuous data"}
Siano $g$ e $h$ continue su $\mathbb{R}$, e sia $u$ data dall'@eq:pwv-dalembert per $t \ge 0$.

1. Siano $g_k \in C^2(\mathbb{R})$ e $h_k \in C^1(\mathbb{R})$ con $g_k \to g$ e $h_k \to h$ uniformemente su ogni intervallo limitato. Allora le soluzioni $u_k$ relative a questi dati tendono a $u$ uniformemente su ogni sottoinsieme limitato di $\mathbb{R} \times [0, \infty)$.
2. Questi $g_k$ e $h_k$ esistono.
:::

::: proof
Per un punto con $|x| \le R$ e $0 \le t \le T$ la formula usa i dati solo su $I = [-R - cT, R + cT]$. Come nella parte 3 del teorema, $|u_k - u| \le \max_I |g_k - g| + T \max_I |h_k - h|$ in questi punti, e questo tende a $0$. Per la parte 2 sia $g_k(x)$ la media doppia $k^2 \int_0^{1/k} \int_0^{1/k} g(x + y + z) \, dy \, dz$ e $h_k(x) = k \int_0^{1/k} h(x + y) \, dy$. Queste funzioni sono di classe $C^2$ e $C^1$. Convergono uniformemente sugli intervalli limitati, poiché $g$ e $h$ sono uniformemente continue sugli intervalli compatti.
:::

Quindi $u$ è un limite di soluzioni e non dipende dal modo in cui si regolarizzano i dati. Chiamiamo $u$ la *soluzione generalizzata* per i dati $g$ e $h$. È continua e coincide con $g$ per $t = 0$, ma può non avere le derivate che compaiono nell'equazione. Anche $u_t(x, 0) = h(x)$ può non valere in un punto angoloso di $g$, poiché $\frac{1}{2t}\big( g(x + ct) + g(x - ct) - 2g(x) \big)$ può non tendere a $0$. Se $h$ è limitata con un numero finito di salti, gli integrali convergono comunque per opportune $h_k$ limitate, e useremo lo stesso nome.

## Dominio di dipendenza e dominio di influenza

::: definition def:pwv-domains (Dominio di dipendenza, dominio di influenza)
Sia $t > 0$. Il **dominio di dipendenza** del punto $(x, t)$ è l'intervallo $[x - ct, x + ct]$ della retta $t = 0$. Il **dominio di influenza** di un insieme $K \subseteq \mathbb{R}$ della retta $t = 0$ è l'insieme di tutti gli $(x, t)$ con $t \ge 0$ e $|x - y| \le ct$ per qualche $y \in K$.
:::

::: lean def:pwv-domains
:::

La @fig:pwv-domains mostra entrambi. Il valore $u(x, t)$ dipende solo dai dati nel dominio di dipendenza. Se $g$ e $h$ sono $0$ fuori da $K$, allora $u = 0$ fuori dal dominio di influenza di $K$. Nessun segnale è più veloce di $c$.

::: figure fig:pwv-domains {fig=n9-pwv-domains width=0.95}
La velocità è $c = 1$. (a) Il dominio di dipendenza di $(3, 2)$ è $[1, 5]$. (b) Il dominio di influenza di $[1, 2]$ è compreso tra le rette $x = 1 - t$ e $x = 2 + t$.
:::

Il triangolo nella parte (a) appartiene al punto $(3, 2)$ in un senso più forte. Per ogni suo punto il dominio di dipendenza è contenuto in $[1, 5]$. Quindi i dati su $[1, 5]$ determinano $u$ in tutto il triangolo.

## La regola del parallelogramma

::: proposition prop:pwv-parallelogram (Regola del parallelogramma) {lean="none: needs the general solution F(x + ct) + G(x - ct) of the wave equation on an open set, which Mathlib does not have"}
Sia $W \subseteq \mathbb{R}^2$ aperto e $u \in C^2(W)$. Allora $u$ risolve $u_{tt} = c^2 u_{xx}$ su $W$ se e solo se
$$ u(x, t) + u\big( x + c(\alpha - \beta), \, t + \alpha + \beta \big) = u(x + c\alpha, \, t + \alpha) + u(x - c\beta, \, t + \beta) $$ {#eq:pwv-parallelogram}
per ogni $\alpha, \beta > 0$ e per ogni $(x, t)$ tale che il parallelogramma chiuso con questi quattro vertici sia contenuto in $W$.
:::

I lati del parallelogramma sono tratti delle rette $x \pm ct = \text{const}$, come nella @fig:pwv-parallelogram. Per $u = F(x + ct)$ due coppie di vertici hanno lo stesso valore e la regola vale. Lo stesso vale per $G(x - ct)$. L'@exr:pwv-parallelogram chiede la dimostrazione di entrambe le implicazioni.

::: figure fig:pwv-parallelogram {fig=n9-pwv-parallelogram width=0.6}
La regola dell'@eq:pwv-parallelogram per $c = 1$, $(x, t) = (2, 0.5)$, $\alpha = 1.5$ e $\beta = 1$. La somma dei valori nei due punti pieni è uguale alla somma nei due punti vuoti.
:::

Nella regola non compare nessuna derivata, quindi una funzione solo continua può soddisfarla. Le soluzioni generalizzate la soddisfano: la regola vale per le $u_k$, e si conserva nel passaggio al limite. La useremo di nuovo per lo schema leapfrog.

::: check chk:pwv-dalembert
1. Sia $c = 2$, $g(x) = x^2$ e $h(x) = x$. Trova $u$ e verifica l'equazione e i dati.
2. I dati sono $0$ fuori da $[-1, 1]$, e $c = 1$. A quali tempi la corda può muoversi in $x = 10$, se $h = 0$? E se $h \ne 0$?
3. I dati $g$ di due problemi differiscono per al più $0.01$, e i dati $h$ per al più $0.02$. Di quanto possono differire le soluzioni al tempo $5$?
:::
