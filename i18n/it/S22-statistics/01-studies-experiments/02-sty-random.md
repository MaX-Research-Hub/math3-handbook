---
title: "Campioni casuali semplici e strati"
source: content/S22-statistics/01-studies-experiments/02-sty-random.md
source_hash: "9bbd81a0"
translator: agent
reviewed_by: ""
---

Una professoressa ha una classe di 30 studenti e vuole chiedere a 5 di loro dei compiti a casa. Potrebbe chiedere ai 5 che sono seduti davanti. Ma gli studenti seduti davanti possono essere diversi dagli altri, e la professoressa potrebbe favorire alcuni studenti senza volerlo. Un metodo equo toglie di mezzo la sua scelta personale: scrive i 30 nomi su biglietti uguali, le mescola in una scatola ed estrae 5. È il campione casuale di S13 (@def:smp-random). In questa sezione gli diamo un nome preciso e dimostriamo che cosa significa «equo» per esso.

## Il campione casuale semplice

::: definition def:sty-srs (Campione casuale semplice)
Un **campione casuale semplice** di $n$ membri estratto da una popolazione di $N$ membri è scelto in modo che ciascuno dei $\binom{N}{n}$ gruppi di $n$ membri abbia la stessa probabilità di essere il campione.
:::

I nomi estratti da una scatola danno un campione casuale semplice, se i biglietti sono uguali e ben mescolati. Lo stesso vale per un computer che estrae $n$ numeri diversi da 1 a $N$. Nella classe di prima ci sono $\binom{30}{5} = 142506$ gruppi possibili di 5, e ciascuno di essi è il campione con probabilità $\frac{1}{142506}$.

::: proposition prop:sty-srs-chance (Ogni membro ha la stessa probabilità)
In un campione casuale semplice di $n$ membri estratto da una popolazione di $N$ membri, ogni membro della popolazione è nel campione con probabilità $\frac{n}{N}$.
:::

::: proof
Fissiamo un membro $M$. Un gruppo di $n$ membri che contiene $M$ è formato da $M$ e da $n - 1$ degli altri $N - 1$ membri. Quindi ci sono $\binom{N-1}{n-1}$ gruppi così fatti. Ogni gruppo è il campione con la stessa probabilità, quindi la probabilità che $M$ sia nel campione è
$$ \frac{\binom{N-1}{n-1}}{\binom{N}{n}} = \frac{(N-1)\cdots(N-n+1)}{(n-1)\cdots 1} \cdot \frac{n \cdots 1}{N (N-1)\cdots(N-n+1)} = \frac{n}{N} . $$
:::

Per la classe, ogni studente viene interrogato con probabilità $\frac{5}{30} = \frac{1}{6}$. Infatti $\binom{29}{4} = 23751$ dei 142506 gruppi contengono un dato studente, e $\frac{23751}{142506} = \frac{1}{6}$.

Il viceversa della proposizione è falso. Un metodo può dare a ogni membro la stessa probabilità senza essere un campione casuale semplice. Metti i 30 studenti in 6 file di 5 e lancia un dado per scegliere una fila. Ogni studente è scelto con probabilità $\frac16$, ma un gruppo di 5 preso da file diverse non può mai essere il campione. Le formule dei capitoli successivi valgono per i campioni casuali semplici, non per progetti di questo tipo.

## La lista di campionamento

Per estrarre nomi da una scatola, serve un biglietto per ogni membro della popolazione. La lista da cui si estrae un campione ha un nome.

::: definition def:sty-frame (Lista di campionamento)
La **lista di campionamento** di un'indagine è l'elenco delle unità da cui si estrae il campione, come un elenco di nomi, indirizzi o numeri di telefono.
:::

In un'indagine perfetta la lista di campionamento coincide con la popolazione. Nella pratica sono diverse, come mostra la @fig:sty-frame. Un elenco di numeri di telefono esclude le persone senza telefono. Un elenco di indirizzi esclude le persone senza dimora e può contenere case vuote. Un campione casuale semplice dalla lista di campionamento è equo rispetto alla lista, ma non può raggiungere i membri che la lista esclude. Se quei membri sono diversi dagli altri, il campione è distorto prima ancora che venga posta la prima domanda. La sezione successiva torna su questo.

::: figure fig:sty-frame {fig=s22-sty-frame width=1}
La popolazione e la lista di campionamento. Un campione dalla lista raggiunge solo la parte colorata della popolazione.
:::

## Campioni stratificati

Un campione casuale semplice di una scuola può contenere per caso pochi studenti di un anno. La @fig:sty-samples (a) mostra un caso così: una popolazione di 60 in tre gruppi di 10, 20 e 30, e un campione casuale semplice di 12 con 4, 3 e 5 membri dei tre gruppi. Se i gruppi differiscono, questo squilibrio si aggiunge all'errore della stima. Un campione stratificato evita questo squilibrio.

