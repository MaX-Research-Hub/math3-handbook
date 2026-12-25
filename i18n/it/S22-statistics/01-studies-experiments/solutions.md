---
title: Soluzioni
source: content/S22-statistics/01-studies-experiments/solutions.md
source_hash: "8902dae4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sty-population
1. Un parametro. I dati riguardano tutti i bambini della popolazione, quindi si tratta di un censimento, e 3.4 kg è la media dell'intera popolazione.
2. La popolazione è formata dai 7 milioni di adulti, e il parametro è la proporzione di loro che si fidano delle notizie. Il campione è formato dalle 1200 persone intervistate, e la statistica è $\frac{492}{1200} = 0.41$.
3. Per esempio 1, 1, 0, 1, 0: tre uni e due zeri, con media $\frac35 = 0.6$.
:::

::: answer chk:sty-random
1. Per la @prop:sty-srs-chance la probabilità è $\frac{8}{40} = \frac15$. Ci sono $\binom{40}{8} = 76904685$ campioni possibili.
2. L'azienda ha 600 lavoratori, quindi prende $\frac{50}{600} = \frac{1}{12}$ di ciascuno: 10 impiegati d'ufficio e 40 operai di fabbrica.
3. Le famiglie con solo telefoni mobili, le famiglie senza telefono e le persone che non vivono in una famiglia, come gli studenti in un residence o le persone senza dimora.
:::

::: answer chk:sty-bias
1. Qui $r = 0.3$ e $p_R = 0.7$. Per il @cor:sty-bounds, $p$ varia da $0.3 \cdot 0.7 = 0.21$ a $0.21 + 0.7 = 0.91$.
2. $p = 0.3 \cdot 0.7 + 0.7 \cdot 0.4 = 0.21 + 0.28 = 0.49$, e $p_R - p = 0.21$. Verifica: $(1 - 0.3)(0.7 - 0.4) = 0.21$.
3. Distorsione da selezione: possono chiamare solo gli ascoltatori di questa stazione, e le persone con opinioni forti chiamano più spesso. Il campione si sceglie da solo, quindi non è un campione casuale di alcuna popolazione.
:::

::: answer chk:sty-observational
1. $0.5 \cdot 0.2 + 0.5 \cdot 0.05 = 0.125$ e $0.1 \cdot 0.2 + 0.9 \cdot 0.05 = 0.065$. La differenza è $0.06 = (0.5 - 0.1)(0.2 - 0.05)$.
2. Per esempio il reddito familiare. Può variare tra i gruppi, ed è legato ai voti attraverso i libri, stanze tranquille e l'aiuto a casa.
3. Uno studio osservazionale. I ricercatori fanno domande, ma non decidono che cosa mangiano le persone.
:::

::: answer chk:sty-experiments
1. Scegli 30 dei 60 studenti con un campione casuale semplice per il programma, e sottoponi tutti e 60 al test finale con valutatori che non sanno chi l'ha seguito. Fa da placebo lo stesso tempo in più, dedicato a letture ordinarie.
2. $\frac{30}{2} = 15$.
3. Il consenso era legato alla famiglia. Le famiglie che non diedero il consenso tendevano a essere meno benestanti, e i loro figli avevano un rischio minore di polio. Il gruppo di controllo era composto da bambini che avevano dato il consenso.
:::

## Esercizi

::: solution exr:sty-name
(a) Le 2000 mele; la loro massa media; le 40 mele pesate; 182 g.

(b) I 60 000 clienti; la proporzione di essi che sono soddisfatti; i clienti che hanno risposto, sui 300 interpellati; il 57%. La mancata risposta può introdurre una distorsione.

(c) Le 400 fermate a quell'ora; il rumore mediano in tutte le 400; le 25 fermate; 71 dB.
:::

::: solution exr:sty-param-stat
(a) Un parametro: i 28 studenti costituiscono l'intera popolazione. (b) Una statistica. (c) Un parametro. (d) Una statistica: la probabilità di testa è il parametro, e i 200 lanci costituiscono un campione dei lanci della moneta.
:::

::: solution exr:sty-srs-chance
(a) $\binom{500}{25}$. (b) $\binom{499}{24}$, poiché gli altri 24 membri provengono dagli altri 499 studenti. (c) $\binom{499}{24} \Big/ \binom{500}{25} = \frac{25}{500} = \frac{1}{20}$, che è $\frac{n}{N}$.
:::

