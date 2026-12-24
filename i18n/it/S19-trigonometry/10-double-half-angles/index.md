---
title: Formule di duplicazione e di bisezione
source: content/S19-trigonometry/10-double-half-angles/index.md
source_hash: "1f80dcf2"
translator: agent
reviewed_by: ""
---

Sappiamo che $\sin 30^\circ = \frac12$. È $\sin 60^\circ$ il doppio? Il doppio di $\frac12$ è 1, ma $\sin 60^\circ = \frac{\sqrt3}{2} \approx 0.866$. Quindi, raddoppiando l'angolo, il seno non raddoppia. La @fig:afm-opening del Capitolo 9 mostrava la stessa cosa per una somma di due angoli diversi. La @fig:dha-opening mostra un triangolo che dà la regola giusta per l'angolo doppio.

::: figure fig:dha-opening {fig=s19-dha-opening width=0.7}
Il triangolo $OAB$ ha due lati di lunghezza 1 e l'angolo $2a$ fra essi. La retta $OM$ verso il punto medio di $AB$ dimezza l'angolo, quindi $OM = \cos a$ e $AM = \sin a$. L'altezza di $B$ rispetto a $OA$ è $\sin 2a$.
:::

L'area del triangolo $OAB$ è metà della base $OA = 1$ per l'altezza $\sin 2a$. La retta $OM$ divide anche il triangolo in due triangoli rettangoli, ciascuno con cateti $\cos a$ e $\sin a$. Quindi l'area è anche $2 \cdot \frac12 \sin a \cos a$. Le due aree sono uguali, dunque $\sin 2a = 2\sin a \cos a$. Il fattore $\cos a$ è minore di 1, ed è per questo che $\sin 2a$ è minore di $2\sin a$.

In questo capitolo ricaviamo questa regola e le sue compagne dalle formule di addizione e sottrazione del Capitolo 9, per tutti gli angoli. Poi le leggiamo al contrario e troviamo il seno e il coseno della metà di un angolo. Nel Capitolo 2 abbiamo trovato valori esatti come $\cos 15^\circ$ e $\cos 36^\circ$ con triangoli scelti ad arte. Qui gli stessi valori arrivano dalle formule, senza figura, e troviamo anche tutti i triangoli rettangoli con lati interi.

::: note {for=teachers}
La Sezione 1 pone $b = a$ nelle formule di addizione e sottrazione. La Sezione 2 legge la formula per $\cos 2a$ al contrario: prima come riduzione di grado, poi come formule di bisezione con il problema del segno. La Sezione 3 dà le formule di triplicazione e le usa per $\cos 36^\circ$, che il Capitolo 2 trova con il triangolo aureo; confronta le due dimostrazioni con la classe. La Sezione 4 scrive il seno e il coseno come frazioni in $t = \tan\frac{x}{2}$ e trova tutti i punti della circonferenza goniometrica con coordinate razionali. Gli studenti spesso scrivono $\sin 2x = 2\sin x$ e dimenticano il segno nelle formule di bisezione; entrambi gli errori si vedono con un solo angolo di prova.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. scrivere $\sin 2a$, $\cos 2a$ e $\tan 2a$ mediante le funzioni di $a$, e usare le tre forme di $\cos 2a$;
2. sostituire $\sin^2 x$ e $\cos^2 x$ con espressioni in $\cos 2x$, e trovare il seno, il coseno e la tangente della metà di un angolo con il segno giusto;
3. usare le formule di triplicazione, e dimostrare di nuovo con esse che $\cos 36^\circ = \frac{1 + \sqrt5}{4}$;
4. scrivere $\sin x$ e $\cos x$ in funzione di $t = \tan\frac{x}{2}$, e usarlo per trovare le terne pitagoriche.

## Che cosa ti serve

Dal Capitolo 9 ti servono le formule di addizione e sottrazione del @thm:afm-addition, la formula per $\tan(a + b)$ del @thm:afm-tangent e la forma armonica del @thm:afm-harmonic. Dal Capitolo 2 ti servono i valori esatti per $30^\circ$, $45^\circ$ e $60^\circ$ (@prop:spa-values), e è utile conoscere i valori per $15^\circ$ e $36^\circ$ trovati lì. Dal Capitolo 5 ti serve il punto $(\cos\theta, \sin\theta)$ dell'angolo $\theta$ (@def:uci-sin-cos), le regole di simmetria (@thm:uci-symmetry) e i segni del seno e del coseno nei quattro quadranti. Dal Capitolo 6 ti servono i radianti. Dal Capitolo 8 ti serve $\sin^2\theta + \cos^2\theta = 1$. Da S12 ti servono le terne pitagoriche (@def:pyth-triple), e da S16 ti servono i triangoli isosceli e i triangoli simili.
