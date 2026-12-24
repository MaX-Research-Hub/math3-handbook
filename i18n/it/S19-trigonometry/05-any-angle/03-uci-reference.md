---
title: "Angoli di riferimento e simmetrie"
source: content/S19-trigonometry/05-any-angle/03-uci-reference.md
source_hash: "5d19568f"
translator: agent
reviewed_by: ""
---

Una calcolatrice dà $\sin 150^\circ = 0.5$, lo stesso valore di $\sin 30^\circ$. Dà anche $\cos 150^\circ \approx -0.866$, il valore di $\cos 30^\circ$ con il segno opposto. Non è un caso. Il punto $P(150^\circ)$ è l'immagine simmetrica di $P(30^\circ)$ rispetto all'asse $y$, come mostra la @fig:uci-reference. In questa sezione usiamo le simmetrie e le rotazioni di S12 per ricavare ogni valore del seno e del coseno dai valori degli angoli acuti.

::: figure fig:uci-reference {fig=s19-uci-reference width=0.55}
L'angolo $150^\circ$ forma l'angolo acuto $30^\circ$ con l'asse $x$. Il punto $P = P(150^\circ)$ è l'immagine simmetrica di $Q = P(30^\circ)$ rispetto all'asse $y$.
:::

## Quattro simmetrie della circonferenza

Ogni simmetria rispetto a un asse, la simmetria rispetto alla retta $y = x$ e il mezzo giro rispetto a $O$ preservano le distanze, quindi ciascuna di queste trasformazioni porta la circonferenza goniometrica in sé. Ora troviamo dove ciascuna porta il punto $P(\theta)$.

::: theorem thm:uci-symmetry (Regole di simmetria)
Per ogni angolo $\theta$:

(a) $\sin(-\theta) = -\sin\theta$ e $\cos(-\theta) = \cos\theta$;

(b) $\sin(180^\circ - \theta) = \sin\theta$ e $\cos(180^\circ - \theta) = -\cos\theta$;

(c) $\sin(180^\circ + \theta) = -\sin\theta$ e $\cos(180^\circ + \theta) = -\cos\theta$;

(d) $\sin(90^\circ - \theta) = \cos\theta$ e $\cos(90^\circ - \theta) = \sin\theta$.
:::

::: proof
Sia $P(\theta) = (x, y)$, quindi $x = \cos\theta$ e $y = \sin\theta$.

(a) La simmetria rispetto all'asse $x$ porta $(x, y)$ in $(x, -y)$ per la @prop:mov-flip-axes. Lascia fisso l'asse $x$ positivo e inverte il verso di ogni rotazione rispetto a $O$, perché una simmetria ribalta il piano. Quindi porta il lato finale di $\theta$ nel lato finale di $-\theta$, e $P(-\theta) = (x, -y)$.

(b) La simmetria rispetto all'asse $y$ porta $(x, y)$ in $(-x, y)$. Porta l'asse $x$ positivo nell'asse $x$ negativo, che è il lato finale di $180^\circ$, e inverte il verso delle rotazioni. Quindi la semiretta che la rotazione di $\theta$ raggiunge dall'asse $x$ positivo va nella semiretta che una rotazione di $-\theta$ raggiunge dal lato finale di $180^\circ$. Questo è il lato finale di $180^\circ - \theta$, e $P(180^\circ - \theta) = (-x, y)$.

(c) Il mezzo giro rispetto a $O$ è una rotazione di $180^\circ$, quindi porta il lato finale di $\theta$ nel lato finale di $180^\circ + \theta$. Per la @prop:mov-half-turn, $P(180^\circ + \theta) = (-x, -y)$.

(d) La simmetria rispetto alla retta $y = x$ porta $(x, y)$ in $(y, x)$ per la @prop:mov-flip-diagonal. Porta l'asse $x$ positivo nell'asse $y$ positivo, il lato finale di $90^\circ$, e inverte il verso delle rotazioni. Come nel caso (b), porta il lato finale di $\theta$ nel lato finale di $90^\circ - \theta$. Quindi $P(90^\circ - \theta) = (y, x)$.

In ogni caso ricaviamo il seno e il coseno dalle coordinate dell'immagine.
:::

La @fig:uci-symmetry mostra le prime tre regole. I quattro punti $P(\theta)$, $P(-\theta)$, $P(180^\circ - \theta)$ e $P(180^\circ + \theta)$ sono i vertici di un rettangolo con centro in $O$, e le loro coordinate differiscono solo per i segni. La regola (d) è la regola @prop:rtt-complement per gli angoli complementari, ora valida per tutti gli angoli.

