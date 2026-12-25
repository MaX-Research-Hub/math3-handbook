---
title: Sei pronto?
source: content/F2-logic/00-front/02-f2-are-you-ready.md
source_hash: "812c8547"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro utilizza da F1, *Dimostrazioni*. Ha 15 domande. Rispondile con una matita e senza computer. La maggior parte delle persone ha bisogno di circa 40 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:f2-answers, e ogni risposta indica la sezione di F1 che insegna la competenza. Le domande usano la notazione di F1, con $\Rightarrow$ per «implica» e T e F per i valori di verità.

Se ne indovini 12 o più, comincia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata dalla sua risposta prima di arrivare al capitolo di questo libro che ne ha bisogno. Le domande da 1 a 3 e da 7 a 10 servono a partire dal Capitolo 1. Le domande da 4 a 6 servono per i Capitoli 5 e 6. La domanda 11 serve per i Capitoli 2 e 7, le domande da 12 a 14 per i Capitoli 4, 7, 8 e 11, e la domanda 15 per il Capitolo 10.

## Enunciati

1. Costruisci la tavola di verità di $((p \Rightarrow q) \wedge (q \Rightarrow r)) \Rightarrow (p \Rightarrow r)$. È una tautologia?
2. Dimostra che $p \Rightarrow q$ e $\neg q \Rightarrow \neg p$ sono logicamente equivalenti, e che $p \Rightarrow q$ e $q \Rightarrow p$ non lo sono. Poi scrivi il contronominale di «se $n^2$ è pari, allora $n$ è pari».
3. Scrivi un enunciato che usi solo $p$, $q$, $\neg$ e $\wedge$ e che sia logicamente equivalente a $p \vee q$. Fai lo stesso per $p \Rightarrow q$.

## Quantificatori

4. Scrivi la negazione di $\forall \varepsilon > 0 \; \exists \delta > 0 \; \forall x \; (|x| < \delta \Rightarrow |f(x)| < \varepsilon)$, con il $\neg$ spostato verso l'interno finché si trova solo davanti a un predicato, o del tutto assente.
5. Sul dominio $\mathbb{N}$, quale tra gli enunciati $\forall x \, \exists y \, (x < y)$ e $\exists y \, \forall x \, (x < y)$ è vero? Dai un motivo per ogni risposta, e spiega perché l'ordine dei quantificatori è importante.
6. Siano $P(x)$ e $Q(y)$ predicati su un dominio con almeno un oggetto, e sia $S$ un enunciato in cui $x$ non compare. Dimostra che $(\exists x \, P(x)) \Rightarrow S$ e $\forall x \, (P(x) \Rightarrow S)$ hanno lo stesso valore di verità. Poi trova un enunciato in forma prenessa, con tutti i quantificatori all'inizio, che abbia lo stesso valore di verità di $\exists x \, P(x) \Rightarrow \forall y \, Q(y)$.

## Dimostrazioni

7. Dimostra per casi che $n^2 + n$ è pari per ogni intero $n$. Poi dimostra per assurdo che non esiste un numero razionale positivo minimo.

## Induzione e ricorsione

8. Dimostra per induzione che $1 + 2 + 4 + \dots + 2^{n-1} = 2^n - 1$ per ogni $n \ge 1$.
9. Siano $a_1 = 1$, $a_2 = 3$ e $a_n = a_{n-1} + 2a_{n-2}$ per $n \ge 3$. Dimostra per induzione forte che $a_n = (2^{n+1} + (-1)^n)/3$ per ogni $n \ge 1$.
10. Sia $f(0) = 1$ e $f(n + 1) = 2f(n) + 1$ per ogni $n \in \mathbb{N}$. Calcola $f(4)$, e dimostra che $f(n) = 2^{n+1} - 1$ per ogni $n$. Quale teorema di F1 afferma che queste due equazioni definiscono esattamente una funzione $f : \mathbb{N} \to \mathbb{N}$?

## Relazioni

11. Su $\mathbb{Z}$, sia $a \sim b$ quando 4 divide $a - b$. Dimostra che $\sim$ è una relazione di equivalenza. La regola $[a] \mapsto [a^2]$ è una funzione ben definita dall'insieme quoziente $\mathbb{Z}/{\sim}$ a sé stesso? La regola $[a] \mapsto$ (il resto della divisione di $a$ per 8) è una funzione ben definita da $\mathbb{Z}/{\sim}$ a $\mathbb{N}$? Dai un motivo per ogni risposta.

## Insiemi numerabili e più che numerabili

12. Per ogni $n \ge 1$, sia $A_n = \{m/n : m \in \mathbb{Z}\}$. Dimostra che ogni $A_n$ è numerabile, e concludi che $\mathbb{Q}$ è numerabile.
13. Sia $\Sigma$ un insieme numerabile di simboli. Dimostra che l'insieme di tutte le stringhe finite di simboli di $\Sigma$ è numerabile. Concludi che ci sono solo un numero numerabile di enunciati costruiti con le lettere $p_0, p_1, p_2, \dots$ con $\neg$, $\wedge$, $\vee$, $\Rightarrow$ e parentesi.
14. Dimostra che l'insieme di tutte le funzioni da $\mathbb{N}$ a $\{0, 1\}$ è più che numerabile. Usa la domanda 13 per mostrare che esiste un insieme di numeri naturali che non è descritto da alcuna stringa finita di simboli di un insieme numerabile $\Sigma$.

## I numeri naturali

15. Sia $E = \{0, 2, 4, \dots\}$ l'insieme dei numeri naturali pari, con $z = 0$ e $s(n) = n + 2$. $(E, z, s)$ è un sistema di Peano? Poi sia $a$ un oggetto che non è un numero naturale, sia $P = \mathbb{N} \cup \{a\}$ e $z = 0$, e sia $s(n) = n + 1$ per $n \in \mathbb{N}$ e $s(a) = a$. Quale delle tre condizioni di un sistema di Peano vale per $(P, z, s)$, e quale non vale?
