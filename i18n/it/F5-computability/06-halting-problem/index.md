---
title: "Macchine universali e problema dell'arresto"
source: content/F5-computability/06-halting-problem/index.md
source_hash: "9e168148"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha numerato i programmi e il Capitolo 4 ha codificato le loro esecuzioni con dei numeri. Questo capitolo trasforma questi codici in due risultati. Il primo è positivo: un solo programma, il programma universale, esegue ogni programma a partire dal suo numero, quindi una sola macchina svolge il lavoro di tutte. Il secondo è negativo: nessun programma decide se un dato programma si ferma su un dato ingresso. Entrambi derivano dalla stessa idea, un programma che legge programmi come dati, e la @fig:halt-opening mostra come il secondo segua dal ragionamento diagonale di Cantor.

::: figure fig:halt-opening {fig=f5-halt-opening width=1.0}
La tabella dell'arresto. Per dodici numeri $e$ e gli stessi dodici numeri $x$, la cella nella riga $e$ e colonna $x$ è piena quando $P_e$ si ferma su $x$ ed è vuota quando l'esecuzione non termina mai. Le celle con $x = e$ formano la diagonale e sono incorniciate. La riga $D$ in basso è piena esattamente dove la diagonale è vuota. Un programma $D$ che si ferma su $e$ esattamente quando la cella $(e, e)$ è vuota differisce da ogni riga, in ogni tabella di questo tipo, quindi non è nessun $P_e$. Questa è la dimostrazione del @thm:halt-halting.
:::

Il pacchetto Go `examples/F5/univ` contiene il programma universale, il trasformatore s-m-n e l'esecuzione intrecciata, così che ogni traccia del capitolo possa essere rieseguita con il pacchetto.

## Obiettivi

Dopo questo capitolo saprai:

- trovare il numero di un programma breve e il programma di un numero, e produrre molti indici di una funzione;
- spiegare come il programma universale esegue un programma a partire dal suo numero, e seguirne la traccia;
- enunciare e dimostrare il teorema s-m-n, e usarlo per costruire programmi da programmi;
- dimostrare che il problema dell'arresto è indecidibile, sia per $K$ sia per le coppie;
- dimostrare che la funzione dell'alacre castoro prima o poi supera ogni funzione calcolabile totale;
- elencare gli ingressi su cui un programma si ferma con l'esecuzione intrecciata, e dire perché l'ordine ovvio non funziona.

## Prerequisiti

Dal Capitolo 1 servono la numerazione dei programmi $P_e$ e $\varphi_e$ (@prop:rgm-numbering), le macro (@prop:rgm-macro) e il ragionamento diagonale del @thm:rgm-uncomputable-exists. Dal Capitolo 2 servono le funzioni calcolabili sulle parole (@def:turm-computable), il @thm:turm-equivalence, le funzioni dell'alacre castoro (@def:turm-busy-beaver) e @exr:turm-two-symbols-proof. Dal Capitolo 3 servono le regole di chiusura (@thm:prec-closure) e la codifica delle sequenze (@prop:prec-coding). Dal Capitolo 4 servono la forma normale di Kleene (@thm:murec-normal-form), la funzione passo (@thm:murec-step-primitive) e il @thm:murec-recursive-computable.
