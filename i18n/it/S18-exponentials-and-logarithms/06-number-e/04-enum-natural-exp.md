---
title: La funzione e alla x
source: content/S18-exponentials-and-logarithms/06-number-e/04-enum-natural-exp.md
source_hash: "af68ceff"
translator: agent
reviewed_by: ""
---

Il numero $e$ sta tra 2 e 3, quindi è una base come tutte le altre, e il Capitolo 3 dà un significato a $e^x$ per ogni numero reale $x$. Il risultato è la più importante [[exp-function|funzione esponenziale]] di tutte.

::: definition def:enum-natural-exp (La funzione esponenziale naturale)
La **funzione esponenziale naturale** è la funzione $x \mapsto e^x$, che ha per dominio tutti i numeri reali. Si scrive anche $\exp x$.
:::

Poiché $2 < e < 3$, la regola «base più grande, potenza più grande» (@prop:rexp-base-order) dà $2^x < e^x < 3^x$ per $x > 0$, e l'ordine inverso per $x < 0$. Quindi il grafico di $y = e^x$ si trova tra i grafici di $y = 2^x$ e $y = 3^x$, e tutti e tre passano per $(0, 1)$ (@fig:enum-graphs).

::: figure fig:enum-graphs {fig=s18-enum-graphs width=1}
(a) I grafici di $y = 2^x$, $y = e^x$ e $y = 3^x$. Tutti e tre passano per $(0, 1)$, e il grafico di $e^x$ si trova tra gli altri due. (b) Intorno a $(0, 1)$, ogni grafico è vicino a una retta passante per questo punto. Le pendenze delle rette sono circa 0.69 per $2^x$, esattamente 1 per $e^x$ e circa 1.10 per $3^x$.
:::

## La pendenza in (0, 1)

Guarda la parte (b) della @fig:enum-graphs. Vicino al punto $(0, 1)$, ogni grafico sembra quasi una retta. Quanto è ripida questa retta? Per una pendenza servono due punti distinti, quindi prendiamo un secondo punto $(h, b^h)$ vicino a $(0, 1)$ e calcoliamo la pendenza della corda tra i due punti:
$$ \text{pendenza della corda} = \frac{b^h - 1}{h}. $$

| $h$ | 0.1 | 0.01 | 0.001 |
|---|---|---|---|
| $\frac{2^h - 1}{h}$ | 0.7177 | 0.6956 | 0.6934 |
| $\frac{e^h - 1}{h}$ | 1.0517 | 1.0050 | 1.0005 |
| $\frac{3^h - 1}{h}$ | 1.1612 | 1.1047 | 1.0992 |

Per la base 2 le pendenze si stabilizzano vicino a $0.693$, e per la base 3 vicino a $1.099$. Per la base $e$ si stabilizzano a 1. Ora dimostriamo questo per la base $e$, senza calcolatrice.

::: proposition prop:enum-chord (Le corde di e alla x in (0, 1))
Sia $k \ge 2$ un numero intero e sia $h = \frac1k$. Allora
$$ 1 + h < e^h < \frac{1}{1 - h}, \qquad \text{quindi} \qquad 1 < \frac{e^h - 1}{h} < \frac{1}{1 - h}. $$
:::

::: proof
Per la disuguaglianza a sinistra, $a_k < e$ per la @def:enum-e. Eleviamo entrambi i membri alla potenza $\frac1k$ con la @prop:rexp-base-order:
$$ e^{1/k} > a_k^{1/k} = \left(\left(1 + \tfrac1k\right)^k\right)^{1/k} = 1 + \tfrac1k = 1 + h. $$
Per la disuguaglianza a destra, usiamo la successione superiore con $k - 1$, che è un numero intero maggiore o uguale a 1: $e < b_{k-1} = \left(1 + \frac{1}{k-1}\right)^k$. Eleviamo entrambi i membri alla potenza $\frac1k$:
$$ e^{1/k} < 1 + \frac{1}{k-1} = \frac{k}{k-1} = \frac{1}{1 - \frac1k} = \frac{1}{1 - h}. $$
Per le pendenze, sottraiamo 1 e dividiamo per $h > 0$. A sinistra, $\frac{(1 + h) - 1}{h} = 1$. A destra, $\frac{1}{1 - h} - 1 = \frac{h}{1 - h}$, e dividendo per $h$ si ottiene $\frac{1}{1 - h}$.
:::

