---
title: "Misurare un angolo con un arco"
source: content/S19-trigonometry/06-radians/01-rad-radian.md
source_hash: "cc7a1633"
translator: agent
reviewed_by: ""
---

Un angolo al centro di una circonferenza intercetta un arco della circonferenza stessa. Un angolo maggiore intercetta un arco più lungo e, a parità di angolo, l'arco è più lungo su una circonferenza più grande. In questa sezione troviamo la regola esatta e la usiamo per misurare gli angoli con gli archi.

## Archi e angoli

::: proposition prop:rad-arc-degrees (L'arco di un angolo in gradi)
In una circonferenza di raggio $r$, un angolo al centro di ampiezza $a$ gradi, con $0 < a \le 360$, intercetta un arco di lunghezza
$$ s = \frac{a}{360} \cdot 2\pi r = \frac{\pi a}{180}\, r . $$
:::

::: proof
La dimostrazione è quella della @prop:disc-sector, con gli archi al posto delle aree. Se $n$ copie dell'angolo riempiono un giro completo, allora $n$ copie dell'arco riempiono la circonferenza senza lacune né sovrapposizioni. Le copie hanno tutte la stessa lunghezza, perché una rotazione attorno al centro porta ciascuna nella successiva e conserva le lunghezze. Quindi ogni arco è $\frac1n$ della lunghezza $2\pi r$ della circonferenza della @prop:circum-formula, e $\frac1n = \frac{a}{360}$. Per gli altri angoli, dividi la circonferenza in 360 archi uguali di $1^\circ$ e prendine $a$. Se $a$ non è un numero intero, usa archi di $0.1^\circ$, $0.01^\circ$ e così via.
:::

La formula ha una conseguenza sorprendente. Dividi entrambi i membri per $r$:
$$ \frac{s}{r} = \frac{\pi a}{180} . $$
Il membro di destra non dipende dalla circonferenza. Quindi il rapporto tra l'arco e il raggio dipende solo dall'angolo. In una circonferenza di raggio 1 l'arco dell'angolo è proprio questo rapporto. Questo ci dà un nuovo modo di misurare gli angoli.

## Il radiante

::: definition def:rad-radian (Radiante)
Sia un angolo in posizione normale e sia un punto che parte da $(1, 0)$ e ruota attorno a $O$ con il lato finale. La misura in radianti dell'angolo è la distanza che il punto percorre lungo la circonferenza goniometrica, con segno positivo per una rotazione antioraria e segno negativo per una rotazione oraria. Un angolo di un **radiante** è un angolo la cui misura in radianti è 1.
:::

Per un angolo compreso tra $0^\circ$ e $360^\circ$, la misura in radianti è la lunghezza dell'arco che l'angolo intercetta sulla circonferenza goniometrica. Per la @prop:rad-arc-degrees è anche $\frac{s}{r}$ per un arco $s$ su una circonferenza di raggio qualsiasi $r$ con centro nel vertice. Un angolo di 1 radiante intercetta un arco lungo quanto il raggio, come mostra la @fig:rad-one-radian. Un giro completo porta il punto una volta attorno alla circonferenza goniometrica, per una distanza di $2\pi$. Quindi un giro completo è $2\pi$ radianti e due giri completi sono $4\pi$ radianti.

::: figure fig:rad-one-radian {fig=s19-rad-one-radian width=0.42}
Un angolo di 1 radiante al centro $O$ intercetta un arco di lunghezza $r$, uguale al raggio.
:::

::: proposition prop:rad-convert (Gradi e radianti)
Un angolo di $a$ gradi ha misura in radianti $\frac{\pi a}{180}$. Un angolo con misura in radianti $x$ vale $\frac{180 x}{\pi}$ gradi. In breve,
$$ 180^\circ = \pi \text{ radianti}, \qquad 1 \text{ radiante} = \frac{180^\circ}{\pi} \approx 57.30^\circ . $$
:::

::: proof
Per $0 < a \le 360$, l'arco sulla circonferenza goniometrica ha lunghezza $\frac{\pi a}{180}$ per la @prop:rad-arc-degrees con $r = 1$. Ogni giro completo aggiuntivo aggiunge $360^\circ$ e $2\pi$ alle due misure, e $2\pi = \frac{\pi \cdot 360}{180}$. Una rotazione oraria cambia il segno di entrambe le misure. Quindi la regola vale per ogni angolo. La seconda regola è la prima risolta rispetto ad $a$.
:::

Per passare dai gradi ai radianti, moltiplica per $\frac{\pi}{180}$. Per passare dai radianti ai gradi, moltiplica per $\frac{180}{\pi}$. Gli angoli del Capitolo 2 hanno misure in radianti semplici, come nella tabella e nella @fig:rad-special.

| Gradi | $0^\circ$ | $30^\circ$ | $45^\circ$ | $60^\circ$ | $90^\circ$ | $120^\circ$ | $135^\circ$ | $150^\circ$ | $180^\circ$ | $270^\circ$ | $360^\circ$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Radianti | $0$ | $\frac{\pi}{6}$ | $\frac{\pi}{4}$ | $\frac{\pi}{3}$ | $\frac{\pi}{2}$ | $\frac{2\pi}{3}$ | $\frac{3\pi}{4}$ | $\frac{5\pi}{6}$ | $\pi$ | $\frac{3\pi}{2}$ | $2\pi$ |

::: figure fig:rad-special {fig=s19-rad-special width=0.55}
I punti della circonferenza goniometrica corrispondenti ai multipli di $\frac{\pi}{6}$ e di $\frac{\pi}{4}$, etichettati con le loro misure in radianti.
:::

Conviene pensare a $\pi$ come a un mezzo giro. Allora $\frac{\pi}{2}$ è un quarto di giro, $\frac{\pi}{3}$ è un terzo di un mezzo giro e $\frac{5\pi}{6}$ è cinque sesti di un mezzo giro.

::: example ex:rad-convert (Conversioni)
(a) $210^\circ = 210 \cdot \frac{\pi}{180} = \frac{7\pi}{6}$. (b) $-45^\circ = -\frac{\pi}{4}$. (c) $\frac{5\pi}{3} = \frac{5\pi}{3} \cdot \frac{180^\circ}{\pi} = 300^\circ$. (d) $2.5 = 2.5 \cdot \frac{180^\circ}{\pi} \approx 143.24^\circ$. (e) $1^\circ = \frac{\pi}{180} \approx 0.01745$.
:::

D'ora in poi scriviamo una misura in radianti senza unità. L'angolo $\frac{\pi}{2}$ è l'angolo di $\frac{\pi}{2}$ radianti e $\sin 2$ è il seno dell'angolo di 2 radianti. Un angolo in gradi porta sempre il simbolo $^\circ$. Quindi $\sin 30^\circ = \frac12$, mentre $\sin 30$ è il seno di 30 radianti, che vale circa $-0.988$.

Due angoli sono coterminali quando differiscono di un numero intero di giri completi. In radianti questo corrisponde a un multiplo di $2\pi$. Per esempio, $\frac{13\pi}{6} = \frac{\pi}{6} + 2\pi$, quindi $\frac{13\pi}{6}$ e $\frac{\pi}{6}$ sono coterminali.

::: example ex:rad-coterminal (L'angolo 10)
Dove si trova il lato finale dell'angolo 10? Abbiamo $\frac{10}{2\pi} \approx 1.59$, quindi l'angolo è un giro completo più altri $10 - 2\pi \approx 3.717$. Questo è maggiore di $\pi \approx 3.142$ e minore di $\frac{3\pi}{2} \approx 4.712$. Quindi il lato finale si trova nel terzo quadrante. In gradi, $10 \approx 572.96^\circ$, coterminale con circa $212.96^\circ$.
:::

::: pitfall pit:rad-mode (La modalità della calcolatrice)
Una calcolatrice ha una modalità gradi e una modalità radianti, spesso indicate con DEG e RAD. Nella modalità sbagliata dà una risposta sbagliata senza alcun avviso. Controlla la modalità con un valore che conosci. In modalità gradi $\sin 90 = 1$. In modalità radianti $\sin 90 \approx 0.894$ e $\sin\frac{\pi}{2} = 1$.
:::

::: check chk:rad-radian
1. Converti in radianti: $40^\circ$, $225^\circ$, $-120^\circ$, $720^\circ$.
2. Converti in gradi: $\frac{3\pi}{4}$, $\frac{7\pi}{6}$, $-\frac{\pi}{12}$, $3$.
3. In quale quadrante si trova l'angolo $5$? E l'angolo $-2$?
:::
