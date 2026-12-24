---
title: "Gli angoli 30°, 45° e 60°"
source: content/S19-trigonometry/02-special-angles/01-spa-values.md
source_hash: "f7be2b11"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 abbiamo trovato $\sin 45^\circ = \frac{\sqrt2}{2}$ senza calcolatrice (@ex:rtt-forty-five). Altri due angoli, $30^\circ$ e $60^\circ$, hanno valori dello stesso tipo. Li leggiamo tutti e tre dai due triangoli notevoli di S16.

## Due triangoli con lati noti

Gli angoli $30^\circ$, $45^\circ$ e $60^\circ$ sono gli **angoli notevoli** di questo capitolo. Ciascuno di essi è un angolo di un triangolo rettangolo i cui lati conosciamo esattamente. La @fig:spa-special mostra i due triangoli. Scegliamo le lunghezze dei lati più piccole che evitano le frazioni.

::: figure fig:spa-special {fig=s19-spa-special width=0.9}
(a) Una diagonale taglia un quadrato di lato 1 in due triangoli rettangoli. Ciascuno ha due angoli di $45^\circ$, i cateti 1 e l'ipotenusa $\sqrt2$. (b) Un'altezza taglia un triangolo equilatero di lato 2 in due triangoli rettangoli. Ciascuno ha gli angoli $30^\circ$ e $60^\circ$, l'ipotenusa 2 e i cateti 1 e $\sqrt3$.
:::

Nel caso (a), il teorema di Pitagora dà la diagonale $\sqrt{1 + 1} = \sqrt2$. Nel caso (b), l'altezza di un triangolo equilatero incontra la base nel suo punto medio (@cor:cgr-isosceles-half), quindi il cateto minore è 1. Il teorema di Pitagora dà l'altezza $\sqrt{4 - 1} = \sqrt3$. L'angolo in alto di ciascuna metà è la metà di $60^\circ$, e il cateto minore 1 gli sta di fronte. Questi sono i fatti della @prop:pyt-special con $s = 1$.

::: proposition prop:spa-values (I rapporti degli angoli notevoli)
$$ \sin 30^\circ = \frac12, \qquad \cos 30^\circ = \frac{\sqrt3}{2}, \qquad \tan 30^\circ = \frac{1}{\sqrt3} = \frac{\sqrt3}{3}, $$
$$ \sin 45^\circ = \frac{\sqrt2}{2}, \qquad \cos 45^\circ = \frac{\sqrt2}{2}, \qquad \tan 45^\circ = 1, $$
$$ \sin 60^\circ = \frac{\sqrt3}{2}, \qquad \cos 60^\circ = \frac12, \qquad \tan 60^\circ = \sqrt3 . $$
:::

::: proof
Per $45^\circ$, usa il triangolo (a) della @fig:spa-special. Il cateto opposto e il cateto adiacente sono entrambi 1, e l'ipotenusa è $\sqrt2$. Quindi $\sin 45^\circ = \cos 45^\circ = \frac{1}{\sqrt2}$ e $\tan 45^\circ = \frac11 = 1$. Moltiplica il numeratore e il denominatore di $\frac{1}{\sqrt2}$ per $\sqrt2$ per ottenere $\frac{\sqrt2}{2}$.

Per $30^\circ$, usa il triangolo (b). Il lato opposto a $30^\circ$ è 1, il cateto adiacente è $\sqrt3$ e l'ipotenusa è 2. Quindi $\sin 30^\circ = \frac12$, $\cos 30^\circ = \frac{\sqrt3}{2}$ e $\tan 30^\circ = \frac{1}{\sqrt3} = \frac{\sqrt3}{3}$.

Per $60^\circ$, usa lo stesso triangolo, visto dall'altro angolo acuto. Ora il cateto opposto è $\sqrt3$ e il cateto adiacente è 1. Quindi $\sin 60^\circ = \frac{\sqrt3}{2}$, $\cos 60^\circ = \frac12$ e $\tan 60^\circ = \sqrt3$.
:::

I valori per $60^\circ$ sono i valori per $30^\circ$ con il seno e il coseno scambiati. Questo è in accordo con la @prop:rtt-complement, poiché $30^\circ$ e $60^\circ$ sono complementari. Puoi verificare i numeri con la tabella del Capitolo 1: $\frac{\sqrt3}{2} \approx 0.8660$ e $\sqrt3 \approx 1.7321$.

## La tabella da ricordare

I nove valori stanno in una sola tabella. Leggi una colonna per ottenere i tre rapporti di un angolo.

