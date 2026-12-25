---
title: Distanza, velocità e tempo
source: content/S9-ratio-and-rate/04-speed/02-distance-and-time.md
source_hash: "967dc5aa"
translator: agent
reviewed_by: ""
---

Un treno va a una velocità costante di 90 km/h. Quanta distanza percorre in 3 ore? Quanto tempo gli serve per 450 km? Ogni domanda dà due delle tre quantità, distanza, velocità e tempo, e chiede la terza. In questa sezione impari a trovarle tutte e tre partendo dai gruppi che si ripetono.

## Tre fatti

Pensa a un viaggio a velocità costante come a una barra di caselle uguali, una casella per ogni ora. Ogni casella contiene la distanza di un'ora, che è la velocità. La @fig:spd-three-facts (a) mostra un viaggio di 3 ore a 60 km/h: tre caselle di 60 km.

::: figure fig:spd-three-facts {fig=s9-spd-three-facts width=1}
(a) Un viaggio di 3 ore a 60 km/h come tre caselle uguali, una per ogni ora. La barra intera è $3 \times 60 = 180$ km. (b) Un aiuto per ricordare i tre fatti. Copri la quantità che vuoi trovare e le altre due ti mostrano come fare.
:::

La barra mostra tre fatti insieme. La barra intera è la distanza. Ogni casella è la velocità. Il numero delle caselle è il tempo.

::: proposition prop:spd-three-facts (Distanza, velocità e tempo)
Per un viaggio a velocità costante, quando le unità della velocità corrispondono a quelle della distanza e del tempo:

$$\text{distanza} = \text{velocità} \times \text{tempo}, \qquad \text{tempo} = \text{distanza} \div \text{velocità}, \qquad \text{velocità} = \text{distanza} \div \text{tempo}.$$
:::

::: proof
Partiamo da un numero intero di ore, per esempio 3. A ogni ora corrispondono tanti chilometri quanti ne dice la velocità, quindi in 3 ore i chilometri sono 3 volte tanti, cioè $3 \times$ velocità (@prop:rat-groups). Per una parte di ora, usiamo il fatto che tempi uguali danno distanze uguali. Mezz'ora è una delle due metà uguali di un'ora, quindi la sua distanza è metà di quella di un'ora. Un tempo di 2.5 ore è 2 ore e mezza, quindi la distanza è 2 volte e mezza quella di un'ora, cioè $2.5 \times$ velocità. Quindi la distanza è la velocità moltiplicata per il tempo.

Gli altri due fatti si ricavano dalla barra. Per trovare il tempo, ci chiediamo quante caselle grandi come la velocità riempiono la distanza. È la divisione come «quanti gruppi»: il tempo è la distanza divisa per la velocità. Per trovare la velocità, dividiamo la distanza in parti uguali tra le ore. È la divisione come «quanto in ogni gruppo»: la velocità è la distanza divisa per il tempo. In ogni caso la divisione annulla la moltiplicazione del primo fatto.
:::

Le unità devono corrispondere, perché 60 km/h significa 60 km in ogni ora: il tempo da moltiplicare è in ore, non in minuti. Se il tempo è in minuti, prima trasformalo in ore.

Il triangolo della @fig:spd-three-facts (b) contiene i tre fatti in un'unica immagine. Copri la quantità che vuoi trovare. Se copri la distanza, vedi la velocità accanto al tempo: moltiplica. Se copri il tempo o la velocità, vedi la distanza sopra l'altra quantità: dividi. Il triangolo è solo un modo per ricordare. Il motivo sta nella barra di caselle. Se dimentichi il triangolo, disegna qualche casella e chiedi: quanto vale una casella, quante caselle ci sono, quanto vale la barra intera?

::: example ex:spd-three-uses (Il treno)
Il treno va a una velocità costante di 90 km/h.

- In 3 ore percorre $90 \times 3 = 270$ km.
- Per 450 km gli servono $450 \div 90 = 5$ ore, perché 5 caselle da 90 km riempiono 450 km.
- In 2.5 ore percorre $90 \times 2.5 = 225$ km: due caselle da 90 km e mezza casella da 45 km.
- Un secondo treno percorre 150 km in 2 ore. La sua velocità è $150 \div 2 = 75$ km/h, quindi non va a 90 km/h.
:::

::: example ex:spd-not-steady (Un controesempio: un viaggio non a velocità costante)
Nella prima ora un autobus percorre 30 km, attraverso una città con molte fermate. Nella seconda ora percorre 80 km su una strada principale. Il viaggio è di 110 km in 2 ore. Quanta strada ha fatto l'autobus nella prima mezz'ora?

