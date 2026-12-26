---
title: Funzioni razionali sulla retta
source: content/N5-complex-analysis/06-residues/04-res-rational.md
source_hash: "dc3073ca"
translator: agent
reviewed_by: ""
---

Un integrale su tutta la retta reale è il limite degli integrali su $[-R, R]$. Il segmento non è chiuso, quindi lo chiudiamo con la semicirconferenza superiore $C(0, R)$,
$$ S_R(t) = R e^{it} , \qquad 0 \le t \le \pi . $$
La curva chiusa $\Gamma_R = [-R, R] + S_R$ percorre una volta in senso antiorario il semidisco $\{|z| < R, \operatorname{Im} z > 0\}$, come nella @fig:res-opening. Il suo indice è $1$ rispetto a ogni punto del semidisco e $0$ rispetto a ogni punto esterno al semidisco chiuso. Se l'integrale su $S_R$ tende a $0$, i residui nel semipiano superiore danno l'integrale sulla retta.

## La stima sull'arco

::: proposition prop:res-arc-estimate (L'integrale su una grande semicirconferenza)
Sia $f$ continua su $S_R$ per ogni $R$ sufficientemente grande e sia $M(R) = \max_{S_R} |f|$. Se $R M(R) \to 0$ per $R \to \infty$, allora $\int_{S_R} f(z) \, dz \to 0$.
:::

::: proof
La lunghezza di $S_R$ è $\pi R$. Per la [[length-estimate|stima con la lunghezza]] (@thm:cint-estimate), $\big| \int_{S_R} f \, dz \big| \le \pi R M(R)$.
:::

::: lean prop:res-arc-estimate
:::

La @fig:res-half-circle confronta questa stima con il valore effettivo dell'integrale per $f(z) = \frac{1}{1 + z^4}$. Su $S_R$ con $R > 1$ si ha $|1 + z^4| \ge R^4 - 1$, quindi $M(R) \le \frac{1}{R^4 - 1}$, e la stima $\frac{\pi R}{R^4 - 1}$ decresce come $R^{-3}$.

::: figure fig:res-half-circle {fig=n5-res-half-circle width=0.6}
Per $f(z) = \frac{1}{1 + z^4}$, la stima $\frac{\pi R}{R^4 - 1}$ della @prop:res-arc-estimate (curva superiore) e il modulo di $\int_{S_R} f \, dz$ (curva inferiore), per $1.5 \le R \le 6$, su scala logaritmica. Per $R = 2$ la stima è $0.419$ e l'integrale ha modulo $0.081$. Entrambi decrescono come $R^{-3}$.
:::

## Funzioni razionali

::: proposition prop:res-rational (Integrali di funzioni razionali) {lean="none: rests on thm:res-residue-theorem"}
Siano $P$ e $Q$ polinomi con $\deg Q \ge \deg P + 2$, e sia $Q$ privo di zeri reali. Allora
$$ \int_{-\infty}^{\infty} \frac{P(x)}{Q(x)} \, dx = 2\pi i \sum_{\operatorname{Im} a > 0} \operatorname{Res}\Big( \frac{P}{Q}, a \Big) , $$ {#eq:res-rational}
dove la somma è estesa agli zeri di $Q$ nel semipiano superiore.
:::

::: proof
Per $|x|$ grande la funzione integranda è limitata da $K/x^2$, quindi l'[[improper-integral|integrale improprio]] converge assolutamente (@prop:improper-comparison), ed è il limite di $\int_{-R}^{R}$. Scegli $R$ maggiore dei moduli di tutti gli zeri di $Q$. Per l'@eq:res-inside,
$$ \int_{-R}^{R} \frac{P(x)}{Q(x)} \, dx + \int_{S_R} \frac{P(z)}{Q(z)} \, dz = 2\pi i \sum_{\operatorname{Im} a > 0} \operatorname{Res}\Big( \frac{P}{Q}, a \Big) . $$
Su $S_R$, $|P/Q| \le K/R^2$ per $R$ grande, quindi $R M(R) \to 0$, e il secondo integrale tende a $0$ per la @prop:res-arc-estimate. Fai tendere $R$ a $\infty$.
:::

::: example ex:res-quartic-integral (L'integrale di $1/(1 + x^4)$)
Gli zeri di $1 + z^4$ nel semipiano superiore sono $a_0 = e^{i\pi/4}$ e $a_1 = e^{3i\pi/4}$, con residui $-\frac{a_0}{4}$ e $-\frac{a_1}{4}$ (@ex:res-quartic). Qui $a_0 + a_1 = i\sqrt2$, e quindi
$$ \int_{-\infty}^{\infty} \frac{dx}{1 + x^4} = 2\pi i \Big( -\frac{i\sqrt2}{4} \Big) = \frac{\pi}{\sqrt2} \approx 2.2214 . $$
La funzione integranda è pari, quindi $\int_0^\infty \frac{dx}{1 + x^4} = \frac{\pi}{2\sqrt2}$. In N1 questo integrale richiede una decomposizione in fratti semplici con due fattori quadratici.
:::

::: example ex:res-two-quadratics (Due fattori quadratici)
Sia $f(z) = \frac{1}{(z^2 + 1)(z^2 + 4)}$. I poli nel semipiano superiore sono $i$ e $2i$, ed entrambi sono semplici. Per l'@eq:res-simple-pole,
$$ \operatorname{Res}(f, i) = \frac{1}{2i \cdot 3} = \frac{1}{6i} , \qquad \operatorname{Res}(f, 2i) = \frac{1}{(-3) \cdot 4i} = -\frac{1}{12i} . $$
La somma è $\frac{1}{12i}$, e l'@eq:res-rational dà $\int_{-\infty}^{\infty} \frac{dx}{(x^2 + 1)(x^2 + 4)} = \frac{2\pi i}{12i} = \frac{\pi}{6}$. Come verifica, $\frac{1}{(x^2 + 1)(x^2 + 4)} = \frac13 \big( \frac{1}{x^2 + 1} - \frac{1}{x^2 + 4} \big)$, e i due integrali valgono $\pi$ e $\frac{\pi}{2}$, quindi il risultato è $\frac13 \cdot \frac{\pi}{2} = \frac{\pi}{6}$.
:::

Il risultato è reale, come deve essere. I poli di una funzione razionale reale sono a coppie coniugate, e i residui in $a$ e $\bar a$ sono coniugati. Quindi il semipiano inferiore darebbe lo stesso valore, chiudendo la curva dal basso e percorrendola in senso orario.

## Valori principali

::: definition def:res-principal-value (Valore principale di Cauchy)
1. Sia $f$ continua su $\mathbb{R}$. Il suo valore principale su $\mathbb{R}$ è
$$ \operatorname{PV} \int_{-\infty}^{\infty} f(x) \, dx = \lim_{R \to \infty} \int_{-R}^{R} f(x) \, dx , $$
se il limite esiste.
2. Sia $f$ continua su $[a, b]$ tranne in un punto $c \in (a, b)$. Il suo valore principale su $[a, b]$ è
$$ \operatorname{PV} \int_a^b f(x) \, dx = \lim_{\varepsilon \to 0^+} \Big( \int_a^{c - \varepsilon} f(x) \, dx + \int_{c + \varepsilon}^{b} f(x) \, dx \Big) , $$
se il limite esiste.
:::

::: lean def:res-principal-value
:::

Entrambi sono un **valore principale di Cauchy**. Un integrale improprio nel senso (@def:improper-integral) lascia muovere i due estremi in modo indipendente. Se converge, il valore principale esiste e ha lo stesso valore. Il viceversa è falso. La funzione $\frac{x}{1 + x^2}$ è dispari, quindi $\int_{-R}^{R} = 0$ e il valore principale è $0$, ma $\int_0^R \frac{x \, dx}{1 + x^2} = \frac12 \ln(1 + R^2) \to \infty$. Allo stesso modo, $\operatorname{PV} \int_{-1}^{1} \frac{dx}{x} = 0$, mentre $\int_0^1 \frac{dx}{x}$ diverge.

Gli integrali lungo $\Gamma_R$ usano intervalli simmetrici $[-R, R]$, quindi calcolano valori principali. Quando la funzione integranda decade solo come $\frac1x$, la semicirconferenza non dà più $0$.

::: example ex:res-pv-arc (Un arco che non si annulla)
Sia $f(z) = \frac{z}{1 + z^2}$. Il suo residuo in $i$ è $\frac{i}{2i} = \frac12$, quindi $\int_{-R}^{R} f \, dx + \int_{S_R} f \, dz = \pi i$ per $R > 1$. Su $S_R$ scriviamo $f(z) = \frac1z - \frac{1}{z(1 + z^2)}$. Il primo termine dà $\int_0^\pi i \, dt = \pi i$, e il secondo termine dà al più $\frac{\pi R}{R(R^2 - 1)} \to 0$. Quindi $\operatorname{PV} \int_{-\infty}^{\infty} \frac{x \, dx}{1 + x^2} = \pi i - \pi i = 0$, come sopra.
:::

## Verifica di un valore

Un valore calcolato con i residui può essere verificato con una quadratura diretta, e un residuo può a sua volta essere calcolato numericamente. Per l'@eq:res-residue-integral, il residuo è un integrale su una piccola circonferenza, che il metodo dei trapezi dell'@alg:cint-trapezoid calcola con un errore che decresce geometricamente con il numero di punti. Il raggio $\rho$ deve essere minore della distanza dal polo alle altre singolarità.

::: algorithm alg:res-numeric (Integrali reali con residui e con quadratura)
1. dati $f$, i suoi poli $a_1, \dots, a_k$ nel semipiano superiore, un raggio $\rho$ e un numero $N$ di punti
2. per $j = 1, \dots, k$
3. | poni $r_j = \frac{1}{N} \sum_{m=0}^{N-1} f(a_j + w_m) \, w_m$ con $w_m = \rho e^{2\pi i m/N}$
4. poni $I_{\mathrm{res}} = 2\pi i \, (r_1 + \dots + r_k)$
5. dati $L$ e un numero $n$ di passi, poni $I_{\mathrm{quad}}$ uguale alla somma di Simpson per $\int_{-L}^{L} f$
6. restituisci $I_{\mathrm{res}}$ e $I_{\mathrm{quad}}$
:::

Il passo 3 è il residuo calcolato con il metodo dei trapezi.

```go file=examples/N5/residues/residues.go region=residue
var s complex128
for k := 0; k < n; k++ {
    w := cmplx.Rect(rho, 2*math.Pi*float64(k)/float64(n))
    s += f(a+w) * w
}
return s / complex(float64(n), 0)
```

Per $\frac{1}{1 + z^4}$ con $\rho = \frac12$ e $N = 32$, i due residui sono corretti con precisione superiore a $10^{-9}$, e $I_{\mathrm{res}}$ coincide con $\frac{\pi}{\sqrt2}$. La somma di Simpson su $[-100, 100]$ trascura le due code, che insieme valgono circa $\frac{2}{3L^3} \approx 6.7 \cdot 10^{-7}$. I test del pacchetto verificano entrambi i valori, e l'@exr:res-quadrature-compute chiede calcoli di questo tipo.

::: check chk:res-rational
1. Calcola $\int_{-\infty}^{\infty} \frac{dx}{x^2 + 4}$ con la @prop:res-rational.
2. Perché la @prop:res-rational non si applica a $\frac{x^2}{1 + x^2}$?
3. Calcola $\operatorname{PV} \int_{-2}^{1} \frac{dx}{x}$.
:::