Per $h = \frac{1}{100}$ la pendenza della corda è compresa tra 1 e $\frac{100}{99} \approx 1.0101$. Per $h = \frac{1}{1000}$ è compresa tra 1 e $\frac{1000}{999} \approx 1.001$. Man mano che il secondo punto si avvicina, le corde ruotano verso la retta passante per $(0, 1)$ con pendenza 1, la retta $y = 1 + x$ (@fig:enum-chords). Questa retta tocca il grafico in $(0, 1)$: è la tangente al grafico in quel punto. In N1, *Analisi*, la sua pendenza si chiama derivata di $e^x$ in 0.

::: figure fig:enum-chords {fig=s18-enum-chords width=0.8}
Le corde di $y = e^x$ da $(0, 1)$ ai punti corrispondenti a $h = 1$, $\frac12$ e $\frac14$, con pendenze $1.72$, $1.30$ e $1.14$. Al diminuire di $h$, le corde ruotano verso la retta tratteggiata $y = 1 + x$, la tangente in $(0, 1)$.
:::

Gli stessi passi valgono per le corde a sinistra di $(0, 1)$ (@exr:enum-left-chords). Per le basi 2 e 3 le pendenze in $(0, 1)$ non sono 1. Il Capitolo 7 mostra che sono i numeri $\ln 2 \approx 0.693$ e $\ln 3 \approx 1.099$.

## Perché e è naturale

Tra tutte le basi, $e$ è l'unica la cui grafico interseca l'asse $y$ con pendenza 1. Questo fatto ha una conseguenza importante: in ogni punto del grafico di $y = e^x$, la pendenza è uguale all'altezza. Ecco il motivo. Per la proprietà del prodotto di potenze, $e^{x + h} = e^x \cdot e^h$, quindi la corda da $(x, e^x)$ a $(x + h, e^{x+h})$ ha pendenza
$$ \frac{e^{x+h} - e^x}{h} = e^x \cdot \frac{e^h - 1}{h}. $$
Il secondo fattore è la pendenza di una corda in $(0, 1)$, che tende a 1. Perciò la pendenza in $(x, e^x)$ è $e^x$. Una grandezza che cresce con una velocità uguale al proprio valore è il modello di crescita più semplice, e N1, *Analisi*, parte da qui.

La tangente in $(0, 1)$ sta anche sotto tutto il grafico, come mostra la @fig:enum-above.

::: figure fig:enum-above {fig=s18-enum-above width=0.75}
Il grafico di $y = e^x$ e la sua tangente $y = 1 + x$ in $(0, 1)$. Il grafico sta sopra la retta ovunque e la tocca solo in $(0, 1)$.
:::

::: proposition prop:enum-above (Il grafico sopra la sua tangente)
Sia $k \ge 1$ un numero intero, e sia $h = \frac1k$. Allora $e^h > 1 + h$ e $e^{-h} > 1 - h$.
:::

::: proof
Per $k = 1$, $e > a_1 = 2$ e $e^{-1} > 0$. Per $k \ge 2$, la prima disuguaglianza è la parte sinistra della @prop:enum-chord. La parte destra dice $e^h < \frac{1}{1 - h}$. Entrambi i membri sono positivi, e prendendo il reciproco di entrambi i membri l'ordine si inverte, quindi $e^{-h} > 1 - h$.
:::

Quindi i punti del grafico in $x = \pm \frac1k$ stanno sopra la tangente. N1, *Analisi*, dimostra che $e^x \ge 1 + x$ per ogni numero reale $x$, con uguaglianza solo per $x = 0$.

::: check chk:enum-natural-exp
1. Senza calcolatrice, metti in ordine $2^{0.5}$, $e^{0.5}$ e $3^{0.5}$. Fai lo stesso per $2^{-1}$, $e^{-1}$ e $3^{-1}$.
2. Usa la @prop:enum-chord con $h = \frac15$ per dare un intervallo per $e^{0.2}$.
3. Calcola la pendenza della corda di $y = e^x$ da $(0, 1)$ a $(1, e)$. È maggiore o minore di 1?
4. Scrivi l'equazione della tangente di $y = e^x$ in $(0, 1)$ e verifica che il punto $(1, e)$ stia sopra la retta.
:::
