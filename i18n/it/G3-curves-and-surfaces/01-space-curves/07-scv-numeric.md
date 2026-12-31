---
title: Ricostruire una curva al computer
source: content/G3-curves-and-surfaces/01-space-curves/07-scv-numeric.md
source_hash: "fe7198e1"
translator: agent
reviewed_by: ""
---

Per quasi tutte le funzioni $\kappa$ e $\tau$ le equazioni di Frenet non hanno soluzione in forma chiusa. La dimostrazione del @thm:scv-fundamental è però costruttiva, e un computer può seguirla: risolve il sistema lineare per il triedro e intanto integra la tangente. Questa sezione presenta il metodo e ne misura i due errori, l'errore sulla posizione e la perdita di ortonormalità.

## Il metodo

Mettiamo il punto e il triedro in un unico stato $\mathbf{x} = (\mathbf{P}, \mathbf{T}, \mathbf{N}, \mathbf{B}) \in \mathbb{R}^{12}$. La curva e il suo triedro soddisfano
$$ \mathbf{P}' = \mathbf{T} , \quad \mathbf{T}' = \kappa\mathbf{N} , \quad \mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B} , \quad \mathbf{B}' = -\tau\mathbf{N} , $$ {#eq:scv-state}
un sistema lineare $\mathbf{x}' = A(s)\mathbf{x}$ al quale si applica il @thm:scv-linear-ode. Lo risolviamo con il metodo classico di Runge-Kutta (@alg:foe-rk4 di N4), che commette un errore dell'ordine di $h^4$ con passo $h$. Un passo numerico non mantiene il triedro esattamente ortonormale. Quindi dopo ogni passo lo correggiamo con il procedimento di Gram-Schmidt (@alg:gram-schmidt) e poniamo $\mathbf{B} = \mathbf{T} \times \mathbf{N}$.

::: algorithm alg:scv-rebuild (Ricostruire una curva dalla sua curvatura e torsione)
Input: funzioni continue $\kappa > 0$ e $\tau$ su $[0, L]$, un punto $\mathbf{P}_0$, un triedro ortonormale positivo $\mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0$ e il numero $n$ di passi.

1. Poni $h = L/n$ e $\mathbf{x}_0 = (\mathbf{P}_0, \mathbf{T}_0, \mathbf{N}_0, \mathbf{B}_0)$. Sia $\mathbf{f}(s, \mathbf{x})$ il secondo membro dell'@eq:scv-state.
2. Per $i = 0, 1, \dots, n - 1$, con $s = ih$, calcola $\mathbf{k}_1 = \mathbf{f}(s, \mathbf{x}_i)$, $\mathbf{k}_2 = \mathbf{f}(s + h/2, \mathbf{x}_i + h\mathbf{k}_1/2)$, $\mathbf{k}_3 = \mathbf{f}(s + h/2, \mathbf{x}_i + h\mathbf{k}_2/2)$ e $\mathbf{k}_4 = \mathbf{f}(s + h, \mathbf{x}_i + h\mathbf{k}_3)$. Poni $\mathbf{y} = \mathbf{x}_i + h(\mathbf{k}_1 + 2\mathbf{k}_2 + 2\mathbf{k}_3 + \mathbf{k}_4)/6$.
3. Correggi il triedro di $\mathbf{y}$: sostituisci $\mathbf{T}$ con $\mathbf{T}/\lVert\mathbf{T}\rVert$, poi sostituisci $\mathbf{N}$ con la sua parte ortogonale a $\mathbf{T}$ normalizzata, poi sostituisci $\mathbf{B}$ con $\mathbf{T} \times \mathbf{N}$. Chiama il risultato $\mathbf{x}_{i+1}$.
4. Restituisci i punti $\mathbf{P}$ di $\mathbf{x}_0, \dots, \mathbf{x}_n$.
:::

```go file=examples/G3/frenet/frenet.go region=rk4
// Rebuild solves the Frenet system with the curvature kappa and the torsion tau on [0, L] by n steps of the
// classical Runge-Kutta method, from the state x0 at s = 0. If repair is true, it repairs the frame after each
// step. It returns the n + 1 states at s = 0, h, ..., L.
func Rebuild(kappa, tau func(float64) float64, x0 State, L float64, n int, repair bool) []State {
    h := L / float64(n)
    out := make([]State, n+1)
    out[0] = x0
    x := x0
    for i := 0; i < n; i++ {
        s := float64(i) * h
        k1 := rate(x, kappa(s), tau(s))
        k2 := rate(x.step(k1, h/2), kappa(s+h/2), tau(s+h/2))
        k3 := rate(x.step(k2, h/2), kappa(s+h/2), tau(s+h/2))
        k4 := rate(x.step(k3, h), kappa(s+h), tau(s+h))
        x = State{
            P: x.P.Add(k1.P.Add(k2.P.Scale(2)).Add(k3.P.Scale(2)).Add(k4.P).Scale(h / 6)),
            T: x.T.Add(k1.T.Add(k2.T.Scale(2)).Add(k3.T.Scale(2)).Add(k4.T).Scale(h / 6)),
            N: x.N.Add(k1.N.Add(k2.N.Scale(2)).Add(k3.N.Scale(2)).Add(k4.N).Scale(h / 6)),
            B: x.B.Add(k1.B.Add(k2.B.Scale(2)).Add(k3.B.Scale(2)).Add(k4.B).Scale(h / 6)),
        }
        if repair {
            x = Repair(x)
        }
        out[i+1] = x
    }
    return out
}
```

