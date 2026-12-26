---
title: Il nucleo di Poisson
source: content/N5-complex-analysis/08-harmonic/03-harm-poisson.md
source_hash: "62ab3468"
translator: agent
reviewed_by: ""
---

La proprietà del valor medio dà il valore di una funzione armonica nel centro di un disco a partire dai suoi valori sul bordo. Una media ponderata dà il valore in ogni punto del disco. Lavoriamo sul disco unitario $\mathbb{D} = D(0, 1)$; un cambio di variabile $z \mapsto a + Rz$ porta i risultati a un disco qualsiasi $D(a, R)$.

## Il nucleo e la sua serie

Sia $u$ armonica su un aperto che contiene $\bar{\mathbb{D}}$, e sia $c_n = \frac{1}{2\pi} \int_0^{2\pi} u(e^{it}) e^{-int} \, dt$ per $n \in \mathbb{Z}$. La dimostrazione del @thm:harm-poisson-formula qui sotto mostra che
$$ u(re^{i\theta}) = \sum_{n \in \mathbb{Z}} c_n r^{|n|} e^{in\theta} \qquad (0 \le r < 1) . $$ {#eq:harm-series}
Sostituisci a $c_n$ il suo integrale e somma sotto il segno di integrale. Il peso che moltiplica $u(e^{it})$ è una funzione di $r$ e $\theta - t$.

::: definition def:harm-poisson-kernel (Nucleo di Poisson)
Per $0 \le r < 1$ e $t \in \mathbb{R}$ il **nucleo di Poisson** è
$$ P_r(t) = \sum_{n \in \mathbb{Z}} r^{|n|} e^{int} = \frac{1 - r^2}{1 - 2r\cos t + r^2} . $$ {#eq:harm-kernel}
:::

::: lean def:harm-poisson-kernel
:::

La serie converge assolutamente, poiché $|r^{|n|} e^{int}| = r^{|n|}$. Con $w = re^{it}$ vale $1 + 2 \operatorname{Re} \sum_{n \ge 1} w^n = \operatorname{Re} \frac{1 + w}{1 - w}$. Moltiplica il numeratore e il denominatore per $1 - \bar w$:
$$ \frac{1 + w}{1 - w} = \frac{1 - |w|^2 + w - \bar w}{|1 - w|^2} , \qquad \operatorname{Re} \frac{1 + w}{1 - w} = \frac{1 - r^2}{1 - 2r \cos t + r^2} . $$
Quindi le due forme nell'@eq:harm-kernel coincidono. Per $z = re^{i\theta}$ e $\zeta = e^{it}$ il nucleo si scrive
$$ P_r(\theta - t) = \operatorname{Re} \frac{\zeta + z}{\zeta - z} = \frac{1 - |z|^2}{|\zeta - z|^2} . $$ {#eq:harm-kernel-complex}

::: proposition prop:harm-kernel-properties (Proprietà del nucleo)
Sia $0 \le r < 1$.

1. $P_r(t) > 0$, $P_r(-t) = P_r(t)$, e $\frac{1 - r}{1 + r} \le P_r(t) \le \frac{1 + r}{1 - r}$, e i due estremi sono raggiunti in $t = \pi$ e $t = 0$.
2. $\frac{1}{2\pi} \int_{-\pi}^{\pi} P_r(t) \, dt = 1$.
3. Per ogni $\delta \in (0, \pi)$, $\max_{\delta \le |t| \le \pi} P_r(t) \to 0$ per $r \to 1$.
:::

::: proof
1. Il numeratore è positivo e il denominatore è $|1 - re^{it}|^2 > 0$. Il denominatore è compreso tra $(1 - r)^2$ e $(1 + r)^2$, e $1 - r^2 = (1 - r)(1 + r)$.

2. La serie converge uniformemente in $t$, quindi possiamo integrare termine a termine. Solo il termine $n = 0$ ha integrale non nullo.

3. Per $\delta \le |t| \le \pi$ si ha $1 - 2r\cos t + r^2 = (1 - r)^2 + 2r(1 - \cos t) \ge 2r(1 - \cos \delta)$. Quindi $P_r(t) \le (1 - r^2)/(2r(1 - \cos \delta))$, e questa tende a $0$.
:::

::: lean prop:harm-kernel-properties
:::

La @fig:harm-poisson-kernel mostra il nucleo. Per $r \to 1$ mantiene la media $1$ e concentra la propria massa vicino a $t = 0$. Gli integrali con il peso $P_r$ danno allora, al limite, il valore in $t = 0$: è il contenuto della sezione seguente.

::: figure fig:harm-poisson-kernel {fig=n5-harm-poisson-kernel width=0.6}
Il nucleo di Poisson $P_r(t)$ per $-\pi \le t \le \pi$ e $r = 0.5$, $0.8$ e $0.95$. I massimi in $t = 0$ sono $3$, $9$ e $39$. Ogni curva ha media $1$, e allontanandosi da $t = 0$ le curve tendono a $0$ al crescere di $r$.
:::

## La formula di Poisson

::: theorem thm:harm-poisson-formula (Formula di Poisson)
Sia $u$ armonica su un aperto che contiene $\bar{\mathbb{D}}$. Allora per $0 \le r < 1$ e $\theta \in \mathbb{R}$,
$$ u(re^{i\theta}) = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) \, u(e^{it}) \, dt . $$ {#eq:harm-poisson}
:::

::: proof
L'aperto contiene un disco $D(0, R)$ con $R > 1$, poiché il disco chiuso è compatto. Su di esso $u = \operatorname{Re} f$ con $f$ olomorfa (@thm:harm-conjugate-exists), e $f(z) = \sum_{n \ge 0} a_n z^n$ per $|z| < R$. Per l'@eq:cif-coefficients sulla circonferenza unitaria, $a_n = \frac{1}{2\pi} \int_0^{2\pi} f(e^{it}) e^{-int} \, dt$. Per $n \ge 1$, il teorema di Cauchy per il disco (@thm:cint-cauchy-disc) dà
$$ \frac{1}{2\pi} \int_0^{2\pi} f(e^{it}) e^{int} \, dt = \frac{1}{2\pi i} \oint_{|\zeta| = 1} f(\zeta) \zeta^{n - 1} \, d\zeta = 0 . $$
Ora $u = (f + \bar f)/2$. Quindi $c_n = a_n/2$ per $n \ge 1$, $c_0 = \operatorname{Re} a_0$ e $c_{-n} = \bar c_n$. Allora
$$ u(re^{i\theta}) = \operatorname{Re} \sum_{n \ge 0} a_n r^n e^{in\theta} = \sum_{n \in \mathbb{Z}} c_n r^{|n|} e^{in\theta} , $$
che è l'@eq:harm-series. Sostituisci a $c_n$ il suo integrale:
$$ u(re^{i\theta}) = \sum_{n \in \mathbb{Z}} \frac{1}{2\pi} \int_0^{2\pi} r^{|n|} e^{in(\theta - t)} u(e^{it}) \, dt = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) \, u(e^{it}) \, dt . $$
La serie per $P_r(\theta - t)$ converge uniformemente in $t$, e $u$ è limitata sulla circonferenza, quindi la somma e l'integrale possono essere scambiati.
:::

::: lean thm:harm-poisson-formula
:::

Per $r = 0$ il nucleo vale $1$, e la formula è la proprietà del valor medio. Per $r > 0$ la formula dà più peso ai valori vicini a $e^{i\theta}$ e meno peso ai valori lontani.

Il secondo membro dell'@eq:harm-poisson ha senso per qualsiasi funzione continua sulla circonferenza. Scriviamo una funzione continua sulla circonferenza unitaria come una funzione continua $g$ su $\mathbb{R}$ di periodo $2\pi$, in modo che $g(t)$ sia il valore in $e^{it}$.

::: definition def:harm-poisson-integral (Integrale di Poisson)
Sia $g$ continua su $\mathbb{R}$ di periodo $2\pi$. Il suo **integrale di Poisson** è la funzione su $\mathbb{D}$
$$ P[g](re^{i\theta}) = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) \, g(t) \, dt . $$
:::

::: lean def:harm-poisson-integral
:::

Quindi il @thm:harm-poisson-formula dice che $u = P[g]$ con $g(t) = u(e^{it})$. Per l'@eq:harm-kernel-complex l'integrale di Poisson è una parte reale:
$$ P[g](z) = \operatorname{Re} H[g](z) , \qquad H[g](z) = \frac{1}{2\pi} \int_0^{2\pi} \frac{e^{it} + z}{e^{it} - z} \, g(t) \, dt . $$ {#eq:harm-herglotz}
La funzione integranda è continua in $(t, z)$ e olomorfa in $z \in \mathbb{D}$. Per la @prop:cif-integral-holomorphic, $H[g]$ è olomorfa su $\mathbb{D}$, e quindi $P[g]$ è armonica su $\mathbb{D}$ per il @thm:harm-real-part.

Lo scambio tra somma e integrale nella dimostrazione funziona per ogni $g$ continua. Con $c_n = \frac{1}{2\pi} \int_0^{2\pi} g(t) e^{-int} \, dt$ dà
$$ P[g](re^{i\theta}) = \sum_{n \in \mathbb{Z}} c_n r^{|n|} e^{in\theta} . $$ {#eq:harm-poisson-series}

::: example ex:harm-poisson-cos (Due integrali di Poisson)
1. Sia $g(t) = \cos t = \frac{1}{2}(e^{it} + e^{-it})$. Nell'@eq:harm-poisson-series sopravvivono solo i termini $n = \pm 1$, e $P[g](re^{i\theta}) = r\cos\theta = x$.
2. Sia $g(t) = \cos^2 t = \frac{1}{2} + \frac{1}{4}(e^{2it} + e^{-2it})$. Allora $P[g](re^{i\theta}) = \frac{1}{2} + \frac{1}{2} r^2 \cos 2\theta = \frac{1}{2} + \frac{1}{2}(x^2 - y^2)$.
:::

::: check chk:harm-poisson
1. Calcola $P_{0.5}(0)$, $P_{0.5}(\pi/2)$ e $P_{0.5}(\pi)$.
2. Usa l'@eq:harm-poisson con $u = 1$ per verificare di nuovo il punto 2 della @prop:harm-kernel-properties.
3. Sia $u$ armonica in un intorno di $\bar{\mathbb{D}}$ con $0 \le u \le 1$ sulla circonferenza. Dimostra che $0 \le u \le 1$ su $\mathbb{D}$ in due modi: mediante il principio di massimo e mediante la formula di Poisson.
:::
