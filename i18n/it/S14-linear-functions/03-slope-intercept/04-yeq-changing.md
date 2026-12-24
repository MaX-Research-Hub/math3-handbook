---
title: Cambiare m, cambiare b
source: content/S14-linear-functions/03-slope-intercept/04-yeq-changing.md
source_hash: "a49b8990"
translator: agent
reviewed_by: ""
---

Tre società di taxi operano in una città. La società A chiede 3 all'inizio e 2 per ogni chilometro: $y = 2x + 3$. La società B chiede 5 all'inizio e ancora 2 per ogni chilometro: $y = 2x + 5$. La società C chiede 3 all'inizio e 3 per ogni chilometro: $y = 3x + 3$. In che modo differiscono i loro grafici? Ogni coppia di società differisce per un solo numero. In questa sezione cambiamo un numero alla volta in $y = mx + b$ e osserviamo la retta.

## Lo stesso b, un m diverso

Tutte le rette $y = mx + 2$ passano per il punto $(0, 2)$, qualunque sia la pendenza $m$. La @fig:yeq-same-b mostra quattro di queste rette.

::: figure fig:yeq-same-b {fig=s14-yeq-same-b width=0.55}
Le rette $y = 2x + 2$, $y = \tfrac{1}{2}x + 2$, $y = 2$ e $y = -x + 2$. Tutte passano per $(0, 2)$. Con una pendenza maggiore la retta ruota verso la verticale.
:::

Quando la pendenza cresce, la retta ruota attorno al punto $(0, b)$. A destra dell'asse verticale sale, a sinistra scende. Le società A e C hanno la stessa tariffa iniziale, quindi le loro rette si incontrano in $(0, 3)$. Per ogni corsa più lunga di 0 km la società C costa di più, perché la sua retta è più ripida: per una corsa di $x$ km la differenza tra le tariffe è $(3x + 3) - (2x + 3) = x$.

## Lo stesso m, un b diverso

Le rette $y = \tfrac{1}{2}x + b$ hanno tutte pendenza $\tfrac{1}{2}$. La @fig:yeq-same-m mostra quattro di queste rette, con $b = -3$, $-1$, 1 e 3.

::: figure fig:yeq-same-m {fig=s14-yeq-same-m width=0.55}
Le rette $y = \tfrac{1}{2}x - 3$, $y = \tfrac{1}{2}x - 1$, $y = \tfrac{1}{2}x + 1$ e $y = \tfrac{1}{2}x + 3$. Hanno la stessa pendenza. Ognuna è la retta $y = \tfrac{1}{2}x$ traslata verso l'alto o verso il basso. Non si incontrano mai.
:::

::: proposition prop:yeq-shift (Cambiare b trasla la retta verso l'alto o verso il basso)
Sia $k$ un numero. Il grafico di $y = mx + b + k$ è il grafico di $y = mx + b$ traslato di $k$ unità verso l'alto. Quando $k$ è negativo, la traslazione è di $|k|$ unità verso il basso.
:::

::: proof
Per ogni valore in ingresso $x$, la prima retta ha il punto $(x, mx + b)$ e la seconda retta ha il punto $(x, mx + b + k)$. Il secondo punto è il primo punto traslato di $k$ unità verso l'alto. Quindi traslando ogni punto della prima retta di $k$ unità verso l'alto si ottiene ogni punto della seconda retta.
:::

::: proposition prop:yeq-never-meet (Stessa pendenza, intercette diverse)
Sia $b \neq c$. Le rette $y = mx + b$ e $y = mx + c$ non hanno alcun punto in comune.
:::

::: proof
Supponi che un punto $(x, y)$ appartenga a entrambe le rette. Allora $y = mx + b$ e $y = mx + c$, quindi $mx + b = mx + c$. Sottrai $mx$ da entrambi i membri: $b = c$. Questo è falso. Quindi nessun punto appartiene a entrambe le rette.
:::

Le rette delle società A e B hanno la stessa pendenza 2 e intercette 3 e 5. Per la @prop:yeq-shift la retta di B è la retta di A traslata di 2 unità verso l'alto: la società B costa 2 in più per ogni corsa. Per la @prop:yeq-never-meet le due rette non si incontrano mai, quindi le due società non costano mai uguale. Nel Capitolo 5 chiamiamo queste rette parallele e dimostriamo il viceversa: due rette che non si incontrano mai hanno la stessa pendenza.

::: example ex:yeq-moves (Traslare una retta)
1. La retta $y = 3x - 2$ traslata di 5 unità verso l'alto è $y = 3x - 2 + 5$, cioè $y = 3x + 3$.
2. La retta $y = 3x - 2$ traslata di 2 unità verso il basso è $y = 3x - 4$.
3. La retta con la pendenza di $y = -4x + 1$ e intercetta 6 è $y = -4x + 6$. È la prima retta traslata di 5 unità verso l'alto.
4. Le rette $y = 2x + 1$ e $y = 1 + 2x$ sono la stessa retta. Le due equazioni differiscono solo per l'ordine dei termini, quindi hanno lo stesso $m$ e lo stesso $b$.
:::

## Che cosa significano m e b in una situazione

Quando una retta descrive una situazione, ogni numero ha un significato suo. L'intercetta $b$ è il valore iniziale: il valore in uscita quando il valore in ingresso è 0. La pendenza $m$ è il tasso: la variazione del valore in uscita per ogni unità di valore in ingresso.

::: example ex:yeq-gym (Due abbonamenti in palestra)
La palestra P fa pagare 40 per l'iscrizione e 15 per ogni mese. La palestra Q non fa pagare l'iscrizione e chiede 20 per ogni mese. Scrivi il costo di $x$ mesi per ciascuna palestra e di' cosa significano la pendenza e l'intercetta.

Passo 1. Palestra P: $y = 15x + 40$. La pendenza 15 è il prezzo di un mese. L'intercetta 40 è la quota di iscrizione.

Passo 2. Palestra Q: $y = 20x$. La pendenza 20 è il prezzo di un mese. L'intercetta 0 significa che non c'è quota di iscrizione.

Passo 3. La retta di Q è più ripida, e la retta di P parte più in alto. Quindi Q conviene all'inizio, e P conviene per un periodo lungo.

Passo 4. Trova quando i due costi sono uguali: $15x + 40 = 20x$ dà $40 = 5x$, quindi $x = 8$. Entrambi gli abbonamenti costano 160 per 8 mesi.
:::

Il Capitolo 10 confronta in dettaglio abbonamenti di questo tipo, e i Capitoli da 6 a 8 risolvono due equazioni insieme.

::: pitfall pit:yeq-b-steep (Un b più grande non rende la retta più ripida)
Mai dice che $y = 2x + 9$ è più ripida di $y = 2x + 1$, perché la sua retta è più in alto. Ma la ripidità è la pendenza, ed entrambe le pendenze sono 2. La seconda retta è la prima traslata di 8 unità verso il basso, come nella @fig:yeq-same-m. Il numero $b$ trasla la retta verso l'alto e verso il basso, e solo $m$ ne cambia la ripidità.
:::

::: check chk:yeq-changing
1. Quali di queste rette passano per lo stesso punto dell'asse verticale: $y = 4x - 1$, $y = -1 + x$, $y = x + 1$, $y = -1$?
2. Scrivi l'equazione della retta $y = -2x + 7$ traslata di 3 unità verso il basso.
3. Le rette $y = 5x - 3$ e $y = 5x + 2$ si incontrano? Spiega.
4. Un idraulico chiede 30 per la trasferta e 25 per ogni ora. Scrivi la regola e di' cosa significano la pendenza e l'intercetta.
:::
