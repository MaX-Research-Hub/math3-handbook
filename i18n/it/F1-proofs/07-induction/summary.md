---
title: Riepilogo
source: content/F1-proofs/07-induction/summary.md
source_hash: "362d35b9"
translator: agent
reviewed_by: ""
---

- I numeri naturali $\mathbb{N} = \{0, 1, 2, \dots\}$ in questo libro partono da 0. La loro ultima proprietà, l'assioma di induzione, afferma che un sottoinsieme di $\mathbb{N}$ che contiene 0 ed è chiuso rispetto al successore $n \mapsto n + 1$ è tutto $\mathbb{N}$ (@def:natural-numbers).
- Una dimostrazione per induzione dimostra $P(0)$, il caso base, e $P(k) \Rightarrow P(k + 1)$ per ogni $k$, il passo induttivo; allora $P(n)$ vale per ogni $n$ (@thm:induction). L'inizio può essere qualunque $m$ al posto di 0 (@cor:ind-start-at-m).
- L'induzione dimostra somme come $1 + 2 + \dots + n = n(n + 1)/2$ (@prop:gauss-sum) e la somma geometrica (@prop:finite-geometric-sum), disuguaglianze come quella di Bernoulli (@prop:bernoulli-inequality), fatti di divisibilità e le ricoprimenti con tromini. Un enunciato più forte può essere più facile da dimostrare, perché fornisce un'ipotesi induttiva più forte.
- Una falsa dimostrazione per induzione spesso si rompe al primo passo in cui si usa il ragionamento, come con i cavalli del @pit:ind-horses, oppure omette un caso base.
- L'induzione forte suppone $P(0), \dots, P(k)$ per dimostrare $P(k + 1)$ (@thm:strong-induction). Segue dall'induzione ordinaria e dimostra che ogni $n \geq 2$ è un prodotto di primi. Il numero di casi base è determinato da quanto il passo torna indietro.
- Ogni sottoinsieme non vuoto di $\mathbb{N}$ ha un elemento minimo (@thm:well-ordering), e questo principio dà a sua volta l'induzione. È alla base del metodo del controesempio minimo, come nella dimostrazione che $\sqrt{2}$ è irrazionale con il minimo denominatore.
- Una definizione ricorsiva fornisce un valore iniziale e una regola per il valore successivo a partire dai precedenti; essa definisce al più una successione (@prop:recursion-unique). La notazione di somma e prodotto, le potenze, il fattoriale e i numeri di Fibonacci hanno definizioni di questo tipo, con la somma vuota uguale a 0 e il prodotto vuoto uguale a 1.
- La ricorsione per $F_n$, eseguita così come è scritta, effettua $2F_{n+1} - 1$ chiamate; l'iterazione dell'@alg:fib-iter esegue $n$ addizioni. L'induzione dimostra un invariante di ciclo.
- La regola di Pascal definisce i coefficienti binomiali (@def:binomial-coefficient). Valgono $n!/(k!(n - k)!)$, contano i sottoinsiemi con $k$ elementi e sono i numeri nell'identità $(a + b)^n = \sum_{k} \binom{n}{k} a^k b^{n-k}$ (@thm:binomial-theorem).
- In Lean, `induction n with | zero => ... | succ k ih => ...` fornisce il caso base e il passo induttivo con la sua ipotesi `ih`; `Finset.sum_range_succ` è la regola ricorsiva della somma.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{N}$ | l'insieme dei numeri naturali 0, 1, 2 e così via | @sec:natural-numbers |
| $\sum_{i=1}^{n} a_i$ | la somma dei termini $a_i$ per $i$ da 1 a $n$, con la somma vuota uguale a 0 | @sec:recursive-definitions |
| $\prod_{i=1}^{n} a_i$ | il prodotto dei termini $a_i$ per $i$ da 1 a $n$, con il prodotto vuoto uguale a 1 | @sec:recursive-definitions |
| $n!$ | il fattoriale di $n$, il prodotto dei numeri da 1 a $n$, con $0! = 1$ | @sec:recursive-definitions |
| $F_n$ | il numero di Fibonacci di indice $n$ | @sec:recursive-definitions |
| $\binom{n}{k}$ | il coefficiente binomiale $n$ su $k$ | @sec:binomial-theorem |
