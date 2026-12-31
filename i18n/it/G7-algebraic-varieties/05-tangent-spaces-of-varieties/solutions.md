---
title: Soluzioni
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/solutions.md
source_hash: "460c2e13"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tspc-opening
1. Per $v = (a, b)$ si ha $(1 + tb)^2 - (1 + ta)^3 = t(2b - 3a) + t^2(\dots)$. Quindi la retta è tangente esattamente quando $2b = 3a$. In caratteristica $2$ questo dà $a = 0$, e in caratteristica $3$ dà $b = 0$.
2. Si ottiene $-2ta + t^2(a^2 + b^2)$. Se $\operatorname{char} k \ne 2$, lo zero è almeno doppio esattamente per $a = 0$, cioè la retta $x = 0$. In caratteristica $2$ il polinomio è $(x + y)^2$ e ogni retta ha almeno uno zero doppio.
3. $F$ si annulla su tutta la retta, quindi lo zero in $t = 0$ ha ordine maggiore di ogni numero. In $(0, 0, 1)$ ottieni $ta(1 + tc) - t^2b^2$, quindi le direzioni tangenti sono quelle con $a = 0$. La direzione $(0, 0, 1)$ è una di queste.
:::

::: answer chk:tspc-tangent
1. L'ideale è $(xy)$, con le derivate $(y, x)$. In $(0, 0)$ si annullano, quindi $T_pX = k^2$. In $(1, 0)$ sono $(0, 1)$, quindi $T_pX = k \times \{ 0 \}$.
2. A $e_i$ corrisponde $f \mapsto \partial f/\partial x_i(p)$. Le classi di $x_1 - p_1, \dots, x_n - p_n$ sono la base duale, quindi la classe di $x_i - p_i$ è duale a $e_i$.
3. Supponi che $f$ si annulli sui tre assi. Allora $f(t, 0, 0) = 0$, quindi $f$ non ha termini $cx$ e allo stesso modo nessun termine $cy$ e $cz$. Quindi lo spazio tangente nell'origine è $k^3$. Per un sottoinsieme chiuso di $\mathbb{A}^2$ tutti gli spazi tangenti hanno dimensione al più $2$. Un isomorfismo conserva queste dimensioni.
:::

::: answer chk:tspc-differential
1. La matrice ha righe $(1, 0)$ e $(y, x)$. Per $x \ne 0$ è invertibile, il nucleo è $0$ e la fibra è un punto. Per $x = 0$ il nucleo è $\{ 0 \} \times k$. La fibra è la retta $x = 0$ e ha lo stesso spazio tangente.
2. No. Un $\varphi$ così è un isomorfismo $X \to Z$ seguito dall'inclusione di un sottoinsieme chiuso $Z$. Il differenziale della prima applicazione è un isomorfismo, mentre quello della seconda è un'inclusione. Quindi $d_p\varphi$ sarebbe iniettivo.
3. Vale $(E + tA)^2 = E + 2tA + t^2A^2$. Quindi il differenziale è $A \mapsto 2A$ sulle matrici di traccia $0$. In caratteristica $2$ è $0$.
:::

::: answer chk:tspc-smooth
1. Le derivate di $y^2 - x^3 - x$ sono $-3x^2 - 1$ e $2y$. Se $\operatorname{char} k \ne 2$, un punto singolare ha $y = 0$, quindi $x = 0$ oppure $x^2 = -1$. La prima derivata è allora $-1$ oppure $2$, e non è $0$. Quindi la curva è liscia. In caratteristica $2$ ottieni $x^2 = 1$, quindi $x = 1$ e $y^2 = 0$. L'unico punto singolare è $(1, 0)$.
2. I piani sono lisci e si incontrano solo nell'origine, quindi $\operatorname{Sing} X = \{ 0 \}$ per l'@eq:tspc-sing-union. Un polinomio che si annulla su $X$ si annulla sui quattro assi, quindi non ha termini lineari. Quindi $\dim T_0X = 4$, benché $\dim_0 X = 2$.
3. Gli spazi tangenti e le dimensioni si sommano tutti e due: $\dim T_{(p,q)}(X \times Y) = \dim T_pX + \dim T_qY$, e $\dim_{(p,q)}(X \times Y) = \dim_p X + \dim_q Y$ per la @prop:vdim-product sulle componenti. Nessuna delle differenze $\dim T_pX - \dim_p X$ e $\dim T_qY - \dim_q Y$ è negativa. Quindi la loro somma è $0$ esattamente quando tutte e due sono $0$.
:::

::: answer chk:tspc-parameters
1. La retta tangente è $p_1v_1 + p_2v_2 = 0$. La forma lineare $v_1$ non è $0$ su di essa esattamente quando $p_2 \ne 0$. Quindi $x - p_1$ è un uniformizzante in ogni punto tranne $(1, 0)$ e $(-1, 0)$.
2. Si parte da $y = u + \dots$ e si sostituisce questa espressione in $y = u + y^3$. Si ottiene $y = u + u^3 + \dots$, e poi $y^3 = u^3 + 3u^5 + \dots$. Quindi $T(y) = u + u^3 + 3u^5 + \dots$.
3. La dimensione è $2 + 2 - 3 = 1$ e lo spazio tangente è la retta in cui si incontrano i due piani tangenti.
:::

