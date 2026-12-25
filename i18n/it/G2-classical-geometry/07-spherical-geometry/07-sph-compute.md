---
title: Triangoli sferici al computer
source: content/G2-classical-geometry/07-spherical-geometry/07-sph-compute.md
source_hash: "2b5d5589"
translator: agent
reviewed_by: ""
---

Il pacchetto `examples/G2/sphere` calcola i lati, gli angoli e l'area di un triangolo a partire dai suoi vertici, e la proiezione stereografica. I suoi test verificano il triangolo dell'ottante, le leggi della @sec:sph-trigonometry e triangoli piccoli.

## Distanze senza arcocoseno

La formula $d(x, y) = \arccos \langle x, y \rangle$ è esatta, ma perde precisione per punti molto vicini. Per un $d$ piccolo, il prodotto scalare è $\cos d \approx 1 - d^2/2$. Vicino a $1$, i numeri di tipo `float64` distano fra loro circa $10^{-16}$, quindi $d^2$ ha un errore di circa $10^{-16}$ e $d$ ha un errore di circa $10^{-8}$. Sulla Terra questo corrisponde a $6$ cm, e due punti a $1$ mm l'uno dall'altro risultano a distanza $0$.

Per versori, $|x \times y| = \sin d$ e $\langle x, y \rangle = \cos d$, quindi $d$ è l'angolo del punto $(\langle x, y \rangle, |x \times y|)$ nel piano. La funzione `atan2` calcola questo angolo con piena precisione per ogni $d$ in $[0, \pi]$. L'angolo in un vertice usa la stessa funzione con le normali della @sec:sph-trigonometry.

::: algorithm alg:sph-solve (Risolvere un triangolo dai suoi vertici)
1. per ogni lato, calcola la sua lunghezza come `atan2` della norma del prodotto vettoriale e del prodotto scalare dei suoi due vertici
2. per ogni vertice $C$ con gli altri vertici $A$ e $B$, calcola le normali $C \times A$ e $C \times B$
3. calcola l'angolo in $C$ come `atan2` della norma del prodotto vettoriale e del prodotto scalare delle due normali
:::

```go file=examples/G2/sphere/sphere.go region=solve
// Dist returns the spherical distance arccos <x, y> of two points. It uses
// atan2, which keeps its precision for points that are close together.
func Dist(x, y Vec) float64 {
    return math.Atan2(Norm(Cross(x, y)), Dot(x, y))
}

// Angle returns the angle at the vertex c of the triangle abc: the angle
// between the planes through 0, c, a and through 0, c, b.
func Angle(a, b, c Vec) float64 {
    n1, n2 := Cross(c, a), Cross(c, b)
    return math.Atan2(Norm(Cross(n1, n2)), Dot(n1, n2))
}
```

Per il triangolo dell'ottante, la funzione `Solve` del pacchetto restituisce i tre lati e i tre angoli come $\pi/2$, con precisione $10^{-12}$. Per un triangolo senza simmetrie, il test verifica il @thm:sph-law-cosines, il @thm:sph-dual-law-cosines e il @thm:sph-law-sines con precisione $10^{-12}$.

::: example ex:sph-london-tokyo (Da Londra a Tokyo)
Londra ha latitudine $51.5074^\circ$ N e longitudine $0.1278^\circ$ O, e Tokyo ha $35.6762^\circ$ N e $139.6503^\circ$ E. Il punto con latitudine $\varphi$ e longitudine $\lambda$ è $(\cos \varphi \cos \lambda, \cos \varphi \sin \lambda, \sin \varphi)$. Il programma dà il prodotto scalare $0.0704$ e la distanza $1.5003$, che è $85.96^\circ$. Su una sfera di raggio $6371$ km questo corrisponde a $9559$ km.

La rotta lungo la circonferenza massima lascia Londra con un azimut di $31.7^\circ$ e raggiunge la latitudine $70.9^\circ$ N. Una nave che tiene sempre lo stesso azimut segue invece una lossodromia. Da Londra a Tokyo la lossodromia è lunga $11294$ km, il $18$ per cento in più della circonferenza massima. La @fig:sph-navigation mostra entrambe le rotte.
:::

::: figure fig:sph-navigation {fig=g2-sph-navigation width=0.5}
Le rotte da Londra a Tokyo su un mappamondo visto da sopra l'Asia settentrionale. La rotta lungo la circonferenza massima, in colore, ha lunghezza $9559$ km e raggiunge la latitudine $70.9^\circ$ N. La lossodromia, in nero, tiene sempre lo stesso azimut ed è lunga $11294$ km.
:::

## L'area di un triangolo

Per verificare il @thm:sph-girard, il pacchetto calcola anche l'area senza usare quel teorema. Suddivide il triangolo $k$ volte in quattro e somma le aree dei $4^k$ triangoli piani in $\mathbb{R}^3$ con gli stessi vertici.

::: algorithm alg:sph-area (L'area di un triangolo in due modi)
1. con il teorema di Girard: somma i tre angoli dell'@alg:sph-solve e sottrai $\pi$
2. per suddivisione: se $k = 0$, restituisci metà della norma di $(B - A) \times (C - A)$
3. altrimenti, dividi il triangolo in quattro con i punti medi dei suoi lati, portati sulla sfera, e restituisci la somma delle quattro aree con $k - 1$
:::

```go file=examples/G2/sphere/sphere.go region=area
// FlatArea cuts the triangle ABC k times into four, with the midpoints of the
// sides pushed out to the sphere, and returns the sum of the areas of the
// 4^k flat triangles with the same corners.
func FlatArea(A, B, C Vec, k int) float64 {
    if k == 0 {
        return Norm(Cross(Vec{B[0] - A[0], B[1] - A[1], B[2] - A[2]},
            Vec{C[0] - A[0], C[1] - A[1], C[2] - A[2]})) / 2
    }
    mid := func(u, v Vec) Vec { return Unit(Vec{u[0] + v[0], u[1] + v[1], u[2] + v[2]}) }
    ab, bc, ca := mid(A, B), mid(B, C), mid(C, A)
    return FlatArea(A, ab, ca, k-1) + FlatArea(ab, B, bc, k-1) +
        FlatArea(ca, bc, C, k-1) + FlatArea(ab, bc, ca, k-1)
}
```

Per il triangolo dell'ottante, le aree piane per $k = 0, 1, \dots, 5$ sono
$$0.8660, \quad 1.3022, \quad 1.4944, \quad 1.5510, \quad 1.5658, \quad 1.5695,$$
e il teorema di Girard dà $\pi/2 = 1.5708$. L'errore diminuisce di circa $4$ volte a ogni passo. Il test verifica questo per $k$ fino a $7$.

::: check chk:sph-compute
1. Perché il programma non calcola l'angolo in $C$ come $\arccos$ del prodotto scalare dei vettori tangenti?
2. Due città si trovano sull'equatore alle longitudini $0^\circ$ e $90^\circ$ E. Calcola la distanza sulla circonferenza massima e quella sulla lossodromia su una sfera di raggio $6371$ km.
3. Il triangolo dell'ottante si suddivide una volta con l'@alg:sph-area. Dimostra che il triangolo piano centrale è equilatero e calcola il suo lato.
:::
