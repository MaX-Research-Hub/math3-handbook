---
title: Sei pronto?
source: content/P1-probability/00-front/02-p1-are-you-ready.md
source_hash: "a6987d96"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro usa da N1 Analisi e da D1 Matematica discreta, e alcune da F1 Dimostrazioni. Ha 15 domande. Svolgile con una matita e senza computer. Di solito servono circa 40 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:p1-answers, e ogni risposta indica la sezione che insegna la competenza corrispondente.

Se rispondi bene a 12 o più domande, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella relativa risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande 1, 2 e 9 servono dal Capitolo 1 in poi, la domanda 3 dal Capitolo 2, e la domanda 8 dal Capitolo 3. Le domande 4 e 5 servono per il Capitolo 4, e la domanda 11 per i Capitoli 3, 4 e 6. La domanda 10 serve per i Capitoli 5 e 9, la domanda 12 per il Capitolo 6, e la domanda 13 per i Capitoli 5 e 11. La domanda 14 serve per i Capitoli 10 e 11, la domanda 15 per i Capitoli 11 e 12, e le domande 6 e 7 per il Capitolo 12.

## Calcolo combinatorio e probabilità finita

1. Si lanciano cinque monete equilibrate. Qual è la probabilità di ottenere esattamente due teste?
2. Quanti dei numeri interi $1, 2, \ldots, 100$ sono divisibili per 2 o per 3?
3. Si lanciano due dadi equilibrati. Sapendo che la somma è 8, qual è la probabilità che il primo dado mostri 6? Gli eventi «il primo dado è pari» e «la somma è 7» sono indipendenti?
4. Si sceglie una permutazione casuale di $\{1, 2, \ldots, n\}$, con tutte le $n!$ permutazioni equiprobabili. Un punto fisso è un numero $i$ che la permutazione manda in $i$. Trova il numero atteso di punti fissi, usando variabili indicatrici.
5. Si lancia una moneta equilibrata 100 volte, e sia $X$ il numero di teste. Trova la varianza di $X$. Usa la disuguaglianza di Chebyshev per maggiorare $\mathbb{P}(|X - 50| \ge 10)$.

## Ricorrenze e grafi

6. Risolvi la ricorrenza $a_n = a_{n - 1} + 2 a_{n - 2}$ per $n \ge 2$, con $a_0 = 0$ e $a_1 = 1$.
7. Nel grafo ciclico $C_6$, quanti cammini di lunghezza 2 partono da un vertice fisso e ci tornano? $C_6$ ha un cammino chiuso di lunghezza dispari? Quale tra $C_5$ e $C_6$ è bipartito?

## Insiemi e funzioni

8. Sia $f : A \to B$ una funzione, e siano $T, U \subseteq B$ e $S, S' \subseteq A$. Dimostra che $f^{-1}(T \cap U) = f^{-1}(T) \cap f^{-1}(U)$ e $f^{-1}(B \setminus T) = A \setminus f^{-1}(T)$. È vero che $f(S \cap S') = f(S) \cap f(S')$ per ogni $f$? Dimostralo o dai un controesempio.

## Serie, integrali e limiti

9. Quale delle serie $\sum_{k \ge 1} \frac{1}{k^2}$, $\sum_{k \ge 1} \frac{1}{k}$ e $\sum_{k \ge 1} \frac{(-1)^{k + 1}}{k}$ converge? Quale converge assolutamente?
10. Per $|x| < 1$, trova la somma di $\sum_{k \ge 1} k x^{k - 1}$. Deduci il valore di $\sum_{k \ge 1} k \left(\frac{1}{2}\right)^k$.
11. Calcola $\int_0^\infty x e^{-2x} \, dx$.
12. Sapendo che $\int_{-\infty}^\infty e^{-x^2} \, dx = \sqrt{\pi}$, calcola $\int_{-\infty}^\infty e^{-x^2 / 2} \, dx$.
13. Trova $\lim_{n \to \infty} \left(1 - \frac{3}{n}\right)^n$.
14. Scrivi lo sviluppo di Taylor di $\ln(1 + x)$ in 0 fino al termine in $x^2$, con un resto $o(x^2)$. Usa questo sviluppo per trovare il limite di $\left(1 + \frac{t}{\sqrt{n}}\right)^n e^{-t \sqrt{n}}$ per $n \to \infty$, per un reale $t$ fissato.
15. Usa la formula di Stirling per dimostrare che $\binom{2n}{n} / 4^n$ è vicino a $\frac{1}{\sqrt{\pi n}}$ per $n$ grande. Stima la probabilità di ottenere esattamente 50 teste in 100 lanci di una moneta equilibrata.
