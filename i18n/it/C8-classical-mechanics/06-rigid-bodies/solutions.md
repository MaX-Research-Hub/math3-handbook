---
title: Soluzioni
source: content/C8-classical-mechanics/06-rigid-bodies/solutions.md
source_hash: "b570c08d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rigb-opening
1. La posizione è la direzione dell'asta, un versore. Quindi $Q = S^2$. Una rotazione dell'asta attorno a se stessa non sposta alcun punto.
2. La matrice $R$ è $R(\mathbf{e}_3, \pi/2)$. Il punto ha componenti nello spazio $R\mathbf{b} = \mathbf{e}_2 + 2\mathbf{e}_3 = (0, 1, 2)$. Le componenti nel corpo di $\mathbf{e}_1$ sono $R^{\mathsf T}\mathbf{e}_1 = -\mathbf{e}_2$.
3. $R\mathbf{e}_3 = \mathbf{e}_3$, quindi $\theta = 0$. Allora $R = R(\mathbf{e}_3, \varphi + \psi)$, e tutte le coppie con $\varphi + \psi = \pi/2$ modulo $2\pi$ danno $R$. La rotazione appartiene alla circonferenza $C_+$.
:::

::: answer chk:rigb-angular-velocity
1. Siano $P = R(\mathbf{e}_3, t)$ e $S = R(\mathbf{e}_1, t)$. Allora $R'R^{\mathsf T} = \hat{\mathbf{e}}_3 + P\hat{\mathbf{e}}_1P^{\mathsf T}$, quindi $\boldsymbol{\Omega}_s = \mathbf{e}_3 + P\mathbf{e}_1 = (\cos t, \sin t, 1)$. Nel corpo $\boldsymbol{\Omega} = S^{\mathsf T}\mathbf{e}_3 + \mathbf{e}_1 = (1, \sin t, \cos t)$. Per $t = 0$ tutti e due valgono $(1, 0, 1)$. Per $t = \pi/2$ si hanno $\boldsymbol{\Omega}_s = (0, 1, 1)$ e $\boldsymbol{\Omega} = (1, 1, 0)$.
2. $(BR)^{\mathsf T}(BR)' = R^{\mathsf T}R'$, quindi $\boldsymbol{\Omega}$ non cambia. $\boldsymbol{\Omega}_s$ diventa $BR\boldsymbol{\Omega} = B\boldsymbol{\Omega}_s$.
3. Con $\theta' = 0$ e $\psi' = 0$, l'@eq:rigb-euler-omega dà $\varphi'(\sin\theta\sin\psi, \sin\theta\cos\psi, \cos\theta)$ con $\psi$ costante. Se $\varphi' \ne 0$, la prima componente è nulla per ogni $t$ esattamente quando $\sin\theta\sin\psi = 0$, la seconda quando $\sin\theta\cos\psi = 0$ e la terza quando $\theta = \pi/2$. In generale nessuna è nulla.
:::

::: answer chk:rigb-inertia
1. Siano i vertici $(\pm d, \pm d, 0)$ e ogni massa $m$. Allora $\sum m b_1^2 = \sum mb_2^2 = 4md^2$ e $\sum mb_1b_2 = 0$. Quindi $I_1 = I_2 = 4md^2$ e $I_3 = 8md^2$. Una rotazione del quadrato nel suo piano non cambia né $\mathbb{I}$ né il risultato, poiché $\mathbb{I}$ è un multiplo della matrice identità su questo piano.
2. Per quelle la cui massa sta su una retta passante per $\mathbf{0}$. Questo include un singolo punto.
3. Rispetto all'asse passante per il centro di massa è $5 - 2 \cdot 1^2 = 3$. Alla distanza $2$ è $3 + 2 \cdot 2^2 = 11$.
:::

::: answer chk:rigb-euler
1. Tutti i secondi membri sono $0$, quindi $\boldsymbol{\Omega}$ è costante. Per la @prop:rigb-stationary il corpo ruota in modo uniforme attorno a un asse fisso, e ogni asse è possibile.
2. $\Omega_1\Omega_1' = -\Omega_1\Omega_2\Omega_3 < 0$, $2\Omega_2\Omega_2' = 2\Omega_1\Omega_2\Omega_3 > 0$ e $3\Omega_3\Omega_3' = -\Omega_1\Omega_2\Omega_3 < 0$. Quindi solo $\lvert\Omega_2\rvert$ cresce.
3. Il corpo. Il vettore $\boldsymbol{\Omega}_s = R\boldsymbol{\Omega}$ è più o meno lo stesso, e $\boldsymbol{\Omega}$ ha segno opposto. Quindi $R\mathbf{e}_2$ prima era vicino alla direzione di $\mathbf{M}_s$ e ora è vicino alla direzione opposta.
:::

