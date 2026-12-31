---
title: Calcolo di una rotazione
source: content/C8-classical-mechanics/06-rigid-bodies/08-rigb-computing.md
source_hash: "c2e78840"
translator: agent
reviewed_by: ""
---

Un breve programma risolve le equazioni di questo capitolo. La rotazione $R$ richiede attenzione, poiché deve restare nel gruppo.

## Le equazioni di Eulero

::: algorithm alg:rigb-euler (Equazioni di Eulero con due verifiche)
1. In ingresso: i momenti $I_1, I_2, I_3 > 0$, la condizione iniziale $\boldsymbol{\Omega}_0$, il passo $h > 0$ e il numero di passi $n$
2. calcola $E$ e $\lvert\mathbf{M}\rvert^2$ per $\boldsymbol{\Omega}_0$ con l'@eq:rigb-integrals
3. per $k = 0, 1, \dots, n - 1$:
4. $\quad$ trova $\boldsymbol{\Omega}_{k+1}$ con un passo dell'@alg:foe-rk4 per $\boldsymbol{\Omega}' = \mathbb{I}^{-1}(\mathbb{I}\boldsymbol{\Omega} \times \boldsymbol{\Omega})$
5. $\quad$ calcola $E$ e $\lvert\mathbf{M}\rvert^2$ per $\boldsymbol{\Omega}_{k+1}$ e registra le due variazioni massime
6. restituisci $\boldsymbol{\Omega}_0, \dots, \boldsymbol{\Omega}_n$ e le due variazioni massime
:::

Il pacchetto Go `rigidbody` contiene questo passo in `EuleroStep`. Con $I = (1, 2, 3)$, $\boldsymbol{\Omega}_0 = (1, 1, 1)$ e $h = 10^{-3}$, tutte e due le costanti variano meno di $10^{-11}$ nel tempo $100$. Con $h = 0.1$ l'energia varia di $3.3 \cdot 10^{-5}$, e con $h = 0.05$ di $1.0 \cdot 10^{-6}$. Queste verifiche non rilevano un errore lungo la polodia, che è un errore di tempo.

## Un passo dentro il gruppo

Un passo di Runge-Kutta per le nove componenti di $R' = R\hat{\boldsymbol{\Omega}}$ aggiunge matrici. Una somma di rotazioni in generale non è una rotazione, quindi il risultato esce da $SO(3)$. Con $h = 0.1$ nel tempo $100$, una componente di $R^{\mathsf T}R - I$ cresce fino a $4.4 \cdot 10^{-4}$. È meglio moltiplicare.

::: algorithm alg:rigb-lie-step (Un passo nel gruppo)
1. In ingresso: i momenti, $\boldsymbol{\Omega}_k$, $R_k \in SO(3)$ e il passo $h > 0$
2. trova $\bar{\boldsymbol{\Omega}}$ con un passo di ampiezza $h/2$ dell'@alg:rigb-euler da $\boldsymbol{\Omega}_k$, e $\boldsymbol{\Omega}_{k+1}$ con un secondo passo da $\bar{\boldsymbol{\Omega}}$
3. poni $\mathbf{w} = h\bar{\boldsymbol{\Omega}}$ e $r = \lvert\mathbf{w}\rvert$
4. poni $\alpha = \frac{\sin r}{r}$ e $\beta = \frac{1 - \cos r}{r^2}$ se $r > 0$, e $\alpha = 1$, $\beta = \frac12$ se $r = 0$
5. poni $R_{k+1} = R_k\bigl(I + \alpha\hat{\mathbf{w}} + \beta\hat{\mathbf{w}}^2\bigr)$
6. restituisci $\boldsymbol{\Omega}_{k+1}$ e $R_{k+1}$
:::

Per la @prop:lgp-rodrigues il fattore nel passo 5 è la rotazione $e^{\hat{\mathbf{w}}}$, che l'@alg:lgp-exp calcola per un gruppo generale. Quindi $R_{k+1}$ è un prodotto di rotazioni, e solo l'arrotondamento può farlo uscire da $SO(3)$. La funzione `Exp` calcola questo fattore, con $1 - \cos r = 2\sin^2(r/2)$, che non perde cifre per $r$ piccolo.

```go file=examples/C8/rigidbody/rigidbody.go region=lie
// LieStep moves w and R by the time h: R is multiplied by the rotation with
// the angular velocity w(t + h/2) of the middle of the step.
func LieStep(I, w Vec, r Mat, h float64) (Vec, Mat) {
    mid := EulerStep(I, w, h/2)
    r = r.Mul(Exp(Vec{h * mid[0], h * mid[1], h * mid[2]}))
    return EulerStep(I, mid, h/2), r
}
```

