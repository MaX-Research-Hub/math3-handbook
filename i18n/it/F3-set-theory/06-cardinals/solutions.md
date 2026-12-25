---
title: Soluzioni
source: content/F3-set-theory/06-cardinals/solutions.md
source_hash: "ec5175a6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:crd-cardinals
1. I cardinali sono $7$ e $\omega$. Gli ordinali $\omega + 7$, $\omega \cdot 2$ e $\omega^\omega$ sono numerabili e maggiori di $\omega$, quindi ciascuno è in biiezione con l'ordinale minore $\omega$.
2. $|\omega^2 + 3| = \aleph_0$, poiché $\omega^2 + 3$ è numerabile e infinito. $|\{0, 2, 4, 6\}| = 4$.
3. Gli elementi di $\omega \cdot 2$ sono gli $n$ e gli $\omega + n$ per $n < \omega$. Manda $n$ in $2n$ e $\omega + n$ in $2n + 1$.
:::

::: answer chk:crd-hartogs
1. $h(\{a, b, c\}) = 4$, poiché $0, 1, 2, 3$ si iniettano e $4$ no. L'insieme $\omega + 5$ è numerabile, quindi gli ordinali che vi si iniettano sono quelli numerabili, e $h(\omega + 5) = \omega_1$.
2. È un insieme di ordinali ed è chiuso verso il basso, quindi è transitivo. Un insieme transitivo di ordinali è un ordinale, per la @def:wo-ordinal.
3. No: $\omega_\omega$ è l'estremo superiore degli $\omega_n$, e ogni $\omega_n$ ha un cardinale successore $\omega_{n + 1} < \omega_\omega$. Sì: è un cardinale infinito, quindi un ordinale limite, per la @prop:crd-initial-limit.
:::

::: answer chk:crd-arithmetic
1. $3 + 4 = 7$, e $3 \cdot \aleph_0 = \aleph_0$, poiché $\aleph_0 \le 3 \cdot \aleph_0 \le \aleph_0 \cdot \aleph_0 = \aleph_0$. Allo stesso modo, $\aleph_0 + \aleph_1 = \aleph_1$ segue dalla @prop:crd-max della sezione successiva.
2. Per $(2, 3)$, $d = 5$, e la posizione è $15 + 3 = 18$. Per $z = 12$, il più grande $d$ con $d(d + 1)/2 \le 12$ è $d = 4$, con $10$, quindi $y = 2$, $x = 2$, e la coppia è $(2, 2)$.
3. $\alpha = \omega$. La somma degli ordinali è $\omega + 1 \ne \omega$, mentre la somma dei cardinali è $\aleph_0 + 1 = \aleph_0 = \omega$.
:::

::: answer chk:crd-hessenberg
1. $(0, 0)$, $(0, 1)$, $(1, 0)$, $(1, 1)$, $(0, 2)$, $(1, 2)$, $(2, 0)$, $(2, 1)$, $(2, 2)$, $(0, 3)$.
2. $m = \lfloor \sqrt{30} \rfloor = 5$ e $r = 30 - 25 = 5$. Poiché $r \ge m$, la coppia è $(5, r - m) = (5, 0)$.
3. $\aleph_0 \cdot \aleph_1 = \aleph_1$, quindi la prima somma è $\aleph_2 + \aleph_1 = \aleph_2$. Inoltre $\aleph_\omega \cdot 5 = \aleph_\omega$.
:::

::: answer chk:crd-exponentiation
1. $3^2 = 9$, $2^3 = 8$, $1^{\aleph_0} = 1$, poiché esiste una sola funzione in un insieme di un elemento, e $\aleph_0^2 = \aleph_0 \cdot \aleph_0 = \aleph_0$.
2. Per il punto 2 della @prop:crd-power-laws, $(2^{\aleph_0})^{\aleph_1} = 2^{\aleph_0 \cdot \aleph_1} = 2^{\aleph_1}$.
3. Il cardinale. L'ordinale $2^\omega$ è $\omega$, un insieme numerabile, mentre $2^{\aleph_0}$ è più che numerabile.
:::

::: answer chk:crd-sums-products
1. Il termine $n = 0$ non aggiunge nulla, e gli altri sono non nulli, quindi la @prop:crd-sum-sup dà $\sum_{n < \omega} n = \aleph_0 \cdot \aleph_0 = \aleph_0$. Inoltre $\sum_{n < \omega} \aleph_1 = \aleph_0 \cdot \aleph_1 = \aleph_1$.
2. Dove sceglie in una volta una funzione $f_i$ da $\kappa$ su $A_i$ per ogni $i$. Si usa anche un buon ordinamento su $I \times \kappa$, che l'assioma della scelta dà.
3. Il prodotto $\prod_{n < \omega} 2$ è l'insieme delle funzioni $f$ su $\omega$ con $f(n) \in 2$, cioè ${}^{\omega}2$, di cardinalità $2^{\aleph_0}$.
:::

