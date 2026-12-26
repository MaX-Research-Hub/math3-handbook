---
title: Sei pronto?
source: content/N2-multivariable-calculus/00-front/02-n2-are-you-ready.md
source_hash: "f3cacbe5"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro utilizza da N1 e da A1. Ha 15 domande. Svolgile con una matita e senza computer. La maggior parte delle persone impiega circa 45 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:n2-answers, e ogni risposta indica la sezione di N1 o di A1 che insegna la competenza corrispondente.

Se rispondi correttamente a 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella relativa risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande da 1 a 3, la 13 e la 14 servono dal Capitolo 1 in poi, e le domande da 4 a 6 dal Capitolo 3 in poi. Le domande 7 e 8 servono per i Capitoli 6, 7 e 9, e la domanda 15 per i Capitoli 6, 7, 9 e 11. Le domande 9 e 10 servono per i Capitoli 3, 10, 12 e 13. La domanda 11 serve per i Capitoli 10 e 11, e la domanda 12 per il Capitolo 8.

## Limiti e continuità

1. Sia $x_n = \cos(n\pi/2) + 1/n$ per $n = 1, 2, 3, \dots$. Trova l'estremo superiore dell'insieme dei suoi termini. È uno dei termini? Trova tre sottosuccessioni convergenti con tre limiti diversi. Perché il teorema di Bolzano-Weierstrass garantisce almeno una sottosuccessione convergente?
2. Dimostra con $\varepsilon$ e $\delta$ che $f(x) = x^2$ è continua in $3$. Poi sia $g(x) = x/|x|$ per $x \ne 0$ e $g(0) = 0$. Usa una successione per dimostrare che $g$ non è continua in $0$.
3. Sia $f(x) = 1/x$. $f$ ammette un valore massimo su $[1, 2]$? Su $(0, 1]$? $f$ è uniformemente continua su $[1, 2]$? Su $(0, 1]$?

## Derivate

4. Sia $f(x) = x^3$. Scrivi $f(2 + h) = 8 + 12h + r(h)$, trova $r(h)$ e dimostra che $r(h)/h \to 0$ quando $h \to 0$. Qual è la retta tangente al grafico in $x = 2$?
5. Deriva $\sin(t^2)$ ed $e^{\cos t}$. Poi sia $f(x) = x^3 + x$. Dimostra che $f$ ammette una funzione inversa su $\mathbb{R}$ e trova $(f^{-1})'(2)$.
6. Usa il teorema di Lagrange per dimostrare che $|\arctan x - \arctan y| \le |x - y|$ per ogni $x$ e $y$ reali.
7. Trova il polinomio di Taylor di ordine 2 di $f(x) = \sqrt{1 + x}$ in $0$. Usa il resto di Lagrange per dimostrare che il suo errore è minore di $10^{-4}$ per $|x| \le 0.1$.
8. Sia $f(x) = x^3 - 3x$. Trova i suoi punti critici e stabilisci con la derivata seconda se ciascuno è un minimo locale o un massimo locale. Poi trova il valore massimo e il valore minimo di $f$ su $[-2, 3]$.

## Integrali e metodi numerici

9. Sia $f = 0$ su $[0, 2]$, tranne in un punto, dove $f(1) = 3$. Usa le somme inferiore e superiore per dimostrare che $f$ è integrabile su $[0, 2]$ con integrale $0$.
10. Calcola $\int_0^1 x e^{x^2} \, dx$. Poi trova la derivata di $F(x) = \int_0^{x^2} \cos t \, dt$.
11. Dimostra che $\int_1^\infty dx/x^2$ converge e trova il suo valore. $\int_1^\infty dx/x$ converge? Poi usa $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$ per trovare $\int_{-\infty}^{\infty} e^{-x^2/2} \, dx$.
12. Dimostra che $g(x) = \cos x$ manda $[0, 1]$ in se stesso e che $|g(x) - g(y)| \le \sin(1) \, |x - y|$ per $x$ e $y$ in $[0, 1]$. Che cosa si può dire sull'iterazione $x_{k+1} = \cos x_k$? Poi esegui due passi del metodo di Newton per $x^2 - 2 = 0$ partendo da $x_0 = 1$.

## Algebra lineare

13. Sia $\mathbf{u} = (1, 2, 2)$ e $\mathbf{v} = (2, -2, 1)$. Trova le loro lunghezze e l'angolo tra di essi. Trova il prodotto vettoriale $\mathbf{u} \times \mathbf{v}$ e l'area del parallelogramma su $\mathbf{u}$ e $\mathbf{v}$. Poi trova un'equazione del piano per l'origine contenente $\mathbf{u}$ e $\mathbf{v}$.
14. Sia $S$ la rotazione del piano di $90^\circ$ in senso antiorario attorno all'origine, e sia $T(x, y) = (x + 2y, 3y)$. Scrivi le matrici di $S$, $T$ e $T \circ S$. Trova il determinante di $T \circ S$ in due modi. Qual è l'area dell'immagine del quadrato unitario mediante $T \circ S$? $T \circ S$ è invertibile?
15. Sia $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. Trova gli autovalori e una base ortogonale di autovettori. Scrivi la forma quadratica $q(\mathbf{x}) = \mathbf{x}^{\mathsf T} A \mathbf{x}$ e stabilisci se $A$ è definita positiva. Trova il valore massimo e il valore minimo di $q$ sulla circonferenza unitaria. $B = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$ è definita positiva?
