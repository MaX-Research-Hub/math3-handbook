---
title: Sistemi lagrangiane su TQ
source: content/C8-classical-mechanics/02-lagrangian-mechanics/04-lagm-tq.md
source_hash: "e7770b92"
translator: agent
reviewed_by: ""
---

Nella @sec:lagm-equations la varietà $Q$ stava in $\mathbb{R}^d$ e $L$ derivava da masse e forze. Le equazioni non hanno bisogno di niente di tutto questo. Richiedono una varietà $Q$ e una funzione delle posizioni e delle velocità, cioè una funzione sul [[tangent-bundle|fibrato tangente]] $TQ = \{(p, v) : p \in Q, \, v \in T_pQ\}$ della @def:tgt-tangent-bundle [@arnold1989, §19].

## La definizione

::: definition def:lagm-lagrangian (Lagrangiana)
Sia $Q$ una varietà liscia. Una **lagrangiana** su $Q$ è una funzione liscia $L \colon TQ \to \mathbb{R}$. Una lagrangiana che dipende dal tempo è una funzione liscia $L \colon TQ \times J \to \mathbb{R}$ con $J$ intervallo aperto.
:::

::: lean def:lagm-lagrangian
:::

Una carta $q = (q^i)$ di $Q$ fornisce la carta naturale $(q, v) = (q^1, \dots, q^n, v^1, \dots, v^n)$ di $TQ$ (@eq:tgt-natural-chart). In esso $L$ è una funzione $L(q, v, t)$ di $2n + 1$ numeri. Una curva liscia $\gamma$ in $Q$ ha il sollevamento $t \mapsto (\gamma(t), \gamma'(t))$ in $TQ$, con coordinate $(q(t), q'(t))$.

::: definition def:lagm-lagrangian-system (Sistema lagrangiana)
Un **sistema lagrangiano** è una coppia $(Q, L)$ formata da una varietà $Q$ e una lagrangiana $L$ su $Q$. Un moto del sistema è una curva liscia in $Q$ che soddisfa le equazioni di Lagrange @eq:lagm-lagrange in ogni carta che incontra.
:::

::: lean def:lagm-lagrangian-system
:::

::: pitfall pit:lagm-partial (Due tipi di derivata)
In $\partial L/\partial q^i$ e $\partial L/\partial v^i$, le lettere $q$ e $v$ sono coordinate indipendenti di $TQ$. Calcola prima le derivate parziali. Poi poni $v = q'(t)$ e calcola $d/dt$ lungo la curva. Per $L = q^2 v$ i due membri sono $\frac{d}{dt}(q^2) = 2qq'$ e $2qq'$, quindi ogni curva è un moto.
:::

