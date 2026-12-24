---
title: "Intorno alla circonferenza: angoli di qualsiasi ampiezza"
source: content/S19-trigonometry/05-any-angle/index.md
source_hash: "85066ba1"
translator: agent
reviewed_by: ""
---

Una ruota panoramica ha raggio 10 m e il suo centro $C$ si trova a 12 m sopra il suolo. Un sedile parte dal punto $A$, alla stessa altezza del centro, e la ruota gira in senso antiorario. A che altezza si trova il sedile dopo che la ruota ha ruotato di un angolo $\theta$? Per $\theta = 30^\circ$ un triangolo rettangolo con ipotenusa 10 dà la risposta: il sedile è a $10 \sin 30^\circ = 5$ m sopra il centro, cioè a 17 m. Per $\theta = 150^\circ$ o $\theta = 210^\circ$ non esiste un triangolo rettangolo con questo angolo, e il seno del Capitolo 1 non ha significato. Eppure il sedile ha un'altezza, come mostra la @fig:uci-opening.

::: figure fig:uci-opening {fig=s19-uci-opening width=0.65}
Una ruota con raggio 10 m e centro $C$ alla quota di 12 m. Dopo una rotazione di $30^\circ$ o $150^\circ$ a partire da $A$, il sedile si trova a 17 m di altezza. Dopo una rotazione di $210^\circ$, si trova a 7 m.
:::

In questo capitolo un angolo diventa una quantità di rotazione. Può essere maggiore di $180^\circ$, maggiore di $360^\circ$ oppure negativo. Collochiamo l'angolo al centro di una circonferenza di raggio 1 e leggiamo il seno e il coseno come coordinate di un punto su questa circonferenza. Per gli angoli acuti la nuova definizione dà gli stessi valori di prima. Per gli altri angoli i valori si ricavano da quelli acuti mediante simmetrie e rotazioni della circonferenza. Alla fine del capitolo l'altezza del sedile è $12 + 10 \sin\theta$ per ogni angolo $\theta$.

::: note {for=teachers}
La Sezione 1 colloca un angolo in posizione normale e lo tratta come una rotazione, con un segno; gli angoli coterminali differiscono di giri interi. La Sezione 2 definisce $\cos\theta$ e $\sin\theta$ come le coordinate del punto $P(\theta)$ sulla circonferenza goniometrica. Dimostra che ciò coincide con i rapporti del Capitolo 1 per gli angoli acuti e determina i segni nei quattro quadranti. La Sezione 3 introduce l'angolo di riferimento e dimostra le regole per $-\theta$, $180^\circ - \theta$, $180^\circ + \theta$ e $90^\circ - \theta$ mediante le simmetrie e il mezzo giro di S12. La Sezione 4 dà le coordinate $(r\cos\theta, r\sin\theta)$ di un punto qualsiasi, la pendenza di una retta come tangente del suo angolo di inclinazione e la regola per un quarto di giro. Il capitolo usa sempre i gradi; i radianti arrivano nel Capitolo 6. Gli studenti che hanno imparato a memoria «SOH CAH TOA» potrebbero opporsi a una definizione senza triangolo. Fa' loro confrontare la nuova definizione con la vecchia per gli angoli acuti, come nella @prop:uci-agree.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. disegnare un angolo di qualsiasi ampiezza in posizione normale e trovare gli angoli che condividono il suo lato finale;
2. definire il seno, il coseno e la tangente di un angolo qualsiasi mediante la circonferenza goniometrica e determinarne i segni in ogni quadrante;
3. trovare i valori esatti per angoli come $120^\circ$, $225^\circ$, $-30^\circ$ e $750^\circ$ a partire da un angolo di riferimento;
4. dimostrare e usare le regole per $\sin(-\theta)$, $\sin(180^\circ - \theta)$, $\sin(180^\circ + \theta)$, $\sin(90^\circ - \theta)$ e le regole analoghe per il coseno;
5. scrivere un punto come $(r\cos\theta, r\sin\theta)$ e trovare la pendenza di una retta a partire dal suo angolo di inclinazione.

## Che cosa ti serve

Dal Capitolo 1 ti servono il [[sine-of-angle|seno]], il [[cosine-of-angle|coseno]] e la [[tangent-of-angle|tangente]] di un angolo acuto come rapporti tra lati (@def:rtt-trig), e dal Capitolo 2 i loro valori esatti per $30^\circ$, $45^\circ$ e $60^\circ$. Da S12 ti servono le simmetrie rispetto agli assi e rispetto alla retta $y = x$ (@prop:mov-flip-axes, @prop:mov-flip-diagonal), il mezzo giro (@prop:mov-half-turn) e il quarto di giro (@prop:mov-quarter-turn) rispetto all'origine. Da S16 ti serve la formula della distanza @eq:pyt-distance. Da S14 ti serve la [[slope-of-line|pendenza]] di una retta.
