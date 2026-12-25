---
title: "Macchine di Turing"
source: content/F5-computability/02-turing-machines/index.md
source_hash: "5d42e3b9"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha definito un algoritmo come un programma a registri, e nulla in quella definizione mostra che catturi ogni algoritmo. Perché una macchina con $\mathrm{inc}$ e $\mathrm{dec}$ dovrebbe fare tutto ciò che una persona con carta e matita può fare? Nel 1936 Turing rispose a una domanda di questo tipo partendo dall'altro capo. Ha osservato una persona che calcola, ha ridotto il lavoro ai suoi passi più elementari e ha trovato una macchina che compie gli stessi passi. La @fig:turm-opening mostra la sua macchina che aggiunge $1$ al numero $1011$ in binario, un passo per riga.

::: figure fig:turm-opening {fig=f5-turm-opening width=1.0}
L'esecuzione della macchina Succ della @prop:turm-binary-successor sull'ingresso $1011$, il numero undici in binario. Ogni riga è il nastro dopo un passo in più, con il tempo che scorre verso il basso; la cella incorniciata è sotto la testina e lo stato è a destra. La macchina cammina verso destra fino alla fine dell'ingresso, aggiunge $1$ da destra con un riporto e poi torna indietro. Dopo $10$ passi il nastro contiene $1100$, dodici.
:::

Questo capitolo definisce la macchina di Turing e le sue esecuzioni, e mostra che la macchina calcola le stesse funzioni parziali della macchina a registri del Capitolo 1. La prima sezione espone il ragionamento di Turing secondo cui la sua macchina può fare tutto ciò che una persona può fare seguendo regole. Le due sezioni successive definiscono la macchina, le sue configurazioni e le funzioni che calcola. Si fanno eseguire macchine per il successore, per la copia e per i palindromi, con il diagramma spazio-tempo come rappresentazione di un'esecuzione. La quarta sezione aggiunge nastri, testine e simboli, e mostra che nessuno di questi aumenta la potenza, al costo di al massimo un quadrato in tempo. La quinta compila programmi a registri in macchine di Turing e macchine di Turing in programmi a registri. La sesta, un collegamento con D2, mostra che un automa finito è una macchina di Turing la cui testina si muove solo verso destra. L'ultima sezione fa eseguire tutte le piccole macchine su un nastro vuoto e incontra l'alacre castoro, una funzione che cresce troppo in fretta per qualsiasi macchina. Il pacchetto Go `examples/F5/tm` esegue ogni macchina del capitolo, stampa le sue configurazioni e i suoi diagrammi spazio-tempo, e conta i suoi passi, così che ogni numero nel testo possa essere verificato direttamente.

## Obiettivi

Dopo questo capitolo sei in grado di:

- esporre i passi dell'analisi di Turing di una persona che calcola, e dire che cosa contribuisce ogni passo alla definizione della macchina;
- far eseguire una macchina di Turing a mano, scrivere le sue configurazioni come $u\,q\,v$ e disegnare il suo diagramma spazio-tempo;
- scrivere macchine di Turing per il successore in binario, per copiare una stringa e per i palindromi, e contarne i passi;
- simulare una macchina con più nastri mediante una macchina con un solo nastro, con il limite sul numero di passi, e spiegare perché un nastro unidirezionale e due simboli bastano;
- compilare un programma a registri in una macchina di Turing e una macchina di Turing in un programma a registri, e dimostrare che entrambi i modelli calcolano le stesse funzioni parziali;
- vedere un automa finito come una macchina di Turing che si muove solo verso destra, e dimostrare che i palindromi sono decidibili ma non regolari;
- definire le funzioni dell'alacre castoro $\Sigma(n)$ e $S(n)$, e limitarle per $n \le 3$ mediante una ricerca su tutte le macchine.

## Prerequisiti

Dal Capitolo 1 servono le macchine a registri e i programmi (@def:rgm-program), le configurazioni e le esecuzioni (@def:rgm-configuration), le funzioni parziali e le funzioni calcolabili (@def:rgm-partial-function, @def:rgm-computable), le macro della @sec:rgm-macros e gli insiemi decidibili (@def:rgm-decidable). Da F1 servono funzioni, induzione e il principio dei cassetti. Le parole su un alfabeto e le loro lunghezze sono usate come in F2. La macchina di Turing di D12 (@def:npc-turing-machine) e l'automa finito di D2 (@def:tfm-automaton) appaiono accanto alle macchine di questo capitolo, e il capitolo richiama ciò che prende da essi.
