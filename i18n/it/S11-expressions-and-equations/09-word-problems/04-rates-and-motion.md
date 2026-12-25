---
title: Velocità e movimento
source: content/S11-expressions-and-equations/09-word-problems/04-rates-and-motion.md
source_hash: "b97e5361"
translator: agent
reviewed_by: ""
---

Un'auto viaggia a una velocità costante di 60 km/h. Percorre 60 km in 1 ora, 120 km in 2 ore e $60 \cdot 2.5 = 150$ km in 2.5 ore. La distanza è la velocità per il tempo:

$$
\text{distanza} = \text{velocità} \cdot \text{tempo}, \qquad d = v \cdot t.
$$

Le unità devono andare d'accordo. Una velocità in km/h per un tempo in ore dà una distanza in km. Questa regola dà l'equazione in molti problemi sul movimento.

## Due ciclisti si incontrano

Due città distano 60 km. A mezzogiorno il ciclista A parte dalla prima città a 18 km/h, e il ciclista B parte dalla seconda città a 12 km/h. I due pedalano l'uno verso l'altro sulla stessa strada. Quando e dove si incontrano? La @fig:wor-cyclists mostra la strada dopo 0, 1 e 2 ore.

::: figure fig:wor-cyclists {fig=s11-wor-cyclists width=0.9}
La strada come una retta dei numeri in km, dalla prima città. A è il cerchio e B è il quadrato. (a) All'inizio distano 60 km. (b) Dopo 1 ora distano 30 km. (c) Dopo 2 ore sono nello stesso punto, a 36 km dalla prima città.
:::

::: example ex:wor-cyclists (Quando si incontrano i ciclisti?)
Passo 1. Sia $t$ il tempo dopo mezzogiorno, in ore.

Passo 2. In $t$ ore A percorre $18t$ km e B percorre $12t$ km. Quando si incontrano, le due distanze insieme fanno l'intera strada, quindi $18t + 12t = 60$.

Passo 3. Riduci i termini simili: $30t = 60$. Dividi per 30: $t = 2$.

Passo 4. Si incontrano alle 14. A ha percorso allora $18 \cdot 2 = 36$ km, quindi si incontrano a 36 km dalla prima città. Verifica: B ha percorso $12 \cdot 2 = 24$ km, e $36 + 24 = 60$.
:::

Nella figura il tratto tra A e B si riduce di 30 km ogni ora. È la somma delle due velocità. Lo stesso ragionamento vale per qualsiasi distanza e qualsiasi coppia di velocità.

::: proposition prop:wor-meet (Tempo d'incontro)
Due persone partono nello stesso momento, a distanza $d$ l'una dall'altra, e si muovono l'una verso l'altra con velocità costanti $v$ e $w$, con $v + w > 0$. Allora si incontrano dopo il tempo $t = \frac{d}{v + w}$.
:::

::: proof
Dopo il tempo $t$ la prima persona ha percorso $vt$ e la seconda ha percorso $wt$. Si incontrano quando queste due distanze insieme fanno la distanza totale $d$, cioè quando $vt + wt = d$. Il primo membro è $(v + w)t$ per la [[distributive-law|proprietà distributiva]]. Dividiamo entrambi i membri per $v + w$, che non è zero: $t = \frac{d}{v + w}$. Per i ciclisti, $t = \frac{60}{18 + 12} = 2$ ore.
:::

::: lean prop:wor-meet
:::

## Un grafico delle posizioni

Possiamo anche disegnare la posizione di ogni ciclista in funzione del tempo. Misura la posizione in km dalla prima città. Dopo $t$ ore A si trova a $18t$ e B a $60 - 12t$, perché B parte da 60 e si avvicina di 12 km alla prima città ogni ora. La @fig:wor-meet-graph mostra le due rette.

::: figure fig:wor-meet-graph {fig=s11-wor-meet-graph width=0.7}
Le posizioni dei due ciclisti, in km, in funzione del tempo in ore. Le due rette si incrociano per $t = 2$, a 36 km: lì i ciclisti si incontrano.
:::

I ciclisti si incontrano quando sono nello stesso punto, cioè quando $18t = 60 - 12t$. Questo è un secondo modello della stessa storia. Aggiungi $12t$ a entrambi i membri: $30t = 60$, quindi $t = 2$, come prima. Il punto in cui le rette si incrociano dà la stessa risposta, come nel Capitolo 7.

L'equazione $18t = 12t$ non è un modello dell'incontro. Dice che A e B hanno percorso la stessa distanza. La sua unica soluzione è $t = 0$, l'istante iniziale, quando nessuno dei due si è ancora mosso.

::: pitfall pit:wor-units (Usa una sola unità di tempo)
Sam pedala per 20 minuti a 12 km/h. Il prodotto $12 \cdot 20 = 240$ è sbagliato, perché la velocità è in km all'ora e il tempo è in minuti. Prima converti il tempo in ore: 20 minuti sono $\frac{20}{60} = \frac{1}{3}$ di un'ora. Quindi Sam percorre $12 \cdot \frac{1}{3} = 4$ km. Prima di scrivere un modello, scrivi tutti i tempi in una sola unità e tutte le lunghezze in una sola unità.
:::

::: check chk:wor-rates
1. Un treno viaggia a 90 km/h per 40 minuti. Quanta distanza percorre?
2. Due escursionisti distano 15 km. Camminano l'uno verso l'altro a 4 km/h e 6 km/h. Dopo quanto tempo si incontrano?
3. Una persona corre 10 km in 50 minuti. Qual è la sua velocità in km/h?
:::
