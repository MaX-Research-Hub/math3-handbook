---
title: Soluzioni
source: content/G4-manifolds/04-partitions-whitney/solutions.md
source_hash: "9b7ccc82"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pou-bumps
1. Con $p_2(s) = s^4 - 2s^3$ e $p_2'(s) = 4s^3 - 6s^2$, la regola del @lem:pou-flat dà $p_3(s) = s^2 (s^4 - 6s^3 + 6s^2) = s^6 - 6s^5 + 6s^4$, di grado $6$.
2. Il fattore $h(2t + 1)$ vale $0$ per $t \le -1/2$ e $1$ per $t \ge 0$. Il fattore $h(1 - 2t)$ vale $1$ per $t \le 0$ e $0$ per $t \ge 1/2$. Quindi il prodotto è liscio, vale $0$ fuori da $(-1/2, 1/2)$ e vale $h(1)^2 = 1$ in $t = 0$. Per $t \ne 0$ un fattore è minore di $1$, poiché $h(s) < 1$ per $s < 1$. Quindi il prodotto vale $1$ solo in $t = 0$.
3. La funzione vale $1$ dove $\lVert \mathbf{x} \rVert \le 1$, quindi è costante vicino a $\mathbf{0}$. Lontano da $\mathbf{0}$ la norma è liscia, e lo è anche la composizione.
:::

::: answer chk:pou-partitions
1. Prendi $\psi_2(x) = h(x + 1/2)$ e $\psi_1(x) = 1 - \psi_2(x) = h(1/2 - x)$, dato che $h(t) + h(1 - t) = 1$. Allora $\operatorname{supp} \psi_1 = (-\infty, 1/2] \subseteq U_1$ e $\operatorname{supp} \psi_2 = [-1/2, \infty) \subseteq U_2$. La scelta $\psi_2(x) = h\big( (x + 1)/2 \big)$ non funziona: il suo supporto $[-1, \infty)$ non è contenuto in $U_2$.
2. Prendi i dischi chiusi $K_j = \{ \lVert \mathbf{x} \rVert \le 1 - 1/(j + 1) \}$. Ognuno è compatto, $K_j$ è contenuto nel disco aperto di raggio $1 - 1/(j + 2)$, che è contenuto in $\operatorname{int} K_{j+1}$, e l'unione è il disco aperto.
3. Una funzione con supporto in $\{ (1, 0) \}$ è $0$ fuori da questo punto, quindi è $0$ ovunque per continuità. Allora l'altra funzione vale $1$ in $(1, 0)$, quindi il suo supporto contiene $(1, 0)$ e non è contenuto nell'arco. L'insieme $\{ (1, 0) \}$ non è aperto, quindi questo ricoprimento non è un ricoprimento aperto.
:::

::: answer chk:pou-uses
1. Prendi $\psi(x) = h(3 - 2\lvert x \rvert)$. Vale $1$ per $\lvert x \rvert \le 1$ e $0$ per $\lvert x \rvert \ge 3/2$, ed è liscia perché è costante vicino a $0$. Il suo supporto $[-3/2, 3/2]$ è contenuto in $(-2, 2)$. La funzione $h(2 - \lvert x \rvert)$ ha supporto $[-2, 2]$, che non è contenuto in $(-2, 2)$.
2. La prima è una funzione di esaustione: $f(x, y) \le c$ dà $\lvert x \rvert \le \sqrt{c}$ e $\lvert y \rvert \le c^{1/4}$, quindi il sottolivello è chiuso e limitato. La seconda non lo è: $\{ x^2 \le 1 \}$ è la striscia $\lvert x \rvert \le 1$, che non è limitata.
3. Se $f \le c$ su $M$, allora $M = f^{-1}\big( (-\infty, c] \big)$ è compatto.
:::

::: answer chk:pou-sard
1. Sia $A = \{ \mathbf{a}_1, \mathbf{a}_2, \dots \}$. Dato $\varepsilon > 0$, prendi un cubo chiuso centrato in $\mathbf{a}_j$ di volume $\varepsilon / 2^{j+1}$. I cubi coprono $A$ e la somma dei loro volumi è $\varepsilon / 2 < \varepsilon$.
2. $f'(x) = 3x^2 - 3$ si annulla in $x = \pm 1$, e $f(1) = -2$, $f(-1) = 2$. I valori critici sono $\pm 2$.
3. Tutti i punti sono critici e l'unico valore critico è la costante $c$. L'insieme $\{ c \}$ ha misura nulla, come afferma il @thm:pou-sard. Il teorema di Sard riguarda i valori critici, non i punti critici.
:::

