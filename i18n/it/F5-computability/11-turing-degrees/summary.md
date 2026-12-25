---
title: Riepilogo
source: content/F5-computability/11-turing-degrees/summary.md
source_hash: "17501205"
translator: agent
reviewed_by: ""
---

- Gli insiemi che si riducono l'uno all'altro formano un grado. Gli m-gradi sono parzialmente ordinati, il join $A \oplus B$ dà l'estremo superiore, e $\deg_m(K)$ è il più grande m-grado r.e. (@def:tdeg-m-degree, @prop:tdeg-m-order).
- Un insieme creativo è un insieme r.e. il cui complementare è produttivo. $K$ e i teoremi di una teoria r.e. coerente che contiene $\mathsf{Q}$ sono creativi (@def:tdeg-creative, @prop:tdeg-k-creative, @prop:tdeg-theory-creative).
- Myhill: gli insiemi creativi sono $1$-completi, e gli insiemi $1$-equivalenti sono isomorfi in modo calcolabile, con un procedimento «avanti e indietro». Quindi ogni insieme creativo è una copia di $K$ (@thm:tdeg-myhill-creative, @thm:tdeg-myhill-isomorphism, @prop:tdeg-creative-iso).
- L'insieme semplice di Post è r.e., indecidibile e non creativo (@alg:tdeg-simple, @thm:tdeg-post-simple, @prop:tdeg-simple-not-creative).
- I gradi di Turing hanno un elemento minimo $\mathbf{0}$, join e salto. Ogni grado è numerabile, e ce ne sono più che numerabili (@def:tdeg-turing-degree, @prop:tdeg-uncountable).
- Kleene e Post: estensioni finite con oracolo $\emptyset'$ costruiscono gradi incomparabili sotto $\mathbf{0}'$ (@thm:tdeg-kleene-post, @alg:tdeg-kleene-post).
- Friedberg e Muchnik: una costruzione con priorità a danneggiamento finito produce gradi r.e. incomparabili, e questo risponde al problema di Post (@thm:tdeg-friedberg-muchnik, @alg:tdeg-friedberg-muchnik, @prop:tdeg-finite-injury).
- I gradi r.e. sono densi, ogni grado r.e. sopra $\mathbf{0}$ si spezza, ed esistono coppie minime (@thm:tdeg-sacks, @thm:tdeg-minimal-pair).

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $A \equiv_m B$ | $A \le_m B$ e $B \le_m A$, m-equivalenza | @sec:tdeg-m-degrees |
| $A \equiv_1 B$ | $A \le_1 B$ e $B \le_1 A$ | @sec:tdeg-m-degrees |
| $\deg_m(A)$ | l'm-grado di $A$ | @sec:tdeg-m-degrees |
| $A \oplus B$ | il join, $\{ 2x : x \in A \} \cup \{ 2x + 1 : x \in B \}$ | @sec:tdeg-m-degrees |
| $\mathrm{Thm}_T$ | i codici dei teoremi di $T$ | @sec:tdeg-creative |
| $W_{e, s}$ | gli $x < s$ su cui $P_e$ si ferma entro $s$ passi | @sec:tdeg-simple |
| $\deg(A)$ | il grado di Turing di $A$ | @sec:tdeg-degrees |
| $\mathbf{0}$, $\mathbf{0}'$ | i gradi di $\emptyset$ e di $\emptyset'$ | @sec:tdeg-degrees |
| $\mathbf{a} \vee \mathbf{b}$ | il join di due gradi | @sec:tdeg-degrees |
| $\varphi^\tau_e$ | la funzione parziale del programma con oracolo $e$ con le risposte della stringa $\tau$ | @sec:tdeg-degrees |
| $\varphi^Y_e(x)[s]$ | l'esecuzione del programma con oracolo $e$ su $x$ con oracolo $Y$ per al massimo $s$ passi | @sec:tdeg-friedberg-muchnik |
