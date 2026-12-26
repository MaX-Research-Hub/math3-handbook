---
title: Tagli e rami
source: content/N5-complex-analysis/06-residues/06-res-branch.md
source_hash: "42fd60bd"
translator: agent
reviewed_by: ""
---

Integrali come $\int_0^\infty \frac{x^{a-1}}{1 + x} \, dx$ con $a$ non intero portano alla potenza $z^{a-1}$, che è olomorfa solo su un piano tagliato. L'integrale sta proprio sul taglio, e i valori della potenza sui suoi due bordi differiscono di un fattore costante.

## Potenze sul piano tagliato

Sia $\log$ il ramo del logaritmo su $\mathbb{C} \setminus [0, \infty)$ con $0 < \arg z < 2\pi$ (@def:cps-branch-log), così che $\log z = \ln |z| + i \arg z$. Sia $z^{a-1} = e^{(a-1) \log z}$ sullo stesso insieme (@def:cps-power). Per $x > 0$ i limiti dai due lati del taglio sono
$$ \lim_{y \to 0^+} (x + iy)^{a-1} = x^{a-1} , \qquad \lim_{y \to 0^-} (x + iy)^{a-1} = x^{a-1} e^{2\pi i (a - 1)} = x^{a-1} e^{2\pi i a} , $$ {#eq:res-two-edges}
dato che $\arg z \to 0$ dall'alto e $\arg z \to 2\pi$ dal basso.

La **curva a buco di serratura** percorre il bordo superiore del taglio da $\varepsilon$ a $R$, poi $C(0, R)$ una volta in senso antiorario, ritorna lungo il bordo inferiore da $R$ a $\varepsilon$e infine percorre $C(0, \varepsilon)$ una volta in senso orario. La @fig:res-keyhole lo mostra con una piccola fessura di ampiezza $2\delta$ tra i bordi. Per $\delta > 0$ è una curva chiusa nel piano tagliato. La potenza è continua fino a ciascun bordo dal proprio lato, quindi per $\delta \to 0$ gli integrali lungo i due bordi tendono a integrali su $[\varepsilon, R]$ con i due limiti dell'@eq:res-two-edges. La curva ha indice $1$ rispetto a ogni punto con $\varepsilon < |z| < R$ fuori dal taglio.

::: figure fig:res-keyhole {fig=n5-res-keyhole width=0.5}
La curva a buco di serratura con $\varepsilon = 0.35$, $R = 2$ e una fessura di ampiezza $2\delta = 0.16$ attorno alla semiretta $[0, \infty)$, e il polo $-1$ di $\frac{z^{a-1}}{1 + z}$. Sul bordo superiore $z^{a-1}$ è vicino a $x^{a-1}$, mentre sul bordo inferiore è vicino a $x^{a-1} e^{2\pi i a}$.
:::

::: proposition prop:res-keyhole (Un integrale beta) {lean="none: needs a change of variables in an improper integral from the beta function of Mathlib; the proof is long"}
Per $0 < a < 1$,
$$ \int_0^\infty \frac{x^{a-1}}{1 + x} \, dx = \frac{\pi}{\sin \pi a} . $$ {#eq:res-keyhole}
:::

::: proof
L'integrale converge, poiché la funzione integranda si comporta come $x^{a-1}$ in $0$ e come $x^{a-2}$ in $\infty$. Sia $f(z) = \frac{z^{a-1}}{1 + z}$ e $0 < \varepsilon < 1 < R$. L'unico polo è $-1 = e^{i\pi}$, con residuo $e^{i\pi(a-1)} = -e^{i\pi a}$ per la @prop:res-simple-pole. Il teorema dei residui e il limite $\delta \to 0$ danno
$$ \big( 1 - e^{2\pi i a} \big) \int_\varepsilon^R \frac{x^{a-1}}{1 + x} \, dx + \oint_{C(0, R)} f \, dz - \oint_{C(0, \varepsilon)} f \, dz = -2\pi i \, e^{i\pi a} . $$
Su $C(0, R)$, $|f| \le \frac{R^{a-1}}{R - 1}$, quindi l'integrale è al più $\frac{2\pi R^a}{R - 1} \to 0$, poiché $a < 1$. Su $C(0, \varepsilon)$, $|f| \le \frac{\varepsilon^{a-1}}{1 - \varepsilon}$, quindi l'integrale è al più $\frac{2\pi \varepsilon^a}{1 - \varepsilon} \to 0$, poiché $a > 0$. Dunque
$$ \int_0^\infty \frac{x^{a-1}}{1 + x} \, dx = \frac{-2\pi i \, e^{i\pi a}}{1 - e^{2\pi i a}} = \frac{-2\pi i}{e^{-i\pi a} - e^{i\pi a}} = \frac{-2\pi i}{-2i \sin \pi a} = \frac{\pi}{\sin \pi a} . $$
:::

Per $a = \frac12$ il valore è $\pi$, il che si conferma con la sostituzione $x = t^2$: $\int_0^\infty \frac{2 \, dt}{1 + t^2} = \pi$. Lo stesso integrale è $\Gamma(a) \Gamma(1 - a)$ per la [[gamma-function|funzione gamma]] (@def:gamma-function), il che dà la formula di riflessione $\Gamma(a) \Gamma(1 - a) = \frac{\pi}{\sin \pi a}$ del Capitolo 12. L'@exr:res-gamma-reflection lo dimostra.

Lo stesso metodo funziona per $\int_0^\infty x^{a-1} R(x) \, dx$ con una funzione razionale $R$ che non ha poli su $[0, \infty)$, quando l'integrale converge. La risposta è $\frac{2\pi i}{1 - e^{2\pi i a}}$ volte la somma dei residui di $z^{a-1} R(z)$ (@exr:res-prove-keyhole).

## Logaritmi

Un logaritmo nella funzione integranda produce un salto diverso, e spesso con questo salto compare un secondo integrale incognito. Una sola curva allora dà due integrali.

::: example ex:res-log-integral (L'integrale di $\ln x/(1 + x^2)$)
Calcoliamo $I = \int_0^\infty \frac{\ln x}{1 + x^2} \, dx$. Sia $\log$ il ramo su $\mathbb{C}$ meno il semiasse immaginario negativo, con $-\frac{\pi}{2} < \arg z < \frac{3\pi}{2}$. Per $x > 0$ dà $\log x = \ln x$ e $\log(-x) = \ln x + i\pi$. Integra $f(z) = \frac{\log z}{1 + z^2}$ lungo la curva con rientranza della @fig:res-indented. L'unico polo all'interno è $i$, con residuo $\frac{\log i}{2i} = \frac{i\pi/2}{2i} = \frac{\pi}{4}$. I due segmenti insieme danno
$$ \int_\varepsilon^R \frac{\ln x}{1 + x^2} \, dx + \int_\varepsilon^R \frac{\ln x + i\pi}{1 + x^2} \, dx = \int_\varepsilon^R \frac{2\ln x + i\pi}{1 + x^2} \, dx . $$
Su $S_R$, $|f| \le \frac{\ln R + 3\pi/2}{R^2 - 1}$, e l'arco di lunghezza $\pi R$ dà un termine che tende a $0$. Sulla piccola semicirconferenza, $|f| \le \frac{|\ln \varepsilon| + 3\pi/2}{1 - \varepsilon^2}$, e la lunghezza $\pi \varepsilon$ fa tendere a $0$ anche questo termine. Quindi
$$ \int_0^\infty \frac{2 \ln x + i\pi}{1 + x^2} \, dx = 2\pi i \cdot \frac{\pi}{4} = \frac{i\pi^2}{2} . $$
Le parti reali danno $2I = 0$. Le parti immaginarie danno $\pi \int_0^\infty \frac{dx}{1 + x^2} = \frac{\pi^2}{2}$, il valore noto $\frac{\pi}{2}$ del secondo integrale.
:::

Il valore $I = 0$ segue anche dalla sostituzione $x \mapsto \frac1x$, che trasforma $I$ in $-I$. Il metodo della curva si estende a casi senza questa simmetria, come $\int_0^\infty \frac{\ln x}{(x + 1)(x + 2)} \, dx$ nell'@exr:res-mitrinovic.

::: check chk:res-branch
1. Con il ramo dell'@eq:res-two-edges, calcola $i^{1/2}$ e il limite di $z^{1/2}$ in $4$ dal lato inferiore del taglio.
2. Perché la @prop:res-keyhole richiede $0 < a < 1$?
3. Determina il valore dell'@eq:res-keyhole per $a = \frac13$.
:::
