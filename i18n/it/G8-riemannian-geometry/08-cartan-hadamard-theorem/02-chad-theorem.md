---
title: Il teorema
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/02-chad-theorem.md
source_hash: "e580e1a6"
translator: agent
reviewed_by: ""
---

::: theorem thm:chad-cartan-hadamard (Cartan-Hadamard)
Sia $M$ una varietà riemanniana completa e connessa con $K \le 0$, e sia $p \in M$.

1. L'applicazione esponenziale $\exp_p \colon T_pM \to M$ è un rivestimento.
2. Se $M$ è anche semplicemente connessa, allora $\exp_p$ è un diffeomorfismo. Due punti qualsiasi $q, r \in M$ sono uniti da un'unica geodetica $c \colon [0, 1] \to M$. È la curva minima da $q$ a $r$, a meno di parametrizzazione.
:::

Questo è il **teorema di Cartan-Hadamard**. *Piano:* riporta la metrica su $T_pM$. Le rette per $0$ diventano geodetiche, quindi la nuova metrica è completa. Un'isometria locale da una varietà completa è un rivestimento.

::: proof
Per la parte 1, $\exp_p$ è definita su $T_pM$, poiché $M$ è completa. Per l'@eq:chad-expand la sua derivata è iniettiva in ogni $v$, quindi $\exp_p$ è un diffeomorfismo locale. Quindi $\hat{g} = \exp_p^* g$ è una metrica riemanniana su $T_pM$, e $\exp_p \colon (T_pM, \hat{g}) \to (M, g)$ è un'isometria locale. Le curve $t \mapsto tv$ vengono mandate in geodetiche di $M$, quindi sono geodetiche di $\hat{g}$. Sono definite per ogni $t$ e sono tutte le geodetiche di $\hat{g}$ che partono da $0$. Per il @thm:hori-hopf-rinow, (a) implica (d), quindi $\hat{g}$ è completa. Per il @thm:hori-covering $\exp_p$ è un rivestimento.

Per la parte 2, un rivestimento di uno spazio semplicemente connesso da parte di uno spazio connesso è un omeomorfismo (@cor:covr-simply-connected-lift). Un diffeomorfismo locale biettivo è un diffeomorfismo. Il punto $p$ era arbitrario, quindi si può prendere $p = q$. Le geodetiche $c \colon [0, 1] \to M$ da $q$ a $r$ sono le curve $c(t) = \exp_q(tv)$ con $\exp_q v = r$, ed esiste esattamente un $v$ di questo tipo. Per il @thm:hori-hopf-rinow esiste una curva minima da $q$ a $r$, ed è una geodetica. Quindi è $c$.
:::

Tutte e due le ipotesi sono necessarie. Il piano privato di un punto ha $K = 0$, ma $\exp_p$ non è definita su tutto $T_pM$. Una sfera è completa, ma lì $\exp_p$ manda tutta la sfera $|v| = \pi$ in un punto.

## Quali varietà hanno una metrica così?

::: corollary cor:chad-group (La topologia)
Sia $M$ una varietà completa e connessa di dimensione $n \ge 1$ con $K \le 0$. Il suo rivestimento universale è diffeomorfo a $\mathbb{R}^n$. Se $M$ è compatta, allora $\pi_1(M)$ è infinito.
:::

::: proof
La metrica si solleva al rivestimento universale $\tilde{M}$, e il sollevamento è completo (@cor:hori-covering-complete) con $K \le 0$. Quindi $\tilde{M}$ è diffeomorfa a $\mathbb{R}^n$. Se $\pi_1(M)$ è finito, il rivestimento $\tilde{M} \to M$ ha un numero finito di fogli. Se $M$ fosse compatta, lo spazio $\tilde{M}$ sarebbe compatto, ma $\mathbb{R}^n$ non lo è.
:::

::: example ex:chad-no-metric (Varietà senza una metrica così)
Una metrica su una varietà compatta è completa. Quindi queste varietà non hanno affatto una metrica con $K \le 0$.

$S^n$ per $n \ge 2$ (@prop:fgrp-sphere) e $\mathbb{C}P^n$ per $n \ge 1$ (@ex:cw-presentations) sono semplicemente connesse e compatte. Il gruppo di $\mathbb{R}P^n$, $n \ge 2$, ha due elementi.

$S^1 \times S^2$ ha il gruppo infinito $\mathbb{Z}$, ma il suo rivestimento universale è $\mathbb{R} \times S^2$. Questo spazio ha il tipo di omotopia di $S^2$, quindi $H_2(\mathbb{R} \times S^2) \cong \mathbb{Z}$ (@thm:exc-spheres). Ma $H_2(\mathbb{R}^3) = 0$, quindi il rivestimento non è omeomorfo a $\mathbb{R}^3$.
:::

::: example ex:chad-flat-manifolds (Varietà con una metrica così)
Il toro piatto $\mathbb{R}^n/\mathbb{Z}^n$ ha $K = 0$, e $\exp_0$ è la proiezione $\mathbb{R}^n \to \mathbb{R}^n/\mathbb{Z}^n$. Le applicazioni $\alpha(x, y) = (x + \frac{1}{2}, -y)$ e $\beta(x, y) = (x, y + 1)$ di $\mathbb{R}^2$ generano un gruppo di isometrie che agisce propriamente discontinuamente e senza punti fissi, e il quoziente è una bottiglia di Klein con una metrica piatta. Ogni superficie orientabile chiusa di genere $g \ge 2$ ha una metrica con $K = -1$, che il Capitolo 10 costruisce a partire da poligoni. La @fig:chad-cover mostra il rivestimento per $g = 2$.
:::

::: figure fig:chad-cover {fig=g8-chad-cover width=1.0}
(a) $\mathbb{H}^2$ nel modello del disco, diviso in ottagoni con angoli $\frac{\pi}{4}$. (b) Un ottagono con lati opposti incollati è una superficie di genere $2$. I lacci $a$ e $b$ in (b) sono geodetiche chiuse di lunghezza $3.057$ per $p$. I loro sollevamenti da $p$ in (a) terminano in punti diversi $ap$ e $bp$, e il laccio $a$ percorso due volte termina in $a^2p$.
:::

Il teorema non dice che il gruppo determina $M$. Dice che della topologia non resta nient'altro: $M$ è $\mathbb{R}^n$ a meno di un gruppo che agisce liberamente. G10 definisce i gruppi di omotopia superiori. Un rivestimento non li cambia, quindi per $M$ con $K \le 0$ sono tutti banali.

::: check chk:chad-theorem
1. Dove nella dimostrazione si usa che $M$ è completa, e dove che $K \le 0$?
2. $S^2 \times \mathbb{R}$ ha una metrica completa con $K \le 0$?
3. Che cosa dice il teorema per una varietà connessa di dimensione $1$?
:::
