---
title: Predittori categorici e interazioni
source: content/C5-data-analysis/02-linear-models/04-linm-categorical.md
source_hash: "d1984f15"
translator: agent
reviewed_by: ""
---

L'origine di un'automobile è un codice: 1 per 245 auto, 2 per 68 auto e 3 per 79 auto. Il file non riporta i nomi dei codici, ma li riportano i nomi delle auto: il codice 1 comprende le Chevrolet e le Ford, il codice 2 le Volkswagen e le Peugeot, il codice 3 le Toyota e le Datsun. Quindi i codici sono Stati Uniti, Europa e Giappone. In media le auto giapponesi percorrono 30.45 miglia per gallone, le europee 27.60 e le americane 20.03. Ma le auto americane sono anche più pesanti, con un peso medio di 3372 libbre contro 2433 e 2221. Quanto della differenza è dovuto al peso?

## Indicatrici

Un codice non è un numero da inserire in una colonna. P2 ha inserito un predittore categorico con [[indicator-regressor|indicatrici]] (@ex:ols-indicator). Il Capitolo 1 ha mostrato che con un'intercetta, un insieme completo di $G$ indicatrici ne ha una di troppo (@prop:dmx-one-hot-rank, @pit:ols-dummy-trap). Quindi siano $d_{\mathrm E}$ e $d_{\mathrm J}$ le indicatrici di Europa e Giappone, e sia gli Stati Uniti il livello di riferimento. Con il peso $x$ in migliaia di libbre, il modello additivo adatta
$$ \hat y = 43.732 + 0.971\, d_{\mathrm E} + 2.327\, d_{\mathrm J} - 7.027\, x , \qquad \mathrm{RSS} = 7097.1 . $$ {#eq:linm-additive}
A parità di peso, un'auto europea percorre 0.97 miglia per gallone in più di un'auto americana e un'auto giapponese 2.33 in più. La maggior parte della differenza di 10.4 miglia per gallone tra Giappone e Stati Uniti è dovuta al peso.

## Prodotti di colonne

Il modello @eq:linm-additive adatta rette parallele. Per lasciare che le pendenze differiscano, aggiungi le colonne $x d_{\mathrm E}$ e $x d_{\mathrm J}$. Un **termine di interazione** è una colonna che è il prodotto di due colonne del disegno. Permette all'effetto di un predittore di dipendere dall'altro. P2 ne ha usato uno per due rette (@ex:ols-interaction), e l'[[interaction-effect|interazione]] tra due fattori è la stessa idea (@def:anova-interaction). Il modello completo ha sei colonne, $\mathbf{1}, d_{\mathrm E}, d_{\mathrm J}, x, x d_{\mathrm E}, x d_{\mathrm J}$, e adatta le rette della @fig:linm-interaction:
$$ \hat y = 43.148 + 1.125\, d_{\mathrm E} + 11.112\, d_{\mathrm J} - 6.854\, x + 0.004\, x d_{\mathrm E} - 3.865\, x d_{\mathrm J} , \qquad \mathrm{RSS} = 6982.8 . $$ {#eq:linm-full}

| regione | auto | retta | peso nei dati |
| --- | --- | --- | --- |
| Stati Uniti | 245 | $43.148 - 6.854\, x$ | da 1800 a 5140 libbre |
| Europa | 68 | $44.273 - 6.850\, x$ | da 1825 a 3820 libbre |
| Giappone | 79 | $54.260 - 10.719\, x$ | da 1613 a 2930 libbre |

::: figure fig:linm-interaction {fig=c5-linm-interaction width=0.85}
La percorrenza in funzione del peso, con le auto di ciascuna regione nel proprio colore (le auto europee sono vuote) e la retta di ciascuna regione sul proprio intervallo di pesi. Le rette americana ed europea hanno quasi la stessa pendenza, $-6.85$ miglia al gallone per 1000 libbre, e la retta europea si trova circa 1.1 più in alto. La retta giapponese è più ripida, con pendenza $-10.7$, ed è la più alta all'estremità dei pesi leggeri.
:::

La pendenza più ripida del Giappone è reale? Il modello additivo è il modello completo con i due coefficienti dei prodotti posti a 0, un'ipotesi lineare di P2 (@def:nlm-linear-hypothesis). Il test F (@thm:nlm-f-test) dà
$$ F = \frac{(7097.1 - 6982.8)/2}{6982.8/386} = 3.16 $$
con $(2, 386)$ gradi di libertà e valore p 0.044. L'evidenza a favore di pendenze diverse è modesta e si basa sulle auto giapponesi leggere.

## La gerarchia di un modello

::: proposition prop:linm-interaction (Interazioni con un predittore categorico) {lean="none: Mathlib has orthogonal projections, but not design matrices built from indicators and interactions, nor the least squares fit of a line to each level"}
Sia un predittore categorico con $G$ livelli e indicatrici $d_1, \ldots, d_G$, e sia il predittore $x$ che assume almeno due valori in ogni livello.

1. Il disegno $[\mathbf{1} \ d_2 \cdots d_G \ x \ x d_2 \cdots x d_G]$ ha lo stesso spazio delle colonne di $[d_1 \cdots d_G \ x d_1 \cdots x d_G]$. Il suo adattamento ai minimi quadrati è la retta dei minimi quadrati di ogni livello adattata solo ai dati di quel livello.
2. Il disegno $[\mathbf{1} \ x \ x d_2 \cdots x d_G]$, senza le indicatrici, adatta $G$ rette che assumono lo stesso valore in $x = 0$. Se si trasla $x$ in $x - c$, le rette dell'adattamento assumono lo stesso valore in $x = c$.
:::

::: proof
1. Poiché $\mathbf{1} = \sum_g d_g$ e $x = \sum_g x d_g$, e $d_1 = \mathbf{1} - \sum_{g \ge 2} d_g$ e $x d_1 = x - \sum_{g \ge 2} x d_g$, ogni disegno ha le proprie colonne nello spazio delle colonne dell'altro. Nel secondo disegno, $d_g$ e $x d_g$ sono 0 fuori dalle righe del livello $g$. Quindi la somma dei quadrati si scompone in una retta dei minimi quadrati per ogni livello, unica poiché $x$ assume due valori in ogni livello.
2. Una funzione nello spazio generato è $\beta_0 + \beta_1 x + \sum_{g \ge 2} \gamma_g x d_g$, che nel livello $g$ è $\beta_0 + (\beta_1 + \gamma_g) x$, con $\gamma_1 = 0$. Tutte queste rette hanno valore $\beta_0$ in $x = 0$, e con $x - c$ al posto di $x$ si incontrano in $x = c$.
:::

La parte 2 è un avvertimento. Senza le variabili indicatrici, le rette si incontrano nell'origine di $x$, che un peso non possiede in nessun modo naturale. Per le automobili questo modello dà $\mathrm{RSS} = 7157.6$, mentre con il peso misurato a partire da 3000 libbre dà 7019.6. Con le variabili indicatrici, $x d_g - c\, d_g$ resta nello spazio delle colonne e l'adattamento non cambia.

Quindi un modello con un'interazione mantiene gli effetti principali, le colonne il cui prodotto utilizza. Questa regola è la gerarchia di un modello. I coefficienti delle indicatrici nell'@eq:linm-full sono differenze in $x = 0$, un'auto di peso nullo. Centrare $x$ le trasforma in differenze al peso medio. Per due predittori numerici vale la stessa regola, e centrare entrambi prima del prodotto mantiene piccolo il numero di condizionamento.

::: check chk:linm-categorical
1. Quante colonne ha il modello completo della percorrenza rispetto al peso e alle tre regioni, e perché non sette?
2. Nel modello additivo @eq:linm-additive, cosa confronta il coefficiente 2.327?
3. Perché la traslazione di $x$ cambia l'adattamento nella parte 2 della @prop:linm-interaction ma non nella parte 1?
:::
