---
title: Soluzioni
source: content/G1-topology/10-metrization/solutions.md
source_hash: "76dd473c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:metz-question
1. Sì. In uno spazio $T_1$ ogni punto è chiuso, quindi in uno spazio $T_1$ finito ogni insieme è un'unione finita di punti chiusi ed è chiuso. Allora ogni insieme è aperto e lo spazio è discreto. La metrica discreta, con $d(x, y) = 1$ per $x \ne y$, è compatibile.
2. No. Uno spazio separabile metrizzabile è secondo numerabile per la @prop:metz-necessary.
3. Sì. Il sottospazio è regolare per la @prop:sax-products e primo numerabile, con base $[q, q + 2^{-n}) \cap \mathbb{Q}$ in $q$. I punti sono una quantità numerabile, quindi l'unione di queste basi di intorni numerabili è una base numerabile, e puoi usare il @thm:metz-urysohn.
:::

::: answer chk:metz-urysohn
1. L'iniettività di $F$ nel @lem:metz-embedding: l'insieme $X \setminus \{ y \}$ deve essere aperto.
2. I dischi $B$ di raggio $1$ e $B'$ di raggio $2$ centrati nell'origine formano una coppia buona. La funzione $g(x) = \min(1, \max(0, 2 - |x|))$ vale $1$ su $\overline{B}$ e $0$ fuori da $B'$, e cala linearmente tra le due circonferenze.
3. La retta di Sorgenfrey non è secondo numerabile (@prop:sax-sorgenfrey). Fuori dagli spazi metrici un insieme denso numerabile non dà una base numerabile.
:::

::: answer chk:metz-products
1. I punti differiscono solo nella coordinata $1$, quindi $D(x, y) = 2^{-1} = 1/2$.
2. Senza il minimo la serie può divergere: in $\mathbb{R}^{\mathbb{N}}$ prendi $x = 0$ e $y_n = 4^n$. La maggiorazione con $1$ controlla anche la coda della serie nella dimostrazione.
3. Sì. È uno spazio di un punto, con l'unica metrica possibile.
:::

::: answer chk:metz-paracompact
1. Non in $\mathbb{R}$: ogni intorno di $0$ incontra tutti gli intervalli. In $\mathbb{R} \setminus \{ 0 \}$ gli insiemi sono $(-1/n, 1/n) \setminus \{ 0 \}$, e l'intorno di $x$ di raggio $|x|/2$ incontra questo insieme solo per gli $n$ tali che $1/n > |x|/2$. Quindi lì la famiglia è localmente finita.
2. Sì. Il disco di raggio $1$ centrato in un punto incontra solo i dischi con centro a distanza minore di $2$, e in $\mathbb{Z}^2$ questi centri sono in numero finito.
3. La parte (b) richiede che, per due indici $\beta \ne \gamma$, un centro relativo a un indice stia fuori dall'insieme relativo all'altro. Con l'ordine, il centro $c'$ relativo all'indice successivo $\gamma$ non sta in $U_\beta$, poiché il suo indice minimo è $\gamma$.
:::

::: answer chk:metz-nagata-smirnov
1. Non è discreta: ogni intorno di un punto incontra infiniti insiemi della famiglia. Non è nemmeno σ-localmente finita. Una famiglia localmente finita di insiemi di un solo punto ha solo un numero finito di insiemi in ogni intervallo compatto $[-k, k]$, quindi è numerabile. Un'unione numerabile di famiglie così è numerabile, e $\mathbb{R}$ no.
2. La famiglia di tutti gli insiemi di un solo punto. Ogni punto $x$ ha l'intorno $\{ x \}$, che incontra un solo insieme della famiglia, quindi la famiglia è discreta, e allora localmente finita. È una base.
3. La proprietà di Hausdorff. Le due origini non hanno intorni disgiunti.
:::

## Esercizi

::: solution exr:metz-which
1. Non metrizzabile: due aperti non vuoti della topologia cofinita su $\mathbb{R}$ si incontrano, quindi lo spazio non è di Hausdorff.
2. Metrizzabile, con la metrica discreta.
3. Metrizzabile, come sottospazio di $\mathbb{R}$ (@ex:metz-first).
4. Non metrizzabile: non è primo numerabile in $\omega_1$ (@ex:metz-not-metrizable).
5. Metrizzabile, con la metrica $D$ dell'@ex:metz-products.
:::