| | $30^\circ$ | $45^\circ$ | $60^\circ$ |
|---|---|---|---|
| $\sin$ | $\frac12$ | $\frac{\sqrt2}{2}$ | $\frac{\sqrt3}{2}$ |
| $\cos$ | $\frac{\sqrt3}{2}$ | $\frac{\sqrt2}{2}$ | $\frac12$ |
| $\tan$ | $\frac{\sqrt3}{3}$ | 1 | $\sqrt3$ |

Puoi ricostruire la tabella in pochi secondi quando la dimentichi. Scrivi i seni come
$$ \sin 30^\circ = \frac{\sqrt1}{2}, \qquad \sin 45^\circ = \frac{\sqrt2}{2}, \qquad \sin 60^\circ = \frac{\sqrt3}{2} . $$ {#eq:spa-pattern}
I numeri sotto la radice crescono 1, 2, 3. I coseni sono gli stessi tre numeri nell'ordine opposto, per la @prop:rtt-complement. La tangente è il seno diviso per il coseno (@prop:rtt-basic).

La @fig:spa-quarter mostra lo schema in un'unica figura. Sovrapponi i tre triangoli con ipotenusa 1, con l'angolo nello stesso punto $O$. Gli estremi delle ipotenuse stanno su una circonferenza di raggio 1. Le altezze sono i seni, e crescono con l'angolo, come afferma la @prop:rtt-increasing.

::: figure fig:spa-quarter {fig=s19-spa-quarter width=0.55}
Un quarto di circonferenza di raggio 1 e centro $O$. I raggi a $30^\circ$, $45^\circ$ e $60^\circ$ sono le ipotenuse di tre triangoli rettangoli. Le loro altezze sono $\frac{\sqrt1}{2}$, $\frac{\sqrt2}{2}$ e $\frac{\sqrt3}{2}$, i seni dei tre angoli.
:::

La regola dello schema non si estende in modo semplice ad altri angoli. L'angolo $75^\circ$ non ha seno $\frac{\sqrt4}{2} = 1$. La Sezione 3 ne trova il valore esatto.

::: pitfall pit:spa-half-root (Quale rapporto è un mezzo)
Gli studenti spesso confondono $\sin 30^\circ$ e $\cos 30^\circ$. Usa la figura, non la memoria: nella metà di un triangolo equilatero, il lato più corto è opposto all'angolo più piccolo (@thm:iso-larger-side). Quindi il lato opposto a $30^\circ$ è il cateto minore 1, e $\sin 30^\circ = \frac12$. Un seno minore di $\frac12$ appartiene a un angolo minore di $30^\circ$.
:::

## Da un valore esatto all'angolo

Per il @cor:rtt-one-angle, un angolo acuto è determinato da uno qualsiasi dei suoi tre rapporti. Quindi quando un rapporto ha uno dei valori della tabella, conosciamo esattamente l'angolo.

::: example ex:spa-reverse (Angoli da rapporti esatti)
Trova l'angolo acuto $A$ in ogni caso.

(a) $\tan A = \sqrt3$. La tabella dà $\tan 60^\circ = \sqrt3$, quindi $A = 60^\circ$.

(b) $2 \cos A = \sqrt2$. Allora $\cos A = \frac{\sqrt2}{2} = \cos 45^\circ$, quindi $A = 45^\circ$.

(c) $\sin A = \frac{1}{\sqrt{4}}$. Questo è $\frac12 = \sin 30^\circ$, quindi $A = 30^\circ$.

(d) $\sqrt3 \tan A = 1$. Allora $\tan A = \frac{1}{\sqrt3} = \tan 30^\circ$, quindi $A = 30^\circ$.
:::

::: example ex:spa-roof (Un tetto con un angolo esatto)
Un tetto sale di 3 m su una distanza orizzontale di $3\sqrt3$ m. L'angolo $A$ del tetto con l'orizzontale ha $\tan A = \frac{3}{3\sqrt3} = \frac{1}{\sqrt3}$. Quindi $A = 30^\circ$ esattamente. La parte inclinata del tetto è l'ipotenusa, ed è lunga $\frac{3}{\sin 30^\circ} = 6$ m.
:::

::: check chk:spa-values
1. Scrivi la tabella dei nove valori a memoria. Poi verificala con la @fig:spa-special.
2. Trova l'angolo acuto $A$ con $\sqrt2 \sin A = 1$, e l'angolo acuto $B$ con $\tan B = \frac{\sqrt3}{3}$.
3. Quale è maggiore, $\sin 30^\circ$ o $\cos 30^\circ$? Rispondi con la tabella e con la @prop:rtt-increasing.
:::
