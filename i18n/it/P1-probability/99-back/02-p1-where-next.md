---
title: Dove continuare
source: content/P1-probability/99-back/02-p1-where-next.md
source_hash: "6c79bf26"
translator: agent
reviewed_by: ""
---

Ora sai descrivere un esperimento casuale con uno spazio di probabilità e calcolare con variabili aleatorie, le loro distribuzioni, i loro valori attesi e i loro valori attesi condizionati. Sai maggiorare le code con le disuguaglianze di Markov, Chebyshev, Chernoff e Hoeffding. Sai dimostrare la legge debole dei grandi numeri e il teorema del limite centrale per variabili con una funzione generatrice dei momenti. Sai trovare la distribuzione stazionaria di una catena di Markov e sai scrivere una simulazione e dare l'errore della sua stima. Da qui partono diverse strade. P2, P3 e D12 sono già scritti, mentre P5, C9 e T20 saranno scritti più avanti.

## P2 Introduzione alla statistica

Questo libro parte da un modello e calcola come appariranno i dati. P2 va nella direzione opposta: parte dai dati e chiede quale modello li ha prodotti. Usa le distribuzioni dei Capitoli 5 e 6, con la distribuzione chi-quadrato della Sezione 6.5, il valore atteso e le disuguaglianze del Capitolo 4, e il valore atteso condizionato del Capitolo 8. I suoi intervalli di confidenza derivano dal teorema del limite centrale del Capitolo 11, e il suo bootstrap usa la legge forte della Sezione 10.4 e la maggiorazione di Berry e Esseen della Sezione 11.8. I suoi test di permutazione usano le stime Monte Carlo della Sezione 13.6. Il suo traguardo è il modello lineare normale, con i teoremi di Gauss e Markov e di Cochran, che danno la distribuzione esatta della statistica F. Richiede anche N2 Analisi in più variabili e A2 Algebra lineare avanzata.

## P3 Teoria della probabilità

Questo libro dimostra i suoi teoremi generali in casi particolari, come distribuzioni discrete, distribuzioni con densità o variabili con un quarto momento. Dice dove si trova la dimostrazione generale. P3 dà quelle dimostrazioni con la teoria della misura. Dimostra la legge forte per ogni distribuzione con valore atteso, e il teorema del limite centrale sotto la condizione di Lindeberg con le funzioni caratteristiche. Dimostra che esiste il valore atteso condizionato rispetto a una σ-algebra della Sezione 8.6, e lo usa per costruire le martingale. Il suo traguardo è il teorema di convergenza delle martingale di Doob. P3 cita sezioni di tutte e quattro le parti di questo libro, dall'insieme di Vitali della Sezione 1.8 alla convergenza delle catene di Markov della Sezione 12.7. Richiede anche N6 Misura.

## D12 Algoritmi

D12 chiede quanto in fretta si può risolvere un problema, e dimostra le sue risposte. Questo libro è il suo unico prerequisito. Il tempo di esecuzione atteso di un algoritmo randomizzato, come il quicksort con un pivot casuale o una tabella hash, è un valore atteso, e D12 lo calcola con le indicatrici e la linearità della Sezione 4.4. Il suo traguardo è il teorema di Cook e Levin: la soddisfacibilità di formule booleane è NP-completa. Usa anche D1, soprattutto i Capitoli da 9 a 13, 15 e 16, e questo libro dà per scontato D1.

## P5 Teoria dell'informazione

P5 misurerà l'informazione con l'entropia. L'entropia di una distribuzione è un valore atteso nel senso del Capitolo 4, e gli insiemi tipici di un messaggio lungo derivano dalla legge debole della Sezione 10.2. Il suo traguardo sarà il teorema della codifica del canale di Shannon: ogni velocità minore della capacità di un canale con rumore si può raggiungere con una probabilità d'errore che tende a 0, e nessuna velocità maggiore. Richiederà anche N3 Analisi reale.

## C9 Crittografia

C9 enuncerà la sicurezza di un cifrario come un teorema: violare lo schema è difficile almeno quanto risolvere un problema noto e difficile. Le probabilità di indovinare e di distinguere due distribuzioni sono le probabilità condizionate del Capitolo 2, e il rumore negli schemi basati sui reticoli ha una distribuzione vicina alla normale del Capitolo 6. Il suo traguardo sarà lo schema di crittografia di Regev basato sul problema *learning with errors* (apprendimento con errori), sicuro perché certi problemi sui reticoli sono difficili nel caso peggiore. Richiederà anche T4 Curve ellittiche.

## T20 Statistica aritmetica

T20 studierà medie di oggetti aritmetici, come il rango medio di una curva ellittica o la frequenza con cui un gruppo delle classi è divisibile per 3. Il suo traguardo sarà il teorema di Bhargava e Shankar: la dimensione media del gruppo di Selmer 2 di una curva ellittica su $\mathbb{Q}$ è 3, quindi il rango medio è minore di 1.5. È un libro a livello di ricerca, e richiederà anche T16 Aritmetica delle curve ellittiche.

## Accanto a questo libro

N6 Misura costruisce l'integrale di Lebesgue, ed è già scritto. Undici sue sezioni sono collegamenti a questo libro. Scrivono le probabilità, le variabili aleatorie e i valori attesi di questo libro nel linguaggio della misura. Una di queste, la Sezione 7.8 di N6, dimostra la legge forte per ogni distribuzione con valore atteso. A1 Algebra lineare continua le Sezioni 8.5 e 12.2: un valore atteso condizionato è una proiezione ortogonale, e una distribuzione stazionaria è un autovettore di una matrice.

## Oltre

Alcuni libri usano questo libro attraverso P2 o P3. D4 Metodo probabilistico è già scritto. Dimostra che un oggetto esiste scegliendone uno a caso. Usa il primo e il secondo momento del Capitolo 4, i lemmi di Borel e Cantelli della Sezione 2.5 e le maggiorazioni della Sezione 10.3. Richiede D3 Teoria dei grafi e P3. C5 Analisi dei dati è già scritto, e richiede P2. P4 Processi stocastici continuerà il Capitolo 12 dopo P3, fino al teorema di Donsker, che afferma che una passeggiata aleatoria riscalata converge in distribuzione al moto browniano.

## Libri

Grimmett e Stirzaker, Probability and Random Processes, tratta gli stessi argomenti e continua con martingale e processi [@grimmett2020]. Blitzstein e Hwang, Introduction to Probability, ha molti altri esempi svolti e storie [@blitzstein2019]. Il primo volume di Feller è il testo classico sulla probabilità discreta [@feller1968]. Grinstead e Snell, Introduction to Probability, contiene molte simulazioni [@grinstead1997]. Norris, Markov Chains, continua il Capitolo 12 [@norris1997], e Levin, Peres e Wilmer, Markov Chains and Mixing Times, studia quanto in fretta una catena converge [@levin2017]. Billingsley, Probability and Measure, unisce gli argomenti di questo libro e di N6 [@billingsley1995].
