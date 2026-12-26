---
title: Risposte alla verifica
source: content/A2-advanced-linear-algebra/99-back/01-a2-answers.md
source_hash: "40f924c7"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:a2-are-you-ready all'inizio del libro. Dopo ogni risposta, le parentesi indicano la sezione di A1 o F1 che insegna quell'abilità. Se hai sbagliato una domanda, leggi quella sezione e poi riprova la domanda.

1. Sottrai due volte la prima equazione dalla seconda: $x_3 = 2$. Allora $x_1 + 2x_2 = -1$. La variabile $x_2 = t$ è libera, e le soluzioni sono $(x_1, x_2, x_3) = (-1 - 2t, t, 2)$ per ogni numero reale $t$. (A1, Sezioni 2.3 e 2.4.)
2. Il determinante è $2 \cdot 3 - 1 \cdot 5 = 1$, quindi l'inversa è $\begin{bmatrix} 3 & -1 \\ -5 & 2 \end{bmatrix}$. Il prodotto $\begin{bmatrix} 2 & 1 \\ 5 & 3 \end{bmatrix} \begin{bmatrix} 3 & -1 \\ -5 & 2 \end{bmatrix}$ è la matrice identità. (A1, Sezione 3.3.)
3. Il polinomio nullo appartiene a $W$. Se $p(1) = 0$ e $q(1) = 0$, allora $(p + q)(1) = 0$ e $(cp)(1) = c \cdot 0 = 0$, quindi $W$ è un sottospazio. I polinomi $x - 1$, $x^2 - 1$ e $x^3 - 1$ appartengono a $W$ e sono linearmente indipendenti, poiché hanno gradi diversi. L'applicazione $p \mapsto p(1)$ da $\mathcal{P}_3$ a $\mathbb{R}$ è suriettiva e ha nucleo $W$, quindi $\dim W = 4 - 1 = 3$, e i tre polinomi formano una base. (A1, Sezioni 4.3, 5.3 e 6.3.)
4. No. $(1, 2, 3) - 2(4, 5, 6) + (7, 8, 9) = (0, 0, 0)$. (A1, Sezione 5.1.)
5. Lo spazio delle colonne e lo spazio delle righe hanno dimensione 3, il rango. Lo spazio nullo ha dimensione $6 - 3 = 3$, e lo spazio nullo di $A^T$ ha dimensione $4 - 3 = 1$. (A1, Sezione 5.6.)
6. $T(1) = 0$, $T(x) = 1$ e $T(x^2) = 2x$, quindi la matrice è $\begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{bmatrix}$. Il nucleo è formato dai polinomi costanti, e l'immagine è $\mathcal{P}_1$, i polinomi di grado al massimo 1. (A1, Sezioni 6.2 e 6.4.)
7. Per un'applicazione lineare $T : V \to W$ con $V$ di dimensione finita, $\dim V = \dim \ker T + \dim \operatorname{im} T$. Qui l'immagine è $\mathbb{R}^3$, quindi il nucleo ha dimensione $5 - 3 = 2$. (A1, Sezione 6.3.)
8. $B - \lambda I = P^{-1} A P - \lambda P^{-1} P = P^{-1}(A - \lambda I)P$. Per la regola del prodotto, $\det(B - \lambda I) = \det(P^{-1}) \det(A - \lambda I) \det(P) = \det(A - \lambda I)$. (A1, Sezioni 7.6 e 8.2.)
9. Il polinomio caratteristico è $(2 - \lambda)^2 - 1 = (\lambda - 1)(\lambda - 3)$. L'autovalore 3 ha autovettore $(1, 1)$, e l'autovalore 1 ha autovettore $(1, -1)$. Quindi $P = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ e $D = \begin{bmatrix} 3 & 0 \\ 0 & 1 \end{bmatrix}$. (A1, Sezioni dalla 8.1 alla 8.4.)
10. L'unico autovalore della prima matrice è 1, e il suo autospazio è lo spazio nullo di $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$, la retta dei multipli di $(1, 0)$. Una sola retta non fornisce una base di autovettori di $\mathbb{R}^2$, quindi la matrice non è diagonalizzabile. La seconda matrice ha polinomio caratteristico $\lambda^2 + 1$, quindi i suoi autovalori sono $i$ e $-i$. (A1, Sezioni 8.5 e 8.6.)
11. La proiezione è $\frac{a \cdot b}{a \cdot a} a = \frac{6}{3}(1, 1, 1) = (2, 2, 2)$. Gram-Schmidt dà $q_1 = \frac{1}{\sqrt{2}}(1, 1, 0)$. Poi $(1, 0, 1) - \frac{1}{2}(1, 1, 0) = \frac{1}{2}(1, -1, 2)$, e $q_2 = \frac{1}{\sqrt{6}}(1, -1, 2)$. (A1, Sezioni 10.4 e 10.5.)
12. Una matrice reale simmetrica ha autovalori reali e una base ortonormale di autovettori, quindi $A = Q D Q^T$ con $Q$ ortogonale e $D$ diagonale. La matrice ha traccia 1 e determinante $-6$, quindi i suoi autovalori sono 3 e $-2$. Un autovalore è negativo, quindi la matrice non è definita positiva. Per esempio, $(1, -2)$ dà il valore $2 - 8 - 4 = -10 < 0$ della forma quadratica. (A1, Sezioni 12.2 e 12.4.)
13. $84 = 2 \cdot 30 + 24$, $30 = 1 \cdot 24 + 6$ e $24 = 4 \cdot 6$, quindi $d = 6$. Risalendo dalla seconda riga, $6 = 30 - 24 = 30 - (84 - 2 \cdot 30) = 3 \cdot 30 - 84$, quindi $u = -1$ e $v = 3$. L'inverso di 7 modulo 11 è 8, poiché $7 \cdot 8 = 56 = 5 \cdot 11 + 1$. (F1, Sezioni 8.4, 8.5 e 9.5.)
14. 5 divide $a - a = 0$, quindi $a \sim a$. Se 5 divide $a - b$, divide anche $b - a = -(a - b)$. Se 5 divide $a - b$ e $b - c$, divide la loro somma $a - c$. Le cinque classi sono gli insiemi di interi con resto 0, 1, 2, 3 e 4 nella divisione per 5. (F1, Sezioni 6.3 e 9.4.)
15. Per ogni $n$, i sottoinsiemi di $\{0, 1, \dots, n\}$ formano un insieme finito. L'insieme dei sottoinsiemi finiti di $\mathbb{N}$ è l'unione di questi insiemi finiti numerabili, quindi è numerabile. L'argomento diagonale di Cantor mostra che $\mathbb{R}$ non è numerabile. (F1, Sezioni 10.3, 10.4 e 10.5.)
