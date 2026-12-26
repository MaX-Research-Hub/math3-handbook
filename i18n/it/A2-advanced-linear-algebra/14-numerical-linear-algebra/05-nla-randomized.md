---
title: Metodi randomizzati
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/05-nla-randomized.md
source_hash: "2e3258de"
translator: agent
reviewed_by: ""
---

Per il teorema di Eckart e Young (@thm:eckart-young) la migliore approssimazione di rango $k$ di una matrice $A$ di dimensione $m \times n$ si ottiene dalla sua SVD e ha errore $\sigma_{k + 1}$ nella norma 2. Una SVD completa costa circa $mn^2$ operazioni, troppe quando $A$ ha milioni di righe e noi vogliamo solo $k = 20$ termini. A1 ha incontrato un metodo più veloce nell'@exr:svd-randomized. Qui vediamo perché funziona.

L'idea è di campionare l'immagine di $A$. Estraiamo una matrice $\Omega$ di dimensione $n \times \ell$ a elementi normali standard indipendenti, con $\ell = k + p$ e un piccolo sovracampionamento $p$, e formiamo $Y = A \Omega$. Le sue colonne sono combinazioni casuali delle colonne di $A$ e pendono verso le direzioni in cui $A$ allunga di più. Sia $Q$ una matrice $m \times \ell$ a colonne ortonormali con lo stesso spazio delle colonne di $Y$. Allora $A \approx Q Q^{\mathsf T} A$ e la SVD della piccola matrice $\ell \times n$ $B = Q^{\mathsf T} A = \tilde{U} \Sigma V^{\mathsf T}$ dà $A \approx (Q \tilde{U}) \Sigma V^{\mathsf T}$. Il costo è di due prodotti con $A$ più $O((m + n) \ell^2)$ operazioni aggiuntive.

```go file=examples/A2/rsvd/rsvd.go region=range
n := len(a[0])
omega := make(svd.Matrix, n) // n x l, independent N(0, 1) entries
for i := range omega {
    omega[i] = make([]float64, l)
    for j := range omega[i] {
        omega[i][j] = rng.NormFloat64()
    }
}
y := orth(mul(a, omega)) // l samples of the range of a
at := svd.Transpose(a)
for step := 0; step < q; step++ { // y = orth(a a^T y)
    y = orth(mul(a, orth(mul(at, y))))
}
```

::: proposition prop:nla-range-exact (Rango esatto) {lean="none: the statement uses a random matrix with independent standard normal entries, and Mathlib has no theorem on the rank of such a matrix"}
Se $A$ ha rango $k$ e $\Omega$ è una matrice $n \times k$ a elementi normali standard indipendenti, allora con probabilità 1 lo spazio delle colonne di $A \Omega$ è lo spazio delle colonne di $A$, e $Q Q^{\mathsf T} A = A$.
:::

::: proof
Scriviamo la SVD ridotta $A = U_k \Sigma_k V_k^{\mathsf T}$ con $U_k$ di dimensione $m \times k$ e $V_k$ di dimensione $n \times k$. Allora $A \Omega = U_k \Sigma_k (V_k^{\mathsf T} \Omega)$. Gli elementi della matrice $V_k^{\mathsf T} \Omega$ di ordine $k$ sono di nuovo normali standard indipendenti, poiché $V_k$ ha colonne ortonormali. Il suo determinante è un polinomio non nullo in questi elementi, quindi si annulla con probabilità 0. Quindi $V_k^{\mathsf T} \Omega$ è invertibile e $A \Omega$ ha lo spazio delle colonne di $U_k$, che è quello di $A$. Allora $QQ^{\mathsf T}$ è la proiezione ortogonale su tale spazio e lascia invariata ogni colonna di $A$.
:::

Una matrice di rango pieno i cui valori singolari decrescono rapidamente è vicina a una matrice di rango $k$, e lo stesso campionamento funziona allora quasi bene. N. Halko, P.-G. Martinsson e J. Tropp hanno dimostrato [@halko2011], Teorema 10.6, che per $p \ge 2$ l'errore medio rispetto a $\Omega$ casuale soddisfa
$$ \mathbb{E} \, \lVert A - Q Q^{\mathsf T} A \rVert_2 \le \left( 1 + \sqrt{\frac{k}{p - 1}} \right) \sigma_{k + 1} + \frac{e \sqrt{k + p}}{p} \left( \sum_{j > k} \sigma_j^2 \right)^{1/2} . $$ {#eq:nla-halko}
Quindi alcuni campioni in più portano l'errore entro un fattore modesto dal migliore possibile $\sigma_{k + 1}$, a meno che la coda $\sum_{j > k} \sigma_j^2$ non sia grande. Quando i valori singolari decrescono lentamente, $q$ passi di potenziamento aiutano: si campiona $(A A^{\mathsf T})^q A$ invece di $A$. I suoi valori singolari sono $\sigma_j^{2q + 1}$, quindi la coda si riduce molto più rapidamente. Ogni passo di potenziamento costa due prodotti in più, e il codice ortogonalizza tra loro per impedire che i valori singolari piccoli vadano persi negli arrotondamenti. La @fig:nla-rsvd-error mostra l'errore per $k = 10$ al crescere di $p$.

::: figure fig:nla-rsvd-error {fig=a2-nla-rsvd-error width=0.95}
L'errore $\lVert A - QQ^{\mathsf T} A \rVert_2$ diviso per $\sigma_{11}$ per una matrice $200 \times 150$ con $\sigma_j = 0.85^{j - 1}$, rango cercato $k = 10$ e sovracampionamento $p$, come media su 20 estrazioni di $\Omega$. Punti: nessun passo di potenziamento. Cerchi: un passo di potenziamento. Linea tratteggiata: la maggiorazione dell'@eq:nla-halko. Linea continua: $\sigma_{k + p + 1} / \sigma_{11}$, l'errore minimo di qualsiasi insieme di $k + p$ colonne.
:::

I metodi di questa sezione danno una risposta corretta con alta probabilità, non con certezza. L'errore può essere stimato a posteriori in modo economico, dalle norme di $(I - QQ^{\mathsf T}) A \omega$ per qualche altro vettore casuale $\omega$, così un programma può controllare la propria risposta ed estrarre altri campioni se necessario.

::: check chk:nla-randomized
1. Una matrice $10^6 \times 10^4$ ha rango 30. Quanti campioni casuali richiede la @prop:nla-range-exact?
2. Perché nessuna scelta di $Q$ con $\ell$ colonne può rendere $\lVert A - QQ^{\mathsf T} A \rVert_2$ più piccolo di $\sigma_{\ell + 1}$?
3. Quali sono i valori singolari di $(A A^{\mathsf T})^2 A$ se quelli di $A$ sono $1, 0.9, 0.8$?
:::
