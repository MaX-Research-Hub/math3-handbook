---
title: Funzione di Green
source: content/G6-riemann-surfaces/09-uniformization/04-unfm-green.md
source_hash: "8a299b3f"
translator: agent
reviewed_by: ""
---

Questa sezione stabilisce su quali superfici esiste il potenziale di una carica puntiforme. La risposta dipende dalla superficie all'infinito, non dalla posizione della carica. Quando questo potenziale non esiste, le funzioni olomorfe limitate sono costanti.

## Funzione di Green e disco

Sia $X$ una superficie di Riemann, $p \in X$, e $z$ una carta con $z(p) = 0$. Una funzione armonica $h$ su $X \setminus \{ p \}$ ha un *polo logaritmico* in $p$ se $h + \log |z|$ si estende a una funzione armonica in un intorno di $p$. Per un'altra carta $z'$ con $z'(p) = 0$ il quoziente $z'/z$ è olomorfo e non nullo vicino a $p$, quindi $\log |z'| - \log |z|$ è armonica lì. La proprietà non dipende dalla carta.

::: definition def:unfm-green (Funzione di Green)
La **funzione di Green di una superficie di Riemann** $X$ con polo $p$ è la più piccola funzione armonica positiva $G_p$ su $X \setminus \{ p \}$ con un polo logaritmico in $p$. Cioè, $G_p > 0$, e $G_p \leq h$ per ogni funzione armonica positiva $h$ su $X \setminus \{ p \}$ con un polo logaritmico in $p$.
:::

::: lean def:unfm-green
:::

Esiste al più una funzione di questo tipo, e può non essercene nessuna. Per definizione un'applicazione biolomorfa $F \colon X \to Y$ trasporta una funzione di Green nell'altra, $G_{F(p)} \circ F = G_p$.

