---
title: Sei pronto?
source: content/F5-computability/00-front/02-f5-are-you-ready.md
source_hash: "23179200"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro utilizza da F1 Dimostrazioni e F2 Logica. Ha 15 domande. Rispondile con una matita e senza computer. La maggior parte delle persone impiega circa 45 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:f5-answers, e ogni risposta indica la sezione che insegna la competenza corrispondente.

Se ne rispondi correttamente 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella relativa risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande da 1 a 5 sono necessarie dal Capitolo 1 in poi. Le domande 6 e 7 sono necessarie per i Capitoli 1 e 14. Le domande da 8 a 10 sono necessarie per i Capitoli da 7 a 9. Le domande da 11 a 15 sono necessarie per i Capitoli 9, 10 e 13, e le domande 12 e 13 anche per i Capitoli 1 e 3.

## Induzione, ricorsione e conteggio

1. Dimostra per induzione che $1 + 2 + \cdots + n = \frac{n(n + 1)}{2}$ per ogni $n \ge 1$.
2. Definisci $f \colon \mathbb{N} \to \mathbb{N}$ ponendo $f(0) = 1$ e $f(n + 1) = 2f(n) + 1$. Calcola $f(0), \ldots, f(4)$, indovina una forma chiusa per $f(n)$ e dimostra che è corretta.
3. L'accoppiamento di Cantor è $\pi(m, n) = T(m + n) + n$, dove $T(d) = \frac{d(d + 1)}{2}$. Calcola $\pi(2, 3)$. Trova la coppia $(m, n)$ tale che $\pi(m, n) = 12$.
4. Dimostra che l'insieme delle successioni infinite di zeri e uni non è numerabile.
5. Dimostra che l'insieme delle stringhe finite sull'alfabeto $\{a, b\}$ è numerabile.

## Logica proposizionale

6. Scrivi la tavola di verità di $(p \to q) \wedge (q \to p)$. Per quali valutazioni è vera?
7. Scrivi $(p \wedge q) \to r$ in forma normale congiuntiva. L'insieme di clausole $\{p \vee q, \ \neg p, \ \neg q\}$ è soddisfacibile?

## Logica del primo ordine

8. Nel linguaggio con un unico simbolo di relazione binaria $R$, scrivi un enunciato che dica che $R$ è un ordine lineare stretto senza elemento massimo. Fornisci una struttura che ne sia un modello e un ordine lineare stretto che non lo sia.
9. Enuncia il teorema di completezza di Gödel. Supponiamo che una macchina possa elencare gli assiomi di una teoria $T$. Perché allora una macchina può elencare gli enunciati $\sigma$ con $T \models \sigma$?
10. A un programma viene dato un albero finito di formule e deve decidere se l'albero è una derivazione corretta. Che cosa deve controllare in ogni nodo e perché termina sempre?

## Aritmetica e codifica

11. Usa gli assiomi $x + 0 = x$ e $x + S(y) = S(x + y)$ dell'aritmetica di Robinson per dimostrare $\bar{2} + \bar{2} = \bar{4}$ in $\mathsf{Q}$, dove $\bar{n}$ è il numerale $S(S(\cdots S(0)))$ con $n$ simboli $S$.
12. La formula $\exists z < S(y) \; (x \cdot z = y)$ è limitata? Che cosa afferma riguardo a $x$ e $y$ in $\mathbb{N}$? La formula $\exists y \, (y + y = x)$ è limitata ed è equivalente in $\mathbb{N}$ a una formula limitata?
13. Nella numerazione di Gödel di F2, i simboli $\bot$, $\neg$ e $\wedge$ hanno i numeri 1, 2 e 3, e la stringa $s_1 \cdots s_k$ ha il numero $p_1^{\# s_1 + 1} \cdots p_k^{\# s_k + 1}$, dove $p_i$ è l'$i$-esimo primo. Quale stringa ha il numero $5400$? È una formula?
14. La funzione $\beta$ di Gödel associa a $(c, d, i)$ il resto della divisione di $c$ per $1 + (i + 1)d$. Trova $c$ e $d$ tali che $\beta(c, d, 0) = 1$ e $\beta(c, d, 1) = 2$.
15. Enuncia il primo teorema di incompletezza di Gödel nella forma di F2. Che cosa richiede l'ipotesi «un insieme di assiomi decidibile» e perché non si può eliminare?
