---
title: Sei pronto?
source: content/N7-functional-analysis/00-front/02-n7-are-you-ready.md
source_hash: "9f11887c"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro usa da N6 Misura e A2 Algebra lineare avanzata, e da N3 Analisi reale e G1 Topologia nelle loro chiusure. Ha 15 domande. Rispondi con carta e matita, senza computer. Di solito ci vogliono circa 45 minuti. Le risposte stanno nella parte finale del libro, nella @sec:n7-answers, e ogni risposta indica la sezione di N6, A2, A1, N3 o G1 che insegna quella competenza.

Se rispondi bene a 12 domande o più, inizia dal Capitolo 1. Se ne sbagli una, leggi la sezione indicata dalla risposta prima di arrivare al capitolo di questo libro che ne ha bisogno. Le domande da 1 a 3 servono a partire dal Capitolo 1, e la domanda 4 a partire dal Capitolo 2. Le domande 5, 9, 10 e 11 servono per i Capitoli 3 e 4, e la domanda 13 per il Capitolo 5. Le domande 14 e 15 servono per il Capitolo 7, e le domande 6, 7, 8 e 12 per i Capitoli da 8 a 10.

## Misura e integrazione

1. Sia $f(x) = x$ su $[0, 1]$. Trova $\|f\|_1$, $\|f\|_2$ e $\|f\|_\infty$.
2. Dimostra che $f(x) = 1/x$ su $[1, \infty)$ appartiene a $L^2$ ma non a $L^1$.
3. Scrivi la disuguaglianza di Hölder con $p = q = 2$ per $f(x) = x$ e $g(x) = 1 - x$ su $[0, 1]$. Calcola entrambi i membri.
4. Trova la funzione $a + bx$ più vicina a $x^2$ in $L^2[0, 1]$. Verifica che la differenza è ortogonale a $1$ e a $x$.
5. Il funzionale $\Lambda f = f(0) + \int_0^1 f(x) \, dx$ è positivo e lineare su $C[0, 1]$. Trova la misura $\mu$ tale che $\Lambda f = \int f \, d\mu$. Qual è la norma di $\Lambda$ rispetto alla norma del sup?

## Algebra lineare

6. Sia $A$ la matrice con righe $(1, i)$ e $(2, 1 + i)$. Trova la sua aggiunta $A^*$. Verifica che $\langle Ae_2, e_1 \rangle = \langle e_2, A^* e_1 \rangle$ rispetto al prodotto scalare di A2.
7. Sia $A$ la matrice con righe $(0, 2)$ e $(1/2, 0)$. Trova i suoi autovalori, il suo raggio spettrale e la sua norma operatore rispetto alla norma euclidea su $\mathbb{R}^2$. Calcola $\|A^k\|^{1/k}$ e trova il suo limite per $k \to \infty$.
8. Trova gli autovalori della matrice con righe $(2, 1, 0)$, $(1, 2, 1)$ e $(0, 1, 2)$. Dimostra che il suo quoziente di Rayleigh vale $2$ per ogni vettore non nullo con $x_2 = 0$. Usa il teorema di Courant e Fischer per trovare l'autovalore intermedio da questo fatto.
9. Siano $e_1, e_2, e_3$ la base standard di $\mathbb{R}^3$. Dai una base del biduale di $\mathbb{R}^3$ e spiega come è legata alla base duale.

## Analisi reale

10. Sia $(Tf)(x) = \int_0^1 xy f(y) \, dy$ su $C[0, 1]$ con la norma del sup. Trova la norma di $T$ e una funzione in cui viene raggiunta.
11. Sia $A$ la matrice $2 \times 2$ con tutti gli elementi uguali a $1/4$. Dimostra che $\|A\| = 1/2$ rispetto alla norma euclidea e che $A^2 = A/2$. Somma la serie di Neumann per $(I - A)^{-1}$ e confronta $\|(I - A)^{-1}\|$ con la maggiorazione $1/(1 - \|A\|)$.
12. Dimostra che le funzioni $x^n$ su $[0, 1]$, per $n = 1, 2, 3, \ldots$, formano una famiglia limitata che non è equicontinua. In quale punto manca l'equicontinuità?
13. Dai un sottoinsieme chiuso e raro di $[0, 1]$ con infiniti punti. Perché è raro?

## Topologia

14. Spiega perché $[0, 1]^{[0, 1]}$, con la topologia prodotto, è compatto. Per $t \in [0, 1)$, sia $f_n(t)$ l'$n$-esima cifra binaria di $t$, nello sviluppo che non finisce con tutti 1, e poni $f_n(1) = 0$. Dimostra che nessuna sottosuccessione di $(f_n)$ converge. Perché questo dimostra che lo spazio non è metrizzabile?
15. Spiega perché $[0, 1]^{\mathbb{N}}$, con la topologia prodotto, è compatto. Dimostra che una successione di punti di $[0, 1]^{\mathbb{N}}$ converge esattamente quando converge ogni coordinata. Poi spiega come un ragionamento diagonale trova una sottosuccessione convergente di ogni successione.
