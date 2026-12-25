---
title: "Circonferenze, spirali e cuori"
source: content/S24-precalculus/07-polar-curves/03-plr-curves.md
source_hash: "44efbba4"
translator: agent
reviewed_by: ""
---

Un grafico $y = f(x)$ dà un'altezza per ogni $x$. Un'equazione polare $r = f(\theta)$ dà una distanza per ogni direzione, e disegna curve che con $x$ e $y$ sarebbero difficili da descrivere.

## Curve polari

::: definition def:plr-curve (Curva polare)
Sia $f$ una funzione definita su un insieme $D$ di numeri reali. La **curva polare** $r = f(\theta)$ è l'insieme dei punti di nome $\big(f(\theta), \theta\big)$ con $\theta$ in $D$.
:::

Quindi un punto appartiene alla curva quando uno dei suoi nomi soddisfa l'equazione, come nella @sec:plr-negative-radius. Per la @prop:plr-convert, il punto di nome $\big(f(\theta), \theta\big)$ è
$$ x = f(\theta)\cos\theta, \qquad y = f(\theta)\sin\theta. $$
Quindi una curva polare è anche una curva parametrica nel senso della @def:pmc-curve, con l'angolo $\theta$ come parametro, e ha un verso: quello in cui $\theta$ cresce.

Per disegnare una curva polare, si fa una tabella di $\theta$ e $r$ e si segna ogni punto sulla sua semiretta. Le righe con $r$ negativo vanno sulla semiretta opposta.

::: example ex:plr-limacon (Una curva con un cappio interno)
Disegna $r = 1 + 2\cos\theta$ per $0 \le \theta \le 2\pi$. La tabella è
$$ \begin{array}{c|cccccccccc} \theta & 0 & \frac{\pi}{3} & \frac{\pi}{2} & \frac{2\pi}{3} & \frac{5\pi}{6} & \pi & \frac{7\pi}{6} & \frac{4\pi}{3} & \frac{3\pi}{2} & \frac{5\pi}{3} \\ \hline r & 3 & 2 & 1 & 0 & -0.73 & -1 & -0.73 & 0 & 1 & 2 \end{array} $$
Per $\frac{2\pi}{3} < \theta < \frac{4\pi}{3}$ il raggio è negativo, quindi questi punti stanno sulle semirette opposte, che puntano a destra. Per $\theta = \pi$ il nome $(-1, \pi)$ dà il punto cartesiano $(1, 0)$. Quindi, mentre $\theta$ percorre le direzioni verso sinistra, il punto disegna un cappio piccolo a destra, dentro quello grande. La @fig:plr-limacon mostra la curva, che si chiama lumaca di Pascal (in francese *limaçon*).
:::

::: figure fig:plr-limacon {fig=s24-plr-limacon width=0.45}
La lumaca di Pascal $r = 1 + 2\cos\theta$. Il cappio esterno viene da $r \ge 0$. Il cappio interno (più scuro) viene da $\frac{2\pi}{3} < \theta < \frac{4\pi}{3}$, dove $r < 0$: il punto $(-1, \pi)$ della tabella si trova in $(1, 0)$, a destra del polo.
:::

::: pitfall pit:plr-skip-negative (Non eliminare le righe negative)
Un errore comune è segnare la riga $(-1, \pi)$ alla distanza 1 sulla semiretta di angolo $\pi$, oppure saltarla. Allora il cappio interno della @fig:plr-limacon si perde o finisce dal lato sbagliato. Un $r$ negativo manda sempre il punto dall'altra parte del polo, sulla semiretta opposta.
:::

## Circonferenze e rette

Le curve polari più semplici sono quelle con una costante. La curva $r = a$ è la circonferenza di raggio $|a|$ con centro in $O$, e la curva $\theta = \alpha$ è la retta per $O$ con angolo $\alpha$, come nella @sec:plr-negative-radius. Per la @prop:plr-circle-pole, $r = 2a\cos\theta$ e $r = 2b\sin\theta$ sono circonferenze per il polo. Anche una retta che non passa per il polo ha un'equazione.

::: proposition prop:plr-line (Una retta in forma polare)
Sia $\ell$ una retta che non passa per $O$, e sia $N$ il piede della perpendicolare da $O$ a $\ell$, con coordinate polari $(d, \alpha)$, $d > 0$. Allora $\ell$ è la curva
$$ r\cos(\theta - \alpha) = d. $$
:::

