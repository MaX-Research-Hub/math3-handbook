---
title: "Molte regole hanno lo stesso inizio"
source: content/S20-sequences-and-series/01-number-patterns/04-npt-many-rules.md
source_hash: "80dcd565"
translator: agent
reviewed_by: ""
---

Un enigma chiede: qual è il termine successivo di $1, 2, 4, \dots$? Ana dice 8, perché ogni termine è il doppio del termine precedente. Minh dice 7, perché gli incrementi sono $+1$ e $+2$, quindi il passo successivo è $+3$. Chi ha ragione?

## Due risposte a un unico enigma

Vanno bene entrambe le regole. La regola di Ana è $a_n = 2^{n-1}$. Dà $1, 2, 4, 8, 16, 32$. La regola di Minh aggiunge prima 1, poi 2, poi 3 e così via. Le sue seconde differenze sono tutte pari a 1, quindi per il @thm:npt-second la sua formula è di secondo grado, e dai primi tre termini si trova $b_n = \frac{n^2 - n + 2}{2}$. Dà $1, 2, 4, 7, 11, 16$. Le due regole coincidono per $n = 1, 2, 3$ e poi divergono (@fig:npt-forks).

::: figure fig:npt-forks {fig=s20-npt-forks width=0.62}
Due regole con gli stessi primi tre termini $1, 2, 4$. Il raddoppio continua con 8, 16 e 32. L'aggiunta di $1, 2, 3, \dots$ continua con 7, 11 e 16.
:::

I tre termini non permettono di scegliere tra Ana e Minh. L'enigma ha più di una risposta: anzi, ne ha quante se ne vogliono.

## Il termine successivo può essere qualsiasi numero

::: proposition prop:npt-any-next (Il termine successivo è libero)
Sia $f(n)$ una formula, sia $k \ge 1$ un numero intero e sia $c$ un numero qualsiasi. Esiste una formula $g(n)$ tale che $g(n) = f(n)$ per $n = 1, 2, \dots, k$ e tale che $g(k + 1) = c$.
:::

::: proof
Sia $t$ un numero che scegliamo di seguito, e sia
$$ g(n) = f(n) + t\,(n - 1)(n - 2)\cdots(n - k). $$
Per $n = 1, 2, \dots, k$, uno dei fattori $n - 1, \dots, n - k$ è uguale a 0. Quindi il prodotto è 0 e $g(n) = f(n)$.

Per $n = k + 1$ i fattori sono $k, k - 1, \dots, 1$ e il loro prodotto è $k! = 1 \cdot 2 \cdots k$. Quindi $g(k + 1) = f(k + 1) + t \cdot k!$. Scegliamo $t = \frac{c - f(k + 1)}{k!}$ e allora $g(k + 1) = c$.
:::

Il prodotto aggiunto è 0 nelle prime $k$ posizioni, quindi non cambia l'inizio. Dopo non è più 0 e sposta i termini. La @fig:npt-wiggle lo mostra per $f(n) = 2n$ e $k = 3$.

::: figure fig:npt-wiggle {fig=s20-npt-wiggle width=0.55}
Le successioni $2n$ e $2n + (n - 1)(n - 2)(n - 3)$. Entrambe iniziano con $2, 4, 6$. Per $n = 4$ la prima dà 8 e la seconda dà 14.
:::

::: example ex:npt-odd-then
Trova una formula i cui primi quattro termini siano $1, 3, 5, 7$ e il cui quinto termine sia 100.

Si parte da $f(n) = 2n - 1$, con $f(5) = 9$. Serve che $t \cdot 4! = 100 - 9$, quindi $t = \frac{91}{24}$. La formula
$$ g(n) = 2n - 1 + \frac{91}{24}(n - 1)(n - 2)(n - 3)(n - 4) $$
dà $1, 3, 5, 7$ e poi $9 + \frac{91}{24} \cdot 24 = 100$.
:::

S17 fornisce una seconda dimostrazione. Prendiamo i $k + 1$ punti $(1, a_1), \dots, (k, a_k)$ e $(k + 1, c)$. Per il @thm:rft-interpolation esiste un unico [[interpolating-polynomial|polinomio interpolante]] che passa per questi punti, e i suoi valori in $1, 2, \dots, k + 1$ sono i termini desiderati. Il @pit:rft-next-term di S17 dice la stessa cosa con le potenze di 2.

Quindi un enigma «trova il termine successivo» non ha mai una sola risposta corretta. Chiede la regola più semplice, ma «più semplice» è una questione di gusto, non di dimostrazione. Una buona risposta dà la regola, e non solo il numero successivo.

## Le regioni di un cerchio

Ecco uno schema di geometria che sembra certo e invece è falso. Mettiamo $n$ punti su una circonferenza e uniamo ogni coppia di punti con una corda. Disponiamo i punti in modo che tre corde non passino mai per lo stesso punto interno. Poi contiamo le regioni in cui le corde dividono il cerchio.

Un punto dà 1 regione, due punti danno 2 regioni. Con 3, 4 e 5 punti, la @fig:npt-circles mostra 4, 8 e 16 regioni. I valori $1, 2, 4, 8, 16$ sono le potenze di 2 e quasi tutti direbbero 32 per sei punti. Ma sei punti danno 31 regioni. La regola «il numero raddoppia» è falsa, e la circonferenza con sei punti è un [[counterexample|controesempio]].

::: figure fig:npt-circles {fig=s20-npt-circles width=1}
Punti su una circonferenza e tutte le corde tra loro. Tre corde non passano mai per uno stesso punto interno. Con 3, 4, 5 e 6 punti ci sono 4, 8, 16 e 31 regioni.
:::

Il conteggio corretto ha una formula. Ogni corda e ogni intersezione tra due corde aggiunge una regione, e questo dà
$$ r_n = \frac{n^4 - 6n^3 + 23n^2 - 18n + 24}{24}. $$
I suoi valori per $n = 1, \dots, 6$ sono $1, 2, 4, 8, 16, 31$. È un polinomio di grado 4 in $n$ e coincide con $2^{n-1}$ in cinque posizioni. Per il @thm:rft-interpolation, è il polinomio del @pit:rft-next-term con $n - 1$ al posto di $x$. Il Capitolo 8 torna su schemi di questo tipo.

::: pitfall pit:npt-few-terms (Una tabella non è una dimostrazione)
Lan verifica una regola per i primi cinque termini, e ogni volta funziona. Scrive «quindi la regola vale per ogni $n$». Questa non è una dimostrazione. I primi termini vanno d'accordo con molte regole, e la circonferenza mostra che una regola può valere per cinque termini e non per il sesto. Una dimostrazione richiede un motivo che valga per ogni $n$, come quello che i colori della scacchiera danno per le tessere nella @sec:npt-differences.
:::

::: check chk:npt-many-rules
1. Scrivi due regole che danno $2, 4, \dots$ e che danno un terzo termine diverso.
2. Trova una formula i cui primi tre termini siano $5, 5, 5$ e il cui quarto termine sia 11.
3. Senza corde, quante regioni ha un cerchio con 1 punto? Con 2 punti e una corda?
4. È vero l'enunciato «ogni termine di $1, 2, 4, 8, 16, 31, \dots$ è una potenza di 2»? Spiega perché.
:::
