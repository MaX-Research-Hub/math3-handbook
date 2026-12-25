---
title: Riepilogo
source: content/S22-statistics/03-standard-deviation/summary.md
source_hash: "c565bb0a"
translator: agent
reviewed_by: ""
---

1. La media quadratica di una lista di numeri è la radice della media dei loro quadrati. È maggiore o uguale alla media dei loro valori assoluti.
2. La deviazione standard $\sigma$ di una lista è la media quadratica dei suoi scarti dalla media, con divisore $n$. La varianza è $\sigma^2$. La deviazione standard ha le unità dei dati.
3. La deviazione standard è 0 esattamente quando tutti i valori sono uguali.
4. La scorciatoia: la varianza è la media dei quadrati meno il quadrato della media. Richiede molte cifre della media.
5. Se $y = a + bx$, allora $\sigma_y = |b| \, \sigma_x$. Aggiungere una costante non cambia la deviazione standard.
6. Per ogni numero $c$, $\frac1n \sum (x_i - c)^2 = \sigma^2 + (\bar{x} - c)^2$. Quindi la media rende minima la media dei quadrati delle distanze.
7. La disuguaglianza di Čebyšëv: al massimo $\frac{1}{k^2}$ di una lista si trova a $k$ deviazioni standard o più dalla media. Alcune liste raggiungono questo limite.
8. La deviazione standard del campione $s$ usa il divisore $n - 1$. È uguale a $\sigma \sqrt{n/(n - 1)}$. Stima la deviazione standard di una popolazione a partire da un campione, perché gli scarti dalla media campionaria sono troppo piccoli.
9. La lista 1, 2, 3 ha $\sigma \approx 0.816$ e $s = 1$. Usala per distinguere i due tasti della calcolatrice.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mu$ | la media di una lista che è una popolazione intera | @sec:sdv-sd |
| $\sigma$ | la deviazione standard di una lista, con divisore $n$ | @sec:sdv-sd |
| $s$ | la deviazione standard del campione, con divisore $n - 1$ | @sec:sdv-sample |
