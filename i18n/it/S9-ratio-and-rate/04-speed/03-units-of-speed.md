---
title: Unità di velocità
source: content/S9-ratio-and-rate/04-speed/03-units-of-speed.md
source_hash: "9d39c7ab"
translator: agent
reviewed_by: ""
---

Un ghepardo può correre a circa 30 m/s per un breve tratto. Un'auto su una strada di campagna va a 72 km/h. Chi è più veloce? Il numero 72 è maggiore di 30, ma le unità sono diverse. Per confrontare le due velocità, scrivile con la stessa unità.

## Tre unità comuni

Una velocità è una distanza in un'unità di tempo, quindi la sua unità contiene un'unità di distanza e un'unità di tempo. Le più comuni sono tre.

- Chilometri all'ora, km/h, per auto, treni e viaggi lunghi.
- Metri al secondo, m/s, per corridori, vento, suono e scienza.
- Metri al minuto, m/min, per pedoni e tragitti brevi.

Se cambia l'unità, cambia il numero ma non la velocità. Nella @sec:how-fast Mai cammina 80 m ogni minuto. In 60 minuti cammina $60 \times 80 = 4800$ m, cioè 4.8 km. Quindi la sua velocità è 80 m/min e anche 4.8 km/h.

## Da chilometri all'ora a metri al secondo

::: proposition prop:spd-kmh-ms (36 km/h sono 10 m/s)
Una velocità di 36 km/h è uguale a una velocità di 10 m/s. In generale, per passare da km/h a m/s, dividi per 3.6. Per passare da m/s a km/h, moltiplica per 3.6.
:::

::: proof
Una velocità di 36 km/h significa 36 km ogni ora. Un chilometro è 1000 m, quindi 36 km sono $36 \times 1000 = 36{,}000$ m. Un'ora sono 60 minuti da 60 secondi, quindi 1 h sono $60 \times 60 = 3600$ s. Quindi la velocità è 36 000 m ogni 3600 s. A velocità costante, tempi uguali danno distanze uguali, quindi in un secondo la distanza è $36{,}000 \div 3600 = 10$ m. La velocità è 10 m/s.

Gli stessi passi valgono per qualsiasi velocità. Una velocità di $v$ km/h corrisponde a $1000 \times v$ m in ogni 3600 s. In un secondo sono $1000 \times v \div 3600$ m. Poiché $3600 \div 1000 = 3.6$, sono $v \div 3.6$ m in ogni secondo. Al contrario, una velocità di $w$ m/s corrisponde a $w$ m in ogni secondo, quindi a $3600 \times w$ m in un'ora, cioè $3600 \times w \div 1000 = 3.6 \times w$ km in un'ora.
:::

La @fig:spd-convert mostra la dimostrazione come [[ratio-table|tabella dei rapporti]]. La prima colonna è 36 000 m in 3600 s. Dividiamo entrambi i numeri per 60 e otteniamo 600 m in 60 s, la distanza di un minuto. Dividiamo di nuovo entrambi per 60 e otteniamo 10 m in 1 s, la distanza di un secondo. Il rapporto tra metri e secondi resta lo stesso in ogni colonna, perché ogni passo divide entrambe le righe per lo stesso numero.

::: figure fig:spd-convert {fig=s9-spd-convert width=1}
La velocità 36 km/h come tabella dei rapporti tra metri e secondi. Ogni freccia divide entrambe le righe per 60. L'ultima colonna dice 10 m in 1 s, quindi 36 km/h sono 10 m/s.
:::

Il numero 3.6 è un fattore di conversione: cambia il numero di una velocità da un'unità all'altra. Il Capitolo 5 parla dei fattori di conversione di ogni tipo. La @fig:spd-chart mostra il fattore 3.6 su una doppia retta dei numeri, da usare come una tabella.

::: figure fig:spd-chart {fig=s9-spd-chart width=1}
Una scala delle velocità: metri al secondo sulla retta di sopra e chilometri all'ora su quella di sotto. Ogni numero di sotto è 3.6 volte il numero che gli sta sopra. La coppia 10 m/s e 36 km/h è evidenziata.
:::

::: example ex:spd-units (Velocità in due unità)
- Il ghepardo corre a circa 30 m/s. Sono $30 \times 3.6 = 108$ km/h. L'auto a 72 km/h va a $72 \div 3.6 = 20$ m/s. Quindi il ghepardo è più veloce.
- Un corridore veloce percorre 100 m in circa 10 secondi. Sono circa 10 m/s, e $10 \times 3.6 = 36$ km/h.
- Leo va in bicicletta a 250 m/min. In un'ora percorre $60 \times 250 = 15{,}000$ m, cioè 15 km. La sua velocità è 15 km/h.
- Un vento di 54 km/h soffia a $54 \div 3.6 = 15$ m/s.
:::

::: example ex:spd-not-speed (Un rapporto che non è una velocità)
Un'auto consuma 1 litro di carburante ogni 15 km. Si scrive 15 km/L, «15 chilometri al litro». Nell'unità c'è la barra, ed è un rapporto tra grandezze, ma non è una velocità. La seconda unità è un volume, non un tempo. L'auto percorre 15 km per ogni litro di carburante, a qualsiasi velocità. Non puoi trasformare 15 km/L in km/h, perché il rapporto non dice niente sul tempo. Un'unità di velocità ha sempre un'unità di tempo dopo la barra.
:::

## Convertire qualsiasi unità di velocità

Non serve ricordare un fattore per ogni coppia di unità. Scrivi la velocità come una distanza in un tempo, cambia ogni unità e dividi per arrivare a un'unità di tempo.

::: example ex:spd-change-units (Un pedone in m/min e km/h)
Un pedone va a 5.4 km/h. Trova la sua velocità in m/min e in m/s.

Passo 1. Scrivi la velocità come una distanza in un tempo. Il pedone percorre 5.4 km in 1 h.

Passo 2. Cambia ogni unità. 5.4 km sono $5.4 \times 1000 = 5400$ m, e 1 h sono 60 min. Quindi il pedone percorre 5400 m in 60 min.

Passo 3. Dividi per arrivare a un'unità di tempo. In un minuto il pedone percorre $5400 \div 60 = 90$ m, quindi la velocità è 90 m/min. Un minuto sono 60 s, quindi in un secondo il pedone percorre $90 \div 60 = 1.5$ m, e la velocità è 1.5 m/s.

Passo 4. Controlla con il fattore. $5.4 \div 3.6 = 1.5$, quindi 5.4 km/h sono 1.5 m/s.
:::

::: pitfall pit:spd-wrong-way (Moltiplicare dove devi dividere)
Leo converte 36 km/h in m/s. Ricorda il numero 3.6 e calcola $36 \times 3.6 = 129.6$ m/s. È più veloce di un'auto da corsa, quindi qualcosa non va. In un secondo si fa poca strada, quindi il numero in m/s è sempre più piccolo del numero in km/h: dividi per 3.6. Controlla ogni risposta con il buon senso. Un pedone va a circa 1 o 2 m/s, un ciclista a circa 5 m/s e un'auto in autostrada a circa 30 m/s.
:::

::: check chk:spd-units
1. Converti 90 km/h in m/s.
2. Converti 25 m/s in km/h.
3. Un nuotatore nuota a 1.2 m/s. Una barca va a 4 km/h. Chi è più veloce?
4. Converti 3 km/h in m/min.
:::
