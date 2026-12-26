---
title: Sei pronto?
source: content/N9-partial-differential-equations/00-front/02-n9-are-you-ready.md
source_hash: "dd95e8e4"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze di N4, *Equazioni differenziali*, e N8, *Analisi di Fourier*, che questo libro usa, e quelle di N2, N5, N6 e N7, che stanno fra i loro prerequisiti. Ha 15 domande. Svolgile con una matita e senza computer. Di solito bastano circa 45 minuti. Le risposte sono alla fine del libro, nella @sec:n9-answers, e ogni risposta indica la sezione che insegna la competenza.

Se ne fai giuste 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella sua risposta prima di arrivare al capitolo che la richiede. Le domande 1, 2 e 8 servono a partire dal Capitolo 1, e la domanda 4 a partire dal Capitolo 2. Le domande 3, 7 e 11 servono per il Capitolo 3, e la domanda 6 per il Capitolo 4. Le domande 9, 10 e 14 servono per il Capitolo 5, le domande 5 e 13 per il Capitolo 7, la domanda 12 per il Capitolo 8 e la domanda 15 per il Capitolo 11.

## Più variabili

1. Sia $B$ la palla unitaria di $\mathbb{R}^3$, con il versore normale esterno $\nu$ sul suo bordo, e sia $F(x) = x$. Calcola $\int_B \operatorname{div} F \, dx$ e $\int_{\partial B} F \cdot \nu \, dS$. Quale teorema dice che sono uguali?
2. Calcola il laplaciano di $x^2 + y^2 - 2z^2$ su $\mathbb{R}^3$. Poi calcola il laplaciano di $1/|x|$ in un punto $x \neq 0$ di $\mathbb{R}^3$. Scrivi $r = |x|$ e usa $\Delta w(r) = w''(r) + \frac{2}{r}w'(r)$.
3. Calcola $\int_B |x|^2 \, dx$ sulla palla unitaria $B$ di $\mathbb{R}^3$ in coordinate sferiche. Qual è la media di $|x|^2$ su $B$?

## Equazioni differenziali ordinarie

4. Risolvi $x' = x^2$ con $x(0) = a > 0$. Su quale intervallo contenente 0 esiste la soluzione? Che cosa dice la risposta sul flusso del campo $x^2$ su $\mathbb{R}$?
5. Trova tutti i numeri $\lambda$ per cui $-y'' = \lambda y$ con $y(0) = y(1) = 0$ ha una soluzione non nulla, e trova queste soluzioni. Perché nessun $\lambda \le 0$ è fra questi?
6. La funzione di Green di $-y'' = f$ con $y(0) = y(1) = 0$ è $G(x, s) = x(1 - s)$ per $x \le s$ e $s(1 - x)$ per $s \le x$. Calcola $y(x) = \int_0^1 G(x, s) \, ds$ e verifica che $-y'' = 1$.

## Analisi complessa

7. La funzione $u(x, y) = e^x \cos y$ è la parte reale di una funzione olomorfa. Quale? Calcola la media di $u$ sulla circonferenza di raggio 3 centrata in 0.
8. Sia $f$ olomorfa nel disco $|z| < 2$ e sia $|f| \le 1$ in questo disco. Trova una maggiorazione di $|f^{(k)}(0)|$ valida per ogni $f$ di questo tipo.

## Misura e spazi di Hilbert

9. Calcola $\int_{\mathbb{R}^n} e^{-|x|^2/(4t)} \, dx$ per $t > 0$.
10. Sia $g$ limitata e misurabile su $\mathbb{R}$, e sia $F(t) = \int_{\mathbb{R}} e^{-tx^2} g(x) \, dx$ per $t > 0$. Dimostra che $F'(t) = -\int_{\mathbb{R}} x^2 e^{-tx^2} g(x) \, dx$. Quale funzione dominante ti serve vicino a un dato $t_0 > 0$?
11. Sia $\eta$ una funzione liscia su $\mathbb{R}$, non negativa, nulla fuori da $(-1, 1)$ e con integrale 1. Sia $\eta_\varepsilon(x) = \varepsilon^{-1}\eta(x/\varepsilon)$ con $0 < \varepsilon < 1$, e sia $g = 1_{[-1, 1]}$. Dove $\eta_\varepsilon * g$ è uguale a 1, e dove è uguale a 0?
12. Sia $\ell(f) = \int_0^1 x f(x) \, dx$ sullo spazio di Hilbert reale $L^2[0, 1]$. Trova la funzione $w$ tale che $\ell(f) = \langle f, w \rangle$ per ogni $f$, e trova $\|\ell\|$.
13. Sia $e_1, e_2, \ldots$ un sistema ortonormale completo di uno spazio di Hilbert, e sia $T(\sum a_k e_k) = \sum k^{-2} a_k e_k$. Perché $T$ è compatto? Trova il valore massimo di $\langle Tv, v \rangle$ sui vettori unitari $v$ ortogonali a $e_1$.

## Analisi di Fourier

14. Trova una soluzione $u(\theta, t)$ di $u_t = u_{\theta\theta}$ sulla circonferenza con $u(\theta, 0) = \cos\theta + \cos 3\theta$. Quale dei suoi due termini è più grande in $\theta = 0$ per $t = 1$, e quante volte?
15. Usa la trasformata di Fourier di N8, $\hat{f}(\xi) = \int f(x)\,e^{-2\pi i x\xi}\,dx$. Sia $f$ una funzione di Schwartz su $\mathbb{R}$. L'equazione $u - u'' = f$ ha una soluzione di Schwartz $u$. Esprimi $\hat{u}$ con $\hat{f}$. Perché il denominatore non si annulla mai, e che cosa non funziona per $u + u'' = f$?
