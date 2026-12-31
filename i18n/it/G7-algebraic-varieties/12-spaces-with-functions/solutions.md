---
title: Soluzioni
source: content/G7-algebraic-varieties/12-spaces-with-functions/solutions.md
source_hash: "f55f6ec4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:vspc-opening
1. Sì. Poiché $\operatorname{char} k \ne 2$, possiamo usare la coordinata $s' = s/2$ sulla seconda pagina. Allora $s' = 1/t$, ed è esattamente l'incollamento di $\mathbb{P}^1$.
2. Le coppie con $f(t) = g(t)$ per ogni $t \ne 0$. Allora $f$ e $g$ sono lo stesso polinomio.
3. La funzione $1/(1 + t)$ ha il valore $1$ in $t = 0$. Sulla seconda pagina è $s/(s + 1)$, con valore $0$ in $s = 0$.
:::

::: answer chk:vspc-spaces
1. Sì, non c'è niente da verificare. Ogni applicazione tra due spazi di questo tipo è un morfismo.
2. Questa è la parte 1 della @prop:vspc-to-affine per $Y = \mathbb{A}^1$, dove $n = 1$.
3. Tutte le funzioni $Z \to k$. Ogni punto di $Z$ è aperto in $Z$ e su un singolo punto ogni funzione è la restrizione di una costante.
:::

::: answer chk:vspc-affine
1. Due punti, per esempio $V(x^2 - x) \subseteq \mathbb{A}^1$. Gli ideali massimali sono $k \times 0$ e $0 \times k$.
2. L'iperbole $xy = 1$. L'applicazione $(x, y) \mapsto x$ è un isomorfismo con $D(x) = \mathbb{A}^1 \setminus \{ 0 \}$.
3. La classe di $x$ non è $0$, ma il suo quadrato è $0$. Una funzione con $f^2 = 0$ assume solo il valore $0$, quindi $f = 0$.
:::

::: answer chk:vspc-gluing
1. $\varphi_{20}(u'', v'') = (v''/u'', 1/u'')$ per $u'' \ne 0$. Allora $\varphi_{20}(1/v, u/v) = (u, v)$.
2. L'insieme $\Gamma_{12}$ è vuoto, quindi è chiuso, e il risultato è separato. È isomorfo alle due rette $y(y - 1) = 0$ in $\mathbb{A}^2$, quindi è affine.
3. Nel passaggio sui pezzi. L'insieme $\varphi_{ij}(V \cap U_{ij})$ è aperto in $U_{ji}$, e bisogna che sia aperto in $X_j$. Senza questa condizione, $\psi_i(X_i)$ potrebbe non essere aperto in $X$.
:::

::: answer chk:vspc-complete
1. Sia $X \subseteq \mathbb{A}^n$. Le $n$ coordinate sono funzioni regolari, quindi sono costanti per la @prop:vspc-complete.
2. Il prodotto è una varietà per la @prop:vspc-separated. La proiezione $X \times Y \times T \to T$ è la composizione di $X \times (Y \times T) \to Y \times T$ e $Y \times T \to T$. Tutte e due mandano insiemi chiusi in insiemi chiusi.
3. Per la @prop:vspc-curves possiamo supporre che $C$ sia proiettiva. Allora $C \setminus \{ p \}$ è affine per il @cor:cdiv-affine. Ha infiniti punti, quindi una sua coordinata non è costante.
:::

::: answer chk:vspc-normal
1. La curva $xy = 0$ è riducibile, quindi non è una varietà normale. La curva $y = x^2$ è isomorfa a $\mathbb{A}^1$, quindi è normale.
2. Sia $t = y/x^2$. Allora $t^2 = x$ e $y = t^5$ sulla curva, quindi $t$ è intero e l'anello è $k[t^2, t^5]$ con campo $k(t)$. La normalizzazione è $\mathbb{A}^1$ con $\nu(t) = (t^2, t^5)$.
3. La curva $\tilde{C}$ è normale, quindi è liscia per la @prop:vspc-codimension-two. Quindi è isomorfa a una curva proiettiva liscia con campo delle funzioni $k(C)$.
:::

::: answer chk:vspc-quotients
1. Gli invarianti sono $k[t^2]$, quindi il quoziente è $\mathbb{A}^1$ con l'applicazione $t \mapsto t^2$.
2. I monomi $x^3$, $x^2y$, $xy^2$, $y^3$.
3. Un monomio di grado $d$ viene moltiplicato per una potenza di $c$ con esponente $\pm d$. Poiché $k$ è infinito, solo le costanti sono invarianti. Non separano nessuna coppia di orbite.
:::

::: answer chk:vspc-line-bundles
1. $s_1(s) = s^3 s_0(1/s) = s - s^2$. Gli zeri sono i punti $t = 0$, $t = 1$ e $s = 0$.
2. Il prodotto delle funzioni di transizione $(x_j/x_i)^d$ e $(x_j/x_i)^e$ è $(x_j/x_i)^{d + e}$.
3. Sia $(s_i)$ la sezione. Allora $g_{ij} = s_i \cdot 1 \cdot s_j^{-1}$ con funzioni regolari $s_i$ senza zeri. Quindi il fibrato è banale per la parte 2 della @prop:vspc-transition.
:::

## Esercizi

