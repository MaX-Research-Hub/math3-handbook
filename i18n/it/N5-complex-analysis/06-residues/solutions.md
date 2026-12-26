---
title: Soluzioni
source: content/N5-complex-analysis/06-residues/solutions.md
source_hash: "ee12d21d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:res-residues
1. Entrambi i poli sono semplici, e l'@eq:res-simple-pole dà $\frac{z}{2z}$ in $\pm 1$, quindi entrambi i residui sono $\frac12$.
2. Qui $\frac{e^z}{z^2} = \frac{1}{z^2} + \frac{1}{z} + \frac12 + \dots$, quindi il residuo è $1$.
3. Il termine $z^3 \cdot \frac{1}{4!} z^{-4}$ dà il residuo $\frac{1}{24}$. In $\infty$, $\frac{z^2 + 1}{z^3} = \frac1z + \frac{1}{z^3}$, quindi il residuo è $-1$.
:::

::: answer chk:res-theorem
1. I residui in $\pm i$ sono $\frac{1}{2i}$ e $-\frac{1}{2i}$, quindi l'integrale è $0$.
2. Gli zeri di $\sin z$ sono i numeri $k\pi$, e solo $0$ appartiene al disco. Il residuo è $\frac{1}{\cos 0} = 1$, e l'integrale è $2\pi i$.
3. Per $|z|$ grande, $\frac{z^2}{z^3 + 1} = \frac1z - \frac{1}{z^4} + \dots$, quindi il residuo in $\infty$ è $-1$. I tre residui finiti danno somma $1$, ciascuno uguale a $\frac{a^2}{3a^2} = \frac13$.
:::

::: answer chk:res-trigonometric
1. Con l'@eq:res-circle-substitution l'integrale diventa $\oint_{C(0, 1)} \frac{2 \, dz}{z^2 + 6iz - 1}$.
2. I poli sono $i(-3 \pm 2\sqrt2)$, e solo $i(-3 + 2\sqrt2)$ appartiene al disco. Qui $F = \frac{2i}{z^2 + 6iz - 1}$ ha residuo $\frac{2i}{4\sqrt2 \, i} = \frac{1}{2\sqrt2}$ in quel punto, e l'integrale è $\frac{2\pi}{2\sqrt2} = \frac{\pi}{\sqrt2}$.
3. La funzione integranda è simmetrica rispetto a $\theta \mapsto 2\pi - \theta$, quindi il valore è la metà dell'@ex:res-two-plus-cos, cioè $\frac{\pi}{\sqrt3}$.
:::

::: answer chk:res-rational
1. Il residuo in $2i$ è $\frac{1}{4i}$, e l'integrale è $\frac{2\pi i}{4i} = \frac{\pi}{2}$.
2. I gradi del numeratore e del denominatore sono uguali, e l'integrale diverge, poiché la funzione integranda tende a $1$.
3. I due pezzi danno $\ln \varepsilon - \ln 2$ e $-\ln \varepsilon$, quindi il valore è $-\ln 2$.
:::

::: answer chk:res-fourier
1. Su $S_R$ si ha $|z + i| \ge R - 1$, quindi $M(R) \le \frac{1}{R - 1}$, e la maggiorazione è $\frac{\pi}{2(R - 1)}$.
2. La funzione $\frac{\sin z}{z}$ non ha poli, quindi il teorema dei residui non dà informazioni, e $|\sin z|$ cresce come $\frac12 e^{R \sin \theta}$ su $S_R$, quindi l'integrale sull'arco non tende a $0$.
3. Qui $\xi = 2$ nell'@eq:res-gaussian-fourier, e il valore è $\sqrt\pi \, e^{-1}$.
:::

::: answer chk:res-branch
1. Qui $i = e^{i\pi/2}$, quindi $i^{1/2} = e^{i\pi/4}$. Dall'altra parte del taglio, $\arg z \to 2\pi$, quindi $z^{1/2} \to 2 e^{i\pi} = -2$.
2. Per $a \le 0$ l'integrale diverge in $0$, e per $a \ge 1$ diverge in $\infty$. Nella dimostrazione i due integrali sulle circonferenze tendono a $0$ esattamente quando $0 < a < 1$.
3. Il valore è $\frac{\pi}{\sin(\pi/3)} = \frac{2\pi}{\sqrt3}$.
:::

