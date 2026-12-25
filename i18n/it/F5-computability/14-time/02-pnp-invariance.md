---
title: Invarianza polinomiale
source: content/F5-computability/14-time/02-pnp-invariance.md
source_hash: "6ca24abc"
translator: agent
reviewed_by: ""
---

Il tempo polinomiale resta lo stesso con più nastri e con programmi a registri, ma non quando la moltiplicazione costa un passo.

::: definition def:pnp-time-class (Classi di tempo)
Una macchina di Turing *decide* $A \subseteq \{ 0, 1 \}^*$ se si ferma su ogni parola $w$, con $1$ sotto la testina quando $w \in A$ e $0$ quando $w \notin A$. $\mathrm{TIME}(t)$ è la classe degli insiemi decisi da una macchina a un nastro $M$ con $t_M(n) = O(t(n))$, e
$$ \mathrm{P} = \bigcup_{k \ge 1} \mathrm{TIME}(n^k) . $$
:::

::: lean def:pnp-time-class
:::

## Più nastri

::: theorem thm:pnp-multitape (Più nastri costano un quadrato) {lean="none: the proof builds a simulation of several tapes on one and counts its steps, and it is long"}
Sia $M$ una macchina con $k$ nastri che decide $A$, con $t = t_M(n) \ge n \ge 1$. Allora una macchina a un nastro decide $A$ in al massimo $(t + 1)(4t + 2k + 5) + 2t + 3 + c\,t$ passi su parole di lunghezza $n$, per una costante $c$. Quindi $A \in \mathrm{TIME}(t^2)$, e P non cambia se le macchine possono avere più nastri.
:::

::: proof
Prendiamo la $M'$ del @thm:turm-multitape e sostituiamo $n \le t$ nell'@eq:turm-square-bound. La pulizia richiede al massimo $c_0(n + t) \le 2c_0 t$ passi, quindi basta $c = 2c_0$. Poiché $t \ge 1$ il limite è al massimo $(4k + 23 + c) t^2$.
:::

Il quadrato non si può eliminare in generale: Pal2 richiede $3n + 4$ passi, e per il @thm:kolm-palindromes ogni macchina a un nastro per i palindromi richiede tempo dell'ordine di $n^2$.

## Programmi a registri

::: theorem thm:pnp-register-cost (Programmi a registri e macchine) {lean="none: this library has no cost model for register programs with arithmetic yet"}
Gli ingressi e le uscite sono numeri in binario, senza zeri iniziali, con $0$ come parola vuota, e $n$ è la lunghezza dell'ingresso.

1. Per ogni programma a registri $P$ con aritmetica esistono una macchina $M$ con più nastri e una costante $c$ tali che $M$ si ferma esattamente quando $P$ si ferma, con la stessa uscita. Se l'esecuzione di $P$ ha costo logaritmico $C$, allora $M$ richiede al massimo $c(n + C)^2$ passi.
2. Per ogni macchina a un nastro $M$ esistono un programma a registri $P$ senza $\mathrm{mul}$ e una costante $c$ tali che $P$ si ferma esattamente quando $M$ si ferma, con il nastro di $M$ codificato nei suoi registri. Se $M$ richiede $t$ passi, $P$ ha costo unitario al massimo $c(n + t + 1)$ e costo logaritmico al massimo $c(n + t + 1)^2$.
:::

