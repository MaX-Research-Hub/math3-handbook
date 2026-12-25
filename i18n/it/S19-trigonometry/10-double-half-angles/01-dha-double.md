---
title: Formule di duplicazione
source: content/S19-trigonometry/10-double-half-angles/01-dha-double.md
source_hash: "d00cbd11"
translator: agent
reviewed_by: ""
---

Le formule di addizione e sottrazione valgono per tutti gli angoli $a$ e $b$, anche quando $b = a$. Allora $a + b = 2a$, e le formule per $\sin(a + b)$ e $\cos(a + b)$ diventano le formule per $\sin 2a$ e $\cos 2a$.

## Le formule

::: theorem thm:dha-double (Formule di duplicazione)
Per ogni angolo $a$,
$$ \sin 2a = 2\sin a \cos a , \qquad \cos 2a = \cos^2 a - \sin^2 a = 2\cos^2 a - 1 = 1 - 2\sin^2 a . $$ {#eq:dha-double}
Se esistono sia $\tan a$ sia $\tan 2a$, allora
$$ \tan 2a = \frac{2\tan a}{1 - \tan^2 a} . $$ {#eq:dha-tan-double}
:::

::: proof
Poni $b = a$ nell'@eq:afm-addition:
$$ \sin 2a = \sin a \cos a + \cos a \sin a = 2\sin a \cos a , \qquad \cos 2a = \cos a \cos a - \sin a \sin a = \cos^2 a - \sin^2 a . $$
Sostituisci $\sin^2 a$ con $1 - \cos^2 a$ per ottenere $2\cos^2 a - 1$, oppure sostituisci $\cos^2 a$ con $1 - \sin^2 a$ per ottenere $1 - 2\sin^2 a$. Per la tangente, poni $b = a$ nella formula per $\tan(a + b)$ del @thm:afm-tangent.
:::

Queste sono le **formule di duplicazione**. L'apertura del capitolo ha dimostrato la prima con le aree, ma solo per $0 < 2a < \pi$. La dimostrazione qui vale per ogni angolo, anche per angoli negativi e per angoli maggiori di un giro completo.

Il coseno di un angolo doppio ha tre forme. Scegli la forma che si adatta ai dati. Se conosci solo $\cos a$, usa $2\cos^2 a - 1$. Se conosci solo $\sin a$, usa $1 - 2\sin^2 a$. Non serve conoscere l'altra funzione, né il suo segno.

::: example ex:dha-from-sine (Dal seno all'angolo doppio)
Sia $\sin a = \frac35$ con $\frac{\pi}{2} < a < \pi$. Trova $\sin 2a$, $\cos 2a$ e $\tan 2a$.

L'angolo $a$ sta nel secondo quadrante, quindi $\cos a < 0$ e $\cos a = -\sqrt{1 - \frac{9}{25}} = -\frac45$. Allora
$$ \sin 2a = 2 \cdot \frac35 \cdot \left(-\frac45\right) = -\frac{24}{25} , \qquad \cos 2a = 1 - 2 \cdot \frac{9}{25} = \frac{7}{25} , \qquad \tan 2a = \frac{\sin 2a}{\cos 2a} = -\frac{24}{7} . $$
Controlla i segni: $\pi < 2a < 2\pi$, quindi $\sin 2a$ deve essere negativo. Verifica con la terza formula: $\tan a = -\frac34$, e $\frac{2 \cdot (-3/4)}{1 - 9/16} = \frac{-3/2}{7/16} = -\frac{24}{7}$.
:::

::: example ex:dha-square-sum (Il quadrato di una somma)
Per ogni $x$,
$$ (\sin x + \cos x)^2 = \sin^2 x + 2\sin x \cos x + \cos^2 x = 1 + \sin 2x . $$
Quindi se $\sin x + \cos x = \frac12$, allora $1 + \sin 2x = \frac14$ e $\sin 2x = -\frac34$. Abbiamo trovato $\sin 2x$ senza determinare $x$.
:::

::: example ex:dha-four (Il coseno dell'angolo quadruplo)
Poni $c = \cos a$. Usa la formula di duplicazione due volte:
$$ \cos 4a = 2\cos^2 2a - 1 = 2\left(2c^2 - 1\right)^2 - 1 = 8c^4 - 8c^2 + 1 . $$
Verifica con $a = 60^\circ$: allora $c = \frac12$ e $8 \cdot \frac{1}{16} - 8 \cdot \frac14 + 1 = -\frac12$, che è $\cos 240^\circ$.
:::

Allo stesso modo, $\cos na$ è un polinomio in $\cos a$ per ogni numero intero $n$. La Sezione 3 trova il polinomio per $n = 3$.

::: pitfall pit:dha-double (Raddoppiare l'angolo)
Le uguaglianze $\sin 2x = 2\sin x$ e $\cos 2x = 2\cos x$ sono false. Verifica con $x = 90^\circ$: $\sin 180^\circ = 0$, ma $2\sin 90^\circ = 2$. Il fattore 2 sta davanti al prodotto $\sin x \cos x$, non davanti a $\sin x$.
:::

::: check chk:dha-double
1. Sia $\cos a = \frac{5}{13}$ con $0 < a < \frac{\pi}{2}$. Trova $\sin 2a$ e $\cos 2a$.
2. Trova i valori di $2\sin 75^\circ \cos 75^\circ$ e $\cos^2 15^\circ - \sin^2 15^\circ$.
3. Dimostra che $(\cos x - \sin x)(\cos x + \sin x) = \cos 2x$ per ogni $x$.
:::