::: answer chk:tspc-bertini
1. Le derivate in $[1 : 1 : 1]$ sono $(1, -2, 1)$, quindi $\mathbb{T}_pX$ è la retta $x - 2y + z = 0$. I punti di $X$ sono $[s^2 : st : t^2]$. La retta $ax + by + cz = 0$ incontra $X$ negli zeri di $as^2 + bst + ct^2$. C'è un solo zero esattamente quando $b^2 = 4ac$. Queste rette sono le rette tangenti.
2. Le derivate sono $dx^{d - 1}, dy^{d - 1}, dz^{d - 1}$. Se $d \ne 0$ in $k$, non hanno uno zero comune e la forma è liscia. Se la caratteristica $p$ divide $d$, allora la forma è una potenza $p$-esima ed è singolare.
3. Sia $o$ il vertice. Per $p \ne o$ il piano tangente $\mathbb{T}_pX$ contiene $o$. Quindi un piano $H$ con $o \notin H$ non contiene alcun $\mathbb{T}_pX$ con $p \in H$, e $X \cap H$ è liscia per la @prop:tspc-transversal. Nella dimostrazione il rango di $J(a)$ deve essere $n - r$ in ogni punto. In $o$ è $0$. Quindi i minori si annullano nelle coppie $(o, H)$ con *tutti* i piani $H$, e definiscono un insieme chiuso di dimensione $3$. L'insieme $Z$ stesso non contiene alcuna coppia $(o, H)$, poiché $\mathbb{T}_oX = \mathbb{P}^3$ non sta in alcun piano. La sua dimensione è $2$, ma non è chiuso. La dimostrazione richiede un insieme chiuso di dimensione al più $n - 1 = 2$.
:::

::: answer chk:tspc-dual
1. A meno di un fattore la forma ha matrice $A$ con $a_{13} = a_{31} = 1$, $a_{22} = -2$ e zeri altrove. In $A^{-1}$ l'elemento $-2$ diventa $-1/2$. Quindi $C^*$ è $2uw - v^2/2 = 0$, cioè $v^2 = 4uw$. La retta tangente in $[1 : 1 : 1]$ è $[1 : -2 : 1]$, e $4 = 4$.
2. Per $X = \{ p \}$ si ha $\mathbb{T}_pX = \{ p \}$, e $X^*$ è l'insieme di tutti gli iperpiani per $p$, un iperpiano in $\check{\mathbb{P}}^n$. Per una retta $X$ in $\mathbb{P}^2$ ogni spazio tangente è $X$, quindi $X^*$ è un punto.
3. Il differenziale è $(y, x)$, e $W$ è l'origine, in ogni caratteristica. Le fibre sopra $q \ne 0$ sono lisce. La fibra sopra $0$ è l'unione degli assi, ed è singolare. Quindi il più grande $V$ è $\mathbb{A}^1 \setminus \{ 0 \}$.
:::

::: answer chk:tspc-link-g4
1. Le funzioni $x_i - p_i$ per $i \le n$. Se si annullano su un vettore di $T_pX$, allora anche le altre coordinate del vettore si annullano, poiché $B$ è invertibile. Quindi le loro parti lineari formano una base di $(T_pX)^*$.
2. In un punto reale $p$ possiamo scegliere gli $f_j$ tra i generatori reali. Il teorema delle funzioni implicite per variabili reali dà una carta con $n$ coordinate reali. Quindi l'insieme dei punti reali è vuoto oppure è una varietà di dimensione $n$. Per $x^2 + y^2 + 1 = 0$ è vuoto.
:::

## Esercizi

::: solution exr:tspc-cone
Il polinomio $xy - z^3$ ha grado $1$ in $x$, e $y$ e $z^3$ non hanno fattore comune. Quindi è irriducibile e genera $I(X)$. Le sue derivate sono $(y, x, -3z^2)$. Nell'origine si annullano e $T_0X = k^3$. In $(1, 1, 1)$ ottieni $T_pX = \{ v : v_1 + v_2 = 3v_3 \}$. In caratteristica $3$ questa diventa $v_1 + v_2 = 0$.

Lo spazio tangente in $(x, y, z)$ coincide esattamente quando $(y, x, -3z^2) = s(1, 1, -3)$ con $s \ne 0$. Quindi $x = y = s$, e l'equazione di $X$ dà $z^3 = s^2$.

