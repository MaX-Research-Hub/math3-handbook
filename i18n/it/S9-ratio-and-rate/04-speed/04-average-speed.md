---
title: Velocità media
source: content/S9-ratio-and-rate/04-speed/04-average-speed.md
source_hash: "f9bf1d76"
translator: agent
reviewed_by: ""
---

La famiglia di Leo percorre 120 km in macchina per arrivare a un lago. All'andata la strada è libera, e viaggiano a una velocità costante di 60 km/h. Al ritorno c'è molto traffico, e viaggiano a una velocità costante di 40 km/h. Qual è la loro velocità per tutto il viaggio, andata e ritorno? Molti dicono 50 km/h, il numero a metà tra 60 e 40. Questa sezione mostra che la risposta è 48 km/h, e spiega perché.

## Distanza totale su tempo totale

Il viaggio non ha una velocità costante, quindi «la distanza in un'ora» non ha una sola risposta, come per l'autobus della @fig:spd-not-steady. Ma possiamo fare una domanda diversa: a quale velocità costante la famiglia farebbe lo stesso percorso totale nello stesso tempo totale?

::: definition def:spd-average-speed (Velocità media) {lean="none: school language for total distance over total time; the hidden layer states the facts about the numbers"}
La **velocità media** di un viaggio è la distanza totale divisa per il tempo totale:

$$\text{velocità media} = \text{distanza totale} \div \text{tempo totale}.$$

È la velocità costante a cui si farebbe lo stesso percorso totale nello stesso tempo totale.
:::

Il tempo totale comprende ogni fermata e ogni tratto lento. Per un viaggio a velocità costante, la velocità media è la velocità costante, perché la distanza divisa per il tempo è la velocità (@prop:spd-three-facts).

::: example ex:spd-averages (Velocità medie)
- L'autobus della @fig:spd-not-steady percorre 2.4 km in 5 minuti. La sua velocità media è $2.4 \div 5 = 0.48$ km/min, cioè $0.48 \times 60 = 28.8$ km/h. Un'auto a 28.8 km/h costanti, dopo 5 minuti, sarebbe nello stesso posto dell'autobus, ma non minuto per minuto.
- Mai cammina 1.2 km fino a un negozio in 15 minuti, sta 10 minuti nel negozio e rifà la strada di 1.2 km in 15 minuti. La distanza totale è 2.4 km e il tempo totale è 40 minuti, cioè $\tfrac{2}{3}$ h. La sua velocità media è $2.4 \div \tfrac{2}{3} = 3.6$ km/h. Senza la fermata sarebbe 4.8 km/h.
:::

## Tempi uguali e distanze uguali

Torniamo al lago. La @fig:spd-there-back (a) mostra il viaggio come una barra di ore, con la distanza di ogni ora nella casella. I 120 km all'andata richiedono $120 \div 60 = 2$ ore, e i 120 km al ritorno richiedono $120 \div 40 = 3$ ore.

::: figure fig:spd-there-back {fig=s9-spd-there-back width=1}
Viaggi a 60 km/h e 40 km/h come barre di ore. Ogni casella è un'ora, con i suoi chilometri. (a) Distanze uguali, 120 km all'andata e 120 al ritorno: 240 km in 5 ore, una media di 48 km/h. (b) Tempi uguali, 1 ora a ciascuna velocità: 100 km in 2 ore, una media di 50 km/h.
:::

Il viaggio completo è 240 km in 5 ore, quindi la velocità media è $240 \div 5 = 48$ km/h, non 50 km/h. Le caselle mostrano il perché. La famiglia sta 3 ore a 40 km/h e solo 2 ore a 60 km/h, quindi la media si sposta verso la velocità più bassa.

Nella @fig:spd-there-back (b) i tempi sono uguali: 1 ora a 60 km/h e 1 ora a 40 km/h. Allora la media è $100 \div 2 = 50$ km/h, a metà tra le due velocità. Le due proposizioni seguenti dicono quando la media delle due velocità, cioè la loro somma divisa per 2, è uguale alla velocità media.

