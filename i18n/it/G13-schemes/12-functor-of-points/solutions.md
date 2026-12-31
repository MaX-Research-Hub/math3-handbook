---
title: Soluzioni
source: content/G13-schemes/12-functor-of-points/solutions.md
source_hash: "e0b4ae93"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fop-opening
1. I quadrati in $\mathbb{F}_3$ sono $0$ e $1$, quindi $C(\mathbb{F}_3) = \{ (\pm 1, 0), (0, \pm 1) \}$. Abbiamo $(0, 1)^2 = (-1, 0)$ e $(0, 1)^3 = (0, -1)$. Quindi $(0, 1)$ genera il gruppo.
2. I quadrati in $\mathbb{F}_5$ sono $0, 1, 4$. Le uniche somme uguali a $1$ sono $1 + 0$ e $0 + 1$. Quindi ci sono $4$ elementi.
3. Gli elementi sono $(1, 0), (5, 0), (1, 4), (5, 4)$. Sono il nucleo dell'omomorfismo $C(\mathbb{Z}/8) \to C(\mathbb{Z}/4)$, quindi formano un sottogruppo. Per esempio $(1, 4)^2 = (1 - 16, 8) = (1, 0)$ e $(5, 0)(1, 4) = (5, 20) = (5, 4)$.
4. È $(x, y) \mapsto (x, y) \cdot (x, y)$, che raddoppia l'angolo.
:::

::: answer chk:fop-yoneda
1. Una tale regola è un morfismo naturale dal funtore $\mathbb{A}^1$ a se stesso. Quindi è data da un polinomio $f \in \mathbb{Z}[t]$ e manda $a$ in $f(a)$. Esempi sono $a \mapsto a^2$ e $a \mapsto 3a^5 - 1$. La regola che manda $0$ in $0$ e tutti gli altri elementi in $1$ non è compatibile con $\mathbb{Z} \to \mathbb{Z}/2$, perché $2$ va in $0$.
2. Sono le coppie che non sono $0$ modulo $2$ e non sono $0$ modulo $3$. Quindi ce ne sono $3 \cdot 8 = 24$.
3. L'equazione $ab = 0$ vale modulo $6$ esattamente quando vale modulo $2$ e modulo $3$. Ci sono $3 \cdot 5 = 15$ soluzioni. I due assi contengono $11$ coppie. Le altre quattro soluzioni sono $(2, 3)$, $(4, 3)$, $(3, 2)$ e $(3, 4)$.
4. Lo usiamo dove i morfismi sugli aperti affini di $X$ sono incollati in un unico morfismo $X \to Y$.
:::

::: answer chk:fop-zariski
1. Sia $T$ unione disgiunta di due aperti non vuoti $T_1$ e $T_2$. L'applicazione costante $0$ su $T_1$ e l'applicazione costante $1$ su $T_2$ coincidono sull'intersezione vuota. Ma nessun'applicazione costante su $T$ si restringe a entrambe.
2. È l'aperto $D(\xi)$ dei punti nei quali il valore di $\xi$ non è $0$. Un pullback di $\xi$ lungo $g$ è invertibile esattamente quando $g$ ha immagine in $D(\xi)$.
3. In un campo ogni elemento è $0$ oppure un'invertibile. Ma $F''$ non è un sottofuntore aperto. Per $T = \mathbb{A}^1$ e la coordinata $\xi = x$, il pullback $g^\ast x$ è $0$ esattamente quando $g$ si fattorizza attraverso il sottoschema chiuso $V(x)$, e questo non è un sottoschema aperto.
:::

::: answer chk:fop-grassmannian
1. Ha $\binom{5}{2} = 10$ carte e dimensione relativa $6$. Lo stesso vale per $\operatorname{Gr}(3, 5)$.
2. Il primo è un punto: $(2, 3)$ e $(1, 1)$ formano una base di $\mathbb{Z}^2$. Il secondo non è un punto. In $\mathbb{Z}^2/\mathbb{Z}(4, 6)$ la classe di $(2, 3)$ non è $0$ e ha ordine $2$, quindi questo quoziente non è libero.
3. Dalla dimostrazione, il punto $\mathbb{Z}_{(2)}$-razionale è $W_K \cap \mathbb{Z}_{(2)}^2$. È generato da $(2, 3)$ e modulo $2$ si ottiene la retta generata da $(0, 1)$.
4. Allora l'applicazione $g^\ast\mathcal{W} \to \mathcal{O}_{T'}^n$ può non essere iniettiva. Quindi $g^\ast\mathcal{W}$ non è un sottomodulo e non esiste funtore. Nel @pit:fop-submodule il pullback di $2\mathbb{Z}$ su $\mathbb{F}_2$ ha rango $1$ e la sua applicazione a $\mathbb{F}_2$ è $0$.
:::