::: answer chk:crd-beth
1. $|\mathcal{P}(\mathcal{P}(\mathbb{N}))| = 2^{2^{\aleph_0}} = \beth_2$.
2. Uguale. La restrizione a $\mathbb{Q} \cap [0, 1]$ è un'iniezione in un insieme di cardinalità $\mathfrak{c}^{\aleph_0} = \mathfrak{c}$, e le funzioni costanti ne danno $\mathfrak{c}$.
3. Sotto l'ipotesi, $\beth_\alpha = \aleph_\alpha$ per ogni $\alpha$, quindi $\beth_3 = \aleph_3$.
:::

## Esercizi

::: solution exr:crd-compute
1. $12$, $35$, $32$ e $25$.
2. $\aleph_0 + 5 = \aleph_0$ e $\aleph_0 \cdot 5 = \aleph_0$, per la @prop:crd-max. $5^{\aleph_0} = 2^{\aleph_0} = \mathfrak{c}$, per l'@ex:crd-finite-powers. $\aleph_0^5 = \aleph_0$, per il @thm:crd-hessenberg.
3. $\aleph_3$, $\aleph_3$ e $\aleph_\omega$, per la @prop:crd-max.
4. $0^0 = 1$, poiché la funzione vuota è l'unica funzione da $\emptyset$ a $\emptyset$. $0^{\aleph_0} = 0$, poiché non esiste alcuna funzione da un insieme non vuoto a $\emptyset$. $1^{\aleph_1} = 1$.
:::

::: solution exr:crd-familiar-sizes
- $|\mathbb{Z}| = \aleph_0$, poiché F1 ha elencato $\mathbb{Z}$ come $0, 1, -1, 2, -2, \dots$
- $|\mathbb{Q} \times \mathbb{Q}| = \aleph_0 \cdot \aleph_0 = \aleph_0$, per l'@ex:crd-rationals.
- I sottoinsiemi finiti di $\omega$: manda $S$ in $\sum_{n \in S} 2^n$. Questa è una biiezione su $\omega$, per la notazione binaria, quindi ce ne sono $\aleph_0$.
- Sia $\kappa = |\mathbb{R} \setminus \mathbb{Q}|$. Allora $\mathfrak{c} = \aleph_0 + \kappa$. Se $\kappa$ fosse al più $\aleph_0$, la somma sarebbe $\aleph_0$. Quindi $\kappa$ è infinito e $\mathfrak{c} = \max(\aleph_0, \kappa) = \kappa$.
- $|[0, 1]| = \mathfrak{c}$. È contenuto in $\mathbb{R}$ e contiene l'intervallo $(0, 1)$, che F1 ha mostrato in biiezione con $\mathbb{R}$.
- $|{}^{\omega}\omega| = \aleph_0^{\aleph_0} = \mathfrak{c}$, per la @prop:crd-continuum.
- $|\mathcal{P}(\mathbb{Q})| = 2^{\aleph_0} = \mathfrak{c}$.
:::

::: solution exr:crd-which-cardinals
I cardinali sono $0$, $1$, $100$, $\omega$, $\omega_1$, $\omega_2$ e $\omega_\omega$. Gli ordinali $\omega + 1$, $\omega \cdot \omega$, $\omega^\omega$ e $\varepsilon_0$ sono numerabili e infiniti, di cardinale $\aleph_0$. Gli ordinali $\omega_1 + \omega$ e $\omega_1 \cdot 2$ hanno cardinale $\aleph_1$, poiché si trovano tra $\omega_1$ e $\omega_2$. L'ordinale $\omega_1 + \omega$ è l'unione disgiunta di una copia di $\omega_1$ e una copia di $\omega$, di cardinalità $\aleph_1 + \aleph_0 = \aleph_1$.
:::

::: solution exr:crd-ordinal-or-cardinal
1. L'ordinale è $\omega \cdot 2$, e il cardinale è $\aleph_0$.
2. Come ordinali, $1 + \omega = \omega$ e $\omega + 1 > \omega$. Come cardinali, entrambe le somme sono $\aleph_0$.
3. Come ordinali, $\omega \cdot 2 = \omega + \omega$ e $2 \cdot \omega = \omega$. Come cardinali, entrambi i prodotti sono $\aleph_0$.
4. Come ordinale, $2^\omega = \omega$. Come cardinale, $2^{\aleph_0} = \mathfrak{c} > \aleph_0$.
:::

