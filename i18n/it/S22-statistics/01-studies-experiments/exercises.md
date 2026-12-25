---
title: Esercizi
source: content/S22-statistics/01-studies-experiments/exercises.md
source_hash: "7c2bd9b0"
translator: agent
reviewed_by: ""
---

::: exercise exr:sty-name {level=1}
Per ciascun studio, indica la popolazione, il parametro, il campione e la statistica.

(a) Un agricoltore pesa 40 mele del suo raccolto di 2000, e la loro massa media è 182 g.

(b) Un negozio online invia una domanda a 300 dei suoi 60 000 clienti, e il 57% di coloro che rispondono è soddisfatto della consegna.

(c) Una città misura il livello di rumore a 25 delle sue 400 fermate dell'autobus alle 8 di un lunedì, e la mediana è 71 dB.
:::

::: exercise exr:sty-param-stat {level=1}
Il numero in corsivo è un parametro o una statistica?

(a) Dei 28 studenti di una classe, il *75%* ha un fratello o una sorella. La domanda riguarda questa classe.

(b) Un campione di 1500 elettori attribuisce al partito il *31%* dei voti.

(c) L'età media di tutti i membri di un parlamento è *52* anni.

(d) In 200 lanci di una moneta, *104* sono teste. La domanda riguarda la probabilità di teste per questa moneta.
:::

::: exercise exr:sty-srs-chance {level=1}
Da 500 studenti di una scuola si sceglie un campione casuale semplice di 25 studenti.

(a) Quante sono le possibili scelte di campione? Scrivi la risposta come coefficiente binomiale.

(b) Quante di esse contengono uno studente dato?

(c) Calcola la probabilità che questo studente venga scelto, usando (a) e (b) e la @prop:sty-srs-chance.
:::

::: exercise exr:sty-alloc {level=1}
Una città ha tre quartieri con 1500, 2500 e 6000 famiglie. Un'indagine estrae un campione stratificato di 800 famiglie con allocazione proporzionale. Quante famiglie prende in ogni quartiere? Qual è la probabilità che una data famiglia venga scelta?
:::

::: exercise exr:sty-wording {level=1}
Di' che cosa c'è di sbagliato in ciascuna domanda, e scrivi una versione neutra.

(a) «Sei d'accordo che il nostro eccellente sindaco merita un secondo mandato?»

(b) «Quante ore al giorno sprechi sul telefono?»

(c) «La scuola dovrebbe avere una pausa pranzo più lunga e meno verifiche?»
:::

::: exercise exr:sty-obs-exp {level=1}
Ognuno di questi studi è uno studio osservazionale o un esperimento? Se è un esperimento, è randomizzato?

(a) Un medico confronta la pressione sanguigna di 200 pazienti che hanno scelto di fare una passeggiata quotidiana con altri 200 che non l'hanno fatta.

(b) Un'insegnante lancia una moneta per ciascuno dei 50 studenti per decidere chi fa una prova di allenamento prima di un esame.

(c) Una città installa autovelox sulle dieci strade con il maggior numero di incidenti e un anno dopo confronta il numero degli incidenti.

(d) Una ricercatrice scopre che le persone che vivono vicino a un parco dichiarano una salute migliore rispetto a chi non ci vive.
:::

::: exercise exr:sty-nonresp {level=2}
Un'indagine sceglie a caso 1000 persone, e 400 di esse rispondono. Tra chi risponde, il 55% è a favore di una nuova strada.

(a) Tra quali due valori può trovarsi la proporzione $p$ dei favorevoli tra tutte le 1000 persone?

(b) Supponiamo che il 35% di chi non risponde sia a favore della strada. Calcola $p$ e l'errore $p_R - p$.

(c) Una seconda indagine su 10 000 persone ha lo stesso tasso di risposta e gli stessi tipi di persone. Ha una distorsione minore? Usa l'@eq:sty-nonresponse.
:::

::: exercise exr:sty-mix {level=2}
Due ospedali curano la stessa malattia, e i numeri sono inventati. In entrambi gli ospedali muore il 15% dei pazienti anziani e il 3% dei pazienti giovani. Nell'ospedale A, il 70% dei pazienti è anziano; nell'ospedale B, il 30%.

(a) Calcola il tasso di mortalità di ciascun ospedale.

(b) Verifica la differenza con la formula della @prop:sty-rate-mix.

(c) Un giornale scrive che l'ospedale A è peggiore. Che cosa dovrebbe confrontare invece?
:::

::: exercise exr:sty-strata-mean {level=2}
La città dell'@exr:sty-alloc vuole sapere quante ore al giorno la televisione è accesa. Le medie nelle tre parti del campione sono 6.5, 5.0 e 3.2 ore. Stima la media per tutta la città. Perché la media semplice $\frac{6.5 + 5.0 + 3.2}{3}$ dei tre numeri sarebbe sbagliata?
:::

::: exercise exr:sty-rows {level=2}
Una classe di 30 studenti è seduta in 6 file di 5. Un'insegnante lancia un dado e interroga i 5 studenti della fila con il numero uscito.

