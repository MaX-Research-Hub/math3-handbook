---
title: L'arresto nella pratica
source: content/F5-computability/06-halting-problem/07-halt-practice.md
source_hash: "ffb4915c"
translator: agent
reviewed_by: ""
---

I programmatori incontrano il problema dell'arresto ogni giorno, in una forma più debole. Un compilatore vorrebbe segnalare un ciclo che non termina mai, e un assistente di dimostrazione deve sapere che una definizione ricorsiva definisce una funzione totale. Il @thm:halt-halting dice che nessuna delle due cose si può fare esattamente per tutti i programmi. Quello che gli strumenti fanno è rispondere per alcuni programmi e rifiutare o lasciare aperti gli altri.

## Regole sulla forma

Il primo modo è una regola sulla forma del codice, che lo strumento verifica senza eseguirlo. Go rifiuta una funzione il cui corpo può raggiungere la fine senza un `return`. La specifica del linguaggio decide questo dalla forma delle istruzioni: un ciclo `for` senza condizione e senza `break` conta come tale, e un `if` con un `return` in entrambi i rami conta anch'esso. La regola è sicura ma incompleta: rifiuta `for i := 0; i < 1; i++ { return i }` alla fine di un corpo, anche se quel ciclo raggiunge sempre il `return`. Nessuna regola potrebbe essere sicura e completa, dato che deciderebbe se la fine di un corpo viene raggiunta dopo un qualsiasi programma posto davanti ad essa.

## Verificatori di terminazione

Il secondo modo è una dimostrazione. Lean accetta una definizione ricorsiva quando la ricorsione è strutturale, cioè ogni chiamata è fatta su una parte dell'argomento, oppure quando la definizione indica una misura con `termination_by` che decresce a ogni chiamata. La decrescita deve essere dimostrata, dall'automazione di Lean o dall'utente con `decreasing_by`. Una definizione per cui non viene fornita una dimostrazione può essere marcata `partial def`, se il suo tipo di risultato ha un elemento. Lean la compila ed la esegue, ma tratta la funzione come una costante opaca: nessun teorema può svolgerla, dato che l'equazione $f(n) = f(n) + 1$ di una funzione che non si ferma mai dimostrerebbe $0 = 1$.

Dimostratori di terminazione come AProVE cercano da soli tali misure [@giesl2017]. La risposta è «sì» con una dimostrazione, «no» con un'esecuzione che non termina, oppure «forse». Per il @thm:halt-halting la terza risposta non si può eliminare, e un dimostratore migliore è quello che la dà meno spesso.

## Un programma, un problema aperto

Il problema dell'arresto riguarda tutti i programmi. Un singolo programma può essere altrettanto difficile. Prendi la funzione di Collatz, che manda un $n$ pari a $n / 2$ e un $n$ dispari a $3n + 1$, e il programma che la itera da $n$ finché raggiunge $1$. Chiedersi se questo programma si ferma per ogni $n \ge 1$ è il problema di Collatz, aperto dagli anni trenta [@lagarias1985]. L'insieme di arresto di questo singolo programma è $\{ n : n \ge 1 \}$ oppure no, e nessuno lo sa.

La @fig:halt-collatz mostra le esecuzioni per $n \le 1000$. Tutte si fermano, e i calcolatori hanno verificato valori di $n$ molto più grandi. Ma una verifica di un numero finito di ingressi non dimostra nulla sul resto, come mostra l'alacre castoro: alcuni programmi si fermano solo dopo più passi di qualsiasi funzione calcolabile della loro dimensione. Conway ha dimostrato che i problemi dello stesso tipo, con $n$ mandato da una regola che dipende da $n$ modulo un numero fisso, sono indecidibili come classe [@lagarias1985]. Quindi non esiste un metodo generale, e ogni funzione è un problema a sé.

::: figure fig:halt-collatz {fig=f5-halt-collatz width=0.9}
Il numero di passi della funzione di Collatz da $n$ a $1$, per $n = 1, \dots, 1000$. Ogni punto è un'esecuzione che si ferma. Il numero massimo di passi è $178$, a $n = 871$. L'esecuzione da $27$ richiede $111$ passi e lungo il percorso sale fino a $9232$.
:::

::: check chk:halt-practice
1. Segui la funzione di Collatz da $n = 6$ a $1$. Quanti passi servono?
2. Una funzione `f(n)` in Go fa un ciclo mentre `n > 0` e pone `n = n - 1` nel corpo, poi restituisce `0`. Si ferma per ogni ingresso? Indica una misura che un verificatore di terminazione potrebbe usare.
3. Perché un assistente di dimostrazione non può accettare ogni definizione che l'utente afferma terminante, senza una dimostrazione?
:::
