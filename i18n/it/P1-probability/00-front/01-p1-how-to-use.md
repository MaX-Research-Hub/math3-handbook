---
title: Come usare questo libro
source: content/P1-probability/00-front/01-p1-how-to-use.md
source_hash: "25eb45ad"
translator: agent
reviewed_by: ""
---

Un sondaggio chiede a persone scelte a caso se sono d'accordo con un progetto. Quante persone deve interrogare perché la frazione nel campione sia entro 3 punti da quella reale, con probabilità almeno del 95%? La disuguaglianza di Chebyshev risponde 5556 (Sezione 10.2), e la disuguaglianza di Hoeffding risponde 2050 (Sezione 10.3). Il teorema del limite centrale porta il numero a circa 1068, la dimensione dei sondaggi reali, ma la sua risposta è un limite e non una maggiorazione (Sezione 11.7). Dal 1875 al 1894 l'esercito prussiano contò i soldati uccisi dal calcio di un cavallo. Su 200 corpo-anni, 109 non ebbero morti e 65 ne ebbero uno, e la legge di Poisson con media 0.61 predice 108.67 e 66.29 (Sezione 5.5). Somma i numeri su $n$ dadi e scala la somma alla media 0 e alla dispersione 1. La distanza massima tra l'istogramma e la curva normale è 0.148 con un dado, 0.033 con due, 0.0125 con cinque e 0.0032 con venti (Capitolo 11). Questo libro spiega ognuno di questi numeri. Il suo traguardo è il teorema del limite centrale. La Sezione 11.5 lo dimostra per variabili la cui funzione generatrice dei momenti è finita vicino a 0 (@thm:clt-mgf), e la Sezione 11.6 lo enuncia per ogni legge con varianza finita (@thm:clt). La @fig:p1-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:p1-chapter-graph {fig=p1-front-chapter-graph width=0.95}
I tredici capitoli di questo libro in quattro parti, con titoli brevi. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Le frecce che si ottengono concatenandone altre non sono disegnate: anche la Parte III usa la Parte I, e la Parte IV usa le Parti I e II. La Parte I, in grigio, è la base di ogni percorso di lettura.
:::

## Perché leggerlo

In D1 Matematica discreta, la probabilità è un conteggio: la probabilità di un evento è il numero dei suoi esiti diviso il numero di tutti gli esiti. Molte domande non entrano in questo schema. Una moneta viene lanciata fino alla prima testa, e il numero dei lanci non ha limite superiore. Un punto viene scelto a caso in $[0, 1]$, e ogni singolo punto ha probabilità 0. Questo libro costruisce un solo schema per tutte. È lo schema di Kolmogorov, del 1933: un insieme di esiti, una famiglia di eventi chiusa per unioni numerabili, e una probabilità che si somma su infiniti eventi a due a due disgiunti. Il Capitolo 1 costruisce lo schema, e il resto del libro ci calcola dentro.

Il libro non costruisce la teoria della misura, che fa N6 Misura. La Sezione 1.8 mostra perché la famiglia degli eventi non può sempre essere la famiglia di tutti i sottoinsiemi: su $[0, 1)$ esiste un insieme che nessuna probabilità uniforme può misurare. Dopo, il libro calcola con due tipi di leggi. Le leggi discrete usano somme, con le serie di N1 Analisi. Le leggi con densità usano integrali, con gli integrali impropri di Riemann di N1. Alcuni teoremi valgono per tutte le variabili aleatorie, come la linearità del valore atteso, la legge forte dei grandi numeri e l'esistenza del valore atteso condizionato. Il libro li enuncia in generale, li dimostra in casi particolari e dice dove la dimostrazione generale attende N6. I casi particolari sono i due tipi di legge oppure, per la legge forte, le variabili con un quarto momento.

Il libro calcola anche su una macchina. Ogni capitolo ha programmi nel linguaggio Go che simulano i suoi modelli, dall'ago di Buffon a una catena di Markov. Una simulazione mostra un teorema all'opera, e un teorema ti dice quanto fidarti di una simulazione.

Quando avrai finito il libro, potrai:

