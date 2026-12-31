---
title: I dati come campione
source: content/P2-statistics/01-descriptive-statistics/01-desc-samples.md
source_hash: "b4228c20"
translator: agent
reviewed_by: ""
---

I dati sono numeri $x_1, \ldots, x_n$: dieci differenze di sonno, duecento conteggi di decessi, mille tempi di attesa. La statistica descrittiva li sintetizza. L'inferenza statistica, oggetto del resto di questo libro, li usa per dire qualcosa sul processo che li ha prodotti. Per farlo ci serve un modello che colleghi i numeri alla probabilità.

## Il modello

Consideriamo ogni numero $x_i$ come il valore di una variabile aleatoria $X_i$. Le variabili sono indipendenti e ognuna ha la stessa funzione di ripartizione $F$. La funzione $F$ è ignota e i dati sono la nostra unica informazione su di essa.

::: definition def:desc-iid-sample (campione i.i.d.)
Sia $F$ una funzione di ripartizione e $n \ge 1$. Un **campione i.i.d.** di dimensione $n$ da $F$ è una successione finita $X_1, \ldots, X_n$ di variabili aleatorie indipendenti su uno stesso spazio di probabilità, ognuna con funzione di ripartizione $F$. Le iniziali stanno per «i.i.d.». I dati $x_1, \ldots, x_n$ sono i valori $X_1(\omega), \ldots, X_n(\omega)$ per un dato esito $\omega$.
:::

::: lean def:desc-iid-sample
:::

Il libro segue una regola per le lettere. Le lettere maiuscole, come $X_i$ e $\overline{X}_n$, indicano variabili aleatorie. Le lettere minuscole, come $x_i$ e $\bar{x}$, indicano numeri: i dati, oppure una sintesi calcolata dai dati. Una statistica è una funzione del campione, come $T = t(X_1, \ldots, X_n)$, e il suo valore sui dati è il numero $t(x_1, \ldots, x_n)$. La media
$$ \overline{X}_n = \frac1n (X_1 + \cdots + X_n) $$
è la [[sample-mean|media campionaria]] di P1, e $\bar{x}$ è il suo valore sui dati.

Il modello non dice niente sull'ordine dei dati. Se permutiamo i numeri $x_1, \ldots, x_n$, otteniamo dati dello stesso modello con la stessa probabilità. Perciò una sintesi di un campione i.i.d. non deve dipendere dall'ordine. Ogni sintesi di questo capitolo è una funzione dei dati ordinati.

## La popolazione di S22

S22 ha descritto uno studio con una popolazione di $N$ persone e un campione casuale semplice di $n$ persone. Il modello qui sopra contiene quella situazione. Siano $v_1, \ldots, v_N$ i valori di una variabile nella popolazione e sia
$$ F(x) = \frac{1}{N} \cdot \#\{ j : v_j \le x \} $$
la frazione della popolazione con un valore al più $x$. Se estraiamo $n$ persone una dopo l'altra con reinserimento, ogni estrazione uniforme sulla popolazione, allora i valori $X_1, \ldots, X_n$ sono indipendenti e ognuno ha funzione di ripartizione $F$.

I parametri della popolazione diventano numeri calcolati da $F$. La media della popolazione è $\int x \, dF(x) = \frac1N \sum_j v_j$ e la mediana della popolazione è $F^{-1}(\frac12)$, con la [[quantile-function|funzione quantile]] di P1. Nel modello, una sintesi dei dati stima la stessa sintesi di $F$. La domanda di questo libro è quanto sia buona la stima.

## Gli insiemi di dati del libro

Il libro usa dati reali, copiati da una fonte indicata, e dati simulati, prodotti da un programma con un seme fisso. Il testo specifica di quale tipo sia ogni insieme di dati.

::: example ex:desc-sleep-data (I dati sul sonno)
Nel 1908 W. S. Gosset, che scriveva come Student, pubblicò una tabella di uno studio su due sonniferi in dieci pazienti [@student1908]. Per ogni paziente vi sono riportate le ore di sonno in più con ogni sonnifero, rispetto a notti senza sonnifero. Le differenze, secondo sonnifero meno primo, sono
$$ 1.2, \; 2.4, \; 1.3, \; 1.3, \; 0.0, \; 1.0, \; 1.8, \; 0.8, \; 4.6, \; 1.4 . $$
Le modelliamo come un campione i.i.d. di dimensione 10 da un'ignota $F$. I pazienti sono persone diverse, quindi l'indipendenza è plausibile. La domanda «il secondo sonnifero è migliore?» diventa una domanda su $F$: la sua media è positiva? Il Capitolo 5 risponde con il metodo dello stesso Student.
:::

::: example ex:desc-horse-kicks (I calci dei cavalli)
Ladislaus von Bortkiewicz contò i soldati della cavalleria prussiana uccisi dal calcio di un cavallo, per ognuno dei 10 corpi d'armata in ognuno dei 20 anni [@bortkiewicz1898]. In 109 dei 200 coppie corpo-anno nessuno morì, in 65 morì un soldato, in 22 due, in 3 tre e in 1 quattro. P1 usò questi conteggi per mostrare la legge di Poisson. Qui sono un campione i.i.d. di dimensione 200 da una legge su $\{0, 1, 2, \ldots\}$. La media è $\bar{x} = \frac{65 + 44 + 9 + 4}{200} = 0.61$.
:::

I dati simulati provengono dalla trasformazione con i quantili di P1 (@thm:quantile-transform). Se $U_1, \ldots, U_n$ sono indipendenti e uniformi su $(0, 1)$, allora $F^{-1}(U_1), \ldots, F^{-1}(U_n)$ è un campione i.i.d. da $F$. Un generatore di numeri pseudocasuali con un seme indicato produce gli stessi numeri a ogni esecuzione, così il lettore può rifare le figure. Con dati simulati conosciamo $F$ e possiamo vedere quanto una sintesi si discosta dal suo obiettivo.

## Che cosa suppone il modello

Il modello è un'assunzione sui dati e può non essere verificato. Due casi sono frequenti. I valori possono dipendere l'uno dall'altro, come le temperature di una città in giorni consecutivi. Oppure la legge può cambiare durante lo studio, come i tempi di un corridore che si stanca.

::: pitfall pit:desc-not-iid (I dati nel tempo sono raramente i.i.d.)
Una macchina riempie sacchi e un ispettore pesa un sacco ogni minuto per un'ora. I 60 pesi sembrano un campione, ma la macchina deriva durante il riscaldamento. Allora i pesi iniziali sono più bassi di quelli finali e pesi vicini sono tra loro simili. La media dei 60 pesi descrive comunque l'ora. Ma le barre d'errore dei capitoli successivi suppongono l'indipendenza, quindi qui sono troppo corte. Disegna i dati nell'ordine di raccolta prima di trattarli come un campione i.i.d.
:::

Il grafico dell'ordine è una prima verifica del modello. Per i dati sul sonno l'ordine è quello dei pazienti e non mostra alcuna tendenza.

::: check chk:desc-samples
1. Una classe di 30 alunni misura l'altezza di ogni alunno una volta. Puoi modellare le 30 altezze come un campione i.i.d.? Da quale $F$?
2. Estrai 5 carte da un mazzo di 52 e annotane i valori. I 5 valori sono un campione i.i.d.? Che cosa cambia se rimetti ogni carta nel mazzo prima dell'estrazione successiva?
3. Nei dati sui calci dei cavalli, quale statistica è la frazione di coppie corpo-anno senza decessi? Trovane il valore.
:::
