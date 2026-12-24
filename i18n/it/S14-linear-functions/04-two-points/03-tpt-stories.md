---
title: Due dati in una situazione
source: content/S14-linear-functions/04-two-points/03-tpt-stories.md
source_hash: "d44a31aa"
translator: agent
reviewed_by: ""
---

Thu appende una borsa di 2 kg a una molla, e la molla è lunga 14 cm. Con una borsa di 5 kg è lunga 20 cm. Per carichi non troppo grandi, la lunghezza di una molla è una funzione lineare del carico. Quindi questi due dati ci danno tutta la regola. Quanto è lunga la molla senza alcun carico? Quanto è lunga con 3 kg? In questa sezione trasformiamo due dati di una situazione in una regola lineare e interpretiamo il significato dei suoi numeri.

## Due valori fissano una funzione lineare

Una funzione lineare $f(x) = mx + b$ ha due numeri, $m$ e $b$. Ci aspettiamo quindi che due dati bastino per trovarli. La prossima proposizione lo afferma in termini di funzioni. Segue dal @thm:tpt-two-points.

::: proposition prop:tpt-two-values (Due valori fissano una funzione lineare)
Sia $x_1 \neq x_2$ e siano $y_1$ e $y_2$ due numeri qualsiasi. Esiste esattamente una funzione lineare $f(x) = mx + b$ con $f(x_1) = y_1$ e $f(x_2) = y_2$. In particolare, due funzioni lineari che assumono gli stessi valori per due valori in ingresso diversi sono la stessa funzione.
:::

::: proof
La condizione $f(x_1) = y_1$ dice che il punto $(x_1, y_1)$ sta sul grafico di $y = mx + b$. La condizione $f(x_2) = y_2$ dice lo stesso per $(x_2, y_2)$. Per il @thm:tpt-two-points, esiste esattamente un'equazione $y = mx + b$ con entrambi i punti sul suo grafico. Quindi esiste esattamente una funzione così.

Ora siano $f$ e $g$ due funzioni lineari con $f(x_1) = g(x_1)$ e $f(x_2) = g(x_2)$. Chiama questi valori $y_1$ e $y_2$. Allora $f$ e $g$ assumono entrambe i valori $y_1$ e $y_2$ in $x_1$ e $x_2$. Esiste una sola funzione lineare con questa proprietà, quindi $f = g$.
:::

La seconda parte è utile come controllo. Se due persone trovano due formule per la stessa situazione, e le formule coincidono per due valori in ingresso, allora le formule sono identiche. Un solo valore non basta: le rette $y = x + 1$ e $y = 2x$ coincidono in $x = 1$, ma sono diverse.

## La molla

::: example ex:tpt-spring (La lunghezza di una molla)
La molla è lunga 14 cm con un carico di 2 kg e lunga 20 cm con un carico di 5 kg. Trova la regola della sua lunghezza $L$ in cm per un carico di $w$ kg. La @fig:tpt-spring mostra i due dati e la retta.

Passo 1. Scrivi i dati come punti $(w, L)$: $(2, 14)$ e $(5, 20)$.

Passo 2. La pendenza è $\frac{20 - 14}{5 - 2} = \frac{6}{3} = 2$.

Passo 3. Trova $b$ da un punto: $14 = 2 \times 2 + b$, quindi $b = 10$.

Passo 4. La regola è $L = 2w + 10$.

Passo 5. Controlla con l'altro dato: $2 \times 5 + 10 = 20$.
:::

::: figure fig:tpt-spring {fig=s14-tpt-spring width=0.55}
La lunghezza della molla: 14 cm con 2 kg e 20 cm con 5 kg. La retta per i due punti interseca l'asse verticale in 10, la lunghezza senza carico. La sua pendenza 2 dice che ogni chilogrammo allunga la molla di 2 cm.
:::

Ora interpretiamo i numeri della regola. La pendenza 2 ha unità «cm per ogni kg»: ogni chilogrammo in più allunga la molla di 2 cm. L'intercetta verticale 10 è la lunghezza quando $w = 0$: la molla senza carico è lunga 10 cm. Con 3 kg la molla è lunga $2 \times 3 + 10 = 16$ cm.

La regola ha senso solo per $w \geq 0$, e una molla reale si deforma sotto un carico troppo grande. La Sezione 4 torna su questi limiti.

