---
title: "Un'affermazione e un test"
source: content/S22-statistics/10-significance-tests/01-tst-hypotheses.md
source_hash: "96d1273a"
translator: agent
reviewed_by: ""
---

Un test di significatività inizia con un'affermazione su una popolazione o su un processo casuale. Non cerchiamo di dimostrare direttamente l'affermazione: partiamo dal punto di vista opposto, secondo cui non accade nulla di speciale, e ci chiediamo se i dati siano compatibili con esso.

## Due ipotesi

::: definition def:tst-hypotheses (Ipotesi nulla e ipotesi alternativa)
L'**ipotesi nulla** $H_0$ è un enunciato secondo cui l'effetto che cerchiamo è assente: il risultato dipende dal caso e da nient'altro. L'**ipotesi alternativa** $H_a$ è l'enunciato a favore del quale speriamo di trovare prove. Entrambe sono enunciati su un parametro o su un processo casuale, non sul campione.
:::

Nel test del tè della @fig:tst-opening, le ipotesi sono:

- $H_0$: il degustatore non riesce a distinguere le tazze e ne sceglie 4 a caso;
- $H_a$: il degustatore riesce a distinguere le tazze, almeno in parte.

È l'ipotesi nulla a dare probabilità esatte. Sotto $H_0$ possiamo calcolare con quale frequenza si verifica ciascun risultato. Sotto $H_a$ non possiamo, perché «almeno in parte» ammette molti gradi di abilità.

::: proposition prop:tst-tea (Il test del tè per conteggio)
Supponiamo che il degustatore scelga 4 delle 8 tazze a caso, in modo che ogni gruppo di 4 tazze abbia la stessa probabilità. Allora la probabilità che il degustatore individui esattamente $k$ delle 4 tazze con il latte versato per primo è
$$ \frac{\binom{4}{k}\binom{4}{4 - k}}{\binom{8}{4}} = \frac{\binom{4}{k}\binom{4}{4 - k}}{70}, \qquad k = 0, 1, 2, 3, 4 . $$
In particolare, la probabilità di individuarle tutte e 4 è $\frac{1}{70}$.
:::

::: proof
Ci sono $\binom{8}{4} = \frac{8 \cdot 7 \cdot 6 \cdot 5}{4 \cdot 3 \cdot 2 \cdot 1} = 70$ gruppi di 4 tazze, e ciascuno ha probabilità $\frac{1}{70}$. Un gruppo con esattamente $k$ tazze con il latte versato per primo contiene $k$ delle 4 tazze con il latte per primo e $4 - k$ delle 4 tazze con il tè per primo. Per il principio moltiplicativo ci sono $\binom{4}{k}\binom{4}{4 - k}$ gruppi di questo tipo. Dividiamo per 70. Per $k = 4$ il conteggio è $\binom{4}{4}\binom{4}{0} = 1$.
:::

I cinque conteggi sono 1, 16, 36, 16 e 1, e la loro somma è 70, come deve essere.

## La statistica del test

Per giudicare i dati abbiamo bisogno di un numero che misuri quanto i dati si allontanano da ciò che $H_0$ prevede.

::: definition def:tst-statistic (Statistica del test)
Una **statistica del test** è una statistica, calcolata dai dati, la cui distribuzione campionaria sotto $H_0$ è nota. I valori grandi, o valori lontani dal centro, contano come prova contro $H_0$.
:::

Nel test del tè la statistica del test è il numero di tazze con il latte versato per primo individuate. La sua distribuzione sotto $H_0$ è quella della @prop:tst-tea. Un conteggio alto è una prova contro $H_0$, e il conteggio 4 è la prova più forte che 8 tazze possano fornire.

::: example ex:tst-coin-claim (Una moneta)
Un amico dice che una moneta mostra testa più spesso che croce. La lanciamo 100 volte e contiamo le teste. Il parametro è la probabilità $p$ di testa. Le ipotesi sono $H_0\colon p = 0.5$ e $H_a\colon p > 0.5$. Una statistica del test naturale è il numero di teste, oppure la proporzione campionaria $\hat{p}$. Sotto $H_0$ il numero di teste ha la [[binomial-distribution-school|distribuzione binomiale]] con $n = 100$ e $p = 0.5$.
:::

::: example ex:tst-school-claim (Un tasso di promozione)
Una scuola dice che l'80% dei suoi allievi supera una prova nazionale. Un giornale pensa che il tasso sia più basso. Le ipotesi sono $H_0\colon p = 0.8$ e $H_a\colon p < 0.8$, dove $p$ è il tasso di promozione di tutti gli allievi della scuola. Il giornale prende un campione casuale di allievi e calcola $\hat{p}$.
:::

L'ipotesi nulla indica sempre un valore del parametro, come $p = 0.5$ o $p = 0.8$. Questo valore determina la distribuzione campionaria di cui il test ha bisogno. L'alternativa di solito ammette molti valori.

::: pitfall
Le ipotesi riguardano la popolazione, mai il campione. «$H_0\colon \hat{p} = 0.5$» è sbagliato: sappiamo $\hat{p}$ dopo aver estratto il campione, e non c'è nulla da testare. Scrivi $H_0\colon p = 0.5$. Scegli anche le ipotesi prima di guardare i dati. Se le scegli dopo, i dati sono stati usati due volte.
:::

::: check chk:tst-hypotheses
1. Una fabbrica dice che le sue lampadine durano in media 1000 ore. Un acquirente pensa che durino meno. Scrivi $H_0$ e $H_a$.
2. Sei tazze di tè, 3 di ciascun tipo, vengono presentate in ordine casuale e il degustatore ne sceglie 3. Quanti gruppi di 3 tazze ci sono?
3. Nella domanda 2, qual è la probabilità sotto $H_0$ che il degustatore individui tutte e 3 le tazze con il latte versato per primo?
:::
