---
title: Dimensione
source: content/G13-schemes/05-properties-of-morphisms/06-mph-dimension.md
source_hash: "135a3c00"
translator: agent
reviewed_by: ""
---

## Catene di chiusi

Nel piano ci sono catene come punto, curva, piano. Il numero di passi è $2$. Lo stesso conto si può fare in ogni spazio topologico.

::: definition def:mph-dimension (Dimensione e codimensione)
Sia $X$ uno schema. La **dimensione di uno schema** $X$ è l'estremo superiore $\dim X$ dei numeri $n$ per i quali esiste una catena $Z_0 \subsetneq Z_1 \subsetneq \dots \subsetneq Z_n$ di sottoinsiemi chiusi irriducibili di $X$. Poni $\dim\varnothing = -\infty$.

Sia $Z \subseteq X$ un sottoinsieme chiuso irriducibile. La **codimensione di un sottoinsieme chiuso** $Z$ in $X$ è l'estremo superiore $\operatorname{codim}(Z, X)$ degli $n$ per i quali esiste una tale catena con $Z_0 = Z$.
:::

::: lean def:mph-dimension
:::

::: proposition prop:mph-dimension-local (Dimensione e anelli locali) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema.

1. $\dim\operatorname{Spec} A = \dim A$, la dimensione di Krull dell'anello.
2. Se $X = \bigcup_i U_i$ è un ricoprimento aperto, allora $\dim X = \sup_i \dim U_i$.
3. Sia $Z = \overline{\{x\}}$. Allora $\operatorname{codim}(Z, X) = \dim\mathcal{O}_{X,x}$. Quindi $\dim X = \sup_{x \in X}\dim\mathcal{O}_{X,x}$.
:::

::: proof
1. I sottoinsiemi chiusi irriducibili di $\operatorname{Spec} A$ sono gli insiemi $V(\mathfrak{p})$ (@thm:prsp-irreducible), e primi più grandi danno insiemi più piccoli.
2. Sia $U$ un aperto di $X$. L'applicazione $Z \mapsto Z \cap U$ è una biiezione dai sottoinsiemi chiusi irriducibili di $X$ che incontrano $U$ ai sottoinsiemi chiusi irriducibili di $U$. L'applicazione inversa prende la chiusura. Quindi $\dim U \le \dim X$. Se $Z_0 \subsetneq \dots \subsetneq Z_n$ è una catena in $X$, allora qualche $U_i$ incontra $Z_0$, e gli insiemi $Z_j \cap U_i$ formano una catena in $U_i$.
3. Con la stessa biiezione possiamo sostituire $X$ con un aperto affine $\operatorname{Spec} A$ che contiene $x$. Allora $x$ è un primo $\mathfrak{p}$, e le catene sopra $V(\mathfrak{p})$ sono le catene di primi che terminano in $\mathfrak{p}$. L'estremo superiore delle loro lunghezze è $\operatorname{ht}\mathfrak{p} = \dim A_{\mathfrak{p}}$ (@prop:lclz-height). La dimensione di $X$ è l'estremo superiore su tutti i $Z_0$.
:::

Quindi $\dim\operatorname{Spec}\mathbb{Z} = 1$ e $\dim\mathbb{A}^1_{\mathbb{Z}} = 2$ (@prop:prsp-dim-zx). Le funzioni nilpotenti non cambiano la dimensione: $\dim\operatorname{Spec} k[\varepsilon] = 0$. Se $X \to Y$ è finito e suriettivo, allora $\dim X = \dim Y$ per il @cor:intx-dimension.

::: pitfall pit:mph-dense-open (Un aperto denso può avere dimensione minore)
Lo schema $\operatorname{Spec}\mathbb{Z}_{(p)}$ ha dimensione $1$. Il suo punto generico è un aperto denso di dimensione $0$. Questo non accade per schemi di tipo finito su un campo, per la proposizione seguente.
:::

## Schemi di tipo finito su un campo

::: proposition prop:mph-dimension (Dimensione su un campo) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema irriducibile di tipo finito su un campo $k$, e sia $K$ il campo delle funzioni di $X_{\mathrm{red}}$.

