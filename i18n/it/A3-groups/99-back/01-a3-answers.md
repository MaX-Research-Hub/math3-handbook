---
title: Risposte al test
source: content/A3-groups/99-back/01-a3-answers.md
source_hash: "37aa7bc8"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:a3-are-you-ready all'inizio del libro. Dopo ogni risposta, tra parentesi c'è la sezione di F1 o A1 che spiega l'argomento. Se hai sbagliato una domanda, leggi quella sezione e poi rifai la domanda.

1. $(f \circ g)(x) = f(x^2) = 2x^2 + 1$ e $(g \circ f)(x) = (2x + 1)^2 = 4x^2 + 4x + 1$. Non sono uguali: per $x = 1$ la prima vale 3 e la seconda vale 9. La funzione $f$ è una biiezione con inversa $f^{-1}(y) = (y - 1)/2$, poiché $f(f^{-1}(y)) = y$ e $f^{-1}(f(x)) = x$ per ogni $x$ e $y$ reali. (F1, Sezioni 5.3 e 5.5.)
2. Siano $f : A \to B$ e $g : B \to C$ iniettive, e sia $g(f(a)) = g(f(a'))$. Poiché $g$ è iniettiva, $f(a) = f(a')$. Poiché $f$ è iniettiva, $a = a'$. Quindi $g \circ f$ è iniettiva. (F1, Sezione 5.4.)
3. $x - x = 0$ è un intero, quindi $\sim$ è riflessiva. Se $x - y$ è un intero, anche $y - x = -(x - y)$ lo è, quindi $\sim$ è simmetrica. Se $x - y$ e $y - z$ sono interi, anche la loro somma $x - z$ lo è, quindi $\sim$ è transitiva. La classe di $x$ contiene $x - \lfloor x \rfloor$, che sta in $[0, 1)$. Due numeri in $[0, 1)$ differiscono di meno di 1, quindi se la loro differenza è un intero, è 0. Quindi la classe ha esattamente un elemento in $[0, 1)$. (F1, Sezione 6.3.)
4. La prima regola è ben definita: se $a \equiv b \pmod 6$, allora 6 divide $a - b$, quindi 6 divide $2a - 2b$, e $[2a] = [2b]$. La seconda regola non è ben definita: $[0] = [6]$ in $\mathbb{Z}_6$, ma $[0] \ne [6] = [2]$ in $\mathbb{Z}_4$. (F1, Sezione 6.5.)
5. Per $n = 1$ esiste una sola biiezione, e $1! = 1$. Supponi la tesi per $n$, e siano $X$ e $Y$ con $n + 1$ elementi. Fissa $x$ in $X$. Una biiezione $X \to Y$ manda $x$ in uno degli $n + 1$ elementi $y$ di $Y$, e poi si restringe a una biiezione da $X \setminus \{x\}$ su $Y \setminus \{y\}$. Per l'ipotesi ce ne sono $n!$ per ogni $y$, quindi ci sono $(n + 1) \cdot n! = (n + 1)!$ biiezioni in tutto. (F1, Sezioni 7.2 e 7.5.)
6. $k! \, (p - k)! \binom{p}{k} = p!$, e $p$ divide $p!$. Ciascun fattore di $k!$ e di $(p - k)!$ è minore di $p$, quindi $p$ non divide nessuno di essi, e per il lemma di Euclide $p$ non divide $k! \, (p - k)!$. Il lemma di Euclide dà ancora che $p$ divide $\binom{p}{k}$. Inoltre $\binom{6}{3} = 20 \equiv 2 \pmod 3$. (F1, Sezioni 7.6 e 9.1.)
7. $252 = 1 \cdot 198 + 54$, $198 = 3 \cdot 54 + 36$, $54 = 1 \cdot 36 + 18$ e $36 = 2 \cdot 18$, quindi $d = 18$. Sostituendo all'indietro si ottiene $18 = 54 - 36 = 4 \cdot 54 - 198 = 4 \cdot 252 - 5 \cdot 198$, quindi $u = 4$ e $v = -5$. (F1, Sezioni 8.4 e 8.5.)
8. Dopo $\operatorname{lcm}(4, 6, 10) = 60$ passi. (F1, Sezione 8.5.)
9. $5 \cdot 7 = 35 = 2 \cdot 17 + 1$, quindi l'inverso è 7. Una classe $a$ ha un inverso modulo 12 esattamente quando $\gcd(a, 12) = 1$, quindi le classi sono 1, 5, 7 e 11. (F1, Sezione 9.5.)
10. $3^6 \equiv 1 \pmod 7$ per il piccolo teorema di Fermat, e $100 = 16 \cdot 6 + 4$, quindi $3^{100} \equiv 3^4 = 81 \equiv 4 \pmod 7$. Inoltre $36 = 2^2 \cdot 3^2$, quindi $\varphi(36) = 36 \cdot \tfrac{1}{2} \cdot \tfrac{2}{3} = 12$. (F1, Sezione 9.5.)
11. $x = 8$ è una soluzione, poiché $8 = 2 \cdot 3 + 2$ e $8 = 5 + 3$. Per il teorema cinese dei resti, le soluzioni sono gli interi $x \equiv 8 \pmod{15}$. (F1, Sezione 9.6.)
12. $AB = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$ e $BA = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$, quindi $AB \ne BA$. $A^2 = I$, quindi $A^{-1} = A$, e $B^{-1} = \begin{bmatrix} 1 & -1 \\ 0 & 1 \end{bmatrix}$. (A1, Sezioni 3.2 e 3.3.)
13. $\det(AB) = \det A \det B = 1 \cdot 1 = 1$. Inoltre $\det A \det A^{-1} = \det I = 1$, quindi $\det A^{-1} = 1$. (A1, Sezione 7.6.)
14. Le inversioni sono le coppie di posizioni $(1, 2)$, $(1, 5)$, $(3, 5)$ e $(4, 5)$, in cui un elemento maggiore precede uno minore. Sono 4, quindi il segno è $(-1)^4 = 1$. Dopo che due elementi cambiano posto, il segno è $-1$. (A1, Sezione 7.4.)
15. $R^{\mathsf T} R = I$, poiché $\cos^2\theta + \sin^2\theta = 1$ e le due colonne sono ortogonali. Se $P^{\mathsf T} P = I$ e $Q^{\mathsf T} Q = I$, allora $(PQ)^{\mathsf T} PQ = Q^{\mathsf T} P^{\mathsf T} P Q = I$. Per la rotazione di $90°$, $R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$, $SR = \begin{bmatrix} 0 & -1 \\ -1 & 0 \end{bmatrix}$ e $RS = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$. Sono diverse: $SR$ è la riflessione rispetto alla retta $y = -x$ e $RS$ è la riflessione rispetto alla retta $y = x$. (A1, Sezione 10.6.)
