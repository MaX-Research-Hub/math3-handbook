---
title: Sei pronto?
source: content/D1-discrete-mathematics/00-front/02-d1-are-you-ready.md
source_hash: "6c3c907a"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro utilizza da F1 Dimostrazioni e di algebra delle superiori che questo libro usa. Ha 15 domande. Svolgile con una matita e senza computer. La maggior parte delle persone ha bisogno di circa 40 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:d1-answers, e ogni risposta indica la sezione di F1 che insegna la competenza corrispondente.

Se rispondi correttamente a 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella relativa risposta prima di arrivare al capitolo che la richiede. Le domande da 1 a 4 sono necessarie dal Capitolo 1 in poi, e la domanda 5 nei Capitoli 8, 9 e 10. Le domande da 6 a 9 sono necessarie in quasi ogni capitolo, e soprattutto nei Capitoli 3, 6 e 7. La domanda 10 è necessaria per i Capitoli 4 e 5, e la domanda 11 per le Sezioni 3.6 e 5.5. Le domande 12 e 13 sono necessarie per i Capitoli 1 e 4. La domanda 14 è necessaria per il Capitolo 6, e la domanda 15 per il Capitolo 7.

## Insiemi, funzioni e relazioni

1. Sia $A = \{1, 2, 3\}$ e $B = \{x, y\}$. Elenca gli elementi di $A \times B$. Quanti elementi hanno $A \times B$ e l'insieme delle parti $\mathcal{P}(A)$?
2. In $\{1, 2, \dots, 20\}$, sia $A$ l'insieme dei multipli di 2 e $B$ l'insieme dei multipli di 3. Elenca $A \cap B$. Quanti elementi hanno $A$, $B$ e $A \cup B$?
3. Quali di queste funzioni sono iniettive, quali suriettive e quali biiettive? $f \colon \mathbb{Z} \to \mathbb{Z}$ con $f(n) = 2n$; $g \colon \mathbb{Z} \to \mathbb{Z}$ con $g(n) = n + 3$; $h \colon \mathbb{R} \to \mathbb{R}$ con $h(x) = x^2$. Scrivi l'inversa di ciascuna di quelle biiettive.
4. Quante funzioni ci sono da $\{1, 2, 3\}$ a $\{x, y\}$? Quante di queste sono iniettive e quante sono suriettive?
5. Su $\mathbb{Z}$, poni $a \sim b$ quando $3$ divide $a - b$. Dimostra che $\sim$ è una relazione di equivalenza. Quali sono le sue classi di equivalenza e quale partizione di $\mathbb{Z}$ formano?

## Induzione e ricorsione

6. Dimostra per induzione che $1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1) = \frac{n(n + 1)(n + 2)}{3}$ per ogni $n \ge 1$.
7. Sia $a_0 = 1$ e $a_n = 2a_{n-1} + 1$ per $n \ge 1$. Calcola $a_1, \dots, a_4$, indovina una formula per $a_n$ e dimostrala per induzione.
8. I numeri di Fibonacci sono $F_0 = 0$, $F_1 = 1$ e $F_{n+2} = F_{n+1} + F_n$. Calcola $F_2, \dots, F_{10}$. Poi dimostra per induzione forte che $F_n \le 2^{n-1}$ per ogni $n \ge 1$.
9. Calcola la riga $n = 6$ del triangolo di Tartaglia a partire dalla riga $n = 5$, che è $1, 5, 10, 10, 5, 1$. Sviluppa $(x + y)^4$ con il teorema binomiale, e calcola $\sum_{k=0}^{5} \binom{5}{k}$ e $\sum_{k=0}^{5} (-1)^k \binom{5}{k}$.

## Interi e congruenze

10. Trova quoziente e resto della divisione di $-17$ per $5$. Calcola $\gcd(84, 36)$ con l'algoritmo di Euclide, e trova interi $s$ e $t$ tali che $84s + 36t = \gcd(84, 36)$.
11. Calcola $2^{10} \bmod 11$ e $3^{100} \bmod 7$. Calcola $\varphi(12)$ e $\varphi(7)$, dove $\varphi$ è la funzione di Eulero.

## Insiemi finiti e infiniti

12. Enuncia il principio dei cassetti. Dimostra che tra 5 interi qualsiasi, due hanno lo stesso resto nella divisione per 4. Calcola $\lfloor 17/5 \rfloor$ e $\lfloor -17/5 \rfloor$.
13. Dai una biiezione da $\mathbb{N} = \{0, 1, 2, \dots\}$ all'insieme $\{1, 3, 5, \dots\}$ dei numeri naturali dispari. Perché non esiste una funzione iniettiva da $\{1, \dots, 5\}$ a $\{1, \dots, 4\}$?

## Algebra delle superiori

14. Risolvi $x^2 - 5x + 6 = 0$ e $x^2 - x - 1 = 0$. Verifica che le due radici $r$ e $s$ della seconda equazione soddisfano $r + s = 1$ e $rs = -1$.
15. Dividi $x^3 - 2x + 1$ per $x - 1$. Poi trova i numeri $A$ e $B$ tali che $\frac{1}{(1 - x)(1 - 2x)} = \frac{A}{1 - x} + \frac{B}{1 - 2x}$.