::: solution exr:crd-double
Poiché $2 \le \kappa$, il punto 5 della @prop:crd-laws dà $\kappa \le \kappa + \kappa = 2 \cdot \kappa \le \kappa \cdot \kappa = \kappa$. Qui $\kappa + \kappa = 2 \cdot \kappa$, poiché entrambi sono la cardinalità di $\kappa \times 2$. Per la seconda affermazione, sia $|A| = \kappa$. Allora $A \approx \kappa \approx \kappa \times 2$, poiché $2 \cdot \kappa = \kappa$. Sia $g \colon \kappa \times 2 \to A$ una biiezione. Gli insiemi $g[\kappa \times \{0\}]$ e $g[\kappa \times \{1\}]$ sono disgiunti, ciascuno di cardinalità $\kappa$, e la loro unione è $A$.
:::

::: solution exr:crd-aleph-zero-n
Per $n = 1$ non c'è nulla da dimostrare. Se $\aleph_0^n = \aleph_0$, allora $\aleph_0^{n + 1} = \aleph_0^n \cdot \aleph_0 = \aleph_0 \cdot \aleph_0 = \aleph_0$, per il punto 1 della @prop:crd-power-laws e la funzione di accoppiamento di Cantor. Qui $\aleph_0^{n + 1}$ è la cardinalità di ${}^{n + 1}\omega$, e ${}^{n + 1}\omega \approx {}^{n}\omega \times \omega$ per la restrizione alle prime $n$ coordinate e per l'ultimo valore. Con $C$ per la funzione di accoppiamento di Cantor, $(x, y, z) \mapsto C(C(x, y), z)$ è una biiezione da $\omega \times \omega \times \omega$ a $\omega$. È la composizione della biiezione $((x, y), z) \mapsto (C(x, y), z)$ con $C$.
:::

::: solution exr:crd-plane
1. $|\mathbb{R} \times \mathbb{R}| = \mathfrak{c} \cdot \mathfrak{c} = 2^{\aleph_0} \cdot 2^{\aleph_0} = 2^{\aleph_0 + \aleph_0} = 2^{\aleph_0} = \mathfrak{c}$, per il punto 1 della @prop:crd-power-laws.
2. Manda $(S, T)$ in $\{2n : n \in S\} \cup \{2n + 1 : n \in T\}$. L'inversa manda $U$ in $(\{n : 2n \in U\}, \{n : 2n + 1 \in U\})$. Quindi $\mathcal{P}(\omega)^2 \approx \mathcal{P}(\omega)$, e con $\mathbb{R} \approx \mathcal{P}(\omega)$ della @prop:crd-continuum, $\mathbb{R}^2 \approx \mathbb{R}$.
:::

::: solution exr:crd-power-laws
1. Per gli insiemi $A$, $A'$ e $C$, manda $f \colon C \to A \times A'$ in lla coppia $(p \circ f, p' \circ f)$, dove $p$ e $p'$ sono le due proiezioni. L'inversa manda $(g, g')$ in $c \mapsto (g(c), g'(c))$. Le due applicazioni sono una l'inversa dell'altra, quindi la prima applicazione è una biiezione da ${}^{C}(A \times A')$ a ${}^{C}A \times {}^{C}A'$.
2. Qui $\kappa^\lambda = 0^0 = 1$ e $\kappa'^{\lambda'} = 0^1 = 0$, e $1 \le 0$ è falso.
3. $(2^2)^3 = 4^3 = 64$, mentre $2^{(2^3)} = 2^8 = 256$.
:::

::: solution exr:crd-pairings
1. Nell'enumerazione di Cantor, entrambe le coppie si trovano sulla diagonale $d = 10$, dopo $d(d + 1)/2 = 55$ coppie precedenti. Quindi $(7, 3)$ ha posizione $55 + 3 = 58$, e $(3, 7)$ ha posizione $55 + 7 = 62$. Nell'ordine canonico, $(7, 3)$ ha $m = 7$ e $x = m$, quindi la sua posizione è $49 + 7 + 3 = 59$. La coppia $(3, 7)$ ha $x < m = 7$, quindi la sua posizione è $49 + 3 = 52$.
2. Nell'enumerazione di Cantor, la posizione $100$ ha $d = 13$, poiché $91 \le 100 < 105$, quindi $y = 9$ e la coppia è $(4, 9)$. La posizione $1000$ ha $d = 44$, poiché $990 \le 1000 < 1035$, quindi $y = 10$ e la coppia è $(34, 10)$. Nell'ordine canonico, la posizione $100$ ha $m = 10$ e $r = 0 < m$, quindi la coppia è $(0, 10)$. La posizione $1000$ ha $m = 31$ e $r = 39 \ge 31$, quindi la coppia è $(31, 8)$.
3. Le coppie $(0, 0)$, $(0, 3)$ e $(2, 1)$, con posizioni $0$, $9$ e $7$.
:::

