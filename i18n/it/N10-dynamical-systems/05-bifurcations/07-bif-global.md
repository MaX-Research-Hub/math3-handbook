---
title: Biforcazioni globali
source: content/N10-dynamical-systems/05-bifurcations/07-bif-global.md
source_hash: "8f03ad37"
translator: agent
reviewed_by: ""
---

Le biforcazioni viste finora avvengono vicino a un punto fisso e si trovano dai suoi coefficienti di Taylor. Un'orbita periodica può anche apparire o scomparire lontano da qualsiasi equilibrio che cambi tipo. Allora l'analisi locale negli equilibri non vede niente, e la biforcazione si chiama **globale**. Questa sezione tratta le due che fanno finire un'orbita periodica di un flusso nel piano e ne portano il periodo all'infinito: l'orbita incontra un punto di sella, oppure sull'orbita appare un sella-nodo.

## Un cappio omoclinico

Un'orbita [omoclinica]{.idx} di un punto di sella $p$ è un'orbita diversa da $p$ che tende a $p$ sia per $t \to \infty$ sia per $t \to -\infty$. Sta sia nella varietà stabile sia in quella instabile di $p$. Nel piano racchiude, insieme a $p$, una regione, ed è una connessione tra selle da $p$ a se stesso, quindi per il @thm:sst-peixoto un campo con un'orbita omoclinica non è strutturalmente stabile. In una famiglia, un'orbita omoclinica esiste di solito solo per parametri isolati. Una **biforcazione omoclinica** è la variazione del ritratto di fase in un parametro di questo tipo. Da un lato esiste un'orbita periodica vicina al cappio omoclinico. Quando il parametro tende al valore critico l'orbita cresce fino al cappio, e il suo periodo tende a infinito.

