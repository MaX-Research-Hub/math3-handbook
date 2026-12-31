---
title: Metriche conformi e curvatura
source: content/G6-riemann-surfaces/09-uniformization/07-unfm-metrics.md
source_hash: "8b634e1d"
translator: agent
reviewed_by: ""
---

Ogni modello ha un modo naturale di misurare le lunghezze, e i quozienti lo ereditano. Così ogni superficie di Riemann ha una geometria a curvatura costante. Alla fine la geometria dà il teorema di Picard sulle funzioni intere.

## Metriche conformi

::: definition def:unfm-conformal-metric (Metrica conforme)
Una **metrica conforme** $m$ su una superficie di Riemann $X$ assegna per ogni carta $z$ una funzione liscia $\lambda_z > 0$ sul dominio di $z$, tale che sull'intersezione di due carte
$$ \lambda_z = \lambda_{w} \left| \frac{dw}{dz} \right| . $$ {#eq:unfm-metric-change}
Scrivi $m = \lambda_z \, |dz|$. La *lunghezza* di un cammino liscio a tratti $\gamma$ è $\int_\gamma \lambda_z \, |dz|$, e l'*area* di un insieme $A$ è $\int_A \lambda_z^2 \, dx \, dy$.
:::

::: lean def:unfm-conformal-metric
:::

Per l'@eq:unfm-metric-change e la formula di cambio di variabili, il cui jacobiano è $|dw/dz|^2$, lunghezza e area non dipendono dalle carte. Una metrica conforme è la stessa cosa di una metrica riemanniana $\lambda_z^2 (dx^2 + dy^2)$, per cui ogni carta conserva gli angoli.

Un'applicazione localmente biolomorfa $F \colon Y \to X$ trasforma $m = \lambda_w |dw|$ nel suo pullback, la metrica $F^* m = (\lambda_w \circ F) \left| \frac{dF}{dz} \right| |dz|$ su $Y$. Un'applicazione biolomorfa $F \colon X \to X$ è un'*isometria* di $m$ se $F^* m = m$.

::: definition def:unfm-curvature (Curvatura)
La *curvatura* della metrica conforme $m = \lambda |dz|$ è la funzione
$$ K = - \frac{\Delta \log \lambda}{\lambda^2} , \qquad \Delta = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} . $$ {#eq:unfm-curvature}
:::

::: lean def:unfm-curvature
:::

La curvatura è la stessa in ogni carta, e $F^* m$ ha curvatura $K \circ F$. Infatti per una $F$ localmente biolomorfa sia $\mu = (\lambda \circ F) |F'|$. La funzione $\log |F'|$ è armonica, e $\Delta (u \circ F) = |F'|^2 (\Delta u) \circ F$ per ogni $u$ liscia. Quindi $\Delta \log \mu = |F'|^2 (\Delta \log \lambda) \circ F$, e dividiamo per $\mu^2 = |F'|^2 \, \lambda^2 \circ F$. Per un cambio di carte questo dà la prima affermazione.

## Le metriche dei modelli

::: proposition prop:unfm-hyperbolic-metric (La metrica iperbolica) {lean="none: Mathlib has the hyperbolic distance on the upper half-plane but no curvature of a conformal metric"}
Sia $m_{\mathbb{D}} = \frac{2 |dz|}{1 - |z|^2}$ su $\mathbb{D}$ e $m_H = \frac{|dz|}{\operatorname{Im} z}$ su $H$.
1. L'applicazione $C(z) = \frac{z - i}{z + i}$ da $H$ a $\mathbb{D}$ soddisfa $C^* m_{\mathbb{D}} = m_H$. Tutte e due le metriche hanno curvatura $-1$.
2. Gli automorfismi di $\mathbb{D}$ e di $H$ sono isometrie di queste metriche. Per ogni $f \colon \mathbb{D} \to \mathbb{D}$ olomorfa e ogni cammino $\gamma$, la lunghezza di $f \circ \gamma$ è al più quella di $\gamma$.
3. La lunghezza minima di un cammino da $z$ a $w$ in $\mathbb{D}$ è la distanza iperbolica $d(z, w)$ della @def:conf-hyperbolic-distance. La distanza corrispondente su $H$ è
$$ \cosh d(z, w) = 1 + \frac{|z - w|^2}{2 \operatorname{Im} z \operatorname{Im} w} . $$ {#eq:unfm-cosh}
:::

::: proof
1. Vale $C'(z) = \frac{2i}{(z + i)^2}$ e $|z + i|^2 - |z - i|^2 = 4 \operatorname{Im} z$. Quindi
$$ \frac{2 |C'(z)|}{1 - |C(z)|^2} = \frac{4}{|z + i|^2 - |z - i|^2} = \frac{1}{\operatorname{Im} z} . $$
Per $m_H$ ottieni $\Delta \log \lambda = - \frac{\partial^2}{\partial y^2} \log y = \frac{1}{y^2} = \lambda^2$, quindi $K = -1$. Un pullback non cambia la curvatura.
2. Per il lemma di Schwarz-Pick (@thm:conf-schwarz-pick), $\frac{2 |f'|}{1 - |f|^2} \leq \frac{2}{1 - |z|^2}$. Integra lungo $\gamma$. Per un automorfismo c'è uguaglianza. Per la parte 1 vale lo stesso per $H$.
3. Per la parte 2 e il @cor:conf-hyperbolic-contraction un automorfismo non cambia nessuno dei due numeri. Quindi possiamo prendere $z = 0$ e $w = r \geq 0$. Lungo un cammino da $0$ a $r$ si ha $|dz| \geq |d|z||$, quindi la sua lunghezza è almeno $\int_0^r \frac{2 \, dt}{1 - t^2} = \log \frac{1 + r}{1 - r} = d(0, r)$. Il segmento ha questa lunghezza. Per $z, w \in H$ un calcolo dà $\rho = \left| \frac{C(z) - C(w)}{1 - \overline{C(w)} C(z)} \right| = \left| \frac{z - w}{z - \bar{w}} \right|$, e $d = 2 \operatorname{artanh} \rho$ significa $\cosh d = \frac{1 + \rho^2}{1 - \rho^2}$. Ora usa $|z - \bar{w}|^2 - |z - w|^2 = 4 \operatorname{Im} z \operatorname{Im} w$.
:::

La dimostrazione mostra anche quali cammini sono minimi: i segmenti dei diametri di $\mathbb{D}$ e le loro immagini con automorfismi. I diametri interi e le loro immagini, che sono diametri o archi ortogonali alla circonferenza unitaria, sono le *geodetiche* di $\mathbb{D}$ (@fig:unfm-geodesics).

::: figure fig:unfm-geodesics {fig=g6-unfm-geodesics width=0.9}
Geodetiche. (a) In $\mathbb{D}$ sono diametri e archi che incontrano la circonferenza unitaria ad angolo retto. Le curve piene passano per un punto $a$, e quella tratteggiata non incontra il diametro per $a$. (b) In $H$ sono semicirconferenze con centro sull'asse reale e semirette verticali.
:::

::: algorithm alg:unfm-hyperbolic-distance (Distanza iperbolica)
In ingresso: punti $z$ e $w$ di $H$. In uscita: $d(z, w)$.
1. Calcola $\rho = |z - w| / |z - \bar{w}|$.
2. Restituisci $2 \operatorname{artanh} \rho$.
:::

::: lean alg:unfm-hyperbolic-distance
:::

```go file=examples/G6/uniformize/uniformize.go region=distance
// Distance returns the hyperbolic distance of two points of the upper
// half-plane.
func Distance(z, w complex128) float64 {
    rho := cmplx.Abs(z-w) / cmplx.Abs(z-cmplx.Conj(w))
    return 2 * math.Atanh(rho)
}
```

Per esempio, $d(i, 2i) = \log 2$. Per $i$ e $3 + i$ la formula @eq:unfm-cosh dà $\cosh d = 1 + \frac{9}{2} = \frac{11}{2}$ e $d = 2.3895$. I test verificano tutti e due i valori, e che l'algoritmo è d'accordo con l'@eq:unfm-cosh. Confrontano anche due punti di $\mathbb{D}$ con le loro immagini con $f(z) = z^2$, come nella @fig:unfm-pick.

::: figure fig:unfm-pick {fig=g6-unfm-pick width=0.95}
Il lemma di Schwarz-Pick per $f(z) = z^2$. (a) I punti $z = 0.2 + 0.3i$ e $w = -0.5 + 0.4i$ e la geodetica tra loro, con $d(z, w) = 1.744$. (b) Le immagini, con $d(f(z), f(w)) = 1.130$. La curva piena è la geodetica tra le immagini. La curva tratteggiata è l'immagine della geodetica di (a). Anche la sua lunghezza è al più $1.744$.
:::

::: proposition prop:unfm-area (Area iperbolica) {lean="none: Mathlib has the hyperbolic distance on the upper half-plane but no hyperbolic area measure"}
Gli elementi di area di $m_{\mathbb{D}}$ e $m_H$ sono
$$ \frac{4 \, dx \, dy}{(1 - x^2 - y^2)^2} \quad \text{e} \quad \frac{dx \, dy}{y^2} . $$ {#eq:unfm-area}
Gli automorfismi di $\mathbb{D}$ e di $H$ conservano l'area di ogni insieme. Un disco di raggio iperbolico $R$ ha area $2 \pi (\cosh R - 1)$.
:::

::: proof
Le prime formule sono la definizione $\lambda^2 \, dx \, dy$. Le isometrie conservano l'area. Quindi possiamo prendere il centro $0$ del disco in $\mathbb{D}$. È $\{ |z| < r \}$ con $R = \log \frac{1 + r}{1 - r}$, e la sua area è
$$ \int_0^r \frac{4 \cdot 2 \pi t \, dt}{(1 - t^2)^2} = 4 \pi \Big( \frac{1}{1 - r^2} - 1 \Big) = \frac{4 \pi r^2}{1 - r^2} = 2 \pi \Big( \frac{1 + r^2}{1 - r^2} - 1 \Big) = 2 \pi (\cosh R - 1) . $$
:::

Nel piano l'area è $\pi R^2$. L'area iperbolica è maggiore, e cresce come $\pi e^R$.

## Una metrica su ogni superficie

::: theorem thm:unfm-curvature-metric (Metriche a curvatura costante) {lean="none: the proof uses the uniformization theorem and the curvature of the hyperbolic metric, which Mathlib does not have"}
Sia $X$ una superficie di Riemann e $\pi \colon M \to X$ il suo rivestimento da un modello.
1. $X$ ha una metrica conforme a curvatura costante $K$, con $K = 1$ se $M = \mathbb{P}^1$, $K = 0$ se $M = \mathbb{C}$, e $K = -1$ se $M = \mathbb{D}$.
2. Se $X$ è iperbolica, esiste esattamente una metrica conforme $m$ su $X$ con $\pi^* m = m_{\mathbb{D}}$. Non dipende dalla scelta di $\pi$, e ogni automorfismo di $X$ è un'isometria di questa metrica.
:::

::: proof
1. Su $M$ prendi la metrica $m_M$ data da $\frac{2 |dz|}{1 + |z|^2}$ su $\mathbb{P}^1$, $|dz|$ su $\mathbb{C}$, e $m_{\mathbb{D}}$ su $\mathbb{D}$. La prima è una metrica anche in $\infty$: con $w = 1/z$ si ha $|dz| = |dw|/|w|^2$, e la formula diventa $\frac{2 |dw|}{1 + |w|^2}$. Da $\Delta \log(1 + x^2 + y^2) = \frac{4}{(1 + x^2 + y^2)^2}$ ottieni $K = 1$. Nel secondo caso $K = 0$. La terza è la @prop:unfm-hyperbolic-metric. Il gruppo $\Gamma$ è formato da isometrie di $m_M$: su $\mathbb{P}^1$ è banale, su $\mathbb{C}$ è formato da traslazioni, e su $\mathbb{D}$ tutti gli automorfismi sono isometrie.

   Su un foglio $V$ sopra un insieme connesso uniformemente rivestito $U$ sia $m = ((\pi|_V)^{-1})^* m_M$. Un altro foglio sopra $U$ è $gV$ con $g \in \Gamma$, e dà la stessa metrica, poiché $g^* m_M = m_M$. Quindi $m$ è ben definita su $X$, con $\pi^* m = m_M$, e ha la curvatura di $m_M$.
2. La condizione $\pi^* m = m_{\mathbb{D}}$ determina $m$ su ogni $U$. Un'altra applicazione di rivestimento è $\pi \circ g$ con $g \in \operatorname{Aut}(\mathbb{D})$, e $(\pi \circ g)^* m = g^* m_{\mathbb{D}} = m_{\mathbb{D}}$. Se $F$ è un automorfismo di $X$, allora $F \circ \pi$ è un'altra applicazione di rivestimento, quindi $\pi^* (F^* m) = (F \circ \pi)^* m = m_{\mathbb{D}}$, e $F^* m = m$.
:::

La metrica della parte 2 è la *metrica iperbolica* di $X$. Quindi una superficie compatta di genere $g \geq 2$ ha una metrica conforme con $K = -1$. La Sezione 10.5 calcola la sua area a partire da un poligono e trova $2 \pi (2g - 2)$, che dipende solo da $g$.

## Il teorema di Picard

::: theorem thm:unfm-picard (Piccolo teorema di Picard) {lean="none: Mathlib has no little theorem of Picard, and the proof in the book uses the uniformization theorem"}
Sia $f \colon \mathbb{C} \to \mathbb{C}$ una funzione intera, e siano $a \neq b$ due numeri che $f$ non assume. Allora $f$ è costante.
:::

::: proof
L'applicazione $z \mapsto \frac{z - a}{b - a}$ manda $a$ in $0$ e $b$ in $1$. Quindi possiamo supporre che $a = 0$ e $b = 1$. Allora $f$ è un'applicazione olomorfa da $\mathbb{C}$ a $X = \mathbb{C} \setminus \{ 0, 1 \}$. Per la @prop:unfm-list esiste un'applicazione di rivestimento olomorfa $\pi \colon \mathbb{D} \to X$. Poiché $\mathbb{C}$ è semplicemente connessa, $f$ ha un sollevamento continuo $\tilde{f} \colon \mathbb{C} \to \mathbb{D}$ con $\pi \circ \tilde{f} = f$ (@cor:covr-simply-connected-lift). Per il @lem:unfm-cover il sollevamento è olomorfo. È una funzione intera limitata, quindi è costante (@thm:cif-liouville), e lo è anche $f = \pi \circ \tilde{f}$.
:::

La funzione $e^z$ non assume il valore $0$, quindi servono due valori. La dimostrazione usa solo che $X$ è iperbolica: ogni applicazione olomorfa da $\mathbb{C}$ a una superficie di Riemann iperbolica è costante. Per esempio, nessuna coppia di funzioni intere non costanti $x(t)$, $y(t)$ soddisfa $y^2 = x^5 - 1$. La @fig:unfm-picard mostra il rivestimento di $\mathbb{C} \setminus \{ 0, 1 \}$.

::: figure fig:unfm-picard {fig=g6-unfm-picard width=0.95}
Il rivestimento di $\mathbb{C} \setminus \{ 0, 1 \}$ con il disco. (a) Triangoli geodetici con vertici sulla circonferenza unitaria. Ogni triangolo ombreggiato va sul semipiano superiore, e ogni triangolo bianco sul semipiano inferiore. Sono disegnati solo i triangoli più grandi. (b) Il piano privato di $0$ e $1$. I tre lati di un triangolo vanno ai tre intervalli dell'asse reale. Le etichette ai vertici del triangolo centrale sono i limiti dell'applicazione lì.
:::

::: check chk:unfm-metrics
1. Trova la curvatura della metrica $\frac{4 |dz|}{1 - |z|^2}$ su $\mathbb{D}$.
2. Calcola $d(i, 1 + 2i)$ in $H$.
3. Siano $f$ e $g$ funzioni intere con $e^f + e^g = 1$. Dimostra che tutte e due sono costanti.
:::
