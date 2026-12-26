---
title: Contare i monomi su un cono
source: content/A7-commutative-algebra/09-hilbert-samuel/01-hsam-opening.md
source_hash: "45cd49e2"
translator: agent
reviewed_by: ""
---

Sia $k$ un campo. Una forma di grado $n$ è un polinomio tutti i cui termini hanno grado $n$. In $k[x, y]$ le forme di grado $n$ hanno per base $x^n, x^{n - 1}y, \dots, y^n$, quindi formano uno spazio di dimensione $n + 1$. In $r$ variabili la dimensione è $\binom{n + r - 1}{r - 1}$. La @prop:talg-hilbert-series raccoglie questi numeri in una sola serie:
$$ \sum_{n \ge 0} \binom{n + r - 1}{r - 1} t^n = \frac{1}{(1 - t)^r} . $$ {#eq:hsam-free-series}
Il numero $r$ si legge in due punti. La serie ha un polo di ordine $r$ in $t = 1$, e i coefficienti crescono come un polinomio di grado $r - 1$.

## Forme sul cono

Ora restringiamo le forme in $x, y, z$ al cono $xz = y^2$ della @fig:hsam-opening. Lì due forme coincidono, come elementi dell'anello $S = k[x, y, z]/(xz - y^2)$, quando differiscono per un multiplo di $xz - y^2$. Quante forme indipendenti di grado $n$ restano?

La relazione $y^2 = xz$ elimina ogni quadrato di $y$. Quindi ogni classe di grado $n$ è una combinazione dei monomi
$$ x^a z^b \ (a + b = n), \qquad x^a y z^b \ (a + b = n - 1) , $$ {#eq:hsam-cone-basis}
che sono rispettivamente $n + 1$ e $n$. Per vedere che sono indipendenti, usiamo la sostituzione $x \mapsto u^2$, $y \mapsto uv$, $z \mapsto v^2$. Questa rispetta la relazione, quindi definisce un omomorfismo di anelli $S \to k[u, v]$. I monomi dell'@eq:hsam-cone-basis vanno in $u^{2a}v^{2b}$ e $u^{2a + 1}v^{2b + 1}$, che sono i $2n + 1$ monomi distinti di grado $2n$ in $u, v$. Quindi le forme di grado $n$ sul cono hanno dimensione esattamente $2n + 1$, per ogni $n \ge 0$.

La crescita è lineare, come per il piano, benché il cono abbia più forme del piano in ogni grado $n \ge 1$. Nel grado della crescita si vede la dimensione $2$ della superficie. Nel coefficiente $2$ si vede un'altra cosa: l'equazione ha grado $2$ e, su un campo algebricamente chiuso, una retta generica dello spazio incontra il cono in due punti.

## Il piano del capitolo

La @sec:hsam-graded introduce gli anelli graduati e ne associa uno a ogni anello locale. La @sec:hsam-hilbert dimostra che questi conteggi sono polinomi per $n$ sufficientemente grande. La @sec:hsam-samuel porta il risultato a un anello locale noetheriano $A$ attraverso le lunghezze dei quozienti $A/\mathfrak{m}^n$. La @sec:hsam-three e la @sec:hsam-dimension confrontano il grado della crescita con le catene di primi. Le ultime due sezioni studiano gli elementi che definiscono il punto chiuso e il coefficiente direttore.

Tutti gli anelli sono commutativi con $1$. Scriviamo $\ell(M)$ per la lunghezza di un modulo, e $\ell_A(M)$ quando serve nominare l'anello $A$.

::: check chk:hsam-opening
1. Elenca i monomi dell'@eq:hsam-cone-basis per $n = 2$, con le loro immagini in $k[u, v]$.
2. Quante forme indipendenti di grado $n$ ci sono sul piano $z = 0$ nello spazio, e sulla retta $y = z = 0$?
3. L'unione delle due rette $xy = 0$ nel piano ha l'anello $k[x, y]/(xy)$. Conta le sue forme di grado $n$.
:::