- descrivere un esperimento casuale con uno spazio di probabilità, e dimostrare le regole per complementari, unioni e limiti di eventi a partire dagli assiomi;
- calcolare probabilità condizionate con la formula della probabilità totale e la formula di Bayes, stabilire se degli eventi sono indipendenti e usare i lemmi di Borel e Cantelli;
- trovare la funzione di ripartizione, la funzione di massa o la densità di una variabile aleatoria e di una sua funzione, e generarne valori dalla sua funzione quantile;
- calcolare valori attesi, varianze e momenti, e maggiorare le code con le disuguaglianze di Markov, Chebyshev e Jensen;
- riconoscere le leggi binomiale, geometrica, ipergeometrica e di Poisson, e le leggi uniforme, esponenziale, normale, gamma e beta, e calcolare con ognuna di esse;
- lavorare con leggi congiunte, marginali, covarianza e correlazione, la legge di una somma e la legge normale bivariata;
- calcolare un valore atteso condizionato e usare la regola della torre, la formula per la varianza condizionata e l'identità di Wald;
- usare le funzioni generatrici delle probabilità e dei momenti per trovare la legge di una somma e la probabilità che un processo di ramificazione si estingua;
- dimostrare la legge debole dei grandi numeri, usare le maggiorazioni di Chernoff e Hoeffding, ed enunciare e usare la legge forte;
- dimostrare il teorema del limite centrale per variabili con funzione generatrice dei momenti, e usare l'approssimazione normale con una maggiorazione del suo errore;
- trovare le classi, il periodo e la legge stazionaria di una catena di Markov, e calcolare probabilità di raggiungimento e tempi medi di raggiungimento;
- scrivere una simulazione, generare valori dalle leggi più comuni con l'inversione, il rifiuto e il metodo di Box e Muller, e dare l'errore di una stima Monte Carlo.

## A chi è destinato questo libro

Il libro è per studenti del primo anno universitario che hanno letto N1 Analisi e D1 Matematica discreta. È anche per ingegneri, scienziati e programmatori che usano la probabilità e vogliono le dimostrazioni dietro le regole. Chi conosce le idee iniziali di S21 Calcolo combinatorio e probabilità le ritroverà qui, con le dimostrazioni. P2 Introduzione alla statistica, P3 Teoria della probabilità e D12 Algoritmi partono da questo libro, e lo faranno anche P5 Teoria dell'informazione, C9 Crittografia e T20 Statistica aritmetica quando saranno scritti.

Ti servono N1 e D1. Da D1 ti servono il conteggio con i coefficienti binomiali e lo spazio di probabilità finito del Capitolo 15, che il Capitolo 1 richiama e il Capitolo 2 approfondisce. Il Capitolo 12 usa le passeggiate, i gradi e i grafi bipartiti di D1, Capitoli 9 e 10, e le ricorrenze lineari di D1, Capitolo 6. Da N1 ti servono le serie e la convergenza assoluta, per i valori attesi delle leggi discrete, e gli integrali impropri, per le leggi con densità. Ti servono anche le serie di potenze per le funzioni generatrici, e il teorema di Taylor, la formula di Stirling e il limite $(1 + x/n)^n \to e^x$ per i teoremi limite. Alcuni capitoli usano anche il teorema fondamentale del calcolo, le funzioni convesse, il teorema del valor medio e la continuità uniforme. Il libro usa anche il linguaggio di F1 Dimostrazioni, come fanno N1 e D1. Il Capitolo 1 usa gli insiemi, le leggi di De Morgan e, nella Sezione 1.8, le relazioni di equivalenza. Il Capitolo 3 usa immagini e controimmagini, e il Capitolo 12 usa le relazioni di equivalenza e il teorema di Bézout.

Ogni capitolo inizia con una sezione «Prerequisiti» che elenca i capitoli e gli enunciati che usa. Il Capitolo 7 usa gli integrali doppi su regioni semplici di N2 Analisi in più variabili, e ogni volta dice che cosa usa. La Sezione 7.6 enuncia il cambio di variabili nel piano da N2, Capitolo 11, e la Sezione 13.5 lo usa di nuovo. Se non hai letto N2, prendi queste formule per buone. La Sezione 8.5 e la Sezione 12.2 hanno brevi collegamenti ad A1 Algebra lineare, sulle proiezioni ortogonali e sulle matrici. Nessun capitolo successivo ha bisogno di questi collegamenti. Fai prima il test @sec:p1-are-you-ready. Ci vogliono circa 40 minuti. Ogni risposta indica la sezione di N1, D1 o F1 che insegna la competenza, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

