---
title: Le formule di addizione e sottrazione
source: content/S19-trigonometry/09-addition-formulas/index.md
source_hash: "154065c9"
translator: agent
reviewed_by: ""
---

Dal Capitolo 2 sappiamo il seno e il coseno di $30^\circ$, $45^\circ$ e $60^\circ$ in forma esatta. L'angolo $75^\circ$ è $45^\circ + 30^\circ$. Possiamo trovare $\sin 75^\circ$ a partire dai valori di $45^\circ$ e $30^\circ$? Il primo tentativo è $\sin 45^\circ + \sin 30^\circ = \frac{\sqrt2}{2} + \frac12 \approx 1.21$. Questo tentativo è sbagliato, perché un seno non è mai maggiore di 1. La @fig:afm-opening mostra il punto di $75^\circ$ sulla circonferenza goniometrica.

::: figure fig:afm-opening {fig=s19-afm-opening width=0.75}
I punti di $30^\circ$, $45^\circ$ e $75^\circ$ sulla circonferenza goniometrica. L'altezza del punto di $75^\circ$ è $\sin 75^\circ \approx 0.966$. È minore di 1 e molto minore di $\sin 45^\circ + \sin 30^\circ \approx 1.21$.
:::

Il seno di una somma non è la somma dei seni. Ma esiste una regola per il seno di una somma e una per il coseno di una somma. Queste sono le formule di addizione e sottrazione. Quasi tutte le identità della trigonometria vengono da qui: le formule di duplicazione e bisezione del Capitolo 10, molti passaggi del Capitolo 12 e più avanti le regole per i numeri complessi in S23. In questo capitolo dimostriamo le formule a partire da un solo fatto: una rotazione attorno al centro di una circonferenza non cambia la lunghezza di una corda.

::: note {for=teachers}
La Sezione 1 dimostra la formula per $\cos(a - b)$ per tutti gli angoli in una volta sola, con la formula della distanza e una rotazione; non ci sono casi separati per i quadranti. La Sezione 2 ne deduce le altre tre formule, usando i valori in $0$ e $\frac{\pi}{2}$, e verifica la formula per $\sin(a + b)$ con un disegno per angoli acuti. La Sezione 3 dà la formula per $\tan(a + b)$ e l'angolo tra due rette. La Sezione 4 scrive $a\sin x + b\cos x$ come un'onda $R\sin(x + \varphi)$. L'errore $\sin(a + b) = \sin a + \sin b$ è comune; chiedi agli studenti di verificare ogni nuova formula con due angoli di cui conoscono i valori.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. dimostrare la formula per $\cos(a - b)$ e dedurne le formule per $\cos(a + b)$, $\sin(a + b)$ e $\sin(a - b)$;
2. trovare valori esatti come $\sin 75^\circ$ e $\cos 15^\circ$;
3. usare la formula per $\tan(a + b)$ e trovare l'angolo tra due rette a partire dalle loro pendenze;
4. scrivere $a\sin x + b\cos x$ come $R\sin(x + \varphi)$ e trovare il suo valore massimo e il suo valore minimo.

## Che cosa ti serve

Dal Capitolo 2 ti servono i valori esatti del seno e del coseno di $30^\circ$, $45^\circ$ e $60^\circ$. Dal Capitolo 5 ti serve il punto di un angolo sulla circonferenza goniometrica: l'angolo $\theta$ ha per punto $(\cos\theta, \sin\theta)$. Una rotazione attorno all'origine di un angolo $\varphi$ porta il punto di $\theta$ nel punto di $\theta + \varphi$. Il Capitolo 5 dà anche alla retta passante per l'origine con angolo $\theta$ la pendenza $\tan\theta$. Dal Capitolo 6 ti servono i radianti e dal Capitolo 8 ti serve $\sin^2\theta + \cos^2\theta = 1$. Da S16 ti serve la formula della distanza @eq:pyt-distance e da S12 il fatto che una rotazione è un'isometria, quindi conserva tutte le distanze (@def:mov-rigid).
