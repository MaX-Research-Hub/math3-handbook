---
title: Integratori simplettici
source: content/C8-classical-mechanics/08-canonical-transformations/06-cano-integrators.md
source_hash: "11c5f4c4"
translator: agent
reviewed_by: ""
---

Il flusso di un sistema hamiltoniano è una famiglia di applicazioni canoniche. Un metodo al calcolatore sostituisce il flusso su un intervallo di tempo breve $h$ con un'applicazione più semplice. Ora costruiamo metodi il cui passo è un'applicazione canonica.

## Due metodi

Trattiamo funzioni separabili $H(q, p) = T(p) + U(q)$. Allora le equazioni di Hamilton sono $q' = \nabla T(p)$ e $p' = -\nabla U(q)$. Le due parti sono la deriva e il colpo dell'@ex:cano-shears, e il flusso di ogni parte ha una formula semplice.

::: definition def:cano-symplectic-euler (Metodo di Eulero simplettico)
Il passo del **metodo di Eulero simplettico** con $h > 0$ è $(q, p) \mapsto (q_+, p_+)$ con
$$ p_+ = p - h\nabla U(q) , \qquad q_+ = q + h\nabla T(p_+) . $$ {#eq:cano-symplectic-euler}
:::

::: lean def:cano-symplectic-euler
:::

L'unica differenza rispetto al metodo di Eulero (@alg:euler-method) è che la seconda formula usa il nuovo momento. Esiste una seconda versione, che prima modifica $q$ e poi usa la nuova posizione nel colpo. In questo capitolo i numeri si riferiscono all'@eq:cano-symplectic-euler.

::: definition def:cano-stormer-verlet (Metodo di Störmer-Verlet)
Il passo del **metodo di Störmer-Verlet** con $h > 0$ è
$$ p_{1/2} = p - \frac{h}{2}\nabla U(q) , \qquad q_+ = q + h\nabla T(p_{1/2}) , \qquad p_+ = p_{1/2} - \frac{h}{2}\nabla U(q_+) . $$ {#eq:cano-verlet}
:::

::: lean def:cano-stormer-verlet
:::

Il metodo si chiama anche metodo del salto della rana (*leapfrog*). Un metodo a un passo è un **integratore simplettico** se ogni passo per un sistema hamiltoniano è un'applicazione canonica, sull'aperto dove il passo è definito.

::: algorithm alg:cano-symplectic-euler (Un passo del metodo di Eulero simplettico)
1. In ingresso: $\nabla T$, $\nabla U$, uno stato $(q, p)$ e un passo $h > 0$
2. sostituisci $p$ con $p - h\nabla U(q)$
3. sostituisci $q$ con $q + h\nabla T(p)$
4. restituisci $(q, p)$
:::

```go file=examples/C8/symplectic/symplectic.go region=euler
n := len(z) / 2
w := append([]float64(nil), z...)
q, p := w[:n], w[n:]
for i, g := range gradU(q) {
    p[i] -= h * g
}
for i, v := range gradT(p) {
    q[i] += h * v
}
return w
```

::: algorithm alg:cano-stormer-verlet (Un passo del metodo di Störmer-Verlet)
1. In ingresso: $\nabla T$, $\nabla U$, uno stato $(q, p)$ e un passo $h > 0$
2. sostituisci $p$ con $p - \frac{h}{2}\nabla U(q)$
3. sostituisci $q$ con $q + h\nabla T(p)$
4. sostituisci $p$ con $p - \frac{h}{2}\nabla U(q)$
5. restituisci $(q, p)$
:::

```go file=examples/C8/symplectic/symplectic.go region=verlet
n := len(z) / 2
w := append([]float64(nil), z...)
q, p := w[:n], w[n:]
for i, g := range gradU(q) {
    p[i] -= h / 2 * g
}
for i, v := range gradT(p) {
    q[i] += h * v
}
for i, g := range gradU(q) {
    p[i] -= h / 2 * g
}
return w
```

Nell'ultimo algoritmo compaiono due gradienti di $U$, ma il secondo è il primo del passo successivo. Quindi un calcolo lungo richiede un solo nuovo gradiente per ogni passo.

::: proposition prop:cano-euler-canonical (Il metodo di Eulero simplettico è canonico)
Sia $U$ liscia su un aperto $W \subseteq \mathbb{R}^n$ e $T$ liscia su $\mathbb{R}^n$. Per ogni $h$ l'applicazione @eq:cano-symplectic-euler è un diffeomorfismo canonico da $W \times \mathbb{R}^n$ su un sottoinsieme aperto di $\mathbb{R}^{2n}$.
:::

::: lean prop:cano-euler-canonical
:::

Lo dimostri nell'@exr:cano-euler-canonical.

::: proposition prop:cano-verlet-canonical (Il metodo di Störmer-Verlet è canonico)
Con $U$ e $T$ come prima, sia $S_h$ il passo @eq:cano-verlet sull'aperto di tutti i $(q, p) \in W \times \mathbb{R}^n$ con $q_+ \in W$. Allora $S_h$ è un diffeomorfismo canonico sulla sua immagine, e il suo inverso è $S_{-h}$, la stessa formula con $-h$ al posto di $h$.
:::

::: lean prop:cano-verlet-canonical
:::

Lo dimostri nell'@exr:cano-verlet-composition. Confronta il passo di Eulero esplicito per $n = 1$, $(q + hT'(p), p - hU'(q))$. La sua derivata ha determinante $1 + h^2T''(p)U''(q)$. Per il pendolo questo vale $1 + h^2\cos q$, che non è $1$. Vicino al punto di equilibrio stabile ogni passo aumenta le aree.

## Il pendolo su un lungo periodo

::: example ex:cano-pendulum-energy (Quattro metodi sul pendolo)
Sia $H = \frac12p^2 - \cos q$, con condizione iniziale $q(0) = 1$, $p(0) = 0$. La tabella dà il valore massimo di $\lvert H(q_k, p_k) - H(q_0, p_0) \rvert$ sui passi fino al tempo $t$. RK4 è il metodo classico di Runge-Kutta (@alg:foe-rk4).

| Metodo | $h$ | fino a $t = 10$ | fino a $t = 10^4$ |
| --- | --- | --- | --- |
| Eulero esplicito | $0.1$ | $0.540$ | più di $100$ |
| Eulero esplicito | $0.2$ | $1.32$ | più di $100$ |
| Eulero simplettico | $0.1$ | $0.0226$ | $0.0226$ |
| Eulero simplettico | $0.2$ | $0.0473$ | $0.0473$ |
| Störmer-Verlet | $0.1$ | $0.00106$ | $0.00106$ |
| Störmer-Verlet | $0.2$ | $0.00424$ | $0.00425$ |
| RK4 | $0.1$ | $5.27 \cdot 10^{-7}$ | $4.58 \cdot 10^{-4}$ |
| RK4 | $0.2$ | $1.54 \cdot 10^{-5}$ | $1.44 \cdot 10^{-2}$ |
:::

La @fig:cano-energy-error mostra la crescita degli errori e insegna tre cose.

- Eulero esplicito guadagna energia. Con $h = 0.2$ l'energia calcolata supera $1$ dopo $t = 14.6$. Da quel momento in poi il pendolo calcolato compie un giro completo, cosa che il pendolo reale non fa mai.
- RK4 è il metodo più accurato all'inizio. Ma il suo errore di energia cresce in proporzione a $t$. Con $h = 0.2$ alla fine è maggiore di quello di Störmer-Verlet.
- Per i due metodi simplettici l'errore a $t = 10^4$ è lo stesso che dopo le prime poche oscillazioni. Con il passo dimezzato è circa la metà per il metodo di Eulero simplettico e circa un quarto per il metodo di Störmer-Verlet.

::: figure fig:cano-energy-error {fig=c8-cano-energy-error width=1.0}
L'errore di energia massimo fino al tempo $t$ per il pendolo con $q(0) = 1$, $p(0) = 0$ e $h = 0.2$, su scale logaritmiche. L'errore di RK4 cresce lungo una retta di pendenza $1$. Gli errori dei due metodi simplettici restano costanti fino a $t = 10^4$.
:::

Il fatto che l'errore resti costante fino a $t = 10^4$ è un'osservazione. La proprietà canonica non la dimostra di per sé. La @sec:cano-link-c1 espone ciò che si sa. L'energia calcolata non è costante nemmeno in senso locale: sale e scende durante ogni oscillazione. «Simplettico» significa che $\omega$ viene preservato, non che $H$ viene preservato.

La @fig:cano-verlet-phase confronta orbite intere. I punti del metodo di Störmer-Verlet restano vicino a curve chiuse. I punti del metodo di Eulero esplicito si spostano verso l'esterno e attraversano la separatrice.

::: figure fig:cano-verlet-phase {fig=c8-cano-verlet-phase width=1.0}
Il pendolo con $h = 0.2$. La curva tratteggiata è la separatrice. (a) Störmer-Verlet, 200 passi da $q = 0.5, 1, 1.5, 2, 2.5$ con $p = 0$. I punti restano vicini a curve chiuse. (b) Eulero esplicito, 100 passi da $q = 1$, $p = 0$. I punti si avvitano verso l'esterno, e il pendolo calcolato compie un giro completo.
:::

## Un pianeta per mille periodi

::: example ex:cano-kepler-verlet (L'orbita di Keplero di esempio)
Prendi l'orbita dell'@ex:nwtn-running-elements con $m = k = 1$, $\mathbf{q}(0) = (1, 0)$ e $\mathbf{p}(0) = (0, 1.2)$. Ha $E = -0.28$, l'eccentricità $0.44$ e il periodo $14.9933$. Calcoliamo $1000$ periodi con il metodo di Störmer-Verlet.

| Passi in un periodo | errore di energia massimo | rotazione dell'asse | distanza dopo $10$ periodi | dopo $1000$ periodi |
| --- | --- | --- | --- | --- |
| $200$ | $4.45 \cdot 10^{-4}$ | $-3.09$ | $0.443$ | $1.59$ |
| $400$ | $1.11 \cdot 10^{-4}$ | $-0.774$ | $0.111$ | $3.20$ |

L'errore di energia raggiunge il suo valore massimo nel primo periodo e non cresce oltre. Il momento angolare è costante entro gli errori di arrotondamento. Il motivo è semplice: un colpo modifica $\mathbf{p}$ di un multiplo di $\mathbf{q}$, e una deriva modifica $\mathbf{q}$ di un multiplo di $\mathbf{p}$. Nessuna delle due modifica $\mathbf{q} \times \mathbf{p}$.
:::

Ma il pianeta calcolato non si trova dove si trova quello reale. L'asse dell'ellisse ruota, in senso orario in questo esempio, dell'angolo indicato nella tabella (in radianti). Il vettore di Runge-Lenz non viene preservato. Anche la posizione sull'orbita è sbagliata: le ultime due colonne danno la distanza euclidea tra il punto calcolato e quello esatto. Dopo $1000$ periodi questa distanza ha la dimensione dell'orbita per tutti e due i passi. Quindi un metodo simplettico conserva la forma del moto su un lungo periodo, ma non dà la posizione corretta. La @fig:cano-kepler-verlet mostra tutti e due i fatti.

::: figure fig:cano-kepler-verlet {fig=c8-cano-kepler-verlet width=1.0}
L'orbita di Keplero di esempio con il metodo di Störmer-Verlet, con $200$ passi in un periodo. (a) L'ellisse esatta (tratteggiata) e i periodi calcolati $1$, $250$ e $500$. L'asse ruota in senso orario. (b) L'errore di energia massimo in ogni periodo, per $1000$ periodi. Resta sotto $4.5 \cdot 10^{-4}$.
:::

::: pitfall pit:cano-variable-step (Cambiare il passo)
Viene la tentazione di usare un passo piccolo vicino al centro e uno grande in lontananza. Se $h$ dipende dallo stato, il passo è $z \mapsto S_{h(z)}(z)$. Questa applicazione in generale non è canonica, e il buon comportamento su tempi lunghi può andar perso. Per questo motivo l'@alg:cano-stormer-verlet ha un $h$ fisso.
:::

::: check chk:cano-integrators
1. Scrivi un passo del metodo di Eulero simplettico per $H = \frac12(q^2 + p^2)$ come matrice, e controllane il determinante.
2. Dimostra che questo passo conserva esattamente la funzione $p^2 - hqp + q^2$.
3. Per quali $h > 0$ le curve di livello di questa funzione sono ellissi? Cosa può accadere ai punti per $h$ più grande?
:::
