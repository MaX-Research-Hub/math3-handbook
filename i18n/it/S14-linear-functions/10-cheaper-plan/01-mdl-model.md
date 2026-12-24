---
title: Modelli lineari
source: content/S14-linear-functions/10-cheaper-plan/01-mdl-model.md
source_hash: "5dc9f3f5"
translator: agent
reviewed_by: ""
---

Un serbatoio d'acqua contiene 600 litri. Un rubinetto sul fondo lo svuota di 25 litri al minuto. Quanta acqua c'è nel serbatoio dopo $t$ minuti? L'acqua parte da 600 e diminuisce di 25 ogni minuto, quindi dopo $t$ minuti si ha $V = 600 - 25t$. Questa è una [[linear-function|funzione lineare]] di $t$, con pendenza $-25$ e valore iniziale 600.

Per descrivere il serbatoio la formula non basta. Il serbatoio è vuoto quando $600 - 25t = 0$, cioè a $t = 24$. Dopo, la formula dà volumi negativi, ma il serbatoio resta vuoto. Quindi la regola vale solo per i tempi da 0 a 24 minuti. La @fig:mdl-tank mostra la regola come un pezzo di retta.

::: figure fig:mdl-tank {fig=s14-mdl-tank width=0.6}
L'acqua nel serbatoio, $V = 600 - 25t$, per $t$ da 0 a 24 minuti. Il modello è il pezzo di retta che va da $(0, 600)$ a $(24, 0)$. La parte tratteggiata della retta, con volumi negativi, non fa parte della situazione.
:::

## Un modello con una retta

In S11 un [[model|modello]] ha trasformato un problema a parole in un'equazione. Qui una situazione diventa una funzione.

::: definition def:mdl-linear (Modello lineare) {lean="none: the school name for a linear function x to m times x plus b together with the meaning of x and y in a story and the inputs that make sense"}
Un **modello lineare** di una situazione è una funzione lineare $y = mx + b$ per due quantità della situazione, insieme a tre informazioni. La prima è il significato di $x$ e $y$, con le loro unità di misura. La seconda è il significato del tasso $m$ e del valore iniziale $b$. La terza è l'insieme dei valori in ingresso $x$ per cui la funzione descrive la situazione.
:::

Un modello lineare si adatta a una situazione in cui una quantità varia con [[rate|tasso]] costante. Il tasso $m$ è la variazione di $y$ per ogni unità di $x$, come nel Capitolo 2. Il valore iniziale $b$ è il valore di $y$ a $x = 0$, l'[[y-intercept|intercetta verticale]] del Capitolo 3.

::: example ex:mdl-tank (Il serbatoio)
Il modello del serbatoio è $V = -25t + 600$. Qui $t$ è il tempo in minuti e $V$ è il volume d'acqua in litri. Il tasso $-25$ dice che il serbatoio perde 25 litri ogni minuto. Il valore iniziale 600 è il volume all'inizio. Il modello vale per $0 \leq t \leq 24$.
:::

::: example ex:mdl-parking (Un controesempio: il parcheggio a ore)
Un parcheggio fa pagare 3 per ogni ora o frazione di ora. Parcheggiare per 20 minuti costa 3, e parcheggiare per 1 ora e 20 minuti costa 6. Il costo fa un salto a ogni ora intera e tra un salto e l'altro resta costante, quindi il suo grafico è a gradini, non una retta. Nessun modello lineare si adatta a questa situazione. Un modello lineare con tasso 3 per ogni ora darebbe 4 per 1 ora e 20 minuti, ma il parcheggio fa pagare 6.
:::

## Somme e differenze di modelli

Molti costi sono formati da parti. Una famiglia paga la palestra e la piscina, e il totale è la somma dei due costi. La proposizione seguente dice che la somma è di nuovo un modello lineare.

::: proposition prop:mdl-sum (Somme e differenze di modelli lineari)
Per tutti i numeri $x$,
$$(m_1 x + b_1) + (m_2 x + b_2) = (m_1 + m_2)x + (b_1 + b_2)$$
e
$$(m_1 x + b_1) - (m_2 x + b_2) = (m_1 - m_2)x + (b_1 - b_2).$$
Quindi la somma e la differenza di due modelli lineari nello stesso valore in ingresso sono modelli lineari. I tassi si sommano o si sottraggono, e così i valori iniziali.
:::

::: proof
Togli le parentesi e raccogli i termini in $x$ e i numeri, come in S11: $m_1 x + m_2 x = (m_1 + m_2)x$, e resta $b_1 + b_2$. Per la differenza, il segno meno cambia i segni di $m_2 x$ e $b_2$, quindi si ottiene $m_1 x - m_2 x = (m_1 - m_2)x$ e $b_1 - b_2$.
:::

Per esempio, una palestra costa 40 per l'iscrizione e 15 al mese, e una piscina costa 20 per l'iscrizione e 10 al mese. Dopo $x$ mesi la famiglia ha pagato $(15x + 40) + (10x + 20) = 25x + 60$. In tutto paga 25 al mese, più 60 all'inizio.

## Un modello da due dati

Spesso un problema non dà il tasso. Dà due informazioni, cioè due punti della retta. Allora troviamo il modello con il metodo del Capitolo 4.

::: example ex:mdl-print (Manifesti)
Un negozio stampa manifesti. Un ordine di 20 manifesti costa 110, e un ordine di 50 manifesti costa 230. Il negozio chiede una quota fissa per ogni ordine e un prezzo per ogni manifesto. Scrivi un modello lineare per il costo.

Passo 1. Dai un nome alle quantità. Sia $x$ il numero di manifesti e $y$ il costo dell'ordine. I dati sono i punti $(20, 110)$ e $(50, 230)$.

Passo 2. Trova il tasso. La pendenza è $\frac{230 - 110}{50 - 20} = \frac{120}{30} = 4$. Quindi ogni manifesto costa 4.

Passo 3. Trova il valore iniziale. Da $110 = 4 \times 20 + b$ si ha $b = 30$. La quota fissa per un ordine è 30.

Passo 4. Scrivi il modello e i suoi valori in ingresso. Il modello è $y = 4x + 30$, per $x$ intero con $x \geq 1$. Verifica: $4 \times 50 + 30 = 230$.
:::

::: pitfall pit:mdl-swap (Tasso e valore iniziale scambiati)
Un taxi fa pagare 4 alla partenza e 3 per ogni chilometro. Nam scrive $y = 4x + 3$. Allora una corsa di 10 km costerebbe 43 secondo il suo modello, ma il taxi fa pagare $4 + 3 \times 10 = 34$. Il numero che moltiplica $x$ è il tasso, l'importo per ogni chilometro. Il modello giusto è $y = 3x + 4$. Metti alla prova un modello con un valore in ingresso che puoi calcolare a mano.
:::

::: check chk:mdl-model
1. Un noleggio di biciclette fa pagare 8 alla partenza e 3 per ogni ora. Scrivi un modello lineare per il costo e di' che cosa significano la pendenza e il valore iniziale. Quanto costano 5 ore?
2. Una piscina contiene 1200 litri d'acqua e una pompa ne aggiunge 150 ogni minuto. La piscina è piena a 3000 litri. Scrivi un modello per l'acqua nella piscina e indica i tempi per cui vale.
3. Una rivista costa 50 per 3 mesi e 100 per 8 mesi, con una quota fissa e un prezzo per ogni mese. Trova un modello lineare per il costo.
4. Un taxi fa pagare 5 per ogni chilometro o frazione di chilometro. Esiste un modello lineare per il costo? Spiega.
:::
