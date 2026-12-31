---
title: Riepilogo
source: content/P1-probability/01-probability-spaces/summary.md
source_hash: "2dbf662d"
translator: agent
reviewed_by: ""
---

- Un esperimento casuale ha uno spazio campionario $\Omega$ di esiti. Gli eventi sono insiemi di esiti, e «o», «e» e «non» diventano unione, intersezione e complementare (@sec:ps-outcomes-events).
- Per gli esperimenti infiniti contare non basta. La moneta lanciata fino alla prima testa richiede l'additività per una quantità numerabile di eventi. Con infiniti lanci e con il dardo ogni esito ha probabilità 0, quindi la probabilità va assegnata agli insiemi (@sec:ps-beyond-finite).
- Una σ-algebra contiene $\Omega$ ed è chiusa rispetto ai complementari e alle unioni numerabili (@def:sigma-algebra). I suoi elementi sono gli eventi (@def:event-general). La σ-algebra $\sigma(\mathcal{C})$ è la più piccola che contiene $\mathcal{C}$.
- Una misura di probabilità soddisfa $\mathbb{P}(\Omega) = 1$ ed è numerabilmente additiva (@def:probability-space). I modelli finiti sono spazi di probabilità (@prop:finite-space-is-probability-space).
- Dagli assiomi: $\mathbb{P}(A^c) = 1 - \mathbb{P}(A)$, la monotonia, e $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$ (@thm:probability-properties). La disuguaglianza di Boole $\mathbb{P}(\bigcup_n A_n) \le \sum_n \mathbb{P}(A_n)$ vale per tutti gli eventi (@thm:union-bound).
- La probabilità è continua lungo successioni di eventi crescenti e decrescenti (@thm:continuity-of-probability). Ne vengono limiti come $\mathbb{P}(\text{mai testa}) = 0$.
- Su un insieme numerabile, una probabilità è la stessa cosa di una funzione di massa $p$ con $\sum p(\omega) = 1$ (@def:discrete-probability-space). Non esiste una scelta uniforme di un numero naturale.
- La probabilità uniforme su $[0, 1]$ assegna a ogni intervallo la sua lunghezza (@def:uniform-interval). Esiste sui boreliani (@thm:uniform-interval-exists, dimostrata in N6). I punti e gli insiemi numerabili hanno probabilità 0. L'ago di Buffon attraversa una linea con probabilità $\frac{2\ell}{\pi d}$.
- Nessuna probabilità uniforme può misurare tutti i sottoinsiemi di $[0, 1)$: un insieme di Vitali non ha probabilità (@thm:no-uniform-all-subsets). Per questo uno spazio di probabilità dice qual è la sua σ-algebra.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Omega$ | lo spazio campionario, l'insieme di tutti gli esiti | @sec:ps-outcomes-events |
| $\mathcal{F}$ | una σ-algebra sullo spazio campionario, la famiglia degli eventi | @sec:ps-axioms |
| $\mathbb{P}(A)$ | la probabilità dell'evento $A$ | @sec:ps-axioms |
| $\sigma(\mathcal{C})$ | la σ-algebra generata da una famiglia di insiemi | @sec:ps-axioms |
| $\mathcal{B}(\mathbb{R})$ | la σ-algebra dei boreliani, generata dagli intervalli | @sec:ps-axioms |