(a) Dimostra che ogni studente viene interrogato con probabilità $\frac16$.

(b) Quanti gruppi diversi di 5 può scegliere questo metodo? Quanti può scegliere un campione casuale semplice di 5?

(c) Spiega perché il metodo non è un campione casuale semplice.
:::

::: exercise exr:sty-plots {level=2}
Un'orticoltrice vuole provare un nuovo fertilizzante su 20 appezzamenti di un campo. Gli appezzamenti sul lato sud ricevono più sole.

(a) Descrivi un esperimento controllato randomizzato.

(b) Che cosa può andare storto se l'orticoltrice mette il fertilizzante sui 10 appezzamenti che sembrano migliori?

(c) Che cosa svolge qui il ruolo di placebo, e l'esperimento deve essere in cieco?
:::

::: exercise exr:sty-salk-rates {level=2}
Nelle zone della prova sulla polio con controlli osservati, la polio ha colpito 56 dei 221 998 bambini vaccinati e 391 dei 725 173 bambini di prima e terza classe. Ha colpito anche 54 dei 123 605 bambini di seconda classe senza consenso [@meier1972]. Calcola i tre tassi per 100 000 con una cifra decimale. Quale sarebbe il confronto giusto per i bambini vaccinati? Questo disegno lo fornisce?
:::

::: exercise exr:sty-balance-small {level=2}
Quattro soggetti A, B, C e D partecipano a un esperimento, e A e B sono fumatori. Un campione casuale semplice di 2 forma il gruppo di trattamento.

(a) Elenca i 6 possibili gruppi di trattamento e indica per ciascuno il numero di fumatori che contiene.

(b) Calcola il numero atteso di fumatori nel gruppo di trattamento e confronta con la @prop:sty-balance.

(c) Qual è la probabilità che i due fumatori siano nello stesso gruppo?
:::

::: exercise exr:sty-one-side {level=3}
Ci sono $2m$ soggetti, e $k \le m$ di loro hanno una certa caratteristica. Un campione casuale semplice di $m$ forma il gruppo di trattamento.

(a) Dimostra che la probabilità che tutti i $k$ soggetti con la caratteristica siano nel gruppo di trattamento è $\binom{2m-k}{m-k} \Big/ \binom{2m}{m}$.

(b) Calcola per $m = 10$, $k = 4$ e per $m = 100$, $k = 10$.

(c) Che cosa dicono i numeri sugli esperimenti di grandi dimensioni?
:::

::: exercise exr:sty-reverse-mix {level=3}
Usa la @prop:sty-rate-mix per inventare i numeri di uno studio su una terapia per una malattia con casi lievi e gravi. In ciascun tipo di caso, dovrebbero morire meno pazienti con la terapia che senza. Ma nel gruppo complessivo dovrebbero morire di più con la terapia. Che cosa deve valere per le frazioni di casi gravi?
:::

::: exercise exr:sty-random-response {level=3}
Un'indagine vuole conoscere la proporzione $p$ di studenti che hanno copiato a un esame, una domanda a cui molti studenti non rispondono la verità. Ogni studente lancia una moneta in segreto. Se esce testa, lo studente risponde sinceramente alla domanda. Se esce croce, lo studente risponde «sì» qualunque sia la verità.

(a) Dimostra che la probabilità della risposta «sì» è $y = \frac12 p + \frac12$.

(b) In un campione, il 62% delle risposte è «sì». Stima $p$.

(c) Perché con questo metodo gli studenti possono rispondere con maggiore sincerità?
:::

::: exercise exr:sty-salk-consent {level=4 source=meier1972}
Usa i numeri dell'@exr:sty-salk-rates. Supponiamo che le classi prime e terze avessero la stessa quota di bambini con consenso come la seconda classe. Supponi inoltre che i loro bambini senza consenso avessero il tasso dei bambini della seconda classe senza consenso. Usa la @prop:sty-rate-mix per stimare il tasso dei bambini di prima e terza classe con consenso. Confrontalo con il tasso placebo 71 delle zone randomizzate e indica un motivo per cui i due numeri possono comunque differire.
:::

## Parliamone

1. Spiega a un amico che non ha studiato statistica perché il sondaggio del 1936, con 2.4 milioni di risposte, andò peggio di un sondaggio accurato di poche migliaia di persone.
2. Un giornale scrive: «Gli studenti che suonano uno strumento musicale prendono voti migliori in matematica». Discuti che cosa questo studio può mostrare e che cosa no. Quale esperimento risponderebbe alla domanda sulle cause, e si potrebbe fare?
3. È giusto dare ad alcuni malati un placebo quando una terapia potrebbe aiutarli? Discuti perché la prova sulla polio usò un placebo, e quando una prova così non è ammessa.
4. Progetto. Trova il resoconto di una recente indagine d'opinione di un istituto di ricerca o di un ufficio di statistica. Annota la popolazione, la lista di campionamento, il metodo, la dimensione del campione, il tasso di risposta e la formulazione di una domanda. Quali tipi di distorsione potrebbero influire? Presenta il tuo giudizio alla classe.