::: answer chk:fop-tangent
1. La condizione su $(v_1, v_2)$ nel punto $(a, b)$ è $2bv_2 = 3a^2v_1$. In $(0, 0)$ è vuota e lo spazio tangente è il piano. In $(1, 1)$ è $2v_2 = 3v_1$. I numeri $2$ e $3$ non sono entrambi $0$ in un campo, quindi lo spazio tangente è una retta.
2. È la retta generata da $e_1 + 2\varepsilon e_2 - \varepsilon e_3$.
3. Gli elementi $c\varepsilon$ con $c \in k$ hanno tutti quadrato $0$, quindi $T_0F$ ha dimensione $1$. L'insieme $F(k)$ ha un solo elemento, $0$.
:::

::: answer chk:fop-groups
1. Sia $d = x_{11}x_{22} - x_{12}x_{21}$. L'omomorfismo è $x_{11} \mapsto x_{22}/d$, $x_{22} \mapsto x_{11}/d$, $x_{12} \mapsto -x_{12}/d$, $x_{21} \mapsto -x_{21}/d$.
2. No. Abbiamo $(1 + s)(1 + t) = 1 + s + t + st$, e $st \ne 0$ in $A$. Quindi l'immagine di $s + t$ non è il prodotto delle immagini.
3. La fibra è $\operatorname{Spec}\mathbb{F}_p[x]/(x^6 - 1)$. La derivata $6x^5$ non ha radici comuni con $x^6 - 1$ per $p \ge 5$, quindi la fibra è ridotta. Per $p = 2$ e $p = 3$ il polinomio è $(x^3 - 1)^2$ e $(x^2 - 1)^3$, e la fibra non è ridotta.
4. Abbiamo $(1 + c\varepsilon)^n = 1 + nc\varepsilon$. Quindi $T_1\mu_n$ è $0$ se $n \ne 0$ in $k$, ed è $k$ se la caratteristica di $k$ divide $n$.
:::

::: answer chk:fop-moduli
1. È $Z = \operatorname{Spec} k[t, x]/(x^2 - t)$. Per $t = 0$ la fibra è il punto doppio $x^2 = 0$. Per $t = 1$ è data da $x^2 = 1$. Questi sono i due punti $\pm 1$, oppure un punto doppio se $\operatorname{char} k = 2$.
2. Il suo anello è $k[t, t^{-1}]$, e questo non è un modulo finitamente generato su $k[t]$. Quindi $Z \to T$ non è finito.
3. Sì, $\operatorname{Spec} k$ è un $k$-schema non vuoto, e la dimostrazione usa $T = \mathbb{P}^1_k$. Il quoziente è $0$ per ogni $T$, e $\operatorname{Spec} k$ lo rappresenta.
4. Sia $T = \mathbb{P}^1_k$. Il fascio $\mathcal{O}(1) \oplus \mathcal{O}$ e il fascio libero di rango $2$ sono isomorfi su $U_0$ e su $U_1$. Non sono isomorfi su $T$, perché le loro seconde potenze esteriori sono $\mathcal{O}(1)$ e $\mathcal{O}$. Quindi il funtore non è un fascio di Zariski, e nessuno schema lo rappresenta.
:::

::: answer chk:fop-computing
1. Per il pivot nella colonna $1$ ci sono $(1, a, b)$ con $a, b \in \{ 0, 1 \}$, per il pivot nella colonna $2$ ci sono $(0, 1, a)$, e per la colonna $3$ c'è $(0, 0, 1)$. In totale sono $4 + 2 + 1 = 7$.
2. Su $\mathbb{F}_3$ ci sono $4$ punti, e ciascuno ha $3$ lifting. Quindi ci sono $12$.
3. La formula dà $8^4 \cdot \frac{1}{2} \cdot \frac{3}{4} = 1536 = 16 \cdot 96$. Ogni matrice su $\mathbb{Z}/4$ ha $2^4 = 16$ lifting a $\mathbb{Z}/8$, e un lifting di una matrice invertibile è invertibile.
:::

