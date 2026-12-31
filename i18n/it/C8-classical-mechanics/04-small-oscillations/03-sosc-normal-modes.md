---
title: Modi normali
source: content/C8-classical-mechanics/04-small-oscillations/03-sosc-normal-modes.md
source_hash: "4491baea"
translator: agent
reviewed_by: ""
---

Le equazioni $T_0q'' + U_0q = 0$ legano tra loro tutte le coordinate. Questa sezione trova coordinate in cui si separano in $n$ equazioni distinte.

## Moti di una forma

Cerchiamo un moto in cui tutte le coordinate oscillano insieme: $q(t) = \cos(\nu t)\,s$ con una colonna fissa $s \ne 0$. Sostituendo nell'@eq:sosc-linear si ottiene
$$ U_0s = \nu^2\,T_0s . $$ {#eq:sosc-generalized}
Quindi $\lambda = \nu^2$ deve essere una radice di
$$ \det(U_0 - \lambda T_0) = 0 , $$ {#eq:sosc-secular}
un'equazione polinomiale di grado $n$ in $\lambda$. La matrice $T_0^{-1}U_0$ in generale non è simmetrica, ma le radici sono reali e ci sono abbastanza colonne $s$.

::: theorem thm:sosc-normal-modes (Modi normali)
Siano $T_0$ e $U_0$ matrici reali simmetriche $n \times n$, e sia $T_0$ definita positiva. Esistono numeri reali $\lambda_1 \le \lambda_2 \le \dots \le \lambda_n$ e una base $s_1, \dots, s_n$ di $\mathbb{R}^n$ tale che
$$ s_j \cdot T_0s_k = \begin{cases} 1 & \text{se } j = k , \\ 0 & \text{se } j \ne k , \end{cases} \qquad U_0s_k = \lambda_k\,T_0s_k . $$ {#eq:sosc-orthogonal}
I numeri $\lambda_k$ sono le radici dell'@eq:sosc-secular con le loro molteplicità. Con $q = \sum_k y_ks_k$ le parti quadratiche sono
$$ T_2 = \tfrac12\sum_k (y_k')^2 , \qquad U_2 = \tfrac12\sum_k \lambda_ky_k^2 , $$ {#eq:sosc-diagonal}
e le equazioni $T_0q'' + U_0q = 0$ diventano $y_k'' = -\lambda_ky_k$ per $k = 1, \dots, n$. Se $U_0$ è definita positiva, tutti i $\lambda_k$ sono positivi.
:::

::: lean thm:sosc-normal-modes
:::

Lo dimostri nell'@exr:sosc-normal-modes. L'idea è di usare $x \cdot T_0y$ come prodotto interno. Scrivi $T_0 = CC^{\mathsf T}$ con il fattore di Cholesky $C$. Nelle coordinate $x = C^{\mathsf T}q$ l'energia cinetica è $\frac12\lVert x'\rVert^2$ e l'energia potenziale ha matrice simmetrica
$$ A = C^{-1}U_0C^{-\mathsf T} . $$ {#eq:sosc-reduced}
Il teorema spettrale (@thm:spectral-real) dà una base ortonormale di autovettori di $A$, e $C^{-\mathsf T}$ la riporta alla base $s_1, \dots, s_n$.

Confronta con il @thm:inv-simultaneous-diagonal: due operatori diagonalizzabili hanno una base comune di autovettori solo se commutano. Per due forme quadratiche non serve alcuna condizione di questo tipo. Ma senza una forma definita positiva il teorema può fallire: $\frac12(x^2 - y^2)$ e $xy$ non hanno una base diagonale comune (@exr:sosc-two-forms).

La @fig:sosc-ellipses mostra il teorema per il pendolo doppio. Lungo $s_1$ e $s_2$ le due ellissi hanno tangenti parallele, poiché $U_0s$ e $T_0s$ sono vettori normali in quei punti.

::: figure fig:sosc-ellipses {fig=c8-sosc-ellipses width=0.95}
Le ellissi $q \cdot T_0q = 1$ (energia cinetica) e $q \cdot U_0q = 1$ (energia potenziale) del pendolo doppio. (a) Negli angoli $q = (\theta_1, \theta_2)$. Ogni retta tratteggiata lungo $s_1$ o $s_2$ interseca tutte e due le ellissi in punti con tangenti parallele. (b) Nelle coordinate $y_1, y_2$ la prima ellisse è la circonferenza unitaria, e la seconda ha gli assi lungo gli assi coordinati, con semiassi $1/\nu_1$ e $1/\nu_2$.
:::

## I tre tipi di modi

L'equazione $y'' = -\lambda y$ ha tre tipi di soluzioni:
$$ y = \begin{cases} A\cos(\nu t - \delta) & \text{se } \lambda = \nu^2 > 0 , \\ a + bt & \text{se } \lambda = 0 , \\ ae^{\kappa t} + be^{-\kappa t} & \text{se } \lambda = -\kappa^2 < 0 . \end{cases} $$ {#eq:sosc-three-kinds}

::: definition def:sosc-normal-mode (Modo normale)
Un **modo normale** del sistema linearizzato è un moto $q(t) = A\cos(\nu t - \delta)\,s$ con $\nu > 0$ e $U_0s = \nu^2T_0s$, $s \ne 0$. La colonna $s$ è la forma del modo.
:::

::: lean def:sosc-normal-mode
:::

::: definition def:sosc-normal-frequency (Pulsazione propria)
I numeri $\nu_k = \sqrt{\lambda_k}$ per le radici positive $\lambda_k$ dell'@eq:sosc-secular sono le **pulsazioni proprie** del sistema nell'equilibrio. Un altro nome è pulsazioni caratteristiche.
:::

::: lean def:sosc-normal-frequency
:::

::: definition def:sosc-zero-mode (Modo nullo)
Un **modo nullo** è una colonna $s \ne 0$ con $U_0s = 0$. Allora $\lambda = 0$ è una radice dell'@eq:sosc-secular, e $q(t) = (a + bt)s$ è un moto del sistema linearizzato per tutti i numeri $a$ e $b$.
:::

::: lean def:sosc-zero-mode
:::

Per l'@eq:sosc-congruence le pulsazioni non dipendono dalle coordinate: se $\tilde{q} = Jq$, allora $\det(U_0 - \lambda T_0) = (\det J)^2\det(\tilde{U}_0 - \lambda\tilde{T}_0)$. Il periodo del modo è $2\pi/\nu$.

Se $U_0$ è definita positiva, ogni moto del sistema linearizzato è una somma di $n$ modi normali. Per l'@eq:sosc-diagonal ogni modo conserva la propria energia $\frac12(y_k'^2 + \nu_k^2y_k^2)$, e nessuna energia passa da un modo all'altro. Le condizioni iniziali fissano le ampiezze: per l'@eq:sosc-orthogonal, $y_k(0) = s_k \cdot T_0q(0)$ e $y_k'(0) = s_k \cdot T_0q'(0)$.

Se due radici sono uguali, $\lambda_k = \lambda_{k+1}$, allora ogni combinazione di $s_k$ e $s_{k+1}$ è di nuovo la forma di un modo. Un esempio è il pendolo sferico, che può oscillare in ogni piano verticale.

Se un $\lambda_k$ è negativo, una piccola perturbazione iniziale lungo $s_k$ cresce come $e^{\kappa t}$ nel sistema linearizzato. Questo accade nei due equilibri del pendolo doppio con un'asta verso l'alto. I due risultati della Sezione 4.1 non li coprono. Ma la linearizzazione ha l'autovalore $\kappa > 0$, quindi tutti e due sono instabili anche nel sistema non lineare (@exr:lzn-unstable-not-stable).

::: pitfall pit:sosc-zero-mode (Un modo nullo non è un'oscillazione)
Con $\lambda = 0$ la soluzione è $a + bt$, che non è periodica quando $b \ne 0$, e non è limitata. Il sistema completo può essere stabile oppure no, come mostra il @pit:sosc-flat.
:::

## Il calcolo

Per $n = 2$ l'equazione @eq:sosc-secular è un'equazione di secondo grado. Per $n$ maggiore seguiamo la dimostrazione: riduci il problema a una sola matrice simmetrica e usa il metodo di Jacobi di A1 (@alg:jacobi-eigen).

::: algorithm alg:sosc-normal-modes (Modi normali)
1. in ingresso matrici simmetriche $n \times n$ $T_0$ e $U_0$, con $T_0$ definita positiva, e una tolleranza $\varepsilon > 0$
2. calcola il fattore di Cholesky $C$ con $T_0 = CC^{\mathsf T}$; se fallisce, fermati: $T_0$ non è definita positiva
3. risolvi $CB = U_0$ per $B$, e risolvi $CA = B^{\mathsf T}$ per $A$
4. calcola gli autovalori $\lambda_1 \le \dots \le \lambda_n$ di $A$ e gli autovettori ortonormali $x_1, \dots, x_n$ con l'@alg:jacobi-eigen
5. per $k = 1, \dots, n$: risolvi $C^{\mathsf T}s_k = x_k$ per $s_k$
6. per $k = 1, \dots, n$: se $\lambda_k > \varepsilon$, poni $\nu_k = \sqrt{\lambda_k}$; se $\lvert\lambda_k\rvert \le \varepsilon$, segnala un modo nullo; altrimenti segnala una soluzione crescente
7. restituisci $\lambda_k$, $s_k$ e le segnalazioni del passo 6
:::

Il passo 3 dà la matrice dell'@eq:sosc-reduced: $B = C^{-1}U_0$, e $B^{\mathsf T} = U_0C^{-\mathsf T}$ poiché $U_0$ è simmetrica. Tutti i sistemi sono triangolari. Il pacchetto `examples/C8/modes` contiene questo codice per i passi da 2 a 5, con matrici memorizzate per righe.

```go file=examples/C8/modes/modes.go region=modes
c, err := Cholesky(t)
if err != nil {
    return nil, nil, err
}
a := zero(len(u))
for i, row := range u { // the rows of B^T, for C B = U
    a[i] = lower(c, row)
}
a = transpose(a)
for i, row := range a { // C A = B^T, and A is symmetric
    a[i] = lower(c, row)
}
lambda, s = Jacobi(a)
for k, x := range s {
    s[k] = upper(c, x)
}
```

Una radice nulla calcolata è di rado esattamente $0$. Può risultare $-10^{-17}$, senza radice quadrata reale. Per questo il passo 6 richiede la tolleranza $\varepsilon$, un piccolo multiplo della dimensione di $A$.

::: check chk:sosc-normal-modes
1. Trova i numeri $\lambda_1, \lambda_2$ e le forme per $T_0 = I$ e $U_0 = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$.
2. Un sistema con $n = 2$ ha $\lambda_1 = 0$ e $\lambda_2 = 4$. Scrivi tutti i moti del sistema linearizzato. Quali sono periodici?
3. Dimostra che $s_j \cdot T_0s_k = 0$ segue da $U_0s_j = \lambda_jT_0s_j$ e $U_0s_k = \lambda_kT_0s_k$ quando $\lambda_j \ne \lambda_k$.
:::