1. Per ogni aperto non vuoto $U$ si ha $\dim U = \dim X = \operatorname{trdeg}_k K$. In particolare $\dim X$ è finita.
2. Per ogni punto $x \in X$
$$ \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa(x) = \dim X . $$ {#eq:mph-dimension}
In particolare $\dim\mathcal{O}_{X,x} = \dim X$ per un punto chiuso $x$.
3. Per ogni sottoinsieme chiuso irriducibile $Z$ si ha $\dim Z + \operatorname{codim}(Z, X) = \dim X$.
:::

::: proof
Tutti i numeri dipendono dallo spazio o dagli anelli modulo elementi nilpotenti, quindi puoi supporre che $X$ sia ridotto. Allora $X$ è integro.

1. Sia $U = \operatorname{Spec} A$ un aperto affine non vuoto. Allora $A$ è un dominio affine con campo delle frazioni $K$ (@prop:schm-function-field), e $\dim A = \operatorname{trdeg}_k K$ per il @thm:nlst-dimension. Tutti gli aperti affini non vuoti hanno la stessa dimensione. Ora si usa la parte 2 della @prop:mph-dimension-local.
2. Sia $x$ il primo $\mathfrak{p}$ di $A$, con $U = \operatorname{Spec} A$ un aperto affine che contiene $x$. Per la @prop:nlst-catenary si ha $\operatorname{ht}\mathfrak{p} + \dim A/\mathfrak{p} = \dim A$. Qui $\operatorname{ht}\mathfrak{p} = \dim\mathcal{O}_{X,x}$, e $\dim A/\mathfrak{p}$ è il grado di trascendenza del campo delle frazioni $\kappa(x)$ di $A/\mathfrak{p}$. Per un punto chiuso è $0$ per la @prop:mph-closed-points.
3. Sia $x$ il punto generico di $Z$. Con la struttura ridotta $Z$ è uno schema integro con campo delle funzioni $\kappa(x)$. Quindi $\dim Z = \operatorname{trdeg}_k\kappa(x)$ per la parte 1, e la parte 3 della @prop:mph-dimension-local dà il resto.
:::

Uno schema generale $X$ di tipo finito su $k$ è noetheriano, quindi è un'unione finita di componenti irriducibili $X_1, \dots, X_r$ (@thm:prsp-components). La sua dimensione è il massimo dei numeri $\dim X_i$. Per un punto $x$ scriviamo
$$ \dim_x X = \max\{ \dim X_i : x \in X_i \} . $$ {#eq:mph-local-dimension}
Per l'unione dell'asse $x$, dell'asse $y$ e del piano $z = 1$ in $\mathbb{A}^3_k$ questo numero è $1$ nell'origine e $2$ sul piano. Per l'@eq:mph-dimension si ha
$$ \dim_x X = \dim\mathcal{O}_{X,x} + \operatorname{trdeg}_k\kappa(x) , $$ {#eq:mph-dimension-at-point}
perché $\dim\mathcal{O}_{X,x}$ è il massimo tra i numeri $\dim\mathcal{O}_{X_i,x}$ con $x \in X_i$.

La parte 2 ha bisogno del campo. Lo schema $\operatorname{Spec}\mathbb{Z}_{(p)}[x]$ ha dimensione $2$ e un punto chiuso il cui anello locale ha dimensione $1$ (@exr:mph-dimension-closed-point).

## La dimensione delle fibre

Per un'applicazione lineare tra spazi vettoriali, tutte le fibre non vuote hanno la stessa dimensione. Per un morfismo questo vale solo su un aperto.

::: example ex:mph-blow-up (Lo scoppiamento del piano nell'origine)
Sia $\beta : X \to \mathbb{A}^2_k$ il [[blow-up-at-point|scoppiamento]] del piano nell'origine. Si ottiene incollando due piani. Il primo ha coordinate $x, t$ e l'applicazione $(x, t) \mapsto (x, xt)$, cioè il morfismo della sezione di apertura. Il secondo ha coordinate $s, y$ e l'applicazione $(s, y) \mapsto (sy, y)$. Sono incollati lungo $t \ne 0$ e $s \ne 0$ con $s = 1/t$ e $y = xt$. La fibra sopra un punto diverso dall'origine è un punto. La fibra sopra l'origine è l'unione della retta delle $t$ e della retta delle $s$, incollate con $s = 1/t$, quindi è $\mathbb{P}^1_k$. Le fibre hanno dimensioni $0$ e $1$ (@fig:mph-semicontinuity). I punti di $X$ che stanno in una fibra di dimensione $1$ formano il chiuso $\beta^{-1}(0)$.
:::

::: figure fig:mph-semicontinuity {fig=g13-mph-semicontinuity width=0.95}
Lo scoppiamento del piano nell'origine. A sinistra: la superficie $X$ con la curva $\beta^{-1}(0)$. Le rette per l'origine in direzioni diverse sono separate. La retta più alta e la più bassa sono la stessa retta di $X$. A destra: il piano, con la dimensione della fibra in ogni punto: $1$ nell'origine e $0$ altrove.
:::

::: theorem thm:mph-fibre-dimension (La dimensione delle fibre) {lean="none: the proof is long and is left to a later pass"}
Siano $X$ e $Y$ schemi di tipo finito su un campo $k$ e $f : X \to Y$ un $k$-morfismo. Per $x \in X$ sia $X_{f(x)}$ la fibra per $x$, uno schema di tipo finito su $\kappa(f(x))$.

1. Siano $X$ e $Y$ integri, sia $f(X)$ denso in $Y$, e sia $e = \dim X - \dim Y$. Allora $\dim_x X_{f(x)} \ge e$ per ogni $x \in X$. Esiste un aperto non vuoto $V \subseteq Y$ tale che $\dim_x X_{f(x)} = e$ per ogni $x \in f^{-1}(V)$.
2. Per ogni $X$, $Y$ e $n$ l'insieme $\{ x \in X : \dim_x X_{f(x)} \ge n \}$ è chiuso in $X$.
:::

::: proof
1. *La stima dal basso.* Sia $x \in X$ e $y = f(x)$. L'anello locale di $X_y$ in $x$ è $\mathcal{O}_{X,x}/\mathfrak{m}_y\mathcal{O}_{X,x}$. Quindi la @prop:kpit-fibre-dimension dà
$$ \dim\mathcal{O}_{X_y,x} \ge \dim\mathcal{O}_{X,x} - \dim\mathcal{O}_{Y,y} . $$ {#eq:mph-fibre-bound}
Per l'@eq:mph-dimension il secondo membro è $\dim X - \operatorname{trdeg}_k\kappa(x) - \dim Y + \operatorname{trdeg}_k\kappa(y)$. I gradi di trascendenza si sommano nella torre $k \subseteq \kappa(y) \subseteq \kappa(x)$. Quindi il secondo membro è $e - \operatorname{trdeg}_{\kappa(y)}\kappa(x)$. Ora l'@eq:mph-dimension-at-point per lo schema $X_y$ su $\kappa(y)$ dà $\dim_x X_y \ge e$.

   *La stima dall'alto su un aperto.* Possiamo sostituire $Y$ con un aperto affine non vuoto $\operatorname{Spec} A$. Ricopri $X$ con un numero finito di aperti affini non vuoti $U_i = \operatorname{Spec} B_i$. Poiché $f(U_i)$ è denso, $A \to B_i$ è iniettiva. Per il @lem:mph-generic-structure esistono un elemento non nullo $a_i \in A$ ed elementi algebricamente indipendenti tali che $(B_i)_{a_i}$ sia finito su $A_{a_i}[t_1, \dots, t_{e_i}]$. Il campo delle frazioni di $B_i$ è $K(X)$. Quindi $e_i$ è il grado di trascendenza di $K(X)$ su $K(Y)$, e questo è $\dim X - \dim Y = e$. Sia $a$ il prodotto degli $a_i$ e sia $y \in V = D(a)$. L'anello della fibra $(U_i)_y$ è finito su un quoziente di $\kappa(y)[t_1, \dots, t_e]$, quindi la sua dimensione è al più $e$ per il @cor:intx-dimension. Gli insiemi $(U_i)_y$ formano un ricoprimento aperto di $X_y$. Quindi $\dim_x X_y \le \dim X_y \le e$ per ogni $x$ sopra $y$.

2. Sia $F_n(X/Y)$ l'insieme del teorema. Usiamo induzione su $\dim Y$, per ogni $X$ e $n$. Per $Y = \varnothing$ non c'è nulla da dimostrare. Il numero $\dim_x X_{f(x)}$ dipende solo dagli spazi, quindi possiamo prendere le strutture ridotte.

   *Gli schemi irriducibili bastano.* Siano $X_1, \dots, X_r$ le componenti di $X$. La fibra $X_y$ è l'unione dei sottoinsiemi chiusi $(X_i)_y$. Quindi $\dim_x X_y$ è il massimo tra i numeri $\dim_x (X_i)_y$ con $x \in X_i$. Perciò $F_n(X/Y)$ è l'unione degli $F_n(X_i/Y)$, e possiamo supporre che $X$ sia integro. Sia $Y'$ la chiusura di $f(X)$ con la struttura ridotta. Allora $f$ si fattorizza attraverso $Y'$, e le fibre restano le stesse. Quindi possiamo supporre che $Y$ sia integro e che $f(X)$ sia denso.

   *Il passo.* Se $n \le e$, allora $F_n(X/Y) = X$ per la parte 1. Se $n > e$, prendi $V$ come nella parte 1. Tutti i punti di $F_n(X/Y)$ stanno sopra $Y'' = Y \setminus V$. Quindi $F_n(X/Y) = F_n(f^{-1}(Y'')/Y'')$. Per la parte 3 della @prop:mph-dimension si ha $\dim Y'' < \dim Y$. Per induzione questo insieme è chiuso in $f^{-1}(Y'')$, che è chiuso in $X$.
:::

Diciamo che la funzione $x \mapsto \dim_x X_{f(x)}$ è *semicontinua superiormente*: può saltare verso l'alto su un chiuso. Per le varietà su un campo algebricamente chiuso questo è il @cor:vdim-semicontinuous. La parte 2 vale per ogni morfismo localmente di tipo finito, senza un campo e senza condizioni di finitezza su $Y$ [@grothendieck1966, Teorema 13.1.3]. Non dimostriamo questa forma generale. La parte 1 ha bisogno del campo: l'inclusione del punto generico $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}_{(p)}$ è di tipo finito con $e = -1$, e la sua fibra ha dimensione $0$.

::: pitfall pit:mph-semicontinuity-target (Il salto è nel dominio, non nel codominio)
Il teorema parla di un sottoinsieme chiuso di $X$. L'insieme dei punti $y \in Y$ con $\dim X_y \ge n$ può non essere chiuso. Sia $X$ l'unione disgiunta di $D(t) \times_k \mathbb{A}^1_k$ e di un punto, con la proiezione sulla retta delle $t$ che manda il punto aggiuntivo in $0$. La fibra è una retta per $t \ne 0$ e un punto per $t = 0$. Se $f$ è un'applicazione chiusa, allora l'insieme è chiuso, come immagine di $F_n(X/Y)$.
:::

::: check chk:mph-dimension
1. Trova la dimensione di $\operatorname{Spec}\mathbb{Z}[x, y]/(xy - 5)$ e delle sue fibre su $\operatorname{Spec}\mathbb{Z}$.
2. Sia $X = \mathbb{A}^3_k$ e $Z$ una sua retta. Trova $\operatorname{codim}(Z, X)$ e una catena che lo dimostri.
3. Trova le dimensioni di tutte le fibre di $(x, y, z) \mapsto (xz, yz)$. Dove la dimensione della fibra in $(x, y, z)$ è almeno $2$?
4. Siano $X$ e $Y$ schemi di tipo finito su $k$ e $f : X \to Y$ un $k$-morfismo suriettivo. Dimostra che $\dim X \ge \dim Y$.
:::