::: solution exr:vspc-two-origins
Una funzione regolare su $X$ è una coppia di polinomi $f(t)$ e $g(s)$ con $f(t) = g(t)$ per ogni $t \ne 0$, quindi $f = g$. Quindi $\mathcal{O}_X(X) = k[t]$. La varietà con questo anello è $\mathbb{A}^1$, e $\varepsilon : X \to \mathbb{A}^1$ è data dalla funzione $t$. Manda tutte e due le origini in $0$. Quindi $\varepsilon$ non è iniettiva e $X$ non è affine per la @prop:vspc-affine-test.
:::

::: solution exr:vspc-o-two
Si ha $g_{01} = t^2$ e $g_{10} = s^2$. Le forme $x_0^2$, $x_0x_1$, $x_1^2$ danno la base $(1, s^2)$, $(t, s)$, $(t^2, 1)$ delle coppie $(s_0, s_1)$. Sia $s_0 = a + bt + ct^2$ e $s_1 = as^2 + bs + c$. La sezione è $0$ in $t = 0$ se e solo se $a = 0$, e in $t = \infty$ se e solo se $c = 0$. Quindi è $b \, (t, s)$ con $b \ne 0$, e questa sezione non ha altri zeri.
:::

::: solution exr:vspc-swap
Sia $e_1 = x + y$ e $e_2 = xy$. Un polinomio è invariante se e solo se i coefficienti di $x^ay^b$ e $x^by^a$ sono sempre uguali. Quindi gli invarianti sono le combinazioni lineari di $(xy)^b$ e di $(xy)^b(x^m + y^m)$ con $m \ge 1$. Poni $p_m = x^m + y^m$. Allora $p_1 = e_1$, $p_2 = e_1^2 - 2e_2$ e $p_m = e_1p_{m - 1} - e_2p_{m - 2}$ per $m \ge 3$. Quindi tutti gli invarianti appartengono a $k[e_1, e_2]$.

Gli elementi $x$ e $y$ sono zeri di $T^2 - e_1T + e_2$. Quindi $k(x, y)$ è algebrica su $k(e_1, e_2)$, e $e_1, e_2$ sono algebricamente indipendenti. L'anello degli invarianti è un anello di polinomi in due variabili, e il quoziente è $\mathbb{A}^2$ con l'applicazione $(x, y) \mapsto (x + y, xy)$.
:::

::: solution exr:vspc-not-prevariety
Tutti gli insiemi sono aperti e tutte le funzioni sono regolari, quindi le tre condizioni sono soddisfatte. Se $p_1, p_2, \dots$ sono punti distinti di $X$, allora gli insiemi $X \setminus \{ p_1, \dots, p_m \}$ sono chiusi e formano una catena infinita strettamente decrescente. Per la parte 3 del @lem:vspc-prevariety $X$ non è una prevarietà.

Per il secondo esempio sia $X$ infinito con gli aperti dati e chiama regolari le funzioni costanti. La prima condizione è chiara. Per la seconda, due insiemi aperti non vuoti qualsiasi si incontrano, quindi una funzione che è costante su ogni $U_i$ è costante sull'unione. Per la terza, $D(f)$ è vuoto o è l'insieme intero. Supponi che $X$ sia una prevarietà e sia $U$ un sottoinsieme aperto affine non vuoto. Il suo anello è $k$, quindi per il @thm:vspc-affine $U$ è formato da un solo punto. Allora $X$ è un'unione finita di punti, una contraddizione.
:::

::: solution exr:vspc-affine-intersection
Per la @prop:vspc-products $U \times V$ è un sottoinsieme aperto affine di $X \times X$ e il suo anello è generato dai prodotti $f(p)g(q)$ con $f \in k[U]$ e $g \in k[V]$. L'applicazione $\delta : U \cap V \to U \times V$, $p \mapsto (p, p)$, è un morfismo. La sua immagine $Z = \Delta_X \cap (U \times V)$ è chiusa, perché $X$ è separata. La prima proiezione è un morfismo $Z \to U \cap V$ ed è l'inverso di $\delta$. Quindi $U \cap V$ è isomorfo a un sottoinsieme chiuso di una varietà affine, ed è affine.

Una funzione regolare sul sottoinsieme chiuso $Z$ della varietà affine $U \times V$ è la restrizione di un elemento di $k[U \times V]$. Questo elemento è una somma finita di prodotti $f(p)g(q)$. Su $U \cap V$ diventa la somma dei prodotti $f|_{U \cap V} \cdot g|_{U \cap V}$.
:::

::: solution exr:vspc-plane-two-origins
Le due pagine $X_1$ e $X_2$ sono insiemi aperti affini. La loro intersezione è isomorfa a $\mathbb{A}^2 \setminus \{ (0, 0) \}$, che non è affine per la @prop:mrat-punctured. Quindi il risultato non è una varietà, e la condizione che non vale è la separazione. Lo vediamo direttamente anche così: $\Gamma_{12}$ è l'insieme delle coppie $(p, p)$ con $p \ne (0, 0)$, e la sua chiusura contiene la coppia delle due origini.
:::

::: solution exr:vspc-same-morphisms
*1 e 2.* Tutte e due le condizioni dicono che $\varphi$ è continua e che $f \circ \varphi$ è regolare su $\varphi^{-1}(V)$ per ogni funzione regolare $f$ su un insieme aperto $V$. Quindi sono la stessa cosa.

*2 implica 3.* Sia $p \in X$. Per la @prop:mrat-affine-basis esiste un intorno aperto affine $V$ di $\varphi(p)$. Sia $\iota : V \to \mathbb{A}^m$ un isomorfismo su un insieme chiuso e sia $U = \varphi^{-1}(V)$. Le coordinate di $\iota$ sono funzioni regolari su $V$. Quindi le loro composte con $\varphi$ sono regolari su $U$.