## Celsius e Fahrenheit

Due scale misurano la temperatura. L'acqua gela a 0 gradi Celsius, che corrisponde a 32 gradi Fahrenheit. L'acqua bolle a 100 gradi Celsius, che corrisponde a 212 gradi Fahrenheit. Il passaggio da una scala all'altra è una funzione lineare, quindi questi due dati ci danno la regola.

::: example ex:tpt-temperature (Da Celsius a Fahrenheit)
Trova la regola $F = mC + b$ per una temperatura di $C$ gradi Celsius.

Passo 1. I dati sono i punti $(C, F) = (0, 32)$ e $(100, 212)$.

Passo 2. La pendenza è $\frac{212 - 32}{100 - 0} = \frac{180}{100} = \tfrac{9}{5}$.

Passo 3. Il primo punto sta sull'asse verticale, quindi $b = 32$.

Passo 4. La regola è $F = \tfrac{9}{5}C + 32$.

Passo 5. Controlla: $\tfrac{9}{5} \times 100 + 32 = 180 + 32 = 212$.
:::

La pendenza $\tfrac{9}{5}$ dice che un aumento di 5 gradi sulla scala Celsius corrisponde a un aumento di 9 gradi sulla scala Fahrenheit.

## Dati in una tabella

A volte una situazione fornisce più di due dati, in una tabella. Allora dobbiamo prima chiederci se i dati stanno tutti su una retta. Il criterio del Capitolo 2 risponde a questa domanda: i punti stanno su una retta esattamente quando la pendenza dal primo punto a ciascuno degli altri punti è la stessa. Ecco un noleggio di biciclette, con le ore di utilizzo e il prezzo.

| Ore $x$ | 1 | 3 | 4 | 6 |
|---|---|---|---|---|
| Prezzo $y$ | 9 | 17 | 21 | 29 |

Dal punto $(1, 9)$, le pendenze verso gli altri tre punti sono $\frac{17 - 9}{3 - 1} = 4$, $\frac{21 - 9}{4 - 1} = 4$ e $\frac{29 - 9}{6 - 1} = 4$. Sono tutte uguali, quindi i quattro punti stanno su una retta. La pendenza è 4, e $9 = 4 \times 1 + b$ dà $b = 5$. La regola è $y = 4x + 5$: una quota fissa di 5 e 4 per ogni ora.

::: example ex:tpt-not-line (Un controesempio)
Un albero è alto 3 m dopo 1 anno, 5 m dopo 2 anni e 11 m dopo 4 anni. La pendenza da $(1, 3)$ a $(2, 5)$ è 2, ma la pendenza da $(1, 3)$ a $(4, 11)$ è $\frac{8}{3}$. Le pendenze sono diverse, quindi i tre punti non stanno su una retta e nessuna regola lineare si adatta a tutti e tre i dati. Se usassimo solo i primi due dati, otterremmo la regola $y = 2x + 1$, che darebbe $2 \times 4 + 1 = 9$ m dopo 4 anni, non 11 m. Due dati fissano una regola lineare, ma non possono dirci se la situazione è lineare.
:::

::: pitfall pit:tpt-first-value (Il primo valore non è il valore iniziale)
Lan legge la tabella del noleggio e dice: «La quota fissa è 9, perché il primo prezzo è 9». Ma 9 è il prezzo per 1 ora, non per 0 ore. La quota fissa è l'intercetta verticale, il valore in $x = 0$, che qui è 5. La prima colonna di una tabella spesso non è la colonna per 0. Trova $b$ dall'equazione, oppure torna indietro di un passo nella tabella: un'ora in meno vale 4 in meno.
:::

::: check chk:tpt-stories
1. Un idraulico chiede 70 per un lavoro di 2 ore e 130 per un lavoro di 5 ore. Trova la regola del prezzo e spiega cosa significano la pendenza e l'intercetta.
2. Una candela è alta 16 cm dopo 2 ore e alta 10 cm dopo 5 ore. Trova la regola della sua altezza e trova la sua altezza quando è stata accesa.
3. I punti di questa tabella stanno su una retta? $x$: 2, 4, 7; $y$: 1, 6, 13.
4. Le formule $y = 3(x - 2) + 5$ e $y = 3x - 1$ coincidono in $x = 0$ e in $x = 1$. Che cosa puoi dire senza sviluppare la prima?
:::
