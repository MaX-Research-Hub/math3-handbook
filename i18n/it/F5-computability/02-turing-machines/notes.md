---
title: Note
source: content/F5-computability/02-turing-machines/notes.md
source_hash: "f4e25487"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo di Turing «On computable numbers, with an application to the Entscheidungsproblem» fu ricevuto nel maggio del 1936 e pubblicato alla fine di quell'anno, con una correzione nel 1937 [@turing1937]. Esso definiva le macchine, sosteneva nella Sezione 9 che esse catturano ogni calcolo eseguito da una persona, costruiva una macchina universale e dimostrava che nessuna macchina decide se una data macchina stampi mai il simbolo $0$. Church aveva raggiunto la stessa risposta al problema di Hilbert pochi mesi prima con il λ-calcolo, e Turing dimostrò in un'appendice che le due nozioni coincidono. L'operaio di Post dello stesso anno si muove tra caselle e le contrassegna, una macchina in tutti i sensi tranne nel nome [@post1936]. Gödel, che non aveva accettato la definizione di Church come definizione di tutti gli algoritmi, accettò l'analisi di Turing.

Le varianti della @sec:turm-variants furono studiate negli anni cinquanta e sessanta, quando le macchine con nastri multipli divennero il modello standard per il conteggio dei passi. Shannon mostrò nel 1956 che due simboli, o due stati, bastano per una macchina universale. Minsky dimostrò che due contatori bastano [@minsky1961], e Hennie dimostrò il limite inferiore quadratico per i palindromi su un nastro [@hennie1965]. Rabin e Scott studiarono gli automi finiti [@rabinscott1959], e loro e Shepherdson mostrarono indipendentemente che una testina che si muove in entrambe le direzioni ma non può scrivere non aggiunge nulla [@shepherdson1959].

Radó definì l'alacre castoro nel 1962 come esempio semplice di funzione che nessuna macchina calcola [@rado1962]. Lin risolse il caso $n = 3$ nella sua tesi del 1963 [@lin1965], e Brady risolse il caso $n = 4$ [@brady1983]. Marxen e Buntrock trovarono il campione con cinque stati nel 1989, e la collaborazione bbchallenge dimostrò nel 2024 che nessuna macchina con cinque stati dura di più [@bbchallenge2026].

## Dove porta questo capitolo

Il Capitolo 4 enuncia la tesi di Church-Turing, con il @thm:turm-equivalence come prima evidenza. Il Capitolo 6 costruisce una macchina di Turing universale, una macchina che esegue qualsiasi macchina a partire dalla sua tabella, dimostra che il problema dell'arresto è indecidibile e mostra che $\Sigma$ cresce più rapidamente di ogni funzione calcolabile. Il Capitolo 7 riduce il problema dell'arresto ad altri problemi, spesso mediante la codifica delle configurazioni della @def:turm-configuration. Il Capitolo 12 misura l'informazione in una parola tramite la lunghezza del programma più breve che la stampa. Il Capitolo 14 conta i passi con le macchine della @def:turm-multitape, e il quadrato del @thm:turm-multitape è il motivo per cui la classe P non dipende dal numero di nastri. Il teorema di Cook-Levin di D12 scrive il diagramma spazio-tempo di un'esecuzione come formula della logica proposizionale, una variabile per ogni cella, passo e simbolo.

## Altri libri

[@cutland1980, Capitolo 3] presenta le macchine di Turing e la loro equivalenza con la macchina a registri illimitati, al livello della @sec:turm-equivalence. [@minsky1967] tratta le macchine di Turing, le macchine universali e le macchine con due registri, con molti diagrammi. L'articolo di Turing [@turing1937] è lungo ma leggibile, con alcuni errori nella prima macchina universale che i lettori successivi correggerono.

Mathlib contiene diversi tipi di macchine di Turing nel namespace `Turing` [@mathlib2026]. `Turing.TM0.Machine` è una macchina con un nastro vicina alla @def:turm-machine, con `Turing.TM0.step` per un passo e `Turing.TM0.eval` per l'uscita di un'esecuzione. Il nastro è `Turing.Tape`, con le direzioni `Turing.Dir` e il lemma `Turing.Tape.move_left_right` dell'@exr:turm-lean. Macchine più ricche con più stack sono compilate in macchine più semplici, come nella @sec:turm-variants: `Turing.TM1to0.tr_eval` e `Turing.TM2to1.tr_eval` dicono che la macchina compilata ha la stessa uscita. `Turing.PartrecToTM2.tr_eval` compila le funzioni ricorsive parziali del Capitolo 4 in tali macchine, una forma del @thm:turm-simulates-regm.
