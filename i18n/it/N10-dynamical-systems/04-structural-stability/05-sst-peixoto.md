---
title: Flussi nel piano
source: content/N10-dynamical-systems/04-structural-stability/05-sst-peixoto.md
source_hash: "490e15fb"
translator: agent
reviewed_by: ""
---

Per i flussi le domande sono le stesse delle applicazioni, ma cambia ciò che conta come «stessa dinamica». Questa sezione dà la nozione giusta, mostra due modi in cui un flusso nel piano può non essere stabile ed enuncia il teorema di Andronov, Pontryagin e Peixoto.

## Equivalenza dei flussi

Una coniugazione di flussi, come nella @def:lzn-conjugate ma su tutta la regione, conserva il tempo. Manda la soluzione per $x$ al tempo $t$ nella soluzione per $h(x)$ al tempo $t$. Quindi conserva i periodi delle orbite periodiche. Una piccola variazione di un campo vettoriale cambia questi periodi, quindi nessun flusso con un'orbita periodica può essere stabile a meno di coniugazione. La nozione giusta dimentica il tempo e conserva le orbite con la loro direzione. Due flussi sono *topologicamente equivalenti* se un omeomorfismo $h$ manda ogni orbita del primo su un'orbita del secondo, conservando la direzione del tempo.

Un'equivalenza manda gli equilibri negli equilibri, poiché sono le orbite ridotte a un solo punto, e le orbite periodiche nelle orbite periodiche, poiché sono le orbite che sono curve chiuse. Conserva gli insiemi limite della @def:pbt-omega-limit: $h(\omega(x)) = \omega(h(x))$ e $h(\alpha(x)) = \alpha(h(x))$, perché $h$ manda la semiorbita positiva nella semiorbita positiva dell'orbita immagine. Per i campi vettoriali $X$ e $Y$, $d_1(X, Y)$ è la distanza massima tra i loro valori e tra le loro derivate, come nella @def:sst-c1-distance; su una superficie chiusa si misura in un numero finito di carte che la ricoprono. Sia $X$ un campo vettoriale su una regione compatta del piano o su una superficie chiusa. È strutturalmente stabile se esiste $\varepsilon > 0$ tale che ogni campo $Y$ di classe $C^1$ con $d_1(X, Y) < \varepsilon$ ha un flusso topologicamente equivalente al flusso di $X$.

## Connessioni a sella

::: definition def:sst-saddle-connection (Connessione a sella)
Un'orbita di un flusso nel piano che sta nella varietà instabile di una sella $p$ e nella varietà stabile di una sella $q$ è una **connessione tra selle**. Quando $p = q$, è un'orbita omoclinica.
:::

Il limite $\alpha$ e il limite $\omega$ di una connessione tra selle sono selle, quindi un'equivalenza la manda in una connessione tra selle.