Molti leggono questa materia in compagnia. Dodici capitoli chiudono gli esercizi con una parte intitolata «Parliamone». Contiene domande da discutere con un compagno o in un gruppo. Perché le altezze degli adulti sono vicine a una legge normale, mentre i loro redditi no? Un test per una malattia ha un'accuratezza del 95%, e un medico legge un risultato positivo come malattia con probabilità del 95%: che cosa ha confuso il medico?

## Come procede un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve, come i dati sui calci di cavallo o il comportamento a lungo termine di una passeggiata aleatoria.
2. Gli obiettivi: che cosa saprai fare dopo il capitolo.
3. I prerequisiti: i capitoli di questo libro e di libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione dà definizioni, teoremi con dimostrazioni complete ed esempi svolti con numeri. Un teorema che il libro enuncia senza dimostrazione lo dice, e indica il libro che lo dimostra. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere, come leggere una densità come una probabilità.
5. Gli algoritmi. Dodici algoritmi sono scritti in pseudocodice, dall'ago di Buffon nel Capitolo 1 al generatore RANDU nel Capitolo 13. I programmi sono nella cartella `examples/P1` del sorgente del libro, nel modulo `github.com/tamnd/math3-handbook/examples`. Ci sono quattordici pacchetti, uno per ogni capitolo e due per il Capitolo 13, da `buffon` a `randu`. Ogni pacchetto ha test che confrontano le sue simulazioni con valori esatti o con le maggiorazioni dei teoremi. Le simulazioni usano un seme fisso, così ogni esecuzione stampa gli stessi numeri. I programmi usano solo la libreria standard di Go.
6. I riquadri con il titolo «In Lean». Molti teoremi del libro sono dimostrati anche in Lean, un programma che controlla ogni passo di una dimostrazione, e 77 delle 91 sezioni hanno un riquadro di questo tipo. La libreria di Lean enuncia la probabilità nel linguaggio della teoria della misura, quindi i suoi teoremi valgono per tutte le variabili aleatorie. Il riquadro dà il nome del teorema in Lean e il suo enunciato. Puoi saltare questi riquadri. F1, Capitolo 12 insegna a leggerli.
7. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
8. Le note: la storia delle idee e altri libri.
9. Un riepilogo, con una tabella dei simboli del capitolo e la sezione in cui è definito ognuno.
10. Gli esercizi, su quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) chiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, molti tratti da articoli classici, come il problema della segretaria. Gli esercizi contrassegnati (Calcola) chiedono di scrivere o eseguire una simulazione e confrontarla con la teoria. Gli esercizi contrassegnati (Lean) chiedono di completare una breve dimostrazione in Lean a partire da un teorema della sua libreria.

## Come leggere

Simula prima di dimostrare. Prima di leggere la dimostrazione che la probabilità di un incrocio nell'ago di Buffon è $\frac{2\ell}{\pi d}$, lascia cadere un ago su un pavimento a listelli cento volte, oppure esegui il programma `buffon`. Prima di leggere il Capitolo 11, somma i numeri su dieci dadi mille volte e disegna l'istogramma delle somme. Una simulazione suggerisce che cosa è vero, ma poche centinaia di esecuzioni non sanno distinguere 0.37 da 0.38. I teoremi dei Capitoli 10 e 11 ti dicono quante esecuzioni ti servono.

Scrivi lo spazio campionario. La maggior parte degli errori in probabilità nasce da un modello che non è scritto. Prima di calcolare una probabilità condizionata, scrivi gli esiti e le loro probabilità, oppure disegna un albero. Gli enigmi della Sezione 2.6 sorprendono quasi tutti finché il modello non è scritto. Per un modello continuo, di' che cosa è uniforme e su quale insieme. Il paradosso di Bertrand nella Sezione 7.6 dà tre risposte a una domanda, perché nasconde tre modelli.

Fai a mano il caso piccolo. Un teorema su $n$ prove indipendenti è prima di tutto un teorema su due prove. Prima di leggere la dimostrazione della legge debole, calcola la media e la varianza del numero di teste in quattro lanci.

