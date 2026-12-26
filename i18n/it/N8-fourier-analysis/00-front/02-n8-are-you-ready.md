---
title: Sei pronto?
source: content/N8-fourier-analysis/00-front/02-n8-are-you-ready.md
source_hash: "3e24a7e7"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze di N5, *Analisi complessa*, e N7, *Analisi funzionale*, che questo libro usa, e quelle di N6, *Misura*, N3, *Analisi reale*, e A2, *Algebra lineare avanzata*, che stanno fra i loro prerequisiti. Ha 15 domande. Svolgile con una matita e senza computer. Di solito bastano circa 45 minuti. Le risposte sono alla fine del libro, nella @sec:n8-answers, e ogni risposta indica la sezione di N5, N6, N7, N3 o A2 che insegna la competenza.

Se ne fai giuste 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella sua risposta prima di arrivare al capitolo che la richiede. Le domande 4, 5, 7, 8, 10 e 15 servono a partire dal Capitolo 1, e le domande 2 e 14 a partire dal Capitolo 2. Le domande 9 e 12 sono necessarie per il Capitolo 3, e le domande 1, 3 e 6 per il Capitolo 5. La domanda 11 è necessaria per il Capitolo 6, e la domanda 13 per il Capitolo 9.

## Analisi complessa

1. Calcola $\int_{-\infty}^{\infty} dx/(1 + x^2)$ con il teorema dei residui, usando un semidisco nel semipiano superiore. Poi calcola $\int_{-\infty}^{\infty} \cos x/(1 + x^2) \, dx$ nello stesso modo, con $e^{iz}$ al posto di $\cos z$.
2. Per $0 \le r < 1$ sia $P_r(t) = (1 - r^2)/(1 - 2r\cos t + r^2) = \sum_{n \in \mathbb{Z}} r^{|n|} e^{int}$. Calcola l'integrale di Poisson $\frac{1}{2\pi}\int_{-\pi}^{\pi} P_r(\varphi - t)\cos t \, dt$. Quale funzione armonica di $x + iy = re^{i\varphi}$ è?

## Misura e integrazione

3. Calcola $\int_{\mathbb{R}^2} e^{-(x^2 + y^2)} \, dx \, dy$ in coordinate polari. Deduci i valori di $\int_{\mathbb{R}} e^{-x^2} \, dx$ e $\int_{\mathbb{R}} e^{-\pi x^2} \, dx$.
4. Trova le norme $\|f\|_1$ e $\|f\|_2$ di $f(x) = e^{-|x|}$ su $\mathbb{R}$.
5. Sia $f = g = 1_{[0, 1]}$ su $\mathbb{R}$. Calcola $f * g$ e le sue norme in $L^1$ e in $L^2$. Verifica la disuguaglianza di Young $\|f * g\|_p \le \|f\|_1 \|g\|_p$ per $p = 1$ e per $p = 2$.
6. Dimostra che $\int_{\mathbb{R}} e^{-x^2}\cos(tx) \, dx$ tende a $\int_{\mathbb{R}} e^{-x^2} \, dx$ per $t \to 0$. Quale teorema permette di scambiare il limite con l'integrale, e con quale funzione dominante?
7. Sia $f(x, y) = e^{-|x| - |y|}$ su $\mathbb{R}^2$. Perché si può integrare $f$ in qualunque ordine? Calcola $\int_{\mathbb{R}^2} f$.
8. Sia $\mu$ la misura di Haar del gruppo della circonferenza $\mathbb{T} = \{z \in \mathbb{C} : |z| = 1\}$ con $\mu(\mathbb{T}) = 1$. Trova la misura dell'arco $\{e^{it} : 0 \le t \le \pi/3\}$.

## Spazi di Hilbert e operatori

9. In $L^2[-\pi, \pi]$, trova la proiezione di $f(x) = x$ sullo spazio generato da $1$, $\cos x$ e $\sin x$. Trova il quadrato della distanza da $f$ a questo spazio.
10. Calcola i coefficienti $c_n = \frac{1}{2\pi}\int_{-\pi}^{\pi} \theta e^{-in\theta} \, d\theta$ della funzione a dente di sega. Che cosa dice la disuguaglianza di Bessel su $\sum_{n=1}^{N} 1/n^2$?
11. Sia $g = 1_{[0, 1]}$ e sia $Tf = f * g$ su $L^2(\mathbb{R})$. Dimostra che $\|T\| \le 1$. Calcola $\|Tf\|_2$ per $f = 1_{[0, n]}$ e trova $\|T\|$.
12. Dai una successione di funzioni su $[0, 1]$ che tende a 0 in $L^2$ e non converge in nessun punto di $[0, 1]$.

## Algebra lineare e analisi reale

13. Per $N = 4$ la trasformata di Fourier discreta di A2 è $X_k = \frac{1}{2}\sum_{j=0}^{3} e^{-2\pi ijk/4} x_j$. Calcola per $x = (1, 1, 0, 0)$ e verifica che $\|X\| = \|x\|$.
14. Trova la variazione totale di $\sin x$ su $[0, 2\pi]$.
15. Dimostra che $\sum_{k=1}^{\infty} \cos(kx)/k^2$ converge uniformemente su $[0, 2\pi]$. Usa il criterio di Weierstrass per maggiorare la distanza tra la sua somma e la somma parziale $\cos x + \cos(2x)/4$.
