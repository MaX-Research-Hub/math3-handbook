---
title: Soluzioni
source: content/N5-complex-analysis/03-cauchy-theorem/solutions.md
source_hash: "beb55b7b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cint-curves
1. Il segmento è $z(t) = 1 + t(i - 1)$ per $0 \le t \le 1$, con $z'(t) = i - 1$. La circonferenza è $z(t) = -1 + 2e^{it}$ per $0 \le t \le 2\pi$, con $z'(t) = 2i e^{it}$.
2. Di $-C(0, 1)$, con la sostituzione $t \mapsto 2\pi - t$.
3. I lati hanno lunghezze $3$, $4$ e $5$, quindi la lunghezza è $12$.
:::

::: answer chk:cint-contour-integral
1. Con $z = t(1 + i)$ e $dz = (1 + i) \, dt$, l'integrale è $(1 + i)^3 \int_0^1 t^2 \, dt = \frac{(1 + i)^3}{3} = \frac{-2 + 2i}{3}$.
2. Sul segmento $z^2 = 2i t^2$ ha parte reale $0$, quindi $|e^{z^2}| = 1$. La lunghezza è $\sqrt2$ e la maggiorazione è $\sqrt2$.
3. Il primo integrale è $0$ e il secondo è $3 \cdot 2\pi i = 6\pi i$, per la @prop:cint-circle-powers.
:::

::: answer chk:cint-primitives
1. Una primitiva è $z^3 - z^2$. Il suo valore in $2i$ è $-8i + 4$, e in $1$ è $0$. Quindi l'integrale vale $4 - 8i$.
2. Sì, $-1/z$ è una primitiva di $1/z^2$. La funzione $1/z$ non ne ha nessuna, per l'@ex:cint-no-log.
3. Nella definizione di $F$. Ogni punto $z$ deve essere unito al punto fisso mediante un poligono in $U$, e una regione ha questa proprietà perché è connessa.
:::

::: answer chk:cint-goursat
1. Il punto $z_0$ appartiene a ogni $T_n$, così come $z \in \partial T_n$. Due punti di un insieme distano al più quanto il suo diametro.
2. L'integrale è $0$ in entrambi i modi. Una primitiva è $z^3/3$ e una curva chiusa inizia e finisce nello stesso punto.
3. Il punto $z_0$ comune a tutti i $T_n$ appartiene a $T$ e $f$ deve essere derivabile lì.
:::

::: answer chk:cint-disc
1. Sì, per ogni punto reale $c \in (-2, 1)$, e per nessun altro punto. Un segmento che parte da un punto $c$ di questo tipo incontra l'asse reale solo in $c$, oppure sta sull'asse a sinistra di $1$.
2. Entrambi gli integrali valgono $0$. La prima funzione integranda è intera. La seconda è olomorfa sul disco $D(3, 2)$, poiché $|3 \mp i| = \sqrt{10} > 2$.
3. Qui $\partial f/\partial \bar z = 2 z \bar z = 2|z|^2$, quindi l'integrale vale $2i \int_0^{2\pi} \int_0^1 2r^2 \, r \, dr \, d\theta = 2i \cdot 2\pi \cdot \frac12 = 2\pi i$.
:::

::: answer chk:cint-index
1. La curva compie tre giri attorno a $0$ in senso orario, quindi $n(\gamma, 0) = -3$.
2. Per l'@ex:cint-index-circle, il primo integrale è $2\pi i$, poiché $\frac12$ è interno alla circonferenza. Il secondo è $0$, poiché $2$ appartiene alla componente non limitata.
3. Ogni angolo è $\operatorname{Arg}(i) = \frac{\pi}{2}$. La somma è $2\pi$ e l'indice è $1$.
:::

::: answer chk:cint-homotopy
1. L'applicazione $H(s, t) = e^{2\pi i s} + 3t$ è un'omotopia in $\mathbb{C}$. Nessuna omotopia evita lo $0$: in $\mathbb{C} \setminus \{0\}$ gli integrali di $1/z$ coinciderebbero, ma sono $2\pi i$ e $0$.
2. Sì. L'applicazione $(r, \theta) \mapsto r e^{i\theta}$ manda il rettangolo convesso $(1, 2) \times (-\pi, \pi)$ sulla corona circolare tagliata, con inversa continua $z \mapsto (|z|, \operatorname{Arg} z)$.
3. No. L'integrale di $1/z$ lungo $C(0, 1)$ è $2\pi i \ne 0$, quindi il @thm:cint-simply-connected non vale lì.
:::

