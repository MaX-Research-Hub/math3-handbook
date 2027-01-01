---
title: Il metodo delle potenze
source: content/C1-numerical-analysis/09-eigenvalue-computation/02-evc-power.md
source_hash: "2b75245d"
translator: agent
reviewed_by: ""
---

Il modo più semplice di trovare un autovettore è moltiplicare ripetutamente per $A$. Il volume A1 ha introdotto questo **metodo delle potenze** (@alg:power-method) e ha dimostrato che converge quando un autovalore è in valore assoluto strettamente maggiore degli altri (@prop:power-method). In questa sezione misuriamo la velocità in termini di angoli e mostriamo che per matrici simmetriche il quoziente di Rayleigh converge a velocità doppia rispetto al vettore.

## Il metodo e la sua velocità

Ordina gli autovalori in modo che $\lvert \lambda_1 \rvert \ge \lvert \lambda_2 \rvert \ge \dots \ge \lvert \lambda_n \rvert$ e chiama $\lambda_1$ dominante se $\lvert \lambda_1 \rvert > \lvert \lambda_2 \rvert$. Ogni passo moltiplica per $A$ e normalizza a lunghezza 1. Il quoziente di Rayleigh $R(x) = x^{*} A x / x^{*} x$ di A1 (@def:eig-rayleigh) fornisce la stima di $\lambda_1$:

```go file=examples/C1/eigen/eigen.go region=power
mulVec(A, x, y)            // y = A x_k
rq = append(rq, dot(x, y)) // the Rayleigh quotient of the unit vector x_k
s := norm(y)
for i := range x {
    x[i] = y[i] / s // x_{k+1} = A x_k / ||A x_k||
}
```

Il lavoro per passo è un prodotto per $A$, quindi il metodo è adatto a matrici grandi e sparse. Per un angolo tra rette si scrive $\angle(x, v) \in [0, \pi/2]$, con $\cos \angle(x, v) = \lvert x^{*} v \rvert / (\lVert x \rVert \lVert v \rVert)$.

