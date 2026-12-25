---
title: "Modelli dalle leggi"
source: content/S24-precalculus/11-fitting-models/04-fit-laws.md
source_hash: "16c6206b"
translator: agent
reviewed_by: ""
---

Finora i dati venivano per primi, e cercavamo una funzione adatta. Spesso conosciamo una legge prima di misurare qualsiasi cosa: la velocità è costante, il denaro cresce di una percentuale fissa, la luce si distribuisce su una sfera. Allora la legge ci indica la famiglia del modello, e una o due misure ne determinano le costanti.

## Ragionamento proporzionale

Molte leggi dicono che una grandezza è proporzionale a una potenza di un'altra. «La distanza è proporzionale al tempo» è la [[proportional-relationship|relazione proporzionale]] $d = kt$. «L'area è proporzionale al quadrato della lunghezza» dice $A = kL^2$. «La forza è inversamente proporzionale al quadrato della distanza» dice $F = \frac{k}{r^2}$, che estende la [[inverse-proportion|proporzionalità inversa]] di S9. Sono tutti e tre modelli di potenza con un esponente noto.

::: proposition prop:fit-one-point (Una misura determina la costante)
Sia $y = k\,x^n$ con esponente noto $n$, e supponiamo che una misura dia $y_1$ per $x_1 > 0$. Allora $k = \frac{y_1}{x_1^n}$ e
$$ y = y_1 \left(\frac{x}{x_1}\right)^n \qquad \text{per ogni } x > 0. $$
:::

::: proof
La misura dà $y_1 = k\,x_1^n$, quindi $k = \frac{y_1}{x_1^n}$. Allora $y = \frac{y_1}{x_1^n}\,x^n = y_1\left(\frac{x}{x_1}\right)^n$.
:::

In pratica conviene la seconda forma. Non serve nessuna costante, solo il rapporto $\frac{x}{x_1}$ e l'esponente.

::: example ex:fit-free-fall (Caduta libera)
Galileo scoprì che un corpo che cade da fermo percorre una distanza proporzionale al quadrato del tempo [@galilei1914]. Quindi $d = kt^2$. Un sasso lasciato cadere da un ponte percorre $19.6$ metri in 2 secondi. In 3 secondi percorre $19.6 \cdot \left(\frac32\right)^2 = 44.1$ metri. Con $k = \frac{19.6}{4} = 4.9$, il sasso percorre $4.9$, $14.7$, $24.5$ e $34.3$ metri nel primo, nel secondo, nel terzo e nel quarto secondo. Queste distanze stanno tra loro come $1 : 3 : 5 : 7$, come osservò Galileo, e le loro differenze sono tutte $9.8$. Quindi la tabella di $d$ ha seconde differenze costanti, come prevede il @thm:fit-quadratic.
:::

