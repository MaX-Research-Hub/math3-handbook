---
title: Esercizi
source: content/G3-curves-and-surfaces/12-constant-curvature/exercises.md
source_hash: "fce532a9"
translator: agent
reviewed_by: ""
---

::: exercise exr:ccs-pseudosphere-curvature {level=1}
Sia $\mathbf{x}(v, \lambda) = \big( \sin v\cos\lambda, \ \sin v\sin\lambda, \ \cos v + \log\tan\frac{v}{2} \big)$ per $\pi/2 < v < \pi$, la pseudosfera della @def:ccs-pseudosphere con il parametro della trattrice.

1. Dimostra che $E = \cot^2 v$, $F = 0$ e $G = \sin^2 v$.
2. Dimostra che $\mathbf{N} = (\cos v\cos\lambda, \ \cos v\sin\lambda, \ -\sin v)$ è una normale unitaria, e che $e = \cot v$, $f = 0$ e $g = -\sin v\cos v$.
3. Trova $K$ senza la lunghezza d'arco della @prop:ccs-pseudosphere.
:::

::: exercise exr:ccs-tractrix-length {level=1}
1. Dimostra che l'arco della trattrice dell'@eq:ccs-tractrix dalla cuspide a $\boldsymbol{\beta}(v)$ ha lunghezza $\lvert \log\sin v \rvert$.
2. Trova la lunghezza e l'altezza $z$ dell'arco dalla cuspide al punto della metà superiore con $x = \frac12$.
3. Sulla metà superiore, sia $s$ la lunghezza dalla cuspide e $z$ l'altezza. Dimostra che $s - z \to 1 - \log 2$ per $v \to \pi$.
:::

::: exercise exr:ccs-pseudosphere-area {level=1}
1. Dimostra che la pseudosfera ha area $2\pi$.
2. Tra la pseudosfera e l'asse c'è un solido di rotazione. Dimostra che il suo volume è $\pi/3$.
3. Confronta tutti e due i numeri con quelli di un emisfero di raggio $1$.
:::

::: exercise exr:ccs-half-circles {level=2}
Questo esercizio trova le geodetiche di $\mathbb{H}$ dalle sue isometrie, senza la dimostrazione del @thm:ccs-hyperbolic-geodesics.

1. Dimostra che $u = 0$, $v = e^t$ risolve l'@eq:ccs-hyperbolic-geodesics.
2. Dimostra che l'inversione $z \mapsto z/\lvert z \rvert^2$ trasforma la semiretta $u = 1$ nella semicirconferenza $\lvert z - \frac12 \rvert = \frac12$, $v > 0$.
3. Un'isometria trasforma geodetiche in geodetiche. Usa questo fatto e le isometrie del @thm:ccs-hyperbolic-curvature per dimostrare che ogni semicirconferenza $(u - a)^2 + v^2 = r^2$, $v > 0$, contiene una geodetica.
:::

::: exercise exr:ccs-distance {level=2}
1. Sia $\boldsymbol{\alpha}$ una curva liscia a tratti in $\mathbb{H}$ da $(0, 1)$ a $(0, 2)$. Dimostra che la sua lunghezza è almeno $\log 2$, con uguaglianza per il segmento verticale. Quindi la distanza dei due punti è $\log 2$.
2. Trova la lunghezza dell'arco della geodetica da $(0, 1)$ a $(2, 1)$, e confrontala con la lunghezza del segmento orizzontale tra i punti.
:::

::: exercise exr:ccs-spindle-axis {level=2}
Sia $S$ una superficie regolare che contiene un punto $\mathbf{p}$ sull'asse $z$, e supponi che, vicino a $\mathbf{p}$, $S$ senza $\mathbf{p}$ sia una superficie di rotazione attorno all'asse $z$ con $K = 1$.

1. Dimostra che il piano tangente a $S$ in $\mathbf{p}$ è orizzontale. Usa le rotazioni attorno all'asse, che mandano $S$ in sé.
2. Dimostra che il profilo $\varphi = C\cos s$ del @thm:ccs-revolution ha $\lvert \varphi' \rvert \to 1$ in $\mathbf{p}$, e concludi che $C = 1$.
3. Quindi le uniche superfici di rotazione con $K = 1$ che incontrano l'asse in punti regolari sono pezzi di sfere di raggio $1$. Perché il vertice di un fuso non è un punto regolare? Confronta con la @prop:rsf-cone.
:::