::: answer chk:fop-next
1. È la @prop:fop-sheaf, parte 1.
2. È $A^n/W$, un modulo localmente libero di rango $n - r$.
3. L'applicazione deve essere continua. Un insieme infinito compatto $T$ ha un punto $t$ che non è aperto, e vicino a $t$ i valori devono essere vicini al valore in $t$. Quindi la topologia di $T$ mette in relazione i numeri della famiglia.
:::

::: solution exr:fop-integer-circle
Sia $x^2 + y^2 = 1$ con interi. Allora $x^2 \le 1$ e $y^2 \le 1$, e esattamente uno dei due quadrati è $1$. I punti sono $(\pm 1, 0)$ e $(0, \pm 1)$. Il punto $(0, 1)$ ha il quadrato $(-1, 0)$ e il cubo $(0, -1)$. Quindi il gruppo è ciclico di ordine $4$.
:::

::: solution exr:fop-gl2-six
Per il teorema cinese dei resti $\mathbb{Z}/6 = \mathbb{Z}/2 \times \mathbb{Z}/3$. Una matrice su un prodotto di anelli è una coppia di matrici, ed è invertibile esattamente quando lo sono entrambe. Quindi il numero è $6 \cdot 48 = 288$.
:::

::: solution exr:fop-mu4
1. Su $\mathbb{F}_5$ si ha $x^4 - 1 = (x - 1)(x - 2)(x - 3)(x - 4)$. Ci sono quattro punti di grado $1$. Il gruppo è $\mathbb{F}_5^\times$, ciclico di ordine $4$.
2. Su $\mathbb{F}_7$ si ha $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$, e $-1$ non è un quadrato modulo $7$. Ci sono due punti di grado $1$ e un punto di grado $2$. Il gruppo è $\{ \pm 1 \}$.
3. Su $\mathbb{F}_2$ si ha $x^4 - 1 = (x - 1)^4$. C'è un punto di grado $1$ con molteplicità $4$. Il gruppo $\mu_4(\mathbb{F}_2)$ è banale.
:::

::: solution exr:fop-cross
Un punto sopra $0$ è $(a\varepsilon, b\varepsilon)$ con $a, b \in k$, e $a\varepsilon \cdot b\varepsilon = 0$ vale sempre. Quindi lo spazio tangente è tutto il piano, di dimensione $2$. Un punto sopra $(1, 0)$ è $(1 + a\varepsilon, b\varepsilon)$, e il prodotto è $b\varepsilon$. Quindi $b = 0$, e lo spazio tangente è la retta dei vettori $(a, 0)$.
:::

::: solution exr:fop-idempotents
Un omomorfismo $\mathbb{Z}[x]/(x^2 - x) \to A$ è determinato dall'immagine $e$ di $x$, e la condizione è $e^2 = e$. Quindi $E = \operatorname{Spec}\mathbb{Z}[x]/(x^2 - x)$ rappresenta il funtore sugli anelli, e $F(T) = E(T)$.

Per il teorema cinese dei resti $\mathbb{Z}[x]/(x^2 - x) \cong \mathbb{Z} \times \mathbb{Z}$. Quindi $E$ è unione disgiunta di due copie di $\operatorname{Spec}\mathbb{Z}$. Un morfismo $T \to E$ è determinato dalla controimmagine della copia $x = 1$, perché ogni schema ammette esattamente un morfismo in $\operatorname{Spec}\mathbb{Z}$. Quindi $F(T)$ è l'insieme delle parti di $T$ che sono aperto e chiusi.
:::

::: hint exr:fop-squares
Sia $K = \mathbb{Q}(\sqrt{2})$ con la coniugazione $\sigma$. Usa la descrizione di $X(K)$ con punti con omomorfismi $\kappa(x) \to K$.
:::

