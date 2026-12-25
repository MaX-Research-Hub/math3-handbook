---
title: Trasversali
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/03-pbt-transversals.md
source_hash: "1964763a"
translator: agent
reviewed_by: ""
---

Il piano entra nella teoria attraverso un fatto: un'orbita che attraversa due volte un segmento divide il piano in due parti, e non può tornare indietro. Questa sezione dimostra questo fatto con il teorema di Jordan sulle curve. Lo strumento è un segmento corto che il campo attraversa ovunque nella stessa direzione.

## Segmenti attraversati dal campo

::: definition def:pbt-transversal (Trasversale)
Sia $\mathbf{p} \in W$ e sia $\mathbf{v} \in \mathbb{R}^2$ un versore. Il segmento aperto $L = \{ \mathbf{p} + s \mathbf{v} : a < s < b \}$ con $a < b$ è una **trasversale** se la sua chiusura $\bar L$ è contenuta in $W$ e $\mathbf{f}(\mathbf{x})$ non è parallelo a $\mathbf{v}$ in alcun punto $\mathbf{x} \in \bar L$. In particolare $\mathbf{f}$ non ha zeri su $\bar L$.
:::

::: lean def:pbt-transversal
:::

Sia $\mathbf{n}$ un versore normale a $\mathbf{v}$. La funzione $\mathbf{n} \cdot \mathbf{f}$ è continua e non ha zeri sul segmento $\bar L$, che è connesso, quindi lì ha segno costante. Scegliamo $\mathbf{n}$ in modo che $\mathbf{n} \cdot \mathbf{f} > 0$ su $\bar L$, e chiamiamo il semipiano aperto $\{ \mathbf{n} \cdot (\mathbf{x} - \mathbf{p}) > 0 \}$ il *lato positivo* di $L$ e l'altro il *lato negativo*. Lungo una soluzione, $\frac{d}{dt} \, \mathbf{n} \cdot (\mathbf{x}(t) - \mathbf{p}) = \mathbf{n} \cdot \mathbf{f}(\mathbf{x}(t))$, che è positivo quando $\mathbf{x}(t) \in \bar L$. Quindi ogni orbita che incontra $L$ lo attraversa dal lato negativo al lato positivo.

Ogni punto $\mathbf{z}$ che non è un equilibrio sta su una trasversale. Prendiamo $\mathbf{n} = \mathbf{f}(\mathbf{z}) / \lVert \mathbf{f}(\mathbf{z}) \rVert$ e $\mathbf{v}$ perpendicolare a $\mathbf{n}$. Allora $\mathbf{n} \cdot \mathbf{f}(\mathbf{z}) > 0$ e per continuità $\mathbf{n} \cdot \mathbf{f} > 0$ sul segmento chiuso $\{ \mathbf{z} + s \mathbf{v} : |s| \le \delta \}$ per un opportuno $\delta > 0$ piccolo.

## Scatole di flusso

Vicino a un punto di una trasversale il flusso assomiglia a una famiglia di rette parallele che attraversano tutte $L$ nella stessa direzione.

::: lemma lem:pbt-flow-box (Scatola di flusso)
Sia $L = \{ \mathbf{p} + s \mathbf{v} : a < s < b \}$ una trasversale e $a < s_0 < b$. L'applicazione $\Psi(s, u) = \varphi_u(\mathbf{p} + s \mathbf{v})$ è un diffeomorfismo di classe $C^1$ da un rettangolo $R = (s_0 - \delta, s_0 + \delta) \times (-\delta, \delta)$ su un intorno aperto $U$ di $\mathbf{q}_0 = \mathbf{p} + s_0 \mathbf{v}$, per ogni $\delta > 0$ abbastanza piccolo. Manda il segmento $u = 0$ di $R$ in $L$ e la metà $u > 0$ di $R$ nel lato positivo di $L$. Manda i segmenti verticali di $R$ in pezzi di orbite, percorse nel senso di $u$ crescente. Inoltre:

1. Gli istanti in cui una soluzione incontra $L$ sono isolati: ciascuno ha un intorno che non ne contiene altri.
2. Se $\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}_0$ per istanti $t_k \to \infty$, esistono istanti $t_k' \to \infty$ con $\varphi_{t_k'}(\boldsymbol{\xi}) \in L$ e $\varphi_{t_k'}(\boldsymbol{\xi}) \to \mathbf{q}_0$.
:::

::: proof
Il flusso è di classe $C^1$ sul suo dominio aperto (@thm:dep-differentiable), quindi $\Psi$ è di classe $C^1$ vicino a $(s_0, 0)$. Le sue derivate parziali in $(s_0, 0)$ sono $\partial_s \Psi = \mathbf{v}$ e $\partial_u \Psi = \mathbf{f}(\mathbf{q}_0)$, linearmente indipendenti poiché $L$ è una trasversale. Il teorema della funzione inversa (@thm:inverse-function) dà un intorno di $(s_0, 0)$ che contiene un piccolo rettangolo $R$ su cui $\Psi$ è un diffeomorfismo su un insieme aperto. Scegliamo inoltre $\delta$ così piccolo che $\Psi(s, u)$ stia nel lato positivo di $L$ esattamente quando $u > 0$. È possibile poiché $\frac{\partial}{\partial u} \mathbf{n} \cdot (\Psi(s, u) - \mathbf{p}) = \mathbf{n} \cdot \mathbf{f}(\Psi(s, u)) > 0$ vicino a $(s_0, 0)$ e la funzione si annulla per $u = 0$. Le affermazioni sulle rette seguono dalla definizione di $\Psi$ e dalla proprietà del flusso.

Per 1, sia $\varphi_{t_0}(\boldsymbol{\xi}) \in L$. La funzione $g(t) = \mathbf{n} \cdot (\varphi_t(\boldsymbol{\xi}) - \mathbf{p})$ si annulla in $t_0$ e $g'(t_0) = \mathbf{n} \cdot \mathbf{f}(\varphi_{t_0}(\boldsymbol{\xi})) > 0$. Quindi $g \ne 0$ in un intorno punito di $t_0$, e lì la retta che contiene $L$ non viene attraversata altre volte.

Per 2, $\mathbf{x}_k = \varphi_{t_k}(\boldsymbol{\xi})$ appartiene a $U$ per $k$ grande. Scriviamo $\mathbf{x}_k = \Psi(s_k, u_k)$, con $(s_k, u_k) \to (s_0, 0)$ poiché $\Psi^{-1}$ è continua. Allora $\varphi_{-u_k}(\mathbf{x}_k) = \mathbf{p} + s_k \mathbf{v} \in L$, e poniamo $t_k' = t_k - u_k$.
:::

La @fig:pbt-transversal mostra una scatola di flusso del sistema di van der Pol e gli attraversamenti di un'orbita con una trasversale. Gli attraversamenti nel pannello (b) si susseguono in ordine crescente, e la sezione successiva dimostra che è sempre così.

::: figure fig:pbt-transversal {fig=n4-pbt-transversal panels=2 width=1.0}
Trasversali del sistema di van der Pol @eq:pbt-van-der-pol con $\mu = 0.2$. (a) Una scatola di flusso in $\mathbf{z} = (1, 1)$: il segmento $L$ (in colore) è perpendicolare a $\mathbf{f}(\mathbf{z}) = (1, -1)$, e il campo (frecce) e le orbite vicine lo attraversano nella stessa direzione. (b) L'orbita da $(0.3, 0)$ attraversa il semiasse $x$ positivo nei punti $\mathbf{q}_1, \mathbf{q}_2, \dots$ con $x = 0.548, 0.941, 1.409, 1.759$, in ordine crescente.
:::

## Gli attraversamenti sono monotoni

Una trasversale $L$ è ordinata dal suo parametro $s$. Diciamo che $\mathbf{q}_2$ sta *fra* $\mathbf{q}_1$ e $\mathbf{q}_3$ su $L$ se il suo parametro sta strettamente fra i loro. Due istanti in cui una soluzione incontra $L$ sono *consecutivi* se fra l'uno e l'altro la soluzione non incontra $L$.

::: theorem thm:pbt-monotone (Attraversamenti monotoni)
Sia $\mathbf{x}(t)$ una soluzione che incontra una trasversale $L$ negli istanti consecutivi $t_1 < t_2 < t_3$, nei punti $\mathbf{q}_i = \mathbf{x}(t_i)$. Allora $\mathbf{q}_1 = \mathbf{q}_2 = \mathbf{q}_3$ e la soluzione è periodica, oppure $\mathbf{q}_2$ sta fra $\mathbf{q}_1$ e $\mathbf{q}_3$ su $L$.
:::

::: proof
Se $\mathbf{q}_1 = \mathbf{q}_2$, la soluzione è periodica e $t_2 - t_1$ è un multiplo del suo periodo $T$. L'istante $t_1 + T$ è un attraversamento in $(t_1, t_2]$, quindi coincide con $t_2$. Analogamente $t_3 = t_2 + T$, e $\mathbf{q}_3 = \mathbf{q}_2$.

Sia ora $\mathbf{q}_1 \ne \mathbf{q}_2$, con parametri $s_1 < s_2$; il caso $s_1 > s_2$ è identico con $\mathbf{v}$ sostituito da $-\mathbf{v}$. L'arco $\mathbf{x}([t_1, t_2])$ non ha punti doppi. Se $\mathbf{x}(\sigma) = \mathbf{x}(\sigma')$ con $t_1 \le \sigma < \sigma' \le t_2$, la soluzione sarebbe periodica con periodo $T \le t_2 - t_1$, e come sopra $t_2 = t_1 + T$ e $\mathbf{q}_2 = \mathbf{q}_1$. L'arco incontra $\bar L$ solo ai suoi estremi, poiché gli istanti sono consecutivi. Quindi l'arco insieme al segmento $[\mathbf{q}_1, \mathbf{q}_2]$ di $L$ è una curva chiusa semplice $C$, come nella @fig:pbt-jordan. Per il teorema di Jordan sulle curve (@thm:jordan-curve), $\mathbb{R}^2 \setminus C$ è formato da due insiemi aperti connessi, e $C$ è il bordo di ciascuno.

