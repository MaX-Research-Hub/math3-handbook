---
title: Esercizi
source: content/F5-computability/14-time/exercises.md
source_hash: "c8098c1c"
translator: agent
reviewed_by: ""
---

::: exercise exr:pnp-successor {level=1}
Trova il numero medio di passi di Succ sulle $2^n$ parole di lunghezza $n \ge 1$, e confrontalo con $t_{\mathrm{Succ}}(n)$.
:::

::: exercise exr:pnp-polynomial {level=1}
Dimostra che $\mathrm{TIME}(t_1) \subseteq \mathrm{TIME}(t_2)$ quando $t_1 = O(t_2)$, e che P è chiuso rispetto a unione, intersezione e complementare.
:::

::: exercise exr:pnp-bh {level=1}
La parola $\langle \mathrm{Pal} \rangle \# 0110 \# 1^{10}$ appartiene a $\mathrm{BH}$? Appartiene a $\mathrm{BH}$ con $1^{16}$ al posto di $1^{10}$?
:::

::: exercise exr:pnp-pal-two-tapes {level=2}
Scrivi la tavola di una macchina a due nastri che funziona come Pal2 della @sec:turm-variants, e dimostra che impiega $3n + 4$ passi su ogni parola di lunghezza $n$.
:::

::: exercise exr:pnp-simulation {level=2}
Valuta il limite @eq:turm-square-bound per Pal2 su $0^{64}$, con $t = 3n + 4$ e $k = 2$, e confrontalo con i $26\,467$ passi della simulazione.
:::

::: exercise exr:pnp-np-sigma {level=2}
Dimostra che NP è chiuso rispetto a unione e intersezione, e che $A \in \mathrm{NP}$ quando $A \le_p B$ e $B \in \mathrm{NP}$.
:::

::: exercise exr:pnp-two-step {level=2}
Conta le clausole della tavola di Parity con $u = 1$, $m = 0$ e $T = 2$ mediante l'@eq:pnp-tableau-count. La formula è soddisfacibile?
:::

::: exercise exr:pnp-unit-add {level=2}
Sia $P$ un programma a registri senza $\mathrm{mul}$ che viene eseguito con costo unitario $U$ su ingressi di lunghezza binaria $n$. Dimostra che il suo costo logaritmico è al massimo $U(1 + 3(n + U))$.
:::

::: exercise exr:pnp-bh-exp {level=2}
Dimostra che $\mathrm{BH}_2$ è decidibile in tempo $2^{O(m)}$, dove $m$ è la lunghezza dell'ingresso.
:::

::: exercise exr:pnp-multitape-general {level=2}
Dimostra che la macchina a un nastro del @thm:turm-multitape impiega al massimo $(4k + 23) t^2$ passi prima della pulizia quando $1 \le n \le t$. Che cosa succede quando $t < n$?
:::

::: exercise exr:pnp-register-div {level=3}
Aggiungi l'istruzione $\mathrm{div}(i, j, k)$, che pone $R_i = \lfloor R_j / R_k \rfloor$ per $R_k > 0$. Estendi la parte 1 del @thm:pnp-register-cost con la divisione in colonna.
:::

::: exercise exr:pnp-two-way-tableau {level=3}
Scrivi direttamente la tavola limitata per una macchina con nastro illimitato dai due lati, con le celle $-T, \dots, T$. Quante clausole ha?
:::

::: exercise exr:pnp-conp {level=3}
Dimostra che $\mathrm{NP} = \mathrm{coNP}$ se qualche insieme NP-completo appartiene a coNP.
:::

::: exercise exr:pnp-bh-np-complete {level=3}
Sia $\mathrm{BH}_N$ l'insieme delle parole $\langle M \rangle \# x \# 1^t$ tali che $M$ si ferma su $x \# y$ entro $t$ passi per un certo $y$ con $|y| = t$. Dimostra che $\mathrm{BH}_N$ è NP-completo.
:::

::: exercise exr:pnp-cook1971 {level=4 source=cook1971}
Cook dimostrò che riconoscere le tautologie in forma normale disgiuntiva è difficile quanto la soddisfacibilità, prima che coNP avesse un nome. Dimostra con il @thm:ckl-cook-levin che queste tautologie formano un insieme coNP-completo.
:::

::: exercise exr:pnp-baker1975 {level=4 source=baker1975}
Svolgi la costruzione di $B$ nella @sec:pnp-relativize. Specifica quali parole le macchine interrogano, e dimostra che $L_B \notin \mathrm{P}^B$.
:::

::: exercise exr:pnp-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/time`.

1. Costruisci la tavola di Parity per ogni parola di lunghezza $4$ con $T = 5$, e risolvela. Quante sono soddisfacibili?
2. Stampa il numero di clausole di Parity con $m = 4$ celle libere per $T = 5, \dots, 10$, e confronta con l'@eq:pnp-tableau-count. A che cosa tende $N / (T + 1)^2$?
:::

::: exercise exr:pnp-lean {level=2 lean=true}
In Mathlib, dimostra che l'identità su `Bool` è calcolabile in tempo polinomiale con `Turing.idComputableInPolyTime`, e che il suo limite di tempo è il polinomio costante $1$.
:::

::: lean exr:pnp-lean
:::