::: exercise exr:ccs-angle-sum {level=2}
Sia $T$ il triangolo geodetico in $\mathbb{H}$ con vertici $A = (0, 1)$, $B = (0, 2)$ e $C = (1, 1)$.

1. Trova le geodetiche per ogni coppia di vertici.
2. Dimostra che gli angoli in $A$ e $B$ sono $\arctan 2$ e l'angolo in $C$ è $\arccos\frac45$.
3. Trova l'area di $T$ con la @prop:ccs-hyperbolic-area, e dimostra che è $\arctan\frac{7}{24}$.
:::

::: exercise exr:ccs-minding-explicit {level=3}
Questo esercizio scrive le superfici del @thm:ccs-revolution con $K = -1$ come pezzi di $\mathbb{H}$, come dice il @thm:ccs-minding.

1. Il tipo iperboloide ha metrica $ds^2 + C^2\cosh^2 s\,d\theta^2$. Sia $t = C\theta$ e $z = e^t(\tanh s + i\operatorname{sech} s)$. Dimostra che $\lvert dz \rvert^2/v^2 = ds^2 + \cosh^2 s\,dt^2$. Quindi l'applicazione $(s, \theta) \mapsto z$ è un'isometria locale in $\mathbb{H}$.
2. Descrivi le immagini dei meridiani e dei paralleli. Dimostra che l'applicazione è iniettiva per $0 \le \theta < 2\pi$, e che la dilatazione $z \mapsto e^{2\pi C}z$ fa coincidere le immagini di $\theta = 0$ e $\theta = 2\pi$.
3. Il tipo conico ha metrica $ds^2 + C^2\sinh^2 s\,d\theta^2$. Trova un'isometria locale in $\mathbb{H}$ con coordinate polari geodetiche attorno a $(0, 1)$. Per quali valori di $C$ è iniettiva su $0 \le \theta < 2\pi$?
:::

::: exercise exr:ccs-codazzi-lines {level=3}
1. Ricava l'@eq:ccs-codazzi-lines dalle equazioni di Codazzi-Mainardi del @thm:egr-codazzi con $F = f = 0$, e poi ricava l'@eq:ccs-ev-gu.
2. Verifica l'@eq:ccs-ev-gu sul toro della @fig:ccs-hilbert-lemma, con la carta di linee di curvatura $(\bar u, \bar v) = (v, u)$, in cui $\mathbf{x}_{\bar u}$ ha la direzione di $k_1 = 1$.
3. Sulla sfera unitaria, $k_1$ ha un massimo e $k_2$ un minimo in ogni punto, e $K = 1$. Quale ipotesi del @thm:ccs-hilbert-lemma non è soddisfatta?
:::

::: exercise exr:ccs-net-angles {level=3}
Sia $\mathbf{x}$ una carta come nel @thm:ccs-chebyshev, e sia $R = [u_1, u_2] \times [v_1, v_2]$ contenuta nel suo dominio. Scrivi $\theta_{ij} = \theta(u_i, v_j)$ e sia $A$ l'area di $\mathbf{x}(R)$.

1. Dimostra che gli angoli interni del quadrilatero $\mathbf{x}(R)$ nei suoi vertici $\mathbf{x}(u_1, v_1)$, $\mathbf{x}(u_2, v_1)$, $\mathbf{x}(u_2, v_2)$ e $\mathbf{x}(u_1, v_2)$ sono $\theta_{11}$, $\pi - \theta_{21}$, $\theta_{22}$ e $\pi - \theta_{12}$.
2. Usa la @prop:ccs-net-area per dimostrare che la somma dei quattro angoli è $2\pi + A$. Confronta con la somma degli angoli di un quadrilatero nel piano.
3. Usa il @thm:lgb-gauss-bonnet, il teorema di Gauss-Bonnet locale, per trovare l'integrale della curvatura geodetica lungo il bordo di $\mathbf{x}(R)$.
:::

::: exercise exr:ccs-sine-gordon-gauss {level=3}
Questo esercizio dimostra il @thm:ccs-sine-gordon dalle equazioni del triedro, senza la formula di Brioschi. Sia $\mathbf{x}$ una carta con i coefficienti dell'@eq:ccs-chebyshev-metric, $e = g = 0$ e $f = \sin\theta$.