::: answer chk:cint-general
1. L'indice è $2$ per $|a| < 1$, $1$ per $1 < |a| < 2$ e $0$ per $|a| > 2$.
2. Per $0 < \rho_1 < \rho_2 < 1$ il ciclo $C(0, \rho_2) - C(0, \rho_1)$ ha indice $1 - 1 = 0$ in $0$, e $0$ in ogni $a$ con $|a| \ge 1$. Quindi il @thm:cint-general dà integrali uguali.
3. Poiché $\frac{z}{z^2 - 1} = \frac12 \big( \frac{1}{z - 1} + \frac{1}{z + 1} \big)$, ogni circonferenza piccola dà $\pi i$, e l'integrale è $2\pi i$.
:::

## Esercizi

::: solution exr:cint-compute-integrals
1. Una primitiva di $z^2 + 1$ è $\frac{z^3}{3} + z$. Poiché $(2 + i)^3 = 2 + 11i$, il primo integrale è $\frac{2 + 11i}{3} + 2 + i = \frac{8 + 14i}{3}$. Per il secondo, $z = 1 + t(i - 1)$, $\bar z = 1 - t(1 + i)$ e $dz = (i - 1) \, dt$. Quindi l'integrale è $(i - 1) \int_0^1 (1 - t(1 + i)) \, dt = (i - 1) \frac{1 - i}{2} = i$.
2. Il polinomio ammette una primitiva, quindi il primo integrale è $0$. Il secondo è $2\pi i$ per la @prop:cint-circle-powers.
3. Sul lato destro,
$$ \int_{-1}^{1} \frac{i \, dy}{1 + iy} = i \int_{-1}^{1} \frac{1 - iy}{1 + y^2} \, dy = i \int_{-1}^{1} \frac{dy}{1 + y^2} = \frac{\pi i}{2} , $$
poiché la parte dispari ha integrale $0$. L'applicazione $z \mapsto iz$ manda ogni lato nel successivo, e $\frac{d(iz)}{iz} = \frac{dz}{z}$. Quindi ogni lato dà $\frac{\pi i}{2}$ e l'integrale complessivo è $2\pi i$. Ciò è coerente con l'indice $1$ del quadrato rispetto a $0$.
:::

::: solution exr:cint-length-estimates
1. Su $|z| = 2$ si ha $|e^z| = e^{\operatorname{Re} z} \le e^2$ e $|z^2 + 1| \ge 4 - 1 = 3$. La lunghezza è $4\pi$, quindi la maggiorazione è $\frac{4\pi e^2}{3}$.
2. Ciascun punto del segmento ha $\operatorname{Im} z = 1$, quindi $|z| \ge 1$ e $|z^{-4}| \le 1$. La lunghezza è $2$.
3. Per $R > 2$ si ha $|z^2 + 4| \ge R^2 - 4$ su $S_R$, la cui lunghezza è $\pi R$. L'integrale è al più $\frac{\pi R}{R^2 - 4}$, che si comporta come $\frac{\pi}{R}$.
:::

::: solution exr:cint-indices-picture
1. Qui $\gamma(t) = \frac32 \cos t + \frac{i}{2} \sin t$, un'ellisse percorsa in senso antiorario. Quindi $n(\gamma, 0) = 1$ e $n(\gamma, 2) = 0$, poiché $2$ è esterno.
2. Per $t \in (\frac{2\pi}{3}, \frac{4\pi}{3})$ il fattore $1 + 2\cos t$ è negativo, e la curva percorre un piccolo cappio interno che incontra l'asse reale in $0$ e $1$. Il cappio esterno incontra l'asse reale in $0$ e $3$. La semiretta da $0.5$ verso destra interseca la curva in $1$ e $3$, in entrambi i casi verso l'alto, quindi l'indice è $2$. La semiretta da $2$ verso destra la interseca solo in $3$, e l'indice è $1$. La semiretta da $-1$ verso sinistra non interseca la curva, quindi l'indice è $0$.
3. Le circonferenze non si intersecano, poiché $|2 - 0| = 2 > 1 + \frac12$. L'indice è $2$ per $|a| < 1$, $-1$ per $|a - 2| < \frac12$ e $0$ in tutti gli altri punti esterni alla traccia.
:::

