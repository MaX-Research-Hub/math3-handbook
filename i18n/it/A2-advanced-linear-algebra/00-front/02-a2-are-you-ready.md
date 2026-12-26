---
title: Sei pronto?
source: content/A2-advanced-linear-algebra/00-front/02-a2-are-you-ready.md
source_hash: "d06ba5dd"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro utilizza da A1 Algebra lineare e F1 Dimostrazioni. Ha 15 domande. Rispondile con una matita e senza computer. La maggior parte delle persone ha bisogno di circa 40 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:a2-answers, e ogni risposta indica la sezione di A1 o F1 che insegna la competenza.

Se ottieni 12 risposte esatte o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata dalla relativa risposta prima di arrivare al capitolo di questo libro che ne ha bisogno. Le domande da 1 a 8 sono necessarie dal Capitolo 1 in poi. Le domande 9 e 10 sono necessarie per i Capitoli da 4 a 7. Le domande 11 e 12 sono necessarie per i Capitoli da 8 a 10 e il Capitolo 13. Le domande da 13 a 15 sono necessarie per i Capitoli 1, 2 e 5.

## Sistemi e matrici

1. Trova tutte le soluzioni del sistema $x_1 + 2x_2 + x_3 = 1$, $2x_1 + 4x_2 + 3x_3 = 4$. Quale variabile è libera?
2. Trova l'inversa di $\begin{bmatrix} 2 & 1 \\ 5 & 3 \end{bmatrix}$ e verifica la risposta con un prodotto.

## Spazi e dimensione

3. Sia $W$ l'insieme dei polinomi $p$ di grado al massimo 3 con $p(1) = 0$. Dimostra che $W$ è un sottospazio dello spazio $\mathcal{P}_3$ dei polinomi di grado al massimo 3. Trova una base di $W$ e la sua dimensione.
4. I vettori $(1, 2, 3)$, $(4, 5, 6)$ e $(7, 8, 9)$ sono linearmente indipendenti? Se no, scrivi una combinazione lineare di essi che sia zero, con coefficienti non tutti nulli.
5. Una matrice $A$ di dimensione $4 \times 6$ ha rango 3. Indica le dimensioni del suo spazio delle colonne, del suo spazio nullo, del suo spazio delle righe e dello spazio nullo di $A^T$.

## Applicazioni lineari

6. Sia $T(p) = p'$ su $\mathcal{P}_2$. Scrivi la matrice di $T$ nella base $1, x, x^2$. Trova il nucleo e l'immagine di $T$.
7. Enuncia il teorema del rango. Un'applicazione lineare $T : \mathbb{R}^5 \to \mathbb{R}^3$ è suriettiva. Qual è la dimensione del suo nucleo?
8. Sia $B = P^{-1} A P$ con $P$ invertibile. Dimostra che $A$ e $B$ hanno lo stesso polinomio caratteristico.

## Autovalori

9. Trova gli autovalori e gli autovettori di $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. Scrivi $A = PDP^{-1}$ con $D$ diagonale.
10. Dimostra che $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ non è diagonalizzabile. Poi trova gli autovalori di $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ nei numeri complessi.

## Ortogonalità

11. Trova la proiezione ortogonale di $b = (1, 2, 3)$ sulla retta generata da $a = (1, 1, 1)$. Poi usa il processo di Gram-Schmidt per trovare una base ortonormale del piano generato da $(1, 1, 0)$ e $(1, 0, 1)$.
12. Enuncia il teorema spettrale per le matrici reali simmetriche. La matrice $\begin{bmatrix} 2 & 2 \\ 2 & -1 \end{bmatrix}$ è definita positiva?

## Dimostrazioni e numeri

13. Trova il massimo comun divisore $d$ di 84 e 30 con l'algoritmo di Euclide, e gli interi $u$ e $v$ tali che $84u + 30v = d$. Poi trova l'inverso di 7 modulo 11.
14. Sui numeri interi, sia $a \sim b$ quando 5 divide $a - b$. Dimostra che $\sim$ è una relazione di equivalenza ed elenca le sue classi di equivalenza.
15. Dimostra che l'insieme dei sottoinsiemi finiti di $\mathbb{N}$ è numerabile. Poi indica l'argomento che mostra che $\mathbb{R}$ non è numerabile.