*3 implica 2.* Per la parte 1 della @prop:vspc-to-affine l'applicazione $\varphi : U \to V$ è un morfismo, quindi è un morfismo verso $Y$. Gli insiemi $U$ relativi a tutti i punti $p$ formano un ricoprimento aperto di $X$. Quindi $\varphi$ è un morfismo.
:::

::: solution exr:vspc-ufd
1. Per la @prop:intx-ufd-normal l'anello $k[X]$ è integralmente chiuso. Per la @prop:intx-normal-local le sue localizzazioni negli ideali massimali sono integralmente chiuse, e queste sono gli anelli locali di $X$.
2. L'anello è $A = k[s^2, st, t^2]$, e la varietà è normale per l'@ex:vspc-cone-normal. Ogni elemento di $A$ ha solo termini di grado pari. Sia $st = fg$ con $f, g \in A$. I gradi di $f$ e $g$ sono pari con somma $2$, quindi uno dei due è costante. Quindi $st$ è irriducibile in $A$, e nello stesso modo $s^2$ e $t^2$ sono irriducibili. L'equazione $(st)^2 = s^2 \cdot t^2$ dà due fattorizzazioni, e $st$ non è un multiplo costante di $s^2$ né di $t^2$. Quindi $A$ non è un dominio a fattorizzazione unica.
:::

::: solution exr:vspc-quartic
Il polinomio $x^3(x + 1)$ non è un quadrato in $k[x]$, quindi $y^2 - x^3(x + 1)$ è irriducibile. Sia $A$ l'anello della curva e $w = y/x$. Allora $w^2 = x^2 + x$, quindi $w$ è intero su $A$. Poni $z = w - x$. Allora $z^2 + 2zx = x$, e quindi
$$ x = \frac{z^2}{1 - 2z} , \qquad w = z + x , \qquad y = xw . $$
Quindi il campo è $k(z)$. Mostriamo che $k[x, w] = k[x, z]$ è l'anello $R$ delle frazioni $f/(1 - 2z)^m$ con $f \in k[z]$. L'inclusione $k[x, z] \subseteq R$ è chiara. Se $\operatorname{char} k = 2$, allora $R = k[z]$. Se $\operatorname{char} k \ne 2$, poni $e = 1 - 2z$. Allora $4z^2 = 1 - 2e + e^2$ e $4x = 1/e - 2 + e$, quindi $1/e \in k[x, z]$.

L'anello $R$ è una localizzazione di $k[z]$, quindi è integralmente chiuso. È generato su $A$ dall'elemento intero $w$. Quindi $R = \overline{A}$. La normalizzazione è la retta con coordinata $z$, senza il punto $z = 1/2$ se $\operatorname{char} k \ne 2$, e $\nu$ è data da queste formule.

In caratteristica $2$ è $\mathbb{A}^1$, con $\nu(z) = (z^2, z^3 + z^4)$. In tutte le altre caratteristiche non è isomorfo a $\mathbb{A}^1$, perché $1 - 2z$ è un elemento invertibile non costante. Il punto $x = y = 0$ ha $z = 0$ come unica controimmagine.
:::

::: solution exr:vspc-products
*Un'osservazione.* Sia $P$ una prevarietà sull'insieme $X' \times Y'$ con la proprietà della proposizione, e siano $U \subseteq X'$ e $V \subseteq Y'$ aperti. L'insieme $U \times V$ è aperto in $P$, poiché è l'intersezione delle controimmagini di $U$ e $V$ con le proiezioni. Un'applicazione $T \to U \times V$ è un morfismo se e solo se è un morfismo verso $P$. Quindi $U \times V$ come sottoinsieme aperto di $P$ ha la proprietà per $U$ e $V$.

*Costruzione.* Siano $X = \bigcup_i X_i$ e $Y = \bigcup_j Y_j$ ricoprimenti finiti con aperti affini e siano $P_{ij} = X_i \times Y_j$ i prodotti affini. L'insieme $(X_i \cap X_l) \times (Y_j \cap Y_m)$ è aperto sia in $P_{ij}$ sia in $P_{lm}$. Per l'osservazione precedente tutte e due le strutture su questo insieme hanno la proprietà, quindi sono uguali per unicità. Possiamo così incollare i $P_{ij}$ con le applicazioni identità di questi insiemi. Le condizioni dell'@eq:vspc-inverse e dell'@eq:vspc-triple sono chiare. Per il @thm:vspc-gluing otteniamo una prevarietà sull'insieme $X \times Y$ in cui ogni $P_{ij}$ è un sottoinsieme aperto con la sua struttura.

*La proprietà.* Le proiezioni sono morfismi su ogni $P_{ij}$, quindi sono morfismi. Siano $\alpha : T \to X$ e $\beta : T \to Y$ morfismi. Gli insiemi $\alpha^{-1}(X_i) \cap \beta^{-1}(Y_j)$ formano un ricoprimento aperto di $T$. Su ognuno di questi $(\alpha, \beta)$ è un morfismo verso $P_{ij}$. Quindi $(\alpha, \beta)$ è un morfismo.

*Insiemi aperti affini.* Siano $U \subseteq X$ e $V \subseteq Y$ affini e aperti. Per l'osservazione precedente, l'insieme aperto $U \times V$ di $X \times Y$ ha la proprietà per $U$ e $V$. Per l'unicità è il prodotto affine, con anello $k[U] \otimes_k k[V]$.

