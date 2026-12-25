---
title: "Grafici che ingannano"
source: content/S22-statistics/11-mistakes/01-mis-graphs.md
source_hash: "80723552"
translator: agent
reviewed_by: ""
---

Un grafico trasforma numeri in lunghezze e aree, e l'occhio confronta quelle, non i numeri sugli assi. Nel 1954 Darrell Huff raccolse questi trucchi in un piccolo libro, *How to Lie with Statistics* [@huff1954]. Il suo capitolo «The Gee-Whiz Graph» riguarda gli assi troncati, e il suo capitolo «The One-Dimensional Picture» riguarda le immagini che crescono in due direzioni. Questa sezione spiega entrambi i trucchi con un po' di algebra.

## L'asse troncato

Chi legge un grafico a barre confronta due barre attraverso il rapporto tra le loro lunghezze. Questo funziona solo quando ogni barra parte da 0.

::: definition def:mis-truncated (Asse troncato)
Un grafico a barre ha un **asse troncato** quando il suo asse dei valori parte da un numero $c > 0$ invece che da 0. Allora la barra del valore $v$ ha lunghezza disegnata $v - c$, non $v$.
:::

::: example ex:mis-sales (Vendite che crescono poco)
I numeri di questo esempio sono inventati. In quattro anni un negozio vende 52, 53, 54 e 55 mila articoli. Le vendite crescono di 3 mila, cioè di $\frac{3}{52} \approx 5.8\%$ (@fig:mis-axis). Nel pannello di sinistra l'asse parte da 0, e le quattro barre sembrano quasi uguali. Nel pannello di destra l'asse parte da 51. La prima barra ha lunghezza disegnata $52 - 51 = 1$ e l'ultima barra ha lunghezza disegnata $55 - 51 = 4$. L'ultima barra sembra alta 4 volte la prima.
:::

::: figure fig:mis-axis {fig=s22-mis-axis width=1}
Le vendite inventate di un negozio in quattro anni: 52, 53, 54 e 55 mila articoli. (a) L'asse parte da 0. (b) L'asse parte da 51, e la crescita del 5.8% sembra una crescita di 4 volte.
:::

Il pannello di destra non mostra alcun numero falso, ma l'occhio legge le lunghezze, e le lunghezze sono sbagliate. Un asse troncato fa sempre sembrare più grande un aumento.

::: proposition prop:mis-truncated (Un asse troncato fa sembrare più grande un aumento)
Sia $0 < c < a < b$. Le barre dei valori $a$ e $b$, su un asse che parte da $c$, hanno lunghezze disegnate nel rapporto
$$ \frac{b - c}{a - c} > \frac{b}{a} . $$
Il rapporto tra le lunghezze disegnate cresce oltre ogni limite quando $c$ si avvicina ad $a$.
:::

::: proof
Entrambi i denominatori $a - c$ e $a$ sono positivi. Possiamo quindi confrontare le due frazioni con la differenza
$$ \frac{b - c}{a - c} - \frac{b}{a} = \frac{a(b - c) - b(a - c)}{a(a - c)} = \frac{c(b - a)}{a(a - c)} . $$
Qui $c > 0$, $b - a > 0$, $a > 0$ e $a - c > 0$, quindi la differenza è positiva. Per la seconda affermazione, il numeratore $b - c$ è almeno $b - a > 0$, e il denominatore $a - c$ tende a 0. Quindi il rapporto cresce oltre ogni limite.
:::

Così chi disegna il grafico può scegliere quanto ingrandire l'effetto. Con i valori 52 e 55, il taglio a 51.9 dà il fattore 31.

La regola «parti da 0» è una regola per barre e aree, che mostrano una grandezza. Un grafico a linee mostra i valori come punti rispetto all'asse, quindi un grafico della temperatura corporea da 36 °C a 40 °C è onesto se il suo asse ha etichette chiare.

## Immagini che crescono in due direzioni

Un giornale può mostrare un numero con una piccola immagine invece che con una barra, per esempio un sacco di denaro o una casa.

