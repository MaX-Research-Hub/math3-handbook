---
title: Sei pronto?
source: content/N10-dynamical-systems/00-front/02-n10-are-you-ready.md
source_hash: "a4ff488d"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro usa da N1, *Analisi*, N2, *Analisi in più variabili*, N3, *Analisi reale*, N4, *Equazioni differenziali*, G1, *Topologia*, A1, *Algebra lineare*, e A2, *Algebra lineare avanzata*. Ha 15 domande. Rispondi con una matita e senza computer. La maggior parte delle persone impiega circa 45 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:n10-answers, e ogni risposta indica la sezione che insegna la competenza corrispondente.

Se hai risposto bene a 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella relativa risposta prima di arrivare al capitolo di questo libro che la usa. Le domande da 1 a 4 servono a partire dal Capitolo 1. Le domande da 5 a 7 servono per i Capitoli da 8 a 10 e il Capitolo 13. Le domande da 8 a 11 servono per i Capitoli 2, 3, 4, 8 e 12. Le domande da 12 a 15 servono per i Capitoli da 1 a 5.

## Iterazione e derivate

1. Sia $x_{n+1} = \frac{1}{2}\left(x_n + \frac{2}{x_n}\right)$ con $x_0 = 1$. Calcola $x_1$ e $x_2$. Dimostra che se la successione ha un limite positivo, il limite è $\sqrt{2}$.
2. Dimostra che $g(x) = \cos x$ manda $[0, 1]$ in se stesso e che lì $|g'(x)| \le \sin 1 < 1$. Che cosa dice allora il principio delle contrazioni riguardo all'equazione $\cos x = x$?
3. Sia $f(x) = x^3 - x$. Dimostra che $|f(x) - f(y)| \le 2|x - y|$ per ogni $x$ e $y$ in $[-1, 1]$.
4. Sia $F(x, y) = (x + y^2, \, y + x^2)$. Perché $F$ ha un'inversa derivabile vicino a $(0, 0)$?

## Insiemi compatti e successioni

5. $\frac{1}{4}$ appartiene all'insieme di Cantor dei terzi medi? Scrivi il suo sviluppo in base 3.
6. Sia $X$ uno spazio metrico compatto e $f \colon X \to X$ un'applicazione continua. Dimostra che $f(X)$ è compatto e che l'insieme dei punti fissi $\{x : f(x) = x\}$ è chiuso.
7. Dai all'insieme $\{0, 1\}^{\mathbb{N}}$ delle successioni $s = (s_0, s_1, \ldots)$ la topologia prodotto, con $\{0, 1\}$ discreto. L'insieme delle successioni con $s_0 = 0$ è aperto? È chiuso?

## Matrici

8. Trova gli autovalori di $A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$. Dimostra che uno di loro è maggiore di 1 e l'altro è compreso tra 0 e 1.
9. Sia $J = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$. Calcola $J^n$ per ogni $n \ge 1$.
10. Trova il raggio spettrale di $A = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$. Qual è il limite di $\|A^n\|^{1/n}$ per $n \to \infty$?
11. Sia $B = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$. Dimostra che tutti gli elementi di $B^2$ sono positive. Che cosa afferma il teorema di Perron-Frobenius riguardo all'autovalore di $B$ di modulo massimo?

## Equazioni differenziali

12. Risolvi $x' = Ax$ con $A = \begin{pmatrix} -1 & 0 \\ 0 & 2 \end{pmatrix}$. Per quali condizioni iniziali la soluzione tende a $0$ al crescere di $t$?
13. Trova gli equilibri di $x' = y$, $y' = x - x^3$. Classifica l'equilibrio in $(0, 0)$ con la linearizzazione. Che cosa dice la linearizzazione in $(1, 0)$, e che cosa aggiunge un primo integrale?
14. Dimostra che $V(x, y) = x^2 + y^2$ è una funzione di Ljapunov per $x' = -x + y$, $y' = -x - y^3$ nell'origine. L'origine è asintoticamente stabile?
15. In coordinate polari sia $r' = r(1 - r^2)$ e $\theta' = 1$. Trova l'orbita periodica. Calcola l'applicazione di Poincaré $P$ sul semiasse positivo delle $x$ e $P'(1)$. L'orbita periodica è stabile?
