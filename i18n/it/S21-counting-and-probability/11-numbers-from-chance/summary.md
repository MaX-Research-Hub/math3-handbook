---
title: Riepilogo
source: content/S21-counting-and-probability/11-numbers-from-chance/summary.md
source_hash: "49138d61"
translator: agent
reviewed_by: ""
---

1. Una variabile aleatoria $X$ è una regola che assegna un numero $X(\omega)$ a ciascun esito $\omega$ di uno spazio campionario. È una funzione fissa; solo l'esito è casuale. Ogni valore definisce un evento $X = x$, l'insieme degli esiti con $X(\omega) = x$.
2. La distribuzione di probabilità di $X$ è l'elenco dei suoi valori con le rispettive probabilità $P(X = x)$. Le probabilità sono almeno 0 e hanno somma 1. Variabili aleatorie diverse possono avere la stessa distribuzione.
3. Il valore atteso di $X$ è $E(X) = \sum_i x_i P(X = x_i)$, il punto di equilibrio dell'istogramma. È anche $\sum_\omega X(\omega)\, p(\omega)$, una somma sugli esiti. Può non essere un valore di $X$.
4. $E(aX + b) = aE(X) + b$, ma in generale $E(X^2) \ne E(X)^2$ e $E(XY) \ne E(X)E(Y)$.
5. La linearità del valore atteso: $E(X + Y) = E(X) + E(Y)$ per tutte le variabili aleatorie sullo stesso spazio campionario, senza nessuna condizione.
6. La variabile indicatrice $I_A$ vale 1 quando $A$ si verifica e 0 altrimenti, e $E(I_A) = P(A)$. Un conteggio di eventi è una somma di variabili indicatrici, quindi la sua media è la somma delle probabilità degli eventi.
7. Se si distribuiscono a caso $n$ carte ai loro $n$ proprietari, il numero atteso di proprietari che ricevono la propria carta è 1, per ogni $n$.
8. La varianza $\operatorname{Var}(X) = E\big((X - E(X))^2\big) = E(X^2) - E(X)^2$ e la deviazione standard $\sigma = \sqrt{\operatorname{Var}(X)}$ misurano la dispersione di $X$ attorno alla sua media. $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$, e $\operatorname{Var}(I_A) = p(1 - p)$ con $p = P(A)$.
9. Per variabili aleatorie indipendenti, $E(XY) = E(X)E(Y)$ e $\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$. Senza l'indipendenza la regola della varianza può non valere: $\operatorname{Var}(X + X) = 4\operatorname{Var}(X)$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $P(.)$ | la probabilità di un evento, come $P(X = 2)$ | @sec:rvr-numbers |
| $E(.)$ | il valore atteso di una variabile aleatoria | @sec:rvr-expected |
| $\operatorname{Var}(.)$ | la varianza di una variabile aleatoria | @sec:rvr-spread |
| $\sigma$ | la deviazione standard di una variabile aleatoria | @sec:rvr-spread |