- Se $\operatorname{char} k \ne 3$, allora anche $z^2 = s$. Quindi $z^3 = z^4$ con $z \ne 0$, quindi $z = 1$ e $s = 1$. Solo il punto $(1, 1, 1)$ stesso ha questo spazio tangente.
- In caratteristica $3$ la terza coordinata non dà alcuna condizione. Scrivi $s = t^3$. Allora $z^3 = t^6$, quindi $z = t^2$. I punti sono $(t^3, t^3, t^2)$ con $t \ne 0$, un'intera curva su $X$.
:::

::: solution exr:tspc-singular-cubic
Vale $x^3 - 3x + 2 = (x - 1)^2(x + 2)$. Questo non è un quadrato in $k[x]$, poiché il suo grado è dispari. Quindi $f = y^2 - x^3 + 3x - 2$ è irriducibile e genera l'ideale della curva. Le sue derivate parziali sono $-3x^2 + 3$ e $2y$.

*Caratteristica diversa da $2$ o $3$.* Qui $y = 0$ e $x = \pm 1$. Per $x = -1$ il secondo membro è $4 \ne 0$. Quindi $(1, 0)$ è l'unico punto singolare.

*Caratteristica $3$.* La prima derivata è $0$ e $y = 0$. Poiché $2 = -1$, il secondo membro è $(x - 1)^3$. Quindi $x = 1$.

*Caratteristica $2$.* La seconda derivata è $0$. La prima dà $x^2 = 1$, quindi $x = 1$, e poi $y^2 = 0$. In tutti i casi il punto singolare è $(1, 0)$.

Con $x = 1 + u$ l'equazione diventa $y^2 = u^2(u + 3)$. Se $\operatorname{char} k \ne 2, 3$, i termini di grado più basso sono $y^2 - 3u^2$, un prodotto di due forme lineari distinte. Questo è un nodo. In caratteristica $3$ si ottiene la cuspide $y^2 = u^3$. In caratteristica $2$ ottieni $y^2 = u^3 + u^2$, cioè $(y - u)^2 = u^3$, ancora una cuspide.
:::

::: solution exr:tspc-umbrella
Sia $F = x^2w - y^2z$. Ha grado $1$ in $w$, e $x^2$ e $y^2z$ non hanno fattore comune. Quindi $F$ è irriducibile e i punti singolari della superficie sono gli zeri comuni di $F$ e delle sue derivate. Le derivate rispetto a $x, y, z, w$ sono
$$ 2xw , \quad -2yz , \quad -y^2 , \quad x^2 . $$
Le ultime due danno $x = y = 0$. Allora anche le altre si annullano e $F = 0$. Quindi il luogo singolare è la retta $x = y = 0$, in ogni caratteristica.
:::

::: solution exr:tspc-cusp-map
Per l'@eq:tspc-jacobian, $d_t\varphi$ è la colonna $(2t, 3t^2)$. Sia $t \ne 0$. In caratteristica $2$ la seconda componente non è $0$, e in tutte le altre la prima non è $0$. Quindi $d_t\varphi$ è iniettivo. Le derivate $(-3x^2, 2y)$ dell'equazione $y^2 - x^3$ in $(t^2, t^3)$ non sono tutte e due nulle, per lo stesso motivo. Quindi $T_{\varphi(t)}C$ ha dimensione $1$ e $d_t\varphi$ è un isomorfismo.

Per $t = 0$ il differenziale è $0$, quindi non è iniettivo. Poiché $T_{(0,0)}C = k^2$, non è suriettivo.
:::

::: solution exr:tspc-product
Gli spazi tangenti dipendono solo dagli intorni affini. Quindi siano $X \subseteq \mathbb{A}^m$ e $Y \subseteq \mathbb{A}^n$ affini. Per l'@eq:tspc-jacobian i differenziali delle proiezioni sono le proiezioni sulle coordinate da $k^{m + n}$ a $k^m$ e $k^n$. Quindi l'applicazione della proposizione è $(v, w) \mapsto (v, w)$. È iniettiva e dobbiamo dimostrare che ogni coppia $(v, w)$ con $v \in T_pX$ e $w \in T_qY$ appartiene a $T = T_{(p,q)}(X \times Y)$.

Il morfismo $X \to X \times Y$, $x \mapsto (x, q)$, ha differenziale $v \mapsto (v, 0)$. Quindi $(v, 0) \in T$. Allo stesso modo $y \mapsto (p, y)$ dà $(0, w) \in T$. Poiché $T$ è uno spazio vettoriale, $(v, w) \in T$.
:::

::: solution exr:tspc-chain
Sia $q = \varphi(p)$ e $u = \psi(q)$. Per le funzioni si ha $(\psi \circ \varphi)^* = \varphi^* \circ \psi^*$. Quindi le applicazioni indotte soddisfano la stessa regola su
$$ \mathfrak{m}_u/\mathfrak{m}_u^2 \to \mathfrak{m}_q/\mathfrak{m}_q^2 \to \mathfrak{m}_p/\mathfrak{m}_p^2 . $$
Le applicazioni duali invertono l'ordine di una composizione, e questo dà la regola della catena. In termini di derivazioni, $D \circ (\psi \circ \varphi)^* = (D \circ \varphi^*) \circ \psi^*$.

