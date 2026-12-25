---
title: Quanto veloce?
source: content/S9-ratio-and-rate/04-speed/01-how-fast.md
source_hash: "0f8cdf33"
translator: agent
reviewed_by: ""
---

Due corridori si allenano su una pista. Mai corre 800 m in 4 minuti. Leo corre 1500 m in 6 minuti. Chi corre più veloce? Questa domanda è più difficile di quella della @fig:spd-opening. Leo va più lontano, ma impiega anche più tempo. Non basta confrontare le distanze, perché i tempi sono diversi, e non basta confrontare i tempi, perché le distanze sono diverse.

La soluzione è confrontare i due corridori nello stesso tempo. Prendiamo un minuto. Se Mai corre a passo costante, percorre $800 \div 4 = 200$ m in ogni minuto. Leo percorre $1500 \div 6 = 250$ m in ogni minuto. Ora i tempi sono gli stessi, un minuto, e Leo va più lontano. Quindi Leo è più veloce.

## La velocità come valore unitario

Il passo di Mai e quello di Leo sono costanti: ogni minuto è come tutti gli altri. La @fig:spd-steady mostra un'auto che percorre 60 km in ogni ora, come doppia retta dei numeri. Ogni coppia di numeri, uno sopra l'altro, corrisponde a un momento del viaggio.

::: figure fig:spd-steady {fig=s9-spd-steady width=1}
Un'auto a velocità costante di 60 km/h. Dopo 1, 2 e 3 ore ha percorso 60, 120 e 180 km. Ogni coppia è nel rapporto $1 : 60$. La coppia di un'ora è evidenziata.
:::

I tempi e le distanze nella @fig:spd-steady sono nel rapporto $1 : 60$. Ogni ora è un gruppo di 1 ora e 60 km che si ripete, come nel Capitolo 1. È quello che intendiamo per velocità costante.

::: definition def:spd-speed (Velocità) {lean="none: school language for motion at a constant rate; the hidden layer states the facts about the numbers"}
Qualcosa si muove a **velocità costante** quando il tempo e la distanza restano nello stesso rapporto in ogni parte del viaggio: in tempi uguali percorre distanze uguali. La sua **velocità** è allora la distanza che percorre in un'unità di tempo.
:::

Quindi una velocità è un [[unit-rate|valore unitario]], come nel Capitolo 3: un [[rate|rapporto]] tra distanza e tempo, per un'unità di tempo. Scriviamo una velocità con l'unità di distanza, una barra e l'unità di tempo. L'auto percorre 60 km in ogni ora, quindi la sua velocità è 60 km/h, che si legge «60 chilometri all'ora». Le parole «all'ora» significano «in ogni ora». Mai corre 200 m in ogni minuto, quindi la sua velocità è 200 m/min, che si legge «200 metri al minuto».

::: example ex:spd-speeds (Velocità costanti)
- Nella @fig:spd-opening Mai cammina 0.24 km ogni 3 minuti. In 15 minuti ci sono 5 di questi intervalli, e Mai percorre 1.2 km. In un minuto percorre $1.2 \div 15 = 0.08$ km, cioè 80 m. La sua velocità è 80 m/min.
- Leo va in bicicletta 3 km in 12 minuti. In un minuto percorre $3 \div 12 = 0.25$ km, cioè 250 m. La sua velocità è 250 m/min.
- Il suono nell'aria percorre circa 340 m ogni secondo. La sua velocità è circa 340 m/s, che si legge «metri al secondo».
:::

I viaggi veri, di solito, non sono a velocità costante. Un autobus rallenta nelle curve e si ferma per far salire e scendere le persone. La @fig:spd-not-steady mostra un'auto e un autobus negli stessi cinque minuti.

::: figure fig:spd-not-steady {fig=s9-spd-not-steady width=1}
Dove si trovano un'auto e un autobus dopo ogni minuto, su una stessa scala. I tratti dell'auto sono uguali: percorre 1 km ogni minuto. Quelli dell'autobus no, e nel secondo minuto l'autobus è fermo.
:::