::: solution exr:sty-alloc
La città ha $10000$ famiglie, e il campione prende $\frac{800}{10000} = \frac{2}{25}$ di ogni quartiere: 120, 200 e 480 famiglie. Per la @prop:sty-strata ogni famiglia è scelta con probabilità $\frac{2}{25} = 0.08$.
:::

::: solution exr:sty-wording
(a) La parola «eccellente» spinge a dire sì. Neutro: «Il sindaco dovrebbe essere rieletto per un secondo mandato?» (b) La parola «sprechi» giudica la risposta. Neutro: «Quante ore al giorno usi il telefono?» (c) Pone due domande insieme. Fai due domande, una sulla pausa pranzo e una sugli esami.
:::

::: solution exr:sty-obs-exp
(a) Studio osservazionale: i pazienti hanno scelto di camminare. (b) Un esperimento controllato randomizzato. (c) Un esperimento, poiché la città ha scelto le strade, ma non randomizzato; le strade con il maggior numero di incidenti in un anno tendono comunque ad averne meno l'anno successivo, come spiega il Capitolo 7. (d) Studio osservazionale.
:::

::: solution exr:sty-nonresp
(a) $r = 0.4$ e $p_R = 0.55$, quindi $p$ varia tra $0.22$ e $0.22 + 0.6 = 0.82$. (b) $p = 0.4 \cdot 0.55 + 0.6 \cdot 0.35 = 0.22 + 0.21 = 0.43$, e $p_R - p = 0.12 = 0.6 \cdot 0.2$. (c) No. La distorsione $(1 - r)(p_R - p_N) = 0.12$ dipende solo da $r$, $p_R$ e $p_N$, non dalle dimensioni del campione.
:::

::: solution exr:sty-mix
(a) A: $0.7 \cdot 15\% + 0.3 \cdot 3\% = 11.4\%$. B: $0.3 \cdot 15\% + 0.7 \cdot 3\% = 6.6\%$. (b) $(0.7 - 0.3)(15\% - 3\%) = 4.8$ punti percentuali, e $11.4 - 6.6 = 4.8$. (c) Dovrebbe confrontare i pazienti anziani con altri pazienti anziani e i giovani con altri giovani. Allora gli ospedali sono uguali.
:::

::: solution exr:sty-strata-mean
Per la @prop:sty-strata la stima è $0.15 \cdot 6.5 + 0.25 \cdot 5.0 + 0.6 \cdot 3.2 = 0.975 + 1.25 + 1.92 = 4.145$ ore, circa 4.1 ore. La media semplice 4.9 dà a ogni quartiere lo stesso peso, ma il terzo quartiere contiene il 60% delle famiglie.
:::

::: solution exr:sty-rows
(a) Uno studente viene interrogato esattamente quando il dado indica la sua fila, con probabilità $\frac16$. (b) Il metodo può scegliere solo 6 gruppi, le 6 file. Un campione casuale semplice può scegliere qualunque gruppo tra $\binom{30}{5} = 142506$ gruppi. (c) In un campione casuale semplice ogni gruppo di 5 ha la stessa probabilità. Qui un gruppo di studenti preso da due file ha probabilità 0.
:::

::: solution exr:sty-plots
(a) Scegli 10 dei 20 appezzamenti con un campione casuale semplice per il fertilizzante, tratta tutti gli appezzamenti allo stesso modo per il resto e confronta i raccolti medi. (b) Gli appezzamenti dall'aspetto migliore possono avere un terreno più ricco o più sole, che diventano così variabili confondenti. (c) Gli appezzamenti di controllo non ricevono fertilizzante; le piante non hanno aspettative, quindi non serve un placebo. Ma chi giudica il raccolto a occhio non dovrebbe sapere quali sono i gruppi.
:::

::: solution exr:sty-salk-rates
$\frac{56}{221998} \cdot 100000 \approx 25.2$, $\frac{391}{725173} \cdot 100000 \approx 53.9$ e $\frac{54}{123605} \cdot 100000 \approx 43.7$. Il confronto giusto sarebbe con il tasso dei bambini con il consenso ma senza vaccino. Questo disegno non prevede un gruppo di questo tipo: ogni bambino di seconda classe con consenso è stato vaccinato, e nelle classi prime e terze il consenso non è stato richiesto.
:::

