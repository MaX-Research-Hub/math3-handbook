---
title: Controlla con la moltiplicazione
source: content/S4-big-numbers/06-long-division/04-ldiv-check.md
source_hash: "bdc97cfa"
translator: agent
reviewed_by: ""
---

La divisione e la moltiplicazione si annullano a vicenda. In S3 hai verificato $12 \div 3 = 4$ con $4 \times 3 = 12$. Lo stesso controllo funziona per la divisione in colonna, e usa la moltiplicazione in colonna del Capitolo 5.

## Quoziente per divisore, più il resto

Lan ha trovato $757 \div 4 = 189 \text{ r } 1$. Ora controlla. Quattro vassoi contengono 189 ciascuno, e 1 resta sul tavolo, come nella @fig:s4-ldiv-check-bar. Quindi 757, in tutto, deve essere $4 \times 189$ più 1.

::: figure fig:s4-ldiv-check-bar {fig=s4-ldiv-check-bar width=1}
757 è formato da 4 parti uguali di 189 e un resto di 1. Le parti non sono disegnate in scala.
:::

Lan moltiplica: $189 \times 4 = 756$. Poi aggiunge il resto: $756 + 1 = 757$. Questo è il dividendo, quindi la divisione è giusta.

::: proposition prop:ldiv-check (Controlla con la moltiplicazione)
In una divisione con resto, il quoziente per il divisore, più il resto, dà il dividendo. Il resto è più piccolo del divisore. Quando sono vere tutte e due le cose, la divisione è giusta.
:::

::: proof (Perché funziona)
Distribuisci il dividendo tra tanti vassoi quanti indica il divisore, e tieni il resto sul tavolo, come nella @fig:s4-ldiv-check-bar. Ogni vassoio contiene il quoziente, quindi i vassoi contengono il quoziente per il divisore. Il tavolo contiene il resto. Tutto insieme è il dividendo intero. Se il resto fosse grande quanto il divisore, ogni vassoio potrebbe riceverne uno in più, quindi il resto è più piccolo.
:::

::: example ex:ldiv-check-935 (Una verifica che funziona)
Ben trova $935 \div 4 = 233 \text{ r } 3$. Verifica: $233 \times 4 = 932$, e $932 + 3 = 935$. Il resto 3 è più piccolo di 4. Quindi Ben ha ragione.
:::

::: example ex:ldiv-check-wrong (Una verifica che trova un errore)
Kim trova $1236 \div 4 = 39$. Verifica: $39 \times 4 = 156$, e 156 non è 1236. Quindi il quoziente è sbagliato. Kim rifà la divisione e trova lo 0 che mancava: $1236 \div 4 = 309$. Verifica: $309 \times 4 = 1236$.
:::

## Le due parti del controllo

::: pitfall pit:ldiv-big-remainder (Un resto troppo grande)
Lan trova $757 \div 4 = 188 \text{ r } 5$. Verifica: $188 \times 4 = 752$, e $752 + 5 = 757$. La somma è giusta. Ma il resto 5 è più grande del divisore 4, quindi ogni vassoio può riceverne uno in più. La risposta giusta è $189 \text{ r } 1$. Controlla sempre tutte e due le parti.
:::

Il controllo ti aiuta anche prima di cominciare, perché il quoziente per il divisore è vicino al dividendo. Quindi $816 \div 8$ è un po' più di 100, perché $100 \times 8 = 800$. Una risposta di 12 è troppo piccola.

::: check chk:ldiv-check
1. Verifica $695 \div 4 = 173 \text{ r } 3$ con la moltiplicazione.
2. Ben dice $852 \div 6 = 141 \text{ r } 6$. Il suo conto torna? La sua risposta è giusta?
3. Un numero diviso per 7 dà 48 con resto 5. Qual è il numero?
:::