1. Dimostra che $\mathbf{x}_{uu} \cdot \mathbf{x}_u = 0$ e $\mathbf{x}_{uu} \cdot \mathbf{x}_v = -\theta_u\sin\theta$, e ricava la formula per $\mathbf{x}_{uu}$ nell'@eq:ccs-frame. Ricava la formula per $\mathbf{N}_u$ nello stesso modo.
2. Calcola $(\mathbf{x}_{uu})_v$ e $(\mathbf{x}_{uv})_u$ nel triedro $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$. Confronta le loro componenti lungo $\mathbf{x}_v$, e dimostra che $\theta_{uv} = \sin\theta$.
:::

::: exercise exr:ccs-pseudosphere-net {level=3}
Sia $\mathbf{x}(s, \lambda)$ la carta dell'@eq:ccs-chart della pseudosfera, con $\varphi = e^{-s}$, e sia $V = e^s$.

1. I paralleli hanno curvatura normale $k_p = \psi'/\varphi$ e i meridiani $k_m = -1/k_p$. Dimostra che le curve asintotiche soddisfano $d\lambda/ds = \pm 1/\sqrt{1 - e^{-2s}}$, e che sono le curve $\lambda = c \pm \operatorname{arcosh} V$.
2. Dimostra che l'arco di una curva asintotica dal bordo al parallelo $V$ ha lunghezza $\operatorname{arcosh} V$, e che incontra il meridiano con angolo $\alpha$ tale che $\sin\alpha = 1/V$.
3. Sia $u = -\frac12(\operatorname{arcosh} V + \lambda)$ e $v = -\frac12(\operatorname{arcosh} V - \lambda)$. Dimostra che $u$ e $v$ sono lunghezze d'arco sulle due famiglie, che $u + v = -\operatorname{arcosh} V < 0$, e che l'angolo $\theta = 2\alpha$ della rete è il kink $4\arctan e^{u + v}$ dell'@ex:ccs-kink.
4. Usa il @thm:egr-bonnet-unique per dimostrare che la superficie del kink è la pseudosfera, a meno di un moto rigido.
:::

::: exercise exr:ccs-compute-net {level=3 compute=true}
Sia $\theta = \pi/2$ sulle due rette $u = 0$ e $v = 0$.

1. Dimostra che una soluzione della forma $\theta = g(uv)$ risolve l'@eq:ccs-sine-gordon quando $z g''(z) + g'(z) = \sin g(z)$, e che $g(0) = \pi/2$ impone $g'(0) = 1$.
2. Esegui `Goursat` con $a_i = b_j = \pi/2$, $h = 0.01$ e $n = 150$. Trova $\theta(1, 1)$, e il punto della diagonale $u = v$ in cui $\theta$ raggiunge $\pi$.
3. Esegui `Surface` sul quadrato $[0, 1.2]^2$. Dimostra che le immagini dei due lati sugli assi sono segmenti ad angolo retto, e spiega questo fatto con l'@eq:ccs-frame. Verifica con `Curvature` che $K$ è vicino a $-1$.
:::

::: exercise exr:ccs-lean {level=2 lean=true}
La dimostrazione della @prop:ccs-net-area termina con una disuguaglianza per quattro angoli in $(0, \pi)$, e l'@ex:ccs-kink usa la formula per $\sin\theta$ con gli angoli dimezzati. Completa la dimostrazione di tutti e due i fatti. Il lemma `Real.sin_two_mul` dice che $\sin(2x) = 2\sin x\cos x$.

```lean
example (a b c d : ℝ) (ha : 0 < a) (ha' : a < Real.pi) (hb : 0 < b) (hb' : b < Real.pi)
    (hc : 0 < c) (hc' : c < Real.pi) (hd : 0 < d) (hd' : d < Real.pi) :
    -(2 * Real.pi) < a - b - c + d ∧ a - b - c + d < 2 * Real.pi ∧
    ∀ x : ℝ, 2 * Real.sin (x / 2) * Real.cos (x / 2) = Real.sin x := by
  sorry
```

Quali ipotesi usa il limite superiore e quali il limite inferiore?
:::

::: lean exr:ccs-lean
:::

::: exercise exr:ccs-minding-source {level=4 source=minding1839}
Leggi l'articolo di Minding del 1839 [@minding1839] e le sue osservazioni sulle superfici a curvatura costante. Il suo problema è quando due superfici possono essere sviluppate l'una sull'altra, cioè quando esiste un'isometria tra loro. Dice che due superfici con la stessa curvatura costante possono essere sviluppate l'una sull'altra in infiniti modi. Spiega questa affermazione con il @thm:ccs-minding: quanti parametri liberi dà la scelta di $\bar p$ e $L$? Minding dà anche superfici di rotazione a curvatura negativa costante. Confrontale con i tre tipi del @thm:ccs-revolution.
:::