::: answer chk:pou-whitney
1. Qui $n = 1$ e $k = 2$, quindi l'applicazione ha valori in $\mathbb{R}^4$. Le carte sono $\varphi_N(x, y) = x/(1 - y)$ e $\varphi_S(x, y) = x/(1 + y)$. Con $V_N = \{ y < 1/2 \}$ e $V_S = \{ y > -1/2 \}$ si prendono $\rho_N = h(3 - 4y)$ e $\rho_S = h(3 + 4y)$. Allora $F = (\rho_N \varphi_N, \ \rho_S \varphi_S, \ \rho_N, \ \rho_S)$, dove $\rho_N \varphi_N$ si legge come $0$ al polo nord.
2. La proiezione lungo un versore $\mathbf{a} = (a_1, a_2, a_3)$ su $\mathbf{a}^\perp$ ha nucleo $\mathbb{R}\mathbf{a}$. Se $a_3 \ne 0$, il nucleo incontra il piano $z = 0$ solo in $\mathbf{0}$, quindi la proiezione è iniettiva su questo piano ed è un embedding della circonferenza. Se $a_3 = 0$, la circonferenza va in un segmento: l'applicazione è due a uno e non è un'immersione nei due punti dove la tangente è $\pm \mathbf{a}$. Quindi le proiezioni iniettive e le immersioni coincidono, quelle con $a_3 \ne 0$.
3. $G(1, 0, 0) = (1, 0, 0, 0)$, $G(0, 1, 0) = (-1, 0, 0, 0)$ e $G(0, 0, 1) = \mathbf{0}$.
:::

::: answer chk:pou-transversality
1. La prima incontra l'asse $x$ in $t = 0$ e $t = \pm 1$, con le velocità $(1, -1)$ e $(1, 2)$. Queste non stanno sull'asse, quindi insieme all'asse generano $\mathbb{R}^2$ e l'applicazione è trasversale. La parabola incontra l'asse in $t = 0$ con la velocità $(1, 0)$, che appartiene all'asse. Quindi non è trasversale.
2. $S^2 \cap Z = \{ (0, 0, \pm 1) \}$. In questi punti $T S^2$ è il piano $xy$ e $TZ$ è l'asse $z$, e la loro somma è $\mathbb{R}^3$.
3. Quando sono distinti. Due piani distinti per $\mathbf{0}$ generano $\mathbb{R}^3$, mentre un piano sommato a se stesso dà solo il piano.
:::

::: answer chk:pou-degree-mod-2
1. L'applicazione antipodale è un diffeomorfismo, quindi ogni valore è regolare con una sola controimmagine, e $\deg_2 = 1$.
2. Le soluzioni di $2\theta \equiv \pi \pmod{2\pi}$ sono $\theta = \pi/2$ e $\theta = 3\pi/2$. Sono due, un numero pari, in accordo con $\deg_2 = 0$.
3. Tutte e due fissano $\mathbf{0}$. Una rotazione di un angolo che non è multiplo di $2\pi$ non fissa alcun altro punto.
:::

::: answer chk:pou-link-g3
1. Ha $4$ vertici, $6$ spigoli e $4$ triangoli, quindi $V - E + F = 2$.
2. Ogni triangolo ha $3$ spigoli e ogni spigolo appartiene a $2$ triangoli, quindi $E = 3F/2 = 27$. Oppure conta $9$ spigoli orizzontali, $9$ verticali e $9$ diagonali della griglia.
3. Sì. L'applicazione $t$ è un omeomorfismo, poiché la sua inversa manda un punto della circonferenza nel punto in cui il raggio passante per esso incontra il quadrato. Sul lato $x = 1$, $t(1, s) = (1, s)/\sqrt{1 + s^2}$ si estende all'intera retta $x = 1$ e la sua velocità non è $\mathbf{0}$: il suo angolo è $\arctan s$, con derivata $1/(1 + s^2) > 0$. Gli altri lati si trattano per simmetria.
:::

## Esercizi

