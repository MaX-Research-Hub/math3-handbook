---
title: Catene di Markov e l'algoritmo di Metropolis
source: content/P1-probability/13-simulation/07-sim-metropolis.md
source_hash: "f821f35b"
translator: agent
reviewed_by: ""
---

I campionatori visti finora producono campioni indipendenti. Per molte distribuzioni questo è chiedere troppo. Un programma sa calcolare la densità solo a meno di una costante, lo spazio ha dimensione alta e nessuno conosce un buon inviluppo per il metodo del rifiuto. Nel 1953 Nicholas Metropolis, Arianna Rosenbluth, Marshall Rosenbluth, Augusta Teller ed Edward Teller trovarono un modo per aggirare il problema su uno dei primi computer [@metropolis1953]. Rinuncia all'indipendenza. Costruisci una catena di Markov che ha come distribuzione stazionaria il bersaglio, e falla girare. Il teorema ergodico del Capitolo 12 completa il lavoro.

## Simulare una catena

L'@alg:markov-simulate simula una catena di Markov con il metodo della tabella della @sec:sim-discrete. Per una catena irriducibile su un insieme finito, le medie lungo il cammino convergono alle medie rispetto alla distribuzione stazionaria $\pi$ (@thm:markov-ergodic), quindi il cammino è una fonte di campioni da $\pi$.

Il bilancio dettagliato dà un modo per costruire una catena con una data distribuzione stazionaria: una distribuzione $\pi$ tale che $\pi(i) P(i, j) = \pi(j) P(j, i)$ per ogni $i, j$ è stazionaria per $P$ (@prop:detailed-balance-stationary).

## La catena di Metropolis

Sia $S$ un insieme finito e $\pi$ una distribuzione su $S$ con $\pi(i) > 0$ per ogni $i$. Sia $Q$ una matrice di transizione su $S$ simmetrica: $Q(i, j) = Q(j, i)$. Chiamiamo proposta la matrice $Q$.