::: answer chk:res-sums
1. Per l'@eq:res-simple-pole e poiché $\cot(2\pi i) = -i \coth 2\pi$, il residuo è $\frac{\pi \cot 2\pi i}{4i} = -\frac{\pi \coth 2\pi}{4}$.
2. Il termine $\frac{1}{n^2}$ non è definito in $n = 0$, dove $f$ ha il suo polo. Quel polo contribuisce invece con il residuo $-\frac{\pi^2}{3}$.
3. Il coefficiente $-\frac{\pi^4}{45}$ di $z^3$. È il residuo di $\frac{\pi \cot \pi z}{z^4}$ in $0$.
:::

::: answer chk:res-fresnel
1. Sulla semiretta di angolo $\frac{\pi}{4}$, $z^2 = i t^2$, quindi $e^{-z^2}$ diventa la funzione integranda di Fresnel $e^{-it^2}$.
2. La funzione $\cos 2\theta$ ha derivata seconda $-4 \cos 2\theta \le 0$ lì, quindi è concava e sta sopra la corda che unisce $(0, 1)$ a $(\frac{\pi}{4}, 0)$.
3. Sulla semiretta $z = it$ si ha $e^{-z^2} = e^{t^2}$, e vicino a $\theta = \frac{\pi}{2}$ la funzione integranda sull'arco ha modulo $e^{-R^2 \cos 2\theta}$, vicino a $e^{R^2}$. Nulla converge.
:::

## Esercizi

::: solution exr:res-compute-residues
1. I poli sono $-1$ e $-2$. L'@eq:res-simple-pole dà $\frac{-1}{-1 + 2} = -1$ in $-1$ e $\frac{-2}{-2 + 1} = 2$ in $-2$.
2. Il polo ha ordine $2$, e l'@eq:res-higher-pole dà la derivata di $e^z$ in $1$, cioè $e$.
3. La funzione è pari, quindi la sua serie di Laurent in $0$ contiene solo potenze pari, e il residuo è $0$.
4. Qui $\frac{z^2 + 1}{z^3} = \frac1z + \frac{1}{z^3}$, quindi $c_{-1} = 1$ e il residuo in $\infty$ è $-1$.
:::

::: solution exr:res-trig-a
1. Qui $F(z) = \frac{2}{z^2 + 2az + 1}$, con radici $-a \pm \sqrt{a^2 - 1}$. La radice $\alpha = -a + \sqrt{a^2 - 1}$ appartiene al disco, e il residuo è $\frac{2}{2\alpha + 2a} = \frac{1}{\sqrt{a^2 - 1}}$. Quindi l'integrale è $\frac{2\pi}{\sqrt{a^2 - 1}}$.
2. Il prodotto delle due radici reali è $1$, e sono distinte, quindi una ha modulo minore di $1$ e l'altra modulo maggiore di $1$.
3. Derivando sotto il segno di integrale si ha $-\int_0^{2\pi} \frac{d\theta}{(a + \cos \theta)^2} = \frac{d}{da} \frac{2\pi}{\sqrt{a^2 - 1}}$, quindi l'integrale è $\frac{2\pi a}{(a^2 - 1)^{3/2}}$.
:::

::: solution exr:res-rational-integrals
1. Il residuo in $i$ è $-\frac{i}{4}$ per la @sec:res-residues, e $2\pi i \cdot (-\frac{i}{4}) = \frac{\pi}{2}$.
2. Il residuo di $\frac{z^2}{1 + z^4}$ in $a_k$ è $\frac{a_k^2}{4a_k^3} = \frac{1}{4a_k}$. Con $\frac{1}{a_0} + \frac{1}{a_1} = e^{-i\pi/4} + e^{-3i\pi/4} = -i\sqrt2$, l'integrale vale $2\pi i \cdot \frac{-i\sqrt2}{4} = \frac{\pi}{\sqrt2}$.
3. I poli nel semipiano superiore sono $b_k = e^{i\pi(2k+1)/6}$, $k = 0, 1, 2$, con residui $-\frac{b_k}{6}$ come nell'@ex:res-quartic. La loro somma è $-\frac{2i}{6}$, poiché $b_0 + b_1 + b_2 = 2i$. Dunque l'integrale su $\mathbb{R}$ è $\frac{2\pi}{3}$, e su $(0, \infty)$ è $\frac{\pi}{3}$.
:::

