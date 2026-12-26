---
title: Integrali trigonometrici
source: content/N5-complex-analysis/06-residues/03-res-trigonometric.md
source_hash: "c818646c"
translator: agent
reviewed_by: ""
---

Un integrale su un periodo completo di una funzione razionale di $\cos \theta$ e $\sin \theta$ è, sotto mentite spoglie, un integrale lungo la circonferenza unitaria. Sulla circonferenza $z = e^{i\theta}$,
$$ \cos \theta = \frac12 \Big( z + \frac1z \Big) , \qquad \sin \theta = \frac{1}{2i} \Big( z - \frac1z \Big) , \qquad d\theta = \frac{dz}{iz} . $$ {#eq:res-circle-substitution}

::: proposition prop:res-trigonometric (Integrali trigonometrici) {lean="none: rests on thm:res-residue-theorem"}
Sia $R(x, y)$ una funzione razionale di due variabili priva di poli sulla circonferenza $x^2 + y^2 = 1$. Sia
$$ F(z) = \frac1z R\Big( \frac12 \Big( z + \frac1z \Big), \frac{1}{2i} \Big( z - \frac1z \Big) \Big) . $$
Allora
$$ \int_0^{2\pi} R(\cos \theta, \sin \theta) \, d\theta = 2\pi \sum_{|a| < 1} \operatorname{Res}(F, a) , $$ {#eq:res-trigonometric}
dove la somma è estesa ai poli di $F$ nel disco unitario aperto.
:::

::: proof
Per l'@eq:res-circle-substitution e la definizione di integrale lungo una curva (@def:cint-contour-integral), il primo membro è $\oint_{C(0, 1)} \frac{1}{i} F(z) \, dz$. La funzione $F$ è razionale, quindi ha un numero finito di poli e nessuno di essi sta sulla circonferenza per l'ipotesi su $R$. Per l'@eq:res-inside l'integrale è $\frac{1}{i} \cdot 2\pi i$ volte la somma dei residui all'interno.
:::

::: example ex:res-two-plus-cos (L'integrale di $1/(2 + \cos \theta)$)
Qui $F(z) = \frac1z \cdot \frac{1}{2 + \frac12 (z + 1/z)} = \frac{2}{z^2 + 4z + 1}$. I poli sono le radici $a = -2 + \sqrt3 \approx -0.268$ e $b = -2 - \sqrt3 \approx -3.732$ e solo $a$ appartiene al disco unitario. Per l'@eq:res-simple-pole, $\operatorname{Res}(F, a) = \frac{2}{2a + 4} = \frac{2}{2\sqrt3} = \frac{1}{\sqrt3}$. Quindi
$$ \int_0^{2\pi} \frac{d\theta}{2 + \cos \theta} = \frac{2\pi}{\sqrt3} \approx 3.6276 . $$
:::

La @fig:res-trigonometric mostra i due poli e la circonferenza. Il prodotto delle radici di $z^2 + 4z + 1$ è $1$, quindi una radice sta dentro la circonferenza e l'altra fuori. Lo stesso vale per $\frac{1}{a + \cos \theta}$ con qualsiasi $a > 1$, come mostra l'@exr:res-trig-a.

::: figure fig:res-trigonometric {fig=n5-res-trigonometric width=0.9 panels=2}
(a) La circonferenza unitaria e i poli di $F(z) = \frac{2}{z^2 + 4z + 1}$: il polo $-2 + \sqrt3 \approx -0.268$ sta dentro e contribuisce con il suo residuo $\frac{1}{\sqrt3}$, mentre il polo $-2 - \sqrt3 \approx -3.732$ sta fuori. (b) La funzione integranda $\frac{1}{2 + \cos \theta}$ su $[0, 2\pi]$, compresa tra $\frac13$ e $1$. L'area sotto il grafico è $\frac{2\pi}{\sqrt3} \approx 3.628$.
:::

Un fattore $\cos n\theta$ nella funzione integranda darebbe un polo di ordine $n + 1$ in $0$ attraverso $\frac12 (z^n + z^{-n})$. È meglio scrivere $\cos n\theta = \operatorname{Re} e^{in\theta}$ e integrare $z^n$.

::: example ex:res-cos-two-theta (Un coefficiente di Fourier)
Calcoliamo $I = \int_0^{2\pi} \frac{\cos 2\theta}{5 - 4\cos \theta} \, d\theta$. L'integrale $J = \int_0^{2\pi} \frac{e^{2i\theta}}{5 - 4\cos \theta} \, d\theta$ soddisfa $I = \operatorname{Re} J$. Per $J$ la funzione è
$$ F(z) = \frac1z \cdot \frac{z^2}{5 - 2(z + 1/z)} = \frac{-z^2}{2z^2 - 5z + 2} = \frac{-z^2}{(2z - 1)(z - 2)} . $$
Il polo $\frac12$ sta dentro la circonferenza, con residuo $\frac{-1/4}{2 \, (\frac12 - 2)} = \frac{1}{12}$. Quindi $J = \frac{2\pi}{12} = \frac{\pi}{6}$. Questo numero è reale, dunque $I = \frac{\pi}{6}$ e $\int_0^{2\pi} \frac{\sin 2\theta}{5 - 4\cos \theta} \, d\theta = 0$.
:::

Il metodo richiede un periodo completo. Una funzione integranda simmetrica come $\frac{1}{2 + \cos \theta}$ dà su $[0, \pi]$ la metà dell'integrale su $[0, 2\pi]$, per la sostituzione $\theta \mapsto 2\pi - \theta$ su $[\pi, 2\pi]$.

::: check chk:res-trigonometric
1. Scrivi $\int_0^{2\pi} \frac{d\theta}{3 + \sin \theta}$ come integrale di una funzione razionale su $C(0, 1)$.
2. Calcolalo con la @prop:res-trigonometric.
3. Calcola $\int_0^{\pi} \frac{d\theta}{2 + \cos \theta}$.
:::
