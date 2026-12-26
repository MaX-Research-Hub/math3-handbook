---
title: Soluzioni
source: content/A7-commutative-algebra/12-flatness/solutions.md
source_hash: "e8510730"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:flt-opening
1. No per $n \ge 2$: la moltiplicazione per $n$ è iniettiva su $\mathbb{Z}$, e diventa $0$ su $\mathbb{Z}/n \neq 0$ dopo il prodotto tensoriale. Per $n = 1$ l'anello di arrivo è l'anello nullo, che è il modulo nullo, ed è piatto.
2. $x^2y^5 = (xy)^2y^3 = t^2y^3$ e $3x^4y = 3t\,x^3$, quindi l'elemento è $t^2 \cdot y^3 + 3t \cdot x^3$.
3. È $k[x, u]/(x, xu - 1) = 0$, poiché $1 = xu - (xu - 1)$ appartiene all'ideale. La fibra è vuota.
:::

::: answer chk:flt-ideal-criterion
1. $I \cong A/(x) = k$, quindi $I \otimes_A M \cong k \otimes_A k \cong k$ non è $0$. Ma $\mu_I(x \otimes m) = xm = 0$. Quindi $\mu_I$ è l'applicazione nulla su un modulo non nullo, e $M$ non è piatto.
2. Per $I = 0$ il modulo $I \otimes_A M$ è $0$. Per $I = A$ l'applicazione $\mu_I$ è l'isomorfismo $A \otimes_A M \cong M$.
3. No. Sia $\mathfrak{m} = (2, x)$. Lo spazio $\mathfrak{m}/\mathfrak{m}^2$ su $\mathbb{F}_2$ ha base $2, x$. Siano $f_2$ e $f_x$ le due coordinate della classe di $f \in \mathfrak{m}$. L'applicazione bilineare $(f, g) \mapsto f_2 g_x$ a valori in $\mathbb{F}_2$ induce un'applicazione su $\mathfrak{m} \otimes \mathfrak{m}$ che manda $2 \otimes x - x \otimes 2$ in $1$. Quindi questo elemento non è $0$, e $\mu_{\mathfrak{m}}$ lo manda in $2x - x \cdot 2 = 0$.
:::

::: answer chk:flt-equational
1. Qui $a = (4, -6)$ e la colonna $x$ ha gli elementi $3, 2$. Prendiamo $q = 1$, la colonna $B$ con gli elementi $3, 2$, e $y = 1$. Allora $x = By$ e $aB = 12 - 12 = 0$.
2. Una forma banale sarebbe $\bar 1 = \sum_j b_j y_j$ con $x b_j = 0$ in $k[x]$. Allora tutti i $b_j = 0$, quindi $\bar 1 = 0$, il che è falso.
3. No. Supponiamo $x = \sum_j b_{1j}y_j$ e $y = \sum_j b_{2j}y_j$ con $y_j \in (x, y)$ e $y b_{1j} - x b_{2j} = 0$. Allora $b_{1j} = x c_j$ e $b_{2j} = y c_j$ con $c_j \in k[x, y]$, poiché $x$ divide $yb_{1j}$. Quindi $x = x\sum_j c_jy_j$, e $1 = \sum_j c_j y_j$ appartiene a $(x, y)$. Questo è falso.
:::

::: answer chk:flt-local
1. $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$, quindi $\mathbb{Z}/2$ è un addendo diretto del modulo libero di rango $1$. È proiettivo e piatto. Non è libero, poiché un modulo libero finito non nullo ha almeno $6$ elementi.
2. La matrice di presentazione ha una colonna con gli elementi $1, 2$. Quindi $\operatorname{Fitt}_0 = 0$, poiché non ci sono minori $2 \times 2$, e $\operatorname{Fitt}_1 = (1, 2) = \mathbb{Z}$. Per la @prop:flt-projective il modulo è localmente libero di rango $1$, quindi è piatto. È addirittura libero, con la classe di $(0, 1)$ come base.
3. No. Supponiamo che $\mathfrak{m}_{\mathfrak{m}}$ sia libero su $A_{\mathfrak{m}}$, con $A = k[x, y]$. Servono due generatori, poiché $\mathfrak{m}/\mathfrak{m}^2$ ha dimensione $2$, quindi il suo rango è $2$. Localizzando ancora in $(0)$ si ottiene il campo $k(x, y)$, di dimensione $1$ su sé stesso, una contraddizione.
:::

::: answer chk:flt-faithful
1. No. I primi di $\mathbb{Z}_{(2)}$ sono $(0)$ e $(2)$. L'applicazione non raggiunge $(p)$ per ogni primo dispari $p$, e $p\mathbb{Z}_{(2)} = \mathbb{Z}_{(2)}$.
2. L'immagine di $\operatorname{Spec} A_f$ è $D(f)$. È tutto $\operatorname{Spec} A$ esattamente quando $f$ non appartiene a nessun ideale primo, cioè quando $f$ è invertibile.
3. Per $I = (2)$ si ha $I\mathbb{Q} = \mathbb{Q}$, che si contrae in $\mathbb{Z} \ne (2)$.
:::