::: solution exr:pou-flat-bump
Il prodotto di due funzioni lisce è liscio. Per $0 < t < 1$ tutti e due i fattori sono positivi, e
$$ f(t) = \exp\Big( -\frac{1}{t} - \frac{1}{1 - t} \Big) = \exp\Big( -\frac{1}{t(1 - t)} \Big) . $$
Fuori da $(0, 1)$ un fattore è $0$. L'esponente è massimo dove $t(1 - t)$ è massimo, cioè in $t = 1/2$. Quindi il valore massimo è $f(1/2) = e^{-4} \approx 0.0183$.
:::

::: solution exr:pou-line-partition
La funzione $S$ è liscia e crescente, $0$ per $x \le -1/4$ e $1$ per $x \ge 1/4$. Quindi $\psi_k \ge 0$. Se $x \le k - 3/4$, tutti e due i termini di $\psi_k(x)$ sono $0$, e se $x \ge k + 3/4$, tutti e due sono $1$. Quindi $\operatorname{supp} \psi_k \subseteq [k - 3/4, k + 3/4] \subseteq U_k$. Ogni punto appartiene ad al più due di questi intervalli, quindi la famiglia è localmente finita. Per $x$ fisso e $N$ sufficientemente grande, la somma è telescopica:
$$ \sum_{k = -N}^{N} \psi_k(x) = S(x + N + 1/2) - S(x - N - 1/2) = 1 - 0 = 1 . $$
La funzione $\psi_k$ vale $1$ quando $S(x - k + 1/2) = 1$ e $S(x - k - 1/2) = 0$, cioè su $[k - 1/4, k + 1/4]$.
:::

::: solution exr:pou-cube-map
Nell'angolo, $F$ è $\theta \mapsto 3\theta$. Le controimmagini di $w = e^{i\phi}$ sono $e^{i(\phi + 2\pi j)/3}$ per $j = 0, 1, 2$. La derivata è $3 \ne 0$, quindi ogni punto è regolare. Quindi $\deg_2 F = 1$ e il conteggio con segno è $3$. L'applicazione $G$ è $\theta \mapsto -3\theta$. Le controimmagini di $w$ sono $e^{-i(\phi + 2\pi j)/3}$, di nuovo tre e regolari, ma ognuna con segno $-1$. Quindi $\deg_2 G = 1$ e il conteggio con segno è $-3$.
:::

::: solution exr:pou-height-squared
Il differenziale di $f$ in $\mathbf{p}$ è la restrizione dell'applicazione $\mathbf{v} \mapsto 2z v_3$ a $T_{\mathbf{p}}S^2 = \mathbf{p}^\perp$. È $0$ quando $z = 0$, e per $z \ne 0$ è $0$ quando $\mathbf{p}^\perp$ è il piano $xy$, cioè ai poli. Quindi i punti critici sono l'equatore e i due poli, e i valori critici sono $0$ e $1$.

Per $c < 0$ e $c > 1$ l'insieme di livello è vuoto. Per $c = 0$ è l'equatore. Per $0 < c < 1$ sono le due circonferenze $z = \pm \sqrt{c}$, un insieme di livello regolare. Per $c = 1$ sono i due poli. Tutti e cinque gli insiemi sono sottovarietà lisce. Il teorema sull'insieme di livello regolare dà il caso $0 < c < 1$ soltanto; per $c = 1$ l'insieme ha dimensione $0$, non $1$, e per $c = 0$ nessun teorema predice la circonferenza.
:::

::: solution exr:pou-graph-null
Sia $\varepsilon > 0$. Poiché $f$ è uniformemente continua, esiste un intero $N \ge 1/\varepsilon$ tale che $\lvert f(x) - f(y) \rvert \le \varepsilon$ quando $\lvert x - y \rvert \le 1/N$. Su ogni intervallo $[j/N, (j + 1)/N]$ il grafico è contenuto in un rettangolo di larghezza $1/N$ e altezza $2\varepsilon$. Questo rettangolo è coperto da $2\varepsilon N + 2$ quadrati chiusi di lato $1/N$. Quindi il grafico è coperto da quadrati di area totale al più $N (2\varepsilon N + 2)/N^2 = 2\varepsilon + 2/N \le 4\varepsilon$. Per una funzione su $\mathbb{R}$, il grafico è unione dei grafici sugli intervalli $[k, k + 1]$, $k \in \mathbb{Z}$, e un'unione numerabile di insiemi di misura nulla ha misura nulla.
:::