::: solution exr:fop-squares
Sia $K = \mathbb{Q}(\sqrt{2})$ e sia $\sigma$ il suo automorfismo tale che $\sigma(\sqrt{2}) = -\sqrt{2}$. Supponi che uno schema $X$ rappresenti $F$. Per la @prop:schm-points un elemento di $X(K)$ è una coppia $(x, \tau)$ con $\tau : \kappa(x) \to K$. Se $\sigma$ lo fissa, allora $\sigma\tau = \tau$. Quindi $\tau$ assume valori nel campo fisso $\mathbb{Q}$ e l'elemento proviene da $X(\mathbb{Q})$. Quindi ogni elemento di $F(K)$ fissato da $\sigma$ proviene da $F(\mathbb{Q})$. Ma $2 = (\sqrt{2})^2$ sta in $F(K)$ ed è fissato da $\sigma$, e $2$ non è un quadrato in $\mathbb{Q}$. Quindi nessuno schema rappresenta $F$.
:::

::: solution exr:fop-circle-gm
Per un'$R$-algebra $A$ e $(x, y) \in C(A)$ sia $u = x + iy$. Poiché $(x + iy)(x - iy) = x^2 + y^2 = 1$, è un elemento invertibile. Da $i^2 = -1$ segue $(x + iy)(x' + iy') = (xx' - yy') + i(xy' + yx')$. Quindi $(x, y) \mapsto u$ è un omomorfismo $C(A) \to A^\times$. È naturale in $A$.

L'applicazione inversa è
$$ u \mapsto \Bigl(\frac{u + u^{-1}}{2},\ \frac{u - u^{-1}}{2i}\Bigr) . $$
Questo punto sta sulla circonferenza, perché $\frac{1}{4}\bigl((u + u^{-1})^2 - (u - u^{-1})^2\bigr) = 1$. Le due applicazioni sono inverse l'una dell'altra: $x - iy = u^{-1}$ restituisce $x$ e $y$, e viceversa $\frac{1}{2}(u + u^{-1}) + \frac{1}{2}(u - u^{-1}) = u$. Per il @thm:fop-rings, che vale su ogni anello $R$, gli schemi sono isomorfi e l'isomorfismo rispetta i prodotti.

Per $R = \mathbb{F}_{13}$ prendi $i = 5$. Il numero di punti è $|\mathbb{F}_{13}^\times| = 12$.
:::

::: solution exr:fop-characters
Un morfismo $\mathbb{G}_m \to \mathbb{G}_m$ è un'unità $f$ di $k[x, x^{-1}]$. Le unità sono $cx^n$ con $c \in k^\times$ e $n \in \mathbb{Z}$. Sui punti l'applicazione è $a \mapsto ca^n$. È un omomorfismo esattamente quando $cx^ny^n = cx^n \cdot cy^n$ in $k[x^{\pm 1}, y^{\pm 1}]$, cioè quando $c = c^2$. Quindi $c = 1$, e gli omomorfismi sono le applicazioni $a \mapsto a^n$ con $n \in \mathbb{Z}$. Sono diverse per $n$ diversi.
:::

::: solution exr:fop-count-subspaces
Contiamo le liste $(v_1, \dots, v_r)$ di vettori indipendenti in $\mathbb{F}_q^n$. Il vettore $v_{i + 1}$ può essere ogni vettore esterno all'ambiente generato da $v_1, \dots, v_i$, che ha $q^i$ elementi. Quindi ci sono $\prod_{i = 0}^{r - 1}(q^n - q^i)$ liste. Ogni sottospazio di dimensione $r$ ha $\prod_{i = 0}^{r - 1}(q^r - q^i)$ basi con lo stesso ragionamento con $n = r$. Il quoziente è il numero dei sottospazi.

Per $r = 2$, $n = 4$ ottieni $15 \cdot 14/(3 \cdot 2) = 35$ per $q = 2$, e $80 \cdot 78/(8 \cdot 6) = 130$ per $q = 3$.
:::

::: hint exr:fop-sequences
Il duale di uno spazio vettoriale con una base infinita $I$ è lo spazio di tutte le funzioni su $I$. È numerabile?
:::