*Fattori irriducibili.* Siano $X$ e $Y$ irriducibili, e supponi che tutti gli $X_i$ e $Y_j$ siano non vuoti. Sono irriducibili, quindi $P_{ij}$ è irriducibile per il @thm:avar-product. Due insiemi $P_{ij}$ e $P_{lm}$ si incontrano, perché $X_i \cap X_l$ e $Y_j \cap Y_m$ sono non vuoti. Siano $W$ e $W'$ sottoinsiemi aperti non vuoti di $X \times Y$. Allora $W$ incontra qualche $P = P_{ij}$, e $W'$ incontra qualche $P' = P_{lm}$. Nell'insieme irriducibile $P$ gli aperti $W \cap P$ e $P \cap P'$ si incontrano, quindi $W$ incontra $P'$. Nell'insieme irriducibile $P'$ gli aperti $W \cap P'$ e $W' \cap P'$ si incontrano. Quindi $W \cap W' \ne \emptyset$.
:::

::: solution exr:vspc-cyclic-three
*L'anello.* Poiché $\omega^2 = \omega^{-1}$, un monomio $x^ay^b$ è invariante se e solo se $a \equiv b \pmod 3$. Allora è una potenza di $xy$ moltiplicata per una potenza di $x^3$ o di $y^3$. Quindi gli invarianti sono $k[x^3, y^3, xy]$.

Sia $\alpha : k[u, v, w] \to k[x, y]$ l'omomorfismo con $u \mapsto x^3$, $v \mapsto y^3$, $w \mapsto xy$. Il polinomio $uv - w^3$ appartiene al nucleo. Modulo $uv - w^3$ ogni polinomio è una combinazione lineare dei monomi $u^aw^c$ con $a \ge 0$ e dei monomi $v^bw^c$ con $b \ge 1$. Le loro immagini $x^{3a + c}y^c$ e $x^cy^{3b + c}$ sono monomi distinti, quindi sono linearmente indipendenti. Quindi il nucleo è generato da $uv - w^3$ e il quoziente è la superficie $uv = w^3$.

*Punti singolari.* Il nucleo è l'ideale della superficie, quindi usiamo le derivate parziali di $uv - w^3$. Sono $v$, $u$ e $-3w^2$. Poiché $\operatorname{char} k \ne 3$, tutte e tre si annullano solo nell'origine, che appartiene alla superficie. Quindi l'origine è l'unico punto singolare.

*Normale.* Il piano è normale, e abbiamo mostrato dopo il @thm:vspc-quotient che il quoziente di una varietà affine normale è normale.
:::

::: solution exr:vspc-picard-pn
L'applicazione è un omomorfismo, perché il prodotto delle funzioni di transizione di $\mathcal{O}(d)$ e $\mathcal{O}(e)$ dà $\mathcal{O}(d + e)$.

*Iniettiva.* Sia $\mathcal{O}(d)$ banale. Allora anche $\mathcal{O}(-d)$ è banale. La costante $1$ è una sezione del fibrato banale, quindi tutti e due i fibrati hanno una sezione diversa da $0$. Per la @prop:vspc-sections segue che $d \ge 0$ e $-d \ge 0$, quindi $d = 0$.

*Ordini lungo una forma.* Sia $P$ una forma irriducibile. Un elemento non nullo $g \in k(\mathbb{P}^n)$ è un quoziente $a/b$ di due forme dello stesso grado senza fattori comuni. Sia $v_P(g)$ l'esponente di $P$ in $a$ meno l'esponente di $P$ in $b$. Allora $v_P(gg') = v_P(g) + v_P(g')$. Se $g$ è regolare e senza zeri su un insieme aperto che incontra $V(P)$, allora $v_P(g) = 0$, poiché né $a$ né $b$ si annullano in un punto di questo insieme. Viceversa, se $v_P(g) = 0$ per ogni $P$ tale che $V(P)$ incontri l'insieme aperto $U$, allora $a$ e $b$ non hanno zeri su $U$. Quindi $g$ è regolare e senza zeri su $U$.

*Suriettiva.* Sia $\mathcal{L}$ un fibrato con le funzioni di transizione $g_{ij}$ per il ricoprimento $U_1, \dots, U_r$. Sono elementi non nulli di $k(\mathbb{P}^n)$. Sia $P$ una forma irriducibile e siano $U_i$ e $U_j$ che incontrano $V(P)$. Poiché $V(P)$ è irriducibile, anche $U_i \cap U_j$ incontra $V(P)$. Quindi $v_P(g_{ij}) = 0$ e da $g_{i1} = g_{ij}g_{j1}$ si ricava $v_P(g_{i1}) = v_P(g_{j1})$. Sia $n_P$ questo valore comune per tutti gli $i$ tali che $U_i$ incontri $V(P)$. Solo un numero finito di $n_P$ è diverso da $0$. Poni
$$ F = \prod_P P^{n_P} , \qquad d = \sum_P n_P \deg P . $$
Ora si usa il ricoprimento formato dagli insiemi $U_i \cap \{ x_a \ne 0 \}$, con $a = 0, \dots, n$, e le funzioni $h_{ia} = g_{i1} \, x_a^d/F$. Hanno grado $0$. Se $V(P)$ incontra $U_i \cap \{ x_a \ne 0 \}$, allora $P$ non è un multiplo di $x_a$ e $v_P(h_{ia}) = v_P(g_{i1}) - n_P = 0$. Quindi $h_{ia}$ è regolare e senza zeri su questo insieme. Sulle intersezioni
$$ g_{ij} = \frac{g_{i1}}{g_{j1}} = h_{ia} \Bigl( \frac{x_b}{x_a} \Bigr)^d h_{jb}^{-1} . $$
I fattori centrali sono le funzioni di transizione di $\mathcal{O}(d)$. Quindi $\mathcal{L} \cong \mathcal{O}(d)$ per la @prop:vspc-transition.
:::