Il test del programma usa una curva la cui soluzione è nota. Per $\kappa = 1/2$ e $\tau = 1/2$, il @cor:scv-helix-unique dà un'elica di raggio $1$ e passo $2\pi$. Il programma la ricostruisce su $s \in [0, 20]$ con $200$ e con $400$ passi. L'errore finale diminuisce di un fattore tra $14$ e $18$, vicino a $2^4 = 16$, come prevede l'ordine $h^4$.

## Deriva del triedro

Senza il passo 3, il triedro cessa lentamente di essere ortonormale. Sia $D(s) = \max_{i,j} \lvert (FF^{\mathsf T} - I)_{ij} \rvert$ a misurare la [deriva]{.idx} del triedro. Per $\kappa$ e $\tau$ costanti possiamo prevederla. La matrice $K$ dell'@eq:scv-frenet-matrix ha autovalori $0$ e $\pm i\omega$ con $\omega = \sqrt{\kappa^2 + \tau^2}$. Un passo di Runge-Kutta moltiplica un autovettore con autovalore $i\omega$ per
$$ R(iy) = 1 + iy - \frac{y^2}{2} - \frac{iy^3}{6} + \frac{y^4}{24} , \qquad \lvert R(iy) \rvert^2 = 1 - \frac{y^6}{72} + \frac{y^8}{576} , $$ {#eq:scv-rk4-damping}
con $y = h\omega$. Ogni passo riduce il triedro di un fattore circa $1 - (h\omega)^6/144$ e dopo $L/h$ passi la deriva è circa $L h^5 \omega^6/72$. La deriva cresce in proporzione alla lunghezza e raddoppiando la risoluzione, cioè dimezzando $h$, la si riduce di un fattore circa $32$.

La @fig:scv-rebuild verifica questo caso sulla curva con $\kappa = 2 + \cos s$ e $\tau = \sin s$. Qui $\omega$ varia tra $1$ e $3$. Per $s \in [0, 200]$ la deriva finale è $0.98$ per $h = 0.4$, $0.14$ per $h = 0.2$, $4.7 \times 10^{-3}$ per $h = 0.1$ e $1.5 \times 10^{-4}$ per $h = 0.05$. Gli ultimi due rapporti sono circa $30$, come previsto. Con la correzione la deriva resta al livello dell'arrotondamento, circa $2 \times 10^{-16}$.

::: figure fig:scv-rebuild {fig=g3-scv-rebuild width=1.0}
A sinistra: la curva con $\kappa = 2 + \cos s$ e $\tau = \sin s$ per $0 \le s \le 8\pi$, ricostruita con $4000$ passi e la correzione. I punti contrassegnano $s = 2\pi k$. A destra: la deriva del triedro senza correzione per i passi $h = 0.4$, $0.2$ e $0.1$, su scala logaritmica.
:::

Le funzioni $\kappa$ e $\tau$ della figura hanno periodo $2\pi$. Per il @cor:scv-periodic, il pezzo di curva corrispondente a ogni periodo è l'immagine del pezzo precedente con un'opportuna isometria rigida diretta $M$. La curva non si chiude: dopo un periodo sta in $(1.41, 0.90, 0.91)$, non nell'origine. I punti contrassegnati sono l'orbita $\mathbf{0}, M(\mathbf{0}), M^2(\mathbf{0}), \dots$ di un movimento elicoidale, quindi stanno su un'elica circolare.

Un triedro riparata resta ortonormale, ma l'errore sulla posizione continua a crescere come $h^4$. La riparazione elimina un tipo di errore. Non rende il metodo più accurato. Altri metodi mantengono il triedro ortonormale per costruzione. Per esempio, aggiornano il triedro con matrici di rotazione $\exp(hK)$ (@def:matrix-exponential), che sono ortogonali con determinante $1$ perché $K$ è antisimmetrica (@exr:scv-exp-skew).

::: check chk:scv-numeric
1. Perché la correzione nel passo 3 calcola $\mathbf{B}$ come $\mathbf{T} \times \mathbf{N}$ invece di normalizzare il $\mathbf{B}$ calcolato?
2. In base all'@eq:scv-rk4-damping, di quanto è grande circa la deriva dopo $10^6$ passi di ampiezza $h = 0.01$ con $\kappa = 1$ e $\tau = 0$?
:::