::: solution exr:cint-reverse-join
1. Entrambe le curve vanno da $0$ a $1 + i$. Per $f(z) = z$ entrambi gli integrali valgono $\frac{(1 + i)^2}{2} = i$. Per $\bar z$, il segmento $\gamma_1$ dà $\int_0^1 t \, dt = \frac12$, e $\gamma_2$ con $z = 1 + it$ dà $\int_0^1 (1 - it) i \, dt = i + \frac12$, quindi $\gamma_1 + \gamma_2$ dà $1 + i$. Lungo $-\gamma_3$, $z = t(1 + i)$ e $\int_0^1 t(1 - i)(1 + i) \, dt = 1$.
2. La funzione $z$ ha primitiva $z^2/2$, quindi il suo integrale dipende solo dagli estremi. La funzione $\bar z$ non ha primitiva. La differenza $i$ è l'integrale lungo il triangolo chiuso, che vale $2i$ volte la sua area $\frac12$, come nell'@exr:cint-conjugate-area.
3. La lunghezza è $1 + 1 + \sqrt2 = 2 + \sqrt2$.
:::

::: solution exr:cint-conjugate-area
1. Con $z = c + re^{it}$ si ottiene $\bar z \, dz = (\bar c + re^{-it}) \, ire^{it} \, dt = (i r \bar c e^{it} + ir^2) \, dt$. Il primo termine ha integrale $0$, mentre il secondo dà $2\pi i r^2$.
2. La funzione $f(z) = \bar z$ è liscia, con $\partial f/\partial \bar z = 1$. Per l'@eq:cint-green, $\oint_\gamma \bar z \, dz = 2i \iint_D 1 \, dx \, dy = 2i \operatorname{Area}(D)$.
3. Il triangolo ha area $\frac12$, quindi l'integrale è $i$, come trovato nella @sec:cint-goursat.
:::

::: solution exr:cint-primitive-gauss
1. Una primitiva è $F(z) = \frac12 e^{z^2}$. L'integrale è $F(-1) - F(1) = \frac12 (e - e) = 0$.
2. La curva va da $\gamma(0) = 0$ a $\gamma(1) = 1$, quindi l'integrale è $\frac12 (e - 1)$.
3. La funzione $e^{z^2}$ è intera e $\mathbb{C}$ è stellata, quindi il @thm:cint-cauchy-disc fornisce una primitiva. Se $(p e^{z^2})' = e^{z^2}$, allora $p' + 2zp = 1$. Per $p \ne 0$ di grado $d$, il primo membro ha grado $d + 1 \ge 1$, mentre per $p = 0$ vale $0$. Nessuna delle due è la costante $1$.
:::

::: solution exr:cint-two-paths
1. Nel semipiano destro il logaritmo principale è una primitiva, quindi la semicirconferenza destra dà $\log i - \log(-i) = \pi i$. La semicirconferenza sinistra è $e^{it}$ per $t$ da $-\frac{\pi}{2}$ a $-\frac{3\pi}{2}$, e dà $\int i \, dt = -\pi i$.
2. Sia $L(z) = \log |z| + i\theta$ con $z = |z| e^{i\theta}$ e $0 < \theta < 2\pi$. È olomorfa nel piano tagliato lungo $[0, \infty)$, con $L' = 1/z$ e $L(-1) = \pi i$. La semicirconferenza sinistra sta in questo piano tagliato. Quindi l'integrale è $L(i) - L(-i) = \frac{\pi i}{2} - \frac{3\pi i}{2} = -\pi i$.
3. L'integrale è $\int_{-\pi/2}^{5\pi/2} i \, dt = 3\pi i$. Se $\gamma_1$ e $\gamma_2$ vanno da $-i$ a $i$, allora $\gamma_1 - \gamma_2$ è chiusa e il suo integrale è $2\pi i$ volte il suo indice rispetto a $0$. Quindi tutti i valori appartengono a $\pi i + 2\pi i \mathbb{Z}$. Ogni valore $\pi i + 2\pi i k$ si realizza, facendo prima $k$ giri di $C(0, 1)$ da $-i$ e poi la semicirconferenza destra, con i giri in senso inverso se $k < 0$.
:::