::: solution exr:vspc-line-quotient
Sia $\pi : \mathbb{P}^1 \to Y = \mathbb{P}^1/G$ il quoziente dell'@exr:vspc-orbit-space. La varietà $Y$ è l'immagine di $\mathbb{P}^1$. Quindi è irriducibile ed è completa per la @prop:vspc-complete. È ricoperta dai quozienti affini $W/G$ con insiemi aperti $W \subseteq \mathbb{P}^1$. L'anello $k[W]$ è finito su $k[W]^G$, quindi $\dim Y = 1$. Poiché $W$ è normale, $W/G$ è normale, e per la @prop:vspc-codimension-two $Y$ è liscia. Per la @prop:vspc-curves $Y$ è isomorfa a una curva proiettiva liscia.

Il morfismo $\pi$ è dominante e $Y$ non è un punto. Per il @cor:mrat-luroth $Y$ è birazionale a $\mathbb{P}^1$, quindi $k(Y) \cong k(\mathbb{P}^1)$. Per la parte 3 del @cor:cdiv-fields $Y \cong \mathbb{P}^1$.

Per $t \mapsto \omega t$ il gruppo manda tutte e due le pagine di $\mathbb{P}^1$ in sé. Gli invarianti sulle due pagine sono $k[t^n]$ e $k[s^n]$ con $s = 1/t$. Quindi $Y$ si ottiene incollando due rette con coordinate $T = t^n$ e $S = s^n$ con la regola $S = 1/T$. L'applicazione quoziente è $[x_0 : x_1] \mapsto [x_0^n : x_1^n]$.
:::

::: solution exr:vspc-bijective
Sia $V \subseteq Y$ un insieme aperto affine non vuoto per cui $U = \varphi^{-1}(V)$ è affine e $B = k[U]$ è finito su $A = k[V]$. Basta dimostrare che $U \to V$ è un isomorfismo, poiché questi insiemi $V$ ricoprono $Y$. L'applicazione $A \to B$ è iniettiva, perché $\varphi$ è suriettiva. Siano $K \subseteq L$ i campi delle frazioni. L'estensione è finita, ed è separabile poiché $\operatorname{char} k = 0$.

Per il teorema dell'elemento primitivo (A5, @thm:sepn-primitive-element) $L = K(b)$, e moltiplicando per un elemento di $A$ possiamo supporre $b \in B$. Il polinomio minimo $f$ di $b$ su $K$ ha coefficienti in $A$, perché $A$ è integralmente chiuso (@lem:intx-minpoly). Sia $m$ il suo grado e $c \in A$ il suo discriminante, che non è $0$. I generatori di $B$ su $A$, in numero finito, sono polinomi in $b$ a coefficienti in $K$. Esiste quindi $h \in A$, $h \ne 0$, tale che $B_h = A_h[b] \cong A_h[T]/(f)$.

Scegli $q \in V$ con $c(q)h(q) \ne 0$. I punti di $U$ sopra $q$ sono gli omomorfismi $B_h \to k$ che estendono la valutazione $A_h \to k$ in $q$. Corrispondono agli zeri del polinomio $f_q \in k[T]$ i cui coefficienti sono i valori in $q$. Il discriminante di $f_q$ è $c(q) \ne 0$, quindi ci sono $m$ punti. Poiché $\varphi$ è biiettiva, $m = 1$ e $L = K$. Quindi $B$ è intero su $A$ e contenuto in $K$. Poiché $A$ è integralmente chiuso, $B = A$, e $U \to V$ è un isomorfismo.

*Esempi.* La normalizzazione $\mathbb{A}^1 \to V(y^2 - x^3)$, $t \mapsto (t^2, t^3)$, è finita e biiettiva, e parte da una varietà normale, ma non è un isomorfismo. In caratteristica $p$ l'applicazione $\mathbb{A}^1 \to \mathbb{A}^1$, $t \mapsto t^p$, è finita e biiettiva tra varietà normali. Non è un isomorfismo, poiché $k[t^p] \ne k[t]$.
:::

::: solution exr:vspc-hironaka
1. Sulla pagina $u_1 = 1$ poni $b = u_2$. L'equazione è $a_2 = a_1b$, quindi la pagina è un grafico sopra lo spazio con coordinate $(a_1, b, a_3)$. Sulla pagina $u_2 = 1$ poni $c = u_1$. Allora $a_1 = a_2c$ e le coordinate sono $(a_2, c, a_3)$. Le pagine sono incollate con $c = 1/b$, $a_2 = a_1b$. Fuori dalla retta $[u_1 : u_2] = [a_1 : a_2]$, quindi $\beta$ ha l'inversa $a \mapsto (a, [a_1 : a_2])$. Sopra un punto della retta ogni $[u_1 : u_2]$ è ammesso.

