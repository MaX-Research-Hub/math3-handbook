---
title: L'acqua che sale
source: content/G9-differential-topology/06-morse-theory/01-mrse-opening.md
source_hash: "1cba403a"
translator: agent
reviewed_by: ""
---

Seguiamo l'acqua della @fig:mrse-opening passo dopo passo e annotiamo quello che accade. Il resto del capitolo dimostra che l'elenco è completo.

## Quattro momenti

Sia $R > r > 0$ e sia il toro la superficie
$$ \bigl( (R + r\cos u) \sin v, \ r \sin u, \ (R + r\cos u)\cos v \bigr) , \qquad u, v \in \mathbb{R}/2\pi\mathbb{Z} . $$ {#eq:mrse-torus}
Il suo asse è orizzontale, quindi l'anello sta in piedi. Sia $h = (R + r\cos u)\cos v$ l'altezza e sia $T_a$ la parte con $h \leq a$. Le derivate sono
$$ h_u = -r \sin u \cos v , \qquad h_v = -(R + r \cos u) \sin v . $$
Tutte e due si annullano esattamente quando $\sin v = 0$ e $\sin u = 0$. Questo dà il punto più basso, il punto più basso del foro, il punto più alto del foro e il punto più alto, alle altezze $-R-r$, $-R+r$, $R-r$ e $R+r$.

| Livello $a$ | $T_a$ | $\chi(T_a)$ | Che cosa entra |
| --- | --- | --- | --- |
| $a < -R-r$ | vuoto | $0$ | nulla |
| $-R-r < a < -R+r$ | un disco | $1$ | un punto |
| $-R+r < a < R-r$ | una corona circolare | $0$ | un segmento |
| $R-r < a < R+r$ | un toro con un foro | $-1$ | un segmento |
| $a \geq R+r$ | il toro | $0$ | un disco |

L'ultima colonna descrive la variazione a meno di omotopia. All'altezza $-R+r$ due parti del bordo del disco si incontrano. Dopo questo momento la parte sott'acqua è un disco con una striscia che unisce due punti del suo bordo. Possiamo comprimere la striscia sulla sua linea mediana, un segmento attaccato al disco alle sue due estremità. A $R-r$ accade di nuovo la stessa cosa. In cima un disco chiude il foro.

## Quello che dimostreremo

Intorno a ognuno dei quattro punti l'altezza ha l'aspetto di una forma quadratica. In fondo è $s^2 + t^2$ più una costante, nei due punti del foro è $-s^2 + t^2$, e in cima è $-s^2 - t^2$. Il numero di segni meno è $0$, $1$, $1$, $2$. Questo è il numero di dimensioni di ciò che entra: un punto, un segmento, un segmento e un disco. Questo numero è l'indice del punto critico.

Il capitolo dimostra tre fatti su una funzione $f$ su una varietà $M$ i cui punti critici sono tutti di questo tipo.

1. Se nessun valore critico è compreso tra $a$ e $b$, allora gli insiemi $f \leq a$ e $f \leq b$ sono diffeomorfi (@sec:mrse-regular).
2. Se un punto critico di indice $\lambda$ è compreso tra $a$ e $b$, allora $f \leq b$ è $f \leq a$ con una cella di dimensione $\lambda$ aggiunta, a meno di omotopia (@sec:mrse-cells).
3. Ogni varietà ammette funzioni di questo tipo, e queste sono il caso generale (@sec:mrse-existence).

Quindi la tabella qui sopra mostra tutto ciò che può accadere, su ogni varietà e in ogni dimensione. La terza colonna mostra già un uso: $\chi$ aumenta di $1$ in un punto e in un disco, e diminuisce di $1$ in un segmento. Per il toro la somma è $1 - 1 - 1 + 1 = 0$, benché abbiamo scelto solo una delle sue molte funzioni altezza.

::: check chk:mrse-opening
1. Una sfera sta su un tavolo e vi si preme una fossetta in cima, in modo che contenga un piccolo lago. Quali punti critici ha la funzione altezza e che cosa entra in ognuno di essi?
2. Che cosa entra nei quattro punti critici se capovolgi l'anello dell'@eq:mrse-torus?
3. Supponi che una funzione altezza su una superficie chiusa abbia un punto più basso, un punto più alto e $k$ punti in cui entra un segmento. Quanto vale $\chi$?
:::
