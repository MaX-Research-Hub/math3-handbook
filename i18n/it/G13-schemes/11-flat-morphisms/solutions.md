---
title: Soluzioni
source: content/G13-schemes/11-flat-morphisms/solutions.md
source_hash: "59d21f45"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:flm-opening
1. $x^3y^2 = (xy)^2x = t^2x$ e $xy = t$. Quindi l'elemento è $t \cdot 1 + t^2 \cdot x + 1 \cdot y^4$.
2. Esattamente per $c \neq 0$. Allora $xy - c$ è irriducibile. Per $c = 0$ si ha $x \cdot y = 0$. La piattezza non vede la differenza: l'anello ha la stessa base su $k$ in entrambi i casi.
3. L'anello è $k[t, 1/t]$, una localizzazione di $k[t]$, quindi è piatto. Solo la fibra sopra $t = 0$ è vuota.
4. La classe di $tx - 1$. È annichilita da $t$ e non è $0$, perché $t^2x - t$ non divide $tx - 1$.
:::

::: answer chk:flm-flat
1. Il modulo $\mathbb{Z}/6$ ha torsione, quindi non è piatto su $\mathbb{Z}$. Per $A = \mathbb{Z} \times \mathbb{Z}$ il modulo $A/I = \mathbb{Z} \times 0$ è una somma diretta di $A$, quindi è piatto. L'immagine è aperta e chiusa.
2. È piatto per ogni $n$. Per $n \ge 1$ l'anello è $\mathbb{Z}[1/n]$, mentre per $n = 0$ è l'anello nullo. È fedelmente piatto solo per $n = 1$: per $n \ge 2$ mancano i primi che dividono $n$.
3. Le componenti sono i piani $t = 0$, $x = 0$ e $y = 0$. Il primo giace sopra il punto $t = 0$. Quindi lo schema non è piatto sulla retta dei $t$, per la parte 3 della @prop:flm-curve.
4. In generale no. Il morfismo $X_T \to X$ è il cambio di base di $T \to S$ e non di $X \to S$. Per $X = S = \mathbb{A}^1_k$ e per l'origine $T$ si ha $T \to S$, che non è piatto.
:::