::: proposition prop:sst-saddle-connection (Una connessione tra selle si spezza)
Per ogni $\varepsilon \in \mathbb{R}$ il sistema
$$ x' = 1 - x^2 , \qquad y' = xy + \varepsilon $$ {#eq:sst-connection-system}
ha esattamente due equilibri, le selle $(-1, \varepsilon)$ e $(1, -\varepsilon)$. Per $\varepsilon = 0$ il segmento $\{ (x, 0) : -1 < x < 1 \}$ è una connessione tra selle. Per $\varepsilon \ne 0$ il sistema non ha connessioni tra selle, e il suo flusso non è topologicamente equivalente al flusso per $\varepsilon = 0$.
:::

::: proof
Gli equilibri hanno $x = \pm 1$ e quindi $y = \mp \varepsilon$. In $(-1, \varepsilon)$ la matrice jacobiana è $\left(\begin{smallmatrix} 2 & 0 \\ \varepsilon & -1 \end{smallmatrix}\right)$, e in $(1, -\varepsilon)$ è $\left(\begin{smallmatrix} -2 & 0 \\ -\varepsilon & 1 \end{smallmatrix}\right)$, quindi sono due selle. Le rette $x = \pm 1$ sono invarianti, e su queste rette le orbite diverse dalle selle lasciano ogni insieme limitato. Nella striscia $|x| < 1$, $x$ cresce da $-1$ a $1$ lungo ogni orbita, e nelle regioni $|x| > 1$ le orbite vanno all'infinito in una direzione del tempo. Quindi una connessione tra selle deve stare nella striscia, e va da $(-1, \varepsilon)$ a $(1, -\varepsilon)$.

Lungo un'orbita nella striscia possiamo porre $x = \tanh t$. Allora $y' = y \tanh t + \varepsilon$ è lineare e con $\gamma(t) = 2\arctan e^t$, la funzione di Gudermann più $\frac\pi2$, la cui derivata è $\operatorname{sech} t$, le sue soluzioni sono
$$ y(t) = \cosh t \, \big( C + \varepsilon \gamma(t) \big) . $$
Per $t \to -\infty$, $\cosh t \to \infty$ e $\gamma(t) \to 0$, quindi $y$ resta limitata solo per $C = 0$, e allora $y \to \varepsilon$. Per $t \to \infty$, $\gamma(t) \to \pi$, quindi $y$ resta limitata solo per $C = -\pi\varepsilon$, e allora $y \to -\varepsilon$. Quindi il ramo di $W^u(-1, \varepsilon)$ nella striscia e il ramo di $W^s(1, -\varepsilon)$ nella striscia sono
$$ y = \varepsilon \cosh t \gamma(t) , \qquad y = -\varepsilon \cosh t \, \big( \pi - \gamma(t) \big) , $$ {#eq:sst-connection-branches}
che attraversano la retta $x = 0$ in $y = \frac{\pi}{2}\varepsilon$ e in $y = -\frac{\pi}{2}\varepsilon$. Sono la stessa orbita solo per $\varepsilon = 0$, quando tutte e due sono $y = 0$. Un'equivalenza dal flusso per $\varepsilon = 0$ al flusso per $\varepsilon \ne 0$ manderebbe una connessione tra selle in una connessione tra selle, e non ce n'è nessuna.
:::

La distanza tra i due rami in $x = 0$ è $\pi\varepsilon$, e la variazione del campo vettoriale è $\varepsilon$ nella distanza $C^1$, su qualsiasi regione limitata. Per $\varepsilon > 0$ il ramo instabile passa sopra il ramo stabile, e per $\varepsilon < 0$ sotto, come nella @fig:sst-opening.

## Un centro si spezza

::: proposition prop:sst-center (Un centro non è stabile)
Per $\varepsilon \in \mathbb{R}$ sia
$$ x' = -y + \varepsilon x , \qquad y' = x + \varepsilon y . $$ {#eq:sst-center-family}
Per $\varepsilon = 0$ ogni orbita diversa da $0$ è una circonferenza. Per $\varepsilon \ne 0$ nessuna orbita è chiusa, tranne l'equilibrio $0$. Sul disco di raggio $R$ la distanza $C^1$ tra i campi per $\varepsilon$ e per $0$ è $|\varepsilon|(R + 1)$, e i due flussi non sono topologicamente equivalenti.
:::

::: proof
In coordinate polari il sistema è $r' = \varepsilon r$, $\theta' = 1$, quindi $r(t) = r_0 e^{\varepsilon t}$. Per $\varepsilon = 0$ il raggio è costante e ogni orbita è una circonferenza. Per $\varepsilon \ne 0$ il raggio è strettamente monotono lungo ogni orbita diversa da $0$, quindi nessuna di queste orbite ritorna al punto di partenza. La differenza dei campi è $\varepsilon(x, y)$, di norma al più $|\varepsilon| R$ sul disco, e la sua derivata è $\varepsilon I$, di norma $|\varepsilon|$. Un'equivalenza manda le orbite chiuse nelle orbite chiuse, quindi i flussi non sono equivalenti.
:::

La @fig:sst-center mostra i tre ritratti di fase.

::: figure fig:sst-center {fig=n10-sst-center panels=3 width=1.0}
La famiglia dell'@eq:sst-center-family. (a) Per $\varepsilon = -0.1$ un fuoco stabile: due orbite si avvolgono verso l'interno dal raggio $1$ in quattro giri. (b) Per $\varepsilon = 0$ un centro: circonferenze di raggi $0.3$, $0.6$ e $0.9$. (c) Per $\varepsilon = 0.1$ un fuoco instabile: due orbite si avvolgono verso l'esterno fino al raggio $1$ in quattro giri.
:::

Lo stesso accade per i centri non lineari: aggiungere la competizione tra le prede distrugge tutti i cicli di Lotka-Volterra (@pit:phpl-lv-fragile), e nella @prop:lzn-center-fails un termine non lineare di ordine $\varepsilon$ trasforma un centro in un fuoco.

## Il teorema di Andronov, Pontryagin e Peixoto

Un'orbita periodica $\Gamma$ di un flusso nel piano è iperbolica se il suo moltiplicatore, cioè la derivata dell'applicazione di Poincaré nel punto di $\Gamma$ su una trasversale, non è $1$ (@prop:hgr-cycle-multipliers). Un punto $x$ è *non errante* se per ogni intorno $U$ di $x$ e ogni $T > 0$ esiste $t > T$ con $\varphi_t(U) \cap U \ne \emptyset$. Gli equilibri e i punti delle orbite periodiche sono non erranti.

::: theorem thm:sst-peixoto (Flussi strutturalmente stabili su superfici)
Sia $X$ un campo vettoriale di classe $C^1$ su una superficie chiusa orientabile, oppure su un disco chiuso del piano con $X$ uscente dal bordo. Allora $X$ è strutturalmente stabile se e solo se

1. i suoi equilibri sono iperbolici, e le sue orbite periodiche sono iperboliche;
2. non ci sono connessioni tra selle;
3. i punti non erranti sono gli equilibri e i punti di un numero finito di orbite periodiche.

I campi strutturalmente stabili formano un insieme aperto e denso nella distanza $C^1$.
:::

Il teorema, dovuto ad Andronov e Pontryagin [@andronov1937] per il disco e a Peixoto [@peixoto1962] per le superfici, è enunciato qui senza dimostrazione. Sul disco, per un campo con un numero finito di equilibri, ogni insieme limite è un equilibrio, un'orbita periodica o equilibri uniti da orbite (@cor:pbt-general), e la condizione 3 segue da 1 e 2. Sul toro non è così: un flusso di pendenza irrazionale non ha equilibri, non ha orbite periodiche e non ha connessioni tra selle, ma ogni punto è non errante e ogni orbita è densa.

La dimostrazione del «se» costruisce l'equivalenza pezzo per pezzo, vicino agli equilibri grazie al teorema di Hartman-Grobman, vicino alle orbite periodiche grazie alle loro applicazioni di Poincaré, e in mezzo lungo le orbite. La dimostrazione della densità elimina le connessioni tra selle con piccole rotazioni del campo, come nella @prop:sst-saddle-connection.

Per i ritratti di fase di N4, *Equazioni differenziali*, Capitolo 11, il teorema dà un criterio. Il pendolo $x'' = -\sin x$ ha centri in $(2k\pi, 0)$, e le separatrici uniscono le selle in $(\pm\pi, 0)$, quindi non è stabile per due motivi. Il pendolo smorzato (@ex:lyap-damped-pendulum) ha un pozzo in $0$ e selle in $(\pm\pi, 0)$, e le separatrici convergono verso pozzi, quindi questa parte del suo ritratto sopravvive a piccole variazioni. Un sistema gradiente non ha orbite periodiche (@prop:phpl-gradient-no-cycle), e la @sec:sst-morse-smale mostra quando è stabile.

::: check chk:sst-peixoto
1. Calcola $\gamma(0)$ e usa l'@eq:sst-connection-branches per trovare dove i due rami attraversano $x = 0$ per $\varepsilon = 0.15$.
2. I flussi di $x' = -y$, $y' = x$ e $x' = -2y$, $y' = 2x$ sono coniugati? Sono topologicamente equivalenti?
3. Il campo $x' = x - x^3$, $y' = -y$ sul quadrato $|x|, |y| \le 2$ soddisfa le condizioni 1 e 2 del @thm:sst-peixoto? Trova le sue selle e le orbite che le lasciano.
:::
