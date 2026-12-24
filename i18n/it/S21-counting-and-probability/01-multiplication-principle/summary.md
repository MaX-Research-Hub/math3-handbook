---
title: Riepilogo
source: content/S21-counting-and-probability/01-multiplication-principle/summary.md
source_hash: "d8a66d1e"
translator: agent
reviewed_by: ""
---

1. All'inizio del capitolo, un bar con 2 antipasti, 3 piatti principali e 2 dessert offriva $2 \cdot 3 \cdot 2 = 12$ pasti. Ogni pasto è un cammino in un albero.
2. Fai l'elenco in ordine alfabetico. Così nessun oggetto manca e nessun oggetto si ripete, e l'elenco mostra i suoi gruppi.
3. Il principio di moltiplicazione (@thm:mpr-product): supponiamo che un primo passo possa essere eseguito in $m$ modi e che, per ciascuno di questi, un secondo passo possa essere eseguito in $n$ modi. Allora i due passi possono essere eseguiti in $mn$ modi. Lo stesso vale per un numero qualsiasi di passi (@cor:mpr-steps).
4. Le opzioni di un passo successivo possono cambiare in base ai passi precedenti, ma il loro numero non deve cambiare. Inizia dal passo con la condizione più vincolante.
5. Il principio di addizione: se ogni oggetto appartiene a esattamente uno tra diversi gruppi, il conteggio è la somma dei numeri di elementi dei gruppi (@thm:mpr-addition). Dividi un conteggio in casi, moltiplica all'interno di ogni caso, poi somma.
6. Una stringa di lunghezza $n$ formata da elementi di un insieme $S$ è un elenco di $n$ simboli di $S$ in ordine, con ripetizioni ammesse. Ce ne sono $k^n$ quando $|S| = k$ (@thm:mpr-strings). Con 62 simboli ci sono $62^8 \approx 2.2 \cdot 10^{14}$ password di 8 caratteri.
7. Un insieme con $n$ elementi ha $2^n$ sottoinsiemi (@thm:mpr-subsets). La dimostrazione associa ogni sottoinsieme a una stringa di S e N.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lvert A \rvert$ | il numero di elementi di un insieme finito $A$ | @sec:mpr-words |
