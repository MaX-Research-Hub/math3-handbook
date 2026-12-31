---
title: Riepilogo
source: content/D1-discrete-mathematics/04-pigeonhole/summary.md
source_hash: "0b3c2039"
translator: agent
reviewed_by: ""
---

- Nessuna applicazione da un insieme di $n + 1$ elementi a un insieme di $n$ elementi è iniettiva (@thm:pigeonhole). La dimostrazione somma i numeri di elementi delle fibre con la regola della somma. Il principio dimostra che due oggetti stanno nella stessa scatola senza dire quali.
- Quando $m$ oggetti finiscono in $n$ scatole, qualche scatola ne contiene almeno $\lceil m/n \rceil$ (@thm:pigeonhole-general), e la stima è la migliore possibile. È il fatto che qualche numero è almeno la media (@prop:pig-average), per i numeri interi.
- L'arte sta nella scelta delle scatole. I resti danno un blocco con somma divisibile per $n$ (@prop:pig-block-sum). Le parti dispari danno una coppia di divisori tra $n + 1$ numeri in $\{1, \dots, 2n\}$ (@prop:divisor-pair). I quadratini piccoli danno due punti vicini (@ex:pig-square-points).
- Per ogni reale $\alpha$ e $n \ge 1$ esistono $1 \le q \le n$ e $p$ con $\lvert q\alpha - p \rvert \le 1/(n + 1)$ (@thm:dirichlet-approximation). Quindi un numero irrazionale ha infinite frazioni $p/q$ a distanza minore di $1/q^2$ (@cor:pig-dirichlet-infinite), mentre un numero razionale ne ha solo un numero finito.
- Ogni successione di $rs + 1$ numeri distinti ha una sottosuccessione crescente di lunghezza $r + 1$ oppure una decrescente di lunghezza $s + 1$ (@thm:erdos-szekeres). La dimostrazione assegna a ogni termine una coppia di lunghezze come etichetta, e i blocchi decrescenti mostrano che $rs$ termini non bastano.
- L'ordinamento a pile trova una sottosuccessione crescente di lunghezza massima in tempo $O(N \log N)$: il numero di pile è la sua lunghezza (@alg:patience-sorting, @prop:patience-sorting). Una permutazione casuale di $N$ numeri ne ha una di lunghezza circa $2\sqrt{N}$, mentre il teorema garantisce solo $\sqrt{N}$.
- Se infiniti oggetti finiscono in un numero finito di scatole, qualche scatola ne contiene infiniti (@thm:pigeonhole-infinite). Usato più volte, questo dà a ogni successione reale una sottosuccessione monotona (@prop:pig-infinite-monotone), lo schema del teorema di Ramsey infinito del Capitolo 14.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lceil x \rceil$ | il tetto di $x$, il più piccolo intero maggiore o uguale a $x$ | @sec:general-form |
| $\lfloor x \rfloor$ | la parte intera di $x$, il più grande intero minore o uguale a $x$ | @sec:dirichlet-approximation |
