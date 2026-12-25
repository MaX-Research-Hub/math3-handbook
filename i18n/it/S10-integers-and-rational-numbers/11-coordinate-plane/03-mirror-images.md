---
title: Immagini simmetriche
source: content/S10-integers-and-rational-numbers/11-coordinate-plane/03-mirror-images.md
source_hash: "0f633572"
translator: agent
reviewed_by: ""
---

Piega un foglio di carta quadrettata lungo l'asse $x$, con una goccia d'inchiostro nel punto $(3, 2)$. L'inchiostro lascia l'impronta di un secondo punto sull'altra metà del foglio. Quel punto sta 3 unità a destra e 2 unità in basso: è $(3, -2)$. La piega mantiene lo spostamento in orizzontale e trasforma lo spostamento verso l'alto in uno uguale verso il basso. Nel Capitolo 2 l'opposto di un numero era la sua immagine simmetrica rispetto a 0 sulla retta dei numeri. Nel piano, gli opposti delle coordinate danno immagini simmetriche rispetto agli assi.

::: proposition prop:quad-mirror (Immagini simmetriche di un punto)
Sia $A(a, b)$ un punto del piano cartesiano.

1. L'immagine simmetrica di $A$ rispetto all'asse $x$ è $(a, -b)$.
2. L'immagine simmetrica di $A$ rispetto all'asse $y$ è $(-a, b)$.
3. L'immagine simmetrica di $A$ rispetto all'origine è $(-a, -b)$. È l'immagine di $A$ rispetto a un asse, seguita dall'immagine rispetto all'altro asse.
:::

::: proof
L'immagine simmetrica di $A$ rispetto all'asse $x$ sta sulla stessa retta verticale di $A$, alla stessa distanza dall'asse $x$, ma dall'altra parte. Stessa retta verticale significa stessa prima coordinata $a$. La seconda coordinata $b$ indica la posizione di $A$ su una retta dei numeri verticale. Il punto alla stessa distanza dall'altra parte di 0 è l'opposto $-b$. Quindi l'immagine è $(a, -b)$. Per l'asse $y$, l'immagine sta sulla stessa retta orizzontale, quindi la seconda coordinata resta $b$. La prima coordinata diventa il suo opposto $-a$, quindi l'immagine è $(-a, b)$. Per l'origine, prendiamo l'immagine rispetto all'asse $x$, $(a, -b)$, e poi la sua immagine rispetto all'asse $y$. Questo cambia la prima coordinata in $-a$ e mantiene $-b$, quindi il risultato è $(-a, -b)$.
:::

La @fig:quad-mirror mostra le tre immagini di $A(3, 2)$. I quattro punti sono i vertici di un rettangolo con centro nell'origine.

::: figure fig:quad-mirror {fig=s10-quad-mirror width=0.62}
Il punto $A(3, 2)$ e le sue immagini simmetriche: $(3, -2)$ rispetto all'asse $x$, $(-3, 2)$ rispetto all'asse $y$ e $(-3, -2)$ rispetto all'origine. Le linee tratteggiate mostrano le pieghe.
:::

::: example ex:quad-mirror (Immagini simmetriche)
1. L'immagine di $(4, 1)$ rispetto all'asse $x$ è $(4, -1)$.
2. L'immagine di $(-5, 3)$ rispetto all'asse $y$ è $(5, 3)$, perché l'opposto di $-5$ è 5.
3. L'immagine di $(-2, -6)$ rispetto all'origine è $(2, 6)$.
4. L'immagine di $(0, 4)$ rispetto all'asse $y$ è di nuovo $(0, 4)$. Un punto sulla linea di simmetria è l'immagine di sé stesso, perché $-0 = 0$.
:::

La simmetria sposta anche un punto da un quadrante all'altro. L'immagine rispetto all'asse $x$ cambia il segno della seconda coordinata, quindi sposta un punto del quadrante I nel quadrante IV e un punto del quadrante II nel quadrante III. L'immagine rispetto all'origine cambia entrambi i segni, quindi sposta il quadrante I nel quadrante III e il quadrante II nel quadrante IV.

::: example ex:quad-mirror-non (Un controesempio)
Sara dice che l'immagine di $(3, 2)$ rispetto all'origine è $(2, 3)$. Ha scambiato le due coordinate. Ma $(2, 3)$ è ancora nel quadrante I, dalla stessa parte di entrambi gli assi rispetto a $(3, 2)$. Un'immagine simmetrica rispetto all'origine sta dall'altra parte di entrambi gli assi, quindi entrambi i segni devono cambiare. L'immagine è $(-3, -2)$.
:::

## Un metodo per le immagini simmetriche

::: example ex:quad-method-mirror (Trovare un'immagine passo per passo)
Trova l'immagine di $P(-4, 1.5)$ rispetto all'asse $x$ e controlla con un disegno.

Passo 1. Trova la linea di simmetria: l'asse $x$. La prima coordinata resta invariata.

Passo 2. Sostituisci la seconda coordinata con il suo opposto: l'opposto di 1.5 è $-1.5$.

Passo 3. Scrivi l'immagine e dalle un nuovo nome: $Q(-4, -1.5)$.

Passo 4. Controlla: $P$ sta 1.5 unità sopra l'asse $x$ e $Q$ 1.5 unità sotto, entrambi sulla retta verticale per $-4$. L'immagine di $Q$ rispetto all'asse $x$ è di nuovo $P$.
:::

Se ripeti la simmetria rispetto alla stessa linea, torni al punto di partenza, perché l'opposto dell'opposto di un numero è il numero stesso: $-(-b) = b$.

::: pitfall pit:quad-which-sign (Quale coordinata cambia)
L'immagine rispetto all'asse $x$ cambia la seconda coordinata, non la prima. Sembra strano, perché il nome dell'asse è $x$. Ma la linea di simmetria è l'asse $x$ e il punto si sposta in alto o in basso attraverso di essa. Lo spostamento verticale riguarda la seconda coordinata. In caso di dubbio, fai uno schizzo veloce.
:::

::: check chk:quad-mirror-images
1. Scrivi l'immagine di $(2, -7)$ rispetto all'asse $x$, rispetto all'asse $y$ e rispetto all'origine.
2. L'immagine di un punto rispetto all'asse $y$ è $(6, -1)$. Qual è il punto?
3. Un punto si trova nel quadrante II. In quale quadrante si trova la sua immagine rispetto all'origine?
4. Quali punti coincidono con la propria immagine rispetto all'asse $x$?
:::