Il passo è esatto quando $\boldsymbol{\Omega}$ è costante. In generale il suo errore è $O(h^3)$. Per vederlo, poni $S(\tau) = R(t_0)^{\mathsf T}R(t_0 + \tau)$ con $t_0$ punto medio del passo. Allora $S(\tau) = I + \tau\hat{\boldsymbol{\Omega}} + \frac12\tau^2(\hat{\boldsymbol{\Omega}}^2 + \hat{\boldsymbol{\Omega}}') + O(\tau^3)$ con i valori in $t_0$. Un breve calcolo dà $S(h/2) = S(-h/2)e^{h\hat{\boldsymbol{\Omega}}} + O(h^3)$. Una rotazione non cambia la grandezza degli errori dei passi precedenti, quindi $n$ passi su un tempo fisso hanno errore $O(nh^3) = O(h^2)$.

Il vettore $R_k\mathbb{I}\boldsymbol{\Omega}_k$ dovrebbe essere costante, quindi è una verifica di $R$. Per la condizione iniziale $(1, 1, 1)$ e il tempo $100$ il suo errore massimo è $8.6 \cdot 10^{-3}$ con $h = 0.1$ e $2.1 \cdot 10^{-3}$ con $h = 0.05$. Dopo $10^5$ passi con $h = 0.01$ ogni componente di $R^{\mathsf T}R - I$ è inferiore a $10^{-12}$.

## Quaternioni unitari

Il secondo metodo usa il rivestimento doppio $\rho$ del @thm:lgp-su2-so3. Poni $R(t) = \rho(q(t))$ con un quaternione unitario $q$, e interpreta $\boldsymbol{\Omega}$ come un quaternione puro. Poiché $d\rho_1(\mathbf{w}) = 2\hat{\mathbf{w}}$, l'equazione $R' = R\hat{\boldsymbol{\Omega}}$ diventa $q' = \frac12q\,\boldsymbol{\Omega}$. Il passo 5 diventa $q_{k+1} = q_k\bigl(\cos\frac r2 + \sin\frac r2\,\frac{\mathbf{w}}{r}\bigr)$, e per $r = 0$ il fattore è $1$. Una divisione di $q_{k+1}$ per la sua norma elimina l'errore di arrotondamento della norma. I quaternioni $q$ e $-q$ danno la stessa rotazione, quindi non confrontare due quaternioni componente per componente. La funzione `QuatStep` esegue questo passo.

## La trottola

::: algorithm alg:rigb-top (La trottola di Lagrange con gli angoli di Eulero)
1. In ingresso: $I_1$, $I_3$, $mgl$, la condizione iniziale $\varphi, \theta, \psi$ con $0 < \theta < \pi$, le velocità $\theta'$, $\varphi'$, $\psi'$, il passo $h > 0$ e il numero di passi $n$
2. calcola le costanti $M_3$ e $M_z$ con l'@eq:rigb-top-integrals, e fermati se $\lvert M_z\rvert = \lvert M_3\rvert$
3. ripeti $n$ volte: un passo dell'@alg:foe-rk4 per $(\varphi, \theta, \psi, \theta')$ con l'@eq:rigb-top-rates e $I_1\theta'' = -U_{\mathrm{eff}}'(\theta)$
4. restituisci gli stati e la variazione massima di $E_*$
:::

Per la @prop:rigb-top-reduction l'angolo $\theta$ resta compreso tra due circonferenze, quindi $\sin\theta$ non si avvicina a $0$ nel moto esatto. Se $\lvert M_z\rvert$ è vicino a $\lvert M_3\rvert$, l'asse può passare vicino alla verticale, e i passi devono essere piccoli in quella zona. Per una trottola addormentata, usa l'@eq:rigb-heavy nel corpo e l'@alg:rigb-lie-step.

::: check chk:rigb-computing
1. Perché il nuovo fattore nel passo 5 dell'@alg:rigb-lie-step deve stare a destra di $R_k$?
2. Calcola il quaternione $q_{k+1}$ per $\mathbf{w} = \pi\mathbf{e}_3$ e $q_k = 1$. Quale rotazione è?
3. Un programma conserva $E$ e $\lvert\mathbf{M}\rvert^2$ a meno di $10^{-12}$. Questo dimostra che $\boldsymbol{\Omega}(100)$ è corretto a meno di $10^{-12}$?
:::
