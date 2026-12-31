---
title: Sei pronto?
source: content/P2-statistics/00-front/02-p2-are-you-ready.md
source_hash: "80b5e2bd"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro utilizza da P1, *Probabilità*, A1, *Algebra lineare*, A2, *Algebra lineare avanzata*, N1, *Analisi* e N2, *Analisi in più variabili*. Contiene 15 domande. Svolgile con una matita e senza computer, ma puoi usare una tavola della legge normale. La maggior parte delle persone impiega circa 45 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:p2-answers, e ogni risposta indica la sezione che insegna la competenza corrispondente.

Se rispondi bene a 12 domande o più, inizia dal Capitolo 1. Se ne sbagli una, leggi la sezione indicata nella risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande da 1 a 4 e la 7 sono necessarie dal Capitolo 1 in poi. Le domande 5, 6, 8, 10 e 14 sono necessarie per il Capitolo 2, e le domande 3, 13 e 15 per i Capitoli 3 e 4. Le domande 9, 11 e 12 sono necessarie per i Capitoli da 10 a 12.

## Probabilità

1. Una moneta equilibrata viene lanciata 10 volte. Trova la probabilità di ottenere esattamente 7 teste e la probabilità di ottenere almeno 9 teste.
2. $X$ e $Y$ hanno varianze 4 e 9 e covarianza $-1$. Trova $\operatorname{Var}(X + Y)$ e $\operatorname{Var}(2X - Y)$.
3. Si lancia un dado equilibrato ed esce $N$. Poi si lanciano $N$ monete equilibrate e $H$ è il numero di teste. Trova $E H$ e $\operatorname{Var} H$ usando la regola della torre e la formula per la varianza condizionata.
4. $X$ ha legge normale con media 10 e varianza 4. Usa $\Phi(1.5) = 0.9332$ per trovare $P(X > 13)$. Poi trova il numero $c$ tale che $P(X \le c) = 0.975$, dato che $\Phi(1.96) = 0.975$.
5. $X$ ha densità $f(x) = 4x^2 e^{-2x}$ per $x > 0$. Identifica la sua legge e trova $E X$ e $\operatorname{Var} X$.
6. La funzione generatrice dei momenti della legge di Poisson con media $\lambda$ è $\exp(\lambda(e^t - 1))$. Usala per dimostrare che la somma di due variabili di Poisson indipendenti con medie $\lambda$ e $\mu$ ha legge di Poisson con media $\lambda + \mu$.
7. Si lancia un dado equilibrato 600 volte. Usa il teorema del limite centrale con la correzione di continuità per stimare la probabilità di ottenere almeno 115 volte il sei.
8. $U$ ha legge uniforme su $(0, 1)$ e $X = -2 \ln U$. Trova $P(X > x)$ per $x > 0$ e identifica la legge di $X$.

## Algebra lineare

9. Sia $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. Trova gli autovalori di $A$ e una base ortonormale di autovettori. $A$ è definita positiva?
10. Sia $u = \frac{1}{\sqrt 3}(1, 1, 1)$ in $\mathbb{R}^3$ e $P = u u^\top$. Dimostra che $P^\top = P$ e $P^2 = P$. Trova la traccia e il rango di $P$ e di $I - P$. Per $x = (1, 2, 6)$, trova $Px$ e $(I - P)x$.
11. Adatta la retta $y = a + bx$ ai punti $(0, 1)$, $(1, 3)$, $(2, 4)$ e $(3, 4)$ con il metodo dei minimi quadrati. Scrivi le equazioni normali, risolville e trova i residui.
12. Sia $S = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix}$. Trova la radice quadrata positiva di $S$: la matrice positiva $R$ tale che $R^2 = S$.

## Analisi

13. Trova i punti critici di $f(x, y) = x^2 + xy + y^2 - 3x$ e stabilisci se ognuno è un massimo, un minimo o un punto di sella.
14. Usa le coordinate polari per dimostrare che $\int_{\mathbb{R}^2} e^{-(x^2 + y^2)/2} \, dx \, dy = 2\pi$. Deduci il valore di $\int_{-\infty}^{\infty} e^{-x^2/2} \, dx$.
15. Sia $\ell(p) = 7 \ln p + 13 \ln(1 - p)$ per $0 < p < 1$. Trova il punto in cui $\ell$ è massimo e il valore di $\ell''$ in quel punto.
