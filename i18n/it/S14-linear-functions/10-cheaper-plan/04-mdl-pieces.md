---
title: Modelli a tratti e limiti di un modello
source: content/S14-linear-functions/10-cheaper-plan/04-mdl-pieces.md
source_hash: "25805aa7"
translator: agent
reviewed_by: ""
---

Una società elettrica chiede 2 per ciascuno dei primi 100 kilowattora di un mese, e 3 per ogni kilowattora oltre 100. Una famiglia consuma 160 kilowattora. Quanto paga? I primi 100 costano $2 \times 100 = 200$, e gli altri 60 costano $3 \times 60 = 180$. Quindi la bolletta è 380. Il prezzo unitario cambia a 100, quindi una sola retta non descrive tutta la bolletta.

## Due tratti che si incontrano

Per $x \leq 100$ la bolletta è $y = 2x$. Per $x \geq 100$ la bolletta è 200 per le prime 100 unità, più 3 per ciascuna delle altre $x - 100$: $y = 200 + 3(x - 100) = 3x - 100$. Entrambe le regole danno 200 in $x = 100$. La @fig:mdl-pieces mostra la bolletta come due tratti di retta che si incontrano in $(100, 200)$.

::: figure fig:mdl-pieces {fig=s14-mdl-pieces width=0.65}
La bolletta elettrica: il tratto di $y = 2x$ da 0 a 100 kilowattora, e il tratto della retta più ripida $y = 3x - 100$ oltre 100. I tratti si incontrano in $(100, 200)$. La linea tratteggiata prolunga il primo tratto, e sta sotto la bolletta per un consumo superiore a 100 kilowattora.
:::

::: proposition prop:mdl-pieces (Due prezzi, un solo grafico)
Una tariffa chiede $a$ per ciascuna unità fino a $k$ unità, e $b$ per ciascuna unità oltre $k$. Allora il costo di $x$ unità è $y = ax$ per $0 \leq x \leq k$, e
$$y = bx - (b - a)k$$
per $x \geq k$. Entrambe le regole danno $ak$ in $x = k$.
:::

::: proof
Per $x \leq k$, tutte le $x$ unità costano $a$ ciascuna, quindi $y = ax$. Per $x \geq k$, le prime $k$ unità costano $ak$, e le altre $x - k$ unità costano $b$ ciascuna. Quindi $y = ak + b(x - k) = bx - bk + ak = bx - (b - a)k$. In $x = k$ si ottiene $bk - bk + ak = ak$, lo stesso valore $ak$ della prima regola.
:::

Quindi la bolletta non ha salti in $k$. Ogni tratto è un modello lineare, con i propri valori in ingresso. Per usare il modello, stabilisci prima quale tratto vale.

::: example ex:mdl-bill (Una bolletta di 290)
Una famiglia paga 290 di elettricità in un mese. Quanti kilowattora ha consumato?

Passo 1. Stabilisci il tratto. Il primo tratto dà al massimo $2 \times 100 = 200$. La bolletta di 290 supera 200, quindi la famiglia ha consumato più di 100 kilowattora, e vale il secondo tratto.

Passo 2. Risolvi $3x - 100 = 290$. Si ottiene $3x = 390$ e $x = 130$.

Passo 3. Verifica: i primi 100 costano 200, e gli altri 30 costano 90. Il totale è 290. La famiglia ha consumato 130 kilowattora.
:::

::: example ex:mdl-one-line (Un controesempio: una sola retta per la bolletta)
Mai ha due bollette, 100 per 50 kilowattora e 380 per 160 kilowattora, e traccia la retta per $(50, 100)$ e $(160, 380)$. La sua pendenza è $\frac{280}{110} = \frac{28}{11}$, che non è uno dei prezzi della società. A 100 kilowattora la sua retta dà circa 227, ma la bolletta è 200. Il prezzo unitario cambia a 100, quindi nessuna retta da sola descrive la bolletta. Lo dice anche il criterio degli incrementi del Capitolo 1: da 0 a 100 la bolletta cresce di 200, ma da 100 a 200 cresce di 300.
:::

## I limiti di un modello

Un modello è una funzione insieme a una situazione. Prima di usarlo, facciamoci tre domande.

- Quali valori in ingresso hanno senso? Il numero di manifesti è un numero intero, e il serbatoio contiene acqua solo per i primi 24 minuti.
- Il tasso è lo stesso per tutti questi valori in ingresso? Se cambia, come per l'elettricità, servono modelli a tratti.
- L'unità di misura del valore in ingresso è quella del tasso? Un tasso orario richiede il tempo in ore.

L'ultima domanda riguarda l'errore più comune.

::: pitfall pit:mdl-units (Minuti al posto delle ore)
Un noleggio di biciclette chiede 5 alla partenza e 12 per ogni ora: $y = 12x + 5$ con $x$ in ore. Bao noleggia una bicicletta per 45 minuti e calcola $12 \times 45 + 5 = 545$. Ma 45 minuti sono $\frac{3}{4}$ di un'ora, quindi il costo è $12 \times \frac{3}{4} + 5 = 14$. Prima converti il valore in ingresso nell'unità del tasso. Per $t$ minuti il modello è $y = 12 \times \frac{t}{60} + 5 = \frac{t}{5} + 5$.
:::

::: check chk:mdl-pieces
1. Con la tariffa elettrica di questa sezione, trova la bolletta per 80 kilowattora e per 120 kilowattora.
2. Una famiglia paga 350 di elettricità. Quanti kilowattora ha consumato?
3. Una società idrica chiede 6 per ciascuno dei primi 10 metri cubi di un mese e 9 per ogni metro cubo oltre 10. Scrivi la bolletta per $x \geq 10$ con la @prop:mdl-pieces, e verifica che entrambe le regole coincidano in 10.
4. Un modello per il costo di una gita in barca è $y = 20x + 10$, con $x$ in ore. Quanto costa una gita di 30 minuti?
:::