::: answer chk:rigb-euler-poinsot
1. Per l'@eq:rigb-box i momenti sono proporzionali a $13$, $10$ e $5$ rispetto agli assi lungo i lati $1$, $2$ e $3$. Quello intermedio appartiene al lato $2$.
2. L'equazione è $\frac12M_1^2 = \frac16M_3^2$, quindi $M_3 = \pm\sqrt3M_1$. I piani formano angoli $\pm60°$ con il primo asse e l'angolo tra loro è $60°$.
3. Il punto di contatto è $\pm$ un estremo di un asse principale di $\mathcal{E}$. È fisso nel corpo e nello spazio, e l'ellissoide ruota attorno alla retta per questo punto e per il centro.
:::

::: answer chk:rigb-quadrature
1. $2E = 6$ e $\lvert\mathbf{M}\rvert^2 = 14$. Quindi $A^2 = (18 - 14)/2 = 2$ e $B^2 = (14 - 6)/2 = 4$. Poiché $A < B$, $\Omega_2$ inverte il moto in $\pm\sqrt2$, dove $\Omega_1 = 0$, e $\Omega_3$ non si annulla mai.
2. Ora $2E = 2 + 3\varepsilon^2$ e $\lvert\mathbf{M}\rvert^2 = 4 + 9\varepsilon^2$, quindi $A^2 = 1$ e $B^2 = 1 + 3\varepsilon^2$. Quindi $B$ è maggiore, $\Omega_3$ mantiene il suo segno e la polodia gira attorno al terzo asse.
3. Instabile significa questo: una certa distanza fissa dall'asse viene raggiunta da soluzioni che partono vicine all'asse quanto si vuole. Non dice niente sul tempo. Il tempo cresce come $\ln(1/\varepsilon)$ e per $\varepsilon = 0$ il corpo non si allontana mai.
:::

::: answer chk:rigb-top
1. Ora $M_z = -3\cos60° = -\frac32$ e $\varphi' = (M_z - M_3\cos\theta)/\sin^2\theta = -3(\frac12 - \cos\theta)/\sin^2\theta$. Per $\theta > 60°$ questa espressione è negativa. Quindi la nutazione è la stessa, mentre la precessione ha l'altro verso.
2. No. Qui $\varphi' = 0$ e $I_1\theta'' = mgl > 0$ all'inizio, quindi l'asse comincia a cadere. Perché resti orizzontale, serve $M_3\varphi' = mgl$.
3. Del fattore $1$. Tutti i momenti e $m$ raddoppiano, quindi tutti e due i membri di $I_3^2\Omega_3^2 = 4I_1mgl$ crescono del fattore $4$.
:::

::: answer chk:rigb-computing
1. $R' = R\hat{\boldsymbol{\Omega}}$ ha $\hat{\boldsymbol{\Omega}}$ a destra, poiché $\boldsymbol{\Omega}$ contiene le componenti nel corpo. Con le componenti nello spazio, il fattore $e^{h\hat{\boldsymbol{\Omega}}_s}$ starebbe a sinistra.
2. $r = \pi$ dà $q_{k+1} = \cos\frac\pi2 + \sin\frac\pi2\,\mathbf{e}_3 = \mathbf{e}_3$. Per il @thm:lgp-su2-so3 questo è $R(\mathbf{e}_3, \pi)$, un mezzo giro.
3. No. Le due verifiche dicono che $\boldsymbol{\Omega}(100)$ è vicino alla polodia giusta. Il punto può comunque essere avanti o indietro lungo la curva.
:::

## Esercizi

::: solution exr:rigb-rod
Rispetto all'estremo, $\int b_3^2 = \frac ml\int_0^lz^2\,dz = \frac13ml^2$. Quindi $I_1 = I_2 = \frac13ml^2$ e $I_3 = 0$. Rispetto al centro $I_1 = \frac{1}{12}ml^2$. Il centro di massa dista $l/2$ dall'estremo, e la @prop:rigb-parallel-axis aggiunge $m(l/2)^2 = \frac14ml^2$ a $I_1$ e $I_2$. Non aggiunge nulla a $I_3$, poiché $\mathbf{a}$ è parallelo a $\mathbf{e}_3$. La somma $\frac{1}{12} + \frac14 = \frac13$ è coerente.
:::