::: solution exr:res-principal-values
1. La funzione integranda è dispari, quindi $\int_{-R}^{R} = 0$. Ma $\int_0^R \frac{x^3 \, dx}{1 + x^4} = \frac14 \ln(1 + R^4) \to \infty$.
2. I pezzi danno $\ln \varepsilon - \ln 1$ e $\ln 2 - \ln \varepsilon$, quindi il valore è $\ln 2$.
3. Con $u = x - 1$ si ha $\operatorname{PV} \int_{-1}^{2} \frac{du}{u} = \ln 2$.
:::

::: solution exr:res-x-sin-x
1. Si integra $\frac{z e^{iz}}{z^2 + 1}$. Il residuo in $i$ è $\frac{i e^{-1}}{2i} = \frac{1}{2e}$, quindi $\int_{-\infty}^{\infty} \frac{x e^{ix}}{x^2 + 1} \, dx = \frac{\pi i}{e}$, e la parte immaginaria è $\frac{\pi}{e}$. L'integrale sull'arco tende a $0$ per il lemma di Jordan, poiché $\frac{|z|}{|z^2 + 1|} \le \frac{R}{R^2 - 1} \to 0$.
2. Qui $M(R)$ è circa $\frac1R$, quindi $R M(R)$ non tende a $0$. Il lemma di Jordan richiede solo $M(R) \to 0$.
3. Il residuo di $\frac{e^{iz}}{z^2 + 4}$ in $2i$ è $\frac{e^{-2}}{4i}$, quindi il valore è $\frac{\pi}{2e^2}$.
:::

::: solution exr:res-cube-root
1. Con $x = t^{1/2}$ e $dx = \frac12 t^{-1/2} dt$ l'integrale diventa $\frac12 \int_0^\infty \frac{t^{-1/3}}{1 + t} \, dt$, che è l'@eq:res-keyhole con $a = \frac23$. Il valore è $\frac12 \cdot \frac{\pi}{\sin(2\pi/3)} = \frac{\pi}{\sqrt3}$.
2. Il fattore di salto è $e^{2\pi i/3}$. I residui sono $\frac{e^{i\pi/6}}{2i}$ in $i = e^{i\pi/2}$ e $\frac{e^{i\pi/2}}{-2i} = -\frac12$ in $-i = e^{3i\pi/2}$. Gli integrali sulle circonferenze tendono a $0$ come nella @prop:res-keyhole. Quindi $(1 - e^{2\pi i/3}) I = \pi e^{i\pi/6} - \pi i = \pi (\frac{\sqrt3}{2} - \frac{i}{2})$. Poiché $1 - e^{2\pi i/3} = \frac32 - \frac{\sqrt3}{2} i = \sqrt3 (\frac{\sqrt3}{2} - \frac{i}{2})$, si ottiene $I = \frac{\pi}{\sqrt3}$.
:::

::: solution exr:res-sum-n2-plus-1
1. Per l'@eq:res-sum-b con $b = 1$, $1 + 2 \sum_{n \ge 1} \frac{1}{n^2 + 1} = \pi \coth \pi$.
2. Allo stesso modo $\sum_{n \ge 1} \frac{1}{n^2 + b^2} = \frac{\pi b \coth \pi b - 1}{2b^2}$. Con $w = \pi b$, $w \coth w = 1 + \frac{w^2}{3} + O(w^4)$, quindi il secondo membro tende a $\frac{\pi^2}{6}$. Il primo membro tende a $\sum \frac{1}{n^2}$ per il criterio di Weierstrass con $\frac{1}{n^2}$.
3. I poli $\pm \frac12$ non sono interi. Il residuo di $\frac{\pi \cot \pi z}{4z^2 - 1}$ in $\frac12$ è $\frac{\pi \cot(\pi/2)}{4} = 0$, e lo stesso in $-\frac12$. Quindi $\sum_{n \in \mathbb{Z}} \frac{1}{4n^2 - 1} = 0$, cioè $-1 + 2\sum_{n \ge 1} \frac{1}{4n^2 - 1} = 0$. Con la decomposizione in fratti semplici $\frac{1}{4n^2 - 1} = \frac12 \big( \frac{1}{2n - 1} - \frac{1}{2n + 1} \big)$, la serie telescopica dà $\frac12$.
:::