::: solution exr:pou-proper-maps
L'applicazione $x \mapsto x^2$ è propria: la controimmagine di un insieme compatto $K \subseteq [-c, c]$ è chiusa e contenuta in $[-\sqrt{c}, \sqrt{c}]$. È una funzione di esaustione, per la stessa limitatezza. L'applicazione $x \mapsto e^x$ non è propria, poiché la controimmagine di $[0, 1]$ è $(-\infty, 0]$, e per lo stesso motivo non è una funzione di esaustione. L'inclusione di $S^1$ è propria, poiché $K \cap S^1$ è un sottoinsieme chiuso del compatto $S^1$. La proiezione non è propria, poiché la controimmagine di $\{ 0 \}$ è l'asse $y$.

Una funzione di esaustione $f \colon M \to \mathbb{R}$ è sempre propria, poiché $f^{-1}([a, b])$ è un sottoinsieme chiuso del compatto $f^{-1}\big( (-\infty, b] \big)$. Il viceversa è falso: $x \mapsto -x^2$ è propria ma non è una funzione di esaustione.
:::

::: solution exr:pou-homotopy-relation
Riflessiva: $H(p, t) = F(p)$. Simmetrica: se $H$ va da $F$ a $G$, allora $(p, t) \mapsto H(p, 1 - t)$ va da $G$ a $F$. Transitiva: sia $H$ un'omotopia da $F$ a $G$ e $H'$ una da $G$ a $K$, e rendile tutte e due stazionarie come nella @sec:pou-transversality, in modo che $H(p, t) = G(p)$ per $t \ge 2/3$ e $H'(p, t) = G(p)$ per $t \le 1/3$. Sia
$$ L(p, t) = H(p, 2t) \ \text{ per } t \le 1/2 , \qquad L(p, t) = H'(p, 2t - 1) \ \text{ per } t \ge 1/2 . $$
Per $1/3 < t < 2/3$ tutte e due le formule danno $G(p)$. Quindi $L = G \circ \mathrm{pr}_1$ sull'insieme aperto $M \times (1/3, 2/3)$, e $L$ è liscia su ognuno dei tre insiemi aperti $t < 1/2$, $t > 1/2$ e $1/3 < t < 2/3$, che coprono $M \times \mathbb{R}$. Va da $F$ a $K$.
:::

::: solution exr:pou-veronese
1. Se $V(\mathbf{p}) = V(\mathbf{q})$, i quadrati danno $q_i = \varepsilon_i p_i$ con $\varepsilon_i = \pm 1$. I prodotti danno $p_i p_j = \varepsilon_i \varepsilon_j p_i p_j$, quindi $\varepsilon_i = \varepsilon_j$ ogni volta che $p_i p_j \ne 0$. Quindi le coordinate non nulle cambiano tutte con lo stesso segno $\varepsilon$ e $\mathbf{q} = \varepsilon \mathbf{p}$. Il viceversa è chiaro, poiché $V$ è quadratica.
2. Le sei coordinate di $V(\mathbf{p})$ sono gli elementi della matrice simmetrica $\mathbf{p}\mathbf{p}^{\mathsf T}$, quindi $dV_{\mathbf{p}}(\mathbf{v})$ contiene gli elementi di $\mathbf{v}\mathbf{p}^{\mathsf T} + \mathbf{p}\mathbf{v}^{\mathsf T}$. Se questa matrice è $0$ per qualche $\mathbf{v} \perp \mathbf{p}$, applichiamola a $\mathbf{p}$: il risultato è $\mathbf{v} \lVert \mathbf{p} \rVert^2 + \mathbf{p} \langle \mathbf{v}, \mathbf{p} \rangle = \mathbf{v}$, quindi $\mathbf{v} = \mathbf{0}$.
3. Poiché $V(-\mathbf{p}) = V(\mathbf{p})$, si ha $V = W \circ \pi$ per un'applicazione $W \colon \mathbb{R}P^2 \to \mathbb{R}^6$. Come nella dimostrazione della @prop:pou-rp2-r4, $\pi$ è un diffeomorfismo locale, quindi per la parte 2, $W$ è liscia con differenziale iniettivo. Per la parte 1, $W$ è iniettiva. Un'applicazione continua iniettiva dallo spazio compatto $\mathbb{R}P^2$ è un omeomorfismo sulla sua immagine (@thm:tcpt-homeomorphism). Quindi $W$ è un embedding liscio. La sua immagine sta nell'iperpiano $u_1 + u_2 + u_3 = 1$, quindi $\mathbb{R}P^2$ ha un embedding anche in $\mathbb{R}^5$.
:::

