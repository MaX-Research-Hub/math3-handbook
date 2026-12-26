---
title: Il piano come spazio metrico
source: content/N5-complex-analysis/01-holomorphic/03-hol-plane-topology.md
source_hash: "f2c2ac63"
translator: agent
reviewed_by: ""
---

Il modulo dà a $\mathbb{C}$ la distanza $d(z, w) = |z - w|$. Per $z = a + bi$ e $w = c + di$ questa è $\sqrt{(a - c)^2 + (b - d)^2}$, la distanza euclidea di $\mathbb{R}^2$. Quindi $\mathbb{C}$ con questa distanza è lo [[metric-space|spazio metrico]] $\mathbb{R}^2$ di N3, e ogni risultato di N3 su $\mathbb{R}^2$ vale per $\mathbb{C}$ senza modifiche. Questa sezione fissa la notazione e introduce gli insiemi su cui vivono le funzioni di questo libro.

## Dischi, insiemi aperti e insiemi compatti

Il disco aperto di centro $a$ e raggio $r > 0$ è $D(a, r) = \{ z : |z - a| < r \}$, la [[metric-open-ball|palla metrica aperta]] (@def:ms-ball). Il disco chiuso è $\bar D(a, r) = \{ z : |z - a| \le r \}$, e la circonferenza $C(a, r) = \{ z : |z - a| = r \}$ è il suo bordo. Scriviamo $\mathbb{D} = D(0, 1)$ per il disco unitario. Un insieme $U \subseteq \mathbb{C}$ è aperto quando ogni suo punto è il centro di un disco contenuto in $U$ (@def:mtop-open-set). Lo spazio $\mathbb{C}$ è completo (@prop:cmpl-rm-complete), e i suoi insiemi compatti sono gli insiemi chiusi e limitati, per il teorema di Heine-Borel (@thm:cpt-heine-borel).

Le successioni e le serie complesse non richiedono una teoria nuova. Una successione $z_n = a_n + i b_n$ converge a $z = a + ib$ esattamente per $a_n \to a$ e $b_n \to b$, poiché
$$ \max(|a_n - a|, |b_n - b|) \le |z_n - z| \le |a_n - a| + |b_n - b| . $$
Una serie $\sum z_n$ converge quando le sue somme parziali convergono. Poiché $\mathbb{C}$ è completo, la [[absolute-convergence|convergenza assoluta]] implica la convergenza. Le dimostrazioni di N1 valgono alla lettera: le serie assolutamente convergenti possono essere riordinate e moltiplicate come prodotti di Cauchy (@thm:cauchy-product). La serie geometrica $\sum_{n \ge 0} z^n$ converge assolutamente a $1/(1 - z)$ per $|z| < 1$, per la dimostrazione di N1.

## Regioni

Le funzioni dell'analisi complessa vivono su insiemi aperti, e la maggior parte dei teoremi richiede insiemi aperti connessi.

::: definition def:hol-region (Regione)
Una **regione** è un insieme aperto, non vuoto e [[connected-set|connesso]] $U \subseteq \mathbb{C}$.
:::

::: lean def:hol-region
:::

Il piano, il disco $\mathbb{D}$, il semipiano $\operatorname{Re} z > 0$, la corona circolare $1 < |z| < 2$ e il piano tagliato $\mathbb{C} \setminus (-\infty, 0]$ sono regioni. L'insieme $\{ z : |z| \neq 1 \}$ è aperto ma non è una regione: gli insiemi aperti $\mathbb{D}$ e $\{|z| > 1\}$ lo separano. Molti libri chiamano dominio una regione. In una regione ci si può spostare da un punto qualsiasi a un altro lungo segmenti.

::: proposition prop:hol-region-polygonal (Le regioni sono connesse per poligonali)
Due punti qualsiasi di una regione $U$ sono uniti da una poligonale in $U$. I segmenti della poligonale possono essere scelti paralleli agli assi.
:::

::: proof
La prima affermazione è il @thm:mcon-open-path-connected per $\mathbb{R}^2$. La sua dimostrazione mostra che l'insieme $W$ dei punti uniti a un fissato $p \in U$ da una poligonale in $U$ è aperto e chiuso in $U$. Il motivo è che ogni disco $D(q, r) \subseteq U$ è contenuto in $W$ appena uno dei suoi punti sta in $W$. La stessa dimostrazione funziona con cammini i cui segmenti sono paralleli agli assi. Due punti $z, z'$ di un disco sono uniti dentro il disco dal segmento da $z$ a $\operatorname{Re} z' + i \operatorname{Im} z$ e dal segmento da lì a $z'$.
:::

::: lean prop:hol-region-polygonal
:::

::: example ex:hol-not-region (Insiemi aperti che non sono regioni)
L'insieme $U = \{ z : \operatorname{Re} z \neq 0 \}$ è aperto, e la funzione $f = 1$ nel semipiano destro e $f = -1$ nel semipiano sinistro ha derivata $0$ in ogni senso, ma non è costante. Ecco perché gli enunciati della @sec:hol-holomorphic sulle funzioni costanti richiedono una regione.
:::

::: check chk:hol-plane-topology
1. Quali di questi insiemi sono regioni: $\{ z : 0 < |z| < 1 \}$, $\{ z : |\operatorname{Re} z| < 1 \}$, $\{ z : \operatorname{Re} z \cdot \operatorname{Im} z > 0 \}$, $\mathbb{C} \setminus \mathbb{Z}$?
2. La serie $\sum_{n \ge 1} i^n / n$ converge? Converge assolutamente?
3. Dimostra che $z_n \to z$ implica $|z_n| \to |z|$ e $\bar z_n \to \bar z$.
:::