::: solution exr:res-rational-sum-zero
1. La funzione $\frac{1}{P}$ ha residuo $\frac{1}{P'(z_k)}$ in $z_k$, e il suo residuo in $\infty$ è $0$, poiché $n \ge 2$.
2. La funzione $\frac{z^{n-1}}{P(z)}$ ha residui $\frac{z_k^{n-1}}{P'(z_k)}$. Per $|z|$ grande è $\frac{1}{cz} + O(z^{-2})$, quindi il suo residuo in $\infty$ è $-\frac1c$, e l'@eq:res-sphere-sum dà la tesi.
3. Per $z^2 - 1$: $\frac12 - \frac12 = 0$ e $\frac12 + \frac12 = 1$. Per $z^3 - 1$ con radici $\omega^k$: $\sum \frac{1}{3\omega^{2k}} = 0$ e $\sum \frac{\omega^{2k}}{3\omega^{2k}} = 1$.
:::

::: solution exr:res-sector-cubic
1. L'unico polo interno è $e^{i\pi/3}$, con residuo $\frac{1}{3 e^{2i\pi/3}}$. Sull'arco $|f| \le \frac{1}{R^3 - 1}$ e la lunghezza è $\frac{2\pi R}{3}$, quindi l'integrale sull'arco tende a $0$.
2. Sul secondo lato $z^3 = t^3$, quindi l'integrale dà $-e^{2\pi i/3} I$. Dunque $(1 - e^{2\pi i/3}) I = \frac{2\pi i}{3 e^{2\pi i/3}}$, e $I = \frac{2\pi i}{3 (e^{2\pi i/3} - e^{4\pi i/3})} = \frac{2\pi i}{3 i\sqrt3} = \frac{2\pi}{3\sqrt3}$.
3. La funzione integranda è pari, quindi il valore è $\frac{4\pi}{3\sqrt3}$.
:::

::: solution exr:res-prove-residue-theorem
1. Per $w \notin U$, $n(\Gamma, w) = 0$ e $n(C(a_j, r), w) = 0$, poiché $w$ sta all'esterno di ogni disco. Per $w = a_i$, $n(\Gamma_0, a_i) = n(\Gamma, a_i) - n(\Gamma, a_i) = 0$, poiché la circonferenza centrata in $a_i$ ha indice $1$ rispetto ad $a_i$ e le altre circonferenze hanno indice $0$ lì.
2. La funzione $f$ è olomorfa sull'insieme aperto $U \setminus S$, e $\Gamma_0$ è un ciclo lì. Per il punto 1 e il @thm:cint-general, $\oint_{\Gamma_0} f \, dz = 0$.
3. Quindi $\oint_\Gamma f \, dz = \sum_j n(\Gamma, a_j) \oint_{C(a_j, r)} f \, dz = 2\pi i \sum_j n(\Gamma, a_j) \operatorname{Res}(f, a_j)$.
:::

::: solution exr:res-prove-jordan
1. La funzione $h(\theta) = \sin \theta - \frac{2\theta}{\pi}$ è concava, poiché $h'' = -\sin \theta \le 0$, e $h(0) = h(\frac{\pi}{2}) = 0$. Una funzione concava sta sopra la propria corda, quindi $h \ge 0$.
2. Per simmetria e per il punto 1, $\int_0^\pi e^{-R \sin \theta} \, d\theta \le 2\int_0^{\pi/2} e^{-2R\theta/\pi} \, d\theta = \frac{\pi}{R} (1 - e^{-R}) < \frac{\pi}{R}$.
3. Per $a < 0$ e la semicirconferenza inferiore $z = R e^{-i\theta}$, $0 \le \theta \le \pi$, si ha $|e^{iaz}| = e^{a R \sin \theta} = e^{-|a| R \sin \theta}$. La dimostrazione del @thm:res-jordan-lemma dà $|\int f(z) e^{iaz} \, dz| \le \frac{\pi}{|a|} M(R)$.
:::

::: solution exr:res-prove-keyhole
1. Prendi $\varepsilon$ più piccolo e $R$ più grande dei moduli di tutti i poli. La curva a buco di serratura ha indice $1$ rispetto a ogni polo, e i due lati danno $(1 - e^{2\pi i a}) \int_\varepsilon^R x^{a-1} R(x) \, dx$. Su $C(0, R)$ la funzione integranda è al più $K R^{a-2}$, e l'integrale è al più $2\pi K R^{a-1} \to 0$. Su $C(0, \varepsilon)$, $|R|$ è limitata da $K'$, e l'integrale è al più $2\pi K' \varepsilon^a \to 0$.
2. Sul lato superiore $z = x + i\delta$ e sul lato inferiore $z = x - i\delta$. La potenza è continua sul semipiano superiore chiuso meno $0$, con valori al bordo $x^{a-1}$, e vale un enunciato analogo in basso. Su $[\varepsilon, R]$ la convergenza è uniforme, quindi gli integrali convergono. Gli archi brevi di $C(0, R)$ e $C(0, \varepsilon)$ vicino al taglio hanno lunghezze che tendono a $0$.
3. Il polo $-1 = e^{i\pi}$ ha ordine $2$. Per l'@eq:res-higher-pole il residuo è la derivata di $z^{a-1}$ in $-1$, cioè $(a - 1) e^{i\pi(a-2)} = (a - 1) e^{i\pi a}$. Quindi l'integrale è $\frac{2\pi i (a - 1) e^{i\pi a}}{1 - e^{2\pi i a}} = \frac{2\pi i (a - 1)}{-2i \sin \pi a} = \frac{(1 - a)\pi}{\sin \pi a}$.
:::

::: solution exr:res-zeta-four
1. Qui $\frac{\sin w}{w} = 1 - \frac{w^2}{6} + \frac{w^4}{120} - \dots$, e il suo reciproco è $1 + \frac{w^2}{6} + \frac{7w^4}{360} + \dots$. Moltiplicando per $\cos w = 1 - \frac{w^2}{2} + \frac{w^4}{24} - \dots$ si ottiene $w \cot w = 1 - \frac{w^2}{3} - \frac{w^4}{45} - \dots$. Poni $w = \pi z$ e dividi per $z$.
2. Il residuo è il coefficiente di $z^3$ in $\pi \cot \pi z$, cioè $-\frac{\pi^4}{45}$.
3. Per il @thm:res-series-sum, $\sum_{n \ne 0} \frac{1}{n^4} = \frac{\pi^4}{45}$, e la sua metà è $\frac{\pi^4}{90}$.
:::

::: solution exr:res-small-arc
1. Scrivi $f = \frac{b}{z - c} + g$ con $|g| \le K$ vicino a $c$. Il primo termine dà $\int_{\theta_0}^{\theta_0 + \alpha} i b \, dt = i\alpha b$, e il secondo dà al più $\alpha \varepsilon K$.
2. Usa $[-R, R]$ con una piccola semicirconferenza superiore attorno a ogni polo reale, chiusa con $S_R$. Le semicirconferenze sono percorse in senso orario, e ciascuna dà $-\pi i \operatorname{Res}$ nel limite, per il punto 1 con $\alpha = \pi$. Il teorema dei residui e la stima sull'arco danno la formula.
3. Il residuo in $i$ è $-\frac{1 - i}{4}$, e il residuo in $1$ è $\frac12$. La formula dà $2\pi i \cdot (-\frac{1 - i}{4}) + \frac{\pi i}{2} = -\frac{\pi}{2}$. Con $\frac{1}{(x - 1)(x^2 + 1)} = \frac{1}{2(x - 1)} - \frac{x + 1}{2(x^2 + 1)}$, il primo termine ha valore principale $0$, la parte dispari $\frac{x}{x^2 + 1}$ dà $0$, e $\frac{1}{x^2 + 1}$ dà $\pi$. Quindi il valore è $-\frac{\pi}{2}$.
:::

::: solution exr:res-gamma-reflection
1. $\Gamma(a) \Gamma(1 - a) = \int_0^\infty \int_0^\infty s^{a-1} t^{-a} e^{-s - t} \, ds \, dt$. Con $s = tx$, $ds = t \, dx$, l'integrale interno diventa $\int_0^\infty t^{a-1} x^{a-1} t^{-a} e^{-t(1 + x)} t \, dx$.
2. Le potenze di $t$ si cancellano, e per il teorema di Fubini per funzioni non negative possiamo integrare prima in $t$: $\int_0^\infty e^{-t(1 + x)} \, dt = \frac{1}{1 + x}$. Quindi il prodotto è $\int_0^\infty \frac{x^{a-1}}{1 + x} \, dx = \frac{\pi}{\sin \pi a}$.
3. Con $a = \frac12$, $\Gamma(\frac12)^2 = \pi$, e $\Gamma(\frac12) > 0$. La sostituzione $s = x^2$ dà $\Gamma(\frac12) = \int_0^\infty s^{-1/2} e^{-s} \, ds = 2 \int_0^\infty e^{-x^2} \, dx = \sqrt\pi$, in accordo con l'integrale di Gauss.
:::

::: solution exr:res-mitrinovic
1. Sui lati verticali, $|\sin \pi z| = \cosh \pi y \ge 1$. Sui lati orizzontali, $|\sin \pi z| \ge \sinh(\pi |y|) \ge \sinh \frac{\pi}{2} > 1$. La funzione $\frac{\pi}{\sin \pi z}$ ha residuo $(-1)^n$ in $n$ (@ex:res-cot), e la dimostrazione del @thm:res-series-sum funziona.
2. Con $f = \frac{1}{z^2 + 1}$, il residuo di $\frac{\pi}{(z^2 + 1) \sin \pi z}$ in $i$ è $\frac{\pi}{2i \sin(i\pi)} = \frac{\pi}{2i \cdot i \sinh \pi} = -\frac{\pi}{2\sinh \pi}$, e lo stesso in $-i$. Quindi la somma è $\frac{\pi}{\sinh \pi} \approx 0.2720$.
3. Sia $R(z) = \frac{1}{(z + 1)(z + 2)}$. Sul lato inferiore $(\log z)^2 = (\ln x + 2\pi i)^2$, quindi i lati danno $\int_0^\infty (4\pi^2 - 4\pi i \ln x) R(x) \, dx$, e le circonferenze danno $0$ nel limite. I residui di $(\log z)^2 R$ sono $(i\pi)^2 = -\pi^2$ in $-1$ e $-(\ln 2 + i\pi)^2$ in $-2$, con somma $-(\ln 2)^2 - 2\pi i \ln 2$. Moltiplicato per $2\pi i$ dà $4\pi^2 \ln 2 - 2\pi i (\ln 2)^2$. Le parti reali danno $\int R = \ln 2$, e le parti immaginarie danno $4\pi \int R \ln x = 2\pi (\ln 2)^2$.
:::

::: solution exr:res-quadrature-compute
1. L'errore decresce geometricamente in $N$. Gli altri poli più vicini distano $\sqrt2$ da $e^{i\pi/4}$, e l'errore è circa $(\frac{1/2}{\sqrt2})^N$, quindi $N = 32$ dà un errore inferiore a $10^{-12}$.
2. Le code sono $2 \int_L^\infty \frac{\cos x}{1 + x^2} \, dx \approx -\frac{2\sin L}{L^2}$, per integrazione per parti. Quindi gli errori sono dell'ordine di $10^{-2}$, $10^{-4}$ e $10^{-6}$, con un segno che segue $\sin L$, mentre la regola di Simpson con una griglia fine aggiunge molto meno.
3. La coda della serie dopo $N$ termini è circa $\frac{2}{N}$, quindi le somme parziali convergono lentamente, e $N = 10^4$ dà circa quattro cifre. I valori sono $2\pi \coth \frac{\pi}{2} \approx 6.851$, $\pi \coth \pi \approx 3.153$ e $\frac{\pi}{2} \coth 2\pi \approx 1.571$.
:::

::: solution exr:res-lean
1. In Lean, $1/0 = 0$, quindi il termine $n = 0$ è $0$ e non cambia la somma.
2. e 3. Il lemma dà entrambi gli enunciati.

```lean
import Mathlib

open Real

example : ∑' n : ℕ, 1 / (n : ℝ) ^ 2 = π ^ 2 / 6 := hasSum_zeta_two.tsum_eq

example : HasSum (fun n : ℕ => 1 / ((n : ℝ) + 1) ^ 2) (π ^ 2 / 6) := by
  have h := hasSum_zeta_two
  rw [← hasSum_nat_add_iff' 1] at h
  simpa using h
```

Il lemma `hasSum_nat_add_iff'` sposta l'inizio di una somma e sottrae i primi termini. Qui il primo termine è $0$, e `simpa` lo elimina.
:::
