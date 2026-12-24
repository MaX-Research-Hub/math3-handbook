---
title: Riepilogo
source: content/S18-exponentials-and-logarithms/06-number-e/summary.md
source_hash: "5e7ffa4d"
translator: agent
reviewed_by: ""
---

1. Un capitale al 100% all'anno, con l'interesse accreditato $n$ volte l'anno, cresce fino a $a_n = \left(1 + \frac1n\right)^n$ in un anno. Gli importi aumentano con $n$, ma lentamente: 2, 2.25, 2.441, 2.613 per $n = 1, 2, 4, 12$.
2. La disuguaglianza di Bernoulli $(1 + r)^n > 1 + nr$ per $r \ge -1$, $r \ne 0$ e $n \ge 2$ dimostra che $a_n$ cresce e che $b_n = \left(1 + \frac1n\right)^{n+1}$ decresce.
3. Ciascun $a_m$ è minore di ciascun $b_n$. Quindi $2 \le a_n < 3$ e gli intervalli $[a_n, b_n]$ sono uno dentro l'altro, con ampiezza $b_n - a_n < \frac3n$.
4. Il numero $e = 2.718\,281\,828\,4\dots$ è l'unico numero in tutti gli intervalli $[a_n, b_n]$. Non è una frazione.
5. Al tasso $r$ annuo, gli importi $\left(1 + \frac{r}{n}\right)^n$ tendono a $e^r$. Con capitalizzazione continua, un capitale $P$ cresce fino ad $A = P e^{rt}$ in $t$ anni, e la sua crescita effettiva in un anno è $e^r - 1$.
6. La funzione esponenziale naturale è $x \mapsto e^x$, scritta anche $\exp x$. Poiché $2 < e < 3$, il suo grafico si trova tra $y = 2^x$ e $y = 3^x$.
7. Per $h = \frac1k$, $1 + h < e^h < \frac{1}{1-h}$. Quindi le corde di $y = e^x$ passanti per $(0, 1)$ hanno pendenze che si avvicinano a 1: la pendenza di $y = e^x$ in $(0, 1)$ è 1 e la tangente in quel punto è $y = 1 + x$.
8. Sviluppando le parentesi di $a_n$ si ottiene una somma di termini minori di $\frac{1}{k!}$. La serie $s_j = 1 + 1 + \frac{1}{2!} + \dots + \frac{1}{j!}$ soddisfa $s_j < e \le s_j + \frac{1}{j! \, j}$, quindi fornisce molte cifre decimali di $e$ con pochi termini.
