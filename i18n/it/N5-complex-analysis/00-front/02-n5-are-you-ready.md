---
title: Sei pronto?
source: content/N5-complex-analysis/00-front/02-n5-are-you-ready.md
source_hash: "922fc0e7"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro usa da N1 «Analisi», N2 «Analisi in più variabili» e N3 «Analisi reale». Contiene 15 domande. Rispondile con una matita e senza computer. La maggior parte delle persone impiega circa 45 minuti. Le risposte stanno nella parte finale del libro, nella @sec:n5-answers, e ogni risposta indica la sezione di N1, N2 o N3 in cui si insegna la competenza corrispondente.

Se rispondi correttamente a 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata dalla relativa risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande da 8 a 10, 12 e 13 sono necessarie dal Capitolo 1 in poi. Le domande da 1 a 3, 6 e 7 sono necessarie per i Capitoli 2 e 4. Le domande 14 e 15 sono necessarie per il Capitolo 3. Le domande 4 e 5 sono necessarie per i Capitoli 6 e 12, e la domanda 11 è necessaria per il Capitolo 10.

## Serie e integrali

1. Trova il raggio di convergenza di $\sum_{n \ge 1} \frac{n^2 x^n}{3^n}$ e di $\sum_{n \ge 0} \frac{x^n}{n!}$.
2. Scrivi la serie di potenze di $\sin x$ e di $\cos x$ rispetto a 0. Deriva la serie di $\sin x$ termine a termine, e mostra che si ottiene la serie di $\cos x$. Quale teorema consente la derivazione termine a termine?
3. Dimostra che $\sum_{n \ge 1} \frac{1}{n^2}$ converge. Dimostra che $\sum_{n \ge 1} \frac{(-1)^n}{n}$ converge, ma non assolutamente.
4. Stabilisci quali di questi integrali impropri convergono, e trova il valore di quelli che convergono: $\int_0^\infty e^{-x} \, dx$, $\int_1^\infty \frac{dx}{x}$ e $\int_0^\infty \frac{dx}{1 + x^2}$.
5. La funzione gamma è $\Gamma(x) = \int_0^\infty t^{x - 1} e^{-t} \, dt$ per $x > 0$. Calcola $\Gamma(1)$. Mostra con un'integrazione per parti che $\Gamma(x + 1) = x \, \Gamma(x)$, e deduci che $\Gamma(n + 1) = n!$.

## Convergenza uniforme

6. Dimostra che $\sum_{n \ge 1} \frac{x^n}{n^2}$ converge uniformemente su $[-1, 1]$, e che la sua somma è continua lì.
7. Sia $f_n(x) = n x e^{-n x}$ su $[0, 1]$. Dimostra che $f_n(x) \to 0$ per ogni $x$, ma non uniformemente su $[0, 1]$. La successione $f_n$ converge uniformemente su $[a, 1]$ per un numero $a$ con $0 < a < 1$?

## Spazi metrici

8. Quali di questi sottoinsiemi di $\mathbb{R}^2$ sono aperti, quali sono chiusi e quali sono compatti? L'insieme $\{(x, y) : x^2 + y^2 < 1\}$, l'insieme $\{(x, y) : x^2 + y^2 \le 1\}$, la retta $\{(x, y) : y = 0\}$ e la striscia $\{(x, y) : 0 < x \le 1\}$.
9. Enuncia il teorema sul valore massimo di una funzione reale continua su uno spazio metrico compatto. Poi dai un esempio di funzione continua sul disco unitario aperto di $\mathbb{R}^2$ che non sia limitata.
10. Dimostra che la corona circolare $\{p \in \mathbb{R}^2 : 1 < |p| < 2\}$ è connessa per cammini. Dimostra che $\mathbb{R}^2$ privato della retta $y = 0$ non è connesso.
11. Sia $f_n(x) = \sin(n x)$ su $[0, \pi]$. La famiglia $\{f_n\}$ è limitata? È equicontinua? La successione $f_n$ ammette una sottosuccessione che converge uniformemente su $[0, \pi]$?

## Analisi nel piano

12. Trova la matrice jacobiana e il determinante jacobiano di $F(x, y) = (x^2 - y^2, 2xy)$.
13. Dimostra che $u(x, y) = x^2 - y^2$ e $v(x, y) = e^x \cos y$ sono armoniche su $\mathbb{R}^2$.
14. Calcola l'integrale di linea $\int_C (-y \, dx + x \, dy)$, dove $C$ è la circonferenza unitaria percorsa una volta in senso antiorario. Poi verifica il risultato con il teorema di Green.
15. Sia $\mathbf{F}(x, y) = \left( \frac{-y}{x^2 + y^2}, \frac{x}{x^2 + y^2} \right)$ su $\mathbb{R}^2$ privato dell'origine. Calcola l'integrale di linea di $\mathbf{F}$ lungo la circonferenza di raggio 2 centrata nell'origine, percorsa una volta in senso antiorario. Quanto vale l'integrale di linea lungo la circonferenza di raggio 1 centrata in $(3, 0)$, e perché?