::: answer chk:flt-going-down
1. La base ha dimensione $1$, e $\mathbb{Z}_{(p)}[x]_{(p, x)}$ ha dimensione $2$. L'anello della fibra è $\mathbb{F}_p[x]_{(x)}$, di dimensione $1$, e $2 = 1 + 1$.
2. $B/\mathfrak{m}B$ è il campo $B/\mathfrak{n}$, di dimensione $0$. Quindi $\dim B = \dim A$.
3. No. Il primo $(0)$ di $\mathbb{Z}/2$ sta sopra $(2)$, e $(0) \subset (2)$, ma nessun primo di $\mathbb{Z}/2$ sta sopra $(0)$.
:::

::: answer chk:flt-completion
1. $(2)^n = (2)$ per $n \ge 1$, quindi $\hat{A} = A/(2) = \mathbb{F}_2$. È un addendo diretto di $\mathbb{Z}/6$, quindi è piatto. L'ideale massimale $(3)$ non contiene $I$, e $3\mathbb{F}_2 = \mathbb{F}_2$. Quindi $\hat{A}$ non è fedelmente piatto, come afferma il punto 2.
2. No. L'elemento $x - 1$ è un elemento invertibile di $k[[x, y]]$, quindi l'ideale massimale $(x - 1, y)$ genera tutto l'anello. Nel punto 2 della @prop:flt-completion, $(x, y)$ non è contenuto in ogni ideale massimale.
3. La piattezza riguarda $\mathbb{Z}_p \otimes -$. L'inclusione $\mathbb{Z} \to \mathbb{Q}$ induce l'applicazione iniettiva $\mathbb{Z}_p \to \mathbb{Z}_p \otimes \mathbb{Q}$. Il completamento dà $\mathbb{Z}_p \to \hat{\mathbb{Q}} = 0$, che non è iniettiva. I due funtori sono diversi su $\mathbb{Q}$, perché $\mathbb{Q}$ non è finitamente generato.
:::

::: answer chk:flt-families
1. Sì. Il polinomio $x^2 - ty$ ha grado $1$ in $t$, con coefficienti $x^2$ e $-y$, che non hanno fattori comuni. Quindi è irriducibile e l'anello è un dominio. Un elemento non nullo di $k[t]$ non è multiplo di $x^2 - ty$, quindi $k[t]$ si immerge. Dunque l'anello è privo di torsione ed è piatto per la @prop:flt-pid. La fibra sopra $t = 0$ è $k[x, y]/(x^2)$, che non è ridotta. Per $t = c \neq 0$ la fibra è $k[x, y]/(x^2 - cy) \cong k[x]$.
2. L'anello è $\mathbb{Z}[\frac1n]$ per $n \neq 0$ e l'anello nullo per $n = 0$. Entrambi sono piatti, quindi la prima risposta è: per ogni $n$. È fedelmente piatto solo per $n = \pm 1$. Ogni divisore primo di $n$ diventa un elemento invertibile, e l'anello nullo non è fedelmente piatto su $\mathbb{Z}$.
3. Il modulo è $\mathbb{Z}^{3 - 2} = \mathbb{Z}$. È libero di rango $1$, quindi è piatto.
:::

## Esercizi

::: solution exr:flt-rationals
Sia $I = (n)$. Per $n = 0$ non c'è nulla da dimostrare. Per $n \neq 0$ ogni elemento di $I \otimes \mathbb{Q}$ è della forma $n \otimes q$, poiché $na \otimes q' = n \otimes aq'$. Se $\mu_I(n \otimes q) = nq = 0$, allora $q = 0$. Quindi $\mu_I$ è iniettiva per ogni ideale, e $\mathbb{Q}$ è piatto.

Per $\mathbb{Z}/2$ prendiamo $I = (2) \cong \mathbb{Z}$. Allora $I \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$ ha l'elemento non nullo $2 \otimes \bar 1$, e $\mu_I(2 \otimes \bar 1) = \bar 2 = 0$. L'applicazione iniettiva $\mathbb{Z} \to \mathbb{Z}$, $n \mapsto 2n$, diventa l'applicazione nulla $\mathbb{Z}/2 \to \mathbb{Z}/2$.
:::

::: solution exr:flt-summand
Supponiamo che $M = M_1 \oplus M_2$ sia piatto e che $N' \to N$ sia iniettiva. Il prodotto tensoriale rispetta le somme dirette, quindi $N' \otimes_A M \to N \otimes_A M$ è la somma diretta delle due applicazioni $N' \otimes_A M_i \to N \otimes_A M_i$. Una somma diretta di applicazioni è iniettiva solo se entrambe lo sono. Dunque $M_1$ è piatto.

Un sottomodulo di un modulo piatto non è necessariamente piatto. Nell'@ex:flt-maximal-ideal l'ideale $(x, y)$ di $k[x, y]$ è un sottomodulo del modulo libero $k[x, y]$ e non è piatto.
:::