::: solution exr:rigb-cube
Rispetto al centro $\mathbb{I}_c = \frac16ma^2I$. Dal vertice il centro di massa si trova in $\mathbf{a} = \frac a2(1, 1, 1)$, quindi $\lvert\mathbf{a}\rvert^2 = \frac34a^2$ e $\mathbf{a}\mathbf{a}^{\mathsf T} = \frac14a^2J$ con la matrice $J$ fatta di soli $1$. Per l'@eq:rigb-parallel-axis
$$ \mathbb{I} = ma^2\Bigl(\bigl(\tfrac16 + \tfrac34\bigr)I - \tfrac14J\Bigr) = ma^2\begin{pmatrix} \frac23 & -\frac14 & -\frac14 \\ -\frac14 & \frac23 & -\frac14 \\ -\frac14 & -\frac14 & \frac23 \end{pmatrix} . $$
La matrice $J$ ha autovalore $3$ sulla diagonale $(1, 1, 1)$ e $0$ sul piano ortogonale a questa. Quindi la diagonale è un asse principale con momento $ma^2(\frac{11}{12} - \frac34) = \frac16ma^2$, e gli altri due momenti sono $\frac{11}{12}ma^2$. La diagonale passa per il centro di massa, quindi il suo momento è quello dell'@ex:rigb-rod-box-cube.
:::

::: solution exr:rigb-disk
La densità è $m/(\pi r^2)$. Quindi $I_3 = \frac{m}{\pi r^2}\int_0^r2\pi t \cdot t^2\,dt = \frac12mr^2$. Per simmetria $I_1 = I_2$, e $I_1 + I_2 = I_3$ per la @prop:rigb-triangle. Quindi $I_1 = I_2 = \frac14mr^2$.

Il punto del bordo dista $r$ dal centro e il vettore $\mathbf{a}$ è diretto lungo il diametro. L'asse normale riceve $\frac12mr^2 + mr^2 = \frac32mr^2$. La tangente dista $r$ dal diametro parallelo, quindi il suo momento è $\frac14mr^2 + mr^2 = \frac54mr^2$. Il diametro passa per il centro e il suo momento resta $\frac14mr^2$. Anche qui per un corpo piatto vale la regola della somma: $\frac54 + \frac14 = \frac32$.
:::

::: solution exr:rigb-wobble
Il disco è piatto, quindi $I_3 = I_1 + I_2 = 2I_1$. L'asse ruota attorno a $\mathbf{M}_s$ con velocità angolare $\lvert\mathbf{M}\rvert/I_1$. Per un errore piccolo $\lvert\mathbf{M}\rvert \approx I_3\Omega_3$, quindi questa velocità è circa $I_3\Omega_3/I_1 = 2\Omega_3$. L'oscillazione nello spazio è circa due volte più veloce della rotazione. Il valore esatto è $\sqrt{4\Omega_3^2 + \Omega_1^2 + \Omega_2^2}$, poiché $M_1 = I_1\Omega_1$ e $M_2 = I_1\Omega_2$.
:::

::: solution exr:rigb-konig
$\mathbf{x}_i' = \mathbf{y}' + R(\boldsymbol{\Omega} \times \mathbf{b}_i)$. In $\frac12\sum_im_i\lvert\mathbf{x}_i'\rvert^2$ il termine misto è $\mathbf{y}' \cdot R(\boldsymbol{\Omega} \times \sum_im_i\mathbf{b}_i) = 0$. I due quadrati danno $\frac12m\lvert\mathbf{y}'\rvert^2$ e $\frac12\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega}$. L'energia potenziale è $\sum_im_ig\,(\mathbf{x}_i)_3 = mg\,y_3 + g\,(R\sum_im_i\mathbf{b}_i)_3 = mg\,y_3$.

Lo spazio delle configurazioni è $\mathbb{R}^3 \times SO(3)$ e $L$ è la somma di una funzione di $(\mathbf{y}, \mathbf{y}')$ e una funzione di $(R, R')$. Quindi le equazioni di Lagrange si separano. Il centro di massa cade come un punto materiale e $R$ si muove come un corpo libero con il punto fisso nel centro di massa. Qui trascuriamo l'aria.
:::