Il pullback dell'identità è l'identità, quindi il suo differenziale è l'identità. Se $\varphi$ ha il morfismo inverso $\psi$, allora $d_q\psi \circ d_p\varphi$ e $d_p\varphi \circ d_q\psi$ sono identità. Se $\varphi$ è costante, una funzione che si annulla in $q$ ha pullback $0$. Quindi $\varphi^*$ è $0$ su $\mathfrak{m}_q$, e $d_p\varphi = 0$.
:::

::: solution exr:tspc-orthogonal
1. Vale $(E + tA)^{\mathsf{T}}(E + tA) - E = t(A^{\mathsf{T}} + A) + t^2A^{\mathsf{T}}A$. Quindi le parti lineari delle $n^2$ equazioni in $E$ sono gli elementi di $A^{\mathsf{T}} + A$. Quindi $T_E\mathrm{O}_n(k)$ è contenuto nello spazio delle matrici con $A^{\mathsf{T}} = -A$. Poiché $2 \ne 0$, la loro diagonale è $0$ e gli elementi sopra la diagonale sono liberi. Quindi la dimensione di questo spazio è $n(n - 1)/2$.

La matrice $A^{\mathsf{T}}A - E$ è simmetrica. Quindi $\mathrm{O}_n(k)$ è dato da $n(n + 1)/2$ equazioni in $\mathbb{A}^{n^2}$ e per il @cor:vdim-many-equations ogni componente ha dimensione almeno $n^2 - n(n + 1)/2 = n(n - 1)/2$. Con l'@eq:tspc-dim-bound si ottiene
   $$ \frac{n(n - 1)}{2} \le \dim_E \mathrm{O}_n(k) \le \dim T_E\mathrm{O}_n(k) \le \frac{n(n - 1)}{2} . $$
Quindi tutti sono uguali e $E$ è un punto liscio.
2. Qui $\mathrm{O}_1(k) = \{ a : a^2 = 1 \} = \{ 1 \}$, poiché $a^2 - 1 = (a - 1)^2$. Il suo spazio tangente è $0$. Ma ogni matrice $1 \times 1$ soddisfa $A^{\mathsf{T}} = -A$. L'equazione $a^2 - 1$ non genera l'ideale $(a - 1)$.
:::

::: solution exr:tspc-linear-space
Scegli le coordinate in modo che il sottospazio lineare $\Lambda$ sia dato da $x_{m + 1} = \dots = x_n = 0$. Poiché $F \ne 0$, si ha $m < n$. Ogni monomio di $F$ contiene una delle variabili $x_{m + 1}, \dots, x_n$, poiché $F$ si annulla su $\Lambda$. Quindi $F = \sum_{i > m} x_iG_i$ con polinomi $G_i$ uguali a $0$ oppure forme di grado $d - 1 \ge 1$. Nei punti di $\Lambda$ si ha $F = 0$, e
$$ \frac{\partial F}{\partial x_j} = 0 \ \text{ per } j \le m , \qquad \frac{\partial F}{\partial x_i} = G_i \ \text{ per } i > m . $$
Su $\Lambda \cong \mathbb{P}^m$ gli $n - m$ polinomi $G_i$ hanno uno zero comune per il @cor:vdim-many-equations, poiché $n - m \le m$. In questo punto $F$ e tutte le sue derivate si annullano.

Sia $X \subseteq \mathbb{P}^3$ una superficie liscia con tutte le componenti di dimensione $2$. Allora $I(X) = (F)$ per una forma $F$ (@exr:vdim-codimension-one). Questa $F$ non ha fattori multipli, quindi è una forma liscia (@prop:tspc-smooth-form). Qui $n = 3$. Un piano ha $m = 2 \ge 3/2$. Perciò se $X$ contiene un piano, allora $\deg F = 1$ e $X$ è questo piano.
:::

::: solution exr:tspc-euler
1. In uno zero comune $a$ delle derivate, l'@eq:tspc-euler dà $d \cdot F(a) = 0$. Poiché $d \ne 0$ in $k$, si ha $F(a) = 0$. Quindi $F$ è singolare in $[a]$. Il viceversa è la definizione.
2. Poiché $d = 0$ in $k$, le derivate sono $z^{d - 1}$, $-y^{d - 2}z$ e $y^{d - 1} - z^{d - 2}x$. La prima dà $z = 0$. Poiché $d \ge 3$, la terza dà $y = 0$. Quindi $[1 : 0 : 0]$ è l'unico zero comune, e la forma assume lì il valore $1$. Quindi è una forma liscia.
3. Sia $q = [a]$ ed $e = d/p$. Le derivate di $G^p$ sono $pG^{p - 1} \, \partial G/\partial x_j = 0$. Quindi $F + G^p$ e $F$ hanno le stesse derivate, e basta che valga $G(a)^p = -F(a)$. Se $F(a) = 0$, prendi $G = \ell^e$ con una forma lineare $\ell \ne 0$ che si annulla in $a$. Altrimenti prendi una forma lineare $\ell$ con $\ell(a) = 1$ e un $c \in k$ con $c^p = -F(a)$, e poni $G = c\ell^e$.
:::

