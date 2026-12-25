---
title: La tavola limitata
source: content/F5-computability/14-time/05-pnp-cook-levin.md
source_hash: "60085f13"
translator: agent
reviewed_by: ""
---

Il teorema di Church scrive un'esecuzione come un enunciato del primo ordine (@prop:rice-tableau-sentence). Con un limite $T$ sul numero di passi, una formula proposizionale basta: la tavola di D12 (@def:ckl-tableau), qui per macchine con nastro illimitato da un solo lato (@thm:turm-one-way).

Sia $M$ una macchina di questo tipo, che chiamiamo unidirezionale, con $g = |\Gamma| \ge 2$ simboli di nastro e $q = |Q|$ stati. Un *simbolo di cella* è $(\mathord{-}, a)$, una cella senza testina, oppure $(p, a)$, con la testina nello stato $p$; ce ne sono $s = g(q + 1)$. $(p, a)$ è *di arresto* se $\delta(p, a)$ non è definito. In $T$ passi la testina visita solo le celle $0, \dots, T$.

La *regola locale* $f$ dà il simbolo della cella $x$ dopo un passo a partire dai simboli $l$, $c$ e $r$ delle celle $x - 1$, $x$ e $x + 1$, quando al massimo una contiene la testina. La cella $0$ non ha $l$, e la cella $T$ non ha $r$.