::: proof
Sia $\mathbf{u} = (\cos\alpha, \sin\alpha)$, così che $N = d\,\mathbf{u}$. Un punto $P$ appartiene a $\ell$ esattamente quando $P = N$ oppure il vettore $\overrightarrow{NP}$ è perpendicolare a $\overrightarrow{ON}$. Per il @cor:dot-perpendicular questo significa $(P - N) \cdot \mathbf{u} = 0$, cioè $P \cdot \mathbf{u} = N \cdot \mathbf{u} = d$. Per $P = (x, y)$ si ha $x\cos\alpha + y\sin\alpha = d$. Con un qualsiasi nome $(r, \theta)$ di $P$,
$$ x\cos\alpha + y\sin\alpha = r(\cos\theta\cos\alpha + \sin\theta\sin\alpha) = r\cos(\theta - \alpha), $$
per la formula di addizione. Quindi $P$ appartiene a $\ell$ esattamente quando i suoi nomi soddisfano $r\cos(\theta - \alpha) = d$.
:::

Per $\alpha = 0$ la retta è $x = d$ e la sua equazione è $r\cos\theta = d$, cioè $r = \frac{d}{\cos\theta}$. Quando $\theta$ cresce avvicinandosi a $\frac{\pi}{2}$, il punto si allontana lungo la retta e $r$ cresce senza limite. La @fig:plr-circles-lines mostra le circonferenze e una retta.

::: figure fig:plr-circles-lines {fig=s24-plr-circles-lines width=0.8}
(a) La circonferenza $r = 2$ con centro nel polo e le circonferenze $r = 2\cos\theta$ e $r = 2\sin\theta$ per il polo. (b) La retta $r\cos\left(\theta - \frac{\pi}{3}\right) = 2$. Il piede $N$ della perpendicolare da $O$ ha coordinate polari $\left(2, \frac{\pi}{3}\right)$, e ogni punto $P$ della retta ha $r\cos\left(\theta - \frac{\pi}{3}\right) = ON = 2$.
:::

## Ruotare una curva

Se in un'equazione si sostituisce $\theta$ con $\theta - \beta$, la curva ruota.

::: proposition prop:plr-turn (Ruotare una curva polare)
La curva $r = f(\theta - \beta)$ è la curva $r = f(\theta)$ ruotata attorno al polo dell'angolo $\beta$.
:::

::: proof
La rotazione attorno a $O$ dell'angolo $\beta$ conserva le distanze da $O$ e aggiunge $\beta$ alle direzioni, quindi porta il punto di nome $(s, \varphi)$ nel punto di nome $(s, \varphi + \beta)$. Questo vale anche per $s < 0$, per la @def:plr-negative. La curva $r = f(\theta)$ è composta dai punti di nome $\big(f(\varphi), \varphi\big)$. Le loro immagini sono i punti di nome $\big(f(\varphi), \varphi + \beta\big)$. Scriviamo $\theta = \varphi + \beta$: sono i punti di nome $\big(f(\theta - \beta), \theta\big)$, che formano la curva $r = f(\theta - \beta)$.
:::

Ad esempio, $\sin\theta = \cos\left(\theta - \frac{\pi}{2}\right)$, quindi la circonferenza $r = 2\sin\theta$ è la circonferenza $r = 2\cos\theta$ ruotata di un quarto di giro, come nella @fig:plr-circles-lines.

## La spirale di Archimede

::: definition def:plr-spiral (Spirale di Archimede)
Sia $a > 0$. La **spirale di Archimede** è la curva polare $r = a\theta$ con $\theta \ge 0$.
:::

Al crescere di $\theta$, il punto gira attorno al polo a velocità costante e se ne allontana a velocità costante. Archimede definì la curva con questo movimento. Le sue spire sono equidistanti, come mostra la @fig:plr-spiral.

::: proposition prop:plr-spiral-gaps (Spire equidistanti)
Su ogni semiretta uscente dal polo, i punti della spirale di Archimede $r = a\theta$ si susseguono alla distanza $2\pi a$.
:::

::: proof
Prendiamo la semiretta di angolo $\alpha$, con $0 \le \alpha < 2\pi$, e un punto $P \neq O$ su di essa. I nomi di $P$ con raggio positivo sono $(OP, \alpha + 2\pi k)$. Un punto di nome $(a\theta, \theta)$ con $\theta > 0$ ha raggio positivo $a\theta$, quindi appartiene alla semiretta solo se $\theta = \alpha + 2\pi k$ per qualche intero $k \ge 0$. Perciò i punti della spirale sulla semiretta sono alle distanze
$$ a\alpha, \quad a\alpha + 2\pi a, \quad a\alpha + 4\pi a, \quad \dots $$
da $O$, e due punti consecutivi distano $2\pi a$.
:::