::: definition def:mis-pictogram (Pittogramma)
Un **pittogramma** mostra un numero con la grandezza di un'immagine. In un pittogramma onesto l'area dell'immagine, o il numero di copie uguali di una piccola immagine, è proporzionale al numero.
:::

L'errore tipico è rendere l'immagine più alta in proporzione al numero, conservandone la forma. Allora l'immagine cresce anche in larghezza.

::: proposition prop:mis-area (Le aree crescono col quadrato)
Se una figura piana viene ingrandita del fattore $k > 0$ in ogni direzione, la sua area viene moltiplicata per $k^2$. Se un solido viene ingrandito del fattore $k$ in ogni direzione, il suo volume viene moltiplicato per $k^3$.
:::

::: proof
Per un rettangolo con lati $u$ e $v$, il rettangolo ingrandito ha lati $k u$ e $k v$. La sua area è $k u \cdot k v = k^2 u v$. Qualsiasi figura piana può essere coperta da quadratini su una griglia fitta, e l'ingrandimento trasforma ogni quadratino in un quadrato con $k^2$ volte la sua area. Quindi l'area totale viene moltiplicata per $k^2$. Per una scatola con lati $u$, $v$ e $w$, il volume $k u \cdot k v \cdot k w = k^3 u v w$ viene moltiplicato per $k^3$, e lo stesso ragionamento con cubetti dà l'affermazione per qualsiasi solido.
:::

::: example ex:mis-wages (Due salari come due sacchi di denaro)
Huff confronta i salari settimanali dei falegnami in due paesi, 60 dollari e 30 dollari, dove il secondo paese è inventato [@huff1954]. Un grafico a barre disegna due barre della stessa larghezza, con rapporto di lunghezze 2 a 1. Un pittogramma disegna, per il salario maggiore, un sacco di denaro alto il doppio. Per la @prop:mis-area il sacco ha allora un'area 4 volte più grande. Se il sacco è disegnato come un solido con le ombre, sembra un sacco di volume 8 volte più grande. La @fig:mis-pictogram mostra le barre e i quadrati.
:::

::: figure fig:mis-pictogram {fig=s22-mis-pictogram width=1}
I salari 60 e 30 dell'@ex:mis-wages. (a) Due barre della stessa larghezza, con rapporto di altezze 2 a 1. (b) Due quadrati con lati in rapporto 2 a 1, le cui aree sono in rapporto 4 a 1.
:::

Un'immagine alta il doppio dice «doppio» con la sua altezza e «quattro volte» con la sua area, e la maggior parte di chi legge vede l'area. In un pittogramma onesto l'area è proporzionale al numero. Quando il numero raddoppia, i lati si moltiplicano quindi per il fattore $\sqrt{2} \approx 1.41$. Una scelta onesta più semplice è ripetere una piccola immagine: 60 dollari come due sacchi e 30 dollari come un sacco.

::: pitfall pit:mis-3d (Barre disegnate come scatole)
Un grafico a barre disegnato come scatole in prospettiva ha lo stesso problema di un pittogramma. L'occhio vede le facce superiori e i lati delle scatole oltre alle altezze. Le barre piatte su un asse che parte da 0 sono più facili da leggere.
:::

Per ogni grafico, chiediti che cosa mostrano le lunghezze o le aree, dove parte ogni asse e quali dati mancano.

::: check chk:mis-graphs
1. Un grafico a barre mostra i valori 80 e 90 su un asse che parte da 70. Trova il rapporto tra le lunghezze disegnate e il rapporto vero.
2. Un pittogramma mostra le popolazioni di due città con due copie della stessa casa, una alta 3 volte l'altra. Quale rapporto di popolazioni mostra l'altezza, e quale rapporto mostra l'area?
3. Un grafico a linee del prezzo del pane mostra i prezzi da 2.00 a 2.40 euro su un asse da 1.90 a 2.50 euro. È disonesto? Spiega.
:::