::: solution exr:fop-sequences
1. Sia $a_1, \dots, a_r$ un generatore dell'ideale unità di $A$ e siano $\xi_i \in F(A_{a_i})$ concordi sugli anelli $A_{a_ia_j}$. Per ogni $m$ gli $m$-esimi termini si incollano in un unico elemento di $A$, perché $A \mapsto A$ è il funtore di $\mathbb{A}^1$. Solo un numero finito di questi elementi non è $0$, poiché i $\xi_i$ sono finiti e ciascuno ha un numero finito di termini non nulli. Quindi $F$ è un fascio di Zariski.

Gli elementi di $T_0F$ sono le successioni $(c_1\varepsilon, c_2\varepsilon, \dots)$ con $c_m \in k$ e solo un numero finito di $c_m \ne 0$. L'addizione e la moltiplicazione per scalari agiscono su ogni termine. Quindi $T_0F$ è uno spazio vettoriale su $\mathbb{F}_2$ con una base infinita numerabile. È un insieme infinito numerabile.
2. Supponi che $X$ rappresenti $F$, e sia $x \in X(k)$ il punto della successione $0$. Le operazioni di uno spazio tangente sono definite dal funtore. Quindi $T_0F \cong \operatorname{Hom}_k(E, k)$ con $E = \mathfrak{m}/\mathfrak{m}^2$, per la @prop:fop-tangent. Se $E$ ha dimensione finita, allora il duale è un insieme finito. Se $E$ ha una base infinita $I$, allora il duale è l'insieme di tutte le funzioni $I \to \mathbb{F}_2$, cioè di tutti i sottoinsiemi di $I$. Questo insieme non è numerabile. In entrambi i casi non è un insieme infinito numerabile, una contraddizione.
:::

::: solution exr:fop-separated
1. Sia $x$ il punto immagine. La composizione $k \to \kappa(x) \to k$ è l'identità, quindi $\kappa(x) = k$. Verifichiamo il morfismo sugli aperti affini $U = \operatorname{Spec} B$ di $X$. Se $x \in U$, allora il morfismo è dato da un omomorfismo di $k$-algebre $B \to k$. È suriettivo, quindi $\operatorname{Spec} k \to U$ è un'immersione chiusa. Se $x \notin U$, allora la controimmagine di $U$ è vuota e lo schema vuoto è un sottoschema chiuso di $U$. Essere un'immersione chiusa è una proprietà locale su $X$, quindi la tesi segue.
2. Sia $d : G \times_k G \to G$ il morfismo $(g, h) \mapsto gh^{-1}$ sui punti. Una coppia $(g, h) \in G(T) \times G(T)$ soddisfa $g = h$ esattamente quando $d(g, h)$ è l'elemento neutro di $G(T)$. Quindi il quadrato con la diagonale $G \to G \times_k G$, il morfismo $d$, il morfismo strutturale $G \to \operatorname{Spec} k$ e $e : \operatorname{Spec} k \to G$ è un prodotto fibrato. Per la parte 1 il morfismo $e$ è un'immersione chiusa. Un cambio di base di un'immersione chiusa è un'immersione chiusa (@prop:fpr-immersions). Quindi la diagonale è un'immersione chiusa e $G$ è separato.
:::

::: solution exr:fop-orthogonal
Un punto sopra $1$ è $1 + \varepsilon N$ con una matrice $N$ sopra $k$. Abbiamo
$$ (1 + \varepsilon N)^{\mathsf{T}}(1 + \varepsilon N) = 1 + \varepsilon(N + N^{\mathsf{T}}) . $$
Quindi lo spazio tangente è lo spazio delle matrici con $N^{\mathsf{T}} = -N$.

Se $\operatorname{char} k \ne 2$, allora la diagonale di $N$ è $0$ e gli elementi sopra la diagonale sono libere. La dimensione è $n(n - 1)/2$. Se $\operatorname{char} k = 2$, allora la condizione è $N^{\mathsf{T}} = N$. Anche la diagonale è libera e la dimensione è $n(n + 1)/2$.

Lo schema $\operatorname{O}_1$ è dato da $x^2 = 1$, quindi è $\mu_2$. Se $\operatorname{char} k \ne 2$ consta di due punti $\operatorname{Spec} k$ ed è liscio. Se $\operatorname{char} k = 2$ è $\operatorname{Spec} k[x]/((x - 1)^2)$. Questo non è ridotto, quindi non è liscio.
:::