::: solution exr:cint-index-components
1. Per $|h| < \delta/2$, dove $\delta$ è la distanza da $a$ a $\gamma^*$,
$$ \frac{1}{z - a - h} - \frac{1}{z - a} = \frac{h}{(z - a - h)(z - a)} . $$
Dividi per $2\pi i h$ e integra. Per $h \to 0$ la funzione integranda converge a $(z - a)^{-2}$ uniformemente su $\gamma^*$, poiché i denominatori restano maggiori di $\delta^2/2$. Applica la @prop:cint-uniform-limit a ciascuna successione $h_n \to 0$.
2. La funzione $(z - a)^{-2}$ ha primitiva $-(z - a)^{-1}$ su $\mathbb{C} \setminus \{a\}$, quindi il suo integrale lungo la curva chiusa $\gamma$ è $0$.
3. Una componente dell'insieme aperto $\mathbb{C} \setminus \gamma^*$ è aperta e connessa, quindi è una regione, e una funzione con derivata $0$ su una regione è costante (@thm:hol-zero-derivative). Il programma dell'@alg:cint-index, con la lumaca di Pascal come poligono di $400$ vertici, restituisce $2$, $1$ e $0$ in $0.5$, $2$ e $-1$.
:::

::: solution exr:cint-exp-series
1. La serie $e^z / z = \sum_{n \ge 0} z^{n - 1}/n!$ converge uniformemente sulla circonferenza. Sopravvivive solo il termine $n = 0$ e l'integrale vale $2\pi i$.
2. Con $z = e^{it}$, si ha $\frac{e^z}{z} \, dz = i e^{e^{it}} \, dt$ ed $e^{e^{it}} = e^{\cos t} (\cos(\sin t) + i \sin(\sin t))$. Quindi $i \int_0^{2\pi} e^{e^{it}} \, dt = 2\pi i$. La parte reale e la parte immaginaria di $\int_0^{2\pi} e^{e^{it}} \, dt = 2\pi$ forniscono i due integrali.
3. Ora sopravvive solo il termine $n = 1$ e $\oint \frac{e^z}{z^2} \, dz = 2\pi i$. Con $z = e^{it}$ la funzione integranda è $i e^{\cos t} e^{i(\sin t - t)} \, dt$. Quindi $\int_0^{2\pi} e^{\cos t} \cos(t - \sin t) \, dt = 2\pi$.
:::

::: solution exr:cint-trapezoid-compute
1. Gli errori $|T_N| = 2\pi/(2^N - 1)$ sono circa $0.2027$, $6.142 \cdot 10^{-3}$, $5.992 \cdot 10^{-6}$ e $5.715 \cdot 10^{-12}$ per $N = 5$, $10$, $20$ e $40$. Il programma fornisce questi valori con errori di arrotondamento prossimi a $10^{-16}$.
2. La somma è $\frac{1}{N} \sum_k e^{z_k} z_k^{-k}$, e la somma delle potenze di $\omega$ mantiene i termini $z^m/m!$ con $N$ divisore di $m - k$. Quindi $\frac{1}{2\pi i} T_N = \sum_{j \ge 0} \frac{1}{(k + jN)!}$, e l'errore è al massimo circa $1/32! \approx 3.8 \cdot 10^{-36}$. Il programma fornisce $1/k!$ fino all'ultima cifra.
3. Ora $a_m = -1.1^{-m - 1}$, e l'@eq:cint-trapezoid-error dà l'errore $2\pi/(1.1^N - 1)$, circa $10.3$, $3.94$, $1.10$ e $0.142$. Il rapporto $q = r/\rho = 1/1.1$ è vicino a $1$, poiché il polo in $1.1$ è vicino alla circonferenza.
:::

::: solution exr:cint-lean
I due lemmi danno i due enunciati, una volta scritto l'esponente come numero intero.

```lean
import Mathlib

open Complex

example (c : ℂ) : (∮ z in C(c, 1), (z - c)⁻¹) = 2 * Real.pi * I :=
  circleIntegral.integral_sub_center_inv c one_ne_zero

example (c : ℂ) (R : ℝ) : (∮ z in C(c, R), (z - c) ^ (2 : ℤ)) = 0 :=
  circleIntegral.integral_sub_zpow_of_ne (by norm_num) c c R
```