::: solution exr:crd-hartogs-bound
Per $\alpha < h(A)$, sia $F(\alpha)$ l'insieme delle relazioni $R \subseteq A \times A$ tali che $R$ sia un buon ordinamento del suo campo $B \subseteq A$ di tipo $\alpha$. Ogni $R$ appartiene a $\mathcal{P}(A \times A)$, quindi $F(\alpha) \in \mathcal{P}(\mathcal{P}(A \times A))$. Poiché $\alpha < h(A)$, esiste un'iniezione da $\alpha$ in $A$, e questa trasporta l'ordine di $\alpha$ in una $R$ di questo tipo, quindi $F(\alpha) \ne \emptyset$. Un buon ordinamento ha un unico tipo d'ordine, quindi gli insiemi $F(\alpha)$ sono a due a due disgiunti. Due insiemi non vuoti e disgiunti sono diversi, quindi $F$ è iniettiva. Nessun passo ha scelto nulla: $F(\alpha)$ è definito da $\alpha$ per separazione.
:::

::: solution exr:crd-omega-one-square
1. Sia $(\beta, \gamma) \in \omega_1 \times \omega_1$ e $\delta = \max(\beta, \gamma)$. I suoi predecessori appartengono a $(\delta + 1) \times (\delta + 1)$, per la @prop:crd-canonical-order. L'insieme $\delta + 1$ è numerabile, quindi il suo quadrato è numerabile, poiché $\aleph_0 \cdot \aleph_0 = \aleph_0$. Sia $\theta$ il tipo dell'ordine. Ogni $\xi < \theta$ è il tipo dei predecessori di qualche coppia, quindi è numerabile, e $\xi < \omega_1$. Quindi $\theta \le \omega_1$. L'applicazione $\beta \mapsto (\beta, \beta)$ conserva l'ordine, quindi $\theta \ge \omega_1$.
2. Per il Capitolo 5, $\omega_1 \cdot \omega_1 \ge \omega_1 \cdot 2 = \omega_1 + \omega_1 > \omega_1$. Come insieme, $\omega_1 \cdot \omega_1$ è il tipo di un ordine su $\omega_1 \times \omega_1$, quindi il suo cardinale è $\aleph_1 \cdot \aleph_1 = \aleph_1$.
:::

::: solution exr:crd-monotone
Sia $f$ non decrescente. In ogni $x$ ha un limite sinistro $f(x^-)$ e un limite destro $f(x^+)$, con $f(x^-) \le f(x) \le f(x^+)$. In un punto di discontinuità, $f(x^-) < f(x^+)$. Gli intervalli aperti $(f(x^-), f(x^+))$ per punti $x$ di questo tipo distinti sono disgiunti, e ciascuno contiene un razionale, quindi l'insieme $D_f$ di questi punti è numerabile. In ogni $x \notin D_f$, $f(x)$ è il limite di $f(q)$ per i razionali $q \to x$. Quindi $f$ è determinata da $f \restriction \mathbb{Q}$ e $f \restriction D_f$. La funzione $f \restriction D_f$ è un sottoinsieme numerabile di $\mathbb{R}^2$, e ce ne sono $\mathfrak{c}$, per l'@exr:crd-countable-subsets con $\mathbb{R}^2 \approx \mathbb{R}$. Quindi ci sono al più $\mathfrak{c}^{\aleph_0} \cdot \mathfrak{c} = \mathfrak{c}$ funzioni di questo tipo. Le funzioni costanti ne danno $\mathfrak{c}$.
:::