::: solution exr:metz-intervals
1. Localmente finita. L'intorno $(x - 1/2, x + 1/2)$ incontra $[n, n + 1]$ solo quando $x - 3/2 < n < x + 1/2$, e questo vale al massimo per due interi $n$.
2. Non localmente finita. Ogni punto $x$ appartiene a $(-n, n)$ per ogni $n > |x|$.
3. In $\mathbb{R}$ non è localmente finita, poiché ogni intorno di $0$ contiene infiniti punti $1/n$. In $\mathbb{R} \setminus \{ 0 \}$ lo è: l'intorno di $x$ di raggio $|x|/2$ contiene $1/n$ solo quando $1/n > |x|/2$.
:::

::: solution exr:metz-cantor-metric
Se $x$ e $y$ coincidono nelle coordinate $0, \dots, k + 1$, allora $D(x, y) \le \sum_{n \ge k + 2} 2^{-n} = 2^{-k-1} \le 2^{-k}$. Se differiscono in qualche coordinata $n \le k$, allora $D(x, y) \ge 2^{-n} \ge 2^{-k}$. Quindi $D(x, y) < 2^{-k}$ obbliga $x$ e $y$ a coincidere in $0, \dots, k$. Allora la palla $B_D(x, 2^{-k})$ contiene l'aperto della base dei punti che coincidono con $x$ in $0, \dots, k + 1$, e sta nell'aperto della base dei punti che coincidono con $x$ in $0, \dots, k$.
:::

::: solution exr:metz-compact
Sia $X$ compatto di Hausdorff. Se $X$ è secondo numerabile, è normale per il @thm:sax-compact-normal, quindi regolare, e il @thm:metz-urysohn mostra che è metrizzabile. Se $X$ è metrizzabile, è uno spazio metrico compatto, quindi è separabile per la @prop:cpt-separable, e secondo numerabile per la @prop:metz-necessary.
:::

::: solution exr:metz-manifold
Una varietà $X$ è di Hausdorff e secondo numerabile, quindi per il @thm:metz-urysohn basta mostrare che è regolare. Uno spazio di Hausdorff è uno spazio $T_1$. Sia $W$ aperto e $x \in W$. Prendi una carta $h \colon U \to h(U)$ con $x \in U$. L'insieme $h(U \cap W)$ è aperto in $\mathbb{R}^n$, quindi contiene una palla chiusa $\overline{B}$ centrata in $h(x)$. L'insieme $K = h^{-1}(\overline{B})$ è compatto, quindi è chiuso in $X$ per il @thm:tcpt-compact-closed. L'insieme $V = h^{-1}(B)$, con $B$ palla aperta, è aperto in $U$, quindi aperto in $X$. Allora $x \in V \subseteq \overline{V} \subseteq K \subseteq W$, e $X$ è regolare per la @prop:sax-regular-nbhd.
:::

::: solution exr:metz-two-origins
Sia $q$ l'applicazione quoziente, e sia $L_i = q(\mathbb{R} \times \{ i \})$. Per un aperto $O \subseteq \mathbb{R}$, la controimmagine di $q(O \times \{ i \})$ è $(O \times \{ i \}) \cup ((O \setminus \{ 0 \}) \times \{ 1 - i \})$, che è aperto. Quindi $q$ manda $O \times \{ i \}$ in un insieme aperto. Allora $L_i$ è aperto, e $q$ ristretta a $\mathbb{R} \times \{ i \}$ è una biiezione continua e aperta su $L_i$, quindi un omeomorfismo. Quindi lo spazio è localmente metrizzabile, e le immagini degli intervalli razionali in tutte e due le copie formano una base numerabile. Le due origini $q(0, 0)$ e $q(0, 1)$ non hanno intorni disgiunti: gli intorni contengono gli insiemi $q((-\varepsilon, \varepsilon) \times \{ 0 \})$ e $q((-\varepsilon', \varepsilon') \times \{ 1 \})$, e tutti e due contengono $q(\delta, 0)$ per $\delta > 0$ piccolo. Quindi lo spazio non è di Hausdorff e non è metrizzabile. È uno spazio $T_1$ e secondo numerabile, ma non è regolare: è questa la condizione del @thm:metz-urysohn che manca.
:::

::: solution exr:metz-sup-metric
Ogni termine $\min(d_n, 1)/(n + 1)$ è simmetrico e soddisfa la disuguaglianza triangolare, e lo stesso vale per il loro estremo superiore, che è al massimo $1$. Se $D'(x, y) = 0$, allora $x_n = y_n$ per ogni $n$. Quindi $D'$ è una metrica.

