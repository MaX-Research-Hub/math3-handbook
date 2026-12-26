---
title: Le soluzioni entropiche di Kružkov
source: content/N9-partial-differential-equations/10-conservation-laws/04-pcs-entropy.md
source_hash: "2511a498"
translator: agent
reviewed_by: ""
---

La condizione dell'@eq:pcs-down riguarda salti lungo curve regolari. Abbiamo bisogno di una condizione che abbia senso per ogni $u$ limitata e misurabile. Nasce da un piccolo effetto che la legge trascura.

## L'origine: una piccola viscosità

I fluidi reali hanno attrito, e gli automobilisti guardano avanti e reagiscono alla variazione della densità. Il termine più semplice di questo tipo è $\varepsilon u_{xx}$ con un piccolo $\varepsilon > 0$:
$$ u_t + f(u)_x = \varepsilon u_{xx} . $$ {#eq:pcs-viscous-law}
Questa è un'equazione del calore con un termine in più, e i salti vengono subito lisciati. Supponi che $u^\varepsilon$ sia una soluzione di classe $C^2$ per $t > 0$, che $|u^\varepsilon| \le B$ per ogni $\varepsilon$ e che $u^\varepsilon \to u$ quasi ovunque per $\varepsilon \to 0$.

Sia $\eta \in C^2(\mathbb{R})$ convessa e sia $q$ una funzione con $q' = \eta'f'$. Moltiplica l'@eq:pcs-viscous-law per $\eta'(u^\varepsilon)$. Per la regola della catena
$$ \eta(u^\varepsilon)_t + q(u^\varepsilon)_x = \varepsilon \eta(u^\varepsilon)_{xx} - \varepsilon \eta''(u^\varepsilon) (u^\varepsilon_x)^2 \le \varepsilon \eta(u^\varepsilon)_{xx} . $$ {#eq:pcs-entropy-viscous}
Non sappiamo che $\varepsilon (u^\varepsilon_x)^2$ tenda a $0$, e in un urto non lo fa. Ma ne conosciamo il segno. Moltiplica per una funzione test $\psi \ge 0$ di classe $C^2$ per $t > 0$ e integra per parti:
$$ \iint \big( \eta(u^\varepsilon)\psi_t + q(u^\varepsilon)\psi_x \big) \, dx \, dt \ge -\varepsilon \iint \eta(u^\varepsilon)\psi_{xx} \, dx \, dt . $$
Per $\varepsilon \to 0$ il secondo membro tende a $0$. Nel primo la convergenza dominata dà l'integrale per $u$, quindi è $\ge 0$. Una coppia $(\eta, q)$ con $\eta$ convessa e $q' = \eta'f'$ si chiama entropia con il suo flusso.

Kružkov vide che le funzioni $\eta(u) = |u - k|$ con $k$ costante bastano. Qui $\eta' = \operatorname{sgn}(u - k)$, con $\operatorname{sgn} 0 = 0$, e il flusso è
$$ Q(u, k) = \operatorname{sgn}(u - k) \, \big( f(u) - f(k) \big) . $$ {#eq:pcs-kruzkov-flux}
Ottieni questa coppia da coppie regolari. Sia $\eta_\delta(u) = \sqrt{(u - k)^2 + \delta^2}$ e $q_\delta(u) = \int_k^u \eta_\delta'(w)f'(w) \, dw$. Per $\delta \to 0$ vale $\eta_\delta(u) \to |u - k|$ e $\eta_\delta'(w) \to \operatorname{sgn}(w - k)$. Quindi $q_\delta(u) \to Q(u, k)$, per la convergenza dominata, poiché $|\eta_\delta'| \le 1$.

::: definition def:pcs-entropy-solution (Soluzione entropica)
Sia $f \in C^1(\mathbb{R})$ e sia $g$ limitata e misurabile su $\mathbb{R}$. Una funzione limitata e misurabile $u$ su $\mathbb{R} \times (0, \infty)$ è una **soluzione entropica** dell'@eq:pcs-law se

1. per ogni $k \in \mathbb{R}$ e ogni funzione test $\psi \ge 0$ su $\mathbb{R} \times (0, \infty)$
$$ \iint \big( |u - k| \, \psi_t + Q(u, k) \, \psi_x \big) \, dx \, dt \ge 0 ; $$ {#eq:pcs-entropy}
2. per ogni $R > 0$, $\int_{-R}^R |u(x, t) - g(x)| \, dx \to 0$ per $t \to 0$ per quasi ogni $t$.
:::

::: lean def:pcs-entropy-solution
:::

La parte 2 dice in che senso valgono i dati. La parte 1 contiene l'equazione. Se $|u| \le B$ e $k = B$, allora $|u - k| = B - u$ e $Q(u, k) = f(B) - f(u)$. Le costanti danno l'integrale $0$, e l'@eq:pcs-entropy diventa $\iint (u\psi_t + f(u)\psi_x) \le 0$. Per $k = -B$ ottieni $\ge 0$. Quindi vale l'uguaglianza per $\psi \ge 0$. Ogni funzione test è la differenza di due funzioni di questo tipo: se $0 \le \omega \in C^1$ ha supporto compatto e $\omega \ge |\psi|$, allora $\psi = (\psi + \omega) - \omega$. Per il @lem:pcs-start ogni soluzione entropica è una soluzione integrale.

Le costanti sono soluzioni entropiche, per integrazione per parti. Ci aiutano due formule brevi. Con $\max$ e $\min$ di due numeri,
$$ |u - k| = \max(u, k) - \min(u, k) , \qquad Q(u, k) = f(\max(u, k)) - f(\min(u, k)) . $$ {#eq:pcs-max-min}
In particolare $Q$ è simmetrica. Se $|u|, |k| \le B$, allora $|Q(u, k)| \le M|u - k|$ con il numero $M$ dell'@eq:pcs-speed-bound, e $Q$ è lipschitziana con costante $M$ in ogni variabile.

## Quali salti sono soluzioni entropiche

::: proposition prop:pcs-entropy-jump (Salti in una soluzione entropica) {lean="none: needs the divergence theorem on the two sides of a C1 curve in the plane, which Mathlib does not have"}
Sia $f \in C^1(\mathbb{R})$ e supponi che $u$ abbia un salto lungo la curva $x = \sigma(t)$ in $D$. Allora l'@eq:pcs-entropy vale per ogni $k$ e ogni funzione test $\psi \ge 0$ su $D$ se e solo se valgono due condizioni in ogni punto della curva in $D$. La prima è la condizione di Rankine-Hugoniot. La seconda è, per ogni $k$ compreso tra $u_-$ e $u_+$,
$$ f(k) \le f(u_-) + \sigma'(k - u_-) \ \text{ se } u_- > u_+ , \qquad f(k) \ge f(u_-) + \sigma'(k - u_-) \ \text{ se } u_- < u_+ . $$ {#eq:pcs-chord}
:::

A parole: per un salto in discesa il grafico di $f$ sta sotto la corda che unisce i due valori, e per un salto in ascesa sta sopra la corda. Per un flusso generale $f$ questa è la condizione di entropia, e un salto che la soddisfa è un urto.

::: proof
In $D_-$ e $D_+$ la funzione $u$ è una soluzione di classe $C^1$, quindi lì $\eta_\delta(u)_t + q_\delta(u)_x = 0$. Nella dimostrazione del @thm:pcs-rankine-hugoniot si è usato solo che $u$ e $f(u)$ sono di classe $C^1$ fuori dalla curva con $u_t + f(u)_x = 0$. Quindi vale anche con $\eta_\delta(u)$ e $q_\delta(u)$ al loro posto. Poi $\delta \to 0$ dà, per la convergenza dominata,
$$ \iint \big( |u - k| \, \psi_t + Q(u, k) \, \psi_x \big) \, dx \, dt = \int_I E_k(t) \, \psi(\sigma(t), t) \, dt , $$
$$ E_k = Q(u_-, k) - Q(u_+, k) - \sigma' \big( |u_- - k| - |u_+ - k| \big) . $$
Qui $E_k$ è continua in $t$. Quindi la disuguaglianza vale per ogni $\psi \ge 0$ se e solo se $E_k \ge 0$ in ogni punto della curva.

Sia $\ell(k) = f(k) - \sigma'k$. Se $k$ è maggiore o uguale a $u_-$ e a $u_+$, allora $E_k = \ell(u_+) - \ell(u_-)$. Se $k$ è minore o uguale a entrambi, allora $E_k = \ell(u_-) - \ell(u_+)$. Quindi questi $k$ insieme danno $\ell(u_-) = \ell(u_+)$, che è la condizione di Rankine-Hugoniot. Supponi che valga. Per $u_+ < k < u_-$ ottieni $E_k = \ell(u_-) + \ell(u_+) - 2\ell(k) = 2(\ell(u_-) - \ell(k))$, e $E_k \ge 0$ è la prima parte dell'@eq:pcs-chord. Per $u_- < k < u_+$ cambiano tutti i segni, e ottieni la seconda parte.
:::

Per $f$ strettamente convessa il grafico sta sotto ogni corda. Quindi un salto in discesa è ammesso, e uno in ascesa non lo è. Questa è l'@eq:pcs-down. Per $f$ strettamente concava vale il contrario, come ci si aspetta per il traffico. Per $f(u) = u^3$ e salti tra $-1$ e $1$ nessuno dei due è ammesso, poiché il grafico attraversa la corda (@exr:pcs-cubic).

::: example ex:pcs-entropy-loss (Che cosa si perde in un urto)
Sia $u = 1$ per $x < \frac t2$ e $u = 0$ per $x > \frac t2$, con $f(u) = \frac12 u^2$. Per $0 < k < 1$ ottieni $E_k = \frac12 (1 - k^2) - \frac12 k^2 - \frac12 (1 - 2k) = k(1 - k) > 0$. La quantità di $|u - k|$ vicino all'urto cresce più lentamente di quanto prevede il flusso attraverso gli estremi, di $k(1 - k)$ per unità di tempo. Per il salto in ascesa cambiano tutti i segni, e la legge dovrebbe creare questa quantità.
:::

::: check chk:pcs-entropy
1. Calcola $Q(u, k)$ per $f(u) = \frac12 u^2$ e $k = 0$.
2. Per $f(u) = bu$, quali soluzioni integrali sono soluzioni entropiche? Usa la @prop:pfo-integrated.
3. Dimostra con l'@eq:pcs-chord che un salto da $0$ a $1$ è ammesso per $f(u) = u(1 - u)$. Qual è la sua velocità?
:::
