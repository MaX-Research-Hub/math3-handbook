---
title: Serie di funzioni
source: content/N6-measure/06-convergence-theorems/07-mct-series.md
source_hash: "19d06d88"
translator: agent
reviewed_by: ""
---

La @prop:mct-series integra una serie di funzioni non negative termine a termine, senza alcuna condizione. Per una serie con termini di entrambi i segni, la convergenza dominata dà la stessa regola sotto una condizione.

::: corollary cor:mct-series-signed
Siano $g_1, g_2, \dots$ misurabili con $\sum_k \int |g_k| \, d\mu < \infty$. Allora la serie $\sum_k g_k(x)$ converge assolutamente per quasi ogni $x$, la sua somma è integrabile e
$$ \int \sum_{k=1}^{\infty} g_k \, d\mu = \sum_{k=1}^{\infty} \int g_k \, d\mu . $$
:::

::: proof
Sia $G = \sum_k |g_k|$. Per la @prop:mct-series, $\int G = \sum_k \int |g_k| < \infty$, quindi $G$ è integrabile e finita quasi ovunque (@prop:lint-finite-ae). Dove $G(x) < \infty$, la serie converge assolutamente. Le somme parziali $\sum_{k \le n} g_k$ hanno inviluppo $G$, quindi il @thm:mct-dominated ci permette di scambiare il limite con l'integrale.
:::

## Il sogno del secondo anno

Una matricola che pensa che $(a + b)^n = a^n + b^n$ commette un errore. Un'uguaglianza che sembra un errore dello stesso tipo è invece vera:
$$ \int_0^1 x^{-x} \, dx = \sum_{n=1}^{\infty} n^{-n} = 1 + \frac14 + \frac1{27} + \frac1{256} + \cdots . $$
Si chiama «sogno del secondo anno». La @fig:mct-sophomore mostra entrambi i membri.

::: figure fig:mct-sophomore {fig=n6-mct-sophomore width=0.95}
A sinistra: il grafico di $x^{-x}$ su $(0, 1]$. Parte da $1$, ha massimo $e^{1/e} \approx 1.44$ in $x = \frac1e$, e torna a $1$. L'area sotto è $1.29129$. A destra: le somme parziali di $\sum_n n^{-n}$, che dopo sei termini distano da quest'area meno di $2 \cdot 10^{-6}$.
:::

