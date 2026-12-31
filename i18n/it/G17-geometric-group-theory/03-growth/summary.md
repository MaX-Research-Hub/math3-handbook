---
title: Riepilogo
source: content/G17-geometric-group-theory/03-growth/summary.md
source_hash: "510bb0dd"
translator: agent
reviewed_by: ""
---

- Il tipo di crescita di $b(n)$ è un invariante di quasi-isometria (@prop:grow-invariant). Il limite di $b(n)^{1/n}$ esiste, ed è maggiore di $1$ per tutti gli insiemi di generatori oppure per nessuno (@prop:grow-rate).
- I gruppi nilpotenti finitamente generati hanno crescita polinomiale (@thm:grow-nilpotent). Per $H(\mathbb{Z})$ il tipo di crescita è $n^4$ (@prop:grow-heisenberg).
- Se $G$ ha crescita subesponenziale e si proietta su tutto $\mathbb{Z}$, il nucleo è finitamente generato (@lem:grow-milnor). Un gruppo risolubile finitamente generato ha crescita esponenziale oppure è virtualmente nilpotente (@thm:grow-milnor-wolf).
- Un gruppo infinito di crescita subesponenziale ammette una funzione armonica di Lipschitz non costante (@thm:grow-harmonic-exists). Se la crescita è polinomiale, queste funzioni formano uno spazio di dimensione finita (@thm:grow-kleiner).
- Un gruppo finitamente generato di matrici unitarie con crescita polinomiale è virtualmente abeliano (@thm:grow-unitary).
- Un gruppo finitamente generato ha crescita polinomiale esattamente quando è virtualmente nilpotente (@thm:grow-gromov). Quindi un gruppo quasi-isometrico a un gruppo nilpotente è virtualmente nilpotente (@cor:grow-rigidity).
- Il gruppo di Grigorchuk è infinito, ogni elemento ha ordine finito (@thm:grow-grigorchuk), e la sua crescita è intermedia (@thm:grow-intermediate).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $b(n)$ | il numero di elementi della palla $B(n)$ di un gruppo | @sec:grow-functions |
| $f \lesssim g$ | $f(n) \leq C g(Cn)$ per un certo $C$ e ogni $n \geq 1$ | @sec:grow-functions |
| $\omega$ | il limite di $b(n)^{1/n}$ | @sec:grow-functions |
| $\operatorname{Lip}(f)$ | la più piccola costante di Lipschitz di $f$ | @sec:grow-harmonic |
| $\lvert \nabla f \rvert^2(x)$ | la somma di $(f(xs) - f(x))^2$ per $s \in S$ | @sec:grow-harmonic |
| $\rho(g)$ | la traslazione a destra $(\rho(g)f)(x) = f(xg)$ | @sec:grow-harmonic |
| $\Delta$ | l'operatore $1 - A$, dove $A$ è la media dei $\rho(s)$ | @sec:grow-harmonic |
| $Q_R$ | la forma $Q_R(f) = \sum_{B(R)} f^2$ | @sec:grow-kleiner |
| $\mathfrak{G}$ | il gruppo di Grigorchuk | @sec:grow-intermediate |
| $(g_0, g_1)$ | le due parti di un elemento che fissa $0$ e $1$ | @sec:grow-intermediate |