::: solution exr:rigb-angular-velocity
Deriva $R^{\mathsf T}R = I$. Si ottiene $R'^{\mathsf T}R + R^{\mathsf T}R' = 0$, cioè $(R^{\mathsf T}R')^{\mathsf T} = -R^{\mathsf T}R'$. Allo stesso modo, da $RR^{\mathsf T} = I$ si deduce che $R'R^{\mathsf T}$ è antisimmetrica. Per la @prop:lgp-so3-cross ogni matrice antisimmetrica è $\hat{\mathbf{w}}$ per un unico $\mathbf{w}$. Esistono quindi esattamente un $\boldsymbol{\Omega}$ con $R^{\mathsf T}R' = \hat{\boldsymbol{\Omega}}$ e un $\boldsymbol{\Omega}_s$ con $R'R^{\mathsf T} = \hat{\boldsymbol{\Omega}}_s$. Moltiplica per $R$ per ottenere $R' = R\hat{\boldsymbol{\Omega}} = \hat{\boldsymbol{\Omega}}_sR$. Per ogni $\mathbf{x}$, dall'@eq:rigb-cross-rotation,
$$ \hat{\boldsymbol{\Omega}}_s\mathbf{x} = R\hat{\boldsymbol{\Omega}}R^{\mathsf T}\mathbf{x} = R(\boldsymbol{\Omega} \times R^{\mathsf T}\mathbf{x}) = (R\boldsymbol{\Omega}) \times \mathbf{x} . $$
Quindi $\boldsymbol{\Omega}_s = R\boldsymbol{\Omega}$.

Ora sia $R' = R\hat{\boldsymbol{\Omega}}$ con un dato $\boldsymbol{\Omega}(t)$, e sia $P = RR^{\mathsf T}$. Allora $P' = R\hat{\boldsymbol{\Omega}}R^{\mathsf T} + R\hat{\boldsymbol{\Omega}}^{\mathsf T}R^{\mathsf T} = 0$. Quindi $P$ mantiene il suo valore $P(0) = I$, e $R(t)$ è ortogonale. Il suo determinante è $\pm1$, è continuo e vale $1$ in $t = 0$. Quindi $R(t) \in SO(3)$.
:::

::: solution exr:rigb-triangle
Negli assi principali poni $J_k = \sum_im_i(\mathbf{b}_i)_k^2 \ge 0$. Per l'@eq:rigb-inertia, $I_1 = J_2 + J_3$, $I_2 = J_3 + J_1$ e $I_3 = J_1 + J_2$. Quindi $I_1 + I_2 - I_3 = 2J_3 \ge 0$, ed è $0$ esattamente quando $(\mathbf{b}_i)_3 = 0$ per ogni $i$. Le altre due disuguaglianze seguono nello stesso modo.

I numeri positivi $I_1, I_2, I_3$ soddisfino le disuguaglianze. Poni $J_1 = \frac12(I_2 + I_3 - I_1) \ge 0$ e $J_2, J_3$ allo stesso modo. Prendi sei punti di massa $\frac12$ in $\pm\sqrt{J_k}\,\mathbf{e}_k$, $k = 1, 2, 3$. Le somme miste $\sum m_i(\mathbf{b}_i)_j(\mathbf{b}_i)_k$ valgono $0$, mentre $\sum m_i(\mathbf{b}_i)_k^2 = J_k$. Quindi i momenti principali sono $J_2 + J_3 = I_1$, e $I_2$, $I_3$ allo stesso modo. Al più un $J_k$ è $0$, perché due zeri darebbero un momento uguale a $0$. Quindi i punti non stanno su una sola retta e il sistema è un corpo rigido.
:::

::: solution exr:rigb-integrals
Per l'@eq:rigb-euler, $\mathbf{M}'$ è ortogonale a $\mathbf{M}$ e a $\boldsymbol{\Omega}$. Quindi $(\lvert\mathbf{M}\rvert^2)' = 2\mathbf{M} \cdot \mathbf{M}' = 0$. Poiché $\mathbb{I}$ è costante e simmetrica, $(2E)' = (\mathbf{M} \cdot \boldsymbol{\Omega})' = 2\,\boldsymbol{\Omega} \cdot \mathbf{M}' = 0$. Negli assi principali le due funzioni sono l'@eq:rigb-integrals.

Tutte le soluzioni esistono per ogni istante: poiché $I_1, I_2, I_3 > 0$, l'insieme $\{I_1\Omega_1^2 + I_2\Omega_2^2 + I_3\Omega_3^2 = 2E\}$ è un ellissoide o un punto, quindi è compatto, e una soluzione vi resta dentro. Per il @thm:exu-blowup il suo intervallo massimale è $\mathbb{R}$.
:::

::: solution exr:rigb-stationary
$\boldsymbol{\Omega}$ è costante esattamente quando $\mathbf{M} \times \boldsymbol{\Omega} = \mathbf{0}$, poiché $\mathbb{I}$ è invertibile. Per $\boldsymbol{\Omega} \ne \mathbf{0}$ questo significa $\mathbb{I}\boldsymbol{\Omega} = \lambda\boldsymbol{\Omega}$ con un numero $\lambda$. Quindi $\boldsymbol{\Omega}$ è un autovettore e sta su un asse principale. Se due momenti sono uguali, tutte le direzioni del loro piano sono assi principali, e se tutti e tre sono uguali, ogni direzione lo è.

Con $\boldsymbol{\Omega}$ costante, la soluzione di $R' = R\hat{\boldsymbol{\Omega}}$ è $R(t) = R(0)e^{t\hat{\boldsymbol{\Omega}}}$. Il vettore $\boldsymbol{\Omega}$ è costante nel corpo. Nello spazio $\boldsymbol{\Omega}_s = R(t)\boldsymbol{\Omega} = R(0)e^{t\hat{\boldsymbol{\Omega}}}\boldsymbol{\Omega} = R(0)\boldsymbol{\Omega}$, poiché $\hat{\boldsymbol{\Omega}}\boldsymbol{\Omega} = \mathbf{0}$. Quindi l'asse è fisso nello spazio e la velocità angolare $\lvert\boldsymbol{\Omega}\rvert$ è costante.
:::

::: solution exr:rigb-precession
Sia $S(t)$ il prodotto a secondo membro, e sia $\alpha = \lvert\mathbf{M}\rvert/I_1$. Allora $S(0) = R(0)$. Per la regola del prodotto e per l'@eq:rigb-cross-rotation,
$$ S'S^{\mathsf T} = \alpha\hat{\mathbf{m}} - \kappa\,\hat{\mathbf{d}} , \qquad \mathbf{d} = S\mathbf{e}_3 , $$
poiché il terzo fattore commuta con le rotazioni attorno a $\mathbf{e}_3$ e fissa $\mathbf{e}_3$. Quindi $S$ ha velocità angolare $\mathbf{M}_s/I_1 - \kappa\,S\mathbf{e}_3$ nello spazio. Per l'@ex:rigb-symmetric il moto $R$ soddisfa la stessa equazione $R' = \hat{\mathbf{w}}R$ con $\mathbf{w} = \mathbf{M}_s/I_1 - \kappa\,R\mathbf{e}_3$. Il secondo membro è una funzione liscia di $R$, quindi $S = R$ per l'unicità delle soluzioni.

L'asse è $R(t)\mathbf{e}_3 = R(\mathbf{m}, \alpha t)R(0)\mathbf{e}_3$. Si muove sul cono attorno a $\mathbf{m}$ con angolo $\vartheta$, dove $\cos\vartheta = \mathbf{m} \cdot R\mathbf{e}_3 = M_3/\lvert\mathbf{M}\rvert$. L'asse resta fermo esattamente quando è parallelo a $\mathbf{M}_s$, cioè quando $\Omega_1 = \Omega_2 = 0$. Se $I_1 = I_2 = I_3$, allora $\kappa = 0$ e l'asse scelto come terzo si muove comunque su un cono attorno all'asse fisso di rotazione.
:::

::: solution exr:rigb-flip-time
La funzione `FlipTimes` compie passi di ampiezza $10^{-3}$ e cerca i cambi di segno di $\Omega_3$, dove $\Omega_2'= \Omega_3\Omega_1 = 0$. Trova $28.7314$, $57.4628$ e $86.1943$. La formula @eq:rigb-flip-example dà $T_f = 28.731424$ con $K$ calcolato con la media aritmetico-geometrica. Quindi i tempi sono $T_f, 2T_f, 3T_f$ a meno di $10^{-4}$.

Con la partenza $(2 \cdot 10^{-3}, 2, 0)$ tutti i tempi si dimezzano: il primo è $14.3657$. Se $\boldsymbol{\Omega}(t)$ risolve le equazioni di Eulero, allora lo risolve anche $\lambda\boldsymbol{\Omega}(\lambda t)$, poiché il secondo membro è omogeneo di grado $2$. Quindi il numero di giri prima del ribaltamento non dipende da quanto forte fai girare il libro.
:::

::: solution exr:rigb-lean
Le prime due affermazioni sono le definizioni dei due gruppi, nella forma dei due teoremi nominati. Per la terza, la trasposta di $R^{\mathsf T}A$ è $A^{\mathsf T}R$ e la somma delle due è zero.

```lean
example (R : Matrix (Fin 3) (Fin 3) ℝ) (h : R ∈ Matrix.orthogonalGroup (Fin 3) ℝ) :
    R.transpose * R = 1 := by
  exact (Matrix.mem_orthogonalGroup_iff' _ _).mp h

example (R : Matrix (Fin 3) (Fin 3) ℝ)
    (h : R ∈ Matrix.specialOrthogonalGroup (Fin 3) ℝ) : R.det = 1 :=
  (Matrix.mem_specialOrthogonalGroup_iff.mp h).2

example (R A : Matrix (Fin 3) (Fin 3) ℝ)
    (h : A.transpose * R + R.transpose * A = 0) :
    (R.transpose * A).transpose = -(R.transpose * A) := by
  rw [Matrix.transpose_mul, Matrix.transpose_transpose]
  exact eq_neg_of_add_eq_zero_left h
```
:::

::: solution exr:rigb-torque
Sia $\mathbf{x}_i = R\mathbf{b}_i$ la posizione. Per ogni $\mathbf{w} \in \mathbb{R}^3$ la curva $e^{s\hat{\mathbf{w}}}R$ in $SO(3)$ muove i punti con le velocità $\mathbf{w} \times \mathbf{x}_i$ in $s = 0$. Quindi $(\mathbf{w} \times \mathbf{x}_i)_i$ è uno spostamento virtuale. Il principio di d'Alembert @eq:lagm-dalembert dice
$$ 0 = \sum_i(m_i\mathbf{x}_i'' - \mathbf{F}_i) \cdot (\mathbf{w} \times \mathbf{x}_i) = \mathbf{w} \cdot \sum_i\mathbf{x}_i \times (m_i\mathbf{x}_i'' - \mathbf{F}_i) . $$
Questo vale per ogni $\mathbf{w}$, quindi $\sum_im_i\mathbf{x}_i \times \mathbf{x}_i'' = \sum_i\mathbf{x}_i \times \mathbf{F}_i$. Il primo membro è $\mathbf{M}_s'$, poiché $\mathbf{x}_i' \times \mathbf{x}_i' = \mathbf{0}$. Questa è la prima formula.

Con $\mathbf{M}_s = R\mathbf{M}$ ottieni $R(\mathbf{M}' + \boldsymbol{\Omega} \times \mathbf{M}) = \mathbf{M}_s'$. Moltiplica per $R^{\mathsf T}$: $\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega} + \mathbf{N}$. Per un corpo libero $\mathbf{F}_i = \mathbf{0}$. Allora $\mathbf{M}_s$ è costante e $\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega}$.
:::

