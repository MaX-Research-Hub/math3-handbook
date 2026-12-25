---
title: "Che cos'è un algoritmo: macchine a registri"
source: content/F5-computability/01-register-machines/index.md
source_hash: "be05b7ae"
translator: agent
reviewed_by: ""
---

Il metodo di Euclide trova il massimo comun divisore di due numeri qualsiasi, e le tavole di verità di F2 decidono se una formula della logica proposizionale è una tautologia. Nel 1928 Hilbert chiese un metodo analogo per tutta la logica del primo ordine: un metodo che prende una formula e decide, in un numero finito di passi, se è valida. Church e Turing risposero nel 1936 che non esiste. Ma «non esiste un metodo» è un enunciato su tutti i metodi, e per dimostrarlo serve una definizione esatta di metodo. Che definizione dovrebbe essere? La @fig:rgm-opening mostra all'opera la risposta di questo capitolo: una macchina con pochi registri che contengono numeri, e un programma di sette istruzioni che somma i numeri $3$ e $2$.

::: figure fig:rgm-opening {fig=f5-rgm-opening width=1.0}
Il programma Add della @prop:rgm-add, e la sua esecuzione in ingresso $3, 2$. Ogni riga è una configurazione: il passo $t$, il numero $\ell$ dell'istruzione successiva e i registri $R_0$, $R_1$, $R_2$. Una cella in ombra è un registro che l'ultimo passo ha modificato. Dopo $17$ passi la macchina raggiunge l'istruzione halt, con $5 = 3 + 2$ in $R_0$.
:::

Questo capitolo costruisce il primo modello di calcolo del volume, la macchina a registri. Un programma è un elenco numerato di tre tipi di istruzioni: aggiungere $1$ a un registro, sottrarre $1$ da un registro oppure saltare se contiene $0$, e fermarsi. Un programma calcola una funzione parziale, cioè una funzione che può essere indefinita dove il programma gira all'infinito. Con macro per copiare e per chiamare altri programmi, la macchina calcola somme, prodotti, quozienti e resti come a scuola. Con codici per coppie, successioni finite e stringhe, i numeri sono tutti i dati di cui ha bisogno. Un insieme è decidibile quando un programma calcola la sua funzione indicatrice. L'ultima sezione conta: i programmi sono numerabili e le funzioni sono più che numerabili, quindi la maggior parte delle funzioni non è calcolabile, e un ragionamento diagonale ne indica una. Il pacchetto Go `examples/F5/regm` esegue ogni programma del capitolo e stampa le sue tracce, così che si possa verificare personalmente ogni numero nel testo.

## Obiettivi

Dopo questo capitolo saprai:

- spiegare che cosa deve dare una definizione esatta di algoritmo, e perché serve per dimostrare che un problema non ha algoritmo;
- eseguire a mano un programma a registri, scrivere le sue configurazioni come traccia e dire quando una esecuzione si ferma o si ripete;
- dire quando un programma calcola una funzione parziale, e scrivere programmi per addizione, moltiplicazione, sottrazione troncata e divisione con resto, indicando il loro numero di passi;
- usare le macro goto, clear, copy e call, ed espanderle in istruzioni elementari;
- codificare con numeri coppie, successioni finite e stringhe, e calcolare con programmi i codici e le loro parti;
- dimostrare che gli insiemi decidibili sono chiusi per complemento, unione e intersezione;
- numerare i programmi, e dimostrare con un conteggio e con un ragionamento diagonale che alcune funzioni non sono calcolabili.

## Prerequisiti

Da F1 servono funzioni, successioni e induzione, gli insiemi numerabili e l'accoppiamento $\pi(m, n) = T(m + n) + n$ (@prop:card-pairing), le successioni finite di un insieme numerabile (@prop:card-finite-sequences) e il ragionamento diagonale di Cantor (@thm:cantor-diagonal). Da F2 servono le tavole di verità della logica proposizionale (@alg:plf-truth-table), i numeri di Gödel delle stringhe (@def:inc-godel-number) e le parole informali «decidibile» ed «enumerabile» della fine del Capitolo 11, con il teorema di Church (@cor:inc-church). Nient'altro di F2 è usato in questo capitolo.
