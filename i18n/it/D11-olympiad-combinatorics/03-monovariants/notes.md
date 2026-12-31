---
title: Note
source: content/D11-olympiad-combinatorics/03-monovariants/notes.md
source_hash: "4834964b"
translator: agent
reviewed_by: ""
---

## Storia

Il pentagono era il Problema 3 delle XXVII Olimpiadi Internazionali di Matematica, tenutesi a Varsavia nel 1986 [@imo1986]. È uno dei problemi più noti sui monovarianti. Molte soluzioni sono state pubblicate da allora, e i due monovarianti di questo capitolo, la somma dei quadrati della Sezione 2 e la somma sugli archi dell'@exr:mono-ngon, sono i due più comuni.

J. H. Conway ideò il rompicapo dei soldati e la sua dimostrazione con il rapporto aureo nel 1961. Il rompicapo apparve per la prima volta a stampa nella prima edizione di Winning Ways nel 1982, e la seconda edizione lo include nel capitolo sul solitario a pioli [@berlekamp2004, Capitolo 23]. Il peso $x^d$ è un esempio di quello che i giocatori di solitario a pioli chiamano una funzione pagoda: un peso sulla scacchiera che nessun salto può aumentare.

I problemi delle monete sono recenti. La Banca di Bath era il Problema 5 alle LX Olimpiadi, a Bath nel 2019 [@imo2019], e la Banca di Oslo era il Problema 1 alle LXIII Olimpiadi, a Oslo nel 2022 [@imo2022]. Ogni città ospitante ha dato il proprio nome alla banca.

Il solitario bulgaro apparve per la prima volta sulla rivista russa Kvant nel 1980. H. Eriksson gli diede il nome. J. Brandt trovò tutti i cicli per ogni numero di carte, e dimostrò che per $n = 1 + 2 + \dots + k$ l'unico ciclo è la partizione fissa $k, k - 1, \dots, 1$ [@brandt1982]. M. Gardner rese il gioco ampiamente noto nella sua rubrica su Scientific American nell'agosto 1983. Chiese il numero massimo di mosse prima che si raggiunga la partizione fissa, e la risposta, $k^2 - k$, fu dimostrata nei pochi anni successivi.

## Dove porta

Il principio dell'estremo del Capitolo 4 è un ragionamento con un monovariante letto al contrario. Invece di far procedere un processo finché una quantità smette di calare, si prende uno stato in cui la quantità è già minima, e si dimostra che una mossa la ridurrebbe ulteriormente. Molte dimostrazioni del Capitolo 4 possono essere esposte in entrambi i modi. I giochi del Capitolo 12 usano i monovarianti per dimostrare che un gioco termina, che è il primo passo prima di poter dire chi vince.

Nell'informatica, un monovariante che dimostra che un ciclo termina si chiama variante o funzione di rango, e dimostrare che un programma si ferma è una parte importante della verifica dei programmi. L'ordine lessicografico della Sezione 4 è lo strumento standard per i programmi con cicli annidati. Le liste di lunghezza fissata sono il primo passo verso i numeri ordinali della teoria degli insiemi. Gli ordinali dimostrano che alcuni processi terminano anche quando nessuna lista di numeri naturali lo fa.

In fisica, una quantità che un sistema può solo ridurre è un'energia o un'entropia, e i potenziali della Sezione 3 prendono in prestito la parola. La teoria dei grafi usa la stessa idea nel chip firing, dove i gettoni si muovono lungo gli archi di un grafo e un peso sui vertici dimostra che il processo si ferma.

## Altri libri

[@engel1998] contiene molti problemi con monovarianti nel suo primo capitolo, sul principio di invarianza. [@zeitz2017] tratta i monovarianti insieme agli invarianti, al livello di questo capitolo. [@berlekamp2004] racconta tutta la storia dei soldati di Conway, con gli eserciti per le righe da 1 a 4.