2. *Lo scoppiamento su $V_3$.* Prendi $z = 1$ e le coordinate $x, y, w$. Il primo scoppiamento ha le pagine
   - pagina I con le coordinate $(x, y, w_1)$ e $w = xw_1$,
   - pagina II con le coordinate $(w, y, x_1)$ e $x = wx_1$, dove $x_1 = 1/w_1$.

I punti di $c_2$ hanno $y = w = 0$. Per $x \ne 0$ la controimmagine sta sulla pagina I ed è data da $y = w_1 = 0$. La chiusura è la retta $y = w_1 = 0$ della pagina I, e non incontra la pagina II. Il secondo scoppiamento sostituisce la pagina I con le pagine
- pagina $\mathrm{I}'$ con le coordinate $(x, y, w_2)$ e $w_1 = yw_2$,
- pagina $\mathrm{I}''$ con le coordinate $(x, w_1, y_1)$ e $y = w_1y_1$, dove $y_1 = 1/w_2$.

Sia $X_3$ il risultato, con le pagine II, $\mathrm{I}'$ e $\mathrm{I}''$, e siano $X_1$ e $X_2$ i risultati su $V_1$ e $V_2$. Sia $X_4$ la pagina $V_4 = \{ w \ne 0 \}$, che non incontra nessuna delle tre rette.

*Incollamento.* Confrontiamo $X_3$ e $X_1$ su $V_3 \cap V_1$, dove $x \ne 0$ e $z \ne 0$. Delle tre rette, solo $c_2$ ha punti lì. Su questo insieme $X_3$ è l'insieme delle coppie $(p, [v_1 : v_2])$ con $yv_2 = w_1v_1$. Qui $w = xw_1$ con $x \ne 0$, quindi ponendo $[v_1' : v_2'] = [v_1 : xv_2]$ questa diventa l'equazione $yv_2' = wv_1'$. Per $X_1$ si trova la stessa equazione a meno di un cambiamento di questo tipo. Esiste quindi un isomorfismo su $V_3 \cap V_1$, ed è l'identità fuori da $c_2$. È l'unico, perché da tutte e due le parti ci sono varietà e la parte fuori da $c_2$ è densa. Le altre intersezioni sono analoghe, e su $V_i \cap V_4$ non è cambiato niente. La condizione dell'@eq:vspc-triple è soddisfatta, poiché gli isomorfismi sono unici. Per il @thm:vspc-gluing otteniamo una prevarietà $X$ con un morfismo $\psi : X \to \mathbb{P}^3$. Tutte le sue pagine sono copie di $\mathbb{A}^3$ e si incontrano a due a due, quindi $X$ è irriducibile e liscia di dimensione $3$.

*Separata.* $B$ è un sottoinsieme chiuso di $\mathbb{A}^3 \times \mathbb{P}^1$, quindi è una varietà. Usiamo il ragionamento del @thm:vspc-normalization: una prevarietà con un morfismo verso una varietà è separata se le parti su un ricoprimento aperto sono separate. Quindi $X_1$, $X_2$, $X_3$ sono varietà, e allora anche $X$ lo è.

*Completa.* Chiama un morfismo $M \to N$ di varietà *buono* se $M \times T \to N \times T$ manda insiemi chiusi in insiemi chiusi per ogni varietà $T$. Poiché $\mathbb{P}^1$ è completa, la proiezione $\mathbb{A}^3 \times \mathbb{P}^1 \to \mathbb{A}^3$ è buona, e quindi anche $\beta$, perché $B$ è chiuso. Le composizioni di morfismi buoni sono buone, e la proprietà si può verificare su un ricoprimento aperto di $N$. Quindi $\psi$ è buono. Poiché $\mathbb{P}^3$ è completa, $X$ è completa.

3. Descriviamo le parti delle fibre su $X_3$. Il punto $q_3$ è dato da $x = y = w = 0$. Sulla pagina II la sua fibra è $w = y = 0$, con coordinata $x_1$. Sulla pagina $\mathrm{I}'$ è $x = y = 0$, con coordinata $w_2$. Sulla pagina $\mathrm{I}''$ è $x = 0$ e $w_1y_1 = 0$, due rette che si incontrano. Quindi la fibra è formata da due curve.
   - $l_1^0$ è data da $x = y_1 = 0$ sulla pagina $\mathrm{I}''$ e da $w = y = 0$ sulla pagina II, con $x_1 = 1/w_1$.
   - $m$ è data da $x = w_1 = 0$ sulla pagina $\mathrm{I}''$ e da $x = y = 0$ sulla pagina $\mathrm{I}'$, con $w_2 = 1/y_1$.

Ognuna è una copia di $\mathbb{P}^1$. La fibra sul punto $x = e$ di $c_2$, con $e \ne 0$, è $x = e$, $w_1 = 0$ sulla pagina $\mathrm{I}''$ e $x = e$, $y = 0$ sulla pagina $\mathrm{I}'$. Questa è una curva $l_2$, e per $e = 0$ le stesse equazioni danno $m$. La fibra sul punto $y = e$ di $c_1$, con $e \ne 0$, è $x = 0$, $w_1y_1 = e$ sulla pagina $\mathrm{I}''$. Questa è una curva $l_1$, e per $e = 0$ le equazioni danno $l_1^0 \cup m$.

