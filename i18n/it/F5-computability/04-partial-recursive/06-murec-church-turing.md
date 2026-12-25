---
title: "La tesi di Church-Turing"
source: content/F5-computability/04-partial-recursive/06-murec-church-turing.md
source_hash: "d54ee57e"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha iniziato con gli algoritmi in senso informale: liste finite di istruzioni che una persona poteva eseguire con matita e carta, passo dopo passo, senza intuito e senza fortuna. Poi ha definito le funzioni calcolabili tramite una macchina. La domanda rimasta aperta è se la definizione colga tutti gli algoritmi.

::: definition def:murec-church-turing (Tesi di Church-Turing) {lean="none: it is a thesis, not a mathematical statement"}
La **tesi di Church-Turing** afferma che una funzione parziale $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ è calcolabile da un algoritmo esattamente quando è calcolabile, cioè ricorsiva parziale, calcolabile da una macchina di Turing, o calcolabile da un programma a registri.
:::

Una delle due direzioni è un teorema in ogni senso: un programma a registri è un algoritmo, quindi ogni funzione calcolabile è calcolata da un algoritmo. L'altra direzione è la vera affermazione. Confronta una nozione precisa con una nozione informale, e una nozione informale non ha una definizione da cui dedurre risultati. Quindi la tesi non è un teorema. È un'analisi di un concetto, come lo è la definizione di funzione continua tramite $\varepsilon$ e $\delta$. Si accetta perché si adatta a ogni caso incontrato, e perché le ragioni a suo favore sono buone.

## Le evidenze

Le evidenze sono di tre tipi.

1. *L'accordo dei modelli.* Tra il 1934 e il 1937 quattro definizioni furono date da persone che lavoravano in modo indipendente. Due sono le funzioni ricorsive generali di Herbrand e Gödel [@godel1934], definite tramite sistemi di equazioni, e le funzioni λ-definibili di Church e Kleene [@church1936a]. Le altre sono le macchine di Turing [@turing1937] e i processi combinatori di Post [@post1936]. Kleene e Turing dimostrarono che le prime tre danno le stesse funzioni, e il modello di Post è vicino a quello di Turing. Modelli successivi, tra cui le macchine a registri di Minsky e di Shepherdson e Sturgis [@minsky1961; @shepherdson1963], diedero di nuovo la stessa classe, come mostra il @thm:murec-equivalence per tre di essi. La @fig:murec-thesis li disegna tutti.
2. *L'analisi di Turing.* Turing non partì da un formalismo. Partì da una persona che calcola con carta e matita. Sostenne che una tale persona può osservare solo un numero limitato di simboli alla volta, può trovarsi solo in un numero finito di stati mentali, e modifica solo ciò che è osservato [@turing1937]. Ciascuno di questi limiti è una proprietà dell'essere umano, non della macchina. Una macchina che li rispetta è la sua macchina. Questa è una ragione per cui la tesi è corretta, non solo per cui non è ancora fallita.
3. *Nessun controesempio.* Ogni algoritmo incontrato in matematica e in programmazione da allora è stato scritto come programma in uno di questi modelli. Ogni tentativo di aggiungere un passo più potente, come il nondeterminismo, i nastri multipli o l'accesso casuale alla memoria, è stato ricondotto ai modelli precedenti, come il Capitolo 2 ha fatto con i nastri multipli.

::: figure fig:murec-thesis {fig=f5-murec-thesis width=1.0}
I modelli di calcolo degli anni Trenta e successivi, con i rispettivi anni, che danno tutti la stessa classe di funzioni parziali. Le linee tratteggiate sono equivalenze dimostrate tramite compilatori. Kleene dimostrò quella per le funzioni ricorsive generali e le funzioni λ-definibili nel 1936, e Turing quella per le funzioni λ-definibili e le sue macchine nel 1937. Il Capitolo 2 e la @sec:murec-equivalence lo fanno per i modelli di questo volume. Ciascuna linea è un teorema; la tesi è il passo dalla casella centrale alla nozione informale di algoritmo.
:::

## Che cosa la tesi non è

La tesi è spesso enunciata in modo più forte, e le forme più forti sono affermazioni diverse.