::: algorithm alg:metropolis (L'algoritmo di Metropolis)
Input: una distribuzione $\pi$ su $S$, nota a meno di un fattore costante, una proposta simmetrica $Q$, un punto iniziale $x_0$ e un numero $n$ di passi. Output: un cammino $x_0, x_1, \dots, x_n$.

1. Per $t = 1, 2, \dots, n$:
2. | Sia $i = x_{t-1}$. Estrai una proposta $j$ dalla riga $Q(i, \cdot)$.
3. | Estrai $V$ uniforme su $[0, 1)$. Se $V \, \pi(i) < \pi(j)$, accetta: $x_t = j$.
4. | Altrimenti rifiuta: $x_t = i$.
5. Restituisci $x_0, x_1, \dots, x_n$.
:::

::: lean alg:metropolis
:::

Il passo 3 accetta con probabilità $\min\big(1, \pi(j) / \pi(i)\big)$. L'algoritmo usa solo rapporti tra valori di $\pi$, quindi un fattore costante di $\pi$ si semplifica.

::: theorem thm:metropolis-stationary (La catena di Metropolis ha distribuzione stazionaria π)
Il cammino dell'@alg:metropolis è una catena di Markov con matrice di transizione
$$ P(i, j) = Q(i, j) \min\Big( 1, \frac{\pi(j)}{\pi(i)} \Big) \quad (j \ne i) , \qquad P(i, i) = 1 - \sum_{j \ne i} P(i, j) . $$
La distribuzione $\pi$ soddisfa il bilancio dettagliato per $P$, quindi è stazionaria. Se $Q$ è irriducibile, allora $P$ è irriducibile e le medie lungo il cammino convergono alle medie rispetto a $\pi$. Se inoltre $P(i, i) > 0$ per qualche $i$, allora la legge di $x_n$ converge a $\pi$.
:::

::: proof
Ogni passo usa solo lo stato corrente ed estrazioni indipendenti nuove, quindi il cammino è una catena di Markov, come nell'@alg:markov-simulate. Da $i$, lo stato successivo è $j \ne i$ quando la proposta è $j$ e il passo 3 accetta. Questi due eventi hanno probabilità $Q(i, j)$ e $\min(1, \pi(j) / \pi(i))$, e la seconda estrazione è indipendente dalla prima. Questo dà $P(i, j)$ per $j \ne i$. Tutti gli altri casi lasciano la catena in $i$, e $P(i, i)$ è il resto della riga. Non è negativa, poiché $P(i, j) \le Q(i, j)$ e la somma della riga di $Q$ è 1.

Per il bilancio dettagliato, prendi $i \ne j$. Allora
$$ \pi(i) P(i, j) = Q(i, j) \min\big( \pi(i), \pi(j) \big) = Q(j, i) \min\big( \pi(j), \pi(i) \big) = \pi(j) P(j, i) , $$
per la simmetria di $Q$ e del minimo. Per $i = j$ i due membri sono uguali. Quindi $\pi$ è stazionaria per la @prop:detailed-balance-stationary.

Se $Q(i, j) > 0$, allora $P(i, j) > 0$, perché $\pi(j) > 0$. Quindi ogni cammino di probabilità positiva sotto $Q$ ha probabilità positiva sotto $P$, e $P$ è irriducibile quando lo è $Q$. Il teorema ergodico (@thm:markov-ergodic) dà la convergenza delle medie. Uno stato $i$ con $P(i, i) > 0$ ha periodo 1, quindi la catena irriducibile è aperiodica (@prop:markov-period-class), e il @thm:markov-convergence dà la convergenza della distribuzione.
:::

::: lean thm:metropolis-stationary
:::

Il teorema vale anche con una proposta non simmetrica se il passo 3 accetta con probabilità $\min\big(1, \pi(j) Q(j, i) / (\pi(i) Q(i, j))\big)$. Questo è l'algoritmo di Metropolis-Hastings di Keith Hastings (1970) [@hastings1970], e l'@exr:sim-hastings lo dimostra.

## Una catena sulla retta reale

Lo stesso algoritmo funziona sulla retta reale, con una densità $f$ al posto di $\pi$. Dallo stato $x$, proponi $y = x + w (2V' - 1)$, un punto uniforme in $[x - w, x + w]$. Questa proposta è simmetrica. Accetta $y$ con probabilità $\min(1, f(y) / f(x))$. La dimostrazione del @thm:metropolis-stationary con integrali al posto di somme mostra che $f$ è stazionaria. Usiamo questo risultato senza dimostrazione.

::: example ex:sim-two-humps (Una densità con due gobbe)
Sia $f(x) \propto e^{-(x - 2)^2/2} + e^{-(x + 2)^2/2}$, la miscela di $\mathcal N(-2, 1)$ e $\mathcal N(2, 1)$ con pesi uguali. La sua media è 0 e $\mathbb{E}[X^2] = 1 + 4 = 5$. Il test del pacchetto esegue $2 \cdot 10^5$ passi da $x_0 = 0$ per tre valori dell'ampiezza del passo $w$, e scarta i primi 1000 stati.

| $w$ | accettazione | media | $\mathbb{E}[X^2]$ | frazione $> 0$ |
|---:|---:|---:|---:|---:|
| $0.5$ | $0.915$ | $0.145$ | $5.047$ | $0.533$ |
| $2.5$ | $0.649$ | $0.010$ | $5.009$ | $0.502$ |
| $20$ | $0.155$ | $-0.004$ | $4.993$ | $0.499$ |

Con $w = 0.5$ quasi tutte le proposte vengono accettate, ma la catena si muove lentamente. Resta in una gobba per centinaia di passi, e in questa esecuzione passa a destra il 53% del tempo. La media $0.145$ è lontana da 0, per $2 \cdot 10^5$ campioni. Con $w = 20$ la maggior parte delle proposte cade lontano nelle code e viene rifiutata, e la catena resta ferma l'85% del tempo. Il passo intermedio $w = 2.5$ si muove spesso tra le gobbe e la sua media $0.010$ è vicina a 0.
:::

La @fig:metropolis-trace mostra due cammini e l'istogramma di una simulazione lunga.

::: figure fig:metropolis-trace {fig=p1-metropolis-trace width=1}
La catena di Metropolis per la densità con due gobbe in $-2$ e $2$, con proposte uniformi su $[x - w, x + w]$. (a) I primi 2000 stati con $w = 0.5$: la catena resta vicino a una gobba per lunghi tratti. (b) I primi 2000 stati con $w = 2.5$: si muove spesso tra le gobbe. (c) L'istogramma di $10^5$ stati con $w = 2.5$, dopo 1000 passi di riscaldamento, confrontato con la densità.
:::

## Barre d'errore per una catena

Gli stati di una catena sono dipendenti, quindi l'errore standard $s_n / \sqrt n$ della @def:monte-carlo-estimator è sbagliato per la loro media. Per una catena che si muove lentamente, le correlazioni tra $f(X_t)$ e $f(X_{t+s})$ sono positive e grandi, e l'errore reale è molte volte $s_n / \sqrt n$.

Un semplice rimedio è il metodo delle medie a blocchi. Dividi il cammino di lunghezza $n$ in $b$ blocchi di lunghezza $n / b$, ad esempio $b = 20$. Se i blocchi sono molto più lunghi del tempo che la catena impiega a dimenticare il proprio stato, le loro medie sono quasi indipendenti. Allora l'errore standard delle $b$ medie a blocchi, cioè la loro deviazione standard campionaria divisa per $\sqrt b$, è una barra d'errore onesta. La funzione `BatchMeans` del pacchetto la calcola.

Per le simulazioni dell'@ex:sim-two-humps, l'errore standard ingenuo $s_n / \sqrt n$ è $0.0050$ per tutti e due i valori del passo. Con 20 blocchi, la barra d'errore è $0.0250$ per $w = 2.5$, cinque volte più grande, e $0.0957$ per $w = 0.5$, diciannove volte più grande. Quindi la media $0.145$ della catena lenta è a meno di due errori standard onesti dalla vera media 0, mentre la barra d'errore ingenua la segnalerebbe come un errore evidente.

::: pitfall pit:sim-mcmc-no-mixing (Una catena che non si è mescolata)
Una catena può sembrare stabile ed essere comunque sbagliata. Sposta le gobbe dell'@ex:sim-two-humps in $-4$ e $4$, prendi $w = 0.5$ e parti da $x_0 = 4$. In 100 esecuzioni di $10^4$ passi ognuna, 88 non entrarono mai nella semiretta negativa e i loro istogrammi sembrano una buona distribuzione normale attorno a 4. In un cammino di questo tipo niente rivela l'altra gobba. Con $w = 2.5$, 99 esecuzioni su 100 passarono dall'altra parte. Esegui più catene da punti iniziali diversi, confronta le loro medie e preferisci proposte capaci di attraversare i vuoti tra le regioni di alta densità.
:::

::: check chk:sim-metropolis
1. Nell'@alg:metropolis con $\pi(i) = 0.1$ e $\pi(j) = 0.04$, qual è la probabilità che un passo proposto da $i$ a $j$ venga accettato? E un passo da $j$ a $i$?
2. Perché l'algoritmo di Metropolis non ha bisogno della costante di $\pi$?
3. Una catena accetta il 99% delle sue proposte. È un buon segno?
:::