::: solution exr:rigb-lagrange-so3
1. Nel grafico, $\partial_sL = \frac{\partial L}{\partial q}V + \frac{\partial L}{\partial v}V'$, poiché $\partial_s\partial_tq = \partial_t\partial_sq = V'$. La regola del prodotto dà $\frac{d}{dt}\bigl(\frac{\partial L}{\partial v}V\bigr) = \bigl(\frac{d}{dt}\frac{\partial L}{\partial v}\bigr)V + \frac{\partial L}{\partial v}V'$. La differenza è $\bigl(\frac{d}{dt}\frac{\partial L}{\partial v} - \frac{\partial L}{\partial q}\bigr)V$. Ogni $V(t)$ liscio compare per la famiglia $q + sV$. Quindi la differenza è $0$ per ogni $V$ esattamente quando valgono le equazioni di Lagrange.
2. Da $\partial_tR = R\hat{\boldsymbol{\Omega}}$ e $\partial_sR = R\hat{\boldsymbol{\eta}}$ ottieni $\partial_s\partial_tR = R(\hat{\boldsymbol{\eta}}\hat{\boldsymbol{\Omega}} + \partial_s\hat{\boldsymbol{\Omega}})$ e $\partial_t\partial_sR = R(\hat{\boldsymbol{\Omega}}\hat{\boldsymbol{\eta}} + \partial_t\hat{\boldsymbol{\eta}})$. Sono uguali, quindi $\partial_s\hat{\boldsymbol{\Omega}} = \partial_t\hat{\boldsymbol{\eta}} + [\hat{\boldsymbol{\Omega}}, \hat{\boldsymbol{\eta}}]$. Per la @prop:lgp-so3-cross la parentesi è la matrice di $\boldsymbol{\Omega} \times \boldsymbol{\eta}$.
3. Il numero $\frac{\partial L}{\partial v}V$ è la derivata di $L$ nella direzione della velocità $V = R\hat{\boldsymbol{\eta}}$ e, come nella dimostrazione del @thm:rigb-euler-equations, è $\mathbf{M} \cdot \boldsymbol{\eta}$. Per la parte 2, $\partial_sL = \mathbf{M} \cdot \partial_s\boldsymbol{\Omega} = \mathbf{M} \cdot \boldsymbol{\eta}' + \mathbf{M} \cdot (\boldsymbol{\Omega} \times \boldsymbol{\eta})$ e l'ultimo termine è $(\mathbf{M} \times \boldsymbol{\Omega}) \cdot \boldsymbol{\eta}$. Quindi la condizione della parte 1 è
$$ \mathbf{M}' \cdot \boldsymbol{\eta} + \mathbf{M} \cdot \boldsymbol{\eta}' = \mathbf{M} \cdot \boldsymbol{\eta}' + (\mathbf{M} \times \boldsymbol{\Omega}) \cdot \boldsymbol{\eta} . $$
vale per ogni $\boldsymbol{\eta}(t)$ esattamente quando $\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega}$. Una curva che lascia il grafico viene suddivisa in tratti brevi. Ogni tratto sta in un grafico e la condizione riguarda un singolo istante $t$.
:::