Metti alla prova ogni teorema con una legge per cui non vale. La legge dei grandi numeri richiede una media, e la media di una variabile di Cauchy non esiste. Il teorema del limite centrale richiede una varianza finita. Il teorema di convergenza delle catene di Markov richiede una catena aperiodica, e una passeggiata su un ciclo di quattro stati ha periodo 2. Ogni ipotesi c'è perché qualche legge fa cadere il teorema senza di essa.

## Notazione

Uno spazio di probabilità è $(\Omega, \mathcal{F}, \mathbb{P})$: un insieme di esiti, una σ-algebra di eventi e una probabilità. $A^c$ è il complementare di un evento $A$, $\mathbf{1}_A$ la sua indicatrice, e $\mathbb{P}(A \mid B)$ la probabilità di $A$ dato $B$. Per una variabile aleatoria $X$, $F_X(x) = \mathbb{P}(X \le x)$ è la sua funzione di ripartizione e $F_X^{-1}$ la sua funzione quantile. $p_X(x) = \mathbb{P}(X = x)$ è la sua funzione di massa quando $X$ è discreta, e $f_X$ è la sua densità quando ne ha una. $\mathbb{E}[X]$ è il valore atteso, $\operatorname{Var}(X)$ la varianza, $\operatorname{Cov}(X, Y)$ la covarianza e $\rho(X, Y)$ la correlazione. $\mathbb{E}[X \mid Y]$ è il valore atteso condizionato di $X$ dato $Y$, che è una variabile aleatoria.

