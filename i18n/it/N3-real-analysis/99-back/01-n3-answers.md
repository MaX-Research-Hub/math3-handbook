---
title: "Risposte a «Sei pronto?»"
source: content/N3-real-analysis/99-back/01-n3-answers.md
source_hash: "c064db74"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:n3-are-you-ready all'inizio del libro. Dopo ogni risposta, tra parentesi, trovi la sezione di N1 o di F1 che spiega l'argomento. Se hai sbagliato una domanda, leggi quella sezione e poi rifai la domanda.

1. Ciascun elemento $1 - 1/n$ è minore di 1, quindi 1 è un maggiorante di $A$. Sia $b < 1$. Per la proprietà archimedea esiste un $n$ tale che $1/n < 1 - b$, e allora $1 - 1/n > b$. Quindi $b$ non è un maggiorante e $\sup A = 1$. Il numero 1 non appartiene ad $A$, quindi $A$ non ha elemento massimo. L'elemento minimo è $0$, per $n = 1$, quindi $\inf A = 0$. (N1, Sezioni 1.3 e 1.4.)
2. La distanza dal limite è $\left|\frac{2n + 1}{n + 3} - 2\right| = \frac{5}{n + 3} < \frac{5}{n}$. Sia $\varepsilon > 0$ e scegliamo un intero $N > 5/\varepsilon$. Per $n \ge N$ la distanza è minore di $5/N < \varepsilon$. (N1, Sezione 2.2.)
3. Prendiamo $\varepsilon = 1$. Esiste un $N$ tale che $|x_n - x_N| < 1$ per ogni $n \ge N$, quindi $|x_n| < |x_N| + 1$ per questi $n$. Il massimo tra $|x_1|, \dots, |x_{N-1}|$ e $|x_N| + 1$ è un maggiorante di $|x_n|$ per tutta la successione. La successione $s_n$ non è una successione di Cauchy. La differenza $s_{2n} - s_n = \frac{1}{n + 1} + \dots + \frac{1}{2n}$ ha $n$ termini, ciascuno almeno $\frac{1}{2n}$, quindi è almeno $\frac{1}{2}$ per ogni $n$. (N1, Sezione 3.4.)
4. Ogni successione limitata di numeri reali ammette una sottosuccessione convergente. I termini di indice pari sono $x_{2k} = 1 + \frac{1}{2k}$ e convergono a 1. I termini di indice dispari convergono a $-1$. (N1, Sezione 3.3.)
5. La funzione $f(x) = x^3 + x - 1$ è continua, con $f(0) = -1 < 0$ e $f(1) = 1 > 0$. Il teorema dei valori intermedi dà una soluzione in $(0, 1)$. Se $x < y$, allora $x^3 < y^3$, quindi $f(x) < f(y)$. Dunque $f$ è strettamente crescente e ha al più uno zero. (N1, Sezione 6.1.)
6. Su $[0, 1]$ la funzione è uniformemente continua: $|x^2 - y^2| = |x + y| \, |x - y| \le 2|x - y|$, quindi $\delta = \varepsilon/2$ funziona. Su $\mathbb{R}$ non lo è. Prendiamo $\varepsilon = 1$, $x = n + \frac{1}{n}$ e $y = n$. Allora $|x - y| = \frac{1}{n}$ è piccolo quanto si vuole, ma $x^2 - y^2 = 2 + \frac{1}{n^2} > 1$. (N1, Sezione 6.4.)
7. Per $x = y$ non c'è nulla da dimostrare. Per $x \ne y$ il teorema di Lagrange dà un $c$ compreso tra $x$ e $y$ tale che $\sin x - \sin y = \cos c \, (x - y)$. Poiché $|\cos c| \le 1$, segue la disuguaglianza. (N1, Sezione 8.3.)
8. Sull'intervallo $[\frac{k-1}{n}, \frac{k}{n}]$ il valore minimo di $f$ è $\frac{k-1}{n}$ e quello massimo è $\frac{k}{n}$. La somma inferiore è $L_n = \sum_{k=1}^n \frac{k - 1}{n^2} = \frac{n - 1}{2n}$ e la somma superiore è $U_n = \sum_{k=1}^n \frac{k}{n^2} = \frac{n + 1}{2n}$. La differenza $U_n - L_n = \frac{1}{n}$ tende a 0, quindi $f$ è integrabile per il criterio di Riemann. L'integrale è compreso tra $L_n$ e $U_n$ per ogni $n$, quindi vale $\frac{1}{2}$. (N1, Sezioni 10.2 e 10.3.)
9. Per $0 \le x < 1$ le potenze $x^n$ tendono a 0, e per $x = 1$ sono tutte uguali a 1. Il limite non è continuo in 1, ma ogni $x^n$ è continua. Un limite uniforme di funzioni continue è continuo, quindi la convergenza non è uniforme. Per la serie, $\left|\frac{\sin nx}{n^2}\right| \le \frac{1}{n^2}$ per ogni $x$, e $\sum \frac{1}{n^2}$ converge. Il criterio di Weierstrass dà la convergenza uniforme su $\mathbb{R}$. (N1, Sezioni 14.1, 14.3 e 14.5.)
10. Per la prima serie il rapporto tra due termini consecutivi è $\frac{|x|}{2}$, quindi il raggio è 2. Per la seconda serie il rapporto è $(n + 1)|x|$, che tende a infinito per ogni $x \ne 0$. Quindi il raggio è 0 e la serie converge solo per $x = 0$. (N1, Sezione 15.1.)
11. Esiste un $\varepsilon > 0$ tale che per ogni $\delta > 0$ esiste un $x$ con $|x - a| < \delta$ e $|f(x) - f(a)| \ge \varepsilon$. (F1, Sezioni 2.3 e 2.4.)
12. L'immagine è $f([-1, 2]) = [0, 4]$. Le controimmagini sono $f^{-1}([1, 4]) = [-2, -1] \cup [1, 2]$ e $f^{-1}((-\infty, 0)) = \emptyset$. In generale $f(f^{-1}(B)) = B \cap [0, \infty)$. Questo non è $B$ quando $B$ contiene un numero negativo, per esempio quando $B = (-\infty, 0)$. (F1, Sezione 5.2.)
13. Per ogni successione, $a_n - a_n = 0 \to 0$, quindi $\sim$ è riflessiva. Se $a_n - b_n \to 0$, allora $b_n - a_n = -(a_n - b_n) \to 0$, quindi $\sim$ è simmetrica. Se $a_n - b_n \to 0$ e $b_n - c_n \to 0$, allora la somma $a_n - c_n$ delle due tende a 0, quindi $\sim$ è transitiva. (F1, Sezione 6.3, e N1, Sezione 2.4.)
14. Scriviamo ogni numero razionale come frazione $p/q$ ridotta ai minimi termini, con $q \ge 1$. L'applicazione $p/q \mapsto (p, q)$ da $\mathbb{Q}$ a $\mathbb{Z} \times \mathbb{N}$ è iniettiva. Il prodotto di due insiemi numerabili è numerabile, e un sottoinsieme di un insieme numerabile è numerabile. Quindi $\mathbb{Q}$ è numerabile. (F1, Sezioni 10.3 e 10.4.)
15. Supponiamo che le successioni $s_1, s_2, s_3, \dots$ siano tutte le successioni a valori in $\{0, 1\}$. Definiamo una nuova successione $t$ ponendo $t(n) = 1 - s_n(n)$. Per ogni $n$, la successione $t$ differisce da $s_n$ nella posizione $n$, quindi $t$ non è nell'elenco. Questa contraddizione dimostra che l'insieme non è numerabile. (F1, Sezione 10.5.)