::: solution exr:rigb-stability
1. Il numero $F = 2I_3E - \lvert\mathbf{M}\rvert^2 = I_1(I_3 - I_1)\Omega_1^2 + I_2(I_3 - I_2)\Omega_2^2$ è costante. Tutti e due i coefficienti sono positivi. Sia $k_-$ il più piccolo e $k_+$ il più grande. Allora
$$ k_-(\Omega_1^2 + \Omega_2^2) \le F = F(0) \le k_+(\Omega_1(0)^2 + \Omega_2(0)^2) , $$
Quindi $C = k_+/k_-$. L'energia è costante, quindi $\Omega_3^2$ resta vicino a $\Omega_3(0)^2$ se $\Omega_1$ e $\Omega_2$ restano piccoli, e $\Omega_3$ non può cambiare segno quando $\Omega_3(0)$ è vicino a $c \ne 0$. Quindi $(0, 0, c)$ è stabile, anche per $I_1 = I_2$.
2. Sia $\vartheta$ l'angolo. Nel corpo, $\mathbf{M}_s$ ha componenti $\mathbf{M}$ e l'asse è $\mathbf{e}_3$. Quindi $\sin^2\vartheta = (I_1^2\Omega_1^2 + I_2^2\Omega_2^2)/\lvert\mathbf{M}\rvert^2$. Il denominatore è costante. Per la parte 1 il numeratore è al più $CI_2^2/I_1^2$ volte il suo valore a $t = 0$. Quindi $\sin\vartheta$ resta piccolo. Il segno di $\cos\vartheta = I_3\Omega_3/\lvert\mathbf{M}\rvert$ non cambia quando $\sin\vartheta < 1$, quindi $\vartheta$ stesso resta piccolo.
3. Le rotazioni attorno al primo asse sono stabili, grazie alla funzione $\lvert\mathbf{M}\rvert^2 - 2I_1E$, i cui coefficienti sono $I_2(I_2 - I_1)$ e $I_3(I_3 - I_1)$, tutti e due positivi. Le altre rotazioni stazionarie hanno asse nel piano del secondo e del terzo asse. Sia $\mathbf{p} = (0, c, 0)$ con $c \ne 0$; ogni asse nel piano può essere scelto come secondo. La soluzione da $(\varepsilon, c, 0)$ ha $\Omega_1 = \varepsilon$ costante, e $(\Omega_2, \Omega_3)$ ruota con tasso costante $\frac{I_1 - I_2}{I_2}\varepsilon \ne 0$. Raggiunge $(\varepsilon, -c, 0)$. Quindi queste rotazioni sono instabili. L'equilibrio $\mathbf{0}$ è stabile, poiché $E$ è costante.
:::