Il primo lemma richiede $R \ne 0$, come nella @prop:cint-circle-powers, poiché la circonferenza di raggio $0$ dà $0$. Il secondo lemma vale per ogni centro $w$ e ogni $R$. Per $n \ne -1$ il valore è $0$ quando la funzione ammette una primitiva sulla circonferenza. Mathlib definisce l'integrale di una funzione non integrabile come $0$, quindi nei casi in cui $w$ appartiene alla circonferenza non serve alcuna ipotesi.
:::

::: solution exr:cint-goursat-rectangle
1. I quattro bordi percorrono $\partial Q$ una volta, e lungo ogni segmento interno due volte in versi opposti. Quegli integrali si cancellano.
2. Sia $d$ la diagonale e $\ell$ il perimetro di $Q$. Una delle quattro parti $Q_1$ soddisfa $|\oint_{\partial Q_1} f| \ge \frac14 |\oint_{\partial Q} f|$. Ripetendo si ottengono rettangoli incapsulati $Q_n$ con diagonale $d/2^n$, perimetro $\ell/2^n$ e $|\oint_{\partial Q} f| \le 4^n |\oint_{\partial Q_n} f|$. Il loro punto comune $z_0$ appartiene a $U$. Scrivi $f(z) = f(z_0) + f'(z_0)(z - z_0) + \eta(z)(z - z_0)$ con $\eta(z) \to 0$. La parte lineare ha una primitiva, quindi $|\oint_{\partial Q_n} f| \le \max_{Q_n} |\eta| \cdot \frac{d}{2^n} \cdot \frac{\ell}{2^n}$. Dunque $|\oint_{\partial Q} f| \le d \ell \max_{Q_n} |\eta| \to 0$. La diagonale e il perimetro di $Q$ prendono il posto del diametro e del perimetro di $T$.
3. Su un disco contenuto in $U$, l'@exr:cint-primitive-rectangles fornisce una primitiva, quindi l'integrale lungo $\partial T$ è $0$ per ogni triangolo contenuto nel disco. Per un triangolo $T \subseteq U$, i dischi in $U$ coprono l'insieme compatto $T$. Sia $\lambda$ un numero di Lebesgue di questo ricoprimento (@thm:cpt-lebesgue-number). Dividi $T$ mediante la suddivisione per punti medi finché ogni triangolino ha diametro minore di $\lambda$. Ciascuno è contenuto in un disco, e la somma degli integrali lungo i bordi è $\oint_{\partial T} f$, come nell'@eq:cint-four-triangles.
:::

::: solution exr:cint-primitive-rectangles
1. L'angolo $w = \operatorname{Re} z + i \operatorname{Im} c$ soddisfa $|w - c| = |\operatorname{Re}(z - c)| \le |z - c|$. Ciascun punto dei due segmenti ha distanza da $c$ al più uguale a $|z - c| < R$. Dunque $\sigma_z$ appartiene a $D$.
2. Per $h$ reale, i cammini $\sigma_{z + h}$ e $\sigma_z$ insieme a $[z, z + h]$ delimitano un rettangolo con lati paralleli agli assi, eventualmente di larghezza $0$. L'integrale lungo il suo bordo è $0$, quindi $F(z + h) - F(z) = \int_{[z, z + h]} f$. Per $h$ immaginario, $\sigma_{z + h}$ è $\sigma_z$ seguito da $[z, z + h]$.
3. Come nel @lem:cint-derivative-integral, $\int_{[z, z + h]} f = h f(z) + o(|h|)$. Dunque $\partial F/\partial x = f$ e, con $h = ik$, $\partial F/\partial y = i f$. Entrambe le derivate parziali sono continue e $\partial F/\partial y = i \, \partial F/\partial x$. Quindi $F$ è olomorfa per il @thm:hol-cr-sufficient, con $F' = \partial F/\partial x = f$.
:::

