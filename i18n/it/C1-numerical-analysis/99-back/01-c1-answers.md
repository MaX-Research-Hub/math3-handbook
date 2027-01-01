---
title: Risposte alla prova d'ingresso
source: content/C1-numerical-analysis/99-back/01-c1-answers.md
source_hash: "a7868e2e"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:c1-are-you-ready all'inizio del libro. Dopo ogni risposta, le parentesi indicano la sezione che insegna quell'abilità. Se hai sbagliato una domanda, leggi quella sezione e poi rifai la domanda.

1. Il polinomio di Taylor è $T_3(x) = 1 + x + x^2/2 + x^3/6$ e il resto è $e^{\xi} x^4/24$ per un $\xi$ compreso tra $0$ e $x$. Per $0 \le x \le 1/2$, $e^{\xi} \le e^{1/2} < 1.65$ e $x^4 \le 1/16$, quindi l'errore è al massimo $1.65/384 < 0.0043$. (N1, Sezioni 9.1 e 9.2.)
2. Se $a = b$ non c'è nulla da dimostrare. Altrimenti il teorema del valor medio fornisce un $\xi$ compreso tra $a$ e $b$ tale che $\sin a - \sin b = \cos \xi \, (a - b)$, e $\lvert \cos \xi \rvert \le 1$. (N1, Sezione 8.3.)
3. Su $[0, 1]$ il coseno decresce da $1$ a $\cos 1 \approx 0.540$, quindi $g$ manda $[0, 1]$ in $[0.540, 1]$, che è contenuto in $[0, 1]$. Inoltre $\lvert g'(x) \rvert = \sin x \le \sin 1 \approx 0.841$. Per il teorema delle contrazioni, $g$ ha esattamente un punto fisso $r$ in $[0, 1]$, e $x_n \to r$ per ogni punto di partenza in $[0, 1]$, con $\lvert x_n - r \rvert \le (\sin 1)^n \lvert x_0 - r \rvert$. Il punto fisso è $r \approx 0.739085$. (N1, Sezione 13.3.)
4. Il passo di Newton è $x_{n+1} = x_n - (x_n^2 - 2)/(2x_n)$. Quindi $x_1 = 1 + 1/2 = 3/2$ e $x_2 = 3/2 - (1/4)/3 = 17/12 \approx 1.416667$. L'errore di $x_2$ è circa $0.00245$ e un passo ulteriore dà $577/408$, con un errore di circa $2 \cdot 10^{-6}$. (N1, Sezione 13.4.)
5. Con $h = 1/2$ la formula dà $h(f(0)/2 + f(1/2) + f(1)/2) = \frac12(0 + \frac14 + \frac12) = 3/8$. L'integrale vale $1/3$, quindi l'errore è $3/8 - 1/3 = 1/24$. Qui $f'' = 2$ e la stima è $1 \cdot \frac14 \cdot 2/12 = 1/24$. La stima è raggiunta, poiché $f''$ è costante. (N1, Sezione 13.5.)
6. La funzione $x - x^2$ vale $0$ agli estremi e ha il suo valore massimo $1/4$ in $x = 1/2$, quindi il massimo è $1/4$. Su $[0, 1/2]$, $\sup \lvert x^n \rvert = 2^{-n} \to 0$, quindi la convergenza è uniforme. Su $[0, 1)$, $\sup x^n = 1$ per ogni $n$, quindi non lo è. (N1, Sezione 14.2.)
7. $y_1(t) = 1 + \int_0^t 1 \, ds = 1 + t$ e $y_2(t) = 1 + \int_0^t (1 + s) \, ds = 1 + t + t^2/2$. Per il teorema del valor medio, $\lvert \sin y - \sin z \rvert \le \lvert y - z \rvert$, come nella domanda 2. (N1, Sezione 17.6.)
8. $y_1 = 1 + 0.25 \cdot (-2) = 0.5$ e $y_2 = 0.5 + 0.25 \cdot (-1) = 0.25$. Il valore esatto è $e^{-1} \approx 0.3679$, quindi l'errore è circa $0.118$. (N1, Sezione 17.7.)
9. Le somme delle colonne dei valori assoluti sono $4$ e $6$, quindi $\lVert A \rVert_1 = 6$. Le somme delle righe sono $3$ e $7$, quindi $\lVert A \rVert_\infty = 7$. (A2, Sezione 13.1; N2, Sezione 1.4.)
10. La matrice jacobiana ha righe $(2x, 2y)$ e $(y, x)$. In $(2, 1)$ le sue righe sono $(4, 2)$ e $(1, 2)$ e il suo determinante è $8 - 2 = 6$. (N2, Sezione 4.4.)
11. Sottrai 2 volte la riga 1 dalla riga 2 e 4 volte la riga 1 dalla riga 3. Si ottengono le righe $(2, 1, 1)$, $(0, 1, 1)$ e $(0, 3, 5)$. Poi sottrai 3 volte la riga 2 dalla riga 3, ottenendo $(0, 0, 2)$. Quindi $L$ ha righe $(1, 0, 0)$, $(2, 1, 0)$ e $(4, 3, 1)$, e $U$ ha righe $(2, 1, 1)$, $(0, 1, 1)$ e $(0, 0, 2)$. (A1, Sezione 3.7.)
12. $l_{11} = \sqrt{4} = 2$, $l_{21} = 2/2 = 1$ e $l_{22} = \sqrt{5 - 1} = 2$. Quindi $L$ ha righe $(2, 0)$ e $(1, 2)$. (A1, Sezione 12.5.)
13. Per una matrice simmetrica definita positiva i valori singolari sono gli autovalori. Gli autovalori di $B$ sono $3$ e $1$, quindi $\kappa_2(B) = 3$. Gli autovalori di $C$ sono $1.999$ e $0.001$, quindi $\kappa_2(C) = 1999$. Una variazione relativa $\varepsilon$ in $\mathbf{b}$ modifica la soluzione di al più $\kappa_2 \varepsilon$ in termini relativi, e la stima può essere raggiunta. Quindi $C$ può trasformare una piccola variazione in una variazione circa 2000 volte maggiore, mentre $B$ no. (A1, Sezione 13.4.)
14. I dischi hanno centro $4$ e raggi $1$, $2$ e $1$. La matrice è simmetrica, quindi i suoi autovalori sono reali e appartengono a $[4 - 2, 4 + 2] = [2, 6]$. Nessun autovalore è $0$, quindi la matrice è invertibile, e ogni autovalore è positivo, quindi la matrice simmetrica è definita positiva. La seconda matrice ha autovalori $1/2$ e $-1/2$, quindi il suo raggio spettrale è $1/2$ e le sue potenze tendono alla matrice nulla. (A2, Sezioni 13.2 e 13.4.)
15. Con $\omega = e^{-2\pi i/4} = -i$, $X_k = \frac12 \sum_{j=0}^{3} (-i)^{jk} x_j$. Si ottiene $X_0 = 2$, $X_1 = \frac12(1 - 2i - 1) = -i$, $X_2 = \frac12(1 - 2 + 1) = 0$ e $X_3 = \frac12(1 + 2i - 1) = i$. Quindi $\lVert X \rVert^2 = 4 + 1 + 0 + 1 = 6 = 1 + 4 + 1 + 0 = \lVert x \rVert^2$. (A2, Sezione 8.7.)