::: example ex:bif-homoclinic (Un ciclo che cresce fino a un cappio omoclinico)
Il sistema
$$ x' = y , \qquad y' = \mu y + x - x^2 + xy $$ {#eq:bif-homoclinic}
è studiato in [@strogatz2018, Sezione 8.4]. I suoi equilibri sono $(0, 0)$ e $(1, 0)$. In $(0, 0)$ la matrice jacobiana $\left(\begin{smallmatrix} 0 & 1 \\ 1 & \mu \end{smallmatrix}\right)$ ha determinante $-1$, quindi l'origine è un punto di sella, con autovalori $\lambda_\pm = \frac12 (\mu \pm \sqrt{\mu^2 + 4})$. In $(1, 0)$ la matrice è $\left(\begin{smallmatrix} 0 & 1 \\ -1 & \mu + 1 \end{smallmatrix}\right)$, con determinante $1$ e traccia $\mu + 1$. Quindi $(1, 0)$ è un fuoco che perde stabilità in $\mu = -1$, con $\alpha(\mu) = \frac12 (\mu + 1)$ e $\omega(-1) = 1$. Con $u = x - 1$ il sistema in $\mu = -1$ è $u' = y$, $y' = -u - u^2 + uy$, il cui primo coefficiente di Ljapunov è $-\frac18$ (@exr:bif-lyapunov-system). Quindi nasce un'orbita periodica stabile in $\mu = -1$, di raggio circa $2\sqrt{\mu + 1}$ per il @thm:bif-hopf. Per $\mu = -0.99$ la previsione è $0.2$, e l'orbita calcolata incontra l'asse $x$ alle distanze $0.186$ e $0.213$ da $(1, 0)$, alla sua destra e alla sua sinistra.

Quando $\mu$ cresce, l'orbita si allarga verso il punto di sella. Segui il ramo della varietà instabile dell'origine che esce in $x > 0$. Per $\mu < \mu_c$ gira attorno a $(1, 0)$ e tende all'orbita periodica dall'esterno. Per $\mu > \mu_c$ passa all'esterno della varietà stabile dell'origine e fugge. In $\mu = \mu_c$ ritorna nell'origine, ed è un'orbita omoclinica. Una bisezione su questo comportamento, con il metodo di Runge-Kutta con passo $0.001$, dà
$$ \mu_c = -0.86455 . $$
Quando $\mu$ tende a $\mu_c$ dal basso, l'orbita periodica passa sempre più tempo vicino al punto di sella. I periodi calcolati sono $10.25$ in $\mu_c - 10^{-2}$, $13.73$ in $\mu_c - 10^{-3}$ e $17.23$ in $\mu_c - 10^{-4}$. Ogni fattore $10$ aggiunge circa $3.5 = 1.52 \cdot \ln 10$, ed è $1/\lambda_+ = 1.52$ in $\mu_c$. Quindi il periodo cresce come $-\ln(\mu_c - \mu)/\lambda_+$, come per un'orbita che passa a una distanza proporzionale a $\mu_c - \mu$ da un punto di sella (@exr:bif-homoclinic-period). Per $\mu > \mu_c$ non esistono orbite periodiche vicine all'orbita omoclinica (@fig:bif-homoclinic).
:::

::: figure fig:bif-homoclinic {fig=n10-bif-homoclinic panels=3 width=1.0}
Il sistema dell'@eq:bif-homoclinic con il punto di sella in $(0, 0)$ e il fuoco in $(1, 0)$. (a) $\mu = -0.92$: il ramo destro della varietà instabile del punto di sella (in nero) si avvolge sull'orbita periodica stabile (in colore). (b) $\mu = \mu_c = -0.86455$: il ramo ritorna al punto di sella lungo la varietà stabile e forma un cappio omoclinico. (c) $\mu = -0.8$: il ramo passa all'esterno e fugge, e non ci sono orbite periodiche.
:::

L'orbita che cresce fino al cappio è attrattiva, perché la sella ha $\lambda_+ + \lambda_- = \mu_c < 0$. Vicino alla sella la contrazione $e^{\lambda_- t}$ prevale sulla dilatazione $e^{\lambda_+ t}$, e l'orbita passa lì la maggior parte del tempo. Quando $\lambda_+ + \lambda_- > 0$ l'orbita periodica vicina all'orbita omoclinica è invece repulsiva [@kuznetsov2004, Sezione 6.2].

## Un sella-nodo su una circonferenza invariante

Nella seconda biforcazione globale su un'orbita periodica compare una piega. Il modello è l'equazione
$$ \theta' = \mu - \sin\theta $$ {#eq:bif-snic}
sulla circonferenza, l'oscillatore non uniforme di [@strogatz2018, Sezione 4.3]. Descrive anche un pendolo molto smorzato mosso da un momento costante. Per $|\mu| < 1$ ha i due equilibri con $\sin\theta = \mu$: il punto $\arcsin\mu$, dove la derivata $-\cos\theta$ è negativa, è attrattivo, e $\pi - \arcsin\mu$ è repulsivo. In $\mu = 1$ si incontrano in $\theta = \pi/2$ in una piega, e per $\mu > 1$ non ci sono equilibri e ogni soluzione percorre la circonferenza. Nel piano, il sistema $r' = r(1 - r^2)$ con l'@eq:bif-snic ha la circonferenza invariante $r = 1$. Per $|\mu| < 1$ la circonferenza contiene un nodo e un punto di sella. Per $\mu > 1$ è un'orbita periodica attrattiva. Questo **sella-nodo su una circonferenza invariante** è il secondo modo in cui il periodo di un'orbita periodica diventa infinito.

::: proposition prop:bif-snic-period (Periodo vicino a un sella-nodo su una circonferenza)
Per $\mu > 1$ ogni soluzione dell'@eq:bif-snic è periodica modulo $2\pi$, con periodo
$$ T(\mu) = \int_0^{2\pi} \frac{d\theta}{\mu - \sin\theta} = \frac{2\pi}{\sqrt{\mu^2 - 1}} . $$
Per $\mu \to 1$ dall'alto, $T(\mu) \sqrt{\mu - 1} \to \sqrt2 \, \pi$.
:::

::: proof
Poiché $\theta' \ge \mu - 1 > 0$, la soluzione raggiunge $\theta + 2\pi$ dopo il tempo $\int d\theta/\theta'$ per un giro, e la funzione integranda è $2\pi$-periodica, quindi il tempo è lo stesso per ogni giro e per ogni punto iniziale. Per l'integrale, prendi $\theta$ in $(-\pi, \pi)$ e sostituisci $t = \tan(\theta/2)$, quindi $\sin\theta = 2t/(1 + t^2)$ e $d\theta = 2 \, dt/(1 + t^2)$:
$$ T = \int_{-\infty}^{\infty} \frac{2 \, dt}{\mu(1 + t^2) - 2t} = \int_{-\infty}^{\infty} \frac{2 \, dt}{\mu (t - 1/\mu)^2 + (\mu^2 - 1)/\mu} = \frac{2\pi}{\sqrt{\mu^2 - 1}} , $$
poiché $\int_{\mathbb{R}} ds/(\mu s^2 + k) = \pi/\sqrt{\mu k}$ per $\mu, k > 0$. Infine $\mu^2 - 1 = (\mu - 1)(\mu + 1)$ e $\mu + 1 \to 2$.
:::

Il tasso $1/\sqrt{\mu - 1}$ è quello di ogni piega. Vicino a $\theta = \pi/2$ scrivi $\theta = \pi/2 + u$; allora $\theta' = (\mu - 1) + u^2/2 + O(u^4)$, e il tempo per attraversare il collo di bottiglia è vicino a $\int_{\mathbb{R}} du/((\mu - 1) + u^2/2) = \sqrt2 \, \pi/\sqrt{\mu - 1}$. Il resto della circonferenza richiede un tempo limitato. Lo stesso calcolo ha dato il tempo di attraversamento della piega di un'applicazione nella @sec:bif-saddle-node. Poiché il periodo tende a infinito mentre l'orbita conserva la sua dimensione (@fig:bif-snic), questa è chiamata anche **biforcazione a periodo infinito** [@strogatz2018, Sezione 8.4]. In una biforcazione omoclinica il periodo cresce solo come un logaritmo.

::: figure fig:bif-snic {fig=n10-bif-snic panels=2 width=1.0}
Il sella-nodo su una circonferenza invariante, $r' = r(1 - r^2)$, $\theta' = \mu - \sin\theta$. (a) Per $\mu = 0.95$ la circonferenza $r = 1$ contiene un nodo (punto pieno) e un punto di sella (punto vuoto), e le soluzioni dall'interno e dall'esterno tendono al nodo. Per $\mu > 1$ il nodo e il punto di sella scompaiono, e la circonferenza è un'orbita periodica. (b) Il periodo $2\pi/\sqrt{\mu^2 - 1}$ in funzione di $\mu$ (in colore), il suo andamento asintotico $\sqrt2\,\pi/\sqrt{\mu - 1}$ (tratteggiato), e i periodi misurati integrando l'@eq:bif-snic con il metodo di Runge-Kutta (punti).
:::

## Un catalogo

La tabella raccoglie le biforcazioni del capitolo con un parametro. La prima colonna dice che cosa perde l'iperbolicità.

| al parametro critico | nome | che cosa accade | sezione |
|:--|:--|:--|:--|
| autovalore $0$, moltiplicatore $1$ | piega (sella-nodo) | due punti fissi si incontrano e scompaiono | @sec:bif-saddle-node |
| lo stesso, con un punto fisso per ogni $\mu$ | transcritica | due punti fissi si scambiano la stabilità | @sec:bif-families |
| lo stesso, con una simmetria $x \mapsto -x$ | a forcone | un punto fisso si spezza in tre | @sec:bif-families |
| autovalori $\pm i\omega$ | Hopf | un'orbita periodica di raggio $\sim \sqrt{\lvert\mu\rvert}$ | @sec:bif-hopf |
| moltiplicatore $-1$ | flip | un ciclo di periodo $2$ | @sec:bif-flip |
| moltiplicatori $e^{\pm i\theta}$ | Neimark-Sacker | una curva chiusa invariante | @sec:bif-neimark-sacker |
| un'orbita omoclinica di un punto di sella | omoclinica | un'orbita periodica cresce fino al cappio, periodo $\sim -\ln\lvert\mu - \mu_c\rvert$ | questa sezione |
| una piega su un'orbita periodica | sella-nodo su una circonferenza invariante | l'orbita si spezza in un nodo e un punto di sella, periodo $\sim \lvert\mu - \mu_c\rvert^{-1/2}$ | questa sezione |

Due delle voci valgono per le orbite periodiche oltre che per i punti fissi. Con un'applicazione di Poincaré, un moltiplicatore $1$ di un'orbita periodica dà una piega di orbite periodiche, come nell'@eq:bif-subcritical-model in $\mu = -\frac14$. Un moltiplicatore $-1$ dà un raddoppio di periodo di orbite periodiche in dimensione almeno $3$. Con due parametri ci sono altre biforcazioni, nei punti dove si incontrano due delle condizioni [@kuznetsov2004, Capitoli 8 e 9].

::: check chk:bif-global
1. Per l'@eq:bif-snic con $\mu = 2$, calcola il periodo.
2. Perché l'analisi di Hopf in $(1, 0)$ nell'@ex:bif-homoclinic non vede la biforcazione omoclinica in $\mu_c$?
3. Se il periodo di un'orbita periodica cresce come $1/\sqrt{\mu - \mu_c}$ mentre scompare, quale delle due biforcazioni globali è la causa più probabile?
:::