::: solution exr:flt-not-faithful
$\mathbb{Q}$ è una localizzazione di $\mathbb{Z}$, quindi è piatto. Non è fedelmente piatto, perché $\mathbb{Z}/2 \neq 0$ e $\mathbb{Z}/2 \otimes \mathbb{Q} = 0$. La successione $\mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0$ non è esatta nel secondo $\mathbb{Z}$. Dopo il prodotto tensoriale diventa $\mathbb{Q} \xrightarrow{2} \mathbb{Q} \to 0$, che è esatta.

L'applicazione $\mathbb{Z} \to S^{-1}\mathbb{Z}$ è piatta, quindi per il @thm:flt-faithful è fedelmente piatta esattamente quando nessun numero primo $p$ soddisfa $pS^{-1}\mathbb{Z} = S^{-1}\mathbb{Z}$. Questa equazione vale esattamente quando $p$ divide un elemento di $S$. Dunque la condizione è $S \subseteq \{1, -1\}$, e allora $S^{-1}\mathbb{Z} = \mathbb{Z}$.
:::

::: solution exr:flt-dedekind
1. Sia $A$ un dominio, $M$ piatto e $a \ne 0$ in $A$. La moltiplicazione $a : A \to A$ è iniettiva, quindi $a : M \to M$ è iniettiva dopo il prodotto tensoriale. Dunque $am = 0$ implica $m = 0$.
2. Sia $(a/s)(x/u) = 0$ in $M_{\mathfrak{m}}$ con $a/s \neq 0$. Esiste un $v \notin \mathfrak{m}$ tale che $vax = 0$ in $M$. Poiché $va \neq 0$ e $M$ è privo di torsione, $x = 0$. Quindi $M_{\mathfrak{m}}$ è privo di torsione. L'anello $A_{\mathfrak{m}}$ è un campo o un anello di valutazione discreta (@prop:dede-local), in entrambi i casi un dominio a ideali principali. Per il @thm:injf-flat-torsion-free, $M_{\mathfrak{m}}$ è piatto su $A_{\mathfrak{m}}$.
3. Per la @prop:flt-local un modulo che è piatto in ogni ideale massimale è piatto. Questo insieme al punto 1 dimostra la proposizione. Il modulo $\mathbb{Z}[\sqrt{-5}]/(3)$ non è $0$ e $3$ lo annulla. Ha torsione, quindi non è piatto.
:::

::: solution exr:flt-xy-family
1. Abbiamo $B \cong k[x, y]$ con $t = xy$. Questo è un dominio e $k[t] \to k[x, y]$ è iniettiva, poiché le potenze $(xy)^n$ sono monomi diversi. Quindi $B$ non ha torsione sul dominio a ideali principali $k[t]$ ed è piatto.

Per la base, consideriamo $t^a x^i = x^{a + i}y^a$ con $i \geq 0$ e $t^a y^j = x^a y^{a + j}$ con $j \ge 1$. I primi sono i monomi con esponente di $x$ almeno pari a quello di $y$, i secondi sono gli altri, e ogni monomio compare una sola volta. Una relazione lineare $\sum_i f_i(t)x^i + \sum_j g_j(t)y^j = 0$ è quindi una relazione tra monomi diversi. Dunque tutti i coefficienti di tutti gli $f_i$ e $g_j$ sono $0$.
2. Sì, poiché $B$ è un modulo libero e non $0$. Geometricamente, ogni curva $xy = c$ è non vuota.
3. $x^i \cdot y^j = t^j x^{i - j}$ se $i \geq j$, e $t^i y^{j - i}$ se $i < j$. Nella fibra sopra $t = 0$ il prodotto è $0$ quando $i, j \ge 1$, come deve essere in $k[x, y]/(xy)$.
:::

::: solution exr:flt-axes
1. In $B$ vale la relazione $x \cdot y = 0$, con coefficiente $x \in A$ ed elemento $y \in B$. Se fosse banale, allora $y = \sum_j b_j y_j$ con $b_j \in A$ e $x b_j = 0$. Poiché $A$ è un dominio, $b_j = 0$, quindi $y = 0$. Ma $y \neq 0$ in $B$. Per il @thm:flt-equational, $B$ non è piatto.
2. Ogni elemento di $I \otimes_A B$ è della forma $x \otimes b$ per un unico $b$, poiché $I \cong A$. Va in $xb$. Scriviamo $b = c + xf(x) + yg(y)$ con $c \in k$. Allora $xb = cx + x^2f(x)$, che è $0$ solo per $c = 0$ e $f = 0$. Quindi il nucleo è costituito dagli elementi $x \otimes yg(y)$ ed è isomorfo a $yB$.
3. Per $\mathfrak{p} \neq (x)$ l'elemento $x$ è un elemento invertibile di $A_{\mathfrak{p}}$. Allora $xy = 0$ dà $y = 0$ in $B_{\mathfrak{p}}$, quindi $B_{\mathfrak{p}} = A_{\mathfrak{p}}$ è piatto. Per $\mathfrak{p} = (x)$ sia $s \in k[x]$ con $s(0) \neq 0$. Allora $sy = s(0)y \neq 0$, quindi $y \ne 0$ in $B_{\mathfrak{p}}$, mentre $xy = 0$. Quindi $B_{\mathfrak{p}}$ ha torsione sul dominio $A_{\mathfrak{p}}$ e non è piatto. La risposta è tutti i primi tranne $(x)$.
:::