Sia $r > 0$, e scegli $N$ con $1/(N + 1) < r$. Se $d_n(x_n, y_n) < r/2$ per $n < N$, allora i termini con $n < N$ sono minori di $r/2$, e i termini con $n \ge N$ sono al massimo $1/(N + 1)$. Quindi $D'(x, y) \le \max(r/2, 1/(N + 1)) < r$, e la palla $B_{D'}(x, r)$ contiene un aperto della base a cui appartiene $x$. Viceversa, sia $x \in \prod_n U_n$ con $U_n = X_n$ fuori da un insieme finito $F$. Scegli $0 < \varepsilon_n < 1$ con $B_{d_n}(x_n, \varepsilon_n) \subseteq U_n$ per $n \in F$, e sia $r$ il minimo tra i numeri $\varepsilon_n / (n + 1)$. Se $D'(x, y) < r$, allora $\min(d_n(x_n, y_n), 1) < \varepsilon_n < 1$ per $n \in F$, quindi $y_n \in U_n$. Le due topologie coincidono, come nella dimostrazione del @thm:metz-countable-product.
:::

::: solution exr:metz-closed-paracompact
Sia $A$ chiuso in uno spazio paracompatto $X$, e sia $(O_i \cap A)_i$ un ricoprimento di $A$ con aperti di $A$, con ogni $O_i$ aperto in $X$. Gli insiemi $O_i$ e $X \setminus A$ formano un ricoprimento aperto di $X$. Sia $\mathcal{V}$ un raffinamento aperto localmente finito. Un insieme $V \in \mathcal{V}$ che incontra $A$ non è contenuto in $X \setminus A$, quindi sta in qualche $O_i$, e $V \cap A \subseteq O_i \cap A$. Gli insiemi $V \cap A$ con $V \in \mathcal{V}$ che incontrano $A$ sono aperti in $A$ e ricoprono $A$. Un intorno in $X$ che incontra un numero finito di elementi di $\mathcal{V}$ dà un intorno in $A$ che incontra un numero finito di insiemi $V \cap A$. Quindi anche questo raffinamento è localmente finito.
:::

::: solution exr:metz-lean
Ogni teorema è un'istanza o un teorema di Mathlib. Il teorema di Stone vale per ogni spazio metrico, e il teorema di Dieudonné per ogni spazio paracompatto di Hausdorff, quindi la ricerca delle istanze li trova.

```lean
theorem metz_urysohn (X : Type*) [TopologicalSpace X] [T3Space X]
    [SecondCountableTopology X] : TopologicalSpace.MetrizableSpace X :=
  TopologicalSpace.metrizableSpace_of_t3_secondCountable X

theorem metz_stone (X : Type*) [MetricSpace X] : ParacompactSpace X :=
  inferInstance

theorem metz_dieudonne (X : Type*) [TopologicalSpace X] [ParacompactSpace X]
    [T2Space X] : NormalSpace X :=
  inferInstance

#print axioms metz_urysohn
#print axioms metz_stone
#print axioms metz_dieudonne
```

Le ultime tre righe stampano:

```text
'metz_urysohn' depends on axioms: [propext, Classical.choice, Quot.sound]
'metz_stone' depends on axioms: [propext, Classical.choice, Quot.sound]
'metz_dieudonne' depends on axioms: [propext, Classical.choice, Quot.sound]
```

Le dimostrazioni usano `Classical.choice`. La dimostrazione di Rudin del teorema di Stone usa un buon ordinamento dell'insieme degli indici, e quindi usa l'assioma di scelta.
:::

