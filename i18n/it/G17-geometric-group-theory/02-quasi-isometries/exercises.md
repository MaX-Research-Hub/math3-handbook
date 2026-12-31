---
title: Esercizi
source: content/G17-geometric-group-theory/02-quasi-isometries/exercises.md
source_hash: "1eec2af1"
translator: agent
reviewed_by: ""
---

::: exercise exr:qiso-sine {level=1}
Dimostra che $f(x) = 2x + \sin x$ è una quasi-isometria di $\mathbb{R}$. Trova costanti con $C = 0$ e costanti con $L = 2$.
:::

::: exercise exr:qiso-square {level=1}
Dimostra che $f(x) = x^2$ non è un embedding quasi-isometrico di $\mathbb{R}$ in $\mathbb{R}$.
:::

::: exercise exr:qiso-bounded {level=1}
Dimostra che uno spazio metrico è quasi-isometrico a un punto esattamente quando è limitato.
:::

::: exercise exr:qiso-translations {level=1}
Per quali $v \in \mathbb{R}^2$ l'azione $n \cdot x = x + nv$ di $\mathbb{Z}$ sul piano è geometrica?
:::

::: exercise exr:qiso-composite {level=2}
Siano $f_1 \colon X \to Y$ e $f_2 \colon Y \to Z$ embedding quasi-isometrici con costanti $(L_1, C_1)$ e $(L_2, C_2)$. Dimostra che $f_2 \circ f_1$ è un embedding quasi-isometrico con le costanti dell'@eq:qiso-composite. Dimostra che è una quasi-isometria con costanti $(L_1L_2, L_2C_1 + 2C_2)$ se $f_1$ e $f_2$ sono quasi-isometrie.
:::

::: exercise exr:qiso-half-line {level=2}
Dimostra che non esiste un embedding quasi-isometrico di $\mathbb{R}$ in $[0, \infty)$. Non supporre che l'applicazione sia continua.
:::

::: exercise exr:qiso-dihedral {level=2}
Sia $D_\infty$ il gruppo delle isometrie di $\mathbb{R}$ generate dalle applicazioni $x \mapsto -x$ e $x \mapsto 1 - x$. Dimostra in due modi che è quasi-isometrico a $\mathbb{Z}$.
:::

::: exercise exr:qiso-polygon {level=2}
Per $n \geq 5$ costruisci un $n$-gono regolare in $\mathbb{H}^2$ con somma degli angoli $2\pi$. Dimostra che il suo lato $s$ e il suo raggio circoscritto $R$ soddisfano $\cosh \frac{s}{2} = \cot \frac{\pi}{n}$ e $\cosh R = \cot^2 \frac{\pi}{n}$. Calcola tutti e due per la superficie di genere $3$. Che cosa succede a $s$ per $n$ grande?
:::

::: exercise exr:qiso-heisenberg {level=3}
Dimostra che non esiste un embedding quasi-isometrico del gruppo di Heisenberg $H(\mathbb{Z})$ in $\mathbb{Z}^3$. Confronta il numero di punti nelle palle.
:::

::: exercise exr:qiso-tree-plane {level=3}
Dimostra che non esiste un embedding quasi-isometrico di $\mathbb{H}^2$ nell'albero $T_3$. Considera le immagini dei due archi di una grande circonferenza tra due punti antipodali.
:::

::: exercise exr:qiso-tree-cone {level=3}
Sia $k \geq 3$. Un arco è l'immagine di un cammino iniettivo. Dimostra che due punti qualsiasi di $\operatorname{Cone}_\omega(T_k)$ sono estremi di esattamente un arco. Dimostra che $\operatorname{Cone}_\omega(T_k)$ privato di un punto qualsiasi ha almeno tre componenti connesse per archi.
:::

::: exercise exr:qiso-volume {level=4 source=milnor1968}
Sia $M$ una varietà riemanniana compatta e connessa. Sia $X$ il suo rivestimento universale con la metrica riemanniana sollevata da $M$, e sia $V(s)$ il volume di una palla di raggio $s$ attorno a $x_0 \in X$. Sia $b(s)$ il numero di elementi di $\pi_1(M)$ con lunghezza di parola al più $s$. Dimostra che esiste una costante $A$ tale che
$$ b(s) \leq A \, V(As + A) \quad \text{e} \quad V(s) \leq A \, b(As + A) \qquad \text{per ogni } s \geq 0 . $$
Puoi usare il fatto che ogni palla in $X$ ha volume finito.
:::

::: exercise exr:qiso-orbit-constants {level=2 compute=true}
Sia $g = 2$. Prepara l'elenco dell'@alg:qiso-octagon per $n = 5$ e conserva i primi $5000$ elementi. Calcola il miglior $L$ dell'@alg:qiso-constants per le coppie $(|\gamma|, d(0, \gamma 0))$ e $C = 0, 1, 2, 3$. Quale dei due membri dell'@eq:qiso-embedding decide? Quale $L$ è possibile per tutto il gruppo?
:::

::: exercise exr:qiso-lean-composite {level=2 lean=true}
Dimostra in Lean la maggiorazione dell'@exr:qiso-composite: se $d(f_1(x), f_1(x')) \leq L_1 d(x, x') + C_1$ per ogni $x, x'$, e analogamente per $f_2$, allora la composizione la soddisfa con $L_1L_2$ e $L_2C_1 + C_2$.
:::

## Approfondimenti

1. Spiega a un amico che conosce solo il piano euclideo perché $\mathbb{Z}^2$ e $\mathbb{R}^2$ hanno la stessa forma, e perché un albero con tre lati in ogni vertice ne ha una diversa. Non usare formule.
2. Un piccolo progetto: disegna la tassellazione di $\mathbb{Z}^2$ con copie di una figura formata da $5$ quadrati, una copia per ogni elemento di un sottogruppo di indice $5$. Quale applicazione da $\mathbb{Z}^2$ al sottogruppo manda ogni quadrato sulla sua copia? Trova le sue costanti e confronta figure diverse.