::: proof
1. $M$ conserva ogni registro su un nastro proprio, in binario e a partire dalla cifra meno significativa, con altri tre nastri di lavoro. Un'istruzione con costo $\lambda$ copia prima gli operandi sui nastri di lavoro, così che $i = j$ non crei problemi. Una passata con riporto o prestito esegue $\mathrm{inc}$, $\mathrm{dec}$, $\mathrm{add}$, $\mathrm{sub}$ o $\mathrm{half}$ in al massimo $c_0 \lambda$ passi. L'istruzione $\mathrm{mul}$ somma una copia spostata di $R_j$ per ogni cifra di $R_k$, al massimo $\lambda$ passate. L'ingresso e l'uscita richiedono $O(n + C + 1)$ passi, e $\sum \lambda^2 \le (\sum \lambda)^2 = C^2$.
2. Seguiamo il @thm:turm-regm-simulates con la base $d = 2^b \ge |\Gamma|$ e il nastro nei numeri $L$ e $R$ dell'@eq:turm-move-numbers. Moltiplicare per $d$ richiede $b$ istruzioni $\mathrm{add}(i, i, i)$, $\lfloor R / d \rfloor$ richiede $b$ istruzioni $\mathrm{half}$, e $R \bmod d = R \mathbin{\dot -} d \lfloor R / d \rfloor$. $P$ sposta prima le cifre del proprio ingresso in $R$ partendo dalla meno significativa, con $R := d R + i$ per l'indice $i$ di ciascuna, in $O(n)$ istruzioni. Poi ogni passo di $M$ costa al massimo $c$ istruzioni. Le celle non vuote sono al massimo $n + t$, quindi ogni istruzione ha costo al massimo $1 + 3b(n + t + 2)$.
:::

Quindi, per entrambe le parti e per il @thm:pnp-multitape, un insieme è in P esattamente quando un programma a registri lo decide con costo logaritmico limitato da un polinomio in $n$.

## Costo unitario

Con il costo unitario $\mathrm{mul}$ rompe questa corrispondenza, poiché l'elevamento al quadrato raddoppia la lunghezza di un numero in un solo passo. Il programma Square è
$$ \mathrm{inc}(2), \ \mathrm{inc}(2), \ \mathrm{dec}(1, 6), \ \mathrm{mul}(2, 2, 2), \ \mathrm{dec}(3, 3), \ \mathrm{add}(0, 2, 3), \ \mathrm{halt} , $$
dove $R_3 = 0$ rende $\mathrm{dec}(3, 3)$ un salto alla riga $3$.

::: proposition prop:pnp-unit-cost (Il costo unitario non è polinomiale) {lean="none: this library has no cost model for register programs with arithmetic yet"}
Sull'ingresso $n$, Square ha costo unitario $3n + 4$ e ha come uscita $2^{2^n}$, con $2^n + 1$ cifre binarie. Ogni macchina di Turing che calcola $n \mapsto 2^{2^n}$ in binario richiede almeno $2^n + 1 - \ell(n)$ passi su $n$.
:::

::: proof
Dopo $r$ giri delle righe da $3$ a $5$, di tre istruzioni ciascuna, $R_1 = n - r$ e $R_2 = 2^{2^r}$. Poi $\mathrm{dec}(1, 6)$ salta e $\mathrm{add}$ copia $R_2$ in $R_0$, quindi il costo unitario è $2 + 3n + 2$. L'uscita ha $2^n + 1$ celle non vuote, e al massimo $\ell(n)$ di esse contenevano l'ingresso. Un passo scrive una cella.
:::

Poiché $\ell(n) \le 3n + 4$, nessun polinomio nel costo unitario limita il tempo di una macchina di Turing, a differenza del costo logaritmico del @thm:pnp-register-cost.

Sull'ingresso $10$, `Run` dà a Square il costo unitario $34$ e il costo logaritmico $4188$, con $1025$ cifre in uscita (@fig:pnp-unit-cost).

::: figure fig:pnp-unit-cost {fig=f5-pnp-unit-cost width=1.0}
Square sugli ingressi $n = 0, \dots, 10$, su scala logaritmica. Il costo unitario $3n + 4$ cresce lentamente, mentre la lunghezza $2^n + 1$ dell'uscita e il costo logaritmico raddoppiano a ogni $n$.
:::

La **tesi di Cobham-Edmonds** afferma che i problemi risolvibili in pratica sono quelli in P [@cobham1965; @edmonds1965]. Come la tesi di Church-Turing (@def:murec-church-turing), non può essere dimostrata.

::: check chk:pnp-invariance
1. Una macchina con tre nastri lavora in tempo $5n^2 + n$. Quale esponente dà il @thm:pnp-multitape per un nastro?
2. Perché la dimostrazione del @thm:pnp-register-cost copia prima gli operandi?
3. Che uscita dà Square sull'ingresso $3$, e con quale costo unitario?
:::