::: solution exr:cint-close-curves
1. Il massimo esiste ed è minore di $\delta$, quindi $\eta > 0$. Entrambe le curve sono uniformemente continue, il che determina $n$. Poniamo $t_j = \frac{j}{n}$. Per $s \in [t_j, t_{j + 1}]$, si ha $|\gamma_0(s) - \gamma_0(t_j)| < \eta/2$ e
$$ |\gamma_1(s) - \gamma_0(t_j)| \le |\gamma_1(s) - \gamma_1(t_j)| + |\gamma_1(t_j) - \gamma_0(t_j)| < \frac{\eta}{2} + \delta - \eta < \delta . $$
2. Sia $F_j$ una primitiva di $f$ su $D_j = D(\gamma_0(t_j), \delta)$ e sia $\sigma_j = [\gamma_0(t_j), \gamma_1(t_j)]$. Il segmento $\sigma_j$ appartiene a $D_j$ e a $D_{j - 1}$, che sono convessi e contengono entrambi i suoi estremi. Per il @thm:cint-primitive-integral, l'integrale di $f$ lungo $\gamma_0$ su $[t_j, t_{j + 1}]$, poi lungo $\sigma_{j + 1}$, poi lungo $\gamma_1$ a ritroso su $[t_j, t_{j + 1}]$, poi lungo $\sigma_j$ a ritroso, è $0$. Somma su $j$. I segmenti $\sigma_j$ si cancellano, poiché $\sigma_n = \sigma_0$ per curve chiuse. Quindi $\oint_{\gamma_0} f - \oint_{\gamma_1} f = 0$.
3. Prendi $U = \mathbb{C} \setminus \{a\}$ e $f(z) = 1/(z - a)$. Allora $D(\gamma_0(s), \delta) \subseteq U$ per ogni $s$. Per un poligono passante per i punti $\gamma_0(t_j)$, parametrizzato linearmente su ogni $[t_j, t_{j + 1}]$, la continuità uniforme di $\gamma_0$ garantisce $|\gamma_0(s) - P(s)| < \delta$ quando $N$ è sufficientemente grande.
:::

