---
title: Sistemi di Morse-Smale
source: content/N10-dynamical-systems/04-structural-stability/06-sst-morse-smale.md
source_hash: "07fe3238"
translator: agent
reviewed_by: ""
---

In dimensione più alta una varietà stabile e una instabile possono incontrarsi senza che la situazione sia fragile, purché si incontrino trasversalmente.

## Le condizioni

::: definition def:sst-morse-smale (Sistema di Morse-Smale)
Un flusso su una superficie compatta o su una regione compatta di $\mathbb{R}^n$ è un **sistema di Morse-Smale** se

1. i suoi punti non erranti sono i punti di un numero finito di equilibri e orbite periodiche, tutti iperbolici;
2. per due qualsiasi di essi, la varietà instabile del primo e la varietà stabile del secondo si incontrano trasversalmente (@def:stm-transverse) in ogni punto comune.

Un diffeomorfismo è un sistema di Morse-Smale se vale la stessa condizione con un numero finito di punti periodici iperbolici al posto degli equilibri e delle orbite periodiche.
:::

Su una superficie, la condizione 2 dice che non esistono connessioni tra selle. Infatti la varietà instabile di una sella e la varietà stabile di una sella sono curve e, se si incontrano in un punto $x$, contengono l'orbita di $x$. Sono tutte e due tangenti al campo vettoriale in $x$, quindi le loro rette tangenti coincidono e non generano il piano. Altri incontri, come una curva instabile che entra nel bacino aperto di un pozzo, sono trasversali. Quindi su una superficie compatta orientabile le condizioni del @thm:sst-peixoto dicono esattamente che il flusso è di Morse-Smale. I diffeomorfismi del @thm:sst-interval sono i diffeomorfismi di Morse-Smale crescenti di un intervallo.

## Flussi gradiente

Sia $V$ una funzione di classe $C^2$ sul toro, cioè una funzione su $\mathbb{R}^2$ di periodo $1$ in ogni variabile. Il suo flusso gradiente è $x' = -\nabla V(x)$, come nella @def:lyap-gradient-system. Lungo una soluzione, $\frac{d}{dt} V(x(t)) = -|\nabla V(x(t))|^2$, quindi $V$ decresce strettamente tranne nei punti critici, che sono gli equilibri. La linearizzazione in un punto critico è $-\operatorname{Hess} V$, una matrice simmetrica con autovalori reali. Un punto critico è *non degenere* se l'hessiana è invertibile, e allora l'equilibrio è iperbolico: una sorgente in un massimo, un pozzo in un minimo e una sella in un punto di sella di $V$.

Un flusso gradiente non ha orbite periodiche, poiché $V$ decresce. I suoi punti non erranti sono i punti critici. Infatti se $x$ non è critico, allora $V(\varphi_1(x)) < V(x)$ e per continuità esiste un intorno $U$ di $x$ tale che $V(\varphi_1(y)) < \inf_U V$ per $y \in U$. Poiché $V$ decresce lungo le orbite, $\varphi_t(U)$ non incontra $U$ per ogni $t \ge 1$. Quindi un flusso gradiente i cui punti critici sono non degeneri soddisfa la condizione 1, ed è di Morse-Smale quando le sue varietà stabile e instabile si incontrano trasversalmente.