::: solution exr:metz-partition
1. Per ogni $x$ scegli $i$ con $x \in U_i$. Lo spazio è regolare per il @thm:metz-paracompact-normal, quindi esiste un aperto $W_x \ni x$ con $\overline{W_x} \subseteq U_i$. Sia $\mathcal{W}$ un raffinamento aperto localmente finito del ricoprimento $(W_x)$. Per ogni $W \in \mathcal{W}$ scegli un indice $i(W)$ con $\overline{W} \subseteq U_{i(W)}$, e sia $V_i$ l'unione degli insiemi $W$ con $i(W) = i$. Gli insiemi $V_i$ sono aperti e ricoprono $X$. Un intorno che incontra un numero finito di elementi di $\mathcal{W}$ incontra un numero finito di $V_i$, quindi $(V_i)$ è localmente finito. Per il @lem:metz-closure-union, $\overline{V_i}$ è l'unione degli insiemi $\overline{W}$ con $i(W) = i$, quindi $\overline{V_i} \subseteq U_i$.
2. Il passo 1 dà $(V_i)$ con $\overline{V_i} \subseteq U_i$. Usato per $(V_i)$, dà un ricoprimento aperto localmente finito $(W_i)$ con $\overline{W_i} \subseteq V_i$. Per il @thm:ury-urysohn esiste una funzione continua $\psi_i \colon X \to [0, 1]$ con $\psi_i = 1$ su $\overline{W_i}$ e $\psi_i = 0$ fuori da $V_i$. Allora $\operatorname{supp} \psi_i \subseteq \overline{V_i} \subseteq U_i$, e i supporti formano una famiglia localmente finita per il @lem:metz-closure-union. Intorno a ogni punto, $\psi = \sum_i \psi_i$ è una somma finita di funzioni continue, quindi $\psi$ è continua, e $\psi \ge 1$ poiché gli insiemi $W_i$ ricoprono $X$. Le funzioni $\varphi_i = \psi_i / \psi$ formano una partizione dell'unità subordinata a $(U_i)$.
:::

::: solution exr:metz-sigma-compact
Sia $X = C_1 \cup C_2 \cup \dots$ con ogni $C_n$ compatto. Ogni punto $x$ ha un aperto $W_x$ contenuto in un compatto, e la chiusura di $W_x$ è compatta. Infatti un compatto è chiuso in uno spazio di Hausdorff, e un sottoinsieme chiuso di un compatto è compatto. Poni $K_1 = C_1$. Dato $K_n$, un numero finito di insiemi $W_x$ ricopre il compatto $K_n \cup C_{n + 1}$: sia $K_{n + 1}$ l'unione delle loro chiusure. Allora $K_n$ sta nella parte interna di $K_{n + 1}$, e $C_{n + 1} \subseteq K_{n + 1}$, quindi gli insiemi $K_n$ ricoprono $X$.

Poni $K_0 = K_{-1} = \emptyset$. Sia $\mathcal{U}$ un ricoprimento aperto. Per $n \ge 1$, l'insieme $A_n = K_n \setminus \operatorname{int} K_{n - 1}$ è compatto, e sta nell'aperto $O_n = \operatorname{int} K_{n + 1} \setminus K_{n - 2}$. Ricopri $A_n$ con un numero finito di insiemi $U \cap O_n$ con $U \in \mathcal{U}$. Tutti questi insiemi, al variare di $n$, formano un raffinamento aperto di $\mathcal{U}$, e ricoprono $X$, poiché ogni punto sta in $A_n$ per il più piccolo $n$ con $x \in K_n$. Ogni $x$ sta in qualche $\operatorname{int} K_m$, e questo aperto non incontra $O_n$ quando $n - 2 \ge m$. Quindi incontra solo gli insiemi scelti per $n \le m + 1$, che sono in numero finito.
:::

::: solution exr:metz-long-line
L'insieme $L_\alpha$ è la semiretta aperta sotto $(\alpha + 1, 0)$, quindi è aperto in $L$, e la sua topologia di sottospazio è la sua topologia d'ordine. Ha il minimo $(0, 0)$. Non ha massimo ed è denso: sopra $(\beta, s)$ sta $(\beta, (1 + s)/2)$, e tra $(\beta, s) < (\gamma, t)$ sta il punto medio tra $s$ e $t$ se $\beta = \gamma$, e $(\beta, (1 + s)/2)$ se $\beta < \gamma$. L'insieme $D$ dei punti $(\beta, q)$ con $\beta \le \alpha$ e $q$ razionale è numerabile, poiché $\alpha + 1$ è numerabile, e lo stesso ragionamento mette un punto di $D$ tra due punti qualsiasi. Esistono gli estremi superiori: per un insieme $A$ non vuoto e limitato superiormente, sia $\gamma$ l'estremo superiore delle prime coordinate dei punti di $A$. Se nessun punto di $A$ ha prima coordinata $\gamma$, l'estremo superiore è $(\gamma, 0)$. Altrimenti è $(\gamma, s)$ con $s$ estremo superiore delle loro seconde coordinate, oppure $(\gamma + 1, 0)$ quando $s = 1$; in questo caso $\gamma + 1 \le \alpha$, perché $A$ è limitato in $L_\alpha$.

