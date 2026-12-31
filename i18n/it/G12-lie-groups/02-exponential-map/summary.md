---
title: Riepilogo
source: content/G12-lie-groups/02-exponential-map/summary.md
source_hash: "27d2fdbe"
translator: agent
reviewed_by: ""
---

- Se $[X, Y] = 0$, allora $\exp X \exp Y = \exp(X + Y)$ (@lem:gexp-commuting). Un sottogruppo discreto di $\mathbb{R}^n$ ha una base di vettori indipendenti (@lem:gexp-discrete). Quindi un gruppo di Lie abeliano connesso è $T^k \times \mathbb{R}^{n - k}$ (@thm:gexp-abelian).
- La velocità a sinistra di $\exp X(t)$ è $\beta(\operatorname{ad} X) X'$ con $\beta(z) = (1 - e^{-z})/z$ (@thm:gexp-derivative). Quindi $\exp$ è un diffeomorfismo locale in $X$ esattamente quando $\operatorname{ad} X$ non ha autovalori $2\pi i k$ con $k \ne 0$ intero (@cor:gexp-regular).
- Se $C(|X| + |Y|) < \ln 2$ per una norma con $|[X, Y]| \le C|X||Y|$, allora $\exp X \exp Y = \exp(X * Y)$. Qui $X * Y$ è un integrale (@thm:gexp-bch-integral), e una serie di parentesi con un limite per il resto (@thm:gexp-dynkin). I primi termini sono nell'@eq:gexp-low. Per un'algebra di Lie nilpotente è finita, e vale per ogni $X$ e $Y$ (@prop:gexp-nilpotent).
- Due gruppi di Lie sono localmente isomorfi esattamente quando le loro algebre di Lie sono isomorfe (@cor:gexp-local-group).
- Le coordinate di prima e di seconda specie sono carte vicino a $e$ (@prop:gexp-coordinates). In quelle di prima specie il prodotto, l'inverso e tutti gli omomorfismi sono analitici (@prop:gexp-analytic).
- Un omomorfismo continuo è liscio (@thm:gexp-continuous-smooth), quindi la struttura liscia di un gruppo di Lie è determinata dalla sua topologia (@cor:gexp-unique-smooth).
- Un gruppo di Lie non ha sottogruppi piccoli (@prop:gexp-no-small-subgroups). Un gruppo localmente compatto è, su un sottogruppo aperto, un limite di gruppi di Lie (@thm:gexp-gleason-yamabe).
- Una ricorsione calcola le parti di $X * Y$ (@prop:gexp-recursion). Un metodo di splitting ha un errore dell'ordine $h$, e quello simmetrico di ordine $h^2$ (@prop:gexp-splitting).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\exp X$ | l'applicazione esponenziale di $G$ in $X \in \mathfrak{g}$ | @sec:gexp-abelian |
| $g^{-1} g'$ | la velocità a sinistra di una curva $g(t)$ in $G$ | @sec:gexp-derivative |
| $\beta(z)$ | la serie di potenze di $(1 - e^{-z})/z$ | @sec:gexp-derivative |
| $\ell(w)$ | la serie di potenze di $\log w/(w - 1)$ in $1$ | @sec:gexp-bch |
| $X * Y$ | l'elemento $\log(\exp X \exp Y)$ di $\mathfrak{g}$, dato dalla serie | @sec:gexp-bch |
| $Z_n$ | la parte di grado $n$ di $X * Y$ | @sec:gexp-bch |
| $\kappa(z)$ | la serie di potenze di $\frac{z}{2} \coth \frac{z}{2}$ | @sec:gexp-computing |
