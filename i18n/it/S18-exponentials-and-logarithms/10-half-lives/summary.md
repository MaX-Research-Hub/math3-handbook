---
title: Riepilogo
source: content/S18-exponentials-and-logarithms/10-half-lives/summary.md
source_hash: "69beafaa"
translator: agent
reviewed_by: ""
---

1. Un modello di crescita $Q(t) = a \cdot b^t$ con $b > 1$ raddoppia nello stesso tempo $T$ a partire da qualsiasi valore iniziale. Il suo tempo di raddoppio è $T = \log_b 2 = \frac{\log 2}{\log b}$, e $Q(t) = a \cdot 2^{t/T}$.
2. Un modello di decadimento con $0 < b < 1$ si dimezza nello stesso tempo $H$ a partire da qualsiasi valore iniziale. Il suo tempo di dimezzamento è $H = \frac{\log 2}{\log \frac1b}$, e $Q(t) = a \left(\frac12\right)^{t/H}$. Per $Q(t) = a\,e^{-kt}$, $H = \frac{\ln 2}{k}$.
3. Se $Q$ si moltiplica per $F$ nel tempo $D$, allora $T = \frac{D \log 2}{\log F}$.
4. Dosi $D$ a distanza di un tempo di dimezzamento danno le quantità $D\left(2 - \frac{1}{2^{n-1}}\right)$, che si avvicinano a $2D$.
5. Per $r > -1$ con $r \ne 0$, $\frac{r}{1 + r} < \ln(1 + r) < r$. Quindi il tempo di raddoppio al $p$ % è compreso tra $\frac{69.3}{p}$ e $\frac{69.3}{p} + 0.693$.
6. La regola del 70: il tempo di raddoppio al $p$ % è circa $\frac{70}{p}$, con un errore minore di 0.7 periodi per $p \ge 1$. Con crescita continua al tasso $r$, $T = \frac{\ln 2}{r}$ esattamente.
7. Il carbonio-14 ha un tempo di dimezzamento di circa 5730 anni. Un campione che mantiene la frazione $f$ ha un'età di $5730 \log_2 \frac1f$ anni. Il metodo funziona fino a circa 50 000 anni.
8. Un grafico semilogaritmico colloca il valore $Q$ all'altezza $\log Q$. I dati esponenziali si dispongono su una retta con pendenza $\log b$. Quindi $T = \frac{\log 2}{m}$ per una retta con pendenza $m > 0$.