::: example ex:sst-torus-gradient (Un flusso gradiente sul toro)
Sia $V(x, y) = \cos 2\pi x + \cos 2\pi y$ sul toro. Il suo flusso gradiente è
$$ x' = 2\pi \sin 2\pi x , \qquad y' = 2\pi \sin 2\pi y . $$ {#eq:sst-torus-flow}
I punti critici sono i punti con $\sin 2\pi x = \sin 2\pi y = 0$: il massimo $(0, 0)$ con $V = 2$, il minimo $(\frac12, \frac12)$ con $V = -2$ e le selle $(\frac12, 0)$ e $(0, \frac12)$ con $V = 0$. La linearizzazione in $(a, b)$ è $\operatorname{diag}(4\pi^2 \cos 2\pi a, \, 4\pi^2 \cos 2\pi b)$, quindi tutti e quattro sono iperbolici. Le due equazioni sono separate, e $\tan \pi x(t) = e^{4\pi^2 t} \tan \pi x(0)$, quindi le orbite sono le curve $\tan \pi y = k \tan \pi x$.

Nella sella $(\frac12, 0)$ la direzione $x$ si contrae e la direzione $y$ si dilata. La sua varietà instabile è la circonferenza $x = \frac12$ privata del minimo, e la sua varietà stabile è la circonferenza $y = 0$ privata del massimo. Per la sella $(0, \frac12)$ i ruoli sono scambiati: la varietà instabile è la circonferenza $y = \frac12$ e la varietà stabile è la circonferenza $x = 0$, private del minimo e del massimo. La varietà instabile di ogni sella non incontra la varietà stabile dell'altra, e ogni altro incontro avviene con l'insieme stabile aperto del minimo o l'insieme instabile aperto del massimo. Quindi il flusso è di Morse-Smale (@fig:sst-morse-smale).
:::

::: figure fig:sst-morse-smale {fig=n10-sst-morse-smale width=0.55}
Il flusso gradiente (@eq:sst-torus-flow) di $V = \cos 2\pi x + \cos 2\pi y$ sul toro, disegnato sul quadrato unitario con i lati opposti incollati. I quattro angoli formano un solo punto, il massimo (punto vuoto), e il centro è il minimo (punto pieno). Le varietà instabili delle selle $(\frac12, 0)$ e $(0, \frac12)$ sono le rette $x = \frac12$ e $y = \frac12$ (in colore), e le loro varietà stabili sono i lati (linee tratteggiate). Le orbite grigie vanno dal massimo al minimo.
:::

Non tutti i flussi gradiente sono di Morse-Smale. Metti in piedi su un tavolo un toro di rotazione e sia $V$ l'altezza. I suoi quattro punti critici sono il punto più basso e il più alto del toro, e il punto più basso e il più alto del foro. I due punti critici sul foro sono selle, e la circonferenza interna del foro contiene due orbite che vanno dalla sella superiore a quella inferiore. Sono connessioni tra selle, quindi il flusso non è di Morse-Smale, e una leggera inclinazione del toro le elimina (@exr:sst-upright-torus).

## Il teorema di Palis e Smale

::: theorem thm:sst-palis-smale (I sistemi di Morse-Smale sono stabili)
Un flusso di Morse-Smale su una varietà compatta, e un diffeomorfismo di Morse-Smale di una varietà compatta, sono strutturalmente stabili.
:::

Il teorema è dovuto a Palis e Smale [@palis1970], ed è enunciato qui senza dimostrazione. La dimostrazione estende quella di Peixoto del @thm:sst-peixoto. Vicino a ogni equilibrio e ogni orbita periodica il teorema di Hartman-Grobman dà una coniugazione. La trasversalità permette di estenderla lungo le varietà stabile e instabile, dalle sorgenti verso gli pozzi, mentre le varietà di un sistema vicino restano trasversali.

In dimensione più alta i sistemi di Morse-Smale non sono densi e i sistemi stabili possono essere molto più complicati. L'applicazione del gatto è strutturalmente stabile per il @thm:sst-cat-map, ma i suoi punti periodici sono densi, quindi ogni punto è non errante e l'applicazione non è di Morse-Smale. È l'esempio più semplice di un diffeomorfismo iperbolico in ogni punto. Anosov [@anosov1967] dimostrò che tutti questi diffeomorfismi e flussi sono strutturalmente stabili. Un punto omoclinico trasversale (@sec:stm-homoclinic) sopravvive a una piccola perturbazione di un'applicazione, e il Capitolo 9 mostra che lì vicino c'è un ferro di cavallo con infiniti punti periodici. Quindi le applicazioni con un punto omoclinico trasversale formano un insieme aperto e nessuna è di Morse-Smale. La rassegna di Smale [@smale1967] propose come condizione di stabilità l'iperbolicità dell'insieme dei punti non erranti, e non che questo sia finito.

::: check chk:sst-morse-smale
1. Trova i punti critici di $V(x, y) = \cos 2\pi x$ sul toro. Sono non degeneri?
2. Per l'@eq:sst-torus-flow, quale orbita passa per $(\frac14, \frac14)$, e dove inizia e dove finisce?
3. Perché un pozzo e una sorgente non possono mai dare una connessione tra selle nel senso della @def:sst-saddle-connection?
:::