::: hint exr:fop-alpha-mu
Per la parte 2 scrivi l'omomorfismo come polinomio $f$ di grado inferiore a $p$ tale che $f(x + y) = f(x)f(y)$ modulo $x^p$ e $y^p$. Confronta i termini lineari in $y$.
:::

::: solution exr:fop-alpha-mu
1. In caratteristica $p$ si ha $x^p - 1 = (x - 1)^p$. Quindi l'applicazione $x \mapsto x - 1$ induce un isomorfismo $\mathbb{F}_p[x]/(x^p) \to \mathbb{F}_p[x]/(x^p - 1)$.
2. Un morfismo $\alpha_p \to \mathbb{G}_m$ è un elemento invertibile di $\mathbb{F}_p[x]/(x^p)$, scritto come polinomio $f = f_0 + f_1x + \dots + f_{p - 1}x^{p - 1}$. È un omomorfismo esattamente quando
$$ f(x + y) = f(x)f(y) \quad\text{in } \mathbb{F}_p[x, y]/(x^p, y^p) . $$
   L'elemento neutro va nell'elemento neutro, quindi $f_0 = 1$. Confrontiamo i coefficienti di $y$: sono polinomi in $x$ di grado minore di $p$ e ottieni $f'(x) = f_1f(x)$. Il coefficiente di $x^{p - 1}$ in $f'$ è $0$, quindi $f_1f_{p - 1} = 0$. Il coefficiente di $x^{m - 1}$ dà $mf_m = f_1f_{m - 1}$ per $1 \le m \le p - 1$, e perciò $m!f_m = f_1^m$. Per $m = p - 1$ si trova $f_1^p = 0$. Quindi $f_1 = 0$, tutti i $f_m$ con $m \ge 1$ sono nulli e $f = 1$.

Un isomorfismo $\alpha_p \to \mu_p$ seguito dall'inclusione $\mu_p \to \mathbb{G}_m$ sarebbe un omomorfismo iniettivo sui punti. L'omomorfismo banale non è iniettivo su $\alpha_p(\mathbb{F}_p[\varepsilon])$, che ha $p$ elementi. Quindi non esiste un tale isomorfismo.
:::

::: solution exr:fop-distinct-points
Il morfismo $Z \to T$ è piatto e di presentazione finita, perché localmente su $T$ è dato dall'algebra libera $A[x]/(f)$. Un morfismo è étale quando è liscio di dimensione relativa $0$ (@def:smo-etale). Poiché $T$ è localmente noetheriano, il @thm:flm-smooth ci permette di verificare questa condizione sulle fibre. La fibra sopra $t \in T$ è $\operatorname{Spec}\kappa[x]/(f_t)$ con $\kappa = \kappa(t)$ e $f_t$ immagine di $f$.

Questo fibrato è étale su $\kappa$ esattamente quando $f_t$ e la sua derivata $f_t'$ generano l'ideale unità di $\kappa[x]$, per il criterio jacobiano per un'equazione in una variabile. Questo significa che $f_t$ non ha radici multiple in una chiusura algebrica di $\kappa$. Per la proprietà del discriminante questo vale esattamente quando $\Delta(t) = \Delta(c_1(t), \dots, c_n(t)) \ne 0$ in $\kappa$.

Quindi $Z \to T$ è étale se e solo se $\Delta(t) \ne 0$ per ogni $t \in T$. Questo significa che l'immagine di $T \to \mathbb{A}^n$ è contenuta in $D(\Delta)$.
:::

::: solution exr:fop-frobenius
1. Il nucleo è $K(A) = \{ a : a^p = 0 \}$ per $\mathbb{G}_a$ e $\{ a : a^p = 1 \}$ per $\mathbb{G}_m$. Quindi $K$ è $\alpha_p$ e $\mu_p$.