::: solution exr:tspc-one-equation
Sia $A = \mathcal{O}_{\mathbb{A}^n,p}$, con ideale massimale $\mathfrak{m}$, e sia $I = I(X)A$. Allora $\mathcal{O}_{X,p} = A/I$ e $A$ è un anello locale regolare di dimensione $n$ (A7, @prop:rlr-polynomial-local). Per un polinomio $f$ con $f(p) = 0$ si ha $f \in \mathfrak{m}^2$ esattamente quando $d_pf = 0$, per il @thm:tspc-cotangent per $\mathbb{A}^n$.

*Da 2 a 1.* Vale $\mathcal{O}_{X,p} = A/(f)$ con $f \notin \mathfrak{m}^2$. Per A7, @cor:rlr-hypersurface, è regolare. La sua dimensione è $n - 1$, poiché $A$ è un dominio e $f \ne 0$. Quindi $p$ è liscio e $\dim_p X = n - 1$.

*Da 1 a 2.* L'anello $A/I$ è regolare di dimensione $n - 1$. Per A7, @prop:rlr-quotient, parte 2, $I$ è generato da una parte $u_1, \dots, u_i$ di un sistema regolare di parametri. Per la parte 1 la dimensione di $A/I$ è $n - i$. Quindi $i = 1$ e $I = (u_1)$ con $u_1 \notin \mathfrak{m}^2$. Un elemento di $I$ ha la forma $f/h$ con $f \in I(X)$ e $h(p) \ne 0$. Sia $u_1 = f/h$. Poiché $h$ è un'unità di $A$, anche $f$ genera $I$ e $f \notin \mathfrak{m}^2$. Quindi $d_pf \ne 0$.
:::

::: solution exr:tspc-determinantal
*Rango al più $r - 1$.* Sia $A \in M_{r - 1}$. La matrice $A + tE_{ij}$ ha rango al più $r$ per ogni $t$, poiché $tE_{ij}$ ha rango al più $1$. Quindi ogni $f \in I(M_r)$ soddisfa $f(A + tE_{ij}) = 0$ per ogni $t$, e $d_Af(E_{ij}) = 0$. Quindi $T_AM_r$ contiene tutti gli $E_{ij}$, ed è lo spazio intero di dimensione $mn$. Ma $mn - \dim M_r = (m - r)(n - r) > 0$ per la @prop:vdim-determinantal. Quindi $A$ è singolare.

*Rango $r$.* L'insieme $M_r \setminus M_{r - 1}$ è aperto in $M_r$ e non è vuoto. Per il @thm:tspc-smooth-dense contiene un punto liscio $A_0$ di $M_r$. Per ogni altra matrice $A$ di rango $r$ esistono matrici invertibili $g$ e $h$ tali che $A = gA_0h$. L'applicazione $B \mapsto gBh$ è un isomorfismo $M_r \to M_r$ che manda $A_0$ in $A$. Quindi $A$ è un punto liscio.
:::

::: solution exr:tspc-finite-iso
L'enunciato è locale su $Y$. Quindi sia $Y$ affine, $A = k[Y]$ e $B = k[X]$, un'algebra finita su $A$. Poiché $\varphi$ è suriettiva, $\varphi^* : A \to B$ è iniettiva, e consideriamo $A$ come un sottoanello di $B$. Mostriamo che $A = B$. Sia $q \in Y$ con ideale massimale $\mathfrak{n} \subseteq A$, e sia $p$ il punto sopra $q$.

*La localizzazione di $B$.* Sia $B_{\mathfrak{n}}$ l'anello $B$ con i denominatori in $A \setminus \mathfrak{n}$. È un'algebra finita sull'anello locale $A_{\mathfrak{n}} = \mathcal{O}_{Y,q}$. Quindi ogni suo ideale massimale incontra $A_{\mathfrak{n}}$ nell'ideale massimale (A7, @prop:intx-field). Questi ideali appartengono ai punti di $X$ sopra $q$, e c'è solo $p$. Quindi $B_{\mathfrak{n}}$ è locale, ed è $\mathcal{O}_{X,p}$.

*Nakayama due volte.* Poiché $d_p\varphi$ è iniettivo, l'applicazione duale $\mathfrak{m}_q/\mathfrak{m}_q^2 \to \mathfrak{m}_p/\mathfrak{m}_p^2$ è suriettiva. Quindi $\mathfrak{m}_p = \mathfrak{m}_q\mathcal{O}_{X,p} + \mathfrak{m}_p^2$. Per il lemma di Nakayama (A6, @thm:jrad-nakayama) applicato al $\mathcal{O}_{X,p}$-modulo $\mathfrak{m}_p$ ottieni $\mathfrak{m}_p = \mathfrak{m}_q\mathcal{O}_{X,p}$. Poiché $\mathcal{O}_{X,p} = k + \mathfrak{m}_p$, questo dà $\mathcal{O}_{X,p} = \mathcal{O}_{Y,q} + \mathfrak{m}_q\mathcal{O}_{X,p}$. Ora $\mathcal{O}_{X,p}$ è un modulo di tipo finito su $\mathcal{O}_{Y,q}$. Un secondo uso del lemma di Nakayama dà $\mathcal{O}_{X,p} = \mathcal{O}_{Y,q}$.