::: solution exr:rigb-sleeping-top
Poni $\theta(0) = \theta_a$, $\theta'(0) = 0$, $M_3 = M_z = p$. Per l'@eq:rigb-top-rates $\varphi'(0) = p(1 - \cos\theta_a)/(I_1\sin^2\theta_a) = p/(I_1(1 + \cos\theta_a))$ è limitato, quindi $\Omega_1^2 + \Omega_2^2 = \varphi'^2\sin^2\theta_a \to 0$ per $\theta_a \to 0$. Inoltre $\Omega_3$ è la velocità angolare data. Così queste condizioni iniziali si avvicinano quanto si vuole alla rotazione verticale.

Per l'@eq:rigb-sleeping-potential, con $w = \tan^2(\theta/2)$,
$$ \frac{dU_{\mathrm{eff}}}{dw} = \frac{p^2}{2I_1} - \frac{2mgl}{(1 + w)^2} . $$
è negativo in $w = 0$, poiché $p^2 < 4I_1mgl$, e cresce con $w$. Se $p \ne 0$, si annulla in un unico $w_* > 0$, con $(1 + w_*)^2 = 4I_1mgl/p^2$. Se $p = 0$, è sempre negativo e poni $w_* = 1$. Sia $\theta_* \in (0, \pi)$ l'angolo corrispondente a $w_*$. Non dipende da $\theta_a$. Allora $U_{\mathrm{eff}}' < 0$ su $(0, \theta_*)$.

Sia $\theta_a < \frac12\theta_*$. Finché $\theta_a \le \theta \le \frac12\theta_*$, si ha $I_1\theta'' = -U_{\mathrm{eff}}'(\theta) \ge \eta$, dove $\eta > 0$ è il minimo di $-U_{\mathrm{eff}}'$ su $[\theta_a, \frac12\theta_*]$. Quindi $\theta'$ è positivo per $t > 0$ e $\theta \ge \theta_a + \frac{\eta}{2I_1}t^2$. Così $\theta$ raggiunge $\frac12\theta_*$ in un tempo finito. Lì vale $\lvert\boldsymbol{\gamma} - \mathbf{e}_3\rvert = 2\sin(\theta_*/4)$, una quantità che non dipende da $\theta_a$. Quindi la rotazione verticale è instabile.
:::