1. Se $c = (p, a)$ è di arresto, allora $f = c$. Se $\delta(p, a) = (b, \mathrm{L}, p')$ nella cella $0$, allora $f = (p', b)$. Altrimenti $\delta(p, a) = (b, D, p')$ dà $f = (\mathord{-}, b)$.
2. Se $c = (\mathord{-}, a)$ e $l = (p, e)$ con $\delta(p, e) = (b, \mathrm{R}, p')$, allora $f = (p', a)$.
3. Se $c = (\mathord{-}, a)$ e $r = (p, e)$ con $\delta(p, e) = (b, \mathrm{L}, p')$, allora $f = (p', a)$.
4. In tutti gli altri casi $f = c$.

::: theorem thm:pnp-bounded-tableau (La tavola limitata) {lean="none: the proof builds the tableau formula of a run, and it is long"}
Sia $u$ una parola, $m \ge 0$ e $T \ge 1$ con $|u| + m \le T + 1$. Sia $\varphi$ la formula CNF con una variabile $z_{t, x, \sigma}$ per ogni $0 \le t, x \le T$ e ogni simbolo di cella $\sigma$, e con queste clausole.

(a) Per ogni $t$ e $x$: la clausola $\bigvee_{\sigma} z_{t, x, \sigma}$, e $\neg z_{t, x, \sigma} \vee \neg z_{t, x, \tau}$ per $\sigma \ne \tau$.

(b) Per ogni $x$: la clausola unitaria $z_{0, x, \sigma}$ con $\sigma$ che contiene $u_x$ se $x < |u|$ e $\sqcup$ se $x \ge |u| + m$, e $z_{0, x, \sigma_0} \vee z_{0, x, \sigma_1}$ con $\sigma_i$ che contiene $i$ altrimenti. Questi simboli portano $q_0$ nella cella $0$ e nessuna testina altrove.

(c) Per ogni $t < T$, ogni $x$ e ogni terna $(l, c, r)$ con al massimo una testina: $\neg z_{t, x - 1, l} \vee \neg z_{t, x, c} \vee \neg z_{t, x + 1, r} \vee z_{t + 1, x, f(l, c, r)}$, senza $l$ per $x = 0$ e senza $r$ per $x = T$.

(d) La clausola $\bigvee z_{T, x, \sigma}$ su tutti gli $x$ e tutti gli $\sigma$ di arresto.

Allora $\varphi$ è soddisfacibile esattamente quando $M$ si ferma su $u y$ entro $T$ passi per un certo $y \in \{ 0, 1 \}^m$.
:::

::: proof
Per una parola $y$, sia $h$ il numero di passi di $M$ su $u y$, con $h = \infty$ se non si ferma. Sia $R_t$ la riga di simboli di cella dopo $\min(t, h)$ passi, sulle celle $0, \dots, T$. L'invariante è questo: $R_t$ ha esattamente una testina, in una cella $\le \min(t, h)$; ogni passo sposta la testina di al massimo una cella. Affermiamo che $f$ manda le finestre di $R_t$ in $R_{t + 1}$ per $t < T$. Se $t \ge h$, i casi 1 e 4 copiano ogni cella. Se $t < h$, la testina è in una cella $\le t \le T - 1$; il caso 1 scrive la cella che lascia o mantiene la testina nella cella $0$, i casi 2 e 3 la spostano, e il caso 4 copia il resto. La cella $T + 1$ non contiene mai la testina, quindi l'$r$ mancante in $x = T$ non perde nulla.

Se $h \le T$, prendiamo $z_{t, x, \sigma}$ vera esattamente quando la cella $x$ di $R_t$ è $\sigma$. Allora valgono (a) e (b), vale (c) per l'affermazione, e vale (d) poiché $R_T$ è la configurazione di arresto. Viceversa, prendiamo un'assegnazione che soddisfa $\varphi$. Per (a) ogni cella di ogni riga ha esattamente un simbolo, e per (b) la riga $0$ è $R_0$ per la parola $y$ che essa contiene nelle celle $|u|, \dots, |u| + m - 1$. Per induzione su $t$, la riga $t$ è $R_t$: le sue finestre hanno al massimo una testina per l'invariante, quindi (c) forza la riga $t + 1$ a essere $R_{t + 1}$ per l'affermazione. Per (d), $R_T$ ha un simbolo di arresto. Se $h > T$, allora $R_T$ è la configurazione dopo $T$ passi, e la sua testina è su un simbolo con una riga di $\delta$. Quindi $h \le T$.
:::

::: proposition prop:pnp-tableau-size (Dimensione della tavola) {lean="none: the statement uses the tableau formula, which this library has not stated yet"}
La formula $\varphi$ del @thm:pnp-bounded-tableau ha $(T + 1)^2 s$ variabili e
$$ N = (T + 1)^2 \Bigl( 1 + \frac{s(s - 1)}{2} \Bigr) + (T + 1) + T \bigl( 2 g^2 (1 + 2q) + (T - 1) g^3 (1 + 3q) \bigr) + 1 $$ {#eq:pnp-tableau-count}
clausole, e $N \le (T + 1)^2 \bigl( s^2 + g^3 (1 + 3q) \bigr)$.
:::

::: proof
I quattro termini contano (a), (b), (c) e (d). In (c) le celle $0$ e $T$ hanno coppie, $g^2$ senza testina e $2 q g^2$ con una, e le altre $T - 1$ celle hanno terne, $g^3 + 3 q g^3$. Per il limite, $1 + s(s - 1)/2 \le s^2 / 2$ e $T(T - 1) \le (T + 1)^2$. Poiché $T \le (T + 1)^2 / 4$ e $T + 2 \le 3(T + 1)^2 / 4 \le (T + 1)^2 g^2 q^2 / 2$, i termini rimanenti sono al massimo $(T + 1)^2 s^2 / 2$.
:::

Questo dimostra il teorema di Cook e Levin, che CNF-SAT è NP-completo (@thm:ckl-cook-levin). CNF-SAT è in NP, con un'assegnazione soddisfacente come certificato. Sia $A \in \mathrm{NP}$, con $M$ e $p$ come nella dimostrazione della @prop:pnp-np-sigma-one, in modo che $M$ si fermi su $x \# y$ entro $p(|x|)$ passi o non si fermi affatto. Per il @thm:turm-one-way, parte 2, $M$ può essere unidirezionale. Per $|x| = n$ poniamo $u = x \#$, $m = p(n)$ e $T = n + 1 + p(n)$. Allora $x \in A$ esattamente quando $\varphi$ è soddisfacibile. Le sue $O(T^2)$ clausole hanno al massimo $s$ letterali, tranne (d) che ne ha al massimo $(T + 1) s$, quindi $x \mapsto \varphi$ è una riduzione in tempo polinomiale.

Le finestre legali di D12 (@def:ckl-window) sono le clausole (c).

::: algorithm alg:pnp-tableau (Scrivere la tavola limitata)
Ingressi: una macchina unidirezionale $M$, una parola $u$, un numero $m$ di celle libere e $T \ge 1$ con $|u| + m \le T + 1$.

1. Numera le variabili $z_{t, x, \sigma}$, e scrivi le clausole (a), (b) e (d).
2. Per ogni $t < T$, ogni $x$ e ogni finestra $(l, c, r)$ con al massimo una testina, calcola $f(l, c, r)$ e scrivi la clausola (c).
:::

`Build` scrive la formula, e `Solve` esegue DPLL (@alg:bool-dpll). Il nostro esempio è la macchina unidirezionale Parity, che si muove a destra e a ogni $1$ passa dallo stato $E$ allo stato $O$ o viceversa. Su una cella vuota $E$ prosegue all'infinito, mentre $O$ si muove a sinistra ed entra nello stato di arresto $H$. Quindi si ferma su $w$ esattamente quando $w$ ha un numero dispari di $1$, dopo $|w| + 1$ passi. Qui $g = 3$, $q = 3$ e $s = 12$ (@fig:pnp-tableau, @fig:pnp-clauses).

::: figure fig:pnp-tableau {fig=f5-pnp-tableau width=1.0}
Le righe $R_0, \dots, R_5$ di Parity su $1011$, sulle celle $0, \dots, 5$, con lo stato scritto dove si trova la testina. L'esecuzione si ferma dopo $5$ passi in $H$, quindi la clausola (d) vale.
:::

::: figure fig:pnp-clauses {fig=f5-pnp-clauses width=1.0}
La cella $x = 1$ della @fig:pnp-tableau. La finestra a $t = 1$ ha $l = (\mathord{-}, 1)$, $c = (O, 0)$ e $r = (\mathord{-}, 1)$, e la regola locale dà $(\mathord{-}, 0)$ nella riga $2$. Ogni cella ha $67$ clausole (a), ogni cella interna $270$ clausole (c) per un passo, e le celle $0$ e $T$ ne hanno $63$.
:::

Con $u$ vuota, $m = 4$ e $T = 5$, la formula ha $432$ variabili e $8449$ clausole, e DPLL trova $y = 1110$ in $9$ chiamate. La tavola di D12 per lo stesso caso ha $540$ variabili e $11\,653$ clausole, e `TestD12` verifica che entrambe le formule coincidano con l'esecuzione su tutte le $16$ parole di lunghezza $4$.

::: check chk:pnp-cook-levin
1. Perché le finestre con due testine sono escluse da (c)?
2. Quante variabili ha la formula per Parity con $T = 2$?
3. Perché la dimostrazione del @thm:ckl-cook-levin qui sopra richiede una macchina che si ferma entro $p(|x|)$ passi o non si ferma affatto?
:::
