---
title: Riepilogo
source: content/F5-computability/04-partial-recursive/summary.md
source_hash: "51f31f5a"
translator: agent
reviewed_by: ""
---

- La minimizzazione $\mu y \, [\, f(x, y) = 0 \,]$ è il più piccolo $y$ tale che $f(x, y) = 0$, purché ogni valore precedente sia definito. Non è definita quando non esiste alcun $y$ con questa proprietà e quando la ricerca incontra prima un valore non definito (@def:murec-minimization, @fig:murec-search). Una ricerca che saltasse i valori non definiti deciderebbe il problema dell'arresto.
- Le funzioni ricorsive parziali si costruiscono dalle funzioni iniziali mediante composizione, ricorsione primitiva e minimizzazione, con i domini della @prop:murec-composition-partial (@def:murec-partial-recursive). Quelle totali sono le funzioni ricorsive totali, una classe più ampia delle funzioni ricorsive primitive, poiché contiene la funzione di Ackermann-Péter (@def:murec-total-recursive). Le inverse delle funzioni crescenti e le ricerche di controesempi sono esempi (@prop:murec-inverse, @eq:murec-goldbach). Un valutatore con un budget di chiamate restituisce il valore oppure «non definito finora», e nessun budget permette di distinguere i due casi (@alg:murec-eval).
- Un compilatore trasforma ogni termine in un programma a registri: la composizione in chiamate, la ricorsione in un ciclo con contatore, la minimizzazione in un ciclo che verifica se il valore è $0$ (@alg:murec-compile, @thm:murec-recursive-computable, @fig:murec-compile). I programmi sono corretti e lunghi.
- Le configurazioni e le esecuzioni dei programmi a registri sono codificate da numeri (@eq:murec-config-code, @fig:murec-coding). Un passo è ricorsivo primitivo (@lem:murec-set, @thm:murec-step-primitive), così pure il predicato $T_k(e, x, s)$ di Kleene, «$s$ è l'esecuzione terminante di $P_e$ su $x$», insieme alla funzione di uscita $U$ (@def:murec-t-predicate, @alg:murec-t-predicate, @fig:murec-t-predicate).
- Forma normale di Kleene: $\varphi^{(k)}_e(x) \simeq U(\mu s \, [\, T_k(e, x, s) \,])$, quindi ogni funzione calcolabile è ricorsiva parziale, e basta una singola ricerca (@thm:murec-normal-form, @fig:murec-normal-form, @prop:murec-one-mu).
- Le macchine a registri, le macchine di Turing e le funzioni ricorsive parziali calcolano le stesse funzioni parziali (@thm:murec-equivalence, @fig:murec-opening). I codici trasportano il risultato a stringhe, interi e liste (@prop:murec-strings).
- La tesi di Church-Turing afferma che queste sono le funzioni che un algoritmo calcola (@def:murec-church-turing). Si fonda sull'accordo tra i modelli, sull'analisi di Turing e sui principi di Gandy (@fig:murec-thesis, @fig:murec-gandy). Non dice nulla sulla fisica né sulla velocità, e il volume la usa come promessa che qualcuno possa scrivere un programma.
- Mathlib ha la stessa teoria: `Nat.rfind`, `Nat.Partrec`, i codici `Nat.Partrec.Code` con `eval`, e il valutatore con un budget `evaln`, che è ricorsivo primitivo (@fig:murec-code-tree).

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mu y \, [\, f(x, y) = 0 \,]$ | il più piccolo $y$ tale che $f(x, y) = 0$ e $f(x, z)$ è definito per ogni $z < y$, non definito se non ne esiste nessuno | @sec:murec-minimization |
| $\operatorname{Mu}(f)$ | il termine per la minimizzazione di $f$ | @sec:murec-partial |
| $\ulcorner c \urcorner$ | il codice di una configurazione $c$ di un programma a registri | @sec:murec-from-machines |
| $\operatorname{set}(z, i, a)$ | il codice $z$ con la sua $i$-esima voce sostituita da $a$ | @sec:murec-from-machines |
| $\operatorname{rep}(v, n)$ | il codice di $n$ copie di $v$ | @sec:murec-from-machines |
| $\operatorname{init}_k(e, x)$ | il codice della prima configurazione dell'esecuzione del programma $e$ su $x$ | @sec:murec-from-machines |
| $\operatorname{step}(e, c)$ | il codice della configurazione successiva a quella di codice $c$ | @sec:murec-from-machines |
| $\operatorname{Halt}(e, c)$ | la configurazione di codice $c$ è in arresto | @sec:murec-from-machines |
| $T_k(e, x, s)$ | predicato T di Kleene: $s$ codifica l'esecuzione terminante del programma $e$ sui $k$ argomenti $x$ | @sec:murec-from-machines |
| $U(s)$ | la funzione di uscita, il contenuto di $R_0$ nell'ultima configurazione codificata in $s$ | @sec:murec-from-machines |
| $\zeta(n)$ | il codice dell'intero $n$, $2n$ per $n \ge 0$ e $-2n - 1$ per $n < 0$ | @sec:murec-equivalence |
