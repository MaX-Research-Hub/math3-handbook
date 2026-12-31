---
title: Riepilogo
source: content/P1-probability/03-random-variables/summary.md
source_hash: "9f59d4b9"
translator: agent
reviewed_by: ""
---

- Una variabile aleatoria è una funzione $X : \Omega \to \mathbb{R}$ per cui ogni insieme $\{X \in B\}$, con $B$ un boreliano, è un evento (@def:random-variable). Basta verificare gli insiemi $\{X \le x\}$ (@prop:rv-halflines). Somme, prodotti, massimi e funzioni continue o monotone di variabili aleatorie sono variabili aleatorie.
- La distribuzione $\mu_X(B) = \mathbb{P}(X \in B)$ è una probabilità sui boreliani di $\mathbb{R}$ (@def:distribution). Variabili aleatorie diverse possono avere la stessa distribuzione, e ogni probabilità su $\mathbb{R}$ è la distribuzione di qualche variabile aleatoria.
- La funzione di ripartizione $F_X(x) = \mathbb{P}(X \le x)$ è non decrescente, continua a destra e va da 0 a 1 (@thm:cdf-properties). Il suo salto in $x$ è $\mathbb{P}(X = x)$. Ogni funzione con queste proprietà è una funzione di ripartizione (@thm:quantile-transform).
- La funzione di ripartizione determina la distribuzione (@thm:cdf-determines-distribution). La dimostrazione usa il teorema di unicità per le probabilità che coincidono sulle semirette.
- Una variabile aleatoria discreta ha i suoi valori in un insieme numerabile. La sua funzione di massa $p_X(x) = \mathbb{P}(X = x)$ è non negativa e ha somma 1, e $\mathbb{P}(X \in B)$ è la somma di $p_X$ su $B$ (@prop:pmf-sums-to-one).
- Una densità $f_X$ dà $F_X(x) = \int_{-\infty}^{x} f_X$ (@def:density). Le probabilità sono aree, i singoli punti hanno probabilità 0, e $F_X' = f_X$ dove $f_X$ è continua. Il valore di una densità non è una probabilità e può superare 1.
- Alcune variabili aleatorie non sono né discrete né hanno una densità: una miscela come il tempo di attesa a un semaforo, oppure la distribuzione di Cantor, la cui funzione di ripartizione è continua.
- Per $Y = g(X)$, trova $F_Y$ dagli eventi $\{g(X) \le y\}$. Per una $g$ regolare e iniettiva con inversa $h$, $f_Y(y) = f_X(h(y)) \lvert h'(y) \rvert$ (@thm:density-transform).
- La funzione quantile $F^{-1}(u) = \inf \{ x : F(x) \ge u \}$ soddisfa $F^{-1}(u) \le x$ esattamente quando $u \le F(x)$ (@prop:rv-quantile-switch). Se $U$ è uniforme su $(0, 1)$, allora $F^{-1}(U)$ ha funzione di ripartizione $F$. Questo è il primo metodo per simulare una variabile aleatoria.
- La funzione di ripartizione empirica di un campione si avvicina a quella vera, e la distanza massima $D_n$ decresce come $\frac{1}{\sqrt n}$ nell'esperimento della @sec:rv-quantiles.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mu_X$ | la distribuzione della variabile aleatoria $X$, la probabilità $B \mapsto \mathbb{P}(X \in B)$ sui boreliani | @sec:rv-distributions |
| $X \sim \mu$ | la variabile aleatoria $X$ ha distribuzione $\mu$ | @sec:rv-distributions |
| $F_X(x)$ | la funzione di ripartizione di $X$, la funzione $x \mapsto \mathbb{P}(X \le x)$ | @sec:rv-distribution-functions |
| $p_X(x)$ | la funzione di massa di $X$, la funzione $x \mapsto \mathbb{P}(X = x)$ | @sec:rv-discrete |
| $f_X(x)$ | una densità di $X$ | @sec:rv-densities |
| $F_X^{-1}(u)$ | la funzione quantile di $X$, la funzione $u \mapsto \inf \{ x : F_X(x) \ge u \}$ su $(0, 1)$ | @sec:rv-quantiles |