::: solution exr:flt-local
1. L'applicazione $n \otimes m \mapsto n \otimes m/1$ ha come inversa $n \otimes (m/s) \mapsto \frac1s n \otimes m$. L'inversa è ben definita. Se $m/s = m'/s'$, esiste un $u \notin \mathfrak{p}$ tale che $us'm = usm'$, e
$$ \tfrac{1}{s}n \otimes m = \tfrac{1}{uss'}n \otimes us'm = \tfrac{1}{uss'}n \otimes usm' = \tfrac{1}{s'}n \otimes m' . $$
   Le due applicazioni sono compatibili con le applicazioni di $N$. Sia $M$ piatto su $A$ e $N' \to N$ un'applicazione iniettiva di $A_{\mathfrak{p}}$-moduli. Allora $N' \otimes_A M \to N \otimes_A M$ è iniettiva, e questa è $N' \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{p}} \to N \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{p}}$. Quindi $M_{\mathfrak{p}}$ è piatto su $A_{\mathfrak{p}}$.
2. La localizzazione di $N \otimes_A M$ in $\mathfrak{m}$ è $A_{\mathfrak{m}} \otimes_A N \otimes_A M \cong N_{\mathfrak{m}} \otimes_A M$. Per il punto 1 questa è $N_{\mathfrak{m}} \otimes_{A_{\mathfrak{m}}} M_{\mathfrak{m}}$. Ora supponiamo che tutti i $M_{\mathfrak{m}}$ siano piatti e sia $N' \to N$ un'applicazione iniettiva di $A$-moduli. Allora $N'_{\mathfrak{m}} \to N_{\mathfrak{m}}$ è iniettiva, e lo è anche l'applicazione dopo il prodotto tensoriale con $M_{\mathfrak{m}}$. Questa è la localizzazione di $N' \otimes_A M \to N \otimes_A M$ in $\mathfrak{m}$. Per la @prop:lclz-exact-local l'applicazione $N' \otimes_A M \to N \otimes_A M$ è iniettiva. Quindi $M$ è piatto.

Il punto 3 è un caso particolare del punto 2 della proposizione, quindi i tre punti sono equivalenti.
:::

::: solution exr:flt-local-faithful
Siano $\mathfrak{m}$ e $\mathfrak{n}$ gli ideali massimali di $A$ e $B$.

1. Se $\varphi$ è fedelmente piatto, allora $\mathfrak{m}B \neq B$ per il @thm:flt-faithful. Un ideale proprio dell'anello locale $B$ è contenuto in $\mathfrak{n}$. Quindi $\varphi(\mathfrak{m}) \subseteq \mathfrak{m}B \subseteq \mathfrak{n}$ e $\varphi$ è locale. L'applicazione $\mathbb{Z}_{(p)} \to \mathbb{Q}$ è un'applicazione piatta tra anelli locali. Non è locale, poiché $p$ appartiene all'ideale massimale di $\mathbb{Z}_{(p)}$ e la sua immagine è invertibile. Quindi non è fedelmente piatta.
2. Per il @cor:flt-local-faithful, $\varphi$ è fedelmente piatto, quindi vale l'@eq:flt-contract. Con $I = 0$ afferma che $\varphi$ è iniettiva. Quindi $A$ è isomorfo a un sottoanello di $B$, ed è un dominio d'integrità se $B$ lo è. Sia $B$ noetheriano e $I_1 \subseteq I_2 \subseteq \cdots$ una catena di ideali di $A$. La catena $I_1B \subseteq I_2B \subseteq \cdots$ si arresta. Poiché $I_n = \varphi^{-1}(I_nB)$, si arresta anche la prima catena.
:::

::: solution exr:flt-not-projective
1. Ogni $a \in A$ soddisfa $a^2 = a$, poiché questo vale in $\mathbb{F}_2$. Per $a, b \in A$ poniamo $e = a + b + ab$. Allora $ae = a + ab + ab = a$ e $be = b$, quindi $(a, b) = (e)$. Per induzione ogni ideale finitamente generato è $J = (e)$ con $e^2 = e$. Allora $A = eA \oplus (1 - e)A$, quindi $J$ è un addendo diretto di $A$. Perciò $J \otimes_A M \to A \otimes_A M$ è iniettiva per ogni modulo $M$. Per il @thm:flt-ideal-criterion ogni $A$-modulo è piatto.
2. Supponiamo che $A/I$ sia proiettivo. Allora $A \to A/I$ si spezza e $I$ è un addendo diretto di $A$. La proiezione $A \to I$ è suriettiva, quindi $I$ è generato dall'immagine $e$ di $1$. La successione $e$ ha un numero finito di $1$. Ogni multiplo di $e$ è $0$ dovunque $e$ è $0$. Quindi la successione con un solo $1$, in una posizione dove $e$ è $0$, appartiene a $I$ ma non a $(e)$. Questa è una contraddizione.
:::

::: solution exr:flt-cusp
1. L'estensione è intera, poiché $x$ è radice di $T^2 - x^2$, ed entrambi gli anelli sono domini. Per il @cor:intx-dimension, $\dim A = \dim k[x] = 1$. Siano $\mathfrak{p}_0 \subseteq \mathfrak{p}_1$ primi di $A$ e $\mathfrak{q}_1$ un primo di $B$ sopra $\mathfrak{p}_1$. Se $\mathfrak{p}_0 = \mathfrak{p}_1$, prendiamo $\mathfrak{q}_0 = \mathfrak{q}_1$. Altrimenti, $\mathfrak{p}_0 = (0)$ e $\mathfrak{q}_0 = (0)$ sta sopra di esso.
2. $\mathfrak{p}$ è formato dagli elementi di $A$ con termine noto $0$, quindi $\mathfrak{p} = (x^2, x^3)A$ e $\mathfrak{p}B = x^2B$. L'anello della fibra $k[x]/(x^2)$ ha base $1, x$. Supponiamo che $B$ sia piatto su $A$. Allora $B_{\mathfrak{p}}$ è piatto su $A_{\mathfrak{p}}$ per la @prop:flt-local. È finitamente generato, poiché $B = A + Ax$. Quindi è libero per il @thm:flt-local-free. Il suo rango è la dimensione di $B_{\mathfrak{p}}/\mathfrak{p}B_{\mathfrak{p}} = B/\mathfrak{p}B$, che è $2$. Localizziamo ancora in $(0)$. Il campo delle frazioni di $A$ contiene $x = x^3/x^2$, quindi è $k(x)$. Allora $B$ diventa $k(x)$, di rango $1$. Questa è una contraddizione.
:::

::: solution exr:flt-ideal-criterion
1. Per $n = 0$ non c'è nulla da dimostrare. Per $n \ge 1$ sia $K_1 = K \cap A^{n - 1}$, gli elementi di $K$ con ultima coordinata $0$, e sia $I$ l'ideale delle ultime coordinate di $K$. La successione $0 \to K_1 \to K \to I \to 0$ è esatta, quindi $K_1 \otimes_A M \to K \otimes_A M \to I \otimes_A M \to 0$ è esatta. Sia $z \in K \otimes_A M$ che va a $0$ in $M^n$. La sua immagine in $I \otimes_A M$ va a $0$ in $M$, l'ultima coordinata. Poiché $\mu_I$ è iniettiva, questa immagine è $0$. Dunque $z$ proviene da un certo $z_1 \in K_1 \otimes_A M$. L'immagine di $z_1$ in $M^{n - 1} \subseteq M^n$ è l'immagine di $z$, che è $0$. Per induzione $z_1 = 0$, quindi $z = 0$.
2. Sia $K \subseteq L \subseteq A^n$. Allora $N' \otimes_A M$ è $L \otimes_A M$ modulo l'immagine di $K \otimes_A M$, e $N \otimes_A M$ è $M^n$ modulo l'immagine di $K \otimes_A M$. Sia $z \in N' \otimes_A M$ che va a $0$ in $N \otimes_A M$ e solleviamolo a $w \in L \otimes_A M$. L'immagine di $w$ in $M^n$ è l'immagine di un certo $v \in K \otimes_A M$. Sia $v'$ l'immagine di $v$ in $L \otimes_A M$. Allora $w - v'$ va a $0$ in $M^n$. Per il punto 1 applicato a $L$, $w = v'$. Dunque $z = 0$.
3. Siano $N' \subseteq N$ moduli qualsiasi, e sia $z = \sum_i n_i \otimes m_i \in N' \otimes_A M$ che va a $0$ in $N \otimes_A M$. Il prodotto tensoriale è il quoziente del gruppo abeliano libero sulle coppie rispetto alle relazioni bilineari. Quindi il fatto che $\sum_i n_i \otimes m_i = 0$ in $N \otimes_A M$ usa un numero finito di relazioni, che contengono un numero finito di elementi di $N$. Sia $N_0$ il sottomodulo di $N$ generato da essi e dagli $n_i$, e $N_0' \subseteq N_0$ il sottomodulo generato dagli $n_i$. L'elemento $z_0 = \sum_i n_i \otimes m_i$ di $N_0' \otimes_A M$ va a $0$ in $N_0 \otimes_A M$. Per il punto 2, $z_0 = 0$. L'applicazione $N_0' \otimes_A M \to N' \otimes_A M$ manda $z_0$ in $z$, quindi $z = 0$.
:::

::: solution exr:flt-equational
1. Per $m = 1$ il punto 3 coincide con il punto 2. Sia $m \geq 2$ e $Px = 0$. Sia $p$ la prima riga di $P$ e $P'$ la matrice formata dalle altre righe. La relazione $px = 0$ è banale, quindi $x = B_1 y_1$ con $pB_1 = 0$. Allora $(P'B_1)y_1 = P'x = 0$ e $P'B_1$ ha $m - 1$ righe. Per induzione $y_1 = B_2 y$ con $P'B_1B_2 = 0$. Poniamo $B = B_1B_2$. Allora $x = By$, $pB = (pB_1)B_2 = 0$ e $P'B = 0$, quindi $PB = 0$.
2. Siano $e_1, \dots, e_n$ generatori di $N$, e sia $P$ una matrice le cui righe generano le relazioni tra essi. Sia $f : N \to M$ lineare e $x$ la colonna degli $f(e_i)$. Allora $Px = 0$, quindi $x = By$ con $PB = 0$ e $y \in M^q$. Le righe di $B$ soddisfano le relazioni di $N$, quindi $e_i \mapsto (b_{i1}, \dots, b_{iq})$ definisce un'applicazione lineare $g : N \to A^q$. Sia $h : A^q \to M$ l'applicazione che manda il $j$-esimo vettore della base in $y_j$. Allora $hg(e_i) = \sum_j b_{ij}y_j = x_i = f(e_i)$, quindi $f = hg$.
3. Sia $\sum_i a_i x_i = 0$ in $M$ e sia $N$ il quoziente di $A^n$ modulo il sottomodulo generato da $(a_1, \dots, a_n)$. È finitamente presentato e $e_i \mapsto x_i$ definisce un'applicazione lineare $N \to M$. Scriviamola come $N \xrightarrow{g} A^q \xrightarrow{h} M$. Sia $g(e_i) = (b_{i1}, \dots, b_{iq})$ e sia $y_j$ l'immagine del $j$-esimo vettore della base tramite $h$. Allora $x_i = \sum_j b_{ij}y_j$. Applicando $g$ a $\sum_i a_i e_i = 0$ si ottiene $\sum_i a_ib_{ij} = 0$ per ogni $j$. Quindi la relazione è banale e $M$ è piatto per il @thm:flt-equational.
:::