::: theorem thm:evc-power-rate (Velocità del metodo delle potenze) {lean="none: the proof needs the expansion of the iterates in a basis of eigenvectors and bounds of the angles, and it is long"}
Sia $A$ diagonalizzabile con un autovalore dominante $\lambda_1$ e autovettore $v_1$, e sia $x_0$ un vettore con una componente non nulla $c_1$ lungo $v_1$ nella base degli autovettori. Allora le iterate $x_k$ del metodo delle potenze soddisfano $\sin \angle(x_k, v_1) \le C \lvert \lambda_2 / \lambda_1 \rvert^{k}$ per una costante $C$ che dipende da $A$ e $x_0$. Se $A$ è reale simmetrica, allora
$$ \tan \angle(x_k, v_1) \le \Bigl\lvert \frac{\lambda_2}{\lambda_1} \Bigr\rvert^{k} \tan \angle(x_0, v_1) . $$ {#eq:evc-power-tan}
:::

::: proof
Il vettore $x_k$ è un multiplo di $A^{k} x_0$. Per la @prop:power-method, $A^{k} x_0 = c_1 \lambda_1^{k} (v_1 + e_k)$ con $\lVert e_k \rVert \le K \lvert \lambda_2 / \lambda_1 \rvert^{k}$. Il seno dell'angolo tra $v_1 + e_k$ e $v_1$ è la distanza di $v_1 + e_k$ dalla retta di $v_1$ divisa per $\lVert v_1 + e_k \rVert$. Questo è al più $2 \lVert e_k \rVert / \lVert v_1 \rVert$ quando $\lVert e_k \rVert \le \lVert v_1 \rVert / 2$. Per i valori precedenti di $k$, che sono in numero finito, il seno è al più 1, e una costante $C$ più grande li copre tutti. Se $A$ è simmetrica, prendi una base ortonormale di autovettori e $x_0 = \sum_i c_i v_i$. Allora $A^{k} x_0 = \sum_i c_i \lambda_i^{k} v_i$ e
$$ \tan \angle(A^{k} x_0, v_1) = \frac{\bigl( \sum_{i \ge 2} \lvert c_i \rvert^{2} \lvert \lambda_i \rvert^{2k} \bigr)^{1/2}}{\lvert c_1 \rvert \, \lvert \lambda_1 \rvert^{k}} \le \Bigl\lvert \frac{\lambda_2}{\lambda_1} \Bigr\rvert^{k} \frac{\bigl( \sum_{i \ge 2} \lvert c_i \rvert^{2} \bigr)^{1/2}}{\lvert c_1 \rvert} , $$
e l'ultima frazione è $\tan \angle(x_0, v_1)$.
:::

La @fig:evc-power-vectors mostra il caso simmetrico nel piano, con rapporto $\frac{1}{2}$. Ogni passo dimezza la tangente dell'angolo con $v_1$.

::: figure fig:evc-power-vectors {fig=c1-evc-power-vectors width=0.45}
Il metodo delle potenze per la matrice simmetrica $2 \times 2$ con autovalori 2 e 1 e autovettori a $30^\circ$ e $120^\circ$. Da $x_0 = (0, 1)$ le iterate unitarie $x_1, \dots, x_6$ ruotano verso $v_1$.
:::

## Il quoziente di Rayleigh di una matrice simmetrica

Per una matrice simmetrica il quoziente è più accurato del vettore. Il volume A1 ha mostrato questo risultato per un vettore vicino a $v_1$; ecco la forma globale.

::: theorem thm:evc-rayleigh-symmetric (Accuratezza quadratica del quoziente di Rayleigh)
Sia $A$ reale simmetrica con autovalori $\lambda_1, \dots, \lambda_n$ e autovettori ortonormali $v_1, \dots, v_n$, e sia $\theta = \angle(x, v_j)$ per un certo $j$. Allora
$$ \lvert R(x) - \lambda_j \rvert \le (\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta . $$ {#eq:evc-rayleigh-error}
Quindi nel metodo delle potenze $\lvert R(x_k) - \lambda_1 \rvert \le (\lambda_{\max} - \lambda_{\min}) \tan^{2} \angle(x_0, v_1) \, \lvert \lambda_2 / \lambda_1 \rvert^{2k}$.
:::

::: proof
Scrivi $x = \sum_i c_i v_i$ con $\lVert x \rVert = 1$, quindi $\lvert c_j \rvert = \cos\theta$ e $\sum_{i \ne j} c_i^{2} = \sin^{2}\theta$. Allora
$$ R(x) - \lambda_j = \sum_i c_i^{2} \lambda_i - \lambda_j \sum_i c_i^{2} = \sum_{i \ne j} c_i^{2} (\lambda_i - \lambda_j) , $$
e ogni $\lvert \lambda_i - \lambda_j \rvert \le \lambda_{\max} - \lambda_{\min}$. Per il metodo delle potenze usa $\sin \le \tan$ e l'@eq:evc-power-tan.
:::

::: lean thm:evc-rayleigh-symmetric
:::

La @fig:evc-power applica il metodo a una matrice simmetrica $6 \times 6$ con autovalori $10, 8, 5, 3, 2, 1$. L'angolo cala di un fattore $0.8$ a ogni passo e l'errore del quoziente di $0.64$, come prevedono i due teoremi. Dieci passi danno una cifra sul vettore e due sull'autovalore.

::: figure fig:evc-power {fig=c1-evc-power width=0.8}
Il metodo delle potenze per $A = Q \operatorname{diag}(10, 8, 5, 3, 2, 1) Q^{\mathsf T}$ a partire da $x_0 = (1, \dots, 1)$. In nero: l'angolo tra $x_k$ e $v_1$. In colore: l'errore del quoziente di Rayleigh. Le linee tratteggiate hanno pendenze $0.8$ e $0.64$ per passo.
:::

Per una matrice non simmetrica i termini d'errore del primo ordine in $\sin\theta$ non si cancellano. Il quoziente converge allora solo alla velocità $\lvert \lambda_2/\lambda_1 \rvert$ del vettore.

## Quando il metodo fallisce

L'ipotesi $\lvert \lambda_1 \rvert > \lvert \lambda_2 \rvert$ è essenziale. Il volume A1 ha mostrato due casi in cui il metodo fallisce (@ex:eig-power-fail). Se $\lambda_2 = -\lambda_1$, le iterate pari e dispari convergono a due vettori diversi e nessuno dei due è in generale un autovettore (@exr:evc-power-opposite). Se una matrice reale ha una coppia dominante di autovalori complessi $r e^{\pm i\phi}$, le iterate reali ruotano nel piano dei due autovettori e non si stabilizzano mai. In entrambi i casi serve un metodo che operi su due vettori contemporaneamente, e questo porta alla Sezione 4.

Se $c_1 = 0$ esattamente, le iterate restano nel sottospazio generato da $v_2, \dots, v_n$ in aritmetica esatta. In virgola mobile, gli errori di arrotondamento reintroducono una componente lungo $v_1$ e questa poi cresce. Una scelta casuale del punto di partenza rende $c_1 = 0$ un evento di probabilità zero.

::: pitfall pit:evc-power-stop
Non fermarti quando due quozienti di Rayleigh consecutivi coincidono. Se $\lvert \lambda_2/\lambda_1 \rvert = 0.999$, coincidono a sei cifre molto prima che il vettore sia corretto. Fermati sul residuo $\lVert A x_k - R(x_k) x_k \rVert$ e ricorda dal @pit:evc-small-residual cosa limita e cosa non limita.
:::

::: check chk:evc-power
1. Gli autovalori sono $4, 3.9, 1$. Quanti passi del metodo delle potenze servono per guadagnare una cifra nel vettore?
2. Con $\tan\angle(x_0, v_1) = 1$ e $\lvert \lambda_2/\lambda_1 \rvert = \frac{1}{2}$, limita l'angolo dopo 10 passi per una matrice simmetrica.
3. Perché il metodo delle potenze non funziona per una rotazione del piano di $90^\circ$?
:::
