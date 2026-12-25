---
title: Lunghezza e distanza
source: content/S23-vectors-and-complex-numbers/02-coordinates/03-length.md
source_hash: "f77016a4"
translator: agent
reviewed_by: ""
---

Il [[length>|modulo]] $\lVert \mathbf{v} \rVert$ di un vettore è la lunghezza di una qualsiasi delle sue frecce (Capitolo 1). Con le componenti si calcola con il teorema di Pitagora.

::: proposition prop:coord-length (Lunghezza in componenti)
Sia $\mathbf{v} = (a, b)$. Allora
$$ \lVert \mathbf{v} \rVert = \sqrt{a^2 + b^2}. $$ {#eq:coord-length}
:::

::: proof
Disegniamo la freccia di $\mathbf{v}$ da $O$ al punto $V = (a, b)$ e sia $V_1 = (a, 0)$. Se $a$ e $b$ non sono 0, allora $O V_1 V$ è un triangolo con un angolo retto in $V_1$ (@fig:coord-length). I suoi cateti hanno lunghezze $|a|$ e $|b|$, e l'ipotenusa è la freccia. Per il teorema di Pitagora $\lVert \mathbf{v} \rVert^2 = |a|^2 + |b|^2 = a^2 + b^2$. Se $a = 0$ oppure $b = 0$, la freccia sta su un asse e la sua lunghezza è $|b|$ oppure $|a|$, che è di nuovo $\sqrt{a^2 + b^2}$.
:::

::: lean prop:coord-length
:::

::: figure fig:coord-length {fig=s23-coord-length width=0.55}
Il vettore $(4, 3)$ è l'ipotenusa di un triangolo rettangolo con cateti 4 e 3. La sua lunghezza è $\sqrt{4^2 + 3^2} = 5$.
:::

I quadrati cancellano i segni delle componenti: anche $\lVert (-4, 3) \rVert = \sqrt{16 + 9} = 5$. Un spostamento verso sinistra è lungo quanto lo stesso spostamento verso destra.

::: corollary cor:coord-distance (Distanza tra due punti)
La distanza tra $A = (a_1, a_2)$ e $B = (b_1, b_2)$ è
$$ AB = \lVert \overrightarrow{AB} \rVert = \sqrt{(b_1 - a_1)^2 + (b_2 - a_2)^2}. $$ {#eq:coord-distance}
:::

::: proof
La distanza $AB$ è la lunghezza della freccia da $A$ a $B$, e $\overrightarrow{AB} = (b_1 - a_1, b_2 - a_2)$ per il @thm:coord-arrow. Applichiamo la @prop:coord-length.
:::

::: lean cor:coord-distance
:::

::: example ex:coord-triangle-sides
Siano $A = (1, 1)$, $B = (5, 3)$ e $C = (0, 3)$. Allora $\overrightarrow{AB} = (4, 2)$, $\overrightarrow{AC} = (-1, 2)$ e $\overrightarrow{BC} = (-5, 0)$. Quindi
$$ AB = \sqrt{20}, \qquad AC = \sqrt{5}, \qquad BC = 5. $$
Poiché $AB^2 + AC^2 = 20 + 5 = 25 = BC^2$, il viceversa del teorema di Pitagora dice che l'angolo in $A$ è retto. Il Capitolo 3 dà un criterio più breve per gli angoli retti.
:::

## Versori

Un vettore di lunghezza 1 è un [[unit-vector>|versore]]. I vettori $\mathbf{e}_1$ e $\mathbf{e}_2$ sono versori, e ce ne sono molti altri. Per ottenere un versore che punta nella direzione di un vettore $\mathbf{v} \ne \mathbf{0}$, dividi $\mathbf{v}$ per la sua lunghezza:
$$ \frac{1}{\lVert \mathbf{v} \rVert}\,\mathbf{v}. $$ {#eq:coord-unit}
Per l'@eq:length-of-multiple del Capitolo 1, la sua lunghezza è $\frac{1}{\lVert \mathbf{v} \rVert}\lVert \mathbf{v} \rVert = 1$, e punta nella direzione di $\mathbf{v}$ perché il numero $1/\lVert \mathbf{v} \rVert$ è positivo. Questo passo viene spesso chiamato [normalizzazione]{.idx} del vettore.

::: example ex:coord-unit
Sia $\mathbf{v} = (3, 4)$. Allora $\lVert \mathbf{v} \rVert = 5$, e il versore nella direzione di $\mathbf{v}$ è $\left(\tfrac{3}{5}, \tfrac{4}{5}\right)$. Verifica: $\tfrac{9}{25} + \tfrac{16}{25} = 1$. Un vettore di lunghezza 10 nella stessa direzione è $10\left(\tfrac{3}{5}, \tfrac{4}{5}\right) = (6, 8)$.
:::

Le frecce da $O$ di tutti i versori terminano sulla circonferenza di raggio 1 centrata in $O$, la [circonferenza goniometrica]{.idx} (@fig:coord-unit).

::: figure fig:coord-unit {fig=s23-coord-unit width=0.55}
I versori terminano sulla circonferenza goniometrica. I vettori $(4, 3)$ e $(-1, 2)$ si riducono ai versori $(0.8, 0.6)$ e $(-1/\sqrt{5}, 2/\sqrt{5})$ nelle loro direzioni.
:::

## Lunghezza e direzione

Un versore che forma l'angolo $\theta$ con l'asse $x$, misurato in senso antiorario, termina nel punto $(\cos\theta, \sin\theta)$ della circonferenza goniometrica. Quindi un vettore di lunghezza $r$ in quella direzione è
$$ \mathbf{v} = r \begin{bmatrix} \cos\theta \\ \sin\theta \end{bmatrix} = \begin{bmatrix} r\cos\theta \\ r\sin\theta \end{bmatrix}. $$ {#eq:coord-polar}
In fisica e in navigazione spesso un vettore è dato dalla lunghezza e dalla direzione, e l'@eq:coord-polar trasforma questi dati in componenti.

::: example ex:coord-two-forces
Due corde tirano un palo. La prima tira con 10 N nella direzione a $30^\circ$ sopra l'asse $x$, e la seconda con 8 N nella direzione a $120^\circ$. Trova la forza totale.

Per l'@eq:coord-polar le forze sono
$$ \mathbf{F}_1 = 10\begin{bmatrix} \cos 30^\circ \\ \sin 30^\circ \end{bmatrix} \approx \begin{bmatrix} 8.66 \\ 5 \end{bmatrix}, \qquad \mathbf{F}_2 = 8\begin{bmatrix} \cos 120^\circ \\ \sin 120^\circ \end{bmatrix} \approx \begin{bmatrix} -4 \\ 6.93 \end{bmatrix}. $$
La forza totale è $\mathbf{F}_1 + \mathbf{F}_2 \approx (4.66, 11.93)$, con lunghezza $\sqrt{4.66^2 + 11.93^2} \approx 12.8$ N. Le due direzioni formano un angolo di $90^\circ$, quindi Pitagora dà la stessa lunghezza: $\sqrt{10^2 + 8^2} = \sqrt{164} \approx 12.8$. La @fig:coord-angle mostra le forze.
:::

::: figure fig:coord-angle {fig=s23-coord-angle width=0.55}
Le forze dell'@ex:coord-two-forces. Ogni forza ha componenti $r\cos\theta$ e $r\sin\theta$. La forza totale è la diagonale del rettangolo che le due forze determinano.
:::

Per tornare dalle componenti alla lunghezza e alla direzione, usa l'@eq:coord-length per $r$, e trova $\theta$ da $\cos\theta = a/r$ e $\sin\theta = b/r$. Il Capitolo 8 studia questo angolo con attenzione, perché ha un ruolo centrale nei numeri complessi.

::: pitfall pit:coord-length-sum (Una lunghezza non è una somma di componenti)
$\lVert (3, 4) \rVert$ è 5, non $3 + 4 = 7$. E $\sqrt{a^2 + b^2}$ non è $a + b$: prova con $a = 3$ e $b = 4$. Infine, una componente negativa conta con il suo quadrato: $\lVert (-6, 8) \rVert = \sqrt{36 + 64} = 10$, non $\sqrt{-36 + 64}$.
:::

::: check chk:coord-length
1. Calcola $\lVert (-5, 12) \rVert$ e la distanza tra $(2, 7)$ e $(-1, 3)$.
2. Trova il versore nella direzione di $(1, -1)$.
3. Scrivi in componenti il vettore di lunghezza 6 nella direzione $60^\circ$.
:::