::: solution exr:sty-balance-small
(a) AB: 2, AC: 1, AD: 1, BC: 1, BD: 1, CD: 0. (b) Ogni gruppo ha probabilità $\frac16$, quindi il numero atteso è $\frac{2 + 1 + 1 + 1 + 1 + 0}{6} = 1 = \frac{2}{2}$, come afferma la @prop:sty-balance. (c) Entrambi i fumatori stanno nello stesso gruppo per AB e per CD, quindi la probabilità è $\frac{2}{6} = \frac13$.
:::

::: hint exr:sty-one-side
Conta i gruppi di $m$ che contengono tutti i $k$ soggetti: gli altri $m - k$ membri provengono dai $2m - k$ soggetti rimanenti.
:::

::: solution exr:sty-one-side
(a) Il gruppo di trattamento ha la stessa probabilità di essere ciascuno dei $\binom{2m}{m}$ gruppi di $m$ soggetti. Contiene tutti i $k$ soggetti con la caratteristica esattamente quando gli altri $m - k$ suoi membri sono scelti tra i $2m - k$ soggetti senza la caratteristica, in $\binom{2m-k}{m-k}$ modi. Quindi la probabilità è $\binom{2m-k}{m-k} \big/ \binom{2m}{m}$.

(b) $\binom{16}{6} \big/ \binom{20}{10} = \frac{8008}{184756} \approx 0.043$, e per $m = 100$, $k = 10$ la probabilità è circa 0.00077.

(c) In un esperimento di grandi dimensioni è improbabile che si verifichi un forte squilibrio in una caratteristica, anche se nessuno l'ha misurata.
:::

::: hint exr:sty-reverse-mix
Assegna il trattamento soprattutto ai casi gravi. Per esempio, supponi che il 20% dei casi gravi e il 2% dei casi lievi muoiano con il trattamento, e il 30% e il 4% senza. Supponiamo che il 75% dei pazienti trattati e il 25% dei pazienti non trattati siano casi gravi.
:::

::: solution exr:sty-reverse-mix
Con i numeri del suggerimento, il tasso di mortalità con il trattamento è $0.75 \cdot 20\% + 0.25 \cdot 2\% = 15.5\%$, e senza è $0.25 \cdot 30\% + 0.75 \cdot 4\% = 10.5\%$. Quindi il trattamento sembra peggiore nel gruppo complessivo, benché sia migliore per ciascun tipo di caso. Ciò accade perché il gruppo trattato deve avere una frazione molto maggiore di casi gravi, e i casi gravi devono morire molto più spesso di quelli lievi.
:::

::: hint exr:sty-random-response
Dividi con la moneta: su testa la risposta è «sì» con probabilità $p$, su croce sempre.
:::

::: solution exr:sty-random-response
(a) La moneta mostra testa con probabilità $\frac12$, e allora la risposta è «sì» con probabilità $p$. Mostra croce con probabilità $\frac12$, e allora la risposta è «sì» con certezza. Per la formula della probabilità totale di S21, $y = \frac12 p + \frac12 \cdot 1$. (b) $p = 2y - 1 = 2 \cdot 0.62 - 1 = 0.24$. (c) Nessuno, nemmeno chi pone la domanda, può sapere se un dato «sì» viene dalla moneta o dalla verità. Quindi una risposta sincera non smaschera lo studente.
:::

::: hint exr:sty-salk-consent
La quota di consensi è $a = \frac{221998}{221998 + 123605} \approx 0.642$. Risolvi $53.9 = a\, q + (1 - a) \cdot 43.7$ rispetto a $q$.
:::

::: solution exr:sty-salk-consent
Con $a \approx 0.642$, la @prop:sty-rate-mix dà $53.9 = 0.642\, q + 0.358 \cdot 43.7$, quindi $q = \frac{53.9 - 15.6}{0.642} \approx 59.6$. Questa stima del tasso dei bambini con consenso ma senza vaccino è ben superiore a 54, quindi il disegno con i controlli osservati ha sottovalutato il vaccino. Resta però inferiore a 71. I due tipi di aree erano luoghi diversi, le classi differiscono per età, e non è detto che le ipotesi valgano.
:::