I fatti della @prop:spd-three-facts non rispondono a questa domanda. Serve una velocità costante, perché tutte le ore siano caselle grandi uguali. Qui le due caselle sono di 30 km e 80 km, quindi la barra non è fatta di caselle uguali. La divisione $110 \div 2 = 55$ km/h dà un numero, ma l'autobus non ha percorso 55 km in nessuna delle due ore, e $55 \times 0.5 = 27.5$ km non è la distanza della prima mezz'ora. Magari in quella mezz'ora l'autobus è rimasto fermo 10 minuti a una fermata. Il numero 55 km/h è la velocità media del viaggio, come spieghiamo nella @sec:average-speed.
:::

## Ore e minuti

I tempi veri sono spesso in ore e minuti, per esempio 1 h 30 min. Con una velocità in km/h, il tempo deve essere in ore. La @fig:spd-time-line mostra i minuti e le ore come doppia retta dei numeri.

::: figure fig:spd-time-line {fig=s9-spd-time-line width=1}
I minuti sulla retta di sopra e le ore sulla retta di sotto. 60 minuti sono 1 ora, quindi 20 minuti sono $\tfrac{1}{3}$ di ora, 30 minuti sono 0.5 ore e 90 minuti sono 1.5 ore.
:::

Per scrivere i minuti in ore, dividi i minuti per 60. Quindi 45 min sono $\tfrac{45}{60} = \tfrac{3}{4}$ h, cioè 0.75 h. Ma 20 min sono $\tfrac{20}{60} = \tfrac{1}{3}$ h, e questo decimale non finisce mai: 0.3333 e così via, sempre con il 3. Un tempo così è meglio lasciarlo come frazione.

::: example ex:spd-minutes (Tempi in minuti)
- Un autobus va a 45 km/h per 20 minuti. Il tempo è $\tfrac{1}{3}$ h, quindi la distanza è $45 \div 3 = 15$ km.
- Un'auto va a 80 km/h per 1 h 15 min. Il tempo è $1 + \tfrac{15}{60} = 1.25$ h, quindi la distanza è $80 \times 1.25 = 100$ km.
:::

Al contrario, per passare dalle ore ai minuti si moltiplica per 60. Un tempo di 0.4 h è $0.4 \times 60 = 24$ minuti. Un tempo di 2.25 h è 2 ore e $0.25 \times 60 = 15$ minuti, cioè 2 h 15 min.

::: example ex:spd-how-long (Quanto tempo ci vuole?)
La zia di Mai percorre in auto 75 km fino a un lago, a una velocità costante di 90 km/h. Quanto dura il viaggio, in ore e minuti?

Passo 1. Scegli il fatto che ti serve. Conosci la distanza e la velocità, e vuoi il tempo: tempo $=$ distanza $\div$ velocità.

Passo 2. Dividi, con unità corrispondenti. La velocità è in km/h e la distanza in km, quindi il tempo viene in ore: $75 \div 90 = \tfrac{75}{90} = \tfrac{5}{6}$ h.

Passo 3. Trasforma le ore in minuti. Moltiplica per 60: $\tfrac{5}{6} \times 60 = 50$ minuti.

Passo 4. Controlla con il primo fatto. In 50 minuti, cioè $\tfrac{5}{6}$ h, l'auto percorre $90 \times \tfrac{5}{6} = 75$ km. Il viaggio dura 50 minuti.
:::

::: pitfall pit:spd-one-thirty (1 h 30 min non è 1.30 h)
Un viaggio di 130 km dura 1 h 30 min. Leo scrive 1.30 h e calcola una velocità di $130 \div 1.3 = 100$ km/h. Ma 1.30 h è lo stesso numero di 1.3 h, e 0.3 h sono $0.3 \times 60 = 18$ minuti. Quindi 1.3 h sono 1 h 18 min. Le cifre dopo la virgola contano decimi e centesimi di un'ora, non minuti. Trenta minuti sono mezz'ora, quindi 1 h 30 min sono 1.5 h, e la velocità è $130 \div 1.5 \approx 86.7$ km/h.
:::

::: check chk:spd-distance-time
1. Una nave va a una velocità costante di 24 km/h per 5 ore. Quanta distanza percorre?
2. Una ciclista percorre 54 km a una velocità costante di 18 km/h. Quanto tempo ci mette?
3. Scrivi 1 h 45 min e 40 min in ore.
4. Un'auto percorre 210 km in 2 h 30 min a velocità costante. Trova la sua velocità.
5. Una calcolatrice dice che un viaggio dura 3.2 h. Scrivi il tempo in ore e minuti.
:::
