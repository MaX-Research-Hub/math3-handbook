---
title: Gradiente coniugato
source: content/C1-numerical-analysis/08-iterative-methods/06-itm-cg.md
source_hash: "0d0e688c"
translator: agent
reviewed_by: ""
---

In $n$ dimensioni il gradiente coniugato richiede al massimo $n$ passi in aritmetica esatta, e Hestenes e Stiefel presentarono il metodo nel 1952 come metodo diretto [@hestenes1952]. Per sistemi grandi e sparsi conta che l'errore è spesso piccolo molto prima del passo $n$.

## Il metodo

Il Volume A2 ha introdotto il [[conjugate-gradient|metodo del gradiente coniugato]] (@eq:nla-cg). Parte da $x_0 = 0$, $r_0 = p_0 = b$ e si muove lungo direzioni $p_k$ che sono $A$-ortogonali: $p_j^{\mathsf T} A p_k = 0$ per $j \ne k$. Ogni passo è una ricerca esatta (@eq:itm-line-search) lungo $p_k$, e la nuova direzione è il nuovo residuo più un multiplo della direzione precedente. In Go, per un operatore $A$ dato come funzione:

```go file=examples/C1/iterative/iterative.go region=cg
for k := 1; k <= maxSteps && res[k-1] > tol; k++ {
    A(p, ap)
    alpha := rr / dot(p, ap)
    for i := range x {
        x[i] += alpha * p[i]
        r[i] -= alpha * ap[i]
    }
    rrNew := dot(r, r)
    beta := rrNew / rr
    for i := range p {
        p[i] = r[i] + beta*p[i] // the next direction, A-orthogonal to the earlier ones
    }
    rr = rrNew
    res = append(res, math.Sqrt(rr)/nb)
}
```

Un passo costa un prodotto con $A$, due prodotti scalari e tre aggiornamenti della forma $y \leftarrow y + \alpha x$. Per il problema modello sono circa $6n + 4n + 6n = 16n$ flop, il doppio del costo di un passo SOR, e il metodo conserva quattro vettori.

Il risultato principale del Volume A2 è il @thm:nla-cg-optimal: $x_k$ è il punto dello [[krylov-subspace|spazio di Krylov]] $\mathcal{K}_k(A, b) = \operatorname{span}\{b, Ab, \dots, A^{k - 1} b\}$ con l'errore in norma $A$ più piccolo. Un punto di $\mathcal{K}_k$ è $q(A) b$ per un polinomio $q$ di grado minore di $k$, e il suo errore è
$$ x^{*} - q(A) b = x^{*} - q(A) A x^{*} = p(A) x^{*} , \qquad p(t) = 1 - t q(t) . $$
I polinomi $p$ che si ottengono in questo modo sono esattamente i polinomi di grado al più $k$ con $p(0) = 1$. Chiamiamo questo insieme $\mathcal{P}_k$.