::: proposition prop:mct-sophomore
$$ \int_0^1 x^{-x} \, dx = \sum_{n=1}^{\infty} \frac{1}{n^n} \approx 1.2912859971 . $$ {#eq:mct-sophomore}
:::

::: proof
Su $(0, 1]$, $x^{-x} = e^{-x \ln x}$, e $-x \ln x \ge 0$. La serie esponenziale dà
$$ x^{-x} = \sum_{k=0}^{\infty} \frac{(-x \ln x)^k}{k!} , $$
una serie di funzioni continue non negative. Quindi la @prop:mct-series dà
$$ \int_0^1 x^{-x} \, dx = \sum_{k=0}^{\infty} \frac{1}{k!} \int_0^1 (-x \ln x)^k \, dx . $$
Poni $x = e^{-u}$, con $u$ da $\infty$ a $0$ e $dx = -e^{-u} \, du$. Allora $-x \ln x = u e^{-u}$, e gli integrali sono integrali di Riemann impropri di funzioni continue non negative, quindi coincidono con gli integrali di Lebesgue (@thm:lint-improper). Con $v = (k + 1) u$ e la funzione gamma,
$$ \int_0^1 (-x \ln x)^k \, dx = \int_0^\infty u^k e^{-(k + 1) u} \, du = \frac{\Gamma(k + 1)}{(k + 1)^{k + 1}} = \frac{k!}{(k + 1)^{k + 1}} . $$
Quindi la somma è $\sum_{k \ge 0} (k + 1)^{-(k + 1)} = \sum_{n \ge 1} n^{-n}$.
:::

La serie converge rapidamente. Per $n > N$ si ha $n^{-n} \le (N + 1)^{-n}$, quindi la coda dopo $N$ termini è al più una somma geometrica:
$$ \sum_{n > N} \frac{1}{n^n} \le \sum_{n > N} \frac{1}{(N + 1)^n} = \frac{1}{N (N + 1)^N} . $$ {#eq:mct-sophomore-tail}

::: algorithm alg:mct-sophomore (Entrambi i membri del sogno del secondo anno)
1. dato il numero di termini $N$ e il numero di strisce $M$
2. poni $S = \sum_{n=1}^{N} n^{-n}$ e $T = \frac{1}{N (N + 1)^N}$
3. poni $h = \frac1M$ e $Q = h \sum_{i=0}^{M - 1} x_i^{-x_i}$ con i punti medi $x_i = (i + \frac12) h$
4. restituisci $S$, la maggiorazione $T$ di $\sum_n n^{-n} - S$, e la somma per punti medi $Q$
:::

Le somme parziali per $N = 1, \dots, 6$ sono $1$, $1.25$, $1.287037$, $1.290943$, $1.291263$ e $1.291285$. Con $N = 12$ la stima $T$ è minore di $10^{-14}$. Le somme per punti medi convergono più lentamente: i loro errori per $M = 10, 100, 1000$ sono circa $2.0 \cdot 10^{-3}$, $2.9 \cdot 10^{-5}$ e $3.8 \cdot 10^{-7}$. La derivata di $x^{-x}$ ha una singolarità logaritmica in $0$, quindi l'errore si riduce di circa $70$ volte, e non $100$, ogni volta che $M$ diventa $10$ volte più grande. Il pacchetto Go `limits` esegue questi passi, e i suoi test confrontano entrambi i membri con $1.2912859970626636$.

## Il primo lemma di Borel-Cantelli

Integrare una serie di indicatrici dà una breve dimostrazione di un risultato di P1 (@thm:borel-cantelli-first). Per insiemi $A_1, A_2, \dots$, l'insieme $\limsup_n A_n$ è l'insieme dei punti che appartengono a infiniti $A_n$.

::: proposition prop:mct-borel-cantelli
Siano $A_1, A_2, \dots \in \mathcal{A}$ con $\sum_n \mu(A_n) < \infty$. Allora $\mu(\limsup_n A_n) = 0$: quasi ogni punto appartiene solo a un numero finito di $A_n$.
:::

::: proof
Sia $C = \sum_n \mathbf{1}_{A_n}$. Allora $C(x)$ conta gli insiemi $A_n$ che contengono $x$, e $\limsup_n A_n = \{C = \infty\}$. Per la @prop:mct-series, $\int C \, d\mu = \sum_n \mu(A_n) < \infty$. Quindi $C < \infty$ quasi ovunque, per la @prop:lint-finite-ae.
:::

La dimostrazione dà più di quella di P1: l'integrale del conteggio, $\int C \, d\mu$, è $\sum_n \mu(A_n)$. In una probabilità è il numero medio di insiemi che contengono un punto. La @fig:mct-borel-cantelli mostra il conteggio per due successioni di archi messi uno dopo l'altro sulla circonferenza $[0, 1)$.

::: figure fig:mct-borel-cantelli {fig=n6-mct-borel-cantelli width=0.95}
Il conteggio $C_K(x) = \sum_{n \le K} \mathbf{1}_{A_n}(x)$ per $K = 5, 20, 60$, per archi $A_n$ messi uno dopo l'altro su $[0, 1)$, il primo a partire da $0$. A sinistra: archi di lunghezza $\frac{1}{n^2}$. La loro lunghezza totale è $\frac{\pi^2}{6} \approx 1.64$, quindi fanno più di un giro e poi si fermano, e $C_K \le 2$ per ogni $K$. A destra: archi di lunghezza $\frac1n$. La loro lunghezza totale è infinita, quindi continuano a girare all'infinito, e $C_K$ cresce come $\ln K$ in ogni punto.
:::

::: check chk:mct-series
1. Usa il @cor:mct-series-signed per calcolare $\int_0^1 \sum_{k \ge 1} \frac{(-1)^k x^k}{k^2} \, dx$ come serie.
2. Quanti termini di $\sum n^{-n}$ servono, secondo la stima dell'@eq:mct-sophomore-tail, per un errore minore di $10^{-9}$?
3. Sia $A_n = [0, \frac1n]$ in $[0, 1]$. La somma $\sum_n m(A_n)$ è finita? Trova $\limsup_n A_n$ e la sua misura.
:::