::: definition def:lagm-natural-system (Sistema meccanico naturale)
Sia $g$ una [[riemannian-metric|metrica riemanniana]] su $Q$ (@def:tlie-riemannian-metric) e $U \colon Q \to \mathbb{R}$ liscia. Il sistema lagrangiano con
$$ L(p, v) = T - U = \tfrac12 \langle v, v \rangle_g - U(p) , \qquad L(q, v) = \tfrac12\sum_{i,j} g_{ij}(q)v^i v^j - U(q) , $$ {#eq:lagm-natural}
è un **sistema meccanico naturale** con energia cinetica $T = \frac12\lvert v\rvert_g^2$ ed energia potenziale $U$.
:::

::: lean def:lagm-natural-system
:::

Un sistema di punti materiali con un vincolo olonomo fisso e forze dotate di potenziale $U(\mathbf{x})$ è di questo tipo. Per $\mathbf{v}, \mathbf{w} \in T_{\mathbf{x}}Q$ poni $\langle\mathbf{v}, \mathbf{w}\rangle_g = \mathbf{v} \cdot m\mathbf{w}$. Questa è definita positiva poiché tutte le masse sono positive, e $g_{ij} = \partial\mathbf{X}/\partial q^i \cdot m \, \partial\mathbf{X}/\partial q^j$. Quindi l'energia cinetica è una metrica sullo spazio delle configurazioni, e le masse sono parte della geometria. Per il pendolo sferico, l'@eq:lagm-spherical-l dà $m\ell^2$ volte la metrica della sfera unitaria. Le equazioni di Lagrange di un sistema naturale sono
$$ \sum_j g_{ij}\,(q^j)'' + \sum_{j,k}\Bigl( \frac{\partial g_{ij}}{\partial q^k} - \frac12\frac{\partial g_{jk}}{\partial q^i} \Bigr)(q^j)'(q^k)' = -\frac{\partial U}{\partial q^i} . $$ {#eq:lagm-natural-equations}

## La carta non conta

La definizione di moto richiede le equazioni in ogni carta. Il teorema seguente mostra che una sola carta vicino a ogni punto basta.

::: theorem thm:lagm-coordinate-free (Le equazioni di Lagrange in due carte)
Siano $q$ e $\tilde{q} = \tau(q)$ le coordinate di due carte di $Q$ con cambio di carta $\tau$, e siano $L(q, v, t)$ e $\tilde{L}(\tilde{q}, \tilde{v}, t)$ la stessa lagrangiana nei due carte naturali. Per una curva liscia nel dominio comune poni
$$ \mathcal{E}_i = \frac{d}{dt}\frac{\partial L}{\partial v^i} - \frac{\partial L}{\partial q^i} , \qquad \tilde{\mathcal{E}}_j = \frac{d}{dt}\frac{\partial\tilde{L}}{\partial\tilde{v}^j} - \frac{\partial\tilde{L}}{\partial\tilde{q}^j} $$
lungo la curva. Allora
$$ \mathcal{E}_i = \sum_{j=1}^n \frac{\partial\tilde{q}^j}{\partial q^i} \, \tilde{\mathcal{E}}_j , \qquad i = 1, \dots, n . $$ {#eq:lagm-covector}
Quindi la curva soddisfa le equazioni di Lagrange in una carta esattamente quando le soddisfa nell'altro.
:::

::: lean thm:lagm-coordinate-free
:::

Per la regola della catena (@thm:tgt-chain-rule), $L(q, v, t) = \tilde{L}(\tau(q), D\tau(q)v, t)$. La dimostrazione deriva questa formula: la svolgi nell'@exr:lagm-coordinate-free. L'ultima frase segue dall'@eq:lagm-covector, poiché la matrice $D\tau$ è invertibile. La regola @eq:lagm-covector è la regola @eq:tgt-covector-change di un covettore. Quindi lungo ogni curva i numeri $\mathcal{E}_i$ sono le componenti di un covettore su $Q$, cioè l'opposto della somma delle forze note e della forza d'inerzia.

Le equazioni di Newton non hanno questa proprietà. In coordinate polari $r'' = 0$ non è l'equazione di un punto libero. La lagrangiana libera $\frac12 m(r'^2 + r^2\theta'^2)$ dà $r'' = r\theta'^2$, con il termine aggiuntivo corretto.

## Le equazioni come campo vettoriale

Svolgi la derivata $d/dt$ nelle equazioni di Lagrange di una $L$ che non dipende da $t$:
$$ \sum_{j=1}^n \frac{\partial^2 L}{\partial v^i \partial v^j}(q^j)'' = \frac{\partial L}{\partial q^i} - \sum_{j=1}^n \frac{\partial^2 L}{\partial v^i \partial q^j}(q^j)' . $$ {#eq:lagm-expanded}
Possiamo risolvere per le accelerazioni quando la matrice $W(q, v) = (\partial^2 L/\partial v^i \partial v^j)$ è invertibile.

::: proposition prop:lagm-second-order-field (Un campo vettoriale su $TQ$)
Sia $L$ una lagrangiana su $Q$ che non dipende da $t$ e sia $W$ invertibile in ogni punto di $TQ$, in una carta naturale nel punto considerato. Esiste esattamente un campo vettoriale liscio $Z$ su $TQ$ le cui curve integrali sono i sollevamenti dei moti di $(Q, L)$. In una carta naturale
$$ Z = \sum_{i=1}^n v^i\frac{\partial}{\partial q^i} + \sum_{i=1}^n a^i(q, v)\frac{\partial}{\partial v^i} , $$ {#eq:lagm-second-order}
dove $a = (a^i)$ risolve $\sum_j W_{ij}a^j = \partial L/\partial q^i - \sum_j (\partial^2 L/\partial v^i\partial q^j)v^j$. Per ogni $(p, v) \in TQ$ esiste esattamente un moto massimale con $\gamma(0) = p$ e $\gamma'(0) = v$.
:::

::: proof
In due carte naturali $L(q, v) = \tilde{L}(\tau(q), D\tau(q)v)$, quindi $W = D\tau^{\mathsf T}\,\tilde{W}\,D\tau$, e l'ipotesi non dipende dalla carta. Per la regola di Cramer $a(q, v)$ è liscia. Quindi l'@eq:lagm-second-order definisce un campo liscio nel dominio di ogni carta naturale. Le sue curve integrali soddisfano $(q^i)' = v^i$ e $(v^i)' = a^i(q, v)$. Le prime equazioni dicono che la curva è il sollevamento di $q(t)$, e le seconde sono l'@eq:lagm-expanded. Quindi le curve integrali nella carta sono i sollevamenti dei moti nella carta.

Siano due carte naturali che contengono $(p, v)$. Sia $\gamma$ il moto per $(p, v)$ nella prima carta. Per il @thm:lagm-coordinate-free è un moto anche nella seconda carta. Quindi il suo sollevamento è una curva integrale di tutti e due i campi, ed tutti e due hanno valore $\frac{d}{dt}(\gamma, \gamma')$ in $(p, v)$. I campi coincidono sul dominio comune e formano un unico campo $Z$ su $TQ$. È unico, poiché la sua curva integrale per ogni punto è determinata. L'ultima affermazione è il @thm:vff-integral-curves per $Z$.
:::

Un campo della forma @eq:lagm-second-order è un campo vettoriale del secondo ordine: la sua proiezione su $Q$ in $(p, v)$ è $v$. Per un sistema naturale $W = (g_{ij})$ è definita positiva, quindi la proposizione vale. La posizione e la velocità iniziali fissano allora il moto. Per il pendolo doppio
$$ W = \begin{pmatrix} 2 & \cos\Delta \\ \cos\Delta & 1 \end{pmatrix} , \qquad \det W = 2 - \cos^2\Delta \ge 1 . $$ {#eq:lagm-double-matrix}
Per $L = q^2 v$ del @pit:lagm-partial, $W = 0$, e i valori iniziali non fissano niente. Quando $L$ dipende da $t$, lo stesso passaggio dà un sistema con $t$ nel secondo membro, e il @thm:exu-picard-lindelof dà il moto unico.

::: check chk:lagm-tq
1. Trova la metrica $g$ dell'energia cinetica del pendolo doppio nelle coordinate $\theta_1, \theta_2$, con $m\ell^2 = 1$.
2. Per $Q = \mathbb{R}$ e $L = \frac14 v^4$, dove è invertibile $W$? Trova i moti.
3. Un punto si muove liberamente sulla retta. Scrivi la sua lagrangiana nella coordinata $s$ con $x = e^s$, e verifica l'equazione per $s$ con $x'' = 0$.
:::