::: example ex:fit-inverse-square (La legge dell'inverso del quadrato)
Una lampada emette luce in modo uniforme in tutte le direzioni. Alla distanza $r$ la luce si distribuisce su una sfera di area $4\pi r^2$. La stessa quantità di luce attraversa ogni sfera così, quindi la sua intensità per metro quadrato è
$$ I = \frac{P}{4\pi r^2}, $$
dove $P$ è la potenza della lampada. Questo è un modello di potenza in $r$ con $k = -2$. Una lampada che dà 400 lux a $0.5$ metri dà $400 \cdot 3^{-2} \approx 44$ lux a $1.5$ metri, cioè tre volte più lontano.
:::

## Leggi di crescita e decadimento

Una legge che parla di una percentuale fissa dà un modello esponenziale, come nell'[[compound-interest|interesse composto]] di S9 e nei modelli esponenziali di S18.

::: proposition prop:fit-percent (Variazione percentuale costante)
Supponiamo che una grandezza $Q$ vari della stessa percentuale $p$ in ogni periodo di lunghezza $h$, in modo che $Q(t + h) = \left(1 + \frac{p}{100}\right) Q(t)$. Allora negli istanti $t = 0, h, 2h, \dots$,
$$ Q(t) = Q(0) \cdot b^t \qquad \text{con } b = \left(1 + \frac{p}{100}\right)^{1/h}. $$
Per una diminuzione, $p$ è negativo.
:::

::: proof
I valori $Q(0), Q(h), Q(2h), \dots$ formano una successione geometrica di ragione $r = 1 + \frac{p}{100}$, quindi $Q(jh) = Q(0)\,r^j$. Con $t = jh$ si ha $r^j = r^{t/h} = \left(r^{1/h}\right)^t = b^t$.
:::

Usare $Q(0) \cdot b^t$ anche tra periodi interi è un'ulteriore ipotesi. Va bene per le popolazioni e per gli atomi radioattivi.

Isaac Newton enunciò una legge di raffreddamento nel 1701: un corpo caldo si raffredda con una rapidità proporzionale all'eccesso della sua temperatura rispetto a quella dell'ambiente [@newton1701]. In termini percentuali, l'eccesso perde ogni minuto la stessa frazione di sé stesso.

::: proposition prop:fit-newton (Legge di raffreddamento di Newton)
Un corpo si raffreddi in un ambiente di temperatura $R$, e a ogni minuto il suo eccesso $T - R$ venga moltiplicato per lo stesso fattore $b$, con $0 < b < 1$. Allora, dopo un numero intero $t$ di minuti,
$$ T(t) = R + (T_0 - R)\,b^t, $$
dove $T_0$ è la temperatura per $t = 0$.
:::

::: proof
L'eccesso $E(t) = T(t) - R$ soddisfa $E(t + 1) = b\,E(t)$. Quindi $E(0), E(1), E(2), \dots$ è una successione geometrica di ragione $b$, e $E(t) = E(0)\,b^t = (T_0 - R)\,b^t$. Aggiungendo $R$ si ottiene la formula.
:::

Il modello del caffè nell'@ex:fit-cooling ha questa forma, con $R = 20$, $T_0 = 90$ e $b = 0.968$. La legge spiega perché abbiamo dovuto sottrarre la temperatura dell'ambiente: la legge parla dell'eccesso, non della temperatura.

## Controllare le unità di misura

I due membri di un modello devono avere la stessa unità di misura, e così i termini di una somma. In $d = 0.3v + 0.005v^2$, con $v$ in km/h, il numero $0.3$ si misura in metri per ogni km/h. In $a \cdot b^t$ il fattore $b$ si riferisce a un periodo: 3 per cento all'anno dà $b = 1.03$ all'anno, ma $1.03^{1/12} \approx 1.0025$ al mese. L'argomento di $\sin$ e $\log$ deve essere un numero puro. Le unità di misura possono perfino far scoprire una legge.

::: example ex:fit-pendulum (Una legge dalle unità di misura)
Il tempo $T$ di un'oscillazione di un pendolo dipende dalla sua lunghezza $L$, in metri, dall'accelerazione di gravità $g$, in metri al secondo quadrato, e da nient'altro. Supponiamo che $T = C\,L^p\,g^q$ con un numero puro $C$. Le unità danno
$$ \text{s} = \text{m}^p \cdot \text{m}^q\,\text{s}^{-2q}. $$
I secondi danno $1 = -2q$, e i metri danno $0 = p + q$. Quindi $q = -\frac12$ e $p = \frac12$, e $T = C\sqrt{\frac{L}{g}}$. Le unità mostrano così che un pendolo quattro volte più lungo oscilla due volte più lentamente. La fisica trova $C = 2\pi$ per oscillazioni piccole.
:::

## Modelli periodici

Per le situazioni che si ripetono serve un'[[sinusoid|onda sinusoidale]]. Le ore di luce, l'altezza della marea e la temperatura nel corso dell'anno salgono e scendono con un periodo fisso $P$. Un modello sinusoidale ha la forma
$$ y = D + A\sin\left(\frac{2\pi}{P}(t - t_0)\right), $$
con la linea media $D$, l'[[amplitude|ampiezza]] $A > 0$, il periodo $P$ e lo sfasamento $t_0$, come nella @sec:twf-waves.

::: proposition prop:fit-sine (Leggere un modello sinusoidale)
Il modello sinusoidale qui sopra ha il valore massimo $D + A$ e il valore minimo $D - A$. Quindi
$$ D = \frac{\max + \min}{2}, \qquad A = \frac{\max - \min}{2}. $$
Attraversa la linea media salendo per $t = t_0$, e raggiunge il suo valore massimo un quarto di periodo dopo.
:::

::: proof
Il seno assume i valori da $-1$ a $1$, quindi $y$ assume i valori di $[D - A, D + A]$. Sommando e sottraendo $D + A = \max$ e $D - A = \min$ si ottengono $D$ e $A$. Per $t = t_0$ l'argomento del seno è 0, dove il seno vale 0 e cresce, e per $t = t_0 + \frac{P}{4}$ l'argomento è $\frac{\pi}{2}$, dove il seno vale 1.
:::

::: example ex:fit-daylight (Le ore di luce a Londra)
A Londra il giorno più lungo ha circa $16.6$ ore di luce e il più corto circa $7.8$ ore. Quindi $D = 12.2$ e $A = 4.4$. Il periodo è $P = 365$ giorni. Il giorno e la notte hanno la stessa durata all'equinozio di primavera, intorno al giorno 80 dell'anno, quindi $t_0 = 80$, e le ore di luce nel giorno $t$ sono
$$ H(t) = 12.2 + 4.4\sin\left(\frac{2\pi}{365}(t - 80)\right). $$
Il 1º maggio, giorno 121, il modello dà $12.2 + 4.4\sin(0.706) \approx 15.1$ ore.
:::

La @fig:fit-daylight mostra il modello nel corso dell'anno. Il suo valore massimo arriva un quarto di periodo dopo il giorno 80, intorno al giorno 171, a fine giugno.

::: figure fig:fit-daylight {fig=s24-fit-daylight width=0.85}
Il modello sinusoidale dell'@ex:fit-daylight per le ore di luce a Londra. La linea media è a $12.2$ ore, e l'onda le oscilla attorno, fino a $4.4$ ore sopra e sotto.
:::

## Scegliere un modello

Spesso la descrizione di una situazione indica la famiglia del modello. Un tasso di variazione costante dà una retta, e un tasso che varia a sua volta in modo costante, come nella caduta libera, dà una funzione di secondo grado. Una percentuale costante dà un'esponenziale, e un eccesso su un livello che cala di una percentuale costante dà $L + (y_0 - L)\,b^t$. Un cambio di scala dà un modello di potenza, e una situazione che si ripete dà un modello sinusoidale. Per una crescita che comincia come un'esponenziale e si appiattisce sotto un tetto serve il [[logistic-function|modello logistico]] della @def:twf-logistic.

::: pitfall pit:fit-same-start (I primi valori non decidono)
Una città ha 10 000 abitanti. Secondo una previsione cresce di 500 abitanti all'anno, secondo un'altra del 5 per cento all'anno. Entrambi danno 10 500 dopo un anno. Dopo 10 anni danno 15 000 e circa 16 300, e dopo 30 anni 25 000 e circa 43 200. Pochi valori all'inizio non permettono di distinguere i due modelli, ma il motivo della crescita sì. Prima di fidarti della curva, chiediti qual è la legge.
:::

::: check chk:fit-laws
1. Il volume di una sfera è proporzionale al cubo del suo raggio. Una sfera di raggio 3 cm ha volume 113 cm³. Trova il volume di una sfera di raggio 6 cm.
2. Indica la famiglia di un modello per ciascuna grandezza. (a) L'acqua in un serbatoio che si riempie di 12 litri al minuto. (b) Un debito che cresce dell'1 per cento al mese. (c) L'altezza della marea. (d) Una tazza di tè che si raffredda in un ambiente.
3. Una popolazione cresce del 4 per cento all'anno. Trova il suo fattore di crescita mensile.
4. Un modello sinusoidale ha valore massimo 25, valore minimo 5 e periodo 12 mesi. Trova $D$ e $A$.
:::
