---
title: Riepilogo
source: content/F5-computability/01-register-machines/summary.md
source_hash: "c7bea6a9"
translator: agent
reviewed_by: ""
---

- Un algoritmo è una lista finita di istruzioni che agisce su dati finiti in passi discreti, ciascuno determinato dalle istruzioni e dai dati (@sec:rgm-algorithms). Il problema della decisione di Hilbert chiedeva un algoritmo che decidesse la validità nella logica del primo ordine. Per dimostrare che non esiste, serve una definizione esatta di tutti gli algoritmi.
- Una macchina a registri ha registri $R_0, R_1, \dots$ che contengono numeri naturali, e un programma è una lista numerata di istruzioni $\mathrm{inc}(r)$, $\mathrm{dec}(r, k)$ e $\mathrm{halt}$ (@def:rgm-machine, @def:rgm-program, @fig:rgm-instructions). Una configurazione $(\ell; r_0, r_1, \dots)$ determina la successiva, e la traccia di un'esecuzione elenca le sue configurazioni (@def:rgm-configuration, @alg:rgm-run). L'addizione si ferma dopo $3x + 3y + 2$ passi con $x + y$ (@prop:rgm-add, @fig:rgm-opening). Un'esecuzione che ripete una configurazione non si ferma mai (@fig:rgm-never-halts).
- Una funzione parziale $f \colon A \rightharpoonup B$ è definita su un sottoinsieme di $A$; $f(a) \downarrow$ e $f(a) \uparrow$ dicono che è definita oppure no, e $\simeq$ è l'uguaglianza di Kleene (@def:rgm-partial-function). Un programma calcola $f$ quando si ferma su $x$ esattamente quando $f(x) \downarrow$, con $f(x)$ in $R_0$, e $f$ è calcolabile quando qualche programma la calcola (@def:rgm-computable). Mult richiede $x(7y + 3) + 1$ passi (@prop:rgm-mult, @fig:rgm-flowchart), e Div calcola il quoziente e il resto, e non si ferma mai quando $y = 0$ (@prop:rgm-div, @fig:rgm-division).
- Le macro goto, clear, copy e call si espandono in istruzioni semplici con registri nuovi, e l'espansione preserva le esecuzioni (@alg:rgm-expand, @prop:rgm-macro, @fig:rgm-macro). Quindi le funzioni calcolabili sono chiuse per composizione.
- L'accoppiamento $\pi(m, n) = T(m + n) + n$ e le sue componenti sono calcolabili (@alg:rgm-pair, @thm:rgm-pairing-computable, @fig:rgm-pairing). L'accoppiamento iterato codifica biiettivamente le sequenze finite, con lunghezza ed elementi calcolabili (@thm:rgm-sequence-coding, @fig:rgm-prime-powers), e la base $b$ biettiva codifica le stringhe (@prop:rgm-strings). Quindi i numeri sono tutti i dati di cui un programma ha bisogno.
- Un insieme è decidibile quando la sua funzione indicatrice è calcolabile (@def:rgm-decidable). I numeri pari, i primi e le tautologie della logica proposizionale sono decidibili, e gli insiemi decidibili sono chiusi per complemento, unione e intersezione (@thm:rgm-decidable-closure).
- Ogni numero è il numero di esattamente un programma $P_e$ (@prop:rgm-numbering). Le funzioni calcolabili sono numerabili e le funzioni $\mathbb{N} \to \{ 0, 1 \}$ sono più che numerabili, e la funzione diagonale $d$ è totale e non calcolabile (@thm:rgm-uncomputable-exists, @fig:rgm-counting).

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $A \rightharpoonup B$ | una funzione parziale da un insieme a un altro | @sec:rgm-computable |
| $f(a) \downarrow$ | è definita, detto del valore di una funzione parziale | @sec:rgm-computable |
| $f(a) \uparrow$ | non è definita, detto del valore di una funzione parziale | @sec:rgm-computable |
| $x \simeq y$ | uguaglianza di Kleene, entrambi i membri non definiti o entrambi definiti e uguali | @sec:rgm-computable |
| $\varphi_e$ | la funzione parziale calcolata dal programma con numero $e$ | @sec:rgm-counting |