Per $\mathbb{G}_a$ il morfismo $\varphi$ è l'omomorfismo $k[x] \to k[x]$ di $k$-algebre con $x \mapsto x^p$. È iniettivo con immagine $R = k[x^p]$, e $k[x]$ è intero su $R$. Quindi ogni primo di $R$ è della forma $\mathfrak{q} \cap R$ per un primo $\mathfrak{q}$ di $k[x]$. Per $g \in k[x]$ si ha $g^p \in R$, perché la $p$-esima potenza di una somma è la somma delle $p$-esime potenze. Ora $g \in \mathfrak{q}$ se e solo se $g^p \in \mathfrak{q} \cap R$. Quindi $\mathfrak{q} \cap R$ determina $\mathfrak{q}$, e $\varphi$ è una biiezione sugli punti. Lo spazio $\mathbb{G}_m$ è l'aperto $D(x)$, ed è controimmagine di se stesso. Quindi $\varphi$ è una biiezione anche lì.
2. Gli elementi $\varepsilon \in \alpha_p(k[\varepsilon])$ e $1 + \varepsilon \in \mu_p(k[\varepsilon])$ non sono neutri. Quindi $K$ non è banale. In un campo algebricamente chiuso ogni elemento $a$ ammette una $p$-esima radice, perché $x^p - a$ ha uno zero, e la radice di $a \ne 0$ non è $0$. Ma per $A = k[x, x^{-1}]$ l'unità $x$ non è una $p$-esima potenza. Quindi $G(A) \to G(A)$ non è suriettivo, in entrambi i casi.
:::

::: hint exr:fop-hilbert-tangent
Per la parte 1 usa il @thm:flt-ideal-criterion. L'anello $k[\varepsilon]$ ha solo tre ideali. Per la parte 2 guarda la @prop:fop-tangent-grassmannian.
:::

::: solution exr:fop-hilbert-tangent
1. Gli ideali di $k[\varepsilon]$ sono $0$, $(\varepsilon)$ e $(1)$. Per il @thm:flt-ideal-criterion il modulo $M$ è piatto se e solo se $(\varepsilon) \otimes M \to M$ è iniettivo. L'ideale $(\varepsilon)$ è isomorfo a $k[\varepsilon]/(\varepsilon)$, con $\varepsilon \mapsto 1$. Quindi $(\varepsilon) \otimes M \cong M/\varepsilon M$, e l'applicazione diventa $m + \varepsilon M \mapsto \varepsilon m$. È iniettiva esattamente quando $\varepsilon m = 0$ implica $m \in \varepsilon M$.
2. Per $\varphi \in \operatorname{Hom}_B(I, B/I)$ sia
$$ J_\varphi = \{ a + \varepsilon b : a \in I,\ b + I = \varphi(a) \} . $$
   È chiuso rispetto alla somma. Per $c + \varepsilon d \in B[\varepsilon]$ si ha $(c + \varepsilon d)(a + \varepsilon b) = ca + \varepsilon(cb + da)$, e $cb + da + I = c\varphi(a) = \varphi(ca)$. Quindi $J_\varphi$ è un ideale, e la sua immagine in $B$ è $I$. Sia $M = B[\varepsilon]/J_\varphi$, e sia $m$ la classe di $c + \varepsilon d$ con $\varepsilon m = 0$. Allora $\varepsilon c \in J_\varphi$, quindi $c + I = \varphi(0) = 0$ e $c \in I$. Scegli $b$ con $b + I = \varphi(c)$. Allora $c + \varepsilon b \in J_\varphi$, e $m$ è la classe di $\varepsilon(d - b)$. Per la parte 1 il modulo $M$ è piatto.

Viceversa, sia $J$ una deformazione. Affermiamo che $\varepsilon c \in J$ se e solo se $c \in I$. Se $c \in I$, allora esiste $c + \varepsilon b \in J$, e $\varepsilon c = \varepsilon(c + \varepsilon b) \in J$. Se $\varepsilon c \in J$, allora per la parte 1 la classe di $c$ appartiene a $\varepsilon M$. Quindi $c - \varepsilon e \in J$ per qualche $e \in B$, e quindi $c \in I$. Per $a \in I$ scegli $a + \varepsilon b \in J$. Per l'affermazione, $b$ è unico modulo $I$. Poni $\varphi(a) = b + I$. Quest'applicazione è $B$-lineare, poiché $J$ è un ideale, e $J = J_\varphi$. Le due costruzioni sono inverse l'una dell'altra.
3. Sia $B = k[x, y]$. L'anello $B/I$ ha base $1, x, y$. Per una deformazione $J$, l'anello $B[\varepsilon]/J$ è finito su $k[\varepsilon]$, perché è generato dai sollevamenti di $1, x, y$. Quindi ogni deformazione è un punto del funtore di Hilbert di $\mathbb{A}^2_k$, e lo spazio tangente è $\operatorname{Hom}_B(I, B/I)$.

