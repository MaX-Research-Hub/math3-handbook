---
title: Grafici spazio-tempo
source: content/S9-ratio-and-rate/04-speed/05-distance-time-graphs.md
source_hash: "f93eb45d"
translator: agent
reviewed_by: ""
---

Leo va in bicicletta a casa di un amico. Percorre 6 km in 30 minuti, si ferma 15 minuti in un negozio e percorre gli ultimi 4 km in 20 minuti. Un elenco di numeri non fa vedere il viaggio a colpo d'occhio. Un grafico sì: vedi subito quando Leo pedala e quando si ferma.

## Un grafico di un viaggio

::: definition def:spd-distance-time-graph (Grafico spazio-tempo) {lean="none: school language for the graph of a position as a function of time; the hidden layer states the facts about the numbers"}
Un **grafico spazio-tempo** mostra un viaggio su due assi. Il tempo sta sull'asse orizzontale e la distanza da un luogo fisso sull'asse verticale. Un punto $(t, d)$ sul grafico dice che al tempo $t$ il viaggiatore si trova alla distanza $d$ da quel luogo.
:::

Il luogo fisso è spesso il punto di partenza del viaggio, e il tempo inizia a 0 quando il viaggio inizia. La @fig:spd-graph-steady mostra tre viaggi a velocità costante in 2 ore: una camminata a 4 km/h, una pedalata a 12 km/h e un monopattino a 20 km/h.

::: figure fig:spd-graph-steady {fig=s9-spd-graph-steady width=1}
Grafici spazio-tempo di tre velocità costanti. Ciascuno è una retta che passa per 0, e più la velocità è alta, più la retta è ripida. Sulla retta della bicicletta, a ogni ora in avanti si sale di 12 km.
:::

Leggi la retta della bicicletta. Dopo 1 ora la bicicletta è a 12 km dalla partenza, quindi il punto $(1, 12)$ sta sulla retta. Dopo 1.5 ore è a $12 \times 1.5 = 18$ km dalla partenza, quindi $(1.5, 18)$ sta sulla retta. Ogni punto è una coppia di un tempo e una distanza, come sulla doppia retta dei numeri della @fig:spd-steady.

::: proposition prop:spd-straight-line (Una velocità costante è una retta)
A velocità costante, il grafico spazio-tempo è una retta che passa per il punto $(0, 0)$. Per ogni unità di tempo in avanti, la retta sale di quanto dice la velocità. Quindi una velocità più alta dà una retta più ripida.
:::

::: proof
Al tempo 0 il viaggiatore è alla partenza, quindi $(0, 0)$ sta sul grafico. Facciamo un passo di un'unità di tempo in avanti. In ogni unità di tempo il viaggiatore percorre la stessa distanza, cioè la velocità. Quindi, per ogni passo di un'unità in avanti, il grafico sale di quella distanza, da qualunque punto si parta. Allo stesso modo, per un passo di mezza unità sale della metà. Passi in avanti uguali fanno salire sempre della stessa quantità, quindi il grafico non si piega mai: è una retta. Un viaggiatore più veloce sale di più per ogni unità in avanti, quindi la retta è più ripida.
:::

Una retta che passa per 0 è il grafico di una proporzionalità diretta, e il Capitolo 9 parla di tutte queste rette.

Per leggere una velocità da una retta che passa per 0, scegli un punto sulla retta dove riesci a leggere bene entrambi i numeri, e dividi la distanza per il tempo. Sulla retta del monopattino nella @fig:spd-graph-steady, il punto $(2, 40)$ dà $40 \div 2 = 20$ km/h. Puoi anche usare un passo qualsiasi lungo la retta: sulla retta della bicicletta, il passo da $(1, 12)$ a $(2, 24)$ è di 1 ora in avanti e 12 km in su, quindi la velocità è 12 km/h.

::: example ex:spd-not-a-graph (Una retta che non può essere un viaggio)
Una retta verticale non può far parte di un grafico spazio-tempo. Una retta verticale da $(1, 5)$ a $(1, 8)$ direbbe che al tempo 1 ora il viaggiatore è a 5 km da casa e anche a 8 km da casa. Nessuno è in due luoghi nello stesso momento. E un grafico che va verso sinistra tornerebbe indietro nel tempo. Un grafico spazio-tempo può salire, scendere o restare piatto, ma non può mai andare dritto verso l'alto né verso sinistra.
:::

## Fermate e cambi di velocità

Il grafico di un viaggio con cambi di velocità è fatto di tratti rettilinei, uno per ogni parte a velocità costante. La @fig:spd-graph-stop mostra il viaggio di Leo.