- Riguarda le funzioni che un *algoritmo* calcola, una procedura che una persona potrebbe in principio eseguire. Non riguarda ciò che un dispositivo fisico può fare. Se ogni processo fisico possa essere simulato da una macchina di Turing è una questione di fisica, spesso chiamata tesi di Church-Turing fisica, ed è aperta.
- Non riguarda la velocità. I modelli del @thm:murec-equivalence si simulano a vicenda con una grande perdita di tempo, come mostra la tabella della @sec:murec-to-machines. L'affermazione che tutti concordino a meno di un polinomio nel tempo è una tesi diversa, e il Capitolo 14 vi ritorna.
- Non afferma che ogni funzione sia calcolabile. Il Capitolo 1 contò i programmi e trovò funzioni che nessun programma calcola, e il Capitolo 6 ne trova di naturali.
- Non dice nulla sulle menti. L'analisi di Turing riguarda una persona che segue regole, non una persona che pensa.

## I principi di Gandy

L'analisi di Turing riguarda una persona che lavora passo dopo passo. Una macchina può lavorare in parallelo, con molte parti che cambiano contemporaneamente, e Gandy si chiese cosa la limiti. Enunciò quattro principi per meccanismi discreti deterministici [@gandy1980]. In sintesi, uno stato ha una descrizione finita tramite un numero finito di parti, e le parti sono composte in un numero limitato di livelli. Uno stato è determinato dalle sue parti di dimensione limitata. Lo stato successivo di ciascuna parte dipende solo da un intorno limitato di essa, il che è la causalità locale. Dimostrò che un meccanismo che soddisfa i principi calcola solo funzioni calcolabili da una macchina di Turing. Quindi la tesi copre anche le macchine parallele, purché le loro parti siano finite e agiscano localmente.

Un automa cellulare è l'esempio più semplice. Una fila di celle, ciascuna $0$ o $1$, cambia tutta insieme, e il nuovo valore di ogni cella dipende dal suo valore e dalle sue due vicine. La @fig:murec-gandy mostra un passo della regola detta regola 110, che cambia ogni cella in parallelo. Cook dimostrò che questa regola può simulare qualsiasi macchina di Turing [@cook2004]. La sua simulazione richiede una fila infinita che ripete uno schema fisso ai due estremi, il che ha comunque una descrizione finita. Quindi la regola 110 calcola ogni funzione calcolabile e, poiché un passo su una tale fila è esso stesso calcolabile, nessuna altra, come dice il teorema di Gandy per tutti i meccanismi di questo tipo.

::: figure fig:murec-gandy {fig=f5-murec-gandy width=1.0}
Un passo della regola 110 su una fila di $16$ celle. In alto, la regola come tabella: ciascuno degli otto intorni di tre celle dà il nuovo valore della cella centrale. I bit $0, 1, 1, 0, 1, 1, 1, 0$ letti dall'intorno $111$ fino a $000$ scrivono $110$ in binario. In basso, una fila e la fila dopo un passo; ogni cella è aggiornata contemporaneamente dalle tre celle sopra di essa, con $0$ oltre gli estremi. La regola è locale e la fila è finita, come richiedono i principi di Gandy.
:::

## Come il volume usa la tesi

Una dimostrazione che una funzione è calcolabile dovrebbe, in senso stretto, fornire un programma. I programmi sono lunghi, e la @sec:murec-to-machines ha mostrato quanto. Quindi il resto del volume spesso descrive un algoritmo a parole, come una lista di passi su dati finiti, e afferma che la funzione è calcolabile *per la tesi*. Questa espressione significa: si può scrivere un programma a partire da questa descrizione, e il lettore può scriverlo con gli strumenti dei Capitoli da 1 a 4, macro e codifiche e minimizzazione. È una promessa che si può mantenere, non un appello alla fede. Quando il programma conta, il testo lo scrive, come fa il Capitolo 6 per il programma universale.

::: check chk:murec-church-turing
1. Quale direzione della tesi è un teorema, e perché?
2. La regola 110 manda $110$ in $1$ e $100$ in $0$. Usando la tabella della @fig:murec-gandy, calcola un passo della fila $0\,0\,0\,1\,0\,0\,0$, con $0$ oltre gli estremi.
3. Un testo afferma che una funzione è calcolabile «per la tesi». Che cosa bisogna fare per eliminare l'appello?
:::
