---
title: Spazi paracompatti
source: content/G1-topology/10-metrization/04-metz-paracompact.md
source_hash: "ab863050"
translator: agent
reviewed_by: ""
---

Uno spazio metrico può non avere una base numerabile, quindi il teorema di Urysohn lascia fuori molti spazi metrici. Per andare oltre ci serve una condizione di finitezza più debole della compattezza. La compattezza chiede che un ricoprimento aperto abbia un sottoricoprimento finito. La paracompattezza chiede solo che ogni punto veda un numero finito di insiemi di un ricoprimento più fine.

## Famiglie localmente finite

::: definition def:metz-locally-finite (Famiglia localmente finita)
Una famiglia $(A_i)_{i \in I}$ di sottoinsiemi di uno spazio $X$ è **localmente finita** quando ogni punto di $X$ ha un intorno che incontra $A_i$ solo per un numero finito di $i$.
:::

::: lean def:metz-locally-finite
:::

Una famiglia finita è localmente finita. In $\mathbb{R}$ gli intervalli $[n, n + 2]$ con $n \in \mathbb{Z}$ formano una famiglia localmente finita: l'intorno $(x - 1, x + 1)$ di $x$ ne incontra al massimo quattro. Gli intervalli $[1/(n+1), 1/n]$ con $n \ge 1$ formano una famiglia localmente finita in $(0, 1]$ ma non in $[0, 1]$, poiché ogni intorno di $0$ ne incontra infiniti (@fig:metz-locally-finite).

::: figure fig:metz-locally-finite {fig=g1-metz-locally-finite width=1.0}
(a) Gli intervalli $[n, n + 2]$ in $\mathbb{R}$ formano una famiglia localmente finita: l'intorno di $x$ ne incontra solo un numero finito. (b) Gli intervalli $[1/(n+1), 1/n]$ non sono localmente finiti in $[0, 1]$: ogni intorno di $0$ ne incontra infiniti.
:::

Un'unione di un numero finito di insiemi chiusi è chiusa. La finitezza locale dà lo stesso risultato per famiglie infinite, ed è il suo uso principale.

::: lemma lem:metz-closure-union (Chiusure di una famiglia localmente finita)
Sia $(A_i)_{i \in I}$ localmente finita. Allora $(\overline{A_i})_{i \in I}$ è localmente finita, e
$$ \overline{\bigcup_i A_i} = \bigcup_i \overline{A_i} . $$
In particolare, l'unione di una famiglia localmente finita di insiemi chiusi è chiusa.
:::

::: proof
Un insieme aperto che non incontra $A_i$ non incontra $\overline{A_i}$. Ogni punto ha un intorno aperto che incontra un numero finito di insiemi $A_i$, quindi incontra un numero finito di insiemi $\overline{A_i}$. L'inclusione $\supseteq$ vale poiché ogni $\overline{A_i}$ è contenuto nell'insieme chiuso $\overline{\bigcup_i A_i}$. Sia $x \notin \bigcup_i \overline{A_i}$. Prendi un aperto $W \ni x$ che incontra solo $A_{i_1}, \dots, A_{i_k}$. Allora $W \setminus (\overline{A_{i_1}} \cup \dots \cup \overline{A_{i_k}})$ è un insieme aperto che contiene $x$ e non incontra nessun $A_i$. Quindi $x \notin \overline{\bigcup_i A_i}$.
:::

::: lean lem:metz-closure-union
:::

In $[0, 1]$ i punti $1/n$ formano una famiglia di insiemi chiusi che non è localmente finita, e la loro unione non è chiusa. Quindi il lemma ha bisogno dell'ipotesi.

## Raffinamenti e paracompattezza

::: definition def:metz-refinement (Raffinamento)
Siano $\mathcal{U}$ e $\mathcal{V}$ ricoprimenti di $X$. Allora $\mathcal{V}$ è un *raffinamento* di $\mathcal{U}$ quando ogni insieme di $\mathcal{V}$ è contenuto in qualche insieme di $\mathcal{U}$. È un raffinamento aperto quando i suoi insiemi sono aperti.
:::

::: lean def:metz-refinement
:::

::: definition def:metz-paracompact (Spazio paracompatto)
Uno spazio $X$ è **paracompatto** quando ogni ricoprimento aperto di $X$ ha un raffinamento aperto localmente finito.
:::

::: lean def:metz-paracompact
:::

Alcuni libri, tra cui quello di Engelking, mettono la proprietà di Hausdorff nella definizione. Noi la lasciamo fuori, come fa Mathlib, e la aggiungiamo nei teoremi che ne hanno bisogno. Un sottoricoprimento è un raffinamento, quindi uno spazio compatto è paracompatto. Uno spazio discreto è paracompatto: il ricoprimento con i singoli punti raffina ogni ricoprimento ed è localmente finito.

