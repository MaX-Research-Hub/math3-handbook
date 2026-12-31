---
title: Le formule di Weierstrass-Enneper
source: content/G3-curves-and-surfaces/11-minimal-surfaces/04-msf-weierstrass.md
source_hash: "6a758a5b"
translator: agent
reviewed_by: ""
---

Le coordinate di una superficie minima in coordinate isoterme sono armoniche, e le funzioni armoniche nel piano sono le parti reali di funzioni complesse. Questa sezione ne ricava una ricetta: due polinomi $f$ e $g$ a coefficienti complessi danno una superficie minima. Ogni superficie della famiglia del catenoide e dell'elicoide viene da una sola superficie, moltiplicando per un numero complesso di modulo $1$.

## Tre derivate complesse

Identifichiamo il punto $(u, v)$ del piano con $z = u + iv \in \mathbb{C}$. Per una carta $\mathbf{x} = (x_1, x_2, x_3)$ sia
$$ \phi_k = \frac{\partial x_k}{\partial u} - i\,\frac{\partial x_k}{\partial v} , \qquad k = 1, 2, 3 . $$ {#eq:msf-phi}
Allora $\sum_k \phi_k^2 = \lVert \mathbf{x}_u \rVert^2 - \lVert \mathbf{x}_v \rVert^2 - 2i\langle \mathbf{x}_u, \mathbf{x}_v \rangle = E - G - 2iF$ e $\sum_k \lvert \phi_k \rvert^2 = E + G$. Quindi
$$ \mathbf{x} \text{ è isoterma} \iff \phi_1^2 + \phi_2^2 + \phi_3^2 = 0 , \qquad \text{e allora } \lambda^2 = \tfrac12 \big( \lvert \phi_1 \rvert^2 + \lvert \phi_2 \rvert^2 + \lvert \phi_3 \rvert^2 \big) . $$ {#eq:msf-isotropic}

I polinomi in $z$ sono la fonte più semplice di funzioni armoniche. Sia $P(z) = \sum_n c_n z^n$ con $c_n \in \mathbb{C}$ e sia $P'$ la sua derivata, calcolata termine per termine. Nelle variabili $u$ e $v$ la regola della catena dà $\partial_u z^n = n z^{n-1}$ e $\partial_v z^n = i n z^{n-1}$, quindi
$$ \partial_u P = P' , \qquad \partial_v P = iP' , \qquad \Delta P = P'' + i^2 P'' = 0 . $$ {#eq:msf-polynomial}
Scriviamo $P = A + iB$ con $A$ e $B$ reali. Allora $A$ e $B$ sono armoniche, e le prime due equazioni dicono $A_u + iB_u = P'$ e $A_v + iB_v = iP'$. Quindi $A_u = \operatorname{Re} P'$ e $A_v = -\operatorname{Im} P'$, cioè
$$ \frac{\partial A}{\partial u} - i \frac{\partial A}{\partial v} = P' . $$
Quindi per $\mathbf{x} = \operatorname{Re}(P_1, P_2, P_3)$ i numeri $\phi_k$ dell'@eq:msf-phi sono $P_k'$.

## Le formule

::: definition def:msf-weierstrass-data (Dati di Weierstrass)
I **dati di Weierstrass** sono due polinomi $f$ e $g$ a coefficienti complessi, con $f \ne 0$. La loro superficie è $\mathbf{x} = \operatorname{Re}(\Phi_1, \Phi_2, \Phi_3)$, dove $\Phi_k$ è il polinomio con $\Phi_k(0) = 0$ e $\Phi_k' = \phi_k$ per
$$ \phi_1 = \tfrac12 f \, (1 - g^2) , \qquad \phi_2 = \tfrac{i}{2} f \, (1 + g^2) , \qquad \phi_3 = f g . $$ {#eq:msf-weierstrass}
:::

::: lean def:msf-weierstrass-data
:::

::: theorem thm:msf-weierstrass (Le formule di Weierstrass-Enneper)
Siano $(f, g)$ dati di Weierstrass con superficie $\mathbf{x}$. Allora
$$ E = G = \lambda^2 = \tfrac14 \lvert f \rvert^2 \big( 1 + \lvert g \rvert^2 \big)^2 , \qquad F = 0 . $$
Quindi $\mathbf{x}$ è regolare esattamente nei punti con $f(z) \ne 0$. Lì è minima e la sua normale unitaria è
$$ N = \frac{1}{1 + \lvert g \rvert^2} \big( 2\operatorname{Re} g, \ 2\operatorname{Im} g, \ \lvert g \rvert^2 - 1 \big) . $$ {#eq:msf-normal}
:::

::: proof
Per l'@eq:msf-polynomial i $\phi_k$ dell'@eq:msf-phi per $\mathbf{x}$ sono quelli dell'@eq:msf-weierstrass. La somma dei loro quadrati è
$$ \tfrac14 f^2 \big( (1 - g^2)^2 - (1 + g^2)^2 \big) + f^2 g^2 = \tfrac14 f^2 \cdot (-4g^2) + f^2 g^2 = 0 . $$
Quindi $\mathbf{x}$ è isoterma per l'@eq:msf-isotropic, con
$$ 2\lambda^2 = \tfrac14 \lvert f \rvert^2 \big( \lvert 1 - g^2 \rvert^2 + \lvert 1 + g^2 \rvert^2 \big) + \lvert f \rvert^2 \lvert g \rvert^2 = \tfrac12 \lvert f \rvert^2 \big( 1 + \lvert g \rvert^4 \big) + \lvert f \rvert^2 \lvert g \rvert^2 , $$
poiché $\lvert 1 - w \rvert^2 + \lvert 1 + w \rvert^2 = 2 + 2\lvert w \rvert^2$. Questa è la formula per $\lambda^2$, che è $0$ esattamente dove $f = 0$. Le coordinate di $\mathbf{x}$ sono parti reali di polinomi, quindi sono armoniche, e $\mathbf{x}$ è minima per il @thm:msf-harmonic.

Per la normale, sia $\mathbf{n} = (2\operatorname{Re} g, 2\operatorname{Im} g, \lvert g \rvert^2 - 1)$ e sia $\phi = (\phi_1, \phi_2, \phi_3)$. Con $\operatorname{Re} g + i\operatorname{Im} g = g$ e $\operatorname{Re} g - i\operatorname{Im} g = \bar g$,
$$ \sum_k n_k \phi_k = f \big( (1 - g^2)\operatorname{Re} g + i(1 + g^2)\operatorname{Im} g + (\lvert g \rvert^2 - 1) g \big) = f \big( g - g^2 \bar g + \lvert g \rvert^2 g - g \big) = 0 . $$
Le parti reale e immaginaria di questa somma sono $\langle \mathbf{n}, \mathbf{x}_u \rangle$ e $-\langle \mathbf{n}, \mathbf{x}_v \rangle$. Quindi $\mathbf{n}$ è normale alla superficie e $\lVert \mathbf{n} \rVert = 1 + \lvert g \rvert^2$. Per il segno, la terza coordinata di $\mathbf{x}_u \times \mathbf{x}_v$ è
$$ \operatorname{Re}\phi_2 \operatorname{Im}\phi_1 - \operatorname{Re}\phi_1 \operatorname{Im}\phi_2 = \operatorname{Im}\big( \phi_1 \bar\phi_2 \big) = \tfrac14 \lvert f \rvert^2 \big( \lvert g \rvert^4 - 1 \big) = \lambda^2 \, \frac{\lvert g \rvert^2 - 1}{1 + \lvert g \rvert^2} , $$
che è la terza coordinata di $\lambda^2 \mathbf{n}/\lVert \mathbf{n} \rVert$. Questo fissa il segno dove $\lvert g \rvert \ne 1$. Se $g$ non è costante, questi punti sono densi e il segno vale in tutti i punti per continuità. Se $g$ è costante, la superficie è piana, e un calcolo diretto di $\mathbf{x}_u \times \mathbf{x}_v$ dà il segno.
:::

::: lean thm:msf-weierstrass
:::

La normale dell'@eq:msf-normal è il punto della sfera unitaria che la proiezione stereografica dell'@eq:rsf-stereo manda in $g(z)$, per l'@eq:rsf-stereo-inverse. Quindi $g$ è l'applicazione di Gauss, letta nella carta stereografica, e $f$ fissa le dimensioni della superficie.

::: example ex:msf-enneper-data (La superficie di Enneper con $f = 1$, $g = z$)
Con $f = 1$ e $g = z$ le derivate sono $\phi = \big( \frac12(1 - z^2), \frac{i}{2}(1 + z^2), z \big)$, quindi
$$ \Phi_1 = \tfrac12 \Big( z - \frac{z^3}{3} \Big) , \qquad \Phi_2 = \tfrac{i}{2} \Big( z + \frac{z^3}{3} \Big) , \qquad \Phi_3 = \tfrac12 z^2 . $$
Con $z^3 = u^3 - 3uv^2 + i(3u^2 v - v^3)$ le parti reali sono
$$ \mathbf{x}(u, v) = \tfrac12 \Big( u - \frac{u^3}{3} + uv^2, \ -v + \frac{v^3}{3} - u^2 v, \ u^2 - v^2 \Big) . $$
Questa è la metà dell'applicazione della @def:msf-enneper nel punto $(u, -v)$. Quindi i dati $(1, z)$ danno la superficie di Enneper con metà delle sue dimensioni, e $\lambda = \frac12(1 + u^2 + v^2)$. Abbiamo disegnato la @fig:msf-enneper da queste formule.
:::

## L'algoritmo

Il pacchetto `minimal` calcola la superficie per dati polinomiali. Salva un polinomio come elenco dei suoi coefficienti complessi, forma i prodotti dell'@eq:msf-weierstrass e integra termine per termine.

::: algorithm alg:msf-weierstrass (Superfici minime da dati polinomiali)
In ingresso: i coefficienti dei polinomi $f$ e $g$, un punto $(u, v)$ e un angolo $t$.

1. Forma i polinomi $\phi_1$, $\phi_2$, $\phi_3$ dell'@eq:msf-weierstrass.
2. Sostituisci $c_n z^n$ con $c_n z^{n+1}/(n + 1)$ in ognuno, per ottenere $\Phi_1$, $\Phi_2$, $\Phi_3$.
3. Restituisci $\operatorname{Re}\big( e^{it} \Phi_k(u + iv) \big)$ per $k = 1, 2, 3$, con ogni polinomio valutato con la regola di Horner.
:::

::: lean alg:msf-weierstrass
:::

```go file=examples/G3/minimal/minimal.go region=weierstrass
// Weierstrass returns the antiderivatives Phi_1, Phi_2, Phi_3 with Phi_k(0) = 0 of
// phi_1 = f(1 - g^2)/2, phi_2 = i f(1 + g^2)/2 and phi_3 = f g, for polynomial data f and g.
func Weierstrass(f, g Poly) [3]Poly {
    one := Poly{1}
    g2 := g.Mul(g)
    phi := [3]Poly{
        f.Mul(Add(0.5, one, -0.5, g2)),
        f.Mul(Add(0.5i, one, 0.5i, g2)),
        f.Mul(g),
    }
    var out [3]Poly
    for k, p := range phi {
        q := make(Poly, len(p)+1)
        for j, c := range p {
            q[j+1] = c / complex(float64(j+1), 0)
        }
        out[k] = q
    }
    return out
}

// Patch returns the surface x(u, v) = Re(e^{it} Phi(u + iv)) of the associate family of the data with the
// antiderivatives Phi. The value t = 0 gives the surface of the data.
func Patch(phi [3]Poly, t float64) surface.Patch {
    rot := cmplx.Exp(complex(0, t))
    return func(u, v float64) Vec {
        z := complex(u, v)
        var x Vec
        for k := range phi {
            x[k] = real(rot * phi[k].Eval(z))
        }
        return x
    }
}
```

I test confrontano il risultato con la @def:msf-enneper per i dati $(1, z)$. Per i dati $f = 1 + z^2$ e $g = z^2$ calcolano $H$ con differenze centrali di passo $10^{-4}$ sul quadrato $[-0.8, 0.8]^2$, per $t = 0$, $0.4$, $\pi/2$ e $2$. Il valore massimo di $\lvert H \rvert$ è $1.6 \cdot 10^{-7}$, cioè dell'ordine dell'errore delle differenze, e $E$, $F$, $G$ coincidono con il @thm:msf-weierstrass a $10^{-7}$.

## La famiglia associata

L'angolo $t$ dell'@alg:msf-weierstrass moltiplica ogni $\phi_k$ per $e^{it}$. Così le due somme dell'@eq:msf-isotropic non cambiano, quindi otteniamo una nuova superficie minima con la stessa $\lambda$. La superficie con $t = \pi/2$ è la [superficie coniugata]{.idx}, e l'intera famiglia è la **famiglia associata**. Esiste per ogni superficie minima, non solo per quelle con dati polinomiali.

::: proposition prop:msf-associate-family (La famiglia associata)
Sia $\mathbf{x} \colon B \to \mathbb{R}^3$ una carta minima con coordinate isoterme su un disco aperto $B$. Allora esiste una carta minima $\mathbf{x}^*$ su $B$ con $\phi^* = i\phi$ nella notazione dell'@eq:msf-phi, unica a meno di una traslazione. Per ogni $t$ l'applicazione
$$ \mathbf{x}_t = \cos t \, \mathbf{x} + \sin t \, \mathbf{x}^* $$
è minima e isoterma con la stessa $\lambda$ di $\mathbf{x}$, e ha la stessa normale unitaria $N(u, v)$. Quindi le applicazioni $\mathbf{x}(u, v) \mapsto \mathbf{x}_t(u, v)$ sono isometrie locali.
:::

::: proof
Ogni coordinata $x_k$ è armonica per il @thm:msf-harmonic, quindi il campo $(\partial_v x_k, -\partial_u x_k)$ su $B$ è chiuso: $\partial_v \partial_v x_k = \partial_u(-\partial_u x_k)$. Per il @thm:poincare-lemma ha un potenziale $x^*_k$, unico a meno di una costante, con $\partial_u x^*_k = \partial_v x_k$ e $\partial_v x^*_k = -\partial_u x_k$. Allora
$$ \phi^*_k = \partial_v x_k + i\,\partial_u x_k = i\big( \partial_u x_k - i\,\partial_v x_k \big) = i\phi_k , $$
e $\Delta x^*_k = \partial_u\partial_v x_k - \partial_v\partial_u x_k = 0$. L'applicazione $\mathbf{x}_t$ ha $\phi_t = (\cos t + i\sin t)\phi = e^{it}\phi$ e coordinate armoniche. Tutte e due le somme dell'@eq:msf-isotropic sono le stesse per $\phi_t$ e per $\phi$, quindi $\mathbf{x}_t$ è isoterma con la stessa $\lambda$, ed è minima per il @thm:msf-harmonic.

Per la normale scriviamo $\phi = \mathbf{a} + i\mathbf{b}$ con vettori reali $\mathbf{a} = \mathbf{x}_u$ e $\mathbf{b} = -\mathbf{x}_v$. Il prodotto vettoriale, esteso a vettori complessi con la stessa formula, dà $\phi \times \bar\phi = -2i \, \mathbf{a} \times \mathbf{b}$, quindi
$$ \mathbf{x}_u \times \mathbf{x}_v = -\mathbf{a} \times \mathbf{b} = -\tfrac{i}{2} \, \phi \times \bar\phi . $$
Per $\phi_t = e^{it}\phi$ il fattore $e^{it} e^{-it} = 1$ si semplifica, quindi $\mathbf{x}_{t,u} \times \mathbf{x}_{t,v} = \mathbf{x}_u \times \mathbf{x}_v$. L'ultimo enunciato segue dal @thm:ffm-isometry-criterion.
:::

::: lean prop:msf-associate-family
:::

Per dati polinomiali la superficie coniugata è la superficie dei dati $(if, g)$, e $\mathbf{x}_t$ è la superficie di $(e^{it} f, g)$. Per il catenoide $\mathbf{c}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$ i numeri dell'@eq:msf-phi sono
$$ \phi^{\mathbf c} = \big( -\cosh v\sin u - i\sinh v\cos u , \ \cosh v\cos u - i\sinh v\sin u , \ -i \big) . $$
L'elicoide $\mathbf{h}(u, v) = (\sinh v\sin u, -\sinh v\cos u, u)$ ha $\phi^{\mathbf h} = (\sinh v\cos u - i\cosh v\sin u, \ \sinh v\sin u + i\cosh v\cos u, \ 1)$, e un confronto termine per termine mostra che $\phi^{\mathbf h} = i\phi^{\mathbf c}$. Quindi l'elicoide è la superficie coniugata del catenoide, e l'@eq:ffm-family è la sua famiglia associata. È nella @fig:msf-associate.

::: figure fig:msf-associate {fig=g3-msf-associate width=1.0}
La famiglia associata $\mathbf{x}_t = \cos t\,\mathbf{c} + \sin t\,\mathbf{h}$ dal catenoide ($t = 0$) all'elicoide ($t = \pi/2$), con $0 \le u \le 2\pi$ e $\lvert v \rvert \le 1$. La stessa curva $v = 0.6$ è disegnata su ogni superficie. Ha la stessa lunghezza su tutte, e anche la normale lungo la curva è la stessa.
:::

::: check chk:msf-weierstrass
1. Trova la superficie dei dati $f = 2$, $g = 0$.
2. Trova la superficie coniugata della superficie della domanda 1.
3. Dimostra che $\phi = (1, i, 0)$ soddisfa l'@eq:msf-isotropic e trova una carta con questi $\phi_k$.
:::