4. *I fibrati in rette su $\mathbb{A}^2$ sono banali.* Siano $g_{ij}$ le funzioni di transizione per un ricoprimento $U_1, \dots, U_r$ di $\mathbb{A}^2$. Come nella soluzione dell'@exr:vspc-picard-pn, con i polinomi irriducibili $P$ al posto delle forme, otteniamo $F = \prod P^{n_P}$ tale che $h_i = g_{i1}/F$ è regolare e senza zeri su $U_i$. Allora $g_{ij} = h_ih_j^{-1}$.

*Le curve $l_2$ e $m$.* Sia $S_2 \subseteq X_3$ la superficie chiusa con $w_1 = 0$ sulla pagina $\mathrm{I}''$ e $y = 0$ sulla pagina $\mathrm{I}'$. Ha due pagine $\mathbb{A}^2$ con le coordinate $(x, y_1)$ e $(x, w_2)$, e $w_2 = 1/y_1$. Su ogni pagina $\mathcal{L}$ è banale. Quindi $\mathcal{L}|_{S_2}$ è dato da una funzione senza zeri per $w_2 \ne 0$. Le unità di $k[x, w_2, w_2^{-1}]$ sono le $\gamma w_2^b$ con $\gamma \in k$, $\gamma \ne 0$. Prendi $\mathrm{I}'$ come prima pagina e $\mathrm{I}''$ come seconda. La funzione di transizione è $\gamma w_2^b$, e la restrizione a ogni curva $x = e$ è $\mathcal{O}(b)$. Quindi tutte queste $l_2$ e $m$ hanno grado $b$.