::: answer chk:flm-dimension
1. Il polinomio $x^2 + 2$ è irriducibile modulo $5$, poiché $-2 = 3$ non è un quadrato. Quindi $(5, x^2 + 2)$ è un punto chiuso, e i numeri sono $2 = 1 + 1$. Il primo $(x)$ sta sopra $(0)$. Ha altezza $1$ e nella fibra generica $\mathbb{A}^1_{\mathbb{Q}}$ è un punto chiuso. I numeri sono $1 = 0 + 1$.
2. L'anello locale della sorgente è $k$, di dimensione $0$. La base ha dimensione $2$ e la fibra è $\operatorname{Spec} k$ con dimensione $0$. Ma $0 \neq 2 + 0$.
3. Sia $(a, b)$ l'immagine. Allora $a = 1 + xy$ e $b = az + x$. Per $a \neq 0$ la fibra è la curva $xy = a - 1$ con $z = (b - x)/a$. Per $a = 0$ e $b \neq 0$ ottieni $x = b$ e $y = -1/b$, e $z$ è libero. Per $a = b = 0$ ottieni $x = 0$ e $a = 1$, quindi questa fibra è vuota. Tutte le altre hanno dimensione $1$. Un morfismo piatto non ha fibre di dimensione $2$, perché l'@eq:flm-equal-dimension dà $3 - 2 = 1$. (Il morfismo qui è piatto per l'@exr:flm-miracle.)
4. Si usa nella prima formula. $\dim X$ è calcolata nel punto $x$, e questo richiede che tutte le componenti per $x$ abbiano la stessa dimensione di $X$. L'unione disgiunta di $\mathbb{A}^1_S$ e $\mathbb{A}^2_S$ è un esempio per la retta $S$. Il prodotto di $S$ con l'unione di un piano e una retta nello spazio è un altro esempio.
:::

::: answer chk:flm-generic
1. Prendi $a = 6$. Su $\mathbb{Z}[1/6]$ il modulo è $\mathbb{Z}[1/6][x]/(x^2 - x)$, libero con base $1, x$. Il rango è $2$.
2. No. Abbiamo $\mathbb{Q}_a = \mathbb{Q}$. Due elementi di $\mathbb{Q}$ sono dipendenti su $\mathbb{Z}[1/a]$, e $\mathbb{Q}$ non è generato da un solo elemento. $\mathbb{Q}$ non è un modulo finitamente generato su un'algebra di tipo finito su $\mathbb{Z}$.
3. L'immagine non è vuota, è chiusa, ed è aperta per il @thm:flm-open. Poiché $S$ è connesso, l'immagine è $S$.
4. Sì. L'anello è libero su $\mathbb{Z}$ con base $1, x$, quindi il morfismo è piatto, ed è di tipo finito.
:::

::: answer chk:flm-smooth
1. La fibra è $M/tM = k[x]_{(x)}$. Gli elementi $x$ e $x - t$ hanno entrambi immagine $x$, e la moltiplicazione per $x$ è iniettiva. Quindi il lemma si applica. L'elemento $t$ ha immagine $0$, e il lemma non si applica.
2. È piatto, poiché $\mathbb{Z}[i]$ è libero. La fibra sopra $p$ è $\operatorname{Spec}\mathbb{F}_p[x]/(x^2 + 1)$. È liscia per $p \neq 2$, mentre per $p = 2$ è $\operatorname{Spec}\mathbb{F}_2[x]/(x + 1)^2$. Quindi il morfismo è liscio in tutti i punti tranne $(1 + i)$.
3. Si usa dove la relazione $\sum_i p_iu_i = 0$ è banale. Per l'origine sulla retta si prendi $P = A = k[t]$, $J = (t)$ e $r = 0$. Allora $J' = tA_{(t)}$ è contenuto in $\mathfrak{p}R'$, ma $\mathfrak{p}J' = t^2A_{(t)}$ è più piccolo di $J'$.
4. No. L'anello $k[t, x]/(x(tx - 1)^2)$ è piatto su $k[t]$: nessun polinomio non nullo in $t$ è un divisore dello zero, perché è primo rispetto a $x$ e rispetto a $tx - 1$. Per $t = 0$ la fibra è $\operatorname{Spec} k[x]/(x)$, che è liscia. Per $t = c \neq 0$ il punto $x = 1/c$ è un punto doppio. I punti cattivi $x = 1/t$ vanno all'infinito per $t \to 0$. Il loro insieme è chiuso in $X$, ma la sua immagine sulla retta non è chiusa.
:::

::: answer chk:flm-limits
1. In $\mathbb{A}^1$ il sottoschema chiuso $tx = 1$ è piatto sulla retta dei $t$ e la sua fibra sopra $0$ è vuota. Quindi il limite è vuoto. In $\mathbb{P}^1$ con coordinate $(w : x)$ l'equazione è $tx = w$. Per $t = 0$ si ha $w = 0$, quindi il limite è il punto all'infinito.
2. L'equazione senza denominatori è $ty = x$. L'anello $k[t, x, y]/(ty - x) \cong k[t, y]$ è piatto su $k[t]$. Per $t = 0$ ottieni $x = 0$, l'asse $y$.
3. Il sottoschema $Y \times C$ di $\mathbb{P}^n_k \times C$ è piatto su $C$ (@prop:flm-permanence, poiché $Y$ è piatto su $k$) e estende $Z^\ast$. Per l'unicità del @thm:flm-limit è la chiusura piatta. La sua fibra sopra $o$ è il cambio di base di $Y$ a $\kappa(o)$.
4. Si ha $z(xz - ayw) - x(z^2 - a^2w(x + w)) = -aw(yz - ax(x + w))$. Quindi $h = w(yz - ax(x + w))$ appartiene a $(I : a^\infty)$. Per $a = 0$ l'ideale $I$ diventa $(z^2, xz)$ e $h$ diventa $wyz$, che non vi appartiene. Quindi $h \notin I$.
:::

::: answer chk:flm-hilbert
1. Una conica giace in un piano e ha polinomio di Hilbert $2m + 1$. Due rette sghembe hanno $2m + 2$, quindi non sono ammissibili. La retta doppia $z = x^2 = 0$ è una curva piana di grado $2$ e ha $2m + 1$. È ammissibile: prendi $z = x^2 - tyw = 0$.
2. È la costante $r$. In una famiglia proiettiva piatta di punti su una base connessa, la somma dei numeri $\dim_{\kappa(s)}\mathcal{O}_{Z_s,z}$ sui punti $z$ di $Z_s$ è costante.
3. Per $t \neq 0$ il determinante dei tre punti è $t \neq 0$, quindi nessuna forma lineare si annulla su di essi. Il limite consta dei tre punti $(1 : 0 : 0)$, $(0 : 1 : 0)$, $(1 : 1 : 0)$, e $z$ si annulla su di essi. Non c'è contraddizione. L'ideale $J_0$ non contiene alcuna forma lineare e ha funzione di Hilbert $1, 3, 3, \dots$. Definisce il limite, ma è più piccolo dell'ideale di tutte le forme che si annullano sul limite. I due ideali coincidono in gradi grandi.
4. No. Per $t = c \neq 0$ la fibra è il punto $x = 0$ con polinomio $1$. Per $t = 0$ è $\mathbb{P}^1$ con polinomio $m + 1$.
:::

::: answer chk:flm-descent
1. Nel complesso di Amitsur di $M = K$ per $K \to L$ si ha $d(x) = 1 \otimes x - x \otimes 1 = 0$. Quindi $x$ proviene da $K$ per il @thm:flm-amitsur.
2. Il nucleo è formato dagli elementi di torsione. Quindi l'applicazione non è iniettiva esattamente quando $M$ ha torsione. Il caso generale della dimostrazione non funziona: dopo $\otimes\,\mathbb{Q}$ la successione è esatta, ma $\mathbb{Q}$ non è fedelmente piatto su $\mathbb{Z}$, quindi questo non dà l'esattezza prima.
3. Un $B$-modulo è una coppia $(N_1, N_2)$ di $A$-moduli. Si ha $N \otimes B = \prod_{i,j} N_i$ e $B \otimes N = \prod_{i,j} N_j$, quindi $\varphi$ è una famiglia di isomorfismi $\varphi_{ij} : N_i \to N_j$ di $A$-moduli, per $i, j \in \{1, 2\}$. La condizione di cociclo è $\varphi_{il} = \varphi_{jl}\varphi_{ij}$. Dà $\varphi_{ii} = \operatorname{id}$ e $\varphi_{21} = \varphi_{12}^{-1}$. Quindi un dato di discesa è un isomorfismo $N_1 \to N_2$.
4. Tiriamo indietro @eq:flm-cocycle lungo la moltiplicazione $B \otimes B \otimes B \to B$. Ciascuna delle tre applicazioni diventa $\psi$, quindi $\psi = \psi \circ \psi$. Poiché $\psi$ è un isomorfismo, $\psi = \operatorname{id}$.
:::

::: answer chk:flm-galois
1. $\sigma(cz) = i\bar{c}\bar{z} = \bar{c}\sigma(z)$ and $\sigma^2(z) = i\,\overline{i\bar{z}} = i(-i)z = z$. I vettori fissi sono i multipli reali di $1 + i$, perché $i(1 - i) = 1 + i$.
2. Prendi $Y = \operatorname{Spec}\mathbb{C}$. Abbiamo $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \cong \mathbb{C} \times \mathbb{C}$, quindi $Y_{\mathbb{C}} \cong X_{\mathbb{C}}$ è formato da due punti. Per $Y$ la coniugazione scambia i due punti, mentre per $X$ li fissa.
3. È isomorfo a $\mathbb{P}^1_{\mathbb{R}}$, con $(u : v) \mapsto (u^2 - v^2 : 2uv : u^2 + v^2)$. Ha punti reali, quindi non è isomorfo a $Q$.
4. L'azione è lineare su $L$ e non semilineare. Per $s \neq \operatorname{id}$ esiste un $c \in L$ con $s(c) \neq c$, e allora $s(cv) = cv \neq s(c)s(v)$ per $v \neq 0$. Qui $V^G = V$ ha dimensione $n[L : K]$ su $K$.
:::

::: answer chk:flm-computing
1. Abbiamo $uF = ut(x_0 - tx_1) = x_0 - tx_1$ modulo $1 - ut$. Quindi $x_0 - tx_1$ appartiene a $(I : t^\infty)$ e genera questo ideale. Per $t = 0$ ottieni $x_0$ e il limite è il punto $(0 : 1)$.
2. Nella retta affine $F_1 = tx - 1$ diventa $-1$ per $t = 0$ e il limite è vuoto. Con $w$ per il punto all'infinito la forma è $tx - w$ e diventa $-w$. Quindi la forma omogenea trova il limite all'infinito, mentre l'altra lo perde.
3. L'equazione $\omega v^2 = v$ ha come soluzioni $0$ e $\omega^{-1} = \omega^2$. Quindi $\omega^2$ è una base su $\mathbb{F}_2$. La condizione @eq:flm-norm è $\omega \cdot \omega^2 = 1$.
4. Per la @prop:flm-limit-hilbert i conti sono uguali per tutte le forme $F_i$. Quindi il programma ha un errore, oppure l'input non era omogeneo.
:::

## Esercizi

::: solution exr:flm-integers
In $\mathbb{Z}[x]/(2x)$ l'elemento $x$ non è $0$ e $2x = 0$. Quindi questo anello ha torsione e non è piatto. L'anello $\mathbb{Z}[x]/(2x - 1) = \mathbb{Z}[1/2]$ è una localizzazione. È piatto ma non fedelmente piatto, perché la fibra sopra $2$ è vuota. L'anello $\mathbb{Z}[x]/(x^2 - 2)$ è libero con base $1, x$. Quindi è fedelmente piatto.
:::

::: solution exr:flm-two-points
L'ideale dei due punti è $(x(x - t))$. L'anello $k[t, x]/(x^2 - tx)$ è libero su $k[t]$ con base $1, x$, quindi è piatto. Il limite è $x^2 = 0$, un punto doppio in $0$. Allo stesso modo i $n$ punti hanno ideale $\prod_{i = 0}^{n - 1}(x - it)$, con un polinomio monico di grado $n$ in $x$. Il quoziente è libero di rango $n$ e il limite è $x^n = 0$.
:::

::: solution exr:flm-fibre-dimensions
Sia $(a, b)$ un punto del codominio.

Per $(x, y) \mapsto (x, xy)$: se $a \neq 0$, la fibra è il punto $(a, b/a)$, di dimensione $0$. Sopra $(0, 0)$ essa è la retta $x = 0$, di dimensione $1$. Sopra $(0, b)$ con $b \neq 0$ essa è vuota.

Per $(x, y) \mapsto (x^2, xy)$: se $a \neq 0$, allora $x^2 = a$ e $y = b/x$. Questa ha dimensione $0$. Sopra $(0, 0)$ la fibra è $x^2 = xy = 0$, la retta $x = 0$ con un punto incorporato, di dimensione $1$. Sopra $(0, b)$ con $b \neq 0$ è vuota.

Per il @cor:flm-equal-dimension un morfismo piatto avrebbe fibre di dimensione solo $2 - 2 = 0$. Quindi nessuno dei due è piatto.
:::

::: solution exr:flm-nodal-polynomial
Sia $T = k[w, x, y, z]/I$. Da $F(1, 0, 0) = 0$ segue $F \in (x, y)$. L'ideale $zT$ è annullato da $x$, $y$ e $z$, quindi è generato dagli elementi $w^{m - 1}z$ in grado $m \ge 1$. Non sono $0$: un elemento di $I$, scritto come polinomio in $z$, ha un coefficiente di $z$ che appartiene a $(x, y) \subseteq k[w, x, y]$, e $w^{m - 1}$ non vi appartiene. Quindi $zT$ ha dimensione $1$ in ogni grado $m \ge 1$.

Il quoziente $T/zT$ è $k[w, x, y]/(F)$. Per $m \ge d$ la sua dimensione in grado $m$ è
$$ \binom{m + 2}{2} - \binom{m - d + 2}{2} = dm - \frac{d(d - 3)}{2} . $$
Quindi il polinomio di Hilbert di $I$ è $dm - d(d - 3)/2 + 1$. Per $d = 3$ è $3m + 1$, come per la cubica torta, e l'@eq:flm-cubic-limit è questo caso.
:::

::: hint exr:flm-closed-open
Tensorizza $I \to A$ con $A/I$. Un ideale finitamente generato con $I = I^2$ è generato da un elemento $e$ con $e^2 = e$.
:::

::: solution exr:flm-closed-open
1. Sia $\operatorname{Spec} A \subseteq X$ aperto e sia $I$ l'ideale di $Z$ lì. È generato da un numero finito di elementi, per la @prop:mph-presentation per $A \to A/I$. Poiché $A/I$ è piatto su $A$, l'inclusione $I \to A$ induce un'applicazione iniettiva $I \otimes_A A/I = I/I^2 \to A/I$. Quest'applicazione è $0$. Quindi $I = I^2$. Per il lemma di Nakayama esiste un $e \in I$ con $(1 - e)I = 0$. Allora $e^2 = e$ e $I = (e)$. Quindi $V(I) = V(e) = D(1 - e)$ è aperto.
2. Sia $A = \prod_{n \ge 1}\mathbb{F}_2$ e sia $I$ l'ideale delle successioni con un numero finito di uni. Per l'@exr:flt-not-projective ogni $A$-modulo è piatto, quindi $V(I) \to \operatorname{Spec} A$ è un'immersione chiusa piatta. Supponi che $V(I)$ sia aperto. Allora $D(I) = \operatorname{Spec} A \setminus V(I)$ è chiuso, quindi è quasicompatto. Sia $e_n$ la successione con gli uni nelle prime $n$ posizioni. Allora $D(I) = \bigcup_n D(e_n)$ e gli insiemi $D(e_n)$ crescono. Quindi $D(I) = D(e_n)$ per qualche $n$. Ma il primo delle successioni con $0$ nella posizione $n + 1$ sta in $D(e_{n + 1})$ e non in $D(e_n)$. Questo è una contraddizione.
:::

::: solution exr:flm-node
Abbiamo $s^2(s^2 - 1)^2 = (s^2 - 1)^2 \cdot s^2$, quindi $y^2 - x^2(x + 1)$ viene mandato a $0$. Gli elementi $x^i$ e $x^iy$ formano una base di $A$ su $k$. Le loro immagini hanno gradi $2i$ e $2i + 3$ in $s$. Questi numeri sono tutti diversi, quindi l'applicazione è iniettiva. È finita, perché $s$ è uno zero del polinomio monico $X^2 - (x + 1)$.

Sia $\mathfrak{m} = (x, y) \subseteq A$ l'ideale del nodo. L'ideale di $k[s]$ generato da $x$ e $y$ è $(s^2 - 1)$, perché $y$ viene mandato in $s(s^2 - 1)$. Quindi $k[s]/\mathfrak{m}k[s]$ ha dimensione $2$ su $A/\mathfrak{m} = k$. Se $k[s]$ fosse piatto su $A$, allora $k[s]_{\mathfrak{m}}$ sarebbe libero su $A_{\mathfrak{m}}$ (@thm:flt-local-free) e il suo grado sarebbe $2$. Ma $s = y/x$ appartiene al campo delle frazioni di $A$. Quindi il grado su questo campo è $1$. Questa è una contraddizione.
:::

::: solution exr:flm-three-points
1. Sia $J = (x^2 - tx,\ xy,\ y^2 - ty)$ in $k[t, x, y]$. Il quoziente è generato su $k[t]$ da $1, x, y$. Per $t \neq 0$ i tre punti sono zeri di $J$, e $1, x, y$ sono funzioni indipendenti su di essi. Quindi $1, x, y$ è una base su $k[t]$, il quoziente è piatto, e per $t \neq 0$ è l'anello dei tre punti. Il limite è $(x^2, xy, y^2)$.
2. I punti appartengono a $y = x^2$, e le loro coordinate $x$ sono gli zeri di $x^3 - t^2x$. Sono distinti per $t \neq 0$, poiché $2 \neq 0$. L'anello $k[t, x, y]/(y - x^2,\ x^3 - t^2x)$ è libero su $k[t]$ con base $1, x, x^2$. Il limite è $(y - x^2,\ x^3)$.

Entrambi i limiti sono un anello con un anello di grado $3$. Non sono isomorfi. Nel primo anello l'ideale massimale $(x, y)$ richiede due generatori, perché il suo quadrato è $0$. Il secondo anello è $k[x]/(x^3)$ e il suo ideale massimale è generato da $x$.
:::

::: solution exr:flm-generic-fibre
Sia $x \in X$ e sia $\operatorname{Spec} A$ un intorno aperto affine di $f(x)$. Contiene il punto generico $\eta$ di $S$, perché $\eta$ appartiene a ogni aperto non vuoto. Sia $\operatorname{Spec} B$ un intorno aperto affine di $x$ che viene mandato in $\operatorname{Spec} A$. Il primo $\mathfrak{p}_0$ di $\eta$ è contenuto nel primo $\mathfrak{p}$ di $f(x)$, poiché $S$ è irriducibile. Per discesa (@thm:flt-going-down) esiste un primo di $B$ sopra $\mathfrak{p}_0$. Quindi $\eta \in f(X)$.

Non abbiamo usato «tipo finito». L'inclusione dell'origine nella retta affine è di tipo finito e non è piatta, e non incontra la fibra generica.
:::

::: solution exr:flm-squares
1. Ogni monomio $x^ay^b$ è, in un unico modo, uno tra $1, x, y, xy$ moltiplicato per un monomio in $x^2$ e $y^2$. Quindi questi quattro monomi costituiscono una base di $k[x, y]$ su $k[x^2, y^2]$. Un modulo libero è piatto.
2. La fibra sull'origine è $\operatorname{Spec} k[x, y]/(x^2, y^2)$, un punto con anello di dimensione $4$. Abbiamo $k[x, y] = A[x, y]/(x^2 - a, y^2 - b)$ con $A = k[a, b]$. Il determinante delle derivate è $4xy$. Se $\operatorname{char} k \neq 2$, allora $f$ è liscia nei punti con $xy \neq 0$ (@lem:smo-minor). Negli altri punti le derivate $2x\,dx$ e $2y\,dy$ non generano, quindi $\Omega \otimes \kappa$ non è $0$. Le fibre hanno dimensione $0$, quindi $f$ non è liscia lì. Se $\operatorname{char} k = 2$, allora $\Omega$ è libero di rango $2$ e $f$ non è liscia in nessun punto.
:::

::: solution exr:flm-degree
1. Sia $\operatorname{Spec} A \subseteq S$ aperto con $A$ noetheriano, e $f^{-1}(\operatorname{Spec} A) = \operatorname{Spec} B$. Allora $B$ è presentato finitamente e piatto come $A$-modulo, quindi è localmente libero (@prop:flt-projective). Ha una base su un intorno aperto di ogni punto. Perciò il suo rango è una funzione localmente costante su $S$. Poiché $S$ è connesso, tale rango è costante. Il rango in $s$ è $\dim_{\kappa(s)}(B \otimes_A \kappa(s))$, e $B \otimes_A \kappa(s)$ è l'anello della fibra $X_s$.
2. Se $X \neq \varnothing$, allora qualche fibra non è vuota, quindi $\deg f \ge 1$. Allora tutte le fibre hanno un anello diverso da $0$, e $f$ è suriettiva. Sia $\deg f = 1$. Per un primo $\mathfrak{p}$ di $A$, l'anello $B \otimes_A \kappa(\mathfrak{p})$ ha dimensione $1$, e $1 \neq 0$ lo genera. Per il lemma di Nakayama, $1$ genera $B_{\mathfrak{p}} \cong A_{\mathfrak{p}}$. Quindi $A_{\mathfrak{p}} \to B_{\mathfrak{p}}$ è un'applicazione suriettiva tra moduli liberi di rango $1$, ed è biiettiva. Perciò $A \to B$ è un isomorfismo.
:::

::: hint exr:flm-sequence
Per la parte 2 sia $u \in M$ con $b_1u \in \mathfrak{m}M$. Scrivi $b_1u = \sum_i a_iu_i$ con $a_i \in \mathfrak{m}$. Questa è una relazione in $M/b_1M$, ed è banale.
:::

::: solution exr:flm-sequence
1. Sia $M_i = M/(b_1, \dots, b_i)M$. Procediamo per induzione su $i$. Supponi che $M_i$ sia piatto su $A$. È finitamente generato su $B$. Per ipotesi $b_{i + 1}$ è iniettivo su $M_i/\mathfrak{m}M_i = (M/\mathfrak{m}M)/(b_1, \dots, b_i)(M/\mathfrak{m}M)$. Per il @lem:flm-slicing è iniettivo su $M_i$, e $M_{i + 1} = M_i/b_{i + 1}M_i$ è piatto su $A$.
2. Sia $N = M_i$ e $b = b_{i + 1}$. Allora $N$ e $N/bN$ sono piatti su $A$, e $b$ è iniettivo su $N$. Sia $u \in N$ con $bu \in \mathfrak{m}N$, quindi $bu = \sum_j a_ju_j$ con $a_j \in \mathfrak{m}$ e $u_j \in N$. In $N/bN$ questo dà $\sum_j a_j\bar{u}_j = 0$. Per il @thm:flt-equational esistono $c_{jl} \in A$ e $v_l \in N$ tali che $\sum_j a_jc_{jl} = 0$ per ogni $l$ e $u_j = \sum_l c_{jl}v_l + bw_j$ per opportuni $w_j \in N$. Quindi $bu = \sum_j a_ju_j = b\sum_j a_jw_j$. Poiché $b$ è iniettivo su $N$, ottieni $u = \sum_j a_jw_j \in \mathfrak{m}N$. Quindi $b$ è iniettivo su $N/\mathfrak{m}N$.
:::

::: hint exr:flm-quotient
Confronta la dimensione della fibra nel punto $x^2 = xy = y^2 = 0$ con il grado dell'estensione dei campi delle frazioni.
:::

::: solution exr:flm-quotient
1. Un monomio di grado $d$ viene moltiplicato per $(-1)^d$. Poiché $1 \neq -1$ in $k$, l'anello $R$ è composto dai polinomi che hanno solo monomi di grado pari. Ciascun monomio di questo tipo è un prodotto dei monomi $x^2$, $xy$, $y^2$. Quindi $R = k[x^2, xy, y^2]$. L'anello $k[x, y]$ è generato su $R$ da $x$ e $y$, che sono interi, quindi è finito su $R$.

Sia $\mathfrak{m} = (x^2, xy, y^2) \subseteq R$. L'anello $k[x, y]/(x^2, xy, y^2)$ ha dimensione $3$ su $k$. Se $k[x, y]$ fosse piatto su $R$, allora $k[x, y]_{\mathfrak{m}}$ sarebbe libero su $R_{\mathfrak{m}}$ di rango $3$ (@thm:flt-local-free). Il rango è il grado di $k(x, y)$ sul campo dei quozienti $E$ di $R$. Abbiamo $y = x \cdot (xy)/x^2 \in E(x)$ e $x^2 \in E$. Quindi questo grado è al più $2$. Questo è una contraddizione.
2. Su $D(x^2) \subseteq \operatorname{Spec} R$ l'anello $k[x, y]$ diventa $k[x, y, 1/x^2]$. Ogni elemento è una somma di una parte pari e una dispari, e una parte dispari $G$ è $x \cdot (xG)/x^2$. Quindi questo anello è libero su $R[1/x^2]$ con base $1, x$. Allo stesso modo è libero su $D(y^2)$. Poiché $(xy)^2 = x^2y^2$, un primo che contiene $x^2$ e $y^2$ contiene $\mathfrak{m}$. Quindi il morfismo è piatto fuori dal punto $\mathfrak{m}$.
:::

::: hint exr:flm-isomorphism
Per la parte 1 sia $\mathfrak{p} \supseteq I$ e sia $\mathfrak{p}_0 \subseteq \mathfrak{p}$ minimale su $I$. Dimostra che $\mathfrak{p}_0 \in Z$ e solleva $\mathfrak{p}_0 \subseteq \mathfrak{p}$. Per la parte 2 mostra prima che $f$ è un omeomorfismo.
:::

::: solution exr:flm-isomorphism
1. Mostriamo che $Z = V(I)$, dove $I$ è il nucleo di $A \to B/J$. Sia $\mathfrak{p} \in Z$. L'applicazione $q$ è suriettiva, quindi $\mathfrak{p}$ è l'immagine di un primo di $V(J)$ e contiene $I$. Viceversa sia $\mathfrak{p} \supseteq I$. Scegli un primo $\mathfrak{p}_0 \subseteq \mathfrak{p}$ minimale su $I$. L'applicazione $A/I \to B/J$ è iniettiva, quindi $(B/J)_{\mathfrak{p}_0} \neq 0$. Un primo di quest'anello dà un primo di $V(J)$ sopra un primo compreso tra $I$ e $\mathfrak{p}_0$, e questo è $\mathfrak{p}_0$. Quindi $\mathfrak{p}_0 \in Z$. Sia $\mathfrak{q}$ un primo sopra $\mathfrak{p}$. Per la proprietà di going down esiste un primo $\mathfrak{q}_0 \subseteq \mathfrak{q}$ sopra $\mathfrak{p}_0$. Allora $\mathfrak{q}_0 \in q^{-1}(Z) = V(J)$, quindi $\mathfrak{q} \in V(J)$, e $\mathfrak{p} \in Z$.
2. La proiezione $q : Y_K \to Y$ è fedelmente piatta, essendo il cambio di base di $\operatorname{Spec} K \to \operatorname{Spec} k$. Lo stesso vale per $X_K \to X$, e $X_K = X \times_Y Y_K$.

*Biettiva.* Poiché $f_K$ e $q$ sono suriettive, $f$ è suriettiva. Sia $y \in Y$ e sia $E$ il campo résidu di un punto di $Y_K$ sopra $y$. Il cambio di base di $f$ a $\operatorname{Spec} E$ è un isomorfismo, poiché è un cambio di base di $f_K$. Quindi $X_y \times_{\operatorname{Spec} \kappa(y)} \operatorname{Spec} E$ è formato da un solo punto. Viene mandato su $X_y$ (@exr:fpr-surjective). Quindi $X_y$ è formato da un solo punto.

*Omeomorfismo.* Sia $F \subseteq X$ chiuso. L'insieme $q^{-1}(f(F))$ è l'immagine con $f_K$ della controimmagine di $F$ in $X_K$, perché $X_K = X \times_Y Y_K$. Quindi è chiuso. Per la parte 1 sugli aperti affini di $Y$, l'insieme $f(F)$ è chiuso. Quindi $f$ è una biiezione continua e chiusa.

*Isomorfismo.* Sia $x \in X$, sia $V = \operatorname{Spec} A$ un intorno aperto affine di $f(x)$, e sia $U \subseteq f^{-1}(V)$ un intorno aperto affine di $x$. L'insieme $f(U)$ è aperto, quindi contiene qualche $D(g) \ni f(x)$ con $g \in A$. Allora $f^{-1}(D(g))$ è l'aperto principale di $U$ che appartiene all'immagine di $g$, quindi è affine. Quindi $f$ è dato intorno a $f(x)$ da un omomorfismo $A_g \to R$. Diventa un isomorfismo dopo $\otimes_k K$, vale a dire dopo il cambio di base fedelmente piatto $A_g \to A_g \otimes_k K$. Per la @prop:flt-faithful-module è un isomorfismo.
:::

::: hint exr:flm-finite
Ogni elemento di $B \otimes_A A'$ è una somma finita $\sum_i b_i \otimes a_i'$.
:::

::: solution exr:flm-finite
1. Sia $B \otimes_A A'$ generato su $A'$ da un numero finito di elementi. Ciascuno di essi è una somma finita $\sum_i b_i \otimes a_i'$ con $b_i \in B$. Sia $N \subseteq B$ il $A$-sottomodulo generato da tutti questi $b_i$. Allora $N \otimes_A A' \to B \otimes_A A'$ è suriettivo. Quindi $(B/N) \otimes_A A' = 0$, e $B/N = 0$, perché $A'$ è fedelmente piatto. Quindi $B = N$ è finito su $A$.
2. Sia $A = \mathbb{Z}[\sqrt{-5}]$, $w = 1 + \sqrt{-5}$ e $M = (2, w)$. Questo ideale non è principale (@sec:lbd-opening). Poiché $w\bar{w} = 6$, si ha $M_3 = wA_3$, dato che $2 = w\bar{w}/3$. Inoltre $M_2 = A_2$. Sia $A' = A_2 \times A_3$. I numeri $2$ e $3$ generano l'ideale unità, quindi $A \to A'$ è fedelmente piatto. Il modulo $M \otimes_A A' = M_2 \times M_3$ è libero di rango $1$ su $A'$.
:::

::: hint exr:flm-real-forms
Componi la coniugazione di $Y_{\mathbb{C}}$ con $v \mapsto \bar{v}$ e usa il @cor:lbd-automorphisms. Per la parte 3 scegli una base di $\mathbb{C}^2$ della forma $e_1$, $M\bar{e}_1$.
:::

::: solution exr:flm-real-forms
1. Sia $c_Y$ la coniugazione di $Y_{\mathbb{C}}$, come automorfismo dello schema $\mathbb{P}^1_{\mathbb{C}}$, e sia $c_0$ l'applicazione $v \mapsto \bar{v}$. Allora $c_Y \circ c_0$ è un automorfismo su $\mathbb{C}$. Per il @cor:lbd-automorphisms è $v \mapsto Mv$ con $M \in \operatorname{GL}_2(\mathbb{C})$. Quindi $c_Y$ è $v \mapsto M\bar{v}$. Da $c_Y^2 = \operatorname{id}$ ottieni $M\overline{M} = \lambda \cdot 1$ con $\lambda \in \mathbb{C}^\times$. Allora $\overline{M} = \lambda M^{-1}$, quindi anche $\overline{M}M = \lambda \cdot 1$. Il complesso coniugato di quest'equazione è $M\overline{M} = \bar{\lambda} \cdot 1$. Quindi $\lambda = \bar{\lambda}$. Per $c \in \mathbb{C}^\times$ la matrice $cM$ dà la stessa applicazione su $\mathbb{P}^1_{\mathbb{C}}$ e trasforma $\lambda$ in $\lvert c \rvert^2\lambda$. Quindi possiamo assumere $\lambda = \pm 1$.
2. Sia $\lambda = 1$. Allora $\sigma(v) = M\bar{v}$ è un'azione semilineare su $\mathbb{C}^2$. Per il @thm:flm-galois esiste una base di $\mathbb{C}^2$ di vettori fissi. Sia $g$ la matrice con queste colonne, quindi $M\bar{g} = g$. Allora $c_Y(gv) = M\bar{g}\bar{v} = g\bar{v}$. Quindi l'automorfismo $g$ di $\mathbb{P}^1_{\mathbb{C}}$ trasforma $c_0$ in $c_Y$. Per la @prop:flm-galois-morphisms deriva da un isomorfismo $\mathbb{P}^1_{\mathbb{R}} \to Y$.
3. Sia $\lambda = -1$ e $J(v) = M\bar{v}$. Quindi $J$ è semilineare e $J^2 = -\operatorname{id}$. Prendi $e_1 \neq 0$ e $e_2 = J(e_1)$. Se $e_2 = ce_1$, allora $-e_1 = J(e_2) = \bar{c}e_2 = \lvert c \rvert^2e_1$, il che è impossibile. Quindi $e_1, e_2$ è una base. Sia $g$ la matrice con colonne $e_1, e_2$. Allora
   $$ J(ze_1 + we_2) = \bar{z}e_2 - \bar{w}e_1 , $$
   quindi $J(gv) = g\,j(v)$ con l'applicazione $j(z, w) = (-\bar{w}, \bar{z})$ dell'@ex:flm-real-structure. Per l'@ex:flm-conic $j$ è la coniugazione della conica $Q$. Come nella parte 2 ottieni $Q \cong Y$.

Così ogni forma è isomorfa a $\mathbb{P}^1_{\mathbb{R}}$ oppure a $Q$. Queste due non sono isomorfe, perché $Q$ non ha punti reali.
:::

::: hint exr:flm-miracle
Per la parte 2 sia $x_1$ il primo elemento di un sistema regolare di parametri, $A_1 = A/x_1A$ e $B_1 = B/x_1B$. Confronta $\mathfrak{m} \otimes_A B$ con $\mathfrak{m}/x_1A \otimes_{A_1} B_1$.
:::

::: solution exr:flm-miracle
1. Sia $e = \dim B/\mathfrak{m}B$ e siano $y_1, \dots, y_e \in \mathfrak{n}$ che si mandano in un sistema di parametri di $B/\mathfrak{m}B$. Allora $B/(x_1, \dots, x_d, y_1, \dots, y_e)$ ha lunghezza finita. Il numero di questi elementi è $d + e = \dim A + \dim B/\mathfrak{m}B = \dim B$. Quindi formano un sistema di parametri di $B$.
2. Procediamo per induzione su $d$. Per $d = 0$ l'anello $A$ è un campo. Sia $d \ge 1$, $A_1 = A/x_1A$ e $B_1 = B/x_1B$. L'anello $A_1$ è regolare di dimensione $d - 1$ (@prop:rlr-quotient). Per la parte 1 e per il fatto che possiamo usare, $x_1, \dots, x_d, y_1, \dots, y_e$ è una successione regolare su $B$. Quindi $x_1$ non è un divisore di zero su $B$. L'anello $B_1$ ha dimensione $d + e - 1$. Gli elementi $x_2, \dots, x_d, y_1, \dots, y_e$ sono un sistema di parametri e una successione regolare su di esso. Quindi $B_1$ è Cohen-Macaulay. Inoltre $B_1/\mathfrak{m}B_1 = B/\mathfrak{m}B$. Per induzione $B_1$ è piatto su $A_1$.

Per l'@exr:flt-local-criterion basta che $\mathfrak{m} \otimes_A B \to B$ sia iniettiva. Sia $z$ un elemento del nucleo. L'immagine di $z$ in $(\mathfrak{m}/x_1A) \otimes_A B = (\mathfrak{m}/x_1A) \otimes_{A_1} B_1$ viene mandata a $0$ in $B_1$. Quest'applicazione è iniettiva, perché $B_1$ è piatto su $A_1$. Quindi l'immagine di $z$ è $0$ e $z$ proviene da $x_1A \otimes_A B$. Quindi $z = x_1 \otimes b$ con $b \in B$. L'immagine di $z$ in $B$ è $x_1b = 0$, quindi $b = 0$ e $z = 0$.
3. Sia $x \in X$ e $s = f(x)$. Gli anelli $\mathcal{O}_{S,s}$ e $\mathcal{O}_{X,x}$ sono regolari (@thm:smo-regular). Un anello locale regolare è Cohen-Macaulay: per un sistema regolare di parametri tutti i quozienti nella @prop:rlr-quotient sono domini (@thm:rlr-domain), quindi si tratta di una successione regolare. Per la @prop:kpit-fibre-dimension si ha $\dim\mathcal{O}_{X,x} \le \dim\mathcal{O}_{S,s} + \dim\mathcal{O}_{X_s,x}$. Per la disuguaglianza opposta si usano le tre formule nella dimostrazione del @cor:flm-equal-dimension. danno
   $$ \dim\mathcal{O}_{X_s,x} = \dim_x X_s - \operatorname{trdeg}_{\kappa(s)}\kappa(x) \le \dim X - \dim S - \operatorname{trdeg}_{\kappa(s)}\kappa(x) = \dim\mathcal{O}_{X,x} - \dim\mathcal{O}_{S,s} . $$
   Quindi vale l'uguaglianza, e la parte 2 mostra che $\mathcal{O}_{X,x}$ è piatto su $\mathcal{O}_{S,s}$.
:::

::: solution exr:flm-random
1. Un calcolo con coefficienti in $\{-2, \dots, 2\}$ ha dato per due forme lineari sempre un limite formato da due forme lineari, con funzione di Hilbert $m + 1$. Per una forma lineare e una quadratica è sempre risultato $2m + 1$. Ecco il motivo. Per $t \neq 0$ due forme lineari indipendenti definiscono una retta, con funzione di Hilbert $m + 1$, e vale l'@eq:flm-limit-hilbert. In grado $1$ l'ideale $J_0$ contiene due forme lineari indipendenti, e queste due forme danno già la funzione $m + 1$. Quindi il limite è una retta. Allo stesso modo il limite delle coniche è una conica, data da una forma lineare e una quadratica.
2. Prendi $x - ty$ e $x - tz$. Per $t = 0$ entrambe le equazioni diventano $x = 0$, un piano. Ma $t(z - y)$ è la loro differenza, quindi $z - y$ appartiene alla saturazione. Il programma dà $J_0 = (x,\ y - z)$, una retta. Per la conica $x - ty = 0$, $x^2 - twz = 0$ dà $J_0 = (x,\ wz)$, due rette.
:::

::: solution exr:flm-lean
Mathlib contiene il teorema `Module.Flat.baseChange`. Lo usiamo per $A \to B$ e poi per $B \to C$.

```lean
import Mathlib.RingTheory.Flat.Stability

open TensorProduct

example (A B C M : Type*) [CommRing A] [CommRing B] [CommRing C] [Algebra A B] [Algebra B C]
    [AddCommGroup M] [Module A M] [Module.Flat A M] : Module.Flat C (C ⊗[B] (B ⊗[A] M)) := by
  have h : Module.Flat B (B ⊗[A] M) := Module.Flat.baseChange A B M
  exact Module.Flat.baseChange B C (B ⊗[A] M)
```
```

Su carta: per un $B$-modulo $N$ si ha $N \otimes_B (B \otimes_A M) = N \otimes_A M$. Un'applicazione iniettiva di $B$-moduli è un'applicazione iniettiva di $A$-moduli, quindi resta iniettiva. Questo è la @prop:flt-base-change.
:::