L'insieme $D \setminus \{ (0, 0) \}$ è un ordine numerabile e denso senza estremi, come $\mathbb{Q} \cap (0, 1)$. Per il @thm:dfn-cantor esiste un isomorfismo d'ordine tra i due, e lo prolunghi con $(0, 0) \mapsto 0$ a $\varphi \colon D \to \mathbb{Q} \cap [0, 1)$. Poni $\Phi(p) = \sup \{ \varphi(d) : d \in D, d \le p \}$. La densità di $D$ e di $\mathbb{Q}$, insieme agli estremi superiori, che esistono da tutte e due le parti, rende $\Phi$ un isomorfismo d'ordine da $L_\alpha$ su $[0, 1)$. Un isomorfismo d'ordine manda intervalli aperti in intervalli aperti, quindi è un omeomorfismo tra le topologie d'ordine. Ogni punto $(\beta, s)$ di $L$ sta in $L_\beta$, quindi $L$ è localmente metrizzabile.
:::

::: solution exr:metz-urysohn-paper
Urysohn suppone che lo spazio sia normale e abbia una base numerabile. Prende le coppie di insiemi della base in cui la chiusura del primo sta nel secondo. Per ogni coppia prende la funzione del suo lemma, che vale $1$ su un insieme e $0$ fuori dall'altro. Queste sono le coppie buone del @thm:metz-urysohn. Le funzioni sono una quantità numerabile, e sono le coordinate di un'applicazione nel cubo di Hilbert, e la separazione dei punti dagli insiemi chiusi la rende un'immersione. La regolarità basta grazie al primo passo della dimostrazione nella Sezione 2. Uno spazio secondo numerabile è uno spazio di Lindelöf, e uno spazio di Lindelöf regolare è normale (@thm:sax-lindelof-normal). Tychonoff fece questa osservazione nel 1926.
:::

::: solution exr:metz-rudin-paper
Fissa $n$, e siano $\beta \ne \gamma$. La parte (b) della dimostrazione del @thm:metz-stone mostra che ogni punto di $V_{\beta, n}$ ha distanza maggiore di $2^{-n}$ da ogni punto di $V_{\gamma, n}$. Due punti della palla $B(x, 2^{-n-1})$ hanno distanza minore di $2^{-n}$, quindi questa palla incontra al più un insieme $V_{\alpha, n}$. Quindi la famiglia $\{ V_{\alpha, n} \}_\alpha$ è discreta. Per ogni $m \ge 1$, usa la costruzione per il ricoprimento con le palle di raggio $1/m$. Il risultato è un raffinamento che è l'unione delle famiglie discrete $\{ V^{(m)}_{\alpha, n} \}_\alpha$ con $n \ge 1$. La dimostrazione della @prop:metz-metric-basis usa solo che il raffinamento per $m$ ricopre $X$ e ha insiemi contenuti in palle di raggio $1/m$. Quindi gli insiemi $V^{(m)}_{\alpha, n}$ formano una base, e questa è l'unione delle famiglie discrete indicizzate da $m$ e $n$, che sono una quantità numerabile.
:::

::: solution exr:metz-bing-paper
Sia $(F_s)_{s \in S}$ una famiglia discreta di insiemi chiusi in uno spazio metrico. Una famiglia discreta è localmente finita, quindi per ogni $s$ l'unione $G_s$ degli insiemi $F_t$ con $t \ne s$ è chiusa per il @lem:metz-closure-union. Poi $F_s \cap G_s = \emptyset$, poiché un punto di $F_s$ che stesse in qualche $F_t$ non avrebbe un intorno che incontra un solo insieme. Per $x \in F_s$ poni $r(x) = d(x, G_s)/3 > 0$, oppure $r(x) = 1$ quando $G_s$ è vuoto, e sia $U_s$ l'unione delle palle $B(x, r(x))$ con $x \in F_s$. Supponi che $y \in U_s \cap U_t$ con $s \ne t$. Allora $y \in B(x, r(x))$ per qualche $x \in F_s$ e $y \in B(x', r(x'))$ per qualche $x' \in F_t$; sia $r(x) \ge r(x')$. Allora $d(x, x') < 2 r(x)$. Ma $x' \in G_s$, quindi $d(x, x') \ge 3 r(x)$: contraddizione. Quindi gli insiemi $U_s$ sono disgiunti.

Per la normalità, siano $F$ e $G$ insiemi chiusi disgiunti. La famiglia $\{ F, G \}$ è discreta: un punto fuori da $F \cup G$ ha l'intorno $X \setminus (F \cup G)$, un punto di $F$ ha $X \setminus G$, e un punto di $G$ ha $X \setminus F$. Quindi esistono aperti disgiunti che contengono uno $F$ e l'altro $G$.
:::