::: figure fig:uci-symmetry {fig=s19-uci-symmetry width=0.6}
Il punto $P(\theta)$ e le sue immagini mediante la simmetria rispetto all'asse $x$, la simmetria rispetto all'asse $y$ e il mezzo giro. I quattro punti sono i vertici di un rettangolo.
:::

Dividendo le regole del seno per quelle del coseno si ottengono le regole per la tangente, dove è definita: $\tan(-\theta) = -\tan\theta$, $\tan(180^\circ - \theta) = -\tan\theta$ e $\tan(180^\circ + \theta) = \tan\theta$. L'ultima regola dice che la tangente si ripete dopo un mezzo giro, non solo dopo un giro completo.

Nel linguaggio di S17, la regola (a) dice che il coseno è una funzione pari e il seno è una funzione dispari (@def:eo-even, @def:eo-odd). Nel Capitolo 7 lo vedremo nei loro grafici.

## Angoli di riferimento

::: definition def:uci-reference (Angolo di riferimento)
Sia $\theta$ un angolo in posizione normale che si trova in un quadrante. Il suo **angolo di riferimento** è l'angolo acuto tra il suo lato finale e l'asse $x$.
:::

Per $\theta$ compreso tra $0^\circ$ e $360^\circ$, l'angolo di riferimento $\theta'$ è $\theta$ nel primo quadrante, $180^\circ - \theta$ nel secondo, $\theta - 180^\circ$ nel terzo e $360^\circ - \theta$ nel quarto. Per gli altri angoli, prima si trova l'angolo coterminale compreso tra $0^\circ$ e $360^\circ$.

::: proposition prop:uci-reference (Valori dall'angolo di riferimento)
Sia $\theta$ un angolo che si trova in un quadrante, con angolo di riferimento $\theta'$. Allora $\sin\theta = \pm\sin\theta'$, $\cos\theta = \pm\cos\theta'$ e $\tan\theta = \pm\tan\theta'$, dove ogni segno è il segno della funzione nel quadrante di $\theta$.
:::

::: proof
Per la @prop:uci-bounds possiamo supporre $0^\circ < \theta < 360^\circ$. Nel secondo quadrante $\theta = 180^\circ - \theta'$, nel terzo $\theta = 180^\circ + \theta'$, e nel quarto $\theta = -\theta' + 360^\circ$, che ha i valori di $-\theta'$. Per il @thm:uci-symmetry, in ogni caso il seno e il coseno di $\theta$ sono quelli di $\theta'$ a meno del segno. Il segno è quello che la funzione ha nel quadrante di $\theta$, come nella @fig:uci-signs. La regola per la tangente segue per divisione.
:::

Tre passi quindi danno qualsiasi valore: trova il quadrante, trova l'angolo di riferimento e prendi il valore dell'angolo di riferimento con il segno del quadrante.

::: example ex:uci-exact (Valori esatti)
(a) $\sin 120^\circ$: l'angolo si trova nel secondo quadrante, l'angolo di riferimento è $60^\circ$ e il seno è positivo in quel quadrante. Quindi $\sin 120^\circ = \sin 60^\circ = \frac{\sqrt3}{2}$.

(b) $\cos 225^\circ$: terzo quadrante, angolo di riferimento $45^\circ$, il coseno è negativo. Quindi $\cos 225^\circ = -\frac{\sqrt2}{2}$.

(c) $\tan 300^\circ$: quarto quadrante, angolo di riferimento $60^\circ$, la tangente è negativa. Quindi $\tan 300^\circ = -\sqrt3$.

(d) $\sin(-750^\circ)$: $-750^\circ + 3 \cdot 360^\circ = 330^\circ$, nel quarto quadrante con angolo di riferimento $30^\circ$. Quindi $\sin(-750^\circ) = -\frac12$.
:::

::: pitfall pit:uci-reference-wrong (L'angolo di riferimento si misura rispetto all'asse x)
Per $\theta = 120^\circ$ l'angolo di riferimento è $60^\circ$, l'angolo rispetto all'asse $x$ negativo, non $30^\circ$, l'angolo rispetto all'asse $y$. Con $30^\circ$ otterresti $\sin 120^\circ = \frac12$, che è sbagliato. Misura sempre l'angolo di riferimento rispetto all'asse $x$.
:::

::: check chk:uci-reference
1. Trova l'angolo di riferimento di $200^\circ$, $-50^\circ$ e $520^\circ$.
2. Trova i valori esatti di $\cos 150^\circ$, $\sin 315^\circ$ e $\tan 240^\circ$.
3. Sapendo che $\sin 20^\circ \approx 0.342$, trova $\sin 160^\circ$, $\sin 200^\circ$, $\sin(-20^\circ)$ e $\cos 70^\circ$.
:::