*I due lati del segmento.* Sia $\mathbf{m}$ un punto del segmento aperto $(\mathbf{q}_1, \mathbf{q}_2)$ e sia $B$ un disco centrato in $\mathbf{m}$ che non incontra l'arco compatto. Allora $B \setminus C$ è l'unione di due semidisci aperti, uno per parte rispetto ad $L$, e ciascuno sta in una componente. Entrambe le componenti incontrano $B$, poiché $\mathbf{m}$ appartiene al bordo di ciascuna. Quindi i due semidisci stanno in componenti diverse. I semidisci centrati in punti vicini del segmento si sovrappongono, quindi la componente che contiene il semidisco positivo è la stessa per ogni $\mathbf{m}$. La chiamiamo $D$ e l'altra componente $E$.

*Vicino agli estremi.* Prendiamo una scatola di flusso $\Psi$ del @lem:pbt-flow-box in $\mathbf{q}_2$, così piccola che $s_1 < s_2 - \delta$ e che l'arco $\mathbf{x}([t_1, t_2 - \delta])$ non incontri $U$. Nelle coordinate $(s, u)$ la curva $C$ incontra la scatola nel pezzo verticale $\{ s = s_2, u \le 0 \}$, che è l'estremo dell'arco, e nel pezzo orizzontale $\{ u = 0, s \le s_2 \}$. Il resto della scatola è il quadrante aperto $\{ s < s_2, u < 0 \}$ e un insieme connesso che contiene il lato positivo del segmento, quindi sta in $D$. Questo insieme contiene $\{ s = s_2, u > 0 \}$, quindi $\mathbf{x}(t) \in D$ per $t$ poco maggiore di $t_2$. Analogamente, in $\mathbf{q}_1$ la curva $C$ incontra una scatola piccola in $\{ s = s_1, u \ge 0 \}$ e $\{ u = 0, s \ge s_1 \}$. Il quadrante aperto $\{ s > s_1, u > 0 \}$ sta in $D$, e il resto della scatola, che contiene il lato negativo del segmento, sta in $E$. In particolare i punti di $L$ con parametro poco minore di $s_1$ stanno in $E$, e allo stesso modo $\mathbf{x}(t)$ per $t$ poco minore di $t_1$.

*La soluzione resta in $D$.* Supponiamo che $\mathbf{x}(t) \notin D$ per un certo $t > t_2$, e sia $t^*$ il primo istante dopo $t_2$ con $\mathbf{x}(t^*) \in C$. Esiste poiché $\mathbf{x}(t) \in D$ per $t$ poco maggiore di $t_2$ e $D$ è aperto con bordo $C$. Se $\mathbf{x}(t^*)$ sta sull'arco, allora $\mathbf{x}(t^*) = \mathbf{x}(\sigma)$ con $\sigma \in [t_1, t_2]$, e $\mathbf{x}(t^* - r) = \mathbf{x}(\sigma - r)$ per ogni $r$. Per $r > 0$ piccolo il membro di sinistra non appartiene a $C$, quindi $\sigma - r \notin [t_1, t_2]$, e $\sigma = t_1$. Quindi in ogni caso $\mathbf{x}(t^*)$ sta sul segmento $[\mathbf{q}_1, \mathbf{q}_2]$, e non è $\mathbf{q}_2$, che sta sull'arco con $\sigma = t_2$. Subito prima di $t^*$ la soluzione è nel lato negativo di $L$. Se $\mathbf{x}(t^*)$ sta nel segmento aperto, i punti lì vicino, dal lato negativo, appartengono a $E$. Se $\mathbf{x}(t^*) = \mathbf{q}_1$, allora $\mathbf{x}(t^* - r) = \mathbf{x}(t_1 - r) \in E$ per $r > 0$ piccolo. Entrambi i casi contraddicono $\mathbf{x}(t) \in D$ per $t_2 < t < t^*$. Quindi $\mathbf{x}(t) \in D$ per ogni $t > t_2$.