::: solution exr:crd-countable-subsets
1. Ogni sottoinsieme non vuoto e numerabile di $\mathbb{R}$ è l'immagine di una successione $\omega \to \mathbb{R}$. Ci sono $\mathfrak{c}^{\aleph_0} = \mathfrak{c}$ successioni, quindi ci sono al più $\mathfrak{c}$ sottoinsiemi numerabili. I singoletti ne danno $\mathfrak{c}$.
2. Allo stesso modo, ci sono al più $\aleph_1^{\aleph_0}$ sottoinsiemi numerabili di $\omega_1$, e $\aleph_1^{\aleph_0} \le (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0}$, poiché $\aleph_1 \le 2^{\aleph_0}$. Ogni sottoinsieme di $\omega$ è un sottoinsieme numerabile di $\omega_1$, e questo ne dà $2^{\aleph_0}$.
:::

::: solution exr:crd-aleph-omega-power
Supponiamo che le funzioni da $\omega$ a $\omega_\omega$ siano $g_\xi$ per $\xi < \omega_\omega$. Per ogni $n$, l'insieme $\{g_\xi(n) : \xi < \omega_n\}$ ha al più $\aleph_n$ elementi, che è minore di $\aleph_\omega$. Quindi non è tutto $\omega_\omega$, e sia $h(n)$ l'elemento minimo di $\omega_\omega$ che non vi appartiene. Ogni $\xi < \omega_\omega$ è minore di qualche $\omega_n$, e allora $h(n) \ne g_\xi(n)$, quindi $h \ne g_\xi$. Quindi $h$ non è nella lista, il che è assurdo. Quindi $\aleph_\omega^{\aleph_0} \ne \aleph_\omega$. Poiché $\aleph_\omega \le \aleph_\omega^{\aleph_0}$, la potenza è maggiore. Il Capitolo 8 trasforma questa dimostrazione nel teorema di König.
:::

::: solution exr:crd-aleph-fixed-point
1. Per induzione, $\kappa_n < \kappa_{n + 1}$: $\kappa_0 = \omega < \omega_\omega = \kappa_1$, e se $\kappa_n < \kappa_{n + 1}$, allora $\omega_{\kappa_n} < \omega_{\kappa_{n + 1}}$. Quindi $\kappa$ è un ordinale limite, e i $\kappa_n$ vi sono cofinali. Per il caso 3 della @def:crd-aleph, $\omega_\kappa = \sup_{\alpha < \kappa} \omega_\alpha = \sup_n \omega_{\kappa_n} = \sup_n \kappa_{n + 1} = \kappa$.
2. Sia $\aleph_\mu = \mu$. Allora $\mu = \aleph_\mu \ge \omega = \kappa_0$. Se $\mu \ge \kappa_n$, allora $\mu = \omega_\mu \ge \omega_{\kappa_n} = \kappa_{n + 1}$. Quindi $\mu \ge \kappa_n$ per ogni $n$, e $\mu \ge \kappa$.
3. Come insieme, $\kappa = \bigcup_n \kappa_n$, e ogni $\kappa_n$ è un cardinale minore.
:::

::: solution exr:crd-hessenberg-paper
Questo è un esercizio di lettura. Cerca l'ordine che Hessenberg pone sulle coppie, e il passo in cui si dimostra che un insieme di coppie che precedono una coppia data ha cardinalità minore di $\aleph_\alpha$. Nel @thm:crd-hessenberg, quel passo è il quadrato $(\delta + 1) \times (\delta + 1)$ della @prop:crd-canonical-order, insieme all'ipotesi induttiva sull'aleph minore.
:::

::: solution exr:crd-hartogs-paper
Questo è un esercizio di lettura. Al posto di un ordinale, Hartogs costruisce un insieme ben ordinato a partire dai sottoinsiemi ben ordinati dell'insieme dato, e dimostra che è più grande di ciascuno di essi. Per il secondo risultato, sia $A$ un insieme. Per ipotesi, $A \preceq h(A)$ oppure $h(A) \preceq A$. Il secondo è falso, per il @thm:crd-hartogs. Quindi esiste un'iniezione $f \colon A \to h(A)$. Definisci $a < b$ in $A$ quando $f(a) < f(b)$. Allora $f$ è un isomorfismo su un sottoinsieme dell'ordinale $h(A)$, e $A$ ammette un buon ordinamento.
:::

::: solution exr:crd-cantor-1878
Questo è un esercizio di lettura. L'articolo dimostra che i punti di un quadrato possono essere messi in corrispondenza biunivoca con i punti di un segmento. La difficoltà è che un reale come $0.1000\dots$ è anche $0.0999\dots$, quindi alternare le cifre non dà subito una biiezione. Confronta il modo in cui l'articolo affronta questo problema con la @prop:crd-continuum, che non usa le cifre dei reali, e con l'@exr:crd-plane.
:::