::: solution exr:pou-degree-powers
Per $k \ne 0$, ogni valore ha $\lvert k \rvert$ controimmagini, tutte regolari, e $F_0$ è costante. Quindi $\deg_2 F_k = k \bmod 2$. Allora $\deg_2 F_2 = 0 \ne 1 = \deg_2 \mathrm{id}$ e $\deg_2 F_3 = 1 \ne 0$, il grado di un'applicazione costante, e il @thm:pou-mod2-degree dà le due affermazioni. Le applicazioni $F_3$ e $\mathrm{id}$ hanno tutte e due $\deg_2 = 1$, quindi $\deg_2$ non riesce a distinguerle. I loro conteggi con segno sono $3$ e $1$, e il grado intero del Capitolo 10 mostra che non sono omotope.
:::

::: solution exr:pou-torus-curves
La velocità è $\gamma_k'(t) = (i e^{it}, \ ik e^{ikt})$, e in un punto $(z, 1)$ di $Z$ lo spazio tangente di $Z$ è $T_z S^1 \times \{ 0 \}$. La somma $T Z + \mathbb{R} \gamma_k'$ è tutto $T T^2$ esattamente quando la seconda componente $ik e^{ikt}$ non è $0$, cioè quando $k \ne 0$. Per $k = 0$ la curva sta in $Z$ e non è trasversale. Per $k \ne 0$, $\gamma_k^{-1}(Z) = \{ t : e^{ikt} = 1 \}$ è formato dagli $\lvert k \rvert$ angoli $2\pi j/\lvert k \rvert$, $j = 0, \dots, \lvert k \rvert - 1$.
:::

::: solution exr:pou-compute
1. Il test del pacchetto fornisce le frazioni $0.3821$, $0.2050$ e $0.1067$. Due fasce di larghezza $2\varepsilon$ attorno a curve di lunghezza $L$ hanno area circa $4\varepsilon L$, quindi la frazione è circa $4\varepsilon L/(4\pi) = \varepsilon L/\pi$. Si ottiene così $L \approx 12.0$, $12.9$ e $13.4$. La stima migliora al diminuire di $\varepsilon$, poiché le fasce larghe si sovrappongono. La lunghezza della curva delle tangenti unitarie è la curvatura totale $\int \kappa \lVert \gamma' \rVert \, dt \approx 13.95$. La frazione tende a $0$ con $\varepsilon$, come deve accadere per un insieme di misura nulla.
2. Il test con $600$ punti sulla curva e $200$ direzioni casuali ha trovato $3$ incroci $65$ volte, $4$ incroci $58$ volte, $5$ incroci $39$ volte, $6$ incroci $34$ volte e $7$ incroci $4$ volte. Il conteggio minimo è $3$. Una proiezione senza incroci sarebbe l'immagine di un embedding della circonferenza nel piano, e allora il nodo si potrebbe sciogliere. La teoria dei nodi mostra che il trifoglio è annodato e che ogni sua proiezione ha almeno $3$ incroci.
3. I valori critici di `Folded` sono circa $0.677$, $2.464$, $3.819$ e $5.606$. I valori in $(0.677, 2.464)$ e $(3.819, 5.606)$, come $y = 1.5$, hanno $3$ controimmagini, mentre gli altri valori regolari, come $y = 3$, ne hanno $1$. In tutti e due i casi il conteggio con segno è $1$.
:::

::: solution exr:pou-lean
Il lemma si applica con il modello $\mathbb{R}$ di se stesso.

```lean
open Manifold Set ContDiff in
example {s t : Set ℝ} (hs : IsClosed s) (ht : IsClosed t) (hd : Disjoint s t) :
    ∃ f : C^∞⟮𝓘(ℝ, ℝ), ℝ; 𝓘(ℝ, ℝ), ℝ⟯, EqOn f 0 s ∧ EqOn f 1 t ∧ ∀ x, f x ∈ Icc 0 1 :=
  exists_contMDiffMap_zero_one_of_isClosed 𝓘(ℝ, ℝ) hs ht hd
```

La dimostrazione in Mathlib costruisce la funzione a partire da una partizione dell'unità liscia subordinata al ricoprimento di $\mathbb{R}$ dato dai complementari di $s$ e $t$, come nella dimostrazione della @prop:pou-cutoff.
:::