::: example ex:spd-bus (Un viaggio non a velocità costante)
Nei cinque minuti della @fig:spd-not-steady l'autobus percorre 0.5, 0, 0.8, 0.3 e 0.8 km. Tempi uguali danno distanze diverse, quindi l'autobus non si muove a velocità costante. «La distanza in un minuto» non ha una sola risposta per l'autobus. Nella @sec:average-speed vedrai quale velocità dare a un viaggio così.
:::

## Più veloce vuol dire più lontano e prima

Diciamo che Leo è più veloce di Mai quando la sua velocità è maggiore: in ogni unità di tempo va più lontano. La prossima proposizione mostra che la definizione va d'accordo con i due modi di fare il confronto nella vita di tutti i giorni.

::: proposition prop:spd-faster (Più veloce vuol dire più lontano e prima)
Mai e Leo si muovono a velocità costanti, e la velocità di Leo è maggiore di quella di Mai. Allora, in un tempo qualsiasi, Leo va più lontano di Mai. E, per una distanza qualsiasi, Leo ci mette meno tempo di Mai.
:::

::: proof
Prendiamo il minuto come unità di tempo. In un numero intero di minuti, come 7, ciascuno dei due percorre 7 volte la sua distanza di un minuto (@prop:rat-groups). Sette gruppi di un numero maggiore sono più di sette gruppi di un numero minore, quindi Leo va più lontano. Per una frazione di minuto il ragionamento è lo stesso. A velocità costante, un terzo di minuto dà un terzo della distanza di un minuto, e un terzo della distanza maggiore è maggiore. Quindi in un tempo qualsiasi Leo va più lontano.

Ora facciamo percorrere a entrambi la stessa distanza, per esempio dalla porta a scuola. Guardiamo il momento in cui Mai arriva a scuola. In quel tempo Leo avrebbe percorso più strada di Mai, quindi avrebbe già superato la scuola. Quindi Leo è arrivato prima: ci ha messo meno tempo.
:::

## Trovare una velocità

Per trovare una velocità, trova la distanza in un'unità di tempo. Usa la stessa unità di tempo per entrambi i movimenti, e la stessa unità di distanza, altrimenti i numeri non si confrontano.

::: example ex:spd-compare (Chi è più veloce?)
Un treno percorre 270 km in 3 ore a velocità costante. Un pullman percorre 340 km in 4 ore a velocità costante. Qual è più veloce?

Passo 1. Scrivi la distanza e il tempo di ciascuno. Il treno percorre 270 km in 3 h. Il pullman percorre 340 km in 4 h.

Passo 2. Dividi la distanza per il numero di unità di tempo. Il treno percorre $270 \div 3 = 90$ km in ogni ora. Il pullman percorre $340 \div 4 = 85$ km in ogni ora.

Passo 3. Confronta le velocità, con le unità. Il treno va a 90 km/h e il pullman a 85 km/h, quindi il treno è più veloce. Controllo: in 3 ore il pullman percorre $3 \times 85 = 255$ km, che è meno dei 270 km del treno.
:::

::: pitfall pit:spd-farther (Una distanza maggiore non significa una velocità maggiore)
Il padre di Mai fa 20 km in auto per andare al lavoro. Leo va in bicicletta 3 km per andare a scuola. «Quindi l'auto è più veloce», dice Leo. Le distanze non bastano per dirlo: se nel traffico il viaggio in auto è durato 2 ore, l'auto è andata a 10 km/h. Allo stesso modo, un tempo minore da solo non dice che la velocità è maggiore. Per una velocità servono tutti e due i numeri, la distanza e il tempo.
:::

::: check chk:spd-how-fast
1. Un ciclista percorre 45 km in 3 ore a velocità costante. Trova la velocità in km/h.
2. Una tartaruga cammina 12 m in 4 minuti a passo costante. Trova la sua velocità in m/min.
3. Il corridore A corre 400 m in 2 minuti. Il corridore B corre 1000 m in 4 minuti. Entrambi corrono a passo costante. Chi è più veloce?
4. Un ascensore sale di 3 piani, si ferma per 30 secondi, poi sale di altri 5 piani. Si muove a velocità costante? Spiega perché.
:::