::: solution exr:cint-square-root
1. Per il @cor:cint-log-simply-connected esiste $g$ tale che $e^g = f$, e $h = e^{g/2}$ soddisfa $h^2 = f$. Allora $-h$ è una seconda radice quadrata. Se $h_1^2 = h_2^2 = f$, il quoziente $h_1/h_2$ è continuo a valori in $\{1, -1\}$, quindi è costante sulla regione $U$ per la @prop:mcon-constant.
2. Se $1 - 1/z^2 = -s$ con $s \ge 0$, allora $z^2 = 1/(1 + s) \in (0, 1]$ e $z \in [-1, 1]$. Quindi per $z \notin [-1, 1]$ il valore $1 - 1/z^2$ sta nel piano tagliato, dove la radice quadrata principale è olomorfa. La funzione $h(z) = z \sqrt{1 - 1/z^2}$ è olomorfa lì, e $h(z)^2 = z^2 - 1$. Quindi il @cor:cint-log-simply-connected fornisce una condizione sufficiente, non necessaria.
3. Da $h^2 = z$ si ottiene $2 h h' = 1$, quindi $h$ non ha zeri e $h'/h = \frac{1}{2z}$. Allora $\oint_{C(0, 1)} \frac{h'}{h} \, dz = \pi i$. Con $w = h(z)$ lo stesso integrale è $\oint_{h \circ C(0, 1)} \frac{dw}{w}$, che è $2\pi i$ volte un numero intero per il @thm:cint-index-integer. Il valore $\pi i$ non è di questa forma.
:::

::: solution exr:cint-fresnel
1. Sull'arco $z = Re^{i\theta}$ si ha $|e^{-z^2}| = e^{-R^2 \cos 2\theta}$. La funzione $\cos 2\theta$ è concava su $[0, \frac{\pi}{4}]$, quindi sta sopra la sua corda $1 - \frac{4\theta}{\pi}$. Così l'integrale lungo l'arco è al più
$$ R \int_0^{\pi/4} e^{-R^2 (1 - 4\theta/\pi)} \, d\theta = \frac{\pi}{4R} \big( 1 - e^{-R^2} \big) \to 0 . $$
La stima con la lunghezza dà qui solo la maggiorazione $\frac{\pi R}{4}$, poiché $\cos 2\theta = 0$ per $\theta = \frac{\pi}{4}$.
2. Sulla semiretta $z = t e^{i\pi/4}$ si ha $z^2 = it^2$ e $dz = e^{i\pi/4} \, dt$. Per il @thm:cint-cauchy-disc, $\int_0^R e^{-x^2} \, dx + \int_{\text{arc}} e^{-z^2} \, dz - e^{i\pi/4} \int_0^R e^{-it^2} \, dt = 0$. Quando $R \to \infty$, il @thm:gaussian-integral dà $e^{i\pi/4} \int_0^\infty e^{-it^2} \, dt = \frac{\sqrt{\pi}}{2}$.
3. Poiché $e^{-i\pi/4} = \frac{1 - i}{\sqrt2}$ e $e^{-it^2} = \cos t^2 - i \sin t^2$, le parti reale e immaginaria danno $\int_0^\infty \cos t^2 \, dt = \int_0^\infty \sin t^2 \, dt = \frac{\sqrt{\pi}}{2\sqrt2}$.
:::

::: solution exr:cint-dixon
1. Fuori dalla diagonale $g$ è continua. Vicino a un punto $(w_0, w_0)$, prendi un disco $D \subseteq U$ centrato in $w_0$. Per $z, w \in D$, la funzione $f$ è una primitiva di $f'$, quindi $f(z) - f(w) = \int_{[w, z]} f'$, e
$$ g(z, w) = \int_0^1 f'(w + s(z - w)) \, ds , $$
anche per $z = w$. Poiché $f'$ è continua, questa è continua in $(z, w)$.
2. Per $w \in U \cap V$, $h(w) = \oint_\Gamma \frac{f(z)}{z - w} \, dz - 2\pi i \, n(\Gamma, w) f(w)$, e l'ultimo termine è $0$. Un punto esterno a $U$ sta fuori da $\Gamma^*$ e ha indice $0$, quindi appartiene a $V$. L'insieme $V$ è aperto per il @thm:cint-index-integer.
3. Su $U$, $h$ è continua e il suo integrale lungo il bordo di ogni triangolo è $0$ per Fubini e per il teorema di Goursat applicato a $g(\cdot, w)$. Per il teorema di Morera del Capitolo 4 è olomorfa. Su $V$ è un integrale del tipo di Cauchy, che è olomorfo per il Capitolo 4. L'insieme $V$ contiene tutti i $w$ con $|w|$ grande, e lì $|h(w)| \le L(\Gamma) \max |f| / \operatorname{dist}(w, \Gamma^*) \to 0$. Quindi $h$ è una funzione intera limitata con limite $0$, e $h = 0$ per il teorema di Liouville. Per $w \in U \setminus \Gamma^*$ questa è la formula integrale. Applicata a $F(z) = (z - w) f(z)$, dà $0 = n(\Gamma, w) F(w) = \frac{1}{2\pi i} \oint_\Gamma f(z) \, dz$.
:::

::: solution exr:cint-pringsheim
1. Chiama buono un quadrato che ammette una suddivisione di questo tipo. Se i quattro quarti di un quadrato sono buoni, allora il quadrato è buono. Supponi che $Q$ non sia buono. Allora un quarto non è buono e ripetendo il procedimento si ottengono quadrati incapsulati $Q_n$ non buoni, con un punto comune $z_0 \in U$. Poiché $f$ è derivabile in $z_0$, esiste $r > 0$ tale che $|f(z) - f(z_0) - f'(z_0)(z - z_0)| < \varepsilon |z - z_0|$ per $|z - z_0| < r$. Per $n$ sufficientemente grande, $Q_n \subseteq D(z_0, r)$ e il quadrato $Q_n$ insieme al punto $z_0$ costituisce una suddivisione buona di se stesso, il che dà una contraddizione.
2. La somma degli integrali lungo i bordi dei $Q_j$ è $\oint_{\partial Q} f$, poiché i lati interni sono percorsi due volte in versi opposti. Su $Q_j$ si sottrae la funzione lineare $f(z_j) + f'(z_j)(z - z_j)$, che ammette una primitiva. Il resto è al più $\varepsilon \operatorname{diam}(Q_j)$ su $\partial Q_j$, quindi $|\oint_{\partial Q_j} f| \le 4\varepsilon \sqrt2 \, s_j^2$. La somma è al più $4\sqrt2 \, \varepsilon \operatorname{Area}(Q)$ e $\varepsilon$ è arbitrario.
3. Nella dimostrazione con i triangoli si sceglie a ogni passo la parte con l'integrale più grande, così si segue una sola successione incapsulata e non serve un ricoprimento finito di $T$. I triangoli con un vertice in $c$ sono ciò di cui ha bisogno il @cor:cint-primitive-star su un insieme stellato. I rettangoli danno una primitiva solo attraverso cammini paralleli agli assi, come nell'@exr:cint-primitive-rectangles, il che funziona su un disco ma non su ogni insieme stellato.
:::