::: proposition prop:unfm-green-disc (Funzione di Green del disco) {lean="none: Mathlib has no Green function of a domain or of a Riemann surface"}
Sia $a \in \mathbb{D}$. La funzione di Green di $\mathbb{D}$ con polo $a$ è
$$ G_a(z) = - \log \left| \frac{z - a}{1 - \bar{a} z} \right| . $$ {#eq:unfm-green-disc}
:::

::: proof
L'applicazione $\varphi(z) = \frac{z - a}{1 - \bar{a} z}$ è un automorfismo di $\mathbb{D}$ con $\varphi(a) = 0$ (@thm:conf-disc-automorphisms). Quindi $G_a$ è positiva e armonica tranne che in $a$, con un polo logaritmico in $a$. Sia $h$ un'altra funzione di questo tipo e $\varepsilon > 0$. La funzione $G_a - (1 + \varepsilon) h$ tende a $- \infty$ in $a$. Poiché $G_a(z) \to 0$ per $|z| \to 1$ e $h > 0$, il suo $\limsup$ in ogni punto della circonferenza unitaria è al più $0$. Per il principio di confronto su $\mathbb{D} \setminus \{ a \} \subset \mathbb{C}$, $G_a \leq (1 + \varepsilon) h$. Sia $\varepsilon \to 0$.
:::

La @fig:unfm-green-disc mostra le curve di livello per il disco e per una corona circolare. Sulla corona non esiste una formula semplice, ma il teorema di questa sezione mostra che la funzione esiste.

::: figure fig:unfm-green-disc {fig=g6-unfm-green-disc width=0.95}
Curve di livello delle funzioni di Green, per i valori $0.1$, $0.25$, $0.5$, $1$ e $2$. (a) Il disco unitario con polo $0$. Le curve sono circonferenze. (b) La corona $\frac{1}{4} < |z| < 1$ con polo $0.6$. Ognuna di queste curve gira attorno al polo e non attorno al buco.
:::

## Funzioni di taglio piccole

Per vedere se $G_p$ esiste, cerchiamo di portare a $0$ una funzione con poca energia. Per una funzione reale liscia $\chi$ con supporto compatto, $\| d\chi \|^2 = \int_X d\chi \wedge \star d\chi$ è il suo integrale di Dirichlet (@def:sdf-inner-product). Diciamo che $X$ *ha funzioni di taglio piccole* se per ogni compatto $K \subset X$ e ogni $\varepsilon > 0$ esiste una funzione liscia $\chi \colon X \to [0, 1]$ con supporto compatto, $\chi = 1$ su $K$ e $\| d\chi \| < \varepsilon$. Una superficie compatta ha funzioni di taglio piccole, dato che si può prendere $\chi = 1$.

Fissa una funzione liscia crescente $\beta \colon \mathbb{R} \to [0, 1]$ con $\beta(t) = 0$ per $t \leq \frac{1}{8}$ e $\beta(t) = 1$ per $t \geq \frac{1}{2}$ (@lem:pou-step), e sia $c$ il massimo di $\beta'$.

::: proposition prop:unfm-compact-no-green (Superfici compatte con un numero finito di punti rimossi) {lean="none: the proof needs cutoff functions with small Dirichlet energy around each removed point, and Mathlib has no Dirichlet energy on a surface"}
Sia $Y$ una superficie di Riemann compatta ed $E \subset Y$ un insieme finito, anche vuoto. Allora $Y \setminus E$ ha funzioni di taglio piccole.
:::

::: proof
Scegli carte $z_e$ centrate nei punti $e \in E$, con immagini che contengono il disco unitario chiuso, tali che gli insiemi $\{ |z_e| \leq 1 \}$ siano disgiunti. Per $0 < \delta < 1$ sia
$$ \chi_\delta = 1 - \beta \Big( \frac{\log |z_e|}{\log \delta} \Big) \ \text{ per } 0 < |z_e| \leq 1 , \qquad \chi_\delta = 1 \ \text{ altrove} . $$ {#eq:unfm-log-cutoff}
È uguale a $1$ per $|z_e| \geq \delta^{1/8}$ e a $0$ per $|z_e| \leq \delta^{1/2}$. Quindi è liscia, il suo supporto è compatto, ed è uguale a $1$ su un dato compatto di $Y \setminus E$ se $\delta$ è piccolo. In coordinate polari,
$$ \| d\chi_\delta \|^2 \leq \sum_{e \in E} \int_{\delta}^{1} \frac{c^2}{(\log \delta)^2} \cdot \frac{1}{\rho^2} \, 2 \pi \rho \, d\rho = \frac{2 \pi c^2 \, |E|}{|\log \delta|} , $$
che tende a $0$ per $\delta \to 0$.
:::

Quindi $\mathbb{P}^1$, $\mathbb{C}$, $\mathbb{C} \setminus \{ 0, 1 \}$ e ogni toro hanno funzioni di taglio piccole.

::: lemma lem:unfm-liouville (Le funzioni limitate sono costanti) {lean="none: the proof integrates by parts with cutoff functions on the surface, and Mathlib has no integration by parts on a manifold"}
Sia $X$ con funzioni di taglio piccole. Sia $S$ una funzione reale liscia e limitata su $X$ con $\Delta S \geq 0$ in ogni carta. Allora $S$ è costante. In particolare, ogni funzione olomorfa limitata su $X$ è costante.
:::

::: proof
In una carta $d \star dS = \Delta S \, dx \wedge dy$. Sia $|S| \leq M$, e sia $\chi$ una funzione liscia con supporto compatto e valori in $[0, 1]$. La forma $\chi^2 (S + M) \star dS$ ha supporto compatto, quindi per il teorema di Stokes (@thm:stk-stokes)
$$ 0 = \int_X \chi^2 \, dS \wedge \star dS + \int_X 2 \chi (S + M) \, d\chi \wedge \star dS + \int_X \chi^2 (S + M) \, d \star dS . $$
L'ultimo integrale non è negativo. Quindi per la disuguaglianza di Cauchy-Schwarz
$$ \| \chi \, dS \|^2 \leq 4 M \, \| d\chi \| \, \| \chi \, dS \| , \qquad \text{cioè} \quad \| \chi \, dS \| \leq 4 M \| d\chi \| . $$
Sia $K$ un compatto. Con $\chi = 1$ su $K$ e $\| d\chi \| < \varepsilon$ otteniamo $\int_K dS \wedge \star dS \leq (4 M \varepsilon)^2$ per ogni $\varepsilon > 0$. Quindi $dS = 0$ su ogni $K$. Per una funzione olomorfa si applica questo alla sua parte reale e alla sua parte immaginaria, che sono armoniche.
:::

## Il teorema

::: theorem thm:unfm-green (Esistenza della funzione di Green) {lean="none: the proof uses the method of Perron, the potentials of discs and the lemma that bounded harmonic functions are constant, which Mathlib does not have"}
Sia $X$ una superficie di Riemann e $p \in X$. Allora $X$ ha una funzione di Green con polo $p$ se e solo se $X$ non ha funzioni di taglio piccole. Quindi se la funzione di Green esiste per un polo, esiste per ogni polo. Sia $\mathcal{F}_p$ l'insieme di tutte le funzioni subarmoniche $v \geq 0$ su $X \setminus \{ p \}$ che sono $0$ fuori da un compatto di $X$ e per cui $v + \log |z|$ è limitata superiormente vicino a $p$. È una famiglia di Perron, e se $G_p$ esiste, è l'inviluppo di $\mathcal{F}_p$.
:::

La seconda condizione su $v$ tiene la famiglia lontana dal bordo, e la terza limita la carica in $p$.

::: proof
*Le funzioni di taglio piccole escludono la funzione di Green.* Supponi che $X$ abbia funzioni di taglio piccole, e sia $h$ una funzione armonica positiva su $X \setminus \{ p \}$ con un polo logaritmico in $p$. Allora $S = e^{- 2h}$, con $S(p) = 0$, è una funzione liscia su $X$, poiché vicino a $p$ è $|z|^2 e^{-2k}$ con una funzione armonica $k$. Inoltre $0 \leq S \leq 1$. Da $dS = - 2 e^{-2h} \, dh$ e $d \star dh = 0$ si ottiene
$$ d \star dS = 4 e^{- 2h} \, dh \wedge \star dh $$
tranne che in $p$. Quindi $\Delta S \geq 0$, anche in $p$ per continuità. Per il @lem:unfm-liouville, $S = S(p) = 0$, il che è impossibile.

*Il contesto per la viceversa.* Supponi che $X$ non abbia funzioni di taglio piccole. Allora $X$ non è compatta. Supponi che l'immagine della carta $z$ contenga $\{ |z| \leq R \}$. Fissa $r < r' < R$, sia $D = \{ |z| \leq r \}$, e prendi un'esaustione $(\Omega_n)$ e $\omega = \lim \omega_{\Omega_n}$ come nell'@eq:unfm-omega.

*Affermazione: $\omega < 1$ su $X \setminus D$.* L'insieme $X \setminus D$ è connesso, come nella dimostrazione del @lem:unfm-potential. Quindi per la @prop:unfm-maximum l'affermazione vale a meno che $\omega = 1$ ovunque. Supponi che $\omega = 1$. Costruiamo funzioni di taglio piccole. Scegli $r < r_1 < r_2 < R$, un compatto $K$, e $0 < \varepsilon < \frac{1}{2}$. La convergenza è uniforme sui sottoinsiemi compatti di $X \setminus \operatorname{int} D$. Quindi esiste un $\Omega = \Omega_n$ che contiene $K$, tale che $w = \omega_\Omega$ soddisfa $w \geq 1 - \varepsilon$ su $K \setminus D$ e per $r \leq |z| \leq r_2$. Poni
$$ \chi = 1 \text{ su } D , \qquad \chi = \beta(w) \text{ su } \Omega \setminus D , \qquad \chi = 0 \text{ su } X \setminus \Omega . $$
Allora $\chi = 1$ su $K$ e per $|z| \leq r_2$, e $\chi = 0$ vicino a $\partial \Omega$, dove $w$ tende a $0$. Quindi $\chi$ è liscia con supporto compatto.

Sia $\varphi \colon X \to [0, 1]$ liscia, $0$ per $|z| \leq r_1$ e $1$ fuori da $\{ |z| < r_2 \}$, e sia $\mathrm{B}(t) = \int_0^t \beta'(s)^2 \, ds$. Allora $\mathrm{B}(t) = 0$ per $t \leq \frac{1}{8}$, e $\mathrm{B}(t) = \mathrm{B}(1) \leq c^2$ per $t \geq \frac{1}{2}$. Dove $\varphi \neq 1$ su $\Omega \setminus D$ si ha $\beta'(w) = 0$. La forma $\varphi \, \mathrm{B}(w) \star dw$ ha supporto compatto in $\Omega \setminus D$, e $d \star dw = 0$. Per il teorema di Stokes
$$ \| d\chi \|^2 = \int \varphi \, \beta'(w)^2 \, dw \wedge \star dw = - \int \mathrm{B}(w) \, d\varphi \wedge \star dw = - \mathrm{B}(1) \int d\varphi \wedge \star dw , $$
poiché $w \geq \frac{1}{2}$ sul supporto di $d\varphi$. Ora $d\varphi \wedge \star dw = d(w - 1) \wedge \star d\varphi$, e ancora per il teorema di Stokes
$$ \| d\chi \|^2 = \mathrm{B}(1) \int (w - 1) \, d \star d\varphi \leq c^2 \varepsilon \int_{r_1 \leq |z| \leq r_2} |\Delta \varphi| \, dx \, dy . $$ {#eq:unfm-cutoff-energy}
La scelta di $\varphi$ dipende solo da $r_1$ e $r_2$, non da $K$ ed $\varepsilon$. Quindi $\| d\chi \|$ è piccola quanto si vuole, e $X$ ha funzioni di taglio piccole: contraddizione.

*Una maggiorazione per la famiglia.* Sia $q$ il massimo di $\omega$ sulla circonferenza $|z| = r'$. Per l'affermazione $q < 1$. Sia $v \in \mathcal{F}_p$, sia $M$ il suo massimo sulla circonferenza $|z| = r$, e sia $\Omega = \Omega_n$ che contiene un compatto fuori dal quale $v = 0$. Per il principio di confronto su $\Omega \setminus D$, $v \leq M \omega_\Omega \leq M \omega$ lì. Quindi $v \leq M q$ per $|z| = r'$. Per ogni $\eta > 0$ la funzione $v + \log |z| + \eta \log(|z|/r')$ è subarmonica per $0 < |z| < r'$. Tende a $- \infty$ in $p$, ed è al più $M q + \log r'$ per $|z| = r'$. Per il principio di confronto, con $\eta \to 0$,
$$ v + \log |z| \leq M q + \log r' \qquad (0 < |z| \leq r') . $$ {#eq:unfm-green-bound}
In un punto con $|z| = r$ e $v = M$ questo dà $M + \log r \leq M q + \log r'$, quindi
$$ M \leq M_0 = \frac{\log(r'/r)}{1 - q} . $$

*L'inviluppo.* L'insieme $\mathcal{F}_p$ è una famiglia di Perron sull'insieme connesso $X \setminus \{ p \}$. Per l'ultima maggiorazione il suo inviluppo $G$ è finito su $|z| = r$, quindi è armonica per il @thm:unfm-perron. La funzione $\max(0, \log(R/|z|))$, prolungata con $0$, appartiene a $\mathcal{F}_p$. Con l'@eq:unfm-green-bound ottieni $\log R \leq G + \log |z| \leq M_0 q + \log r'$ vicino a $p$. Quindi $k = G + \log |z|$ è limitata e armonica per $0 < |z| < r$. Sia $k_1$ la funzione armonica su $|z| < r$ con gli stessi valori sulla circonferenza. Per $\eta > 0$ il principio di confronto dà $|k - k_1| \leq - \eta \log(|z|/r)$, quindi $k = k_1$, e $G$ ha un polo logaritmico in $p$. Vale $G \geq 0$, e $G$ non è costante, quindi $G > 0$ per la @prop:unfm-maximum.

*La funzione più piccola.* Sia $h$ una funzione armonica positiva su $X \setminus \{ p \}$ con un polo logaritmico in $p$, sia $v \in \mathcal{F}_p$ e $\eta > 0$. La funzione $v - (1 + \eta) h$ tende a $- \infty$ in $p$, ed è negativa fuori da un compatto. Per il principio di confronto su $\Omega_n \setminus \{ p \}$ per $n$ abbastanza grande, è al più $0$. Con $\eta \to 0$ ottieni $v \leq h$. Quindi $G \leq h$, e $G = G_p$.
:::

Per la @prop:unfm-compact-no-green una superficie compatta non ha funzione di Green, e $\mathbb{C}$ e $\mathbb{C} \setminus \{ 0, 1 \}$ non ne hanno nessuna. Molti libri chiamano $X$ iperbolica quando ha una funzione di Green, e parabolica quando non è compatta e non ne ha nessuna. Non usiamo queste parole qui. In questo volume *iperbolica* significa che $X$ è ricoperta dal disco, e la Sezione 9.6 mostra che $\mathbb{C} \setminus \{ 0, 1 \}$ è iperbolica in questo senso.

::: check chk:unfm-green
1. Trova la funzione di Green di $H$ con polo $i$.
2. Dimostra dall'@eq:unfm-green-disc che $G_a(b) = G_b(a)$.
3. Sia $X \subset \mathbb{C}$ una regione limitata. Dimostra che $X$ ha una funzione di Green, senza calcolarla.
:::