::: solution exr:rigb-poinsot-cones
1. Il piano tangente in $\mathbf{w}$ è $\{\mathbf{v} : \mathbb{I}\mathbf{w} \cdot \mathbf{v} = 1\}$, poiché $\mathbb{I}\mathbf{w}$ è normale a $\mathcal{E}$ e $\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1$. La sua distanza da $\mathbf{0}$ è $1/\lvert\mathbb{I}\mathbf{w}\rvert$. Sull'polhode questa distanza è $\delta$. Quindi $\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1 = \delta^2\lvert\mathbb{I}\mathbf{w}\rvert^2$, cioè $\sum_iI_iw_i^2 = \delta^2\sum_iI_i^2w_i^2$. Questo è il cono.
2. Il corpo trasporta il cono formato dalle rette da $\mathbf{0}$ ai punti dell'polhode. Nello spazio le rette da $\mathbf{0}$ ai punti dell'erpolhode formano un secondo cono, che è fisso. A ogni istante tutti e due contengono la retta di $\boldsymbol{\Omega}_s$. I punti del corpo su questa retta hanno velocità $\mathbf{0}$, quindi non c'è scivolamento. I due coni sono tangenti lì quando $\boldsymbol{\Omega}' \ne \mathbf{0}$. Per vederlo, sia $\mathbf{x} = R\mathbf{w}$ il punto di contatto. Allora $\mathbf{x}' = R(\mathbf{w}' + \boldsymbol{\Omega} \times \mathbf{w}) = R\mathbf{w}'$, poiché $\boldsymbol{\Omega}$ è parallelo a $\mathbf{w}$. Quindi tutte e due le curve hanno lo stesso vettore tangente nel punto di contatto e la stessa velocità: lunghezze uguali delle due curve attraversano il punto di contatto in tempi uguali.
3. Qui $2E = 6$, $\lvert\mathbf{M}\rvert^2 = 14$ e $\delta^2 = 6/14 = \frac37$. Il piede della perpendicolare da $\mathbf{0}$ a $\Pi$ ha distanza $\sqrt{\lvert\mathbf{w}\rvert^2 - \delta^2}$ dal punto di contatto. Con $x = \Omega_2^2$, @eq:rigb-eliminate dà $\Omega_1^2 = 2 - x$ e $\Omega_3^2 = \frac43 - \frac x3$. Quindi $\lvert\boldsymbol{\Omega}\rvert^2 = \frac{10}{3} - \frac x3$, e $x$ assume valori da $0$ ad $A^2 = 2$. Quindi $\lvert\mathbf{w}\rvert^2 = \lvert\boldsymbol{\Omega}\rvert^2/6$ è compreso tra $\frac49$ e $\frac59$. L'anello ha raggi $\sqrt{\frac49 - \frac37} = \sqrt{\frac1{63}} = 0.126$ e $\sqrt{\frac59 - \frac37} = \sqrt{\frac8{63}} = 0.356$. L'erpolhode tocca tutti e due le circonferenze ancora e ancora.
:::

::: solution exr:rigb-kovalevskaya
1. Dividi @eq:rigb-heavy per $I_3$ e usa $\boldsymbol{\gamma} \times \mathbf{e}_1 = (0, \gamma_3, -\gamma_2)$. Allora $2\Omega_1' = \Omega_2\Omega_3$, $2\Omega_2' = -\Omega_3\Omega_1 + \mu\gamma_3$ e $\Omega_3' = -\mu\gamma_2$. L'equazione $\boldsymbol{\gamma}' = \boldsymbol{\gamma} \times \boldsymbol{\Omega}$ dà $\gamma_1' = \gamma_2\Omega_3 - \gamma_3\Omega_2$ e $\gamma_2' = \gamma_3\Omega_1 - \gamma_1\Omega_3$. In forma complessa
$$ 2z' = -i\Omega_3z + i\mu\gamma_3 , \qquad \zeta' = -i\Omega_3\zeta + i\gamma_3z . $$
2. $(z^2)' = 2zz' = -i\Omega_3z^2 + i\mu\gamma_3z$. Sottrai $\mu\zeta' = -i\Omega_3\mu\zeta + i\mu\gamma_3z$. I termini con $\gamma_3$ si cancellano e
$$ (z^2 - \mu\zeta)' = -i\Omega_3\,(z^2 - \mu\zeta) . $$
Quindi $(\lvert z^2 - \mu\zeta\rvert^2)' = 2\operatorname{Re}\bigl(-i\Omega_3\lvert z^2 - \mu\zeta\rvert^2\bigr) = 0$, poiché $\Omega_3$ è reale. Le parti reale e immaginaria di $z^2 - \mu\zeta$ sono i due numeri tra parentesi quadre.
3. La funzione `Heavy` è il campo, e `Kovalevskaya` è l'integrale. Per $I = (2, 2, 1)$, $\mu = 1$, la condizione iniziale $\boldsymbol{\Omega} = (0.5, 0.3, 1.2)$, $\boldsymbol{\gamma} = (0.6, 0, 0.8)$ e il passo $10^{-3}$, il valore è $0.2836$ e varia meno di $10^{-9}$ nel tempo $100$. Con $I_3 = 1.1$, lo stesso $mgl = 1$ e la stessa funzione, varia più di $0.1$, quindi la condizione $I_1 = 2I_3$ conta. Insieme a $E$, $M_z$ e $\lvert\boldsymbol{\gamma}\rvert^2 = 1$ è il quarto integrale.
:::
