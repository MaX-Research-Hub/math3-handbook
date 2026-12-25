---
title: Riepilogo
source: content/S24-precalculus/08-sequence-limits/summary.md
source_hash: "228e7e56"
translator: agent
reviewed_by: ""
---

1. All'inizio del capitolo, il tasto del coseno di una calcolatrice, premuto più volte, si stabilizza su $0.739\,085$. Una successione si può raffigurare come punti $(n, a_n)$ e una regola ricorsiva $x_{n+1} = g(x_n)$ come un diagramma a ragnatela tra il grafico di $g$ e la retta $y = x$.
2. La regola di Erone $x_{n+1} = \frac12\left(x_n + \frac{2}{x_n}\right)$ dà $\sqrt2$. Il suo errore soddisfa $x_{n+1} - \sqrt2 = \frac{(x_n - \sqrt2)^2}{2x_n}$, quindi il numero di cifre esatte raddoppia a ogni passo.
3. Un numero $L$ è il limite di $a_n$ se per ogni $\varepsilon > 0$ esiste un $N$ tale che $|a_n - L| < \varepsilon$ per ogni $n \ge N$. Scriviamo $a_n \to L$ oppure $\lim_{n \to \infty} a_n = L$. Avvicinarsi non basta, e non serve che i termini si avvicinino a ogni passo.
4. Una successione ha al massimo un limite, e una successione convergente è limitata. La successione $(-1)^n$ è limitata e non ha limite.
5. Se $a_n \to A$ e $b_n \to B$, allora somme, differenze, prodotti e quozienti (con $B \ne 0$) tendono alle somme, differenze, prodotti e quozienti dei limiti. Le regole richiedono che entrambi i limiti esistano. Per trovare il limite di un quoziente di polinomi in $n$, si divide per la potenza più alta di $n$ presente al denominatore.
6. Il teorema del confronto: se $a_n \le c_n \le b_n$ e $a_n$ e $b_n$ tendono a $L$, allora anche $c_n$ tende a $L$. Con esso si dimostra che $\frac{\sin n}{n} \to 0$, $r^n \to 0$ per $|r| < 1$ e $b^{1/n} \to 1$ per $b > 0$. I limiti passano attraverso $\cos$, $\sin$ e $\sqrt{\phantom{x}}$, quindi un limite di $x_{n+1} = g(x_n)$ soddisfa $g(L) = L$, se il limite esiste.
7. Una successione tende all'infinito se per ogni soglia $M$ tutti i termini da un certo indice in poi sono maggiori di $M$. Essere illimitata non è la stessa cosa. Per termini positivi, $a_n \to \infty$ esattamente quando $\frac{1}{a_n} \to 0$.
8. Se $\frac{a_{n+1}}{a_n} \to \rho < 1$ per termini positivi, allora $a_n \to 0$. Così si ottiene la scala di crescita $\log_2 n$, $n^k$, $b^n$ (con $b > 1$), $n!$, $n^n$: ciascuna cresce più rapidamente della precedente. Una tabella dei primi termini può trarre in inganno.
9. Una successione crescente e limitata superiormente ha un limite, e allo stesso modo una successione decrescente e limitata inferiormente. La dimostrazione dimezza intervalli e usa la completezza dei numeri reali. Con questo teorema si dimostra che il tasto del coseno porta all'unica soluzione di $\cos L = L$ da qualsiasi punto di partenza.
10. $\left(1 + \frac1n\right)^n \to e$ con un errore di circa $\frac{e}{2n}$, e $\left(1 - \frac1n\right)^n \to \frac1e$. Le somme $s_n = \sum_{k=0}^{n} \frac{1}{k!}$ tendono a $e$ molto più rapidamente, con un errore al massimo $\frac{1}{n! \cdot n}$, e questo piccolo errore dimostra che $e$ è irrazionale.
11. I semiperimetri $n\sin\frac{\pi}{n}$ dei poligoni regolari inscritti nella circonferenza goniometrica tendono a $\pi$, con un errore al massimo $\frac{\pi^3}{2n^2}$.

## Simboli

$\lim_{n \to \infty} a_n = L$ e $a_n \to L$ dicono che la successione $a_n$ ha limite $L$. $a_n \to \infty$ dice che tende all'infinito, e $\infty$ non è un numero. La lettera greca $\varepsilon$ è una tolleranza, e $N$ un indice a partire dal quale i termini vi rientrano. Il diagramma a ragnatela di una regola si disegna con il grafico di $g$ e la retta $y = x$. $\lfloor x \rfloor$ è il più grande numero intero minore o uguale a $x$. $p_n = n\sin\frac{\pi}{n}$ è la metà del perimetro del poligono regolare con $n$ lati inscritto nella circonferenza goniometrica.