Quindi l'inclusione $A \to B$ diventa suriettiva dopo la localizzazione in ogni ideale massimale di $A$. Per A7, @prop:lclz-exact-local, è suriettiva. Quindi $A = B$ e $\varphi$ è un isomorfismo su $Y$.

L'applicazione sulla cuspide è biiettiva e finita, ma il suo differenziale in $t = 0$ è $0$.
:::

::: solution exr:tspc-group
Siano $g, h \in G$ e $c = hg^{-1}$. L'applicazione $x \mapsto cx$ è un morfismo, perché è la composizione di $x \mapsto (c, x)$ con la moltiplicazione. La sua inversa è $x \mapsto c^{-1}x$. Quindi è un isomorfismo $G \to G$ che manda $g$ in $h$. Per il @thm:tspc-smooth-dense $G$ ha un punto liscio. Quindi tutti i punti sono lisci.

Per la @prop:tspc-one-component ogni punto appartiene a una sola componente, quindi le componenti sono disgiunte. L'isomorfismo manda la componente per $g$ nella componente per $h$. Quindi queste due hanno la stessa dimensione.
:::

::: solution exr:tspc-pencil
Per il @cor:vdim-many-equations $X$ non è vuoto e ogni componente ha dimensione almeno $n - 2$. Sia $p = [v] \in X$. Le due righe delle derivate in $v$ sono $(2v_i)$ e $(2a_iv_i)$. Supponi che siano linearmente dipendenti. Allora esistono $\lambda$ e $\mu$, non tutti e due nulli, tali che $(\lambda + \mu a_i)v_i = 0$ per ogni $i$. Se $\mu = 0$, allora $v = 0$, ed è falso. Se $\mu \ne 0$, allora $\lambda + \mu a_i = 0$ per al più un indice $i$, poiché gli $a_i$ sono distinti. Quindi esattamente un $v_i$ non è nullo. Questo contraddice $\sum v_i^2 = 0$. Perciò le righe sono indipendenti e $\dim \mathbb{T}_pX \le n - 2$. Per l'@eq:tspc-dim-bound e il limite inferiore, $\dim_p X = n - 2 = \dim \mathbb{T}_pX$. Quindi $X$ è liscia di dimensione pura $n - 2$.

Ora sia $n = 3$, $a_0 = a_1$ e $b_i = a_i - a_0 \ne 0$ per $i = 2, 3$. Su $X$ vale $b_2x_2^2 + b_3x_3^2 = 0$. Questa è l'unione di due piani $x_2 = \pm cx_3$ con $c^2 = -b_3/b_2 \ne 0$. In ogni piano, con coordinate $x_0, x_1, x_3$, la prima equazione è $x_0^2 + x_1^2 + (c^2 + 1)x_3^2 = 0$. Qui $c^2 + 1 \ne 0$, poiché $a_2 \ne a_3$. Quindi $X$ è l'unione di due coniche lisce in piani diversi. Tutte e due contengono i punti $[1 : \pm\mathrm{i} : 0 : 0]$, dove $\mathrm{i}^2 = -1$. Per la @prop:tspc-one-component questi punti sono singolari su $X$.
:::

::: solution exr:tspc-biduality
Sia $r = \dim X$, sia $X_0$ l'insieme dei punti lisci di $X$, e
$$ C = \{ (p, H) : p \in X_0 , \ \mathbb{T}_pX \subseteq H \} , \qquad C_X = \overline{C} . $$
1. Come nella dimostrazione del @thm:tspc-bertini, $C$ è chiuso in $X_0 \times \check{\mathbb{P}}^n$, poiché $J(a)$ ha rango $n - r$ su $X_0$. Per il @thm:mrat-complete la proiezione $C \to X_0$ manda insiemi chiusi in insiemi chiusi. Le sue fibre sono spazi lineari di dimensione $n - r - 1 \ge 0$. Per il @thm:vdim-irreducible $C$ è irriducibile, e $\dim C = r + (n - r - 1) = n - 1$. Lo stesso vale per la sua chiusura. L'immagine di $C_X$ in $\check{\mathbb{P}}^n$ è chiusa, e l'immagine di $C$ è densa in questa. Quindi è $X^*$.
2. Per il @lem:tspc-generic-surjective per il morfismo dominante $C \to X^*$ esiste un insieme aperto non vuoto $C' \subseteq C$ con tre proprietà in ogni punto $c = (p, H) \in C'$. Il punto $c$ è liscio su $C$, $H$ è liscio su $X^*$, e $T_cC \to T_HX^*$ è suriettivo.

