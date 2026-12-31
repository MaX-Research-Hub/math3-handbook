---
title: Tipi e dualità
source: content/G8-riemannian-geometry/11-symmetric-spaces/06-rsym-duality.md
source_hash: "2779fbd0"
translator: agent
reviewed_by: ""
---

Gli spazi $S^2$ e $\mathbb{H}^2$ hanno la stessa algebra con un segno cambiato. Questo è uno schema generale.

Per un'algebra di Lie $\mathfrak{g}$ sia $B(X, Y) = \operatorname{tr}(\operatorname{ad} X \operatorname{ad} Y)$ la sua forma di Killing. È simmetrica. Ogni automorfismo $\alpha$ di $\mathfrak{g}$ la lascia invariata, poiché $\operatorname{ad}(\alpha X) = \alpha \operatorname{ad} X \, \alpha^{-1}$. Inoltre
$$ B([X, Y], Z) = B(X, [Y, Z]) . $$ {#eq:rsym-invariant}

Chiama la coppia $(G, K)$ *effettiva* se $U \in \mathfrak{k}$ e $[U, \mathfrak{p}] = 0$ implicano $U = 0$. La coppia della @prop:rsym-converse è effettiva: se $[U, \mathfrak{p}] = 0$, allora $\exp(tU)$ fissa $o$ con derivata $\mathrm{Ad}(\exp tU) = 1$ su $\mathfrak{p}$, quindi è l'identità di $M$, e $U = 0$.

::: lemma lem:rsym-killing (La forma di Killing di una coppia)
Sia $(G, K)$ una coppia simmetrica effettiva. Allora $B(\mathfrak{k}, \mathfrak{p}) = 0$, e $B(U, U) < 0$ per $U \in \mathfrak{k}$, $U \ne 0$. Per ogni metrica su $M = G/K$ che $G$ lascia invariata,
$$ \operatorname{Ric}(X, Y) = -\tfrac{1}{2} B(X, Y) \qquad (X, Y \in \mathfrak{p}) . $$ {#eq:rsym-ricci}
:::

::: proof
L'applicazione $\theta$ lascia invariata $B$, quindi $B(U, X) = B(U, -X) = 0$ per $U \in \mathfrak{k}$ e $X \in \mathfrak{p}$. La media sul gruppo compatto $K$ dà un prodotto scalare su $\mathfrak{g}$ che $\mathrm{Ad}(K)$ lascia invariante. Per $U \in \mathfrak{k}$ l'applicazione $\operatorname{ad} U$ è antisimmetrica rispetto a questo prodotto. Quindi $B(U, U) = \operatorname{tr}(\operatorname{ad} U)^2 = -|\operatorname{ad} U|^2 \le 0$. Se questo è $0$, allora $\operatorname{ad} U = 0$ e $U = 0$.

Per l'@eq:rsym-curvature si ha $R(X, Y)Y = -[[X, Y], Y] = -(\operatorname{ad} Y)^2 X$. Quindi $\operatorname{Ric}(Y, Y) = -\operatorname{tr} \big( (\operatorname{ad} Y)^2|_{\mathfrak{p}} \big)$. L'applicazione $\operatorname{ad} Y$ scambia $\mathfrak{k}$ e $\mathfrak{p}$. Poiché $\operatorname{tr}(ST) = \operatorname{tr}(TS)$, il quadrato ha la stessa traccia su $\mathfrak{k}$ e su $\mathfrak{p}$. Quindi $B(Y, Y) = -2\operatorname{Ric}(Y, Y)$. Tutte e due le forme sono simmetriche.
:::

::: definition def:rsym-types (Tipi)
Uno spazio simmetrico è di *tipo compatto* se $\operatorname{Ric}$ è definito positivo, di *tipo non compatto* se $\operatorname{Ric}$ è definito negativo, e di *tipo piatto* se $R = 0$.
:::

::: theorem thm:rsym-types (Il segno della curvatura)
Sia $(G, K)$ una coppia simmetrica effettiva e sia $M = G/K$ con una metrica che $G$ lascia invariata.

1. Se $M$ è di tipo compatto, allora tutte le curvature sezionali sono $\ge 0$, $M$ è compatto e $\pi_1(M)$ è finito.
2. Se $M$ è di tipo non compatto, allora tutte le curvature sezionali sono $\le 0$ e $\exp_o \colon T_oM \to M$ è un diffeomorfismo. Quindi $M$ è una varietà di Hadamard.

In tutti e due i casi il piano generato da $X, Y \in \mathfrak{p}$ ha curvatura $0$ esattamente quando $[X, Y] = 0$.
:::

*Idea:* scomponi $\mathfrak{p}$ in parti sulle quali la metrica è un multiplo di $B$, e mostra che queste parti commutano.

::: proof
*Il segno della curvatura.* Sia $B(X, Y) = \langle AX, Y \rangle$ su $\mathfrak{p}$ con un'applicazione simmetrica $A$. Per l'@eq:rsym-ricci gli autovalori $\lambda_1, \lambda_2, \dots$ di $A$ sono tutti negativi nel tipo compatto e tutti positivi nel tipo non compatto. Sia $\mathfrak{p}_i$ l'autospazio corrispondente. Per $U \in \mathfrak{k}$ l'applicazione $\operatorname{ad} U$ su $\mathfrak{p}$ è antisimmetrica rispetto alla metrica e rispetto a $B$. Quindi commuta con $A$ e lascia invariante ogni $\mathfrak{p}_i$. Sia $X \in \mathfrak{p}_i$ e $Y \in \mathfrak{p}_j$ con $i \ne j$, e sia $U = [X, Y]$. Allora $B(U, U) = B(X, [Y, U]) = 0$, poiché $[Y, U] \in \mathfrak{p}_j$ è ortogonale a $\mathfrak{p}_i$ rispetto a $B$. Quindi $U = 0$ per il @lem:rsym-killing.

Ora sia $X = \sum X_i$ e $Y = \sum Y_i$ con $X_i, Y_i \in \mathfrak{p}_i$, e $U_i = [X_i, Y_i]$. Allora $[X, Y] = \sum U_i$, e $[U_i, Y_j] = 0$ per $i \ne j$ per l'identità di Jacobi. Quindi
$$ \langle R(X, Y)Y, X \rangle = -\sum_i \langle [U_i, Y_i], X_i \rangle = -\sum_i \frac{B([U_i, Y_i], X_i)}{\lambda_i} = \sum_i \frac{B(U_i, U_i)}{\lambda_i} . $$ {#eq:rsym-norm}
Poiché $B(U_i, U_i) \le 0$, questa espressione è $\ge 0$ nel tipo compatto e $\le 0$ nel tipo non compatto. È $0$ solo se tutti gli $U_i$ sono $0$, e allora $[X, Y] = 0$. Viceversa, $[X, Y] = 0$ dà curvatura $0$ per l'@eq:rsym-curvature.

*Parte 1.* Lo spazio è omogeneo, quindi $\operatorname{Ric} \ge c > 0$ con una costante $c$. Per il @thm:svar-bonnet-myers $M$ è compatto, e per il @cor:svar-finite-group $\pi_1(M)$ è finito.

*Parte 2.* Per il @thm:chad-cartan-hadamard $\exp_o$ è un rivestimento. Basta quindi mostrare che $\exp_o(X) = o$ implica $X = 0$. Si ha $\exp_o(X) = \exp(X)o$, quindi $k = \exp X \in K$ e $\sigma(k) = k$. Questo significa $\exp(-X) = \exp(X)$, quindi $\exp(2X) = e$ e $e^{2\operatorname{ad} X} = 1$. La forma $-B(U, \theta V)$ è un prodotto scalare su $\mathfrak{g}$, poiché $B$ è negativa su $\mathfrak{k}$ e positiva su $\mathfrak{p}$. Rispetto a questo prodotto $\operatorname{ad} X$ è simmetrica, perché l'@eq:rsym-invariant dà $-B([X, U], \theta V) = B(U, [X, \theta V]) = -B(U, \theta[X, V])$. Un'applicazione simmetrica con $e^{2\operatorname{ad} X} = 1$ è $0$. Quindi $B(X, X) = 0$ e $X = 0$.
:::

Se la metrica è $\langle \, , \rangle = \mp B$ su $\mathfrak{p}$, l'@eq:rsym-norm dice che $K(X, Y) = \pm |[X, Y]|^2$ per $X, Y$ ortonormali, con la norma di $-B$ su $\mathfrak{k}$.

## La coppia duale

Dentro l'algebra di Lie complessa $\mathfrak{g} \otimes \mathbb{C}$ considera il sottospazio reale $\mathfrak{g}^* = \mathfrak{k} \oplus i\mathfrak{p}$. Per l'@eq:rsym-brackets è chiuso rispetto alla parentesi di Lie. In particolare $[iX, iY] = -[X, Y] \in \mathfrak{k}$ per $X, Y \in \mathfrak{p}$.

::: definition def:rsym-dual (Coppie duali)
Le coppie simmetriche $(G, K)$ e $(G^*, K^*)$ sono *duali* se esiste un isomorfismo da $\mathfrak{g}^*$ sull'algebra di Lie di $G^*$ che manda $\mathfrak{k}$ su $\mathfrak{k}^*$ e $i\mathfrak{p}$ su $\mathfrak{p}^*$. Questa relazione è la **dualità degli spazi simmetrici**.
:::

::: proposition prop:rsym-dual (Curvatura del duale)
Siano $(G, K)$ e $(G^*, K^*)$ duali con $K^*$ connesso. Porta il prodotto scalare di $\mathfrak{p}$ su $\mathfrak{p}^* = i\mathfrak{p}$ con $X \mapsto iX$. Questo definisce una metrica su $G^*/K^*$ che $G^*$ lascia invariata, e
$$ R^*(iX, iY)iZ = -i \, R(X, Y)Z , \qquad \langle R^*(iX, iY)iY, iX \rangle = -\langle R(X, Y)Y, X \rangle . $$
Quindi la dualità scambia il tipo compatto con quello non compatto.
:::

::: proof
Per $U \in \mathfrak{k}$ l'applicazione $\operatorname{ad} U$ è antisimmetrica su $\mathfrak{p}$, quindi lo è su $i\mathfrak{p}$. Quindi $\mathrm{Ad}(\exp U)$ lascia invariante il prodotto scalare, e questi elementi generano il gruppo connesso $K^*$ (@lem:lgp-generated). Per l'@eq:rsym-curvature $R^*(iX, iY)iZ = -[[iX, iY], iZ] = i[[X, Y], Z] = -iR(X, Y)Z$.
:::

::: example ex:rsym-sphere-dual (Sfera e spazio iperbolico)
Per $S^n = \mathrm{SO}(n + 1)/\mathrm{SO}(n)$ gli elementi di $\mathfrak{p}$ sono $X = \begin{pmatrix} 0 & -v^{\mathsf{T}} \\ v & 0 \end{pmatrix}$ con $v \in \mathbb{R}^n$. La coniugazione per $\operatorname{diag}(i, 1, \dots, 1)$ manda $iX$ in $\begin{pmatrix} 0 & v^{\mathsf{T}} \\ v & 0 \end{pmatrix}$ e lascia invariante $\mathfrak{k}$. Stanno nell'algebra di Lie $\mathfrak{so}(1, n)$ del gruppo che lascia invariata $-x_0^2 + x_1^2 + \dots + x_n^2$. Quindi il duale di $S^n$ è $\mathbb{H}^n$. Le curve $\exp(tX)o$ sono $(\cos t, v\sin t)$ e $(\cosh t, v\sinh t)$ per $|v| = 1$, come nella @fig:rsym-duality.
:::

::: figure fig:rsym-duality {fig=g8-rsym-duality width=1.0}
Spazi duali come orbite del punto $o$: (a) la sfera con l'azione di $\mathrm{SO}(3)$, (b) l'iperboloide con l'azione della componente di $\mathrm{SO}(1, 2)$. Le curve blu sono geodetiche $\exp(tX)o$, con un punto dopo ogni $0.5$ unità di lunghezza. Le circonferenze sono orbite del gruppo comune $K = \mathrm{SO}(2)$, con i raggi $\sin r$ e $\sinh r$.
:::

::: pitfall pit:rsym-dual-spaces (Le coppie duali non sono spazi duali)
Le coppie di $S^n$ e di $\mathbb{R}P^n$ hanno le stesse algebre di Lie, quindi $\mathbb{H}^n$ è duale di tutte e due. L'algebra di Lie determina uno spazio solo a meno di rivestimenti. Negli esempi di questo capitolo un gruppo con algebra di Lie $\mathfrak{g}^*$ è un gruppo di matrici. In generale esiste per un teorema di Lie, che questo libro non usa.
:::

## Scomposizione

::: proposition prop:rsym-splitting (Tre fattori)
Ogni spazio simmetrico semplicemente connesso $M$ è isometrico a un prodotto $M_0 \times M_+ \times M_-$. Qui $M_0$ è un $\mathbb{R}^k$ con $k \ge 0$. Il fattore $M_+$ è uno spazio simmetrico semplicemente connesso di tipo compatto o un punto, e $M_-$ è uno di tipo non compatto o un punto.
:::

::: proof
Sia $\dim M \ge 1$, e scrivi $M = G/K$ con la coppia effettiva della @prop:rsym-converse. Sia $T_oM = V_0 \oplus V_+ \oplus V_-$ la somma degli autospazi di $\operatorname{Ric}$ con autovalori nulli, positivi e negativi. Come nella dimostrazione del @thm:rsym-types, questi tre spazi commutano tra loro, e $\operatorname{ad} \mathfrak{k}$ lascia invariante ognuno di essi. Per $X, Y \in V_0$ e $U = [X, Y]$ ottieni $B(U, U) = B(X, [Y, U]) = 0$ da $\operatorname{Ric}(X, \cdot) = 0$, quindi $U = 0$. Quindi per vettori con componenti $X_a, Y_a, Z_a \in V_a$
$$ R(X, Y)Z = R(X_+, Y_+)Z_+ + R(X_-, Y_-)Z_- , $$ {#eq:rsym-split}
con valori in $V_+$ e $V_-$.

*I fattori.* Sia $a \in \{0, +, -\}$ e sia $\iota_a$ l'applicazione che vale $1$ su $V_a$ e $-1$ sugli altri due. Per l'@eq:rsym-split lascia invariata la curvatura. Per il @thm:rsym-global esiste un'isometria $\Phi_a$ di $M$ con $\Phi_a(o) = o$ e derivata $\iota_a$. Sia $N_a$ la componente di $o$ nell'insieme dei suoi punti fissi. Per la @prop:rgeo-fixed-set $N_a$ è una sottovarietà totalmente geodetica chiusa con $T_oN_a = V_a$. Quindi $N_a$ è completa e il suo tensore di curvatura è la restrizione di $R$. Questo tensore è parallelo, quindi $N_a$ è localmente simmetrica.

*Il prodotto.* Sia $M_a$ il rivestimento universale di $N_a$ con la metrica che ne fa un'isometria locale. Il prodotto $M_0 \times M_+ \times M_-$ è completo, semplicemente connesso e localmente simmetrico. Nel punto sopra $o$ la sua curvatura è data dall'@eq:rsym-split. Quindi per il @thm:rsym-global è isometrico a $M$. Lo stesso teorema mostra che ogni $M_a$ è uno spazio simmetrico e che $M_0$, piatto, è $\mathbb{R}^k$. La curvatura di Ricci di $M_\pm$ è definita in un punto, quindi ovunque.
:::

Il teorema di de Rham scompone ogni varietà completa semplicemente connessa in fattori che non sono prodotti [@kobayashinomizu1963]. Questo libro non lo dimostra né lo usa.

::: check chk:rsym-duality
1. Di che tipo è $S^2 \times \mathbb{H}^2$? Quali sono i suoi fattori nella @prop:rsym-splitting?
2. Qual è il duale di uno spazio piatto?
3. Perché la coppia $(\mathrm{U}(n + 1), \mathrm{U}(1) \times \mathrm{U}(n))$ di $\mathbb{C}P^n$ non è effettiva?
:::