::: exercise exr:ccs-beltrami-source {level=4 source=beltrami1868}
Leggi il saggio di Beltrami del 1868 [@beltrami1868]. Usa coordinate in un disco $u^2 + v^2 < a^2$ in cui ogni geodetica è una corda, e trova l'angolo di parallelismo di Lobachevskij $\Delta$ per un punto alla distanza $\delta$ da una geodetica, con $\tan\frac{\Delta}{2} = e^{-\delta/R}$.

1. Prendi $R = 1$. In $\mathbb{H}$, sia $\gamma$ la semicirconferenza $u^2 + v^2 = 1$ e sia $P = (0, e^\delta)$ con $\delta > 0$. Dimostra che $P$ ha distanza $\delta$ da $\gamma$ lungo la verticale.
2. Trova la geodetica per $P$ che tende all'estremo $(1, 0)$ di $\gamma$, e dimostra che forma con la verticale l'angolo $\Delta$ tale che $\tan\Delta\sinh\delta = 1$. Dimostra che questa è la formula di Beltrami.
3. Beltrami dice che la superficie di rotazione della trattrice corrisponde solo a una parte del suo disco, e che ogni punto della superficie corrisponde a infiniti punti di questa parte. Spiega tutte e due le affermazioni con l'@ex:ccs-pseudosphere-map.
:::

::: exercise exr:ccs-liebmann-source {level=4 source=liebmann1899}
Liebmann chiamò il suo teorema una nuova proprietà della sfera [@liebmann1899]. Minding si era chiesto se una sfera possa essere piegata, cioè deformata attraverso una famiglia di superfici tali che due qualsiasi di loro siano isometriche.

1. Dimostra con il @thm:ccs-liebmann che una sfera di raggio $1$ non può essere piegata. Quale teorema del Capitolo 7 usa la dimostrazione?
2. Dimostra che un pezzo di sfera può essere piegato, con i fusi e i rigonfiamenti dell'@ex:ccs-spindle.
3. Dimostra con il @thm:gcv-compact-elliptic che nessuna superficie compatta ha curvatura costante $K \le 0$. Quindi le sfere sono le uniche superfici compatte a curvatura costante.
:::

::: exercise exr:ccs-hilbert-source {level=4 source=hilbert1901}
Leggi l'articolo di Hilbert del 1901 [@hilbert1901]. Dimostra che non esiste una superficie analitica nello spazio a curvatura negativa costante senza punti singolari, e dà una nuova dimostrazione del teorema di Liebmann.

1. Quali passi della dimostrazione del @thm:ccs-hilbert usano più della prima forma fondamentale? Qual è il motivo per cui il teorema non vale per superfici astratte come $\mathbb{H}$?
2. La dimostrazione del @thm:ccs-hilbert non usa serie di potenze. Quale ipotesi sulla superficie usa al posto dell'analiticità?
3. La pseudosfera ha un bordo. Dimostra che un meridiano raggiunge il bordo dopo una lunghezza finita, e concludi con il @thm:ccs-hopf-rinow che la pseudosfera non è completa. Usa le curvature principali dell'@exr:ccs-pseudosphere-net per dimostrare che nessuna superficie regolare con $K = -1$ contiene la pseudosfera e un punto del suo bordo.
:::

::: exercise exr:ccs-flat-torus-source {level=4 source=borrelli2012}
Leggi l'articolo di Borrelli, Jabrane, Lazarus e Thibert [@borrelli2012]. Il toro piatto quadrato è la superficie astratta $\mathbb{R}^2/\mathbb{Z}^2$ con $ds^2 = du^2 + dv^2$.

1. Dimostra che nessuna superficie regolare compatta in $\mathbb{R}^3$ è isometrica al toro piatto. Perché l'immersione dell'articolo non contraddice questo fatto?
2. La costruzione parte da un'applicazione breve, e ogni corrugazione aggiunge alla metrica un termine $c\,\ell^2$, dove $\ell$ è una forma lineare in $du$ e $dv$ e $c > 0$. Perché una sola corrugazione non può correggere un difetto della forma $\varepsilon(du^2 + dv^2)$, e perché gli autori corrugano in più direzioni?
3. Il riassunto dell'articolo chiama l'immersione una struttura che è insieme $C^1$ e frattale. Quali proprietà della superficie limite descrivono queste due parole?
:::
