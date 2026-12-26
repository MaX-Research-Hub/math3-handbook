---
title: La forma generale
source: content/N5-complex-analysis/03-cauchy-theorem/08-cint-general.md
source_hash: "743dca75"
translator: agent
reviewed_by: ""
---

Molti integrali si estendono contemporaneamente su più curve, come le due circonferenze che delimitano una corona circolare. Questa sezione enuncia il teorema di Cauchy per somme di curve di questo tipo, con una condizione sugli indici che si può verificare contando.

## Cicli

Un ciclo è una somma formale $\Gamma = \gamma_1 + \dots + \gamma_m$ di curve chiuse lisce a tratti, dove una curva può comparire più di una volta e $-\gamma$ indica la curva inversa. La sua traccia è $\Gamma^* = \gamma_1^* \cup \dots \cup \gamma_m^*$, e
$$ \oint_\Gamma f(z) \, dz = \sum_{k = 1}^{m} \oint_{\gamma_k} f(z) \, dz , \qquad n(\Gamma, a) = \sum_{k = 1}^{m} n(\gamma_k, a) \quad (a \notin \Gamma^*) . $$ {#eq:cint-cycle}
Un ciclo appartiene a $U$ se la sua traccia vi appartiene. Per il @thm:cint-index-integer, l'indice $n(\Gamma, a)$ è un intero, costante su ogni componente di $\mathbb{C} \setminus \Gamma^*$, e vale $0$ su quella non limitata.

::: theorem thm:cint-general (Teorema di Cauchy, forma generale) {lean="none: Mathlib has no cycles and no winding numbers in the plane, and no homology form of the theorem of Cauchy"}
Sia $U$ un insieme aperto e $f$ olomorfa su $U$. Sia $\Gamma$ un ciclo in $U$ con $n(\Gamma, a) = 0$ per ogni punto $a \notin U$. Allora
$$ \oint_\Gamma f(z) \, dz = 0 . $$ {#eq:cint-general}
:::

Il Capitolo 4 dimostra questo teorema (@thm:cif-general-formula), dopo la formula integrale di Cauchy per un disco. Quella dimostrazione segue Dixon [@dixon1971], e l'@exr:cint-dixon la percorre. La condizione afferma che $\Gamma$ non avvolge alcun punto in cui $f$ potrebbe non essere olomorfa. Una curva chiusa nullomotopa in $U$ soddisfa tale condizione: per $a \notin U$ la funzione $1/(z - a)$ è olomorfa su $U$, quindi $n(\gamma, a) = 0$ per il @thm:cint-homotopy. Perciò il @thm:cint-general contiene il @thm:cint-simply-connected.

## La corona circolare

Sia $A = \{ r < |z - c| < R \}$ una corona circolare con $0 \le r < R \le \infty$. Sia $r < \rho_1 < \rho_2 < R$ e sia $\Gamma = C(c, \rho_2) - C(c, \rho_1)$. Per un punto $a$ con $|a - c| \le r$ entrambe le circonferenze hanno indice $1$ rispetto ad $a$, quindi $n(\Gamma, a) = 0$. Per $|a - c| \ge R$ entrambi gli indici sono $0$. Così il @thm:cint-general si applica a ogni $f$ olomorfa su $A$:
$$ \oint_{C(c, \rho_1)} f(z) \, dz = \oint_{C(c, \rho_2)} f(z) \, dz . $$ {#eq:cint-annulus}
Sulla corona circolare compresa tra le due circonferenze, $n(\Gamma, a) = 1$. La @fig:cint-annulus mostra le due circonferenze e gli indici del ciclo.

::: figure fig:cint-annulus {fig=n5-cint-annulus width=0.45}
La corona circolare $0.5 < |z| < 2.5$ e le circonferenze $C(0, 1)$ e $C(0, 2)$. Il ciclo $C(0, 2) - C(0, 1)$ ha indice $1$ nella corona circolare colorata tra le circonferenze e $0$ nel disco $|z| < 1$ e per $|z| > 2$. Quindi il suo indice è $0$ in ogni punto esterno alla corona circolare, e gli integrali di una funzione olomorfa lungo le due circonferenze coincidono.
:::

Anche l'@eq:cint-annulus segue dal @thm:cint-homotopy. La forma generale mostra la sua utilità quando la regione presenta più buchi. Sia $U = \mathbb{C} \setminus \{ -1, 1 \}$ e $\Gamma = C(0, 3) - C(-1, \frac12) - C(1, \frac12)$. L'indice di $\Gamma$ è $1 - 1 - 0 = 0$ in $-1$ e $1 - 0 - 1 = 0$ in $1$. Quindi l'integrale di una funzione olomorfa su $U$ lungo la circonferenza grande è la somma degli integrali lungo le due piccole.

## Curve a buco di serratura

Spesso un ciclo può essere trasformato in un'unica curva chiusa. Taglia la corona circolare lungo un raggio. Percorri la circonferenza esterna in senso antiorario, entra lungo il taglio, percorri la circonferenza interna in senso orario e rientra lungo il taglio. I due percorsi lungo il taglio si cancellano. L'integrale lungo questa curva a buco di serratura è l'integrale lungo il ciclo $C(c, \rho_2) - C(c, \rho_1)$. La @fig:cint-keyhole-general mostra le due figure affiancate.

::: figure fig:cint-keyhole-general {fig=n5-cint-keyhole-general width=0.85 panels=2}
(a) Il ciclo $\Gamma = C(0, 2) - C(0, 0.8)$ nella regione $0.4 < |z| < 2.6$, con $n(\Gamma, a) = 1$ sulla corona colorata e $0$ in tutti gli altri punti fuori da $\Gamma^*$. (b) Una curva a buco di serratura che segue le due circonferenze e le unisce mediante due segmenti lungo l'asse reale positivo, disegnati a distanza $0.12$. Quando la distanza tende a $0$, gli integrali lungo i due segmenti si cancellano e l'integrale lungo la curva a buco di serratura tende all'integrale lungo $\Gamma$.
:::

Una curva a buco di serratura con una fessura positiva sta in una corona circolare tagliata, che è semplicemente connessa (@chk:cint-homotopy), quindi l'integrale lungo di essa è $0$ per il @thm:cint-simply-connected. Il Capitolo 6 usa curve a buco di serratura attorno ai taglio, dove gli integrali lungo i due lati del taglio non si cancellano.

La condizione del @thm:cint-general è più debole della nullomotopia. In $\mathbb{C} \setminus \{ -1, 1 \}$ una curva che avvolge $-1$, poi avvolge $1$, poi avvolge $-1$ in senso inverso e infine avvolge $1$ in senso inverso ha indice $0$ rispetto a ciascun buco, ma la topologia mostra che non è nullomotopa.

::: check chk:cint-general
1. Per $\Gamma = C(0, 2) + C(0, 1)$, trova $n(\Gamma, a)$ per $|a| < 1$, $1 < |a| < 2$ e $|a| > 2$.
2. Sia $f$ olomorfa su $0 < |z| < 1$. Dimostra che $\oint_{C(0, \rho)} f(z) \, dz$ è lo stesso per ogni $\rho \in (0, 1)$.
3. Calcola $\oint_{C(0, 3)} \frac{z \, dz}{z^2 - 1}$ con le due circonferenze piccole $C(\pm 1, \frac12)$.
:::