L'ideale $I$ è generato da $x^2, xy, y^2$, e tutte le relazioni tra essi seguono da $y \cdot x^2 = x \cdot xy$ e $y \cdot xy = x \cdot y^2$. Quindi un omomorfismo è una terna $(a, b, c)$ in $B/I$ con $ya = xb$ e $yb = xc$. Siano $a_0, b_0, c_0$ i termini costanti. I prodotti di $x$ e $y$ con $x$ e $y$ sono $0$ in $B/I$. Quindi le condizioni sono $a_0y = b_0x$ e $b_0y = c_0x$, cioè $a_0 = b_0 = c_0 = 0$. I termini lineari sono liberi, e ce ne sono $3 \cdot 2 = 6$. La dimensione è $6$.
:::

::: solution exr:fop-count-mod-m
1. Ogni addendo diretto $W$ di rango $r$ di $(\mathbb{Z}/m)^n$ è libero, perché $\mathbb{Z}/m$ è un prodotto finito di anelli locali. Le righe di una matrice $r \times n$ sono una base di un addendo diretto esattamente quando i suoi minori di ordine $r$ generano l'ideale unità. Questo significa che le righe sono indipendenti modulo ogni primo $p$ che divide $m$. Ogni $W$ ha $|\operatorname{GL}_r(\mathbb{Z}/m)|$ basi. Quindi contiamo le matrice i cui minori e $m$ hanno massimo comun divisore $1$, e dividiamo. La funzione `Summands` in `examples/G13/functors/` fa questo. Per $\operatorname{Gr}(2, 4)$ e $m = 2, 3, 4$ trova $35, 130, 560$.
2. Per $m = \prod p^e$ il numero è
$$ \prod_{p \mid m} p^{(e - 1)r(n - r)} \prod_{i = 0}^{r - 1}\frac{p^n - p^i}{p^r - p^i} . $$
   I punti su un prodotto di anelli sono liste di punti, e un punto su $\mathbb{F}_p$ ha $p^{(e - 1)r(n - r)}$ sollevamenti a $\mathbb{Z}/p^e$ per mezzo delle carte. Per $r = 1$, $n = 2$ questo dà $\prod_{p \mid m}(p^e + p^{e - 1}) = m\prod_{p \mid m}(1 + 1/p)$. Per un primo $m$ si ha $m + 1$. Se $m = p^e$ con $e \ge 2$, si ha $m + p^{e - 1} > m + 1$. Se due primi distinti $p$ e $q$ dividono $m$, il numero è maggiore di $m + m/p > m + 1$. Quindi i numeri coincidono esattamente quando $m$ è primo. Il programma conferma la formula per $m \le 12$.
:::

::: solution exr:fop-lean
```lean
import Mathlib

open LaurentPolynomial

example (A : Type*) [CommRing A] (u : Aˣ) :
    ∃! f : ℤ[T;T⁻¹] →+* A, f (T 1) = u := by
  refine ⟨eval₂ (Int.castRingHom A) u, by simp, fun g hg => ?_⟩
  refine IsLocalization.ringHom_ext (Submonoid.powers (Polynomial.X : Polynomial ℤ)) ?_
  refine Polynomial.ringHom_ext' (RingHom.ext_int _ _) ?_
  simp [hg]
```

Su carta: l'anello $\mathbb{Z}[T, T^{-1}]$ è la localizzazione di $\mathbb{Z}[T]$ rispetto alle potenze di $T$. Un omomorfismo da $\mathbb{Z}[T]$ è determinato dall'immagine $u$ di $T$, e si estende alla localizzazione in un unico modo esattamente quando $u$ è invertibile. Quindi $\operatorname{Spec}\mathbb{Z}[T, T^{-1}] = \mathbb{G}_m$ rappresenta $A \mapsto A^\times$. La dimostrazione in Lean usa `LaurentPolynomial.eval₂` per l'esistenza e `IsLocalization.ringHom_ext` per l'unicità.
:::
