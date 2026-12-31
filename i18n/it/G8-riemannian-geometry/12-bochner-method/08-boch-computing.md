---
title: Calcolo
source: content/G8-riemannian-geometry/12-bochner-method/08-boch-computing.md
source_hash: "4b782713"
translator: agent
reviewed_by: ""
---

## Autovalori su una sfera di rotazione

Sia $S$ una sfera con la metrica $W(s)^2 ds^2 + A(s)^2 d\theta^2$, dove $A = 0$ esattamente nei due poli. Usiamo la variabile $t$ con $dt = \frac{W}{A} \, ds$. Varia da $-\infty$ a $\infty$ e la metrica è $A^2(dt^2 + d\theta^2)$. Per $f = u(t) \cos m\theta$ con $m = 0, 1, 2, \dots$
$$ \Delta f = \frac{1}{A^2} (u'' - m^2 u) \cos m\theta , \qquad -\Delta f = \lambda f \iff u'' = (m^2 - \lambda A^2) u . $$ {#eq:boch-shooting}
Ogni autofunzione è una somma di queste funzioni e di quelle con $\sin m\theta$, perché i suoi coefficienti di Fourier in $\theta$ soddisfano la stessa equazione. Quindi ci servono gli autovalori per ogni *frequenza* $m$. Il più piccolo per un dato $m$ ha un'autofunzione $u_m > 0$: è un fatto della teoria di Sturm. Dall'@eq:boch-shooting ottieni $(\lambda - \lambda') \int A^2 u_m u_l \, dt = (m^2 - l^2) \int u_m u_l \, dt$ per gli autovalori minimi $\lambda$ di $m$ e $\lambda'$ di $l$. Quindi cresce con $m$. Per $m = 0$ è $0$. Quindi $\lambda_1$ è il secondo autovalore per $m = 0$ oppure il primo per $m = 1$.

::: algorithm alg:boch-eigenvalue (Primo autovalore per tiro)
In ingresso: le funzioni $A$ e $W$, un passo $h$, una frequenza $m$ e un indice $j$.

1. Calcola $A^2$ negli istanti $0, \frac{h}{2}, h, \dots$ da un punto vicino al primo polo fino a un punto vicino al secondo.
2. Per un numero $\lambda$ risolvi l'@eq:boch-shooting con $u = 1$ e $u' = m$ all'inizio. Questa è la soluzione che resta limitata nel polo. Conta i suoi zeri. Oltre l'ultimo punto $A$ è quasi $0$. Quindi $u$ lì è lineare oppure è una somma di $e^{mt}$ ed $e^{-mt}$. Aggiungi un zero se $(u' + mu)u < 0$.
3. Il numero degli zeri è il numero di autovalori minori di $\lambda$. Usa la bisezione per trovare il $j$-esimo autovalore.
:::

```go file=examples/G8/bochner/eigenvalue.go region=below

// Below returns the number of eigenvalues less than lam for the frequency m.
// The slice a2 has A^2 at the times 0, h/2, h, ... and v is the derivative of u.
func Below(a2 []float64, h, m, lam float64) int {
    u, v, zeros := 1.0, m, 0
    for i := 0; i+2 < len(a2); i += 2 {
        q0, q1, q2 := m*m-lam*a2[i], m*m-lam*a2[i+1], m*m-lam*a2[i+2]
        u1, v1 := v, q0*u
        u2, v2 := v+h/2*v1, q1*(u+h/2*u1)
        u3, v3 := v+h/2*v2, q1*(u+h/2*u2)
        u4, v4 := v+h*v3, q2*(u+h*u3)
        old := u
        u += h / 6 * (u1 + 2*u2 + 2*u3 + u4)
        v += h / 6 * (v1 + 2*v2 + 2*v3 + v4)
        if (u < 0) != (old < 0) {
            zeros++
        }
    }
    if (v+m*u)*u < 0 {
        zeros++
    }
    return zeros
}
```

Nel passo 3 usiamo un secondo fatto di questa teoria, che pure lasciamo senza dimostrazione. Al crescere di $\lambda$, gli zeri di $u$ si spostano verso il primo polo. Quando $\lambda$ supera un autovalore, un altro zero entra dal secondo polo.

Per la sfera unitaria con $h = 0.02$ il programma dà $\lambda_1 = 2$ con un errore fino a $10^{-8}$. Consideriamo gli sferoidi con semiassi $1, 1, c$. Per l'@ex:rcur-spheroid, $K$ è compreso tra $c^2$ e $c^{-2}$, quindi $nk = 2\min(c^2, c^{-2})$.

| $c$ | $m = 0$, secondo | $m = 1$, primo | $\lambda_1$ | $nk$ |
| --- | --- | --- | --- | --- |
| $0.5$ | $3.7407$ | $2.5751$ | $2.5751$ | $0.5$ |
| $1$ | $2$ | $2$ | $2$ | $2$ |
| $2$ | $0.7288$ | $1.5336$ | $0.7288$ | $0.5$ |

Sullo sferoide allungato la prima autofunzione dipende solo dall'altezza. Su quello appiattito ce ne sono due indipendenti, con $m = 1$ (@fig:boch-eigenvalue). Tra i tre, solo la sfera raggiunge il limite, come afferma il @thm:boch-obata.

::: figure fig:boch-eigenvalue {fig=g8-boch-eigenvalue width=1.0}
Prime autofunzioni sugli sferoidi con $c = 0.5$, $1$ e $2$, con curve di livello a $0$ (linea spessa) e a multipli di $\frac14$ del massimo. La funzione è positiva nella parte blu. I numeri sono $\lambda_1$.
:::

## Una forma armonica su un toro

Sia ora data una metrica con coefficienti $E, F, G$ su $\mathbb{R}^2/\mathbb{Z}^2$. Copiamo su una griglia la @prop:boch-shortest.

::: algorithm alg:boch-harmonic (La forma armonica di una classe)
In ingresso: la metrica, i numeri $a, b$ e una griglia di $N \times N$ punti.

1. Una $1$-forma è un numero per ogni lato, il suo integrale sul lato. Una funzione ha un valore in ogni nodo, e $df$ è la differenza tra i due estremi. La forma $\omega_0 = a \, dx + b \, dy$ è chiusa: la somma attorno a ogni quadrato è $0$.
2. Sia $\|\omega\|^2$ la somma sui nodi di $\sqrt{EG - F^2} \, |\omega|^2 / N^2$, dove $|\omega|^2$ è la media sulle quattro coppie di lati nel nodo. Le componenti di $\omega$ sono i numeri dei lati moltiplicati per $N$. Sia $\delta$ l'aggiunta di $d$ sulla griglia.
3. Risolvi $\delta \, df = -\delta\omega_0$ con il metodo del gradiente coniugato, finché l'errore dell'equazione scende sotto una data tolleranza. Restituisci $\omega_0 + df$.
:::

```go file=examples/G8/bochner/harmonic.go region=harmonic

// Harmonic returns the harmonic form w + df in the class of the closed form w,
// and the number of steps. It solves delta(df) = -delta(w) by the method of
// conjugate gradients.
func (t Torus) Harmonic(w Form, tol float64) (Form, int) {
    f := make([]float64, len(w.P))
    r := t.Delta(w)
    for i := range r {
        r[i] = -r[i]
    }
    d, rr, steps := append([]float64{}, r...), dot(r, r), 0
    for ; math.Sqrt(rr) > tol; steps++ {
        q := t.Delta(t.D(d))
        a := rr / dot(d, q)
        for i := range f {
            f[i] += a * d[i]
            r[i] -= a * q[i]
        }
        old := rr
        rr = dot(r, r)
        for i := range d {
            d[i] = r[i] + rr/old*d[i]
        }
    }
    return t.Plus(w, 1, t.D(f)), steps
}
```

La somma attorno a ogni quadrato resta $0$ per ogni $f$. Il risultato è la forma minima della sua classe sulla griglia, a meno di arrotondamenti. Che sia vicina alla forma armonica della metrica liscia lo verifichiamo ma non lo dimostriamo.

Come prova, prendi il toro con la gobba dell'@ex:hori-bump e la classe di $dx$ (@fig:boch-torus-form). Lì $\|dx\|^2 = 1.06471$. La forma armonica $\eta$ ha $\|\eta\|^2 = 1.00117$ per $N = 32$ e $1.00030$ per $N = 64$. Il valore esatto è $1$. Per vederlo, sia $\eta'$ la forma armonica nella classe di $dy$. La riflessione $x \mapsto -x$ e lo scambio tra $x$ e $y$ sono isometrie, quindi $(\eta, \eta') = 0$ e $\|\eta\| = \|\eta'\|$. La forma $\star\eta$ è armonica (@exr:boch-star), ortogonale a $\eta$ e ha la stessa norma di $\eta$. Quindi $\star\eta = \pm\eta'$, e $\|\eta\|^2 = \int \eta \wedge \star\eta = \pm\int \eta \wedge \eta' = \pm\int dx \wedge dy = 1$.

::: figure fig:boch-torus-form {fig=g8-boch-torus-form width=0.9}
(a) Il toro con una gobba come grafico sul quadrato unitario. (b) Curve di livello di $x$ (linee tratteggiate) e di $x + f$, dove $\eta = dx + df$ è la forma armonica nella classe di $dx$. Vale $\eta(v) = 0$ per ogni vettore tangente $v$ a una curva di livello. Avvolgono la gobba.
:::

In dimensione $2$ la stella di Hodge di una $1$-forma è una rotazione di $90°$. Non cambia se moltiplichiamo la metrica per $e^{2v}$. Quindi le $1$-forme armoniche dipendono solo dagli angoli. In altre dimensioni questo è falso.

::: check chk:boch-computing
1. Sulla sfera unitaria $A = 1/\cosh t$. Verifica che $u = 1/\cosh t$ risolve l'@eq:boch-shooting per $m = 1$ e $\lambda = 2$.
2. Quale funzione $u$ corrisponde a $m = 0$ e $\lambda = 2$?
3. Nell'@alg:boch-harmonic, per quali forme $\omega_0$ il risultato è $0$?
:::
