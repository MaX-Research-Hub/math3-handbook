---
title: Risposte al test d'ingresso
source: content/N4-ordinary-differential-equations/99-back/01-n4-answers.md
source_hash: "ca8b1948"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:n4-are-you-ready all'inizio del libro. Dopo ogni risposta, le parentesi indicano la sezione di N1, N2, N3, A1 o A2 che insegna la competenza. Se hai sbagliato una domanda, leggi quella sezione e poi rifai la domanda.

1. Separa le variabili: $y^{-2} \, dy = t \, dt$, quindi $-1/y = t^2/2 + C$. Per $t = 0$ si ottiene $C = -1$, quindi $y = \frac{2}{2 - t^2}$. La soluzione esiste su $(-\sqrt{2}, \sqrt{2})$ e $y \to \infty$ a entrambi gli estremi. (N1, S17.3.)
2. Moltiplica per $e^{2t}$: $(e^{2t} y)' = e^{3t}$. Integra da 0 a $t$ per ottenere $e^{2t} y = \frac{1}{3}(e^{3t} - 1)$, quindi $y = \frac{1}{3}(e^{t} - e^{-2t})$. (N1, S17.4.)
3. Per il teorema di Lagrange, $\sin y - \sin z = \cos c \, (y - z)$ per un $c$ compreso tra $y$ e $z$, e $|\cos c| \le 1$. La funzione $g(y) = y^2$ non è lipschitziana su $\mathbb{R}$, poiché $\frac{g(y) - g(z)}{y - z} = y + z$ non è limitata. Su $[-R, R]$ si ha $|y + z| \le 2R$, quindi $g$ è lipschitziana con costante $2R$. (N1, S17.6, e N3, Sezione 5.5.)
4. Qui $A^2 = -I$, quindi la serie di $e^{tA}$ si separa nelle potenze pari e nelle potenze dispari: $e^{tA} = \cos t \, I + \sin t \, A = \begin{pmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{pmatrix}$. (A1, Sezione 9.5.)
5. Il polinomio caratteristico è $(\lambda - 1)^2 - 4$, quindi gli autovalori sono $3$ e $-1$, con autovettori $(1, 1)$ e $(1, -1)$. Scrivi $(1, 0) = \frac{1}{2}(1, 1) + \frac{1}{2}(1, -1)$. Allora $x(t) = \frac{1}{2} e^{3t} (1, 1) + \frac{1}{2} e^{-t} (1, -1)$. (A1, Sezioni 8.4 e 9.4.)
6. Scrivi $J = 2I + N$ con $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$. Le matrici $2I$ e $N$ commutano e $N^2 = 0$, quindi $e^{tJ} = e^{2t}(I + tN) = e^{2t} \begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$. (A2, Sezione 6.7.)
7. Sì. La matrice è simmetrica con autovalori $3$ e $1$, entrambi positivi. Inoltre, $2x^2 + 2xy + 2y^2 = x^2 + y^2 + (x + y)^2 > 0$ per $(x, y) \ne (0, 0)$. (A1, Sezione 12.4.)
8. La matrice jacobiana è $Df(x, y) = \begin{pmatrix} 1 - y & -x \\ y & -1 + x \end{pmatrix}$. In $(0, 0)$ è $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$, e in $(1, 1)$ è $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$. (N2, Sezione 4.4.)
9. Il gradiente è $(3x^2 - 3, \, 2y)$, che è nullo in $(1, 0)$ e $(-1, 0)$. La matrice hessiana è $\begin{pmatrix} 6x & 0 \\ 0 & 2 \end{pmatrix}$. In $(1, 0)$ è definita positiva, quindi $(1, 0)$ è un minimo locale. In $(-1, 0)$ ha autovalori $-6$ e $2$, quindi $(-1, 0)$ è un punto di sella. (N2, Sezioni 7.3 e 7.4.)
10. Sì. La funzione $\phi(x, y) = x^2 y + y^3$ ha $\nabla \phi = (2xy, \, x^2 + 3y^2) = F$. (N2, Sezione 12.5.)
11. La curva percorre due volte la circonferenza goniometrica in senso positivo, quindi il suo numero di avvolgimento attorno all'origine è 2. (N2, Sezione 12.6.)
12. Per il teorema di Lagrange, $|g(x) - g(y)| \le \frac{1}{2} |x - y|$, poiché $|g'(x)| = \frac{1}{2} |\sin x| \le \frac{1}{2}$. Quindi $g$ è una contrazione con costante $\frac{1}{2}$ e $\mathbb{R}$ è completo. L'equazione $2x = \cos x$ equivale a $x = g(x)$, quindi ha una e una sola soluzione reale, e l'iterazione $x_{n+1} = g(x_n)$ vi converge da qualsiasi punto di partenza. (N3, Sezione 8.1.)
13. Per $|x| \le R$ i termini soddisfano $\left|\frac{x^n}{n!}\right| \le \frac{R^n}{n!}$. La serie $\sum \frac{R^n}{n!}$ converge per il criterio del rapporto, quindi il criterio di Weierstrass dà la convergenza uniforme su $[-R, R]$. (N1, S14.5.)
14. Il rapporto tra il termine di indice $n + 1$ e quello di indice $n$ ha valore assoluto $\frac{x^2}{4(n + 1)^2}$, che tende a 0 per ogni $x$. Quindi il raggio di convergenza è infinito. Da $\Gamma(s + 1) = s \, \Gamma(s)$ si ottiene $\Gamma(5/2) = \frac{3}{2} \cdot \frac{1}{2} \cdot \Gamma(1/2) = \frac{3\sqrt{\pi}}{4}$. (N1, Sezioni 15.1 e 12.7.)
15. Usa $\sin(mt) \sin(nt) = \frac{1}{2}\bigl(\cos((m - n)t) - \cos((m + n)t)\bigr)$. Per $m \ne n$, entrambi i coseni hanno come primitive seni che si annullano in $0$ e in $\pi$, quindi l'integrale è $0$. Per $m = n$, il primo termine è $\frac{1}{2}$ e l'integrale è $\frac{\pi}{2}$. (N1, Sezione 12.3.)
