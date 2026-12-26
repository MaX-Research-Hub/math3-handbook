---
title: Riepilogo
source: content/N9-partial-differential-equations/03-laplace-equation/summary.md
source_hash: "e6735815"
translator: agent
reviewed_by: ""
---

- Una funzione di classe $C^2$ è armonica se e solo se il suo valore in ogni punto è la sua media su ogni sfera centrata nel punto la cui palla chiusa è contenuta nell'insieme (@thm:plp-mean-value). Una funzione continua con questa proprietà è armonica e ha derivate di ogni ordine (@thm:plp-converse).
- Le funzioni armoniche radiali sono $A \log r + B$ per $n = 2$ e $A r^{2-n} + B$ per $n \ge 3$ (@prop:plp-radial). I moti rigidi e le dilatazioni conservano l'armonicità (@prop:plp-rotation).
- Su un aperto connesso, una funzione armonica che raggiunge un massimo interno è costante. Su ogni aperto limitato il massimo sulla chiusura si trova sul bordo (@thm:plp-strong-maximum).
- Il problema di Dirichlet su un insieme limitato ha al più una soluzione e un errore nei valori al bordo non cresce (@cor:plp-uniqueness). Funzioni quadratiche maggiorano e minorano le soluzioni di $-\Delta u = f$ (@prop:plp-bound).
- Sia $u$ armonica e supponi che un punto del bordo abbia una palla interna in cui $u$ è minore che nel punto. Allora la derivata esterna in quel punto è positiva, se esiste (@thm:plp-hopf). Così la soluzione del problema di Neumann è unica a meno di una costante su un insieme connesso (@cor:plp-neumann).
- Le derivate di ordine $k$ di una funzione armonica $u$ in $x$ sono al più $(nk/r)^k \max |u|$ (@prop:plp-gradient). Perciò le funzioni armoniche sono analitiche (@prop:plp-analytic), quelle limitate su $\mathbb{R}^n$ sono costanti (@cor:plp-liouville) e i limiti uniformi sono armonici (@prop:plp-limits).
- Per $u \ge 0$ armonica, il massimo su un compatto di un insieme connesso è al più una costante per il minimo (@thm:plp-harnack). Una successione crescente converge ovunque o in nessun punto (@cor:plp-harnack-principle).
- Una funzione localmente integrabile tale che $\int u \, \Delta\varphi \, dx = 0$ per ogni funzione test è armonica, a meno di una modifica su un insieme di misura nulla (@thm:plp-weyl).
- Le funzioni subarmoniche stanno sotto la loro media (@def:plp-subharmonic). Il massimo di due e il sollevamento su una palla sono di nuovo subarmoniche (@prop:plp-subharmonic-rules, @prop:plp-lift).
- Le equazioni a cinque punti soddisfano un principio del massimo discreto e il loro errore è al più $M h^2/48$ se $|u_{xxxx}| \le M$ e $|u_{yyyy}| \le M$ (@prop:plp-five-point). Il metodo di rilassamento converge per $0 < \omega < 2$ (@prop:plp-relax).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $M_u(x, r)$ | la media di $u$ sulla sfera di raggio $r$ centrata in $x$ | @sec:plp-mean-values |
| $\omega_n$ | il volume della palla unitaria; la sfera unitaria ha area $n$ volte questo valore | @sec:plp-mean-values |
| $dS$ | la misura superficiale sul bordo | @sec:plp-mean-values |
| $\partial_\nu u$ | la derivata nella direzione del versore normale esterno | @sec:plp-hopf |
| $C_c^\infty(U)$ | le funzioni lisce che si annullano fuori da un compatto di $U$ | @sec:plp-weyl |
| $r_x$ | un raggio fino al quale $v(x)$ è al più la media di $v$ | @sec:plp-subharmonic |
| $V$ | il sollevamento armonico di $v$ su una palla | @sec:plp-subharmonic |
| $\Delta_h$ | il laplaciano a cinque punti su una griglia di passo $h$ | @sec:plp-discrete |
| $\omega$ | il fattore di rilassamento | @sec:plp-discrete |