Sia $p = [a]$ e sia $h$ il vettore dei coefficienti di $H$. Scegli $i$ e $j$ con $a_i \ne 0$ e $h_j \ne 0$. Possiamo supporre $a_i = 1$ e $h_j = 1$, e lavoriamo nelle carte $x_i = 1$ e $y_j = 1$. Lì $C$ è formata da coppie $(x, y)$ di vettori in $k^{n + 1}$, e la funzione $\sum_l x_ly_l$ si annulla su $C$. Quindi un vettore tangente $(v, w)$ di $C$ in $c$ soddisfa
   $$ \sum_l h_lv_l + \sum_l a_lw_l = 0 . $$
   Qui $v$ è un vettore tangente di $X$ in $p$ nella carta. Per il @lem:tspc-chart il punto $[a + v]$ appartiene a $\mathbb{T}_pX \subseteq H$. Poiché anche $p \in H$, si ha $\sum_l h_lv_l = 0$. Quindi $\sum_l a_lw_l = 0$. Per suriettività questo vale per ogni $w \in T_HX^*$. Inoltre $\sum_l a_lh_l = 0$, quindi il @lem:tspc-chart mostra che $\mathbb{T}_HX^*$ sta nell'iperpiano $\sum_l a_ly_l = 0$ di $\check{\mathbb{P}}^n$. Questo è l'insieme di tutti gli $H'$ con $p \in H'$.
3. La varietà $X^*$ è irriducibile come immagine di $C_X$, e la sua dimensione è al più $n - 1$. Quindi la parte 1 vale per $X^*$, e $C_{X^*}$ è irriducibile di dimensione $n - 1$. Per la parte 2, $(H, p) \in C_{X^*}$ per ogni $(p, H) \in C'$. L'insieme $C'$ è denso in $C_X$. Quindi dopo lo scambio dei fattori si ha $C_X \subseteq C_{X^*}$. Tutte e due sono irriducibili e chiuse della stessa dimensione, quindi coincidono (@exr:vdim-proper-subset). L'immagine di $C_X$ in $\mathbb{P}^n$ è chiusa e contiene $X_0$, quindi è $X$. L'immagine di $C_{X^*}$ in $\mathbb{P}^n$ è $X^{**}$ per la parte 1. Quindi $X^{**} = X$.
:::

::: solution exr:tspc-kleiman
Sia $r = \dim X$, $s = \dim Y$ e $m = \dim G = (n + 1)^2$. Considera $\mu : G \times X \to \mathbb{P}^n$, $\mu(g, x) = gx$, e $W = \mu^{-1}(Y)$.

*Il differenziale di $\mu$.* Fissa $x = [a]$. L'applicazione $\omega : G \to \mathbb{P}^n$, $g \mapsto gx$, è la composizione di $g \mapsto ga \in k^{n + 1} \setminus \{ 0 \}$ e di $b \mapsto [b]$. Il differenziale della prima è $A \mapsto Aa$ ed è suriettivo su $k^{n + 1}$. La seconda ha un inverso destro vicino a ogni punto: su $U_i$ si prende il vettore la cui $i$-esima coordinata ha un valore fisso $c \ne 0$. Per la regola della catena il suo differenziale è suriettivo. Quindi $d_g\omega$ è suriettivo. Per la @prop:tspc-product e per linearità,
$$ d_{(g,x)}\mu(\alpha, v) = d_g\omega(\alpha) + d_xg(v) \qquad (\alpha \in T_gG , \ v \in T_xX) , $$
dove $g$ denota anche l'applicazione $x \mapsto gx$ di $\mathbb{P}^n$.

*$W$ è liscia.* Sia $(g, x) \in W$ e $y = gx$. Poiché $\dim T_yY = s$, esistono vicino a $y$ funzioni regolari $f_1, \dots, f_{n - s}$ che si annullano su $Y$ e hanno parti lineari indipendenti in $y$. Il loro insieme degli zeri contiene $Y$ e il suo spazio tangente in $y$ ha dimensione al più $s$. Per l'@eq:tspc-dim-bound è liscio di dimensione $s$ in $y$, e per la @prop:tspc-one-component coincide con $Y$ vicino a $y$. Quindi vicino a $(g, x)$ l'insieme $W$ è l'insieme degli zeri delle $n - s$ funzioni $\mu^*f_j$ su $G \times X$. Per il @cor:vdim-many-equations le sue componenti hanno dimensione almeno $m + r - n + s$. Le parti lineari $d_yf_j \circ d\mu$ sono indipendenti, poiché $d\mu$ è suriettivo. Il loro nucleo comune è $K = d\mu^{-1}(T_yY)$, di dimensione $m + r - n + s$. Contiene $T_{(g,x)}W$. Quindi $W$ è liscio in $(g, x)$ e $T_{(g,x)}W = K$.

