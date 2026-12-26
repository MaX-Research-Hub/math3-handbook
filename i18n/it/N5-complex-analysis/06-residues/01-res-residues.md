---
title: Residui
source: content/N5-complex-analysis/06-residues/01-res-residues.md
source_hash: "dd854699"
translator: agent
reviewed_by: ""
---

Sia $f$ olomorfa in un disco privato del centro $0 < |z - a| < r$. Per il teorema di Laurent (@thm:laur-laurent) la funzione ha uno sviluppo
$$ f(z) = \sum_{n = -\infty}^{\infty} c_n (z - a)^n , \qquad 0 < |z - a| < r , $$ {#eq:res-laurent}
che converge uniformemente su ogni circonferenza $C(a, \rho)$ con $0 < \rho < r$. Integriamo termine a termine lungo una di queste circonferenze (@prop:cint-uniform-limit). Per la @prop:cint-circle-powers ogni termine con $n \ne -1$ dà $0$, e il termine con $n = -1$ dà $2\pi i \, c_{-1}$. Quindi l'integrale di $f$ lungo la circonferenza dipende da un solo coefficiente della serie.

## La definizione

::: definition def:res-residue (Residuo)
Sia $f$ olomorfa in $0 < |z - a| < r$, così che $a$ sia una singolarità isolata di $f$ oppure un punto in cui $f$ è olomorfa. Il **residuo** di $f$ in $a$ è il coefficiente $c_{-1}$ dell'@eq:res-laurent. Lo scriviamo $\operatorname{Res}(f, a)$. Per ogni $\rho$ con $0 < \rho < r$,
$$ \operatorname{Res}(f, a) = \frac{1}{2\pi i} \oint_{C(a, \rho)} f(z) \, dz . $$ {#eq:res-residue-integral}
:::

::: lean def:res-residue
:::

Il residuo dipende solo dai valori di $f$ vicino ad $a$, ed è lineare: $\operatorname{Res}(\alpha f + \beta g, a) = \alpha \operatorname{Res}(f, a) + \beta \operatorname{Res}(g, a)$. Se $f$ è olomorfa in $a$, oppure vi ha una singolarità eliminabile, tutti i coefficienti con $n < 0$ sono $0$ e il residuo è $0$. Il residuo di $\frac{1}{z - a}$ in $a$ è $1$, e il residuo di $\frac{1}{(z - a)^2}$ è $0$. Quindi un polo di ordine $2$ può avere residuo $0$.

::: example ex:res-essential (Un residuo in una singolarità essenziale)
La serie dell'esponenziale dà $e^{1/z} = \sum_{n \ge 0} \frac{1}{n!} z^{-n}$ per $z \ne 0$. Il coefficiente di $z^{-1}$ è $1$, quindi $\operatorname{Res}(e^{1/z}, 0) = 1$. Allo stesso modo $z^2 e^{1/z}$ ha $\frac{1}{3!}$ come coefficiente di $z^{-1}$, dato dal termine $z^2 \cdot \frac{1}{3!} z^{-3}$, e il suo residuo in $0$ è $\frac16$.
:::

In una singolarità essenziale la serie è l'unico metodo generale. In un polo esistono regole che non richiedono lo sviluppo completo.

## Poli semplici

::: proposition prop:res-simple-pole (Residui in poli semplici)
1. Se $f$ ha un polo di ordine $1$ in $a$, allora $\operatorname{Res}(f, a) = \lim_{z \to a} (z - a) f(z)$.
2. Siano $g$ e $h$ olomorfe vicino ad $a$, con $h(a) = 0$ e $h'(a) \ne 0$. Allora
$$ \operatorname{Res}\Big( \frac{g}{h}, a \Big) = \frac{g(a)}{h'(a)} . $$ {#eq:res-simple-pole}
:::

::: proof
Punto 1. La serie @eq:res-laurent è $f(z) = \frac{c_{-1}}{z - a} + \sum_{n \ge 0} c_n (z - a)^n$, quindi $(z - a) f(z) = c_{-1} + \sum_{n \ge 0} c_n (z - a)^{n+1}$. La serie di potenze a destra è continua in $a$, e il suo valore in quel punto è $c_{-1}$.

Punto 2. La serie di Taylor di $h$ in $a$ comincia con $h'(a)(z - a)$, quindi $h(z) = (z - a) h_1(z)$ con $h_1$ olomorfa vicino ad $a$ e $h_1(a) = h'(a) \ne 0$. Allora $(z - a) \frac{g(z)}{h(z)} = \frac{g(z)}{h_1(z)} \to \frac{g(a)}{h'(a)}$. Se $g(a) \ne 0$, il polo è semplice e si applica il punto 1. Se $g(a) = 0$, la singolarità è eliminabile ed entrambi i membri valgono $0$.
:::

::: lean prop:res-simple-pole
:::

::: example ex:res-quartic (I poli di $1/(1 + z^4)$)
Gli zeri di $1 + z^4$ sono i quattro numeri $a_k = e^{i\pi(2k+1)/4}$, $k = 0, 1, 2, 3$. La derivata $4z^3$ non è $0$ in questi punti, e l'@eq:res-simple-pole dà
$$ \operatorname{Res}\Big( \frac{1}{1 + z^4}, a_k \Big) = \frac{1}{4 a_k^3} = \frac{a_k}{4 a_k^4} = -\frac{a_k}{4} , $$
poiché $a_k^4 = -1$. In $a_0 = e^{i\pi/4} = \frac{1 + i}{\sqrt2}$ il residuo è $-\frac{1 + i}{4\sqrt2}$.
:::

::: example ex:res-cot (I residui di $\pi \cot \pi z$)
Siano $g(z) = \pi \cos \pi z$ e $h(z) = \sin \pi z$. Gli zeri di $h$ sono i numeri interi $n$ (@prop:cps-trig-zeros), e $h'(n) = \pi \cos \pi n = \pm \pi \ne 0$. Quindi $\pi \cot \pi z = g/h$ ha un polo semplice in ogni intero, con residuo $\frac{\pi \cos \pi n}{\pi \cos \pi n} = 1$. Allo stesso modo, $\frac{\pi}{\sin \pi z}$ ha residuo $\frac{\pi}{\pi \cos \pi n} = (-1)^n$ in $n$. La @sec:res-sums usa entrambe le funzioni.
:::

## Poli di ordine superiore

::: proposition prop:res-higher-pole (Residui in poli di ordine $m$) {lean="none: needs the iterated derivatives of a removable extension and the limit of these derivatives; the proof is long"}
Se $f$ ha un polo di ordine $m$ in $a$, allora
$$ \operatorname{Res}(f, a) = \frac{1}{(m - 1)!} \lim_{z \to a} \frac{d^{m-1}}{dz^{m-1}} \big( (z - a)^m f(z) \big) . $$ {#eq:res-higher-pole}
:::

::: proof
La serie @eq:res-laurent comincia con il termine $n = -m$. Quindi $g(z) = (z - a)^m f(z) = \sum_{n \ge -m} c_n (z - a)^{n+m}$ è una serie di potenze vicino ad $a$. Il coefficiente $c_{-1}$ è il suo coefficiente di $(z - a)^{m-1}$, che vale $g^{(m-1)}(a)/(m - 1)!$ per la formula dei coefficienti di Taylor del Capitolo 4. La derivata $g^{(m-1)}$ è continua in $a$, quindi il suo valore in quel punto è il limite.
:::

Per $f(z) = \frac{1}{(z^2 + 1)^2}$ il punto $i$ è un polo di ordine $2$. Qui $g(z) = (z - i)^2 f(z) = (z + i)^{-2}$ e $g'(z) = -2(z + i)^{-3}$. Quindi $\operatorname{Res}(f, i) = -2 (2i)^{-3} = \frac{-2}{-8i} = -\frac{i}{4}$.

La formula richiede $m - 1$ derivazioni, e uno sviluppo breve è spesso più rapido. Ci serve la serie di $\cot$ vicino a $0$. Con $\sin w = w (1 - \frac{w^2}{6} + \frac{w^4}{120} - \dots)$ e $\cos w = 1 - \frac{w^2}{2} + \frac{w^4}{24} - \dots$, la divisione tra serie dà
$$ \pi \cot \pi z = \frac{1}{z} - \frac{\pi^2}{3} z - \frac{\pi^4}{45} z^3 - \dots , \qquad 0 < |z| < 1 . $$ {#eq:res-cot-series}
Il Capitolo 5 scrive tutti i coefficienti con i numeri di Bernoulli (@prop:laur-bernoulli). Dall'@eq:res-cot-series, la funzione $\frac{\pi \cot \pi z}{z^2}$ ha un polo di ordine $3$ in $0$, e il suo residuo è il coefficiente di $z$ in $\pi \cot \pi z$, cioè $-\frac{\pi^2}{3}$. L'@eq:res-higher-pole richiederebbe due derivazioni di $\pi z \cot \pi z$.

## Il residuo all'infinito

Una funzione olomorfa in $|z| > R$ ha lì una serie di Laurent $f(z) = \sum_{n \in \mathbb{Z}} c_n z^n$, e il suo integrale lungo una circonferenza $C(0, \rho)$ con $\rho > R$ è $2\pi i \, c_{-1}$, come sopra. La circonferenza è percorsa in senso antiorario attorno a $0$, e quindi in senso orario attorno al punto $\infty$ del piano esteso. Questo spiega il segno nella definizione seguente.

::: definition def:res-residue-infinity (Residuo all'infinito)
Sia $f$ olomorfa su $|z| > R$. Il residuo di $f$ in $\infty$ è
$$ \operatorname{Res}(f, \infty) = -\frac{1}{2\pi i} \oint_{C(0, \rho)} f(z) \, dz = -c_{-1} , \qquad \rho > R . $$ {#eq:res-residue-infinity}
:::

::: lean def:res-residue-infinity
:::

La sostituzione $z = 1/w$ trasforma $C(0, \rho)$ in $C(0, 1/\rho)$ percorsa in senso orario, e $dz = -dw/w^2$. Dunque $\operatorname{Res}(f, \infty) = -\operatorname{Res}\big( f(1/w)/w^2, 0 \big)$. Per esempio, $\operatorname{Res}(\frac1z, \infty) = -1$, benché $\frac1z$ sia olomorfa in $\infty$ nel senso del Capitolo 5 (@def:laur-infinity). Una funzione razionale $P/Q$ con $\deg Q \ge \deg P + 2$ soddisfa $|f(z)| \le K/|z|^2$ per $|z|$ grande, quindi $c_{-1} = 0$ e il suo residuo in $\infty$ è $0$.

::: check chk:res-residues
1. Trova i residui di $\frac{z}{z^2 - 1}$ in $1$ e in $-1$.
2. Trova il residuo di $\frac{e^z}{z^2}$ in $0$.
3. Trova il residuo di $z^3 e^{1/z}$ in $0$ e il residuo di $\frac{z^2 + 1}{z^3}$ in $\infty$.
:::