::: proposition prop:itm-cg-polynomial (Gradiente coniugato e polinomi) {lean="none: the proof needs the optimality of conjugate gradients in the Krylov space, and it is long"}
Sia $A$ simmetrica definita positiva con autovalori $\lambda_1, \dots, \lambda_n$, e sia $e_k = x^{*} - x_k$ l'errore del gradiente coniugato, con $e_0 = x^{*}$. Allora
$$ \lVert e_k \rVert_A = \min_{p \in \mathcal{P}_k} \lVert p(A) e_0 \rVert_A \le \Bigl( \min_{p \in \mathcal{P}_k} \max_{i} \lvert p(\lambda_i) \rvert \Bigr) \lVert e_0 \rVert_A . $$ {#eq:itm-cg-minmax}
:::

::: proof
L'uguaglianza è il @thm:nla-cg-optimal con la descrizione degli errori qui sopra. Per la disuguaglianza, scrivi $e_0 = \sum_i c_i q_i$ in autovettori ortonormali. Allora $p(A) e_0 = \sum_i c_i p(\lambda_i) q_i$, e
$$ \lVert p(A) e_0 \rVert_A^{2} = \sum_i \lambda_i c_i^{2} p(\lambda_i)^{2} \le \max_i p(\lambda_i)^{2} \sum_i \lambda_i c_i^{2} = \max_i p(\lambda_i)^{2} \, \lVert e_0 \rVert_A^{2} . $$
:::

Quindi il gradiente coniugato è buono quanto il miglior polinomio con $p(0) = 1$ che è piccolo sugli autovalori. La prima conseguenza è la terminazione in un numero finito di passi.

::: corollary cor:itm-cg-distinct (Pochi autovalori distinti) {lean="none: the proof needs the polynomial bound of conjugate gradients, which this library has not stated yet"}
Se $A$ ha solo $d$ autovalori distinti $\mu_1, \dots, \mu_d$, allora il gradiente coniugato dà $x_d = x^{*}$ in aritmetica esatta.
:::

::: proof
Il polinomio $p(t) = \prod_{j = 1}^{d} (1 - t/\mu_j)$ ha grado $d$, $p(0) = 1$ e $p(\mu_j) = 0$ per ogni $j$. Per l'@eq:itm-cg-minmax, $\lVert e_d \rVert_A = 0$.
:::

Esempio: l'identità più una matrice di rango $r$, $A = I + B$ con $B$ simmetrica semidefinita positiva di rango $r$, ha al più $r + 1$ autovalori distinti. Il gradiente coniugato risolve un sistema di questo tipo in al più $r + 1$ passi, qualunque sia $n$.

Un caso contrario: il gradiente coniugato non è un metodo per matrici simmetriche non definite positive. Per $A = \operatorname{diag}(1, -1)$ e $b = (1, 1)$, il primo passo richiede $p_0^{\mathsf T} A p_0 = 1 - 1 = 0$ al denominatore, e il metodo si interrompe. Per i sistemi indefiniti si usano metodi come MINRES, che minimizzano invece il residuo [@saad2003].

## La stima di Chebyshev

Se conosciamo solo gli autovalori minimo e massimo, la scelta migliore nell'@eq:itm-cg-minmax è un polinomio di Chebyshev traslato, il polinomio del Capitolo 4 che è più piccolo su un intervallo.

::: theorem thm:itm-cg-chebyshev (Stima dell'errore del gradiente coniugato) {lean="none: the proof needs the polynomial bound of conjugate gradients and the size of the Chebyshev polynomials outside the interval, and it is long"}
Sia $A$ simmetrica definita positiva con numero di condizionamento $\kappa = \lambda_n/\lambda_1 > 1$. Allora
$$ \lVert e_k \rVert_A \le 2 \left( \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} \right)^{k} \lVert e_0 \rVert_A . $$ {#eq:itm-cg-bound}
:::

::: proof
Sia $T_k$ il polinomio di Chebyshev di grado $k$ (@def:bap-chebyshev-t). L'applicazione $t \mapsto s(t) = (\lambda_n + \lambda_1 - 2t)/(\lambda_n - \lambda_1)$ manda $[\lambda_1, \lambda_n]$ su $[-1, 1]$ e manda $0$ in
$$ \sigma = \frac{\lambda_n + \lambda_1}{\lambda_n - \lambda_1} = \frac{\kappa + 1}{\kappa - 1} > 1 . $$
Quindi $p(t) = T_k(s(t)) / T_k(\sigma)$ appartiene a $\mathcal{P}_k$, e $\lvert p(\lambda_i) \rvert \le 1/T_k(\sigma)$ per ogni $i$, perché $\lvert T_k \rvert \le 1$ su $[-1, 1]$. Per l'@eq:bap-chebyshev-outside, $T_k(\sigma) \ge \frac{1}{2} (\sigma + \sqrt{\sigma^{2} - 1})^{k}$. Ora
$$ \sigma^{2} - 1 = \frac{4\kappa}{(\kappa - 1)^{2}} , \qquad \sigma + \sqrt{\sigma^{2} - 1} = \frac{\kappa + 1 + 2\sqrt{\kappa}}{\kappa - 1} = \frac{(\sqrt{\kappa} + 1)^{2}}{(\sqrt{\kappa} + 1)(\sqrt{\kappa} - 1)} = \frac{\sqrt{\kappa} + 1}{\sqrt{\kappa} - 1} . $$
Quindi $\max_i \lvert p(\lambda_i) \rvert \le 2 \bigl( (\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1) \bigr)^{k}$, e l'@eq:itm-cg-minmax dà la stima.
:::

Confronta con la discesa più ripida. Lì il fattore per passo è $(\kappa - 1)/(\kappa + 1) \approx 1 - 2/\kappa$. Qui è $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1) \approx 1 - 2/\sqrt{\kappa}$. Per ridurre l'errore in norma $A$ del fattore $\varepsilon$, la stima richiede circa
$$ k \approx \frac{\sqrt{\kappa}}{2} \ln \frac{2}{\varepsilon} $$ {#eq:itm-cg-steps}
passi. Per $\kappa = 10^{4}$ e $\varepsilon = 10^{-8}$ sono circa 960 passi, contro circa $10^{5}$ per la discesa più ripida.

Per il problema modello, $\kappa \approx 4/(\pi^{2} h^{2})$, quindi $\sqrt{\kappa} \approx 2/(\pi h)$ e $k \approx \ln(2/\varepsilon) / (\pi h)$. Il numero di passi cresce come $h^{-1}$, come per SOR con il miglior $\omega$, ma senza alcun parametro. Per $m = 16, 32, 64, 128$ il codice Go richiede 28, 59, 119 e 239 passi per ridurre il residuo di un fattore $10^{8}$. Il numero raddoppia quando $h$ si dimezza, come dice la stima, ma è circa tre volte più piccolo.

La stima usa solo $\lambda_1$ e $\lambda_n$, e vale per il caso peggiore tra tutti gli spettri in $[\lambda_1, \lambda_n]$. La @fig:itm-cg-bound mostra due spettri con $\kappa = 1{,}000$. Quando gli autovalori si addensano alle estremità dell'intervallo come i punti di Chebyshev, l'errore segue da vicino la stima. Quando sono distribuiti uniformemente, l'errore prima segue la stima e poi decresce più in fretta. In sostanza il metodo ha eliminato gli autovalori estremi, e i restanti hanno un numero di condizionamento più piccolo. Questa è la [convergenza superlineare]{.idx}.

::: figure fig:itm-cg-bound {fig=c1-itm-cg-bound width=0.85}
L'errore relativo in norma $A$ del gradiente coniugato per due matrici diagonali di ordine 500 con $\kappa = 1{,}000$ e $b$ con tutte le componenti uguali a 1, confrontato con la stima @eq:itm-cg-bound (linea tratteggiata). Per autovalori che si addensano alle due estremità di $[1, 1{,}000]$ come i punti di Chebyshev (in colore), l'errore resta vicino alla stima. Per autovalori distribuiti uniformemente (in nero), raggiunge $10^{-8}$ più di 30 passi prima della stima.
:::

## Grappoli e valori anomali

Il punto di vista dei polinomi dice più della stima. Supponi che la maggior parte degli autovalori giaccia in un intervallo piccolo $[a, b]$ e che alcuni grandi, $\mu_1, \dots, \mu_r$, giacciano fuori. Prendi un polinomio che si annulla sui valori anomali, moltiplicato per un polinomio di Chebyshev su $[a, b]$:
$$ p(t) = \prod_{j = 1}^{r} \Bigl( 1 - \frac{t}{\mu_j} \Bigr) \cdot \frac{T_{k - r}(s(t))}{T_{k - r}(s(0))} , $$
con $s$ l'applicazione di $[a, b]$ su $[-1, 1]$. Su $[a, b]$ il primo fattore ha valore assoluto al più 1, poiché $0 < t < \mu_j$. Quindi dopo $r$ passi la stima si comporta come se il numero di condizionamento fosse $b/a$ (@exr:itm-cg-cluster). Pochi valori anomali costano pochi passi ciascuno. La @fig:itm-clusters lo mostra. Entrambe le matrici hanno $\kappa = 100$. Con lo spettro distribuito su $[1, 100]$, il gradiente coniugato richiede circa 80 passi per otto cifre. Con 390 autovalori in $[1, 1.2]$ e dieci valori anomali fino a 100, ne richiede meno di 20.

::: figure fig:itm-clusters {fig=c1-itm-clusters width=0.85}
Gradiente coniugato su due matrici diagonali di ordine 400 con $\kappa = 100$. In nero: autovalori distribuiti uniformemente su $[1, 100]$. In colore: 390 autovalori in $[1, 1.2]$ e 10 valori anomali tra 5 e 100. La matrice con il grappolo richiede circa dieci passi per eliminare i valori anomali e poi converge come se $\kappa$ fosse 1.2.
:::

Questo è il motivo della sezione successiva. Se possiamo modificare il sistema in modo che i suoi autovalori si raggruppino, il gradiente coniugato diventa veloce.

::: pitfall pit:itm-cg-rounding
In virgola mobile i residui perdono l'ortogonalità dopo alcuni passi, e il metodo non termina al passo $n$. Per matrici con $\kappa$ grande e autovalori grandi ben separati, il metodo calcolato può richiedere molti più passi di quello esatto, perché trova più volte lo stesso valore anomalo. Un'analisi attenta mostra che il metodo calcolato si comporta come quello esatto su una matrice più grande i cui autovalori giacciono in grappoli minuscoli attorno a quelli di $A$ [@greenbaum1997; @meurantstrakos2006]. Quindi la stima @eq:itm-cg-bound vale ancora in pratica, con un certo ritardo, ma il @cor:itm-cg-distinct no.
:::

::: pitfall pit:itm-cg-stopping
L'errore in norma $A$, che la teoria controlla, non è disponibile durante l'esecuzione. Il codice si ferma quando $\lVert r_k \rVert_2 / \lVert b \rVert_2$ è piccolo. Poiché $\lVert e_k \rVert_2 \le \lVert A^{-1} \rVert_2 \lVert r_k \rVert_2$, un residuo piccolo dà un errore relativo fino a $\kappa$ volte più grande. Il residuo può anche crescere per alcuni passi mentre l'errore in norma $A$ decresce.
:::

::: check chk:itm-cg
1. Una matrice simmetrica definita positiva ha autovalori 1, 1, 2, 2, 2 e 5. In quanti passi termina il gradiente coniugato in aritmetica esatta?
2. Usa l'@eq:itm-cg-steps per stimare il numero di passi per $\kappa = 100$ e $\varepsilon = 10^{-6}$.
3. Perché la stima @eq:itm-cg-bound è inutile per una matrice con $\kappa = 10^{12}$ ma solo tre autovalori distinti?
:::