::: solution exr:flt-going-down
1. L'anello $D = A_{\mathfrak{p}}/\mathfrak{p}'A_{\mathfrak{p}}$ è una localizzazione del dominio $A/\mathfrak{p}'$. Quindi è un dominio con campo delle frazioni $k(\mathfrak{p}')$, e $D \to k(\mathfrak{p}')$ è iniettiva. Per il punto 3 della @prop:flt-base-change, $B_{\mathfrak{q}}$ è piatto su $A_{\mathfrak{p}}$. Quindi $B_{\mathfrak{q}}/\mathfrak{p}'B_{\mathfrak{q}} \to B_{\mathfrak{q}} \otimes_A k(\mathfrak{p}')$ è iniettiva. Il primo membro non è $0$, perché $\mathfrak{p}'B_{\mathfrak{q}} \subseteq \mathfrak{q}B_{\mathfrak{q}} \neq B_{\mathfrak{q}}$. Quindi il secondo membro, che è l'anello della fibra di $A \to B_{\mathfrak{q}}$ sopra $\mathfrak{p}'$, non è $0$. Ha un ideale primo, che dà un primo di $B_{\mathfrak{q}}$ sopra $\mathfrak{p}'$ per il @thm:lclz-fibre. Per il @thm:lclz-prime-correspondence questo primo è $\mathfrak{q}'B_{\mathfrak{q}}$ con un primo $\mathfrak{q}' \subseteq \mathfrak{q}$ di $B$, e $\mathfrak{q}'$ sta sopra $\mathfrak{p}'$.
2. Sia $\mathfrak{p}_1$ il primo di $A$ sotto $\mathfrak{q}$. Allora $\mathfrak{p} \subseteq \mathfrak{p}_1$, poiché $\mathfrak{p}B \subseteq \mathfrak{q}$. Per il going down esiste un primo $\mathfrak{q}' \subseteq \mathfrak{q}$ sopra $\mathfrak{p}$. Contiene $\mathfrak{p}B$, e $\mathfrak{q}$ è minimale con questa proprietà, quindi $\mathfrak{q}' = \mathfrak{q}$. Dunque $\mathfrak{q}$ sta sopra $\mathfrak{p}$.

Per $k[x, y] \to k[x, u]$ con $y \mapsto xu$ e $\mathfrak{p} = (y)$ l'ideale esteso è $(xu)$. I suoi primi minimali sono $(x)$ e $(u)$. Il primo $(x)$ contiene $x$ e $xu$, quindi sta sopra $(x, y)$ e non sopra $(y)$.
:::

::: solution exr:flt-blow-up
1. Sia $\mathfrak{q} = (x, u)$, che sta sopra $\mathfrak{p} = (x, y)$. Se $\varphi$ fosse piatto, allora $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ sarebbe un omomorfismo locale piatto di anelli locali noetheriani. Entrambi gli anelli hanno dimensione $2$. L'anello della fibra $B_{\mathfrak{q}}/\mathfrak{p}B_{\mathfrak{q}} = B_{\mathfrak{q}}/xB_{\mathfrak{q}} \cong k[u]_{(u)}$ ha dimensione $1$. Ma $2 \ne 2 + 1$, in contraddizione con la @prop:flt-dimension-formula.
2. Sia $x \notin \mathfrak{q}$. Allora $x \notin \mathfrak{p}$. Dopo aver invertito $x$, l'applicazione $k[x, y]_x \to k[x, u]_x$ è un isomorfismo, con inverso $u \mapsto y/x$. Quindi $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ è un isomorfismo, ed è piatto.

Sia $x \in \mathfrak{q}$. Allora $\mathfrak{q}$ contiene anche $xu$, quindi $\mathfrak{p} \supseteq (x, y)$. Questo ideale è massimale, quindi $\mathfrak{p} = (x, y)$ e $\dim A_{\mathfrak{p}} = 2$. L'anello della fibra è $B_{\mathfrak{q}}/xB_{\mathfrak{q}}$, e $x$ non è un divisore dello zero del dominio $B_{\mathfrak{q}}$. Per la @prop:hsam-hypersurface la sua dimensione è $\dim B_{\mathfrak{q}} - 1$. Se l'applicazione fosse piatta, l'@eq:flt-dimension darebbe $\dim B_{\mathfrak{q}} = 2 + \dim B_{\mathfrak{q}} - 1$, il che è falso.
:::

::: solution exr:flt-serre
1. Sia $s \ge 1$. Un polinomio con termine noto non nullo è invertibile modulo la $s$-ésima potenza dell'ideale $(x_1, \dots, x_n)$ di $\mathbb{C}[x_1, \dots, x_n]$. Quindi $A/\mathfrak{m}^s$ è l'anello dei polinomi modulo i termini di grado almeno $s$, con i monomi di grado minore di $s$ come base.

Sia $h \in H$. Allora $h = g + r$ con un polinomio $g$ di grado minore di $s$ e una serie $r$ i cui termini hanno grado almeno $s$. Assegniamo ogni termine di $r$ a un monomio di grado $s$ che lo divide. Allora $r = \sum_{\alpha} x^\alpha r_\alpha$ sui monomi $x^\alpha$ di grado $s$. Ciascun $x^\alpha r_\alpha$ è una parte di una serie assolutamente convergente, quindi $r_\alpha$ converge vicino a $0$. Dunque $r \in \mathfrak{n}^s$. Viceversa ogni elemento di $\mathfrak{n}^s$ ha solo termini di grado almeno $s$. Quindi $H/\mathfrak{n}^s$ ha la stessa base, e $A/\mathfrak{m}^s \to H/\mathfrak{n}^s$ è un isomorfismo. I limiti inversi rispetto a $s$ quindi coincidono, e sono il completamento dell'anello dei polinomi rispetto all'ideale delle variabili, che è $C$ per la @prop:acmp-power-series.
2. Sia $N' \to N$ un'applicazione iniettiva di $A$-moduli e sia $K$ il nucleo di $H \otimes_A N' \to H \otimes_A N$. Poiché $C$ è piatto su $H$, il modulo $C \otimes_H K$ è il nucleo di $C \otimes_H (H \otimes_A N') \to C \otimes_H (H \otimes_A N)$. Per l'@eq:flt-cancel questa è l'applicazione $C \otimes_A N' \to C \otimes_A N$, che è iniettiva perché $C$ è piatto su $A$. Dunque $C \otimes_H K = 0$. Poiché $C$ è fedelmente piatto su $H$, si ha $K = 0$. Quindi $H$ è piatto su $A$.
3. $A$ e $H$ sono anelli locali noetheriani con completamento $C$. Per la @prop:flt-completion, $C$ è piatto su $A$ e fedelmente piatto su $H$. Per il punto 2, $H$ è piatto su $A$. L'omomorfismo $A \to H$ è locale, poiché $\mathfrak{m}H = \mathfrak{n}$. Per il @cor:flt-local-faithful è fedelmente piatto.

Sia $I$ l'ideale di $A$ generato da $f_1, \dots, f_m$. Allora $f \in IH \cap A = I$ per l'@eq:flt-contract. Quindi $f = \sum_i (g_i/g)f_i$ con polinomi $g_i$ e un denominatore comune $g$ tale che $g(0) \neq 0$. Perciò $gf = \sum_i g_if_i$ nell'anello dei polinomi.
:::

::: solution exr:flt-local-criterion
Tutti i prodotti tensoriali sono su $A$.

1. Sia $0 \to X' \to Y' \to N \to 0$ una successione esatta e sia $P \subseteq Y' \times F$ il modulo delle coppie con la stessa immagine in $N$. La proiezione $P \to F$ è suriettiva con nucleo $X'$, e $P \to Y'$ è suriettiva con nucleo $X$. Poiché $F$ è libero, la prima proiezione si spezza, quindi $P \cong X' \oplus F$ e $X' \otimes M \to P \otimes M$ è iniettiva.

Sia $z \in X' \otimes M$ che va in $0$ in $Y' \otimes M$, e sia $z_P$ la sua immagine in $P \otimes M$. La successione $X \otimes M \to P \otimes M \to Y' \otimes M$ è esatta, quindi $z_P$ è l'immagine di un certo $w \in X \otimes M$. La composizione $X' \to P \to F$ è $0$, quindi $z_P$ va in $0$ in $F \otimes M$. La composizione $X \to P \to F$ è l'inclusione, quindi $w$ va in $0$ in $F \otimes M$. Per ipotesi $w = 0$. Dunque $z_P = 0$ e $z = 0$. Perciò $N$ è buono.

Per $N = A/\mathfrak{m}$ si usa $0 \to \mathfrak{m} \to A \to A/\mathfrak{m} \to 0$. L'ipotesi è che $\mu_{\mathfrak{m}}$ sia iniettiva.
2. Scegliamo un modulo libero $F$ con un'applicazione suriettiva $F \to N$ e nucleo $X$. Sia $X_1$ la controimmagine di $N_1$ in $F$. Allora $X \subseteq X_1 \subseteq F$ con $X_1/X \cong N_1$ e $F/X_1 \cong N/N_1$. Poiché questi sono buoni, $X \otimes M \to X_1 \otimes M$ e $X_1 \otimes M \to F \otimes M$ sono iniettive. Quindi la composizione è iniettiva e $N$ è buono per il punto 1. Il modulo nullo è buono. Un modulo di lunghezza finita ha una serie di composizione con fattori $A/\mathfrak{m}$, quindi è buono per induzione sulla lunghezza.
3. Sia $n \ge 1$ e $I_n = I \cap \mathfrak{m}^n$. L'applicazione $I/I_n \to A/\mathfrak{m}^n$ è iniettiva e il suo conucleo $A/(I + \mathfrak{m}^n)$ ha lunghezza finita. Per il punto 2, $(I/I_n) \otimes M \to (A/\mathfrak{m}^n) \otimes M = M/\mathfrak{m}^nM$ è iniettiva. L'immagine di $z$ in $(I/I_n) \otimes M$ va nella classe di $\mu_I(z) = 0$. Quindi è $0$, e $z$ appartiene all'immagine di $I_n \otimes M$ in $I \otimes M$, per esattezza a destra.

Per il @thm:acmp-artin-rees esiste un $c$ tale che $I_n = \mathfrak{m}^{n - c}I_c \subseteq \mathfrak{m}^{n - c}I$ per ogni $n \ge c$. Quindi $z \in \mathfrak{m}^{n - c}(I \otimes M) \subseteq \mathfrak{n}^{n - c}(I \otimes M)$ per ogni $n \geq c$. Qui $B$ agisce su $I \otimes M$ attraverso $M$. Il $B$-modulo $I \otimes M$ è finitamente generato, dai prodotti dei generatori di $I$ e di $M$. Per il @thm:acmp-krull-intersection l'intersezione dei $\mathfrak{n}^j(I \otimes M)$ è $0$. Quindi $z = 0$, e $\mu_I$ è iniettiva per ogni ideale $I$. Per il @thm:flt-ideal-criterion, $M$ è piatto su $A$.
:::

::: solution exr:flt-compute
In $(0, 0)$ le equazioni sono $x = 0$ e $xu = 0$, e la fibra è la retta $x = 0$, di dimensione $1$. In $(1, 0)$ sono $x = 1$, $xu = 0$, con il solo punto $(1, 0)$. In $(1, 2)$ sono $x = 1$, $xu = 2$, con il solo punto $(1, 2)$. Entrambi hanno dimensione $0$.

Per $(x, u) \mapsto (x^2, u^2)$ le equazioni sopra $(a, b)$ sono $x^2 = a$ e $u^2 = b$. Quindi tutte e tre le fibre sono finite e non vuote, di dimensione $0$. L'anello $k[x, u]$ è libero su $k[x^2, u^2]$ con base $1, x, u, xu$, perciò questa applicazione è piatta. Per l'@eq:flt-height tutte le sue fibre nei punti chiusi hanno dimensione $2 - 2 = 0$. La prima applicazione non è piatta, e la dimensione delle sue fibre salta.
:::

::: solution exr:flt-lean
Il lemma `Module.free_of_flat_of_isLocalRing` chiede solo un modulo finitamente generato. Lean riconosce da solo che un modulo di presentazione finita è finitamente generato.

```lean
import Mathlib

example (A M : Type*) [CommRing A] [IsLocalRing A] [AddCommGroup M] [Module A M]
    [Module.FinitePresentation A M] [Module.Flat A M] : Module.Free A M := by
  exact Module.free_of_flat_of_isLocalRing
```
:::