::: example ex:metz-real-line (La retta reale è paracompatta)
Sia $\mathcal{U}$ un ricoprimento aperto di $\mathbb{R}$. Per ogni $n \in \mathbb{Z}$ un numero finito di insiemi di $\mathcal{U}$ ricopre il compatto $[n, n + 1]$. Interseca ognuno di questi con $(n - 1, n + 2)$. Tutti questi insiemi, al variare di $n$, formano un raffinamento aperto di $\mathcal{U}$. Un punto $x$ ha l'intorno $(x - 1, x + 1)$, che incontra $(n - 1, n + 2)$ per al massimo cinque valori di $n$, quindi il raffinamento è localmente finito. La @fig:metz-refinement mostra un caso più semplice.
:::

::: figure fig:metz-refinement {fig=g1-metz-refinement width=0.9}
(a) Il ricoprimento aperto di $\mathbb{R}$ dato dagli intervalli $(-n, n)$ non è localmente finito: ogni punto appartiene a tutti gli intervalli tranne un numero finito. (b) Gli intervalli $(n - 1, n + 1)$ con $n \in \mathbb{Z}$ formano un raffinamento localmente finito.
:::

## Gli spazi paracompatti di Hausdorff sono normali

::: theorem thm:metz-paracompact-normal (Teorema di Dieudonné)
Uno spazio paracompatto di Hausdorff è normale.
:::

::: proof
Dimostriamo prima che $X$ è regolare. Sia $C$ chiuso e $x \notin C$. Per ogni $y \in C$ la proprietà di Hausdorff dà due aperti disgiunti che contengono uno $x$ e l'altro $y$; chiama $U_y$ quello che contiene $y$. Allora $x \notin \overline{U_y}$. Gli insiemi $U_y$ e $X \setminus C$ formano un ricoprimento aperto di $X$. Sia $\mathcal{V}$ un raffinamento aperto localmente finito, e sia $\mathcal{V}_C$ la famiglia dei suoi insiemi che incontrano $C$. Un insieme $V \in \mathcal{V}_C$ non è contenuto in $X \setminus C$, quindi è contenuto in qualche $U_y$, e $x \notin \overline{V}$. L'insieme $W = \bigcup \mathcal{V}_C$ è aperto e contiene $C$. Per il @lem:metz-closure-union, $\overline{W}$ è l'unione degli insiemi $\overline{V}$ con $V \in \mathcal{V}_C$, quindi $x \notin \overline{W}$. Allora $W$ e $X \setminus \overline{W}$ sono insiemi aperti disgiunti che contengono $C$ e $x$. Uno spazio di Hausdorff è uno spazio $T_1$, quindi $X$ è regolare.

Per la normalità, ripeti il ragionamento con un insieme chiuso $D$ disgiunto da $C$ al posto di $x$. Per ogni $y \in C$, la @prop:sax-regular-nbhd dà un aperto $U_y \ni y$ con $\overline{U_y} \cap D = \emptyset$. Gli stessi passi danno un aperto $W \supseteq C$ con $\overline{W} \cap D = \emptyset$.
:::

::: lean thm:metz-paracompact-normal
:::

Il Capitolo 7 ha costruito partizioni dell'unità per ricoprimenti aperti finiti di uno spazio normale. La paracompattezza le dà per tutti i ricoprimenti aperti. Una famiglia $(\varphi_i)_{i \in I}$ di funzioni continue $X \to [0, 1]$ è una *partizione dell'unità* quando i supporti $\operatorname{supp} \varphi_i$ formano una famiglia localmente finita e $\sum_i \varphi_i(x) = 1$ per ogni $x$. Intorno a ogni punto solo un numero finito di termini della somma non è nullo, quindi la somma è una funzione continua. La famiglia è subordinata a un ricoprimento aperto $(U_i)_{i \in I}$ quando $\operatorname{supp} \varphi_i \subseteq U_i$ per ogni $i$.