::: definition def:sty-stratified (Campione stratificato)
Dividi una popolazione in gruppi che non si sovrappongono e che insieme contengono ogni membro. I gruppi si chiamano **strati**. Un **campione stratificato** è un campione formato da un campione casuale semplice da ogni strato, tutti estratti in modo indipendente. Il campione ha **allocazione proporzionale** quando la dimensione della sua parte da ogni strato è proporzionale alla dimensione dello strato.
:::

Con l'allocazione proporzionale, il campione di 12 dalla popolazione di 60 prende $\frac{12}{60} = \frac15$ di ogni strato: 2, 4 e 6 membri, come nella @fig:sty-samples (b).

::: figure fig:sty-samples {fig=s22-sty-samples width=1}
Una popolazione di 60 in tre strati di 10, 20 e 30 membri, una riga di punti per ogni 10 membri. I punti pieni sono il campione di 12. (a) Un campione casuale semplice. (b) Un campione stratificato con allocazione proporzionale.
:::

::: proposition prop:sty-strata (Allocazione proporzionale)
Una popolazione di $N$ membri è divisa in strati di $N_1, \ldots, N_k$ membri. Un campione stratificato con allocazione proporzionale prende $n_h = \frac{n N_h}{N}$ membri dallo strato $h$, dove $n = n_1 + \cdots + n_k$ e ogni $n_h$ è un numero intero. Allora:

1. ogni membro della popolazione è nel campione con probabilità $\frac{n}{N}$;
2. se $\bar{x}_h$ è la media di una variabile nella parte del campione proveniente dallo strato $h$, allora la media dell'intero campione è $\sum_{h=1}^{k} \frac{N_h}{N}\, \bar{x}_h$.
:::

::: proof
1. Un membro dello strato $h$ può entrare nel campione solo attraverso il campione casuale semplice di $n_h$ membri estratto dai $N_h$ membri del suo strato. Per la @prop:sty-srs-chance la sua probabilità è $\frac{n_h}{N_h} = \frac{n N_h}{N} \cdot \frac{1}{N_h} = \frac{n}{N}$.

2. La parte proveniente dallo strato $h$ ha $n_h$ valori con media $\bar{x}_h$, quindi la loro somma è $n_h \bar{x}_h$. La somma di tutti gli $n$ valori è $\sum_h n_h \bar{x}_h$, e la media è
$$ \frac{1}{n} \sum_{h=1}^{k} n_h \bar{x}_h = \frac{1}{n} \sum_{h=1}^{k} \frac{n N_h}{N}\, \bar{x}_h = \sum_{h=1}^{k} \frac{N_h}{N}\, \bar{x}_h . $$
:::

Il punto 2 dice che la media del campione pesa ogni strato secondo la sua quota nella popolazione. La media della popolazione è $\sum_h \frac{N_h}{N} \mu_h$, dove $\mu_h$ è la media dello strato $h$, per la @prop:smp-parts di S13. Quindi ogni parte del campione stima la sua parte della popolazione, con il peso giusto.

::: example ex:sty-strata (Tempo di lettura in una scuola)
Una scuola ha 200 studenti nelle prime classi, 300 in quelle intermedie e 500 in quelle superiori. Vuole un campione di 50. L'allocazione proporzionale prende $\frac{50}{1000} = \frac{1}{20}$ di ogni strato: 10, 15 e 25 studenti. Supponiamo che nelle tre parti il tempo medio di lettura sia di 90, 70 e 40 minuti a settimana. Questi numeri sono inventati. La stima della media della scuola è
$$ 0.2 \cdot 90 + 0.3 \cdot 70 + 0.5 \cdot 40 = 18 + 21 + 20 = 59 \text{ minuti}. $$
:::

Il campione stratificato della @fig:sty-samples (b) dà a ciascun membro la probabilità $\frac15$, come fa un campione casuale semplice. Ma non è un campione casuale semplice: un gruppo di 12 senza alcun membro del primo strato ha probabilità 0. È proprio lo scopo di questo metodo. Gli strati sono utili quando i membri all'interno di uno strato sono simili tra loro e gli strati sono diversi, come avviene per studenti di età diverse.

::: check chk:sty-random
1. Un club ha 40 membri, e se ne sceglie un campione casuale semplice di 8. Qual è la probabilità che un dato membro sia scelto? Quanti campioni possibili ci sono? Scrivi la risposta come coefficiente binomiale.
2. Un'azienda ha 120 impiegati d'ufficio e 480 operai di fabbrica. Vuole un campione stratificato di 50 con allocazione proporzionale. Quanti lavoratori di ciascun tipo deve interrogare?
3. Una città prende come lista di campionamento l'elenco di tutte le famiglie con linea telefonica fissa. Nomina un gruppo della popolazione che questa lista esclude.
:::
