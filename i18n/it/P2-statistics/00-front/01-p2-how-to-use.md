---
title: Come usare questo libro
source: content/P2-statistics/00-front/01-p2-how-to-use.md
source_hash: "7733f77d"
translator: agent
reviewed_by: ""
---

Nel 1908 un chimico di un birrificio a Dublino pubblicò uno studio su dieci pazienti che avevano provato due sonniferi. Con un farmaco i pazienti dormirono in media 1.58 ore in più rispetto all'altro, e le dieci differenze avevano deviazione standard campionaria pari a 1.23 ore. La differenza era reale o era solo caso? Con dieci numeri l'approssimazione normale di P1 non è abbastanza buona. Il chimico, W. S. Gosset, trovò la legge che la questione richiede. La probabilità parte da un modello e calcola come appariranno i dati. La statistica va nella direzione opposta: parte dai dati e chiede quale possa essere il modello. Questo libro dà i teoremi che rendono onesto quel passaggio, e i metodi che ne derivano. La @fig:p2-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:p2-chapter-graph {fig=p2-front-chapter-graph width=0.95}
I dodici capitoli di questo libro in quattro parti, con titoli brevi. Ogni parte usa la Parte I, per cui la Parte I è disegnata come una striscia sotto le altre. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. La Parte II è usata dalle Parti III e IV, e la Parte III è usata dalla Parte IV.
:::

## Perché leggerlo

Ogni scienza che misura qualcosa usa la statistica. Una sperimentazione clinica, un sondaggio prima di un'elezione, una prova di un nuovo componente in una fabbrica e l'addestramento di un modello nell'apprendimento automatico pongono tutte le stesse domande. Qual è una buona stima per un numero sconosciuto? Di quanto può essere lontana dalla verità? I dati sono d'accordo con un'affermazione o la smentiscono? Questo libro risponde a queste domande con le dimostrazioni, e mostra come si calcola ogni risposta su dati reali.

Quando avrai finito il libro, potrai:

- descrivere un campione con le statistiche d'ordine, i quantili, la funzione di ripartizione empirica e la stima a nucleo della densità, e dimostrare il teorema di Glivenko-Cantelli;
- ricavare le leggi chi-quadrato, $t$ e $F$, e dimostrare che la media e la varianza di un campione normale sono indipendenti;
- usare il teorema di Slutsky e il metodo delta per le statistiche dei campioni grandi;
- giudicare uno stimatore dalla sua distorsione, dalla sua varianza, dal suo errore quadratico medio e dalla sua consistenza, e migliorarlo con una statistica sufficiente;
- calcolare gli stimatori di massima verosimiglianza, dimostrare il limite di Cramér-Rao e usare l'approssimazione normale dello stimatore di massima verosimiglianza;
- costruire intervalli di confidenza da pivot, dalla verosimiglianza e per una proporzione, e dire che cosa significa la loro copertura;
- progettare test, dimostrare il lemma di Neyman-Pearson, calcolare valori p e potenze, e dire che cosa un valore p non significa;
- aggiornare una legge a priori coniugata e ottenere la legge a posteriori, e calcolare medie a posteriori, intervalli di credibilità e leggi predittive;
- usare test dei ranghi, test di permutazione e bootstrap quando non ti fidi di un modello parametrico, e sapere quando il bootstrap fallisce;
- adattare un modello lineare con i minimi quadrati, verificarlo con i residui e la matrice cappello, ed eseguire l'analisi della varianza;
- dimostrare il teorema di Gauss-Markov e il teorema di Cochran, e ricavarne il test $F$ esatto per un'ipotesi lineare.

## A chi è destinato questo libro

Il libro è per studenti del secondo anno universitario che hanno finito P1, *Probabilità*, N2, *Analisi in più variabili* e A2, *Algebra lineare avanzata*. È anche per adulti che studiano da soli e vogliono sapere perché i metodi della statistica funzionano. I lettori che conoscono le prime idee di S22, *Statistica* le ritroveranno qui, con le dimostrazioni. P7, *Statistica matematica* parte da questo libro, e così anche i libri successivi sulla statistica e sull'apprendimento dai dati.

Ti servono i Capitoli da 3 a 11 di P1: variabili aleatorie, valore atteso e varianza, le leggi classiche, leggi congiunte, valore atteso condizionato, funzioni generatrici, le leggi dei grandi numeri e il teorema del limite centrale. Ti servono i Capitoli da 10 a 12 di A1: proiezioni, minimi quadrati, teorema spettrale e matrici definite positive. Da A2 ti servono gli operatori positivi e le loro radici quadrate nel Capitolo 9. Da N2 ti servono l'hessiana, i punti critici del Capitolo 7 e il cambio di variabili in un integrale multiplo del Capitolo 11. Fai prima il test @sec:p2-are-you-ready. Servono circa 45 minuti. Ogni risposta indica la sezione di P1, A1, A2, N1 o N2 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura e un problema che il capitolo risolve.
2. Obiettivi: che cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e dei libri precedenti che il capitolo usa.
4. Le sezioni. Ogni sezione inizia con un insieme di dati o una figura, e poi dà definizioni, teoremi con dimostrazioni complete, ed esempi con numeri. Una riquadra «Attenzione» segnala un errore facile da commettere, e molti di questi errori si trovano in lavori pubblicati.
5. Algoritmi. Molte sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi sono nella cartella `examples/P2` del sorgente del libro, con test che li verificano. Calcolano le leggi $t$, chi-quadrato e $F$, adattano modelli a massima verosimiglianza e con i minimi quadrati, ed eseguono test dei ranghi, test di permutazione e bootstrap.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Note: la storia delle idee, dove conducono nella matematica successiva, e altri libri.
8. Un riepilogo.
9. Esercizi su una scala di quattro livelli. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta di metodo o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del capitolo. Ogni capitolo ha anche un esercizio contrassegnato con «Calcola», che chiede un programma.