::: figure fig:plr-spiral {fig=s24-plr-spiral width=0.45}
La spirale di Archimede $r = \frac{\theta}{2\pi}$ per $0 \le \theta \le 6\pi$. Sulla semiretta di angolo $\frac{\pi}{4}$ i suoi punti si trovano alle distanze $\frac{1}{8}$, $1\frac{1}{8}$ e $2\frac{1}{8}$, ogni volta 1 più lontano.
:::

::: example ex:plr-record (Il solco di un disco)
Ora possiamo rispondere alla domanda iniziale. Visto dall'alto, con il polo al centro, il solco è un pezzo di spirale di Archimede, a meno di una simmetria. Il disco gira $33\frac{1}{3}$ volte al minuto, quindi in 20 minuti fa circa $666.7$ giri. In quel tempo il solco passa da 146 mm a 60 mm, quindi per la @prop:plr-spiral-gaps la distanza tra le sue spire è
$$ 2\pi a = \frac{146 - 60}{666.7} \approx 0.129 \text{ mm}. $$
Quindi $a \approx 0.0205$ mm per radiante. Ogni spira è quasi una circonferenza, e i raggi delle spire vanno in modo uniforme da 60 a 146 mm, con media 103 mm. Quindi il solco è lungo circa $666.7 \cdot 2\pi \cdot 103 \approx 431\,000$ mm, circa 431 metri. N1 calcola esattamente queste lunghezze.
:::

## La cardioide

::: definition def:plr-cardioid (Cardioide)
Sia $a > 0$. La **cardioide** è la curva polare $r = a(1 + \cos\theta)$.
:::

Il raggio non è mai negativo: scende da $2a$ per $\theta = 0$ ad $a$ per $\theta = \frac{\pi}{2}$ e a 0 per $\theta = \pi$, poi cresce di nuovo. Poiché $\cos(-\theta) = \cos\theta$, il punto di nome $(r, -\theta)$, immagine simmetrica di $(r, \theta)$ rispetto all'asse $x$, appartiene alla curva ogni volta che ci appartiene $(r, \theta)$. Quindi la curva è simmetrica rispetto all'asse $x$. Ha una punta nel polo e la forma di un cuore, in greco *kardia*, come mostra la @fig:plr-cardioid.

Hai incontrato questa curva nell'@exr:pmc-cardioid. Una ruota di raggio 1 rotola attorno a una ruota fissa di raggio 1, e un punto $P$ del suo bordo parte da $Q = (1, 0)$. Lì hai dimostrato che, quando la ruota ha girato attorno all'altra dell'angolo $t$, il punto $P$ si trova alla distanza $2(1 - \cos t)$ da $Q$, nella direzione $t$. Quindi, spostando il polo in $Q$, la traiettoria di $P$ è la curva polare $r = 2(1 - \cos\theta)$. Poiché $1 - \cos\theta = 1 + \cos(\theta - \pi)$, la @prop:plr-turn mostra che questa è la cardioide $r = 2(1 + \cos\theta)$ ruotata di mezzo giro.

::: figure fig:plr-cardioid {fig=s24-plr-cardioid width=0.85}
(a) La cardioide $r = 1 + \cos\theta$ con i punti della tabella per $\theta = 0, \frac{\pi}{4}, \frac{\pi}{2}, \dots$. (b) La ruota di raggio 1 che rotola attorno alla ruota fissa disegna la cardioide $r = 2(1 - \cos\theta)$ con polo $Q = (1, 0)$. Il punto $P$ si trova alla distanza $2(1 - \cos t)$ da $Q$, nella direzione $t$.
:::

::: check chk:plr-curves
1. Scrivi $r = 4\cos\theta$ in forma cartesiana e trova il centro e il raggio della circonferenza.
2. Per la spirale $r = 3\theta$, $\theta \ge 0$, trova la distanza tra le spire e il primo punto in cui interseca il semiasse $y$ positivo.
3. Trova le coordinate cartesiane dei punti di $r = 2(1 + \cos\theta)$ per $\theta = \frac{\pi}{3}$ e $\theta = \frac{2\pi}{3}$.
4. Quale punto della retta $r\cos\left(\theta - \frac{\pi}{4}\right) = 2$ è più vicino al polo? Scrivi la retta in forma cartesiana.
:::