*Il terzo attraversamento.* Il punto $\mathbf{q}_3$ sta in $D \cap L$. L'insieme $L \setminus [\mathbf{q}_1, \mathbf{q}_2]$ è formato dai due intervalli aperti con parametri $s < s_1$ e $s > s_2$. Ciascuno è connesso e non incontra $C$, quindi sta in una componente. Il primo contiene punti di $E$, quindi sta in $E$. Quindi $s_3 > s_2$.
:::

::: figure fig:pbt-jordan {fig=n4-pbt-jordan width=0.7}
La dimostrazione del @thm:pbt-monotone per il sistema di van der Pol con $\mu = 0.3$ e la trasversale $L$ sul semiasse $x$ positivo. L'arco da $\mathbf{q}_1$ a $\mathbf{q}_2$ e il segmento $[\mathbf{q}_1, \mathbf{q}_2]$ formano la curva chiusa $C$. L'interno $E$ di $C$ è in grigio. Il campo attraversa il segmento verso il basso, da $E$ alla componente esterna $D$, quindi l'orbita dopo $\mathbf{q}_2$ resta in $D$, e l'attraversamento successivo $\mathbf{q}_3$ sta oltre $\mathbf{q}_2$.
:::

L'ordine degli istanti di attraversamento e l'ordine su $L$ concordano nel senso seguente: i punti di attraversamento di una soluzione non periodica formano una successione strettamente monotona su $L$. Un'orbita periodica incontra $L$ in un solo punto, poiché i suoi punti di attraversamento si ripetono a ogni periodo e sono monotoni.

::: proposition prop:pbt-one-crossing (Gli insiemi limite incontrano una trasversale una volta)
Sia $L$ una trasversale.

1. Un'orbita periodica incontra $L$ al massimo in un punto.
2. Se la soluzione da $\boldsymbol{\xi}$ esiste per $t \ge 0$, allora $\omega(\boldsymbol{\xi})$ incontra $L$ al massimo in un punto.
:::

::: proof
1. Una soluzione periodica di periodo $T$ incontri $L$. Gli istanti di attraversamento formano un insieme invariante per traslazioni di $T$. È discreto per il @lem:pbt-flow-box, quindi un periodo ne contiene solo un numero finito, e i punti di attraversamento si ripetono a ogni periodo. Per il @thm:pbt-monotone la successione dei punti di attraversamento è monotona o costante. Una successione monotona che si ripete è costante.

2. Siano $\mathbf{y}_1 \ne \mathbf{y}_2$ punti di $\omega(\boldsymbol{\xi}) \cap L$. Per il @lem:pbt-flow-box la soluzione incontra $L$ in istanti arbitrariamente grandi vicino a $\mathbf{y}_1$ e vicino a $\mathbf{y}_2$. Gli istanti di attraversamento sono isolati, quindi formano una successione crescente $t_1 < t_2 < \cdots$ con $t_k \to \infty$. Per il @thm:pbt-monotone i parametri $s_k$ dei punti di attraversamento sono monotoni, quindi convergono in $[a, b]$, e ogni sottosuccessione ha lo stesso limite. Ma una sottosuccessione dei punti di attraversamento tende a $\mathbf{y}_1$ e un'altra a $\mathbf{y}_2$, una contraddizione.
:::

::: check chk:pbt-transversals
1. Il segmento $\{ (s, 0) : 0 < s < 2 \}$ è una trasversale per $x' = y$, $y' = -x + y$? Per $x' = x$, $y' = y$?
2. Per quali punti del piano non passa nessuna trasversale?
3. Nella dimostrazione del @thm:pbt-monotone, perché la soluzione non incontra di nuovo l'arco dopo $t_2$?
:::
