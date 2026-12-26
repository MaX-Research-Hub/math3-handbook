---
title: Quattro campi in cui calcolare
source: content/A5-galois-theory/01-field-extensions/01-fext-examples.md
source_hash: "d55ecfcc"
translator: agent
reviewed_by: ""
---

Ecco un problema di algebra elementare: scrivi $1/(1 + \sqrt 2 + \sqrt 3)$ senza radici al denominatore. Un solo coniugato non elimina tutte le radici, ma due di fila sì. Moltiplica prima sopra e sotto per $1 + \sqrt 2 - \sqrt 3$. Il denominatore diventa $(1 + \sqrt 2)^2 - 3 = 2\sqrt 2$, quindi
$$ \frac{1}{1 + \sqrt 2 + \sqrt 3} = \frac{1 + \sqrt 2 - \sqrt 3}{2\sqrt 2} = \frac{\sqrt 2 + 2 - \sqrt 6}{4} . $$ {#eq:fext-rationalize}
La risposta è una combinazione a coefficienti razionali di $1$, $\sqrt 2$, $\sqrt 3$ e $\sqrt 6$. Questa sezione mostra perché una risposta di questo tipo esiste sempre. Prende in esame quattro campi, ciascuno costruito a partire dai razionali o da $\mathbb{F}_2$ con uno o due nuovi elementi, e calcola a mano in ciascuno di essi.

## Il campo Q(√2)

In A2 abbiamo visto che i numeri reali $a + b\sqrt 2$ con $a, b \in \mathbb{Q}$ formano un campo $\mathbb{Q}(\sqrt 2)$ (@ex:fld-q-sqrt2). Le somme e i prodotti restano nell'insieme, perché
$$ (a + b\sqrt 2)(c + d\sqrt 2) = (ac + 2bd) + (ad + bc)\sqrt 2 , $$
e il coniugato $a - b\sqrt 2$ dà l'inverso:
$$ \frac{1}{a + b\sqrt 2} = \frac{a - b\sqrt 2}{a^2 - 2b^2} . $$
Il denominatore $a^2 - 2b^2$ è zero solo per $a = b = 0$, perché $\sqrt 2$ è irrazionale. Per esempio $1/(3 + 2\sqrt 2) = 3 - 2\sqrt 2$, poiché $9 - 8 = 1$. Ogni elemento ha una sola forma di questo tipo: se $a + b\sqrt 2 = 0$ con $b \neq 0$, allora $\sqrt 2 = -a/b$ sarebbe razionale. Quindi $1$ e $\sqrt 2$ formano una base di $\mathbb{Q}(\sqrt 2)$ su $\mathbb{Q}$, e la griglia della @fig:fext-opening è un'immagine di questa base. Il numero $a^2 - 2b^2$ è la norma di $a + b\sqrt 2$ usata in A4 per $\mathbb{Z}[\sqrt 2]$ (@sec:idom-quadratic). La @sec:fext-compute definisce una norma per ogni campo di questo capitolo.

## Il campo Q(√2, √3)

Ora aggiungi $\sqrt 3$. L'insieme $\mathbb{Q}(\sqrt 2, \sqrt 3)$ dei numeri
$$ a + b\sqrt 2 + c\sqrt 3 + d\sqrt 6, \qquad a, b, c, d \in \mathbb{Q}, $$
è chiuso rispetto alle somme e rispetto ai prodotti per la tabella $\sqrt 2 \cdot \sqrt 3 = \sqrt 6$, $\sqrt 2 \cdot \sqrt 6 = 2\sqrt 3$, $\sqrt 3 \cdot \sqrt 6 = 3\sqrt 2$, insieme ai quadrati $2$, $3$ e $6$. Per l'@eq:fext-rationalize l'inverso di $1 + \sqrt 2 + \sqrt 3$ sta nell'insieme. L'@ex:fext-inverse-sqrt23 mostra che ogni elemento non nullo ha un inverso nell'insieme.

::: example ex:fext-inverse-sqrt23 (Inversi in due passaggi)
Scrivi un elemento come $u + v\sqrt 3$ con $u = a + b\sqrt 2$ e $v = c + d\sqrt 2$ in $\mathbb{Q}(\sqrt 2)$. Allora
$$ (u + v\sqrt 3)(u - v\sqrt 3) = u^2 - 3v^2 , $$
che sta in $\mathbb{Q}(\sqrt 2)$, e l'inverso di $u^2 - 3v^2$ si ottiene dalla formula per $\mathbb{Q}(\sqrt 2)$ qui sopra. Questo funziona quando $u^2 - 3v^2 \neq 0$. Se $u^2 = 3v^2$ con $v \neq 0$, allora $\sqrt 3 = \pm u/v$ starebbe in $\mathbb{Q}(\sqrt 2)$, e in A2 abbiamo visto che non è così (@ex:fld-tower-sqrt2-sqrt3). Infatti, da $(a + b\sqrt 2)^2 = 3$ segue che $2ab = 0$ e $a^2 + 2b^2 = 3$, quindi $3$ o $6$ sarebbe il quadrato di un razionale. Per $1 + \sqrt 2 + \sqrt 3$ si ha $u = 1 + \sqrt 2$ e $v = 1$, quindi $u^2 - 3v^2 = 2\sqrt 2$, il denominatore dell'@eq:fext-rationalize.
:::

Quindi $\sqrt 3$ è nuovo su $\mathbb{Q}(\sqrt 2)$, e i quattro numeri $1$, $\sqrt 2$, $\sqrt 3$, $\sqrt 6$ sono una base di $\mathbb{Q}(\sqrt 2, \sqrt 3)$ su $\mathbb{Q}$: una combinazione $u + v\sqrt 3$ che è zero ha $v = 0$ (altrimenti $\sqrt 3 = -u/v$), e allora $u = 0$. Il campo è uno spazio di dimensione 4 su $\mathbb{Q}$, e uno spazio di dimensione 2 su $\mathbb{Q}(\sqrt 2)$.

## Il campo Q(∛2)

Sia $\theta = \sqrt[3]{2}$ la radice cubica reale di 2, e sia $\mathbb{Q}(\theta)$ l'insieme dei numeri $a + b\theta + c\theta^2$ con $a$, $b$, $c$ razionali. I prodotti seguono da $\theta^3 = 2$:
$$ \theta \cdot \theta^2 = 2, \qquad \theta^2 \cdot \theta^2 = 2\theta . $$
Gli inversi richiedono più di un coniugato. Per invertire $1 + \theta + \theta^2$, ricorda l'identità $(\theta - 1)(\theta^2 + \theta + 1) = \theta^3 - 1 = 1$. Quindi
$$ \frac{1}{1 + \sqrt[3]{2} + \sqrt[3]{4}} = \sqrt[3]{2} - 1 . $$ {#eq:fext-cbrt-inverse}
In generale non c'è un fattore da indovinare, e la @sec:fext-compute inverte con l'algoritmo di Euclide esteso. I numeri $1$, $\theta$, $\theta^2$ sono una base su $\mathbb{Q}$. Se $a + b\theta + c\theta^2 = 0$ con $(a, b, c) \neq 0$, allora $\theta$ sarebbe radice di un polinomio di grado al più 2 su $\mathbb{Q}$, e l'@ex:fext-cbrt2-degree mostra che non lo è. Il campo $\mathbb{Q}(\theta)$ ha grado 3 su $\mathbb{Q}$, e sta in $\mathbb{R}$. Le altre due radici cubiche di 2 sono $\omega\theta$ e $\omega^2\theta$, con $\omega$ qui sotto (@fig:fext-cube-roots), e non sono reali. Quindi non stanno in $\mathbb{Q}(\theta)$.

::: figure fig:fext-cube-roots {fig=a5-fext-cube-roots width=0.6}
Le tre radici cubiche di 2 nel piano complesso, agli angoli di un triangolo equilatero sulla circonferenza di raggio $\sqrt[3]{2}$. Solo $\theta = \sqrt[3]{2}$ è reale. Il campo $\mathbb{Q}(\theta)$ sta in $\mathbb{R}$, quindi non contiene né $\omega\theta$ né $\omega^2\theta$, benché tutte e tre abbiano lo stesso polinomio $x^3 - 2$.
:::

## I campi Q(i) e Q(ω)

I razionali gaussiani $\mathbb{Q}(i) = \{a + bi : a, b \in \mathbb{Q}\}$ sono i numeri complessi con parte reale e parte immaginaria razionali. Formano un campo, con $1/(a + bi) = (a - bi)/(a^2 + b^2)$.

Sia $\omega = (-1 + \sqrt{-3})/2 = e^{2\pi i/3}$, una radice di $x^2 + x + 1$, tale che $\omega^2 = -1 - \omega$ e $\omega^3 = 1$. L'insieme $\mathbb{Q}(\omega)$ dei numeri $a + b\omega$ è chiuso rispetto ai prodotti:
$$ (a + b\omega)(c + d\omega) = ac + (ad + bc)\omega + bd\omega^2 = (ac - bd) + (ad + bc - bd)\omega . $$
Il coniugato di $a + b\omega$ è $a + b\omega^2 = (a - b) - b\omega$, e $(a + b\omega)(a + b\omega^2) = a^2 - ab + b^2$, che è positivo a meno che $a = b = 0$. Quindi $\mathbb{Q}(\omega)$ è un campo. Poiché $\sqrt{-3} = 2\omega + 1$, esso è il campo $\mathbb{Q}(\sqrt{-3})$. Le radici dell'unità $i$ e $\omega$ tornano nel Capitolo 7, che costruisce i campi delle radici dell'unità di ogni ordine.

## Il campo con quattro elementi

Il quarto campo è finito. Sia $\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$, e sia $\alpha$ la classe di $x$ (@ex:rquo-f4). I suoi elementi sono $0$, $1$, $\alpha$ e $\alpha + 1$, e la regola $\alpha^2 = \alpha + 1$ dà tutti i prodotti. La @fig:fext-f4 mostra le due tabelle. Qui $1 + 1 = 0$, quindi $\mathbb{F}_4$ ha caratteristica 2. La base $1$, $\alpha$ lo rende uno spazio di dimensione 2 su $\mathbb{F}_2$, e quindi ha $2^2 = 4$ elementi. Le potenze di $\alpha$ percorrono tutti e tre gli elementi non nulli: $\alpha$, $\alpha^2 = \alpha + 1$, $\alpha^3 = 1$.

::: figure fig:fext-f4 {fig=a5-fext-f4 width=0.95}
Il campo $\mathbb{F}_4$. A sinistra e al centro: le tabelle di addizione e moltiplicazione, con ogni casella colorata secondo il suo valore. A destra: i tre elementi non nulli su una circonferenza, ogni freccia è un prodotto per $\alpha$. Le frecce si chiudono dopo tre passi, poiché $\alpha^3 = 1$. Quindi gli elementi non nulli formano un gruppo ciclico di ordine 3.
:::

## Cosa hanno in comune i quattro campi

Ciascuno dei quattro campi è costruito a partire da un campo più piccolo $K$, qui $\mathbb{Q}$ o $\mathbb{F}_2$, con uno o due nuovi elementi. Ciascuno è uno spazio vettoriale su $K$ di dimensione finita, con una base data dai prodotti di potenze dei nuovi elementi. In ciascuno un polinomio su $K$ determina il prodotto: $x^2 - 2$ e $x^2 - 3$, $x^3 - 2$, $x^2 + 1$, $x^2 + x + 1$. E in ciascuno l'inverso richiede un calcolo: un coniugato, un fattore di $\theta^3 - 1$, o una tabella. Il resto del capitolo rende precisi questi tre fatti per un campo qualsiasi.

::: check chk:fext-examples
1. Scrivi $1/(1 - \sqrt 2)$ nella forma $a + b\sqrt 2$.
2. In $\mathbb{Q}(\sqrt 2, \sqrt 3)$, calcola $(\sqrt 2 + \sqrt 3)^2$ e $(\sqrt 2 + \sqrt 6)\sqrt 3$ nella base $1$, $\sqrt 2$, $\sqrt 3$, $\sqrt 6$.
3. In $\mathbb{Q}(\sqrt[3]{2})$, calcola $(1 + \sqrt[3]{2})^3$ nella base $1$, $\sqrt[3]{2}$, $\sqrt[3]{4}$.
4. In $\mathbb{F}_4$, calcola $(\alpha + 1)^2$ e l'inverso di $\alpha$.
:::
