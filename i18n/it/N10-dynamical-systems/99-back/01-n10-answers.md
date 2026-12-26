---
title: Risposte alla verifica
source: content/N10-dynamical-systems/99-back/01-n10-answers.md
source_hash: "a8fedd21"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:n10-are-you-ready all'inizio del libro. Dopo ogni risposta, tra parentesi trovi la sezione di N1, N2, N3, N4, G1, A1 o A2 che insegna l'abilità. Se hai sbagliato una domanda, leggi quella sezione e poi rifai la domanda.

1. $x_1 = \frac{1}{2}(1 + 2) = \frac{3}{2}$ e $x_2 = \frac{1}{2}\left(\frac{3}{2} + \frac{4}{3}\right) = \frac{17}{12}$. Se $x_n \to L > 0$, fai tendere $n \to \infty$ nella regola: $L = \frac{1}{2}(L + 2/L)$, quindi $L^2 = 2$ e $L = \sqrt{2}$. È il metodo di Newton per $x^2 - 2$. (N1, Sezione 13.4.)
2. Su $[0, 1]$ il coseno decresce da $1$ a $\cos 1 > 0$, quindi manda $[0, 1]$ in se stesso. La sua derivata è $-\sin x$, e in questo intervallo $0 \le \sin x \le \sin 1 < 1$. Per il teorema di Lagrange $g$ è una contrazione dello spazio completo $[0, 1]$ con costante $\sin 1$. Quindi $\cos x = x$ ha una e una sola soluzione in $[0, 1]$, circa $0.739085$, e ogni orbita $x, \cos x, \cos(\cos x), \ldots$ che parte da $[0, 1]$ converge a questa soluzione. (N3, Sezione 8.1, e N1, Sezione 13.3.)
3. Qui $f'(x) = 3x^2 - 1$, che appartiene a $[-1, 2]$ per $x$ in $[-1, 1]$. Quindi $|f'| \le 2$ sull'intervallo, e il teorema di Lagrange dà $|f(x) - f(y)| = |f'(c)| \, |x - y| \le 2|x - y|$. (N1, Sezione 8.3.)
4. La matrice jacobiana di $F$ è $\begin{pmatrix} 1 & 2y \\ 2x & 1 \end{pmatrix}$, che è l'identità in $(0, 0)$. Le sue derivate parziali sono continue e l'identità è invertibile, quindi il teorema della funzione inversa dà un'inversa derivabile in un intorno di $F(0, 0) = (0, 0)$. (N2, Sezione 8.3.)
5. Sì. In base 3, $\frac{1}{4} = 0.020202\ldots$, poiché $\sum_{k \ge 1} 2 \cdot 9^{-k} = \frac{2}{9} \cdot \frac{9}{8} = \frac{1}{4}$. Lo sviluppo usa solo le cifre 0 e 2, quindi $\frac{1}{4}$ non viene mai tolto. Non è un estremo di nessun intervallo tolto. (N3, Sezione 4.7.)
6. Sia $(V_i)$ un ricoprimento aperto di $f(X)$. Gli insiemi $f^{-1}(V_i)$ sono aperti e ricoprono $X$, quindi un numero finito di questi insiemi ricopre $X$, e i $V_i$ corrispondenti ricoprono $f(X)$. La funzione $x \mapsto d(x, f(x))$ è continua, e l'insieme dei punti fissi è l'insieme dei suoi zeri, la controimmagine del chiuso $\{0\}$. Quindi è chiuso. (N3, Sezione 5.4.)
7. Tutti e due. L'insieme è $\pi_0^{-1}(\{0\})$, dove $\pi_0(s) = s_0$ è continua nella topologia prodotto e $\{0\}$ è aperto nello spazio discreto $\{0, 1\}$. Quindi è aperto. Il suo complementare $\pi_0^{-1}(\{1\})$ è aperto per lo stesso motivo, quindi è anche chiuso. (G1, Sezione 3.2.)
8. Il polinomio caratteristico è $(2 - \lambda)(1 - \lambda) - 1 = \lambda^2 - 3\lambda + 1$, con radici $\frac{3 \pm \sqrt{5}}{2}$, circa $2.618$ e $0.382$. Il loro prodotto è $\det A = 1$, quindi una radice maggiore di 1 obbliga l'altra a stare in $(0, 1)$. (A1, Sezione 8.1.)
9. $J^n = \begin{pmatrix} 1 & n \\ 0 & 1 \end{pmatrix}$, per induzione: $J^{n+1} = J^n J = \begin{pmatrix} 1 & n + 1 \\ 0 & 1 \end{pmatrix}$. L'elemento $n$ cresce senza limite, benché i due autovalori siano 1. (A2, Sezione 6.7.)
10. Il polinomio caratteristico è $\lambda^2 - \lambda - 1$, con radici $\frac{1 \pm \sqrt{5}}{2}$. Il raggio spettrale è il numero aureo $\frac{1 + \sqrt{5}}{2} \approx 1.618$. Per la formula di Gelfand $\|A^n\|^{1/n}$ tende al raggio spettrale, per ogni norma di matrice. (A2, Sezione 13.2.)
11. $B^2 = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$, con tutti gli elementi positivi, quindi $B$ è una matrice non negativa primitiva. Per il teorema di Perron-Frobenius, $B$ ha un autovalore positivo semplice, maggiore del modulo di ogni altro autovalore, con un autovettore a elementi positivi. Qui è il numero aureo, con autovettore $\left(\frac{1 + \sqrt{5}}{2}, 1\right)$. (A2, Sezione 13.6.)
12. $x(t) = (a e^{-t}, \, b e^{2t})$ con $(a, b) = x(0)$. La soluzione tende a $0$ se e solo se $b = 0$, cioè quando parte sul primo asse. L'origine è una sella. (N4, Sezione 2.4.)
13. Gli equilibri sono $(0, 0)$, $(1, 0)$ e $(-1, 0)$. La matrice jacobiana è $\begin{pmatrix} 0 & 1 \\ 1 - 3x^2 & 0 \end{pmatrix}$. In $(0, 0)$ i suoi autovalori sono $\pm 1$, quindi l'origine è una sella iperbolica. In $(1, 0)$ sono $\pm i\sqrt{2}$, quindi la linearizzazione non decide niente. La funzione $H = \frac{1}{2}y^2 - \frac{1}{2}x^2 + \frac{1}{4}x^4$ è un primo integrale con un minimo locale stretto in $(1, 0)$, quindi le orbite vicino a $(1, 0)$ sono curve chiuse e $(1, 0)$ è un centro. (N4, Sezioni 9.2 e 11.3.)
14. Lungo le soluzioni, $\dot V = 2x(-x + y) + 2y(-x - y^3) = -2x^2 - 2y^4$. È negativa tranne che nell'origine, e $V$ è positiva tranne che nell'origine. Quindi $V$ è una funzione di Ljapunov stretta e l'origine è asintoticamente stabile. Poiché $V \to \infty$ per $|(x, y)| \to \infty$, ogni soluzione tende all'origine. (N4, Sezione 10.3.)
15. La circonferenza $r = 1$ è un'orbita periodica di periodo $2\pi$. Poni $u = r^{-2}$. Allora $u' = -2(u - 1)$, quindi $u(t) = 1 + (u(0) - 1)e^{-2t}$. Dopo un giro, $t = 2\pi$, e questo dà $P(r) = \left(1 + (r^{-2} - 1)e^{-4\pi}\right)^{-1/2}$. Allora $P(1) = 1$ e $P'(1) = e^{-4\pi} < 1$, quindi il punto fisso $1$ di $P$ attira e l'orbita periodica è stabile. Attira tutte le orbite tranne l'equilibrio nell'origine. (N4, Sezione 12.6.)