*Per $g$ generale.* Se $W = \emptyset$, poni $V = G$. Altrimenti siano $W_1, \dots, W_l$ le componenti di $W$. Per la @prop:tspc-one-component sono disgiunte, quindi ognuna è aperta in $W$ e liscia. Se $W_i \to G$ non è dominante, sia $V_i$ il complementare della chiusura della sua immagine. Se è dominante, sia $V_i$ l'insieme aperto del @thm:tspc-generic-smooth. Poni $V = V_1 \cap \dots \cap V_l$.

Sia $g \in V$ e sia $y = gx$ un punto comune di $gX$ e $Y$. Allora $(g, x)$ appartiene a una componente $W_i$ che domina $G$, e $T_{(g,x)}W \to T_gG$ è suriettiva. Perciò per ogni $\alpha \in T_gG$ esiste un vettore $v \in T_xX$ tale che $(\alpha, v) \in K$, cioè $d_g\omega(\alpha) + d_xg(v) \in T_yY$. Poiché $d_xg(v) \in T_y(gX)$, ottieni $d_g\omega(\alpha) \in T_y(gX) + T_yY$. Il primo membro percorre tutto $T_y\mathbb{P}^n$. Quindi $T_y(gX) + T_yY = T_y\mathbb{P}^n$. La varietà $gX$ è liscia, poiché è isomorfa a $X$. Quindi $gX$ e $Y$ si incontrano trasversalmente in $y$.
:::

::: solution exr:tspc-cubic-count
1. *$F$ ha un fattore multiplo.* Allora $F = L^2M$ con forme lineari $L$ e $M$ sulla chiusura algebrica. L'applicazione di Frobenius $a \mapsto a^q$ sui coefficienti lascia invariata $F$. Per la fattorizzazione unica lascia invariata $L$ a meno di un fattore costante. Se un coefficiente di $L$ è $1$, allora lascia invariata $L$, quindi $L$ ha coefficienti in $\mathbb{F}_q$. La retta $V(L)$ ha punti su $\mathbb{F}_q$ e $F$ è singolare in quei punti.

*$F$ non ha fattori multipli.* Se $F$ è irriducibile, ha al più un punto singolare. La retta per due punti singolari incontrerebbe la curva di grado $3$ in due zeri doppi, quindi sarebbe una componente. Se $F$ è prodotto di una forma lineare e una forma quadratica irriducibile, i punti singolari sono punti comuni di una retta e una conica liscia, e sono al più due. Se $F$ è prodotto di tre forme lineari, i punti singolari sono i punti comuni di due delle rette, e sono al più tre. Quindi il numero di punti singolari è $1$, $2$ o $3$. L'applicazione di Frobenius $[x : y : z] \mapsto [x^q : y^q : z^q]$ li permuta. Quindi per qualche $e \le 3$ la sua $e$-esima potenza fissa uno di essi. Questo punto ha coordinate in $\mathbb{F}_{q^e}$.
2. Per la parte 1 basta controllare i punti su tre campi. Il programma (`Cubics` nel file di questo capitolo) lo fa per ogni forma.

| $q$ | forme | lisce | singolari | quota delle singolari |
| --- | --- | --- | --- | --- |
| $2$ | $1023$ | $336$ | $687$ | $0.672$ |
| $3$ | $29524$ | $16848$ | $12676$ | $0.429$ |

Per la @prop:tspc-general-hypersurface le forme singolari formano un'ipersuperficie irriducibile in $\mathbb{P}^9$, quindi per $q$ grande la frazione è vicina a $1/q$ (@sec:vdim-computing). Per $q = 2$ e $q = 3$ supera ancora $1/q$, rispettivamente di $0.17$ e di $0.10$. Il numero delle forme lisce è $2 \cdot 168$ e $3 \cdot 5616$. Qui $168$ e $5616$ sono gli ordini dei gruppi $\mathrm{PGL}_3(\mathbb{F}_q)$ per $q = 2$ e $q = 3$.
:::

::: solution exr:tspc-fermat-lean
Per `key`, la derivata rispetto a $x_i$ ha valore $3v_i^2$ in $v$. Poiché $3 \ne 0$, è $0$ esattamente quando $v_i = 0$.

```lean
import Mathlib.Algebra.MvPolynomial.PDeriv

open MvPolynomial in
example {K : Type*} [Field K] (h3 : (3 : K) ≠ 0) (v : Fin 3 → K) :
    (∀ i, eval v (pderiv i (∑ j, X j ^ 3 : MvPolynomial (Fin 3) K)) = 0) ↔ v = 0 := by
  have key : ∀ i, eval v (pderiv i (∑ j, X j ^ 3 : MvPolynomial (Fin 3) K)) = 3 * v i ^ 2 := by
    intro i
    simp [Derivation.leibniz_pow, pderiv_X, Pi.single_apply]
  simp only [key]
  simp [h3, funext_iff]
```
:::
