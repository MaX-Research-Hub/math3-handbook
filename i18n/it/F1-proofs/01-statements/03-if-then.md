---
title: Se... allora, e se e solo se
source: content/F1-proofs/01-statements/03-if-then.md
source_hash: "3e1bf0d7"
translator: agent
reviewed_by: ""
---

Un amico ti fa una promessa: «Se piove domani, prendo l'ombrello». Arriva domani, e succede una di quattro cose, come nella @fig:stmt-promise-cases. Piove e il tuo amico prende l'ombrello. Piove e il tuo amico lascia l'ombrello a casa. Non piove e il tuo amico prende comunque l'ombrello. Non piove e l'ombrello resta a casa. In quali casi il tuo amico ha infranto la promessa?

::: figure fig:stmt-promise-cases {fig=f1-promise-cases width=1}
I quattro casi della promessa «se piove, prendo l'ombrello». Solo il caso (b), pioggia e nessun ombrello, infrange la promessa. Nei casi (c) e (d) non piove, e la promessa non dice nulla sulle giornate di sole, quindi viene mantenuta.
:::

Solo nel secondo caso. Nel primo caso la promessa è stata mantenuta. Negli ultimi due casi non ha piovuto, e la promessa non faceva alcuna affermazione sulle giornate di sole: il tuo amico può prendere l'ombrello oppure no. Una promessa che non è stata infranta conta come mantenuta. La matematica fa la stessa scelta per la parola «se».

::: definition def:implication (Implicazione)
Siano $p$ e $q$ enunciati. L'**implicazione** $p \Rightarrow q$, che si legge «se $p$, allora $q$» oppure «$p$ implica $q$», è l'enunciato che è falso quando $p$ è vero e $q$ è falso, e vero negli altri tre casi. In $p \Rightarrow q$ l'enunciato $p$ è l'ipotesi e $q$ è la tesi.
:::

::: lean def:implication
:::

| $p$ | $q$ | $p \Rightarrow q$ |
| --- | --- | --- |
| V | V | V |
| V | F | F |
| F | V | V |
| F | F | V |

Le ultime due righe a prima vista sorprendono quasi tutti i lettori: quando l'ipotesi è falsa, l'implicazione è vera, qualunque sia la tesi. Ecco il motivo, preso dalla matematica. Vogliamo che l'enunciato «per ogni intero $n$, se $n > 2$, allora $n^2 > 4$» sia vero. Contiene un'implicazione per ogni intero $n$, e tutte devono essere vere.

1. Per $n = 3$ l'implicazione è «se $3 > 2$, allora $9 > 4$». Entrambe le parti sono vere: la prima riga.
2. Per $n = 1$ è «se $1 > 2$, allora $1 > 4$». Entrambe le parti sono false: l'ultima riga.
3. Per $n = -3$ è «se $-3 > 2$, allora $9 > 4$». L'ipotesi è falsa e la tesi è vera: la terza riga.

Se la terza o l'ultima riga dessero F, l'enunciato su tutti gli interi sarebbe falso, a causa di $n = -3$ o $n = 1$. Ma l'enunciato è corretto: per nessun intero maggiore di 2 il quadrato è 4 o meno. Quindi le righe con ipotesi falsa devono dare V. Un'implicazione afferma qualcosa solo nei casi in cui la sua ipotesi vale.

::: example ex:stmt-implications (Implicazioni e i loro valori di verità)
1. «Se $2 + 2 = 4$, allora 7 è primo» è vero: la prima riga.
2. «Se 7 è primo, allora $7$ è pari» è falso: la seconda riga.
3. «Se $2 + 2 = 5$, allora 7 è pari» è vero: l'ultima riga.
4. «Se $2 + 2 = 4$, allora la luna non ha aria» è vero, per la prima riga, benché le due parti non abbiano nulla a che fare l'una con l'altra.
:::

Il quarto esempio mostra che $p \Rightarrow q$ non afferma che $p$ causa $q$, né che $q$ segue da $p$ per un motivo. Afferma solo che il caso «$p$ vero e $q$ falso» non si verifica. In una dimostrazione diamo sempre un motivo per un'implicazione, ma la verità dell'implicazione non dipende dal motivo.

## Rappresentazioni grafiche dei connettivi

Un'immagine aiuta a ricordare le quattro tavole. Pensa a tutte le situazioni che potrebbero verificarsi, per esempio tutti i giorni di un anno, come i punti di un rettangolo. L'enunciato $p$ è vero in alcuni giorni, una regione $P$ del rettangolo, e $q$ è vero nei giorni di una regione $Q$. Allora ogni formula in $p$ e $q$ è vera in una certa regione, il suo insieme di verità, che la @fig:stmt-venn-connectives colora. La negazione è vera fuori da $P$. La congiunzione è vera dove $P$ e $Q$ si sovrappongono, e la disgiunzione dove almeno una delle due copre il punto. L'implicazione $p \Rightarrow q$ è falsa solo nella parte di $P$ esterna a $Q$, i giorni con la pioggia e senza ombrello, quindi è vera ovunque altrove.

