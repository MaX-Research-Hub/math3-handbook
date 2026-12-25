---
title: La costante di proporzionalità
source: content/S9-ratio-and-rate/09-proportional/02-constant-of-proportionality.md
source_hash: "64f0a400"
translator: agent
reviewed_by: ""
---

In una proporzionalità diretta, il valore $y \div x$ è lo stesso per ogni coppia. Per le mele è 4, e per la limonata di Mai è 2.5. Questo numero dice tutto sulla relazione.

## Il numero $k$

::: definition def:prp-constant (Costante di proporzionalità) {lean="none: school name for the factor k in y = k x; the proposition below gives the content"}
Sia $y$ proporzionale a $x$. La **costante di proporzionalità** è il valore $y \div x$ nelle coppie con $x$ diverso da 0. È lo stesso numero per tutte queste coppie, e si indica con $k$.
:::

La costante è la quantità di $y$ per 1 unità di $x$. Quindi è il valore unitario del Capitolo 3 (@def:urt-unit-rate) e il valore del rapporto $y : x$ (@def:eqr-value). Per le mele, $k = 4$: il prezzo per 1 kg. Per un rubinetto che riempie un serbatoio a ritmo costante, $k$ è il numero di litri al minuto.

::: proposition prop:prp-equation (L'equazione $y = k \times x$)
Sia $k$ un numero. Allora $y$ è proporzionale a $x$ con costante $k$ se e solo se per ogni coppia di valori corrispondenti vale
$$y = k \times x.$$
:::

::: proof
Sia $y$ proporzionale a $x$ con costante $k$. Per una coppia con $x$ diverso da 0, $y \div x = k$. Moltiplichiamo entrambi i membri per $x$: $y = k \times x$. Per una coppia con $x = 0$, il rapporto $y : 0$ è equivalente agli altri rapporti solo quando $y = 0$, e allora vale anche $y = k \times 0$.

Ora supponiamo che per ogni coppia valga $y = k \times x$. Per una coppia con $x$ diverso da 0, dividiamo entrambi i membri per $x$: $y \div x = k$. Quindi tutte le coppie hanno lo stesso valore $k$, e per la @prop:eqr-values i loro rapporti $y : x$ sono equivalenti.
:::

L'equazione è un modo breve di scrivere tutta la tabella. Per le mele, «prezzo $= 4 \times$ massa» dà il prezzo per qualsiasi massa: 7 kg costano $4 \times 7 = 28$, e 2.5 kg costano $4 \times 2.5 = 10$.

La @fig:prp-k mostra la costante su una doppia retta dei numeri. Ogni numero sulla retta inferiore è $k$ volte il numero che gli sta sopra.

::: figure fig:prp-k {fig=s9-prp-k width=1}
Un rubinetto riempie un serbatoio con 3 L di acqua ogni minuto. Sulla doppia retta dei numeri, ogni numero di litri è 3 volte il numero di minuti che gli sta sopra. Le frecce verso il basso sono $\times 3$ e le frecce verso l'alto sono $\div 3$.
:::

::: example ex:prp-tap (Acqua da un rubinetto)
Da un rubinetto escono 3 L di acqua ogni minuto. Scrivi l'equazione e trova quanta acqua esce in 12 minuti. Quanto tempo serve per averne 45 L?

L'acqua $w$ in litri è proporzionale al tempo $t$ in minuti, con $k = 3$. Quindi $w = 3 \times t$. In 12 minuti, $w = 3 \times 12 = 36$ L. Per 45 L, $45 = 3 \times t$, quindi $t = 45 \div 3 = 15$ minuti.
:::

::: example ex:prp-from-one-pair (La costante da una coppia)
$y$ è proporzionale a $x$, e $y = 14$ quando $x = 4$. Trova $k$, e trova $y$ quando $x = 10$.

$k = 14 \div 4 = 3.5$. Quindi $y = 3.5 \times x$, e per $x = 10$, $y = 35$.
:::

Una coppia basta per trovare $k$, se sai che la relazione è una proporzionalità diretta. Ma una sola coppia non può dirti che la relazione è una proporzionalità diretta. Per questo serve il contesto del problema, oppure altre coppie.

## Scambiare le due grandezze

Se il prezzo è 4 volte la massa, allora la massa è il prezzo diviso per 4. Quindi anche la massa è proporzionale al prezzo.

::: proposition prop:prp-swap (Scambiare le due grandezze)
Sia $y$ proporzionale a $x$ con costante $k$, e $k$ diverso da 0. Allora $x$ è proporzionale a $y$ con costante $\tfrac{1}{k}$.
:::

::: proof
Per ogni coppia, $y = k \times x$. Dividiamo entrambi i membri per $k$: $x = \tfrac{1}{k} \times y$. Per la @prop:prp-equation, $x$ è proporzionale a $y$ con costante $\tfrac{1}{k}$.
:::

Per le mele, la massa è $\tfrac{1}{4} \times$ prezzo $= 0.25 \times$ prezzo. Per ogni unità di denaro hai 0.25 kg.

::: pitfall pit:prp-which-k (Quale grandezza è $x$?)
In una ricetta servono 200 g di farina per 4 tortine. Leo scrive $k = 4 \div 200 = 0.02$, e Mai scrive $k = 200 \div 4 = 50$. Entrambi hanno ragione, ma rispondono a domande diverse. Il $k$ di Mai è la farina per 1 tortina, 50 g: farina $= 50 \times$ tortine. Il $k$ di Leo è il numero di tortine per 1 g di farina: tortine $= 0.02 \times$ farina. Prima di trovare $k$, stabilisci quale grandezza è $y$ e quale è $x$.
:::

::: check chk:prp-constant
1. $y$ è proporzionale a $x$, e $y = 21$ quando $x = 6$. Trova $k$, scrivi l'equazione, e trova $y$ quando $x = 10$.
2. Una stampante stampa 24 pagine in 3 minuti, a ritmo costante. Scrivi l'equazione per le pagine $p$ in $t$ minuti. Quanto tempo serve per stampare 120 pagine?
3. Il prezzo della corda è proporzionale alla sua lunghezza, con $k = 6$ al metro. Scrivi la lunghezza come multiplo del prezzo.
:::