::: theorem thm:metz-partition (Partizioni dell'unità su spazi paracompatti)
Sia $X$ uno spazio paracompatto di Hausdorff e sia $(U_i)_{i \in I}$ un ricoprimento aperto. Esiste una partizione dell'unità $(\varphi_i)_{i \in I}$ subordinata a $(U_i)$.
:::

::: lean thm:metz-partition
:::

La dimostrazione segue quella del @thm:ury-partition, con un lemma di restringimento per ricoprimenti localmente finiti al posto di quello finito; la chiede l'@exr:metz-partition. In questa forma le partizioni dell'unità incollano oggetti locali su una varietà, come metriche sugli spazi tangenti o soluzioni locali di un'equazione, e ne fanno oggetti globali.

## Gli spazi metrici sono paracompatti

::: theorem thm:metz-stone (Teorema di Stone)
Ogni spazio metrizzabile è paracompatto.
:::

A. H. Stone dimostrò questo risultato nel 1948. La breve dimostrazione qui sotto è quella di M. E. Rudin del 1969.

::: proof
Fissa una metrica compatibile $d$ e un ricoprimento aperto $\mathcal{U}$. Per il teorema del buon ordinamento (@thm:cho-well-ordering) possiamo indicizzare il ricoprimento come $(U_\alpha)_{\alpha < \kappa}$, con gli ordinali minori di un ordinale $\kappa$. Per $n \ge 1$ e $\alpha < \kappa$, chiama un punto $c$ un *centro di rango* $n$ per $\alpha$ quando

1. $\alpha$ è l'indice minimo tale che $c \in U_\alpha$,
2. $c$ non appartiene a nessun insieme $V_{\beta, j}$ con $j < n$, e
3. $B(c, 3 \cdot 2^{-n}) \subseteq U_\alpha$,

e sia $V_{\alpha, n}$ l'unione delle palle $B(c, 2^{-n})$ al variare di questi centri. Questo definisce $V_{\alpha, n}$ per induzione su $n$. Ogni $V_{\alpha, n}$ è aperto, e $V_{\alpha, n} \subseteq U_\alpha$ per la condizione 3.

Gli insiemi $V_{\alpha, n}$ ricoprono $X$. Sia $x \in X$, sia $\alpha$ l'indice minimo tale che $x \in U_\alpha$, e scegli $n$ tale che $B(x, 3 \cdot 2^{-n}) \subseteq U_\alpha$. Ci sono due casi: o $x$ appartiene a qualche $V_{\beta, j}$ con $j < n$, oppure $x$ è un centro di rango $n$ per $\alpha$, e allora $x \in V_{\alpha, n}$.

La famiglia è localmente finita. Sia $x \in X$. Scegli $\alpha$ e $n$ tali che $x \in V_{\alpha, n}$, e $j \ge 1$ tale che $B(x, 2^{-j}) \subseteq V_{\alpha, n}$. Poni $\varepsilon = 2^{-n-j}$. Dimostriamo che $B(x, \varepsilon)$ incontra al massimo $n + j - 1$ insiemi della famiglia.

(a) Sia $i \ge n + j$. Un centro $c$ di rango $i$ non appartiene a $V_{\alpha, n}$, per la condizione 2, poiché $n < i$. Quindi $d(x, c) \ge 2^{-j}$. Se $B(c, 2^{-i})$ incontrasse $B(x, \varepsilon)$, allora varrebbe $d(x, c) < 2^{-i} + \varepsilon \le 2 \varepsilon \le 2^{-j}$: contraddizione. Quindi $B(x, \varepsilon)$ non incontra nessun $V_{\beta, i}$.

(b) Sia $i < n + j$, e sia $\beta < \gamma$ (@fig:metz-rudin). Siano $c$ e $c'$ centri di rango $i$ per $\beta$ e $\gamma$. Per la condizione 1, $c' \notin U_\beta$, e per la condizione 3, $B(c, 3 \cdot 2^{-i}) \subseteq U_\beta$. Quindi $d(c, c') \ge 3 \cdot 2^{-i}$, e ogni punto di $B(c, 2^{-i})$ ha distanza maggiore di $2^{-i}$ da ogni punto di $B(c', 2^{-i})$. Allora ogni punto di $V_{\beta, i}$ ha distanza maggiore di $2^{-i}$ da ogni punto di $V_{\gamma, i}$. Due punti di $B(x, \varepsilon)$ hanno distanza minore di $2 \varepsilon \le 2^{-i}$. Quindi $B(x, \varepsilon)$ incontra $V_{\beta, i}$ per al più un $\beta$.

Per (a) e (b), $B(x, \varepsilon)$ incontra al più un insieme per ogni $i$ da $1$ a $n + j - 1$, e nessun altro.
:::

::: lean thm:metz-stone
:::

::: figure fig:metz-rudin {fig=g1-metz-rudin width=0.85}
Parte (b) della dimostrazione di Rudin. Un centro $c$ per $\beta$ ha la sua palla grande $B(c, 3 \cdot 2^{-i})$ dentro $U_\beta$, e un centro $c'$ per un indice successivo $\gamma$ sta fuori da $U_\beta$. Quindi le palle piccole di raggio $2^{-i}$ e centri $c$ e $c'$ distano più di $2^{-i}$.
:::

La dimostrazione dà qualcosa di più della finitezza locale. Per $n$ fissato, gli insiemi $V_{\alpha, n}$ distano più di $2^{-n}$ l'uno dall'altro. La Sezione 5 usa questo fatto.

::: check chk:metz-paracompact
1. La famiglia di tutti gli intervalli $(-1/n, 1/n)$ è localmente finita in $\mathbb{R}$? In $\mathbb{R} \setminus \{ 0 \}$?
2. Il ricoprimento di $\mathbb{R}^2$ dato dai dischi aperti di raggio $1$ centrati nei punti di $\mathbb{Z}^2$ è localmente finito?
3. Nella dimostrazione di Rudin, perché serve un buon ordinamento del ricoprimento?
:::