*Le curve $l_1$ e $l_1^0$.* Sia $S_1 \subseteq X_3$ la superficie chiusa con $w = 0$ nella pagina II e $x = 0$ nelle pagine $\mathrm{I}'$ e $\mathrm{I}''$. Le sue tre pagine sono copie di $\mathbb{A}^2$ con coordinate $(y, x_1)$, $(y, w_2)$ e $(w_1, y_1)$, e $\mathcal{L}$ è banale su ognuna di queste. Le pagine $\mathrm{I}''$ e II si incontrano dove $w_1 \ne 0$, quindi
$$ g_{\mathrm{I}'',\mathrm{II}} = \gamma_1 w_1^a , \qquad g_{\mathrm{I}',\mathrm{I}''} = \gamma_2 w_2^{b'} $$
con costanti $\gamma_1, \gamma_2 \ne 0$. Su $l_1^0$ la prima funzione è la funzione di transizione da $x_1 = 1/w_1$ a $w_1$, quindi il grado è $a$. Su $m$ la seconda dà il grado $b'$, quindi $b' = b$. Ora $w_1 = yw_2$, e l'@eq:vspc-cocycle dà
$$ g_{\mathrm{I}',\mathrm{II}} = \gamma_1\gamma_2 \, y^a \, w_2^{a + b} . $$
La curva $l_1$ con $y = e \ne 0$ sta sulle pagine $\mathrm{I}'$ e II, e $x_1 = 1/(ew_2)$. Quindi il grado di $\mathcal{L}$ su questa curva è $a + b$ per ogni $e$.

Quindi la formula vale per i punti di $c_1$ in $V_3$. Le curve $l_2$ sopra $c_2 \cap V_3$ comprendono tutte le $l_2$, perché i punti di $c_2$ che non stanno su nessuna delle altre rette hanno $x \ne 0$ e $z \ne 0$. Lo stesso vale per $c_1$, con $y \ne 0$ e $z \ne 0$.

5. La costruzione non cambia se permutiamo ciclicamente gli indici $1, 2, 3$. Esistono quindi delle curve $l_2^0$ sopra il punto comune di $c_2$ e $c_3$, e delle curve $l_3^0$ sopra il punto comune di $c_3$ e $c_1$. Ponendo $d_i = \deg(\mathcal{L}|_{l_i})$ e $d_i^0 = \deg(\mathcal{L}|_{l_i^0})$ si ha
   $$ d_1 = d_1^0 + d_2 , \qquad d_2 = d_2^0 + d_3 , \qquad d_3 = d_3^0 + d_1 . $$
   Quindi $d_1^0 + d_2^0 + d_3^0 = 0$ per ogni fibrato in rette $\mathcal{L}$ su $X$.

Supponi che $X$ sia una sottovarietà chiusa di un $\mathbb{P}^N$, e sia $\mathcal{L}$ la restrizione di $\mathcal{O}(1)$. Sia $l \subseteq X$ una curva con $l \cong \mathbb{P}^1$. Esiste una forma lineare che si annulla in un punto di $l$ e non in un altro. Dà una sezione di $\mathcal{L}|_l$ che ha uno zero e non è identicamente nulla. Per $d < 0$ il fibrato $\mathcal{O}(d)$ non ha una sezione così, mentre per $d = 0$ le sezioni sono costanti. Quindi $\deg(\mathcal{L}|_l) \ge 1$. Allora $d_1^0 + d_2^0 + d_3^0 \ge 3$, una contraddizione. Quindi $X$ non è proiettiva.
:::

::: solution exr:vspc-orbit-space
*Orbite negli insiemi aperti affini.* Sia $X \subseteq \mathbb{P}^n$ con la chiusura $\overline{X}$, sia $Z = \overline{X} \setminus X$ e sia $O = \{ p_1, \dots, p_r \}$ un'orbita. L'insieme $Z$ è chiuso. Per ogni $i$ il punto $p_i$ non appartiene all'insieme chiuso $Z \cup (O \setminus \{ p_i \})$. Esiste quindi una forma $F_i$ che si annulla su questo insieme ma non in $p_i$. Moltiplichiamo $F_i$ per una potenza di una forma lineare non nulla in $p_i$, in modo che tutte le $F_i$ abbiano lo stesso grado, almeno $1$. Allora $F = F_1 + \dots + F_r$ si annulla su $Z$ e in nessun punto di $O$. Per la @prop:mrat-veronese possiamo trattare $F$ come una forma lineare. Quindi il complementare di $V(F)$ in $\mathbb{P}^n$ è affine, e anche $U = \overline{X} \setminus V(F)$ è affine. È un sottoinsieme aperto di $X$ che contiene $O$.

Gli insiemi $gU$ con $g \in G$ sono affini e aperti, e contengono tutti $gO = O$. Per l'@exr:vspc-affine-intersection l'insieme $W = \bigcap_{g \in G} gU$ è affine. Contiene $O$ e $G$ lo manda in sé.

*Prevarietà.* Sia $\pi : X \to X/G$ l'applicazione verso le orbite. Un insieme $V$ è aperto se $\pi^{-1}(V)$ è aperto, e $f : V \to k$ è regolare se $f \circ \pi$ è regolare. Le tre condizioni della @def:vspc-space sono soddisfatte, poiché valgono su $X$. Ogni ricoprimento aperto di $X$ ha un sottoricoprimento finito, quindi un numero finito di insiemi $W_1, \dots, W_r$ come prima ricopre $X$. Poiché $\pi^{-1}(\pi(W_i)) = W_i$, l'insieme $\pi(W_i)$ è aperto. Per la parte 3 del @thm:vspc-quotient è la varietà affine $W_i/G$. Quindi $X/G$ è una prevarietà.

*Separata.* Sia $\Delta$ la diagonale di $X/G$. La sua controimmagine in $X \times X$ è l'unione dei grafici degli elementi $g \in G$, che sono in numero finito, quindi è chiusa. L'applicazione $W_i \times W_j \to \pi(W_i) \times \pi(W_j)$ è suriettiva e $k[W_i] \otimes_k k[W_j]$ è un'algebra finita su $k[W_i]^G \otimes_k k[W_j]^G$. Quindi l'applicazione è finita e manda gli insiemi chiusi in insiemi chiusi (@prop:vdim-finite). La parte di $\Delta$ in $\pi(W_i) \times \pi(W_j)$ è l'immagine della sua controimmagine, quindi è chiusa. Questi insiemi ricoprono il prodotto, e $\Delta$ è chiusa.

*Parte 4.* La dimostrazione della parte 4 del @thm:vspc-quotient usava solo il fatto che le fibre sono le orbite e la parte 3, che ora è la definizione. Quindi vale anche qui.
:::

::: solution exr:vspc-sign-invariants
L'input è $n = (2, 2)$ con le righe $(1, 1, 0)$ e $(0, 1, 1)$. Il programma restituisce $(2, 0, 0)$, $(0, 2, 0)$, $(0, 0, 2)$ e $(1, 1, 1)$. Con $u = x^2$, $v = y^2$, $w = z^2$ e $m = xyz$ si ha $m^2 = uvw$. L'anello $k[x, y, z]$ è finito sugli invarianti, quindi hanno dimensione $3$. Il nucleo dell'applicazione dall'anello dei polinomi in $u, v, w, m$ è quindi un ideale primo di altezza $1$. Contiene $m^2 - uvw$, che è irriducibile perché $uvw$ non è un quadrato. Quindi non c'è un'altra relazione.

Per tutti i cambi di segno i generatori sono $x^2, y^2, z^2$, senza nessuna relazione, e il quoziente è $\mathbb{A}^3$.
:::

::: solution exr:vspc-lean
Il polinomio $\prod_{g \in G} (T - gb)$ ha coefficiente direttore $1$, e $b$ è uno zero, dal fattore corrispondente a $g = 1$. Un elemento $h \in G$ permuta i fattori, quindi fissa i coefficienti.

```lean
import Mathlib.RingTheory.Invariant.Basic

example {G B : Type*} [Group G] [Finite G] [CommRing B] [MulSemiringAction G B] (b : B) :
    ∃ f : Polynomial (FixedPoints.subring B G), f.Monic ∧ Polynomial.aeval b f = 0 := by
  have : Fintype G := Fintype.ofFinite G
  have hs : ((MulSemiringAction.charpoly G b).coeffs : Set B) ⊆ FixedPoints.subring B G := by
    intro c hc
    obtain ⟨n, -, rfl⟩ := Polynomial.mem_coeffs_iff.mp hc
    exact fun g => MulSemiringAction.smul_coeff_charpoly b n g
  refine ⟨(MulSemiringAction.charpoly G b).toSubring _ hs, ?_, ?_⟩
  · exact (Polynomial.monic_toSubring _ _ hs).mpr (MulSemiringAction.monic_charpoly G b)
  · have h : ((MulSemiringAction.charpoly G b).toSubring _ hs).map
        (algebraMap (FixedPoints.subring B G) B) = MulSemiringAction.charpoly G b :=
      Polynomial.map_toSubring _ _ hs
    rw [Polynomial.aeval_def, ← Polynomial.eval_map, h, MulSemiringAction.eval_charpoly]
```

In Mathlib il polinomio si chiama `MulSemiringAction.charpoly`. L'enunciato `hs` dice che tutti i suoi coefficienti sono fissati da $G$, quindi `toSubring` può portare il polinomio nel sottoanello.
:::