::: solution exr:pou-sard-line
Sia $\varepsilon > 0$. La derivata $f'$ è uniformemente continua su $[0, 1]$, quindi esiste un intero $N$ tale che $\lvert f'(x) - f'(y) \rvert < \varepsilon$ quando $\lvert x - y \rvert \le 1/N$. Dividi $[0, 1]$ negli intervalli $I_j = [j/N, (j + 1)/N]$. Se $I_j$ contiene un punto critico $c$, allora $\lvert f' \rvert = \lvert f' - f'(c) \rvert < \varepsilon$ su $I_j$. Per il teorema del valore medio, $f(I_j)$ è quindi un intervallo di lunghezza al più $\varepsilon/N$. Questi intervalli coprono $f(C)$ e la loro lunghezza totale è al più $N \cdot \varepsilon/N = \varepsilon$. Quindi $f(C)$ ha misura nulla. I valori critici di $f$ su $\mathbb{R}$ sono l'unione degli insiemi $f(C \cap [k, k + 1])$, $k \in \mathbb{Z}$, che hanno misura nulla con lo stesso ragionamento.
:::

::: solution exr:pou-algebra
1. Nella carta $z$, $F = p$ è olomorfa, e come applicazione di $\mathbb{R}^2$ il suo determinante jacobiano è $\lvert p'(z) \rvert^2$. Quindi i punti critici in $\mathbb{C}$ sono le radici di $p'$, in numero finito. Con $w = 1/z$, $F$ diventa $w \mapsto 1/p(1/w) = w^d/(a_d + a_{d-1} w + \dots + a_0 w^d)$ vicino a $w = 0$, il che aggiunge al più il punto $\infty$. Le carte stereografiche differiscono da $z$ e $1/z$ al più per una coniugazione complessa, il che non cambia i punti critici.
2. I valori critici formano un insieme finito, e $S^2$ meno un insieme finito è connesso. Per il @lem:pou-stack, il numero $\# F^{-1}(y)$ è costante vicino a ogni valore regolare. Una funzione localmente costante su un insieme connesso è costante.
3. Se la costante fosse $0$, allora $F(S^2)$ sarebbe contenuta nell'insieme finito dei valori critici. Ma $F(S^2)$ è connesso e $p$ non è costante, quindi $F(S^2)$ è infinito. Quindi la costante è positiva, ogni valore regolare appartiene all'immagine e ogni valore critico appartiene all'immagine per definizione. Quindi $F$ è suriettiva. Poiché $F^{-1}(\infty) = \{ \infty \}$, il valore $0$ è $p(z)$ per qualche $z \in \mathbb{C}$.
:::

::: solution exr:pou-perron
1. Porta un punto interno in $\mathbf{0}$, così che $B_r \subseteq K \subseteq B_R$. Sia $\mu(\mathbf{x}) = \inf \{ s > 0 : \mathbf{x} \in sK \}$. La convessità dà $\mu(\mathbf{x} + \mathbf{y}) \le \mu(\mathbf{x}) + \mu(\mathbf{y})$, e $\lVert \mathbf{x} \rVert/R \le \mu(\mathbf{x}) \le \lVert \mathbf{x} \rVert/r$. Quindi $\lvert \mu(\mathbf{x}) - \mu(\mathbf{y}) \rvert \le \lVert \mathbf{x} - \mathbf{y} \rVert/r$, e $\mu$ è continua. Poiché $K$ è chiuso, $K = \{ \mu \le 1 \}$. L'applicazione $\Phi(\mathbf{x}) = \mu(\mathbf{x}) \mathbf{x}/\lVert \mathbf{x} \rVert$, con $\Phi(\mathbf{0}) = \mathbf{0}$, è continua per le limitazioni, e trasforma $K$ in $\bar{B}^k$ con inversa $\mathbf{y} \mapsto \lVert \mathbf{y} \rVert \mathbf{y}/\mu(\mathbf{y})$. Se $g \colon K \to K$ è continua, allora $\Phi \circ g \circ \Phi^{-1}$ ha un punto fisso per il @thm:pou-brouwer, e $\Phi^{-1}$ di questo è un punto fisso di $g$.
2. Il simplesso $\Delta$ è compatto e convesso nell'iperpiano $\sum_i x_i = 1$, una copia di $\mathbb{R}^{n-1}$, e $(1/n, \dots, 1/n)$ è un punto interno lì. Per $\mathbf{x} \in \Delta$, le componenti di $A\mathbf{x}$ sono positive, poiché $\mathbf{x} \ge \mathbf{0}$ e $\mathbf{x} \ne \mathbf{0}$. Quindi $T(\mathbf{x}) = A\mathbf{x}/\sum_i (A\mathbf{x})_i$ è un'applicazione continua $\Delta \to \Delta$. Un punto fisso soddisfa $A\mathbf{x} = \lambda \mathbf{x}$ con $\lambda = \sum_i (A\mathbf{x})_i > 0$, e $\mathbf{x} = A\mathbf{x}/\lambda$ ha componenti positive.
:::

