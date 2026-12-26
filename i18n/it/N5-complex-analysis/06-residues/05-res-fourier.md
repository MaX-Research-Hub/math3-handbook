---
title: Integrali di Fourier
source: content/N5-complex-analysis/06-residues/05-res-fourier.md
source_hash: "ed79a0e6"
translator: agent
reviewed_by: ""
---

Gli integrali della forma $\int_{-\infty}^{\infty} f(x) e^{iax} \, dx$ con $a$ reale sono integrali di Fourier. Le loro parti reale e immaginaria danno gli integrali con $\cos ax$ e $\sin ax$. Per $a > 0$ e $z = x + iy$ nel semipiano superiore, $|e^{iaz}| = e^{-ay} \le 1$, quindi il fattore aiuta sulla semicirconferenza $S_R$. Questa sezione mostra che un decadimento di $f$ come $\frac{1}{|z|}$ è allora sufficiente.

## Il lemma di Jordan

La dimostrazione si basa sulla disuguaglianza
$$ \sin \theta \ge \frac{2\theta}{\pi} , \qquad 0 \le \theta \le \frac{\pi}{2} . $$ {#eq:res-sine-chord}
Il seno è concavo su $[0, \frac{\pi}{2}]$, quindi il suo grafico sta sopra la corda da $(0, 0)$ a $(\frac{\pi}{2}, 1)$, come mostra la @fig:res-jordan.

::: figure fig:res-jordan {fig=n5-res-jordan width=0.55}
Il grafico di $\sin \theta$ su $[0, \pi]$ e la corda $\frac{2\theta}{\pi}$ su $[0, \frac{\pi}{2}]$, con la sua immagine speculare su $[\frac{\pi}{2}, \pi]$. Lo scarto è massimo in $\theta = \arccos \frac{2}{\pi} \approx 0.881$, dove vale circa $0.211$.
:::

::: theorem thm:res-jordan-lemma (Lemma di Jordan)
Sia $a > 0$ e sia $f$ continua su $S_R$ con $M(R) = \max_{S_R} |f|$. Allora
$$ \Big| \int_{S_R} f(z) e^{iaz} \, dz \Big| \le \frac{\pi}{a} M(R) . $$ {#eq:res-jordan}
In particolare, se $M(R) \to 0$ per $R \to \infty$, l'integrale tende a $0$.
:::

::: proof
Su $S_R$, $z = R e^{i\theta}$, $|e^{iaz}| = e^{-aR \sin \theta}$ e $|dz| = R \, d\theta$. La funzione integranda è simmetrica rispetto a $\theta = \frac{\pi}{2}$. Per il @lem:cint-modulus-integral e l'@eq:res-sine-chord,
$$ \Big| \int_{S_R} f(z) e^{iaz} \, dz \Big| \le M(R) \, 2 \int_0^{\pi/2} e^{-aR \sin \theta} R \, d\theta \le 2 M(R) \int_0^{\pi/2} e^{-2aR\theta/\pi} R \, d\theta = \frac{\pi}{a} M(R) \big( 1 - e^{-aR} \big) . $$
L'ultimo fattore è minore di $1$.
:::

::: lean thm:res-jordan-lemma
:::

Questo è il **lemma di Jordan**. La stima con la lunghezza dà $\pi R M(R)$, e il lemma di Jordan elimina il fattore $R$. Il motivo è che $e^{iaz}$ è piccolo sulla maggior parte dell'arco, e ha modulo vicino a $1$ solo nei suoi due estremi.

::: example ex:res-cauchy-fourier (L'integrale di $\cos ax/(1 + x^2)$)
Sia $a > 0$ e $f(z) = \frac{e^{iaz}}{1 + z^2}$. L'unico polo nel semipiano superiore è $i$, con residuo $\frac{e^{-a}}{2i}$. Su $S_R$ il fattore $\frac{1}{1 + z^2}$ è al più $\frac{1}{R^2 - 1}$, quindi l'integrale sull'arco tende a $0$. Dunque
$$ \int_{-\infty}^{\infty} \frac{e^{iax}}{1 + x^2} \, dx = 2\pi i \cdot \frac{e^{-a}}{2i} = \pi e^{-a} . $$
La parte reale dà $\int_{-\infty}^{\infty} \frac{\cos ax}{1 + x^2} \, dx = \pi e^{-a}$. La parte immaginaria è $0$, perché la parte con il seno è dispari. L'integrale è pari in $a$, quindi il suo valore è $\pi e^{-|a|}$ per ogni $a$ reale.
:::

Non integriamo direttamente $\frac{\cos az}{1 + z^2}$. Nel semipiano superiore $\cos az = \frac12 (e^{iaz} + e^{-iaz})$, e il secondo termine cresce come $e^{ay}$. In probabilità, il risultato dice che la densità di Cauchy $\frac{1}{\pi(1 + x^2)}$ ha funzione caratteristica $e^{-|a|}$.

## Curve con rientranza

La funzione integranda $\frac{\sin x}{x}$ è continua su $\mathbb{R}$ se gli si assegna il valore $1$ in $0$. La funzione $\frac{e^{iz}}{z}$, che serve per il lemma di Jordan, ha un polo in $0$ sulla retta. Si aggira il polo con una piccola semicirconferenza. Il **curva con rientranza** è la curva chiusa
$$ [-R, -\varepsilon] + (-T_\varepsilon) + [\varepsilon, R] + S_R , $$
dove $T_\varepsilon$ è la semicirconferenza superiore di $C(0, \varepsilon)$ da $\varepsilon$ a $-\varepsilon$, così che $-T_\varepsilon$ va in senso orario da $-\varepsilon$ a $\varepsilon$. La @fig:res-indented lo mostra. Il polo sta fuori dalla regione delimitata dalla curva.

::: figure fig:res-indented {fig=n5-res-indented width=0.6}
La curva con rientranza per $\frac{e^{iz}}{z}$ con $\varepsilon = 0.3$ e $R = 2$: il segmento $[-R, -\varepsilon]$, la piccola semicirconferenza sopra $0$ percorsa in senso orario, il segmento $[\varepsilon, R]$ e la grande semicirconferenza $S_R$. Il polo $0$ sta fuori dalla curva chiusa, che delimita mezza corona circolare.
:::

::: lemma lem:res-small-arc (Una semicirconferenza attorno a un polo semplice)
Sia $c$ un polo semplice di $f$ con residuo $b$, e sia $T_\varepsilon(t) = c + \varepsilon e^{it}$, $0 \le t \le \pi$. Allora $\int_{T_\varepsilon} f(z) \, dz \to \pi i b$ per $\varepsilon \to 0$.
:::

::: proof
Vicino a $c$, $f(z) = \frac{b}{z - c} + g(z)$ con $g$ olomorfa, quindi $|g| \le K$ su un piccolo disco attorno a $c$. Il primo termine dà $\int_0^\pi \frac{b}{\varepsilon e^{it}} \, i \varepsilon e^{it} \, dt = \pi i b$. Il secondo dà al più $\pi \varepsilon K$, per la stima con la lunghezza.
:::

::: lean lem:res-small-arc
:::

Una semicirconferenza raccoglie metà del residuo. L'@exr:res-small-arc tratta archi di altri angoli.

::: proposition prop:res-dirichlet-integral (L'integrale di Dirichlet) {lean="none: the Dirichlet integral is not in Mathlib; the proof with an indented contour is long"}
$$ \int_0^\infty \frac{\sin x}{x} \, dx = \lim_{R \to \infty} \int_0^R \frac{\sin x}{x} \, dx = \frac{\pi}{2} . $$
:::

::: proof
La funzione $\frac{e^{iz}}{z}$ è olomorfa su $U = \mathbb{C} \setminus \{0\}$. La curva con rientranza sta nel semipiano superiore chiuso ed evita $0$, quindi la semiretta da $0$ lungo l'asse immaginario negativo non lo incontra. Dunque $0$ appartiene alla componente non limitata del complementare, e l'indice attorno a $0$ è $0$ (@thm:cint-index-integer). Per il @thm:cint-general,
$$ \int_{-R}^{-\varepsilon} \frac{e^{ix}}{x} \, dx - \int_{T_\varepsilon} \frac{e^{iz}}{z} \, dz + \int_\varepsilon^R \frac{e^{ix}}{x} \, dx + \int_{S_R} \frac{e^{iz}}{z} \, dz = 0 . $$
La sostituzione $x \mapsto -x$ trasforma il primo integrale in $-\int_\varepsilon^R \frac{e^{-ix}}{x} \, dx$. Quindi il primo e il terzo integrale insieme danno $\int_\varepsilon^R \frac{e^{ix} - e^{-ix}}{x} \, dx = 2i \int_\varepsilon^R \frac{\sin x}{x} \, dx$. Per il @lem:res-small-arc il secondo termine tende a $-\pi i$ per $\varepsilon \to 0$. Per il lemma di Jordan con $M(R) = \frac1R$, il quarto termine tende a $0$ per $R \to \infty$. Dunque $2i \int_0^\infty \frac{\sin x}{x} \, dx - \pi i = 0$.
:::

L'integrale converge, ma non assolutamente, poiché $\int_0^\infty \frac{|\sin x|}{x} \, dx$ diverge. Qui il teorema dei residui dà sia la convergenza sia il valore.

## Un rettangolo e la gaussiana

Il teorema di Cauchy di per sé sposta una retta di integrazione. La gaussiana $e^{-x^2}$ ha integrale $\sqrt\pi$ su $\mathbb{R}$ per N1 (@thm:gaussian-integral), e un rettangolo sposta questo integrale su una retta parallela.

::: proposition prop:res-gaussian-fourier (La trasformata di Fourier della gaussiana)
Per ogni $\xi$ reale,
$$ \int_{-\infty}^{\infty} e^{-x^2} e^{-i\xi x} \, dx = \sqrt\pi \, e^{-\xi^2/4} . $$ {#eq:res-gaussian-fourier}
:::

::: proof
Sia $b = \frac{\xi}{2}$ e integriamo la funzione intera $e^{-z^2}$ lungo il rettangolo con vertici $-R$, $R$, $R + ib$ e $-R + ib$ della @fig:res-rectangle. Per il teorema di Cauchy (@thm:cint-cauchy-disc) l'integrale è $0$. Sul lato all'altezza $b$, $z = x + ib$ e
$$ e^{-z^2} = e^{-x^2 + b^2 - 2ibx} = e^{b^2} e^{-x^2} e^{-i\xi x} . $$
Sui lati verticali $z = \pm R + it$ con $t$ compreso tra $0$ e $b$, e $|e^{-z^2}| = e^{-R^2 + t^2} \le e^{-R^2 + b^2}$. I lati hanno lunghezza $|b|$, quindi i loro integrali tendono a $0$. Il lato superiore è percorso da destra a sinistra, e dunque
$$ \int_{-R}^{R} e^{-x^2} \, dx - e^{b^2} \int_{-R}^{R} e^{-x^2} e^{-i\xi x} \, dx \to 0 . $$
Il primo integrale tende a $\sqrt\pi$, e $e^{-b^2} = e^{-\xi^2/4}$.
:::

::: lean prop:res-gaussian-fourier
:::

::: figure fig:res-rectangle {fig=n5-res-rectangle width=0.6}
Il rettangolo con vertici $\pm R$ e $\pm R + ib$, qui con $R = 3$ e $b = 0.8$, percorso in senso antiorario. Sui lati verticali $|e^{-z^2}| \le e^{-R^2 + b^2} \approx 2.3 \cdot 10^{-4}$. L'integrale lungo il lato superiore è $e^{b^2} \approx 1.896$ volte l'integrale di Fourier della gaussiana in $\xi = 2b = 1.6$.
:::

Quindi la trasformata di Fourier manda la gaussiana in una gaussiana, un fatto che N8 usa all'inizio. La parte reale dell'@eq:res-gaussian-fourier è $\int_{-\infty}^{\infty} e^{-x^2} \cos \xi x \, dx = \sqrt\pi \, e^{-\xi^2/4}$.

::: check chk:res-fourier
1. Maggiora $\big| \int_{S_R} \frac{e^{2iz}}{z + i} \, dz \big|$ per $R > 1$ con il lemma di Jordan.
2. Perché la dimostrazione della @prop:res-dirichlet-integral usa $\frac{e^{iz}}{z}$ e non $\frac{\sin z}{z}$?
3. Calcola $\int_{-\infty}^{\infty} e^{-x^2} \cos 2x \, dx$.
:::