::: proposition prop:spd-equal-times (Tempi uguali)
Un viaggio ha due tratti. Il primo tratto è a una velocità costante $u$ e il secondo tratto è a una velocità costante $v$, e i due tratti durano lo stesso tempo. Allora la velocità media del viaggio è la media delle due velocità, $(u + v) \div 2$.
:::

::: proof
Sia $t$ la durata di ogni tratto. Il primo tratto percorre $u \times t$ e il secondo percorre $v \times t$ (@prop:spd-three-facts). Insieme i due tratti percorrono $u \times t + v \times t = (u + v) \times t$. Il tempo totale è $2 \times t$. Quindi la velocità media è $(u + v) \times t \div (2 \times t)$. Il fattore $t$ compare sia nella distanza sia nel tempo, quindi si semplifica, e la velocità media è $(u + v) \div 2$.
:::

::: proposition prop:spd-equal-distances (Distanze uguali)
Un viaggio ha due tratti di distanza uguale. Il primo tratto è a una velocità costante $u$ e il secondo tratto a una velocità costante $v$, con $v$ minore di $u$. Allora la velocità media del viaggio è minore della media delle due velocità.
:::

::: proof
I due tratti hanno la stessa distanza, e il secondo è più lento, quindi richiede più tempo (@prop:spd-faster). Dividiamo il tratto lento in due pezzi. Il primo pezzo dura quanto il tratto veloce. Il secondo pezzo è il tempo in più.

Il tratto veloce e il primo pezzo del tratto lento hanno tempi uguali. Quindi per la @prop:spd-equal-times la loro velocità media è $m = (u + v) \div 2$. Se il viaggio continuasse a $m$ anche per il tempo in più, la sua media resterebbe $m$. Ma nel tempo in più viaggia a $v$, che è minore di $m$, quindi in quel tempo percorre una distanza minore di quella che percorrerebbe a $m$. Quindi il viaggio intero percorre una distanza minore di quella di un viaggio a velocità costante $m$ nello stesso tempo totale. La distanza totale divisa per il tempo totale è minore di $m$.
:::

Quindi la media di due velocità è la velocità media quando i tempi sono uguali, ed è troppo grande quando le distanze sono uguali, come in un viaggio di andata e ritorno.

::: example ex:spd-there-back (Andata e ritorno)
Mai va in bicicletta 12 km in salita a 8 km/h e torna giù per la stessa strada a 24 km/h. Trova la sua velocità media.

Passo 1. Trova il tempo di ogni tratto. In salita: $12 \div 8 = 1.5$ h. In discesa: $12 \div 24 = 0.5$ h.

Passo 2. Trova la distanza totale e il tempo totale. La distanza è $12 + 12 = 24$ km. Il tempo è $1.5 + 0.5 = 2$ h.

Passo 3. Dividi. La velocità media è $24 \div 2 = 12$ km/h.

Passo 4. Confronta con la media, come controllo. La media di 8 e 24 è 16. La velocità media, 12 km/h, è minore, come dice la @prop:spd-equal-distances. Mai va 1.5 h alla velocità bassa e solo 0.5 h a quella alta.
:::

::: pitfall pit:spd-mean-of-speeds (Prendere la media delle velocità)
La madre di Leo percorre 60 km a 30 km/h e poi 60 km a 90 km/h. Leo dice che la sua velocità media è $(30 + 90) \div 2 = 60$ km/h. Invece il primo tratto dura 2 ore e il secondo solo $\tfrac{2}{3}$ h. Il viaggio è di 120 km in $2\tfrac{2}{3}$ h, e $120 \div 2\tfrac{2}{3} = 45$ km/h. Non prendere la media delle velocità se i tempi non sono uguali. Trova la distanza totale e il tempo totale, fermate comprese, e dividi.
:::

::: check chk:spd-average
1. Un'automobile percorre 150 km in 2 ore, si ferma per 30 minuti e poi percorre 50 km in 30 minuti. Trova la sua velocità media per tutto il viaggio.
2. Una barca viaggia per 1 ora a 10 km/h e poi per 1 ora a 20 km/h. Trova la sua velocità media.
3. Una barca percorre 20 km a 10 km/h e poi 20 km a 20 km/h. Trova la sua velocità media.
4. Perché le risposte delle domande 2 e 3 sono diverse?
:::