::: solution exr:pou-intersection-mod-2
1. Per la @prop:pou-transversality, $F^{-1}(Z)$ è una sottovarietà regolare di $M$ di codimensione $\dim N - \dim Z = \dim M$, quindi i suoi punti sono isolati. È chiuso in $M$, che è compatta, poiché $Z$ è chiuso, quindi è finito.
2. Prendi un'omotopia $H$ da $F$ a $G$ stazionaria vicino agli estremi. Su $M \times (-\infty, 1/3)$ è $F \circ \mathrm{pr}_1$, che è trasversale a $Z$, e allo stesso modo vicino a $t = 1$. Per la forma relativa della parte 3 della @prop:pou-approximation, che modifica $H$ solo lontano da questi estremi, possiamo supporre che $H \pitchfork Z$ [@guillemin1974, Capitolo 2]. Allora $W = H^{-1}(Z)$ è una sottovarietà di dimensione $1$ di $M \times \mathbb{R}$, uguale a $F^{-1}(Z) \times \mathbb{R}$ per $t < 1/3$ e $G^{-1}(Z) \times \mathbb{R}$ per $t > 2/3$. Quindi $W \cap (M \times [0, 1])$ è una $1$-varietà compatta con bordo $F^{-1}(Z) \times \{ 0 \} \cup G^{-1}(Z) \times \{ 1 \}$. Per la @prop:pou-one-manifolds il suo bordo ha un numero pari di punti, quindi $I_2(F, Z) = I_2(G, Z)$.
3. La curva $\gamma_1$ è trasversale a $Z$ con un punto di $\gamma_1^{-1}(Z)$, quindi $I_2(\gamma_1, Z) = 1$. Un'applicazione costante con valore fuori da $Z$ è trasversale a $Z$, senza alcun punto, quindi il suo $I_2$ è $0$. Tutte le applicazioni costanti sono omotope, poiché $T^2$ è connessa, quindi $\gamma_1$ non è omotopa a nessuna di esse.
:::

::: solution exr:pou-sard-paper
Sard considera applicazioni di classe $C^q$ da un insieme aperto di $\mathbb{R}^m$ a $\mathbb{R}^n$, e l'insieme dei punti in cui il rango della matrice jacobiana è minore di $n$. Il suo teorema afferma che l'immagine di questo insieme ha misura nulla quando $q \ge m - n + 1$, e $q \ge 1$ quando $m < n$. Per un $q$ più piccolo l'enunciato non vale. Cita l'esempio di Whitney del 1935 [@whitney1935b] di una funzione di classe $C^1$ sul piano che non è costante su un arco connesso di punti critici. Il caso $n = 1$ era già stato dimostrato da A. P. Morse, e Sard lo estende a ogni $n$.
:::

::: solution exr:pou-brouwer-paper
Brouwer lavora con applicazioni continue tra varietà chiuse di dimensione $n$, suddivise in simplessi. Sostituisce un'applicazione con un'approssimazione simpliciale, che manda linearmente ogni simplesso piccolo su un simplesso, e conta con i segni dell'orientamento i simplessi che coprono un simplesso scelto nell'immagine. Mostra che il conteggio non dipende dalle scelte e che non cambia sotto una deformazione continua dell'applicazione. Questo numero è il grado. Tra le applicazioni, dimostra che ogni applicazione continua di una palla $n$-dimensionale in se stessa ha un punto fisso. Un'applicazione della sfera $S^n$ senza punti fissi è omotopa all'applicazione antipodale, quindi ha grado $(-1)^{n+1}$. Un'applicazione della palla senza punti fissi darebbe un'applicazione della sfera di questo tipo, ma di grado $0$. La dimostrazione del @thm:pou-brouwer approssima l'applicazione continua con polinomi e usa applicazioni lisce e il grado modulo $2$; Brouwer approssima con applicazioni lineari sui simplessi e ha bisogno del grado intero.
:::