::: figure fig:spd-graph-stop {fig=s9-spd-graph-stop width=1}
Il viaggio di Leo come grafico spazio-tempo: 6 km in 30 minuti, una fermata di 15 minuti e 4 km in 20 minuti. Il tratto piatto è la fermata. Entrambi i tratti in movimento sono a 12 km/h.
:::

Il tratto piatto da 30 a 45 minuti è la fermata. Mentre Leo è fermo, il tempo passa ma la distanza da casa non cambia. Quindi il grafico va in avanti ma non in su, e la velocità è 0.

::: example ex:spd-read-graph (Leggere il viaggio di Leo)
Trova la velocità di Leo in ogni tratto della @fig:spd-graph-stop, e la sua velocità media per tutto il viaggio.

Passo 1. Trova i vertici del grafico, cioè i punti dove cambia direzione. Sono $(0, 0)$, $(30, 6)$, $(45, 6)$ e $(65, 10)$, con il tempo in minuti e la distanza in km.

Passo 2. Per ogni tratto, dividi quanto sale per quanto va in avanti, in ore. Nel primo tratto sono 6 km in 30 minuti, cioè 0.5 h, e $6 \div 0.5 = 12$ km/h. Il secondo tratto è piatto: 0 km/h, una fermata. Nel terzo tratto sono 4 km in 20 minuti, cioè $\tfrac{1}{3}$ h, e $4 \div \tfrac{1}{3} = 12$ km/h.

Passo 3. Per la velocità media, usa tutto il viaggio. Leo percorre 10 km in 65 minuti, cioè $\tfrac{65}{60} = \tfrac{13}{12}$ h. La sua velocità media è $10 \div \tfrac{13}{12} = \tfrac{120}{13} \approx 9.2$ km/h. È minore di 12 km/h perché la fermata aggiunge tempo senza aggiungere distanza.
:::

## Dove si incontrano due viaggiatori

Un grafico può mostrare due viaggiatori insieme. Mai parte da casa a piedi, a 5 km/h, verso un paese a 12 km. Nello stesso momento Leo parte in bicicletta dal paese verso la casa di Mai, a 15 km/h, sulla stessa strada. Dove si incontrano? Nella @fig:spd-meet la distanza è misurata dalla casa di Mai. La retta di Mai parte da 0 e sale. Leo si avvicina alla casa di Mai, quindi la sua retta parte da 12 km e scende.

::: figure fig:spd-meet {fig=s9-spd-meet width=1}
Mai cammina da casa a 5 km/h. Nello stesso momento Leo pedala verso di lei a 15 km/h, partendo da 12 km di distanza. La distanza è misurata dalla casa di Mai. Le rette si incrociano a 36 minuti e 3 km: lì si incontrano.
:::

Si incontrano quando sono nello stesso luogo nello stesso momento: è il punto che sta su entrambe le rette, dove si incrociano. Nella @fig:spd-meet questo avviene dopo 36 minuti, a 3 km dalla casa di Mai.

Puoi verificarlo con i tre fatti. In 36 minuti, cioè 0.6 h, Mai cammina $5 \times 0.6 = 3$ km. Leo pedala $15 \times 0.6 = 9$ km, quindi è a $12 - 9 = 3$ km dalla casa di Mai. C'è anche un modo senza il grafico. Ogni ora, la distanza tra i due si riduce di $5 + 15 = 20$ km. All'inizio è di 12 km, quindi si annulla dopo $12 \div 20 = 0.6$ h, cioè 36 minuti.

::: pitfall pit:spd-not-a-map (Il grafico non è un disegno della strada)
Leo guarda la retta della @fig:spd-graph-stop e dice: «Ho pedalato in salita, poi in piano, poi su per un'altra collina.» Ma il grafico non mostra le colline. Una retta che sale significa che la distanza da casa aumenta. Un tratto piatto è una fermata, non una strada in piano. Una retta che scende, come quella di Leo nella @fig:spd-meet, vuol dire che ci si avvicina al luogo fisso, non che si va in discesa. Prima di leggere un grafico, leggi i nomi degli assi.
:::

::: check chk:spd-graphs
1. Un grafico spazio-tempo di un viaggio a velocità costante passa per $(0, 0)$ e $(3, 45)$, con il tempo in ore e la distanza in km. Trova la velocità.
2. Due rette che passano per 0 rappresentano due ciclisti. Una è più ripida. Quale ciclista è più veloce?
3. Un grafico ha un tratto piatto da 10 a 25 minuti. Che cosa fa il viaggiatore in quel momento?
4. Due amici abitano a 10 km di distanza e camminano l'uno verso l'altro a 4 km/h e 6 km/h. Dopo quanto tempo si incontrano?
:::