::: figure fig:stmt-venn-connectives {fig=f1-venn-connectives width=1}
Gli insiemi di verità di quattro formule. In ogni pannello il rettangolo contiene tutte le situazioni, il disco sinistro $P$ le situazioni in cui $p$ è vero, e il disco destro $Q$ quelle in cui $q$ è vero. La regione colorata è quella in cui la formula è vera. (d) L'implicazione $p \Rightarrow q$ fallisce solo nella parte di $P$ esterna a $Q$.
:::

La rappresentazione di $p \Rightarrow q$ offre un secondo modo di vederla: l'implicazione è vera in tutte le situazioni esattamente quando $P$ è contenuta in $Q$. Il Capitolo 4 trasforma questa immagine nel linguaggio degli insiemi.

## Molti modi per dire «se»

La matematica esprime $p \Rightarrow q$ in molti modi. Le sei frasi qui sotto hanno tutte lo stesso significato.

1. Se $p$, allora $q$.
2. $q$ se $p$.
3. $p$ solo se $q$.
4. $p$ è sufficiente per $q$.
5. $q$ è necessario per $p$.
6. $q$ ogni volta che $p$.

La terza forma è quella che i lettori fraintendono più spesso. «Un numero è divisibile per 4 solo se è pari» significa: se un numero è divisibile per 4, allora è pari. Non afferma che ogni numero pari sia divisibile per 4. La parola «solo» sposta l'affermazione sull'altro lato: essere pari è necessario per essere divisibili per 4, poiché senza questa condizione la divisibilità non può verificarsi. «A meno che» è un'altra forma: «$p$ a meno che non valga $q$» significa $\neg q \Rightarrow p$. «Il programma si ferma a meno che l'ingresso non sia un numero» significa: se l'ingresso non è un numero, il programma si ferma.

## Il viceversa e il bicondizionale

Scambia le due parti di $p \Rightarrow q$ e ottieni $q \Rightarrow p$, il **viceversa** di $p \Rightarrow q$. Un'implicazione e il suo viceversa possono avere valori di verità diversi. Per un intero $n$, l'implicazione «se $n$ è divisibile per 4, allora $n$ è pari» è vera per ogni $n$. Il suo viceversa «se $n$ è pari, allora $n$ è divisibile per 4» è falso per $n = 6$. Quando sia un'implicazione sia il suo viceversa sono veri, li uniamo con un connettivo aggiuntivo.

::: definition def:stmt-biconditional (Bicondizionale)
Siano $p$ e $q$ enunciati. Il **bicondizionale** $p \Leftrightarrow q$, che si legge «$p$ se e solo se $q$», è l'enunciato che è vero quando $p$ e $q$ hanno lo stesso valore di verità, e falso quando hanno valori di verità diversi.
:::

| $p$ | $q$ | $p \Leftrightarrow q$ |
| --- | --- | --- |
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | V |

Il nome dice che cosa fa. «$p$ se $q$» è $q \Rightarrow p$, e «$p$ solo se $q$» è $p \Rightarrow q$. Quindi «$p$ se e solo se $q$» è le due implicazioni insieme, e la @sec:equivalence dimostra che la tavola qui sopra è la tavola di $(p \Rightarrow q) \wedge (q \Rightarrow p)$. I testi abbreviano «se e solo se» in «sse» e dicono «$p$ è necessario e sufficiente per $q$» per lo stesso enunciato. Una definizione spesso usa «se» quando intende «se e solo se». La frase «un intero è pari se è il doppio di un intero» definisce gli interi pari, quindi gli interi che non sono il doppio di un intero non sono pari.

::: example ex:stmt-iff (Bicondizionali)
1. «Un numero intero è divisibile per 10 se e solo se la sua ultima cifra è 0» è vero per ogni numero intero.
2. Per un numero reale $x$, l'enunciato «$x^2 = 1$ se e solo se $x = 1$» è falso per $x = -1$: il membro di sinistra è vero e quello destro è falso.
3. Per un intero $n$, «$n$ è pari se e solo se $n^2$ è pari» è vero per ogni $n$. Il Capitolo 3 lo dimostra.
:::

::: pitfall pit:stmt-converse
L'errore più comune nella lettura di un'implicazione è leggere il suo viceversa. «Se una funzione è derivabile, allora è continua» è un teorema di analisi; «se una funzione è continua, allora è derivabile» è falso. Prima di usare un'implicazione, individua l'ipotesi e la tesi, e verifica che ciò che sai sia l'ipotesi.
:::

::: pitfall pit:stmt-only-if
«$p$ solo se $q$» non è «$q \Rightarrow p$». Prova la forma su un caso che conosci: «superi l'esame solo se lo sostieni» è vero, ma «se sostieni l'esame, lo superi» non lo è.
:::

::: check chk:stmt-if-then
1. Trova i valori di verità di «se $3 < 2$, allora $3 = 5$» e di «$3 < 2$ se e solo se $3 = 5$».
2. Scrivi «un triangolo è equilatero solo se è isoscele» come «se ..., allora ...». Scrivi il suo viceversa. Quale dei due è vero?
3. Per quali valori di verità di $p$ e $q$ $p \Rightarrow q$ è vera e $q \Rightarrow p$ è falsa?
4. Ti viene fatta la promessa «avrai il dolce solo se finisci il piatto». Finisci il piatto ma non ricevi il dolce. La promessa è stata infranta?
:::