$X \sim \operatorname{Bin}(n, p)$ dice che $X$ ha la legge binomiale. Le altre leggi sono $\operatorname{Ber}(p)$, $\operatorname{Geom}(p)$ su $\{1, 2, \ldots\}$, $\operatorname{NegBin}(r, p)$, $\operatorname{Hyp}(N, K, n)$ e $\operatorname{Poisson}(\lambda)$, e $\operatorname{Unif}(a, b)$, $\operatorname{Exp}(\lambda)$ con tasso $\lambda$, $\mathcal{N}(\mu, \sigma^2)$, $\operatorname{Gamma}(\alpha, \lambda)$, $\operatorname{Beta}(a, b)$ e $\operatorname{Cauchy}$. $\varphi$ e $\Phi$ sono la densità e la funzione di ripartizione di $\mathcal{N}(0, 1)$. $G_X(s) = \mathbb{E}[s^X]$ è la funzione generatrice delle probabilità e $M_X(t) = \mathbb{E}[e^{tX}]$ la funzione generatrice dei momenti. Per una successione $X_1, X_2, \ldots$, $S_n = X_1 + \cdots + X_n$ e $\overline{X}_n = S_n / n$, e «i.i.d.» significa indipendenti e identicamente distribuite (la sigla viene dall'inglese *independent and identically distributed*). $X_n \xrightarrow{\text{q.c.}} X$, $X_n \xrightarrow{\mathbb{P}} X$ e $X_n \xrightarrow{d} X$ sono convergenza quasi certa, in probabilità e in distribuzione.

Per una catena di Markov, $P(i, j)$ è la probabilità di un passo da $i$ a $j$, $P^n(i, j)$ quella di $n$ passi, e $\pi$ una legge stazionaria, con $\pi P = \pi$. $\mathbb{P}_i$ ed $\mathbb{E}_i$ sono la probabilità e il valore atteso per la catena partita da $i$. $H_A$ è il tempo di raggiungimento di un insieme $A$, $T_i$ il tempo di ritorno in $i$ e $d(i)$ il periodo di $i$. Un riferimento come «N1, Sezione 12.6» indica una sezione di N1.

## Le quattro parti

La Parte I, Capitoli da 1 a 4, dà gli spazi di probabilità e le variabili aleatorie. Il Capitolo 1 enuncia gli assiomi, dimostra la continuità della probabilità e definisce la probabilità uniforme su un intervallo, con l'ago di Buffon e l'insieme di Vitali. Il Capitolo 2 tratta la probabilità condizionata, la formula di Bayes, l'indipendenza e i lemmi di Borel e Cantelli. Il Capitolo 3 definisce le variabili aleatorie, le loro leggi, le funzioni di ripartizione, le funzioni di massa e le densità, e la funzione quantile. Il Capitolo 4 definisce il valore atteso, prima per le leggi discrete e le leggi con densità e poi in generale. Dimostra la linearità e le disuguaglianze di Markov, Chebyshev e Jensen.

La Parte II, Capitoli da 5 a 9, dà le distribuzioni. Il Capitolo 5 tratta le leggi discrete classiche, con la legge di Poisson come legge degli eventi rari. Il Capitolo 6 tratta le leggi uniforme, esponenziale, normale, gamma e beta, le leggi derivate dalla legge normale, e come generarne valori. Il Capitolo 7 tratta le leggi congiunte, le somme, la covarianza, il paradosso di Bertrand e la legge normale bivariata. Il Capitolo 8 tratta le leggi condizionate e il valore atteso condizionato, con la regola della torre, il miglior predittore e l'identità di Wald. Il Capitolo 9 tratta le funzioni generatrici delle probabilità e dei momenti, l'estinzione di un processo di ramificazione, e il teorema secondo cui una funzione generatrice dei momenti determina la legge.

La Parte III, Capitoli 10 e 11, dà i teoremi limite. Il Capitolo 10 definisce tre tipi di convergenza. Dimostra la legge debole dei grandi numeri e le maggiorazioni di Chernoff e Hoeffding, e dimostra la legge forte per variabili con un quarto momento. Si conclude con l'integrazione Monte Carlo e con la dimostrazione del teorema di Weierstrass che Bernstein ottenne con i lanci di monete. Il Capitolo 11 dimostra il teorema di de Moivre e Laplace. Dimostra il teorema del limite centrale, il traguardo, per variabili con funzione generatrice dei momenti, a partire da un teorema di continuità che dimostra P3. Lo enuncia per ogni legge a varianza finita. Applica il teorema ai sondaggi e agli intervalli di confidenza, e maggiora l'errore con il teorema di Berry e Esseen, che enuncia senza dimostrazione.

La Parte IV, Capitoli 12 e 13, dà i processi e la simulazione. Il Capitolo 12 tratta le catene di Markov: classi e periodi, tempi di raggiungimento, ricorrenza e teorema di Pólya sulle passeggiate aleatorie, leggi stazionarie, convergenza e PageRank. Il Capitolo 13 costruisce simulazioni: generatori di numeri casuali, campionamento con l'inversione e con il rifiuto, errori Monte Carlo, l'algoritmo di Metropolis e test che individuano un cattivo generatore come RANDU.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ognuno porta a un libro successivo o a un obiettivo.

- Il nucleo, per ogni lettore: Parte I, Capitoli da 1 a 4. La Sezione 1.8 sull'insieme di Vitali si può rimandare, e nessuna sezione successiva ne ha bisogno.
- Il percorso più breve al traguardo: Capitoli da 1 a 7, Sezioni 9.1, 9.2, 9.4 e 9.5, Sezioni 10.1 e 10.2, e poi Sezioni da 11.1 a 11.5. Aggiungendo le Sezioni da 10.3 a 10.5, 11.6 e 11.7, è anche un corso di un semestre.
- Il percorso verso D12 Algoritmi: Capitoli da 1 a 5. D12 usa il valore atteso del Capitolo 4 e la sua linearità, per il tempo di esecuzione degli algoritmi randomizzati, e il suo test chiede la legge geometrica della Sezione 5.2.
- Il percorso verso P2 Introduzione alla statistica: Capitoli da 1 a 11, poi il Capitolo 13 senza la Sezione 13.7. P2 cita sezioni di ogni capitolo tranne il Capitolo 12, e non usa le catene di Markov.
- Catene di Markov subito: Capitoli da 1 a 5, poi Sezioni da 12.1 a 12.7. La Sezione 12.8 usa la legge forte della Sezione 10.4.
- Il percorso verso P3 Teoria della probabilità: tutto il libro. P3 cita sezioni di tutte e quattro le parti, e dimostra per intero i teoremi che questo libro enuncia in generale e dimostra in casi particolari.

Il Capitolo 9 può venire prima del Capitolo 8, con un'eccezione. Le Sezioni 9.2 e 9.3 usano l'identità di Wald della Sezione 8.7, per la media di una somma con un numero casuale di termini. Se leggi prima il Capitolo 9, prendi per buona l'identità e controllane la dimostrazione quando arrivi al Capitolo 8.
