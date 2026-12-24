---
title: Riepilogo
source: content/S21-counting-and-probability/03-choosing-subsets/summary.md
source_hash: "c61017be"
translator: agent
reviewed_by: ""
---

1. All'inizio del capitolo, un club di 10 persone poteva scegliere un comitato di 3 in 120 modi, e tre cariche in 720 modi. Ogni comitato dà $3! = 6$ elenchi di cariche.
2. Prima di contare, scrivi due oggetti con gli stessi elementi in ordine diverso. Se sono lo stesso oggetto, l'ordine non conta.
3. Una combinazione di $k$ oggetti da un insieme di $n$ oggetti è un sottoinsieme con $k$ elementi. Ce ne sono $\binom{n}{k} = \frac{n!}{k! \, (n - k)!}$ (@thm:cmb-formula). Ci sono $\binom{52}{5} = 2\,598\,960$ mani di 5 carte.
4. I sottoinsiemi di $k$ elementi corrispondono alle stringhe di $k$ lettere S e $n - k$ lettere N. Una stringa di $n$ lettere con $k$ lettere S è determinata dalle posizioni delle S.
5. Scegliere $k$ oggetti significa escluderne $n - k$, quindi $\binom{n}{k} = \binom{n}{n - k}$ (@thm:cmb-symmetry). Inoltre $\binom{n}{0} + \dots + \binom{n}{n} = 2^n$ (@cor:cmb-sum).
6. Combina le scelte con il principio di moltiplicazione e il principio di addizione. Conta lo stesso insieme in due modi per dimostrare un'identità, come nella @prop:cmb-chair.
7. Stelle e barre: $n$ oggetti uguali vanno distribuiti a $k$ persone in $\binom{n + k - 1}{k - 1}$ modi (@thm:cmb-stars), e in $\binom{n - 1}{k - 1}$ modi se ogni persona ne riceve almeno uno (@cor:cmb-stars-positive).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\binom{n}{k}$ | il coefficiente binomiale «$n$ su $k$», il numero di sottoinsiemi di $k$ elementi di un insieme di $n$ elementi | @sec:cmb-formula |
