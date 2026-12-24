---
title: Riepilogo
source: content/S21-counting-and-probability/02-lining-up/summary.md
source_hash: "572d5364"
translator: agent
reviewed_by: ""
---

1. All'inizio del capitolo, dieci ospiti potevano sedersi in fila in $10! = 3\,628\,800$ ordini.
2. Una permutazione di un insieme di $n$ oggetti è un elenco di tutti i suoi oggetti, ciascuno esattamente una volta. Esistono $n! = n (n - 1) \cdots 2 \cdot 1$ permutazioni (@thm:pmn-orders).
3. Il fattoriale soddisfa $n! = n \cdot (n - 1)!$, e $0! = 1$ (@prop:pmn-step). Semplifica i fattori comuni prima di calcolare un rapporto tra fattoriali.
4. Una disposizione di $k$ oggetti su $n$ è un elenco di $k$ oggetti distinti in un ordine determinato. Esistono $n (n - 1) \cdots (n - k + 1) = \frac{n!}{(n - k)!}$ disposizioni (@thm:pmn-some). Usale solo quando l'ordine conta.
5. Gli oggetti che devono restare insieme formano un blocco. Disponi i blocchi, poi disponi gli oggetti all'interno di ogni blocco.
6. Con $n_1, \dots, n_r$ oggetti uguali di $r$ tipi, esistono $\frac{n!}{n_1! \cdots n_r!}$ permutazioni diverse (@thm:pmn-repeats). BANANA ne ha 60. Dai etichette agli oggetti uguali, conta e dividi.
7. A un tavolo rotondo, $n$ persone hanno $(n - 1)!$ sistemazioni (@thm:pmn-circle). Fissa una persona e disponi le altre.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $n!$ | $n$ fattoriale, il prodotto $n (n - 1) \cdots 2 \cdot 1$, con $0! = 1$ | @sec:pmn-factorial |