Questo libro non ha riquadri con codice Lean. Molti dei suoi teoremi sono dimostrati anche in Lean, un programma che verifica ogni passaggio di una dimostrazione, nella libreria Lean della collana. F1, Capitolo 12 insegna a leggere Lean.

## Come leggere

Le dimostrazioni sono metà di questo libro, e i dati sono l'altra metà. Leggi ogni dimostrazione con una matita in mano. Prima di leggere una dimostrazione, prova a trovarne l'idea da solo per qualche minuto. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Prova ogni metodo su piccoli insiemi di dati a mano. Un campione di tre o quattro numeri mostra la maggior parte delle idee: puoi elencare tutti i suoi ricampionamenti, tutte le sue permutazioni e tutti i suoi ranghi. Poi esegui il metodo su un campione grande con un programma, e confronta il risultato con il teorema. Una simulazione non dimostra un teorema, ma smaschera in fretta uno sbagliato.

Gli insiemi di dati del libro sono di due tipi. Dati reali, come i dati sul sonno di Gosset e il numero di soldati uccisi da calci di cavallo, sono copiati dalla fonte indicata. Dati simulati vengono da un programma con un seme fisso, così puoi rigenerarli. Il testo dice di quale tipo è ogni insieme di dati.

## Notazione

$X_1, \dots, X_n$ è un campione: variabili aleatorie indipendenti con una legge comune. Le lettere minuscole $x_1, \dots, x_n$ sono i valori osservati. Le lettere maiuscole sono casuali e le minuscole sono dati, e il libro segue sempre questa regola. $\bar X_n$ è la media campionaria e $S_n^2 = \frac{1}{n-1} \sum_i (X_i - \bar X_n)^2$ è la varianza campionaria. $X_{(1)} \le \dots \le X_{(n)}$ sono le statistiche d'ordine, e $F_n$ è la funzione di ripartizione empirica.

Un modello statistico è una famiglia $\{P_\theta : \theta \in \Theta\}$ di leggi, e $E_\theta$ e $\operatorname{Var}_\theta$ sono la media e la varianza sotto $P_\theta$. Uno stimatore di $\theta$ si scrive $\hat\theta$ o $\hat\theta_n$. $L_n(\theta)$ è la verosimiglianza, $\ell_n(\theta) = \ln L_n(\theta)$, e $I(\theta)$ è l'informazione di Fisher di una singola osservazione. $z_\alpha$ è il punto che lascia a destra un'area $\alpha$ sotto la densità normale standard, quindi $\Phi(z_\alpha) = 1 - \alpha$. Allo stesso modo $t_{k,\alpha}$, $\chi^2_{k,\alpha}$ e $F_{m,n,\alpha}$ sono i punti che lasciano a destra un'area $\alpha$ per le leggi $t$, chi-quadrato e $F$. $N_p(\mu, \Sigma)$ è la legge normale su $\mathbb{R}^p$ con media $\mu$ e matrice di covarianza $\Sigma$.

In un modello lineare, $X$ è la matrice dei dati $n \times p$, $\beta$ è il vettore dei coefficienti e $H = X(X^\top X)^{-1} X^\top$ è la matrice cappello. $\hat Y = HY$ sono i valori previsti, $e = Y - \hat Y$ i residui, $\mathrm{RSS} = \|e\|^2$ e $s^2 = \mathrm{RSS}/(n - p)$. Nel Capitolo 7, $\pi(\theta)$ è una legge a priori e $\pi(\theta \mid x)$ una legge a posteriori. Un riferimento come «P1, Sezione 11.7» indica una sezione di P1.

## Le quattro parti

La Parte I, Capitoli 1 e 2, riguarda i campioni. Il Capitolo 1 descrive un campione con numeri e figure, e dimostra che la funzione di ripartizione empirica converge a quella vera. Il Capitolo 2 trova le leggi delle statistiche di un campione normale, le leggi chi-quadrato, $t$ e $F$, e dà gli strumenti per i campioni grandi. La Parte II, Capitoli da 3 a 5, riguarda la stima: che cosa rende buono uno stimatore, il metodo della massima verosimiglianza e gli intervalli di confidenza. La Parte III, Capitoli da 6 a 9, riguarda l'inferenza: test e valori p, inferenza bayesiana, test dei ranghi e di permutazione, e bootstrap. La Parte IV, Capitoli da 10 a 12, riguarda i modelli lineari: regressione con i minimi quadrati, analisi della varianza e il modello lineare normale con i teoremi di Gauss-Markov e di Cochran.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ognuno porta a un gruppo di libri successivi.

- Il percorso essenziale, per un semestre: Capitoli da 1 a 6 e Capitolo 10.
- Il percorso di analisi dati: Capitoli 1, 2, 3, 5, 6, 9 e 10. Le Sezioni 5.5 e 5.6 usano il Capitolo 4, così saltale in questo percorso.
- Il percorso bayesiano: Capitoli da 1 a 4 e Capitolo 7.
- Il percorso non parametrico: Capitolo 1, Sezioni 6.1 e 6.2, e Capitoli 8 e 9.
- Il percorso sui modelli lineari: Capitolo 2 e Capitoli da 10 a 12.
- Il percorso verso P7, *Statistica matematica*: Capitoli da 2 a 7 e Capitolo 12.
