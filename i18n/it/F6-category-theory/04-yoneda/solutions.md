---
title: Soluzioni
source: content/F6-category-theory/04-yoneda/solutions.md
source_hash: "7e7d6f42"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:yon-cayley
1. $\lambda_1$ manda $h$ in $1 + h$, quindi è il ciclo $(0\,1\,2\,3)$.
2. La moltiplicazione a destra $\rho_s \colon h \mapsto h s$. Commuta con ogni $\lambda_g$, poiché $g (h s) = (g h) s$. Se $\rho_s = \lambda_g$, allora $g = \lambda_g(1) = \rho_s(1) = s$, ma $\rho_s(t) = t s$ e $\lambda_s(t) = s t$ sono diversi, poiché $s$ e $t$ non commutano.
3. $\mathord{\downarrow} 6 = \{1, 2, 3, 6\}$. Il insieme discendente $\{1, 2, 3\}$ non ha elemento massimo, quindi non è $\mathord{\downarrow} x$ per alcun $x$.
:::

::: answer chk:yon-representable
1. Sia $A = \{0, 1\} \times \{0, 1\}$. Manda $\chi \colon X \to A$ nella coppia $(\chi^{-1}(\{1\} \times \{0, 1\}), \chi^{-1}(\{0, 1\} \times \{1\}))$. Questa è una biiezione, poiché un'applicazione verso $A$ è una coppia di applicazioni verso $\{0, 1\}$, e ciascuna di queste è un sottoinsieme per la @prop:yon-power-set. È naturale per lo stesso motivo della dimostrazione di quella proposizione: $(\chi \circ f)^{-1}(B) = f^{-1}(\chi^{-1}(B))$.
2. $\operatorname{Hom}(-, 0)$ ha il vertice $1_0$ e nessun arco, poiché $\operatorname{Hom}(1, 0)$ è vuoto. $\operatorname{Hom}(-, 1)$ ha i due vertici $u$ e $v$ e il singolo arco $1_1$, da $1_1 \circ u = u$ a $1_1 \circ v = v$.
3. Il sottoinsieme $1_{\{0, 1\}}^{-1}(1) = \{1\}$ di $\{0, 1\}$, e l'insieme aperto $\{1\}$ di $S$.
:::

::: answer chk:yon-lemma
1. $\alpha^S_{\{a, b\}}(f) = \mathcal{P}(f)(S) = f^{-1}(\{1, 2\}) = \{a\}$.
2. Due, uno per ogni arco di $F$, poiché $|F(1)| = 2$. L'arco di $\operatorname{Hom}(-, 1)$ va in uno dei cappi, ed entrambi i vertici vanno all'unico vertice.
3. Il funtore dimenticante $U$ è rappresentato da $\mathbb{Z}[x]$, per la @prop:pring-universal. Quindi le trasformazioni $U \Rightarrow U$ corrispondono agli elementi di $U(\mathbb{Z}[x]) = \mathbb{Z}[x]$. Il polinomio $p$ dà la trasformazione $r \mapsto p(r)$ in ogni anello. Ce n'è un'infinità numerabile.
:::

::: answer chk:yon-embedding
1. $\mathsf{y}(1)(0) = \{0 \to 1\}$, $\mathsf{y}(1)(1) = \{1_1\}$ e $\mathsf{y}(1)(2) = \varnothing$. L'applicazione per $0 \le 1$ manda $1_1$ in $0 \to 1$, e le applicazioni per $1 \le 2$ e $0 \le 2$ sono le applicazioni vuote.
2. $\mathsf{y}(1) = \lambda_1$ manda $h$ in $1 + h$, quindi $0 \mapsto 1 \mapsto 2 \mapsto 0$. Commuta con ogni moltiplicazione a destra, poiché $1 + (h + g) = (1 + h) + g$.
3. L'applicazione $m \mapsto \lambda_m$, con $\lambda_m(h) = m h$, è un omomorfismo di monoidi, ed è iniettiva poiché $\lambda_m(1) = m$. La sua immagine è un monoide di applicazioni $M \to M$. Queste applicazioni non sono necessariamente biiezioni: nel monoide $(\mathbb{Z}, \cdot)$, l'applicazione $\lambda_0$ manda ogni elemento in $0$.
:::

::: answer chk:yon-universal
1. Il funtore $S \mapsto \operatorname{Hom}(R, S) \times S \times S$, con l'elemento universale $(R[x, y], (\iota, x, y))$.
2. Sì: ogni sottoinsieme $T \subseteq Y$ è $f^{-1}(\{0\})$ per esattamente un'applicazione $f \colon Y \to \{0, 1\}$, l'applicazione con $f = 0$ su $T$ e $f = 1$ fuori da $T$. L'isomorfismo $h$ ha $h^{-1}(\{1\}) = \{0\}$, quindi $h$ è l'applicazione che scambia $0$ e $1$.
3. L'elemento universale $(X \times Y, (p_1, p_2))$ del prefascio $Z \mapsto \operatorname{Hom}(Z, X) \times \operatorname{Hom}(Z, Y)$ su $\mathsf{Set}$. Un'applicazione $Z \to X \times Y$ è determinata dalle sue due coordinate.
:::

::: answer chk:yon-elements
1. L'arco $(1, 1_1)$. Dal vertice $(0, u)$ c'è esattamente un morfismo verso di esso, $u$, e da $(0, v)$ esattamente uno, $v$. Da sé stesso c'è solo l'identità.
2. Per ogni oggetto $(G, g)$ c'è esattamente un omomorfismo $f \colon \mathbb{Z} \to G$ con $f(1) = g$, cioè $f(n) = g^n$.
3. Per $\mathbb{Z}/4$ che agisce su sé stesso, tutti e quattro gli oggetti sono terminali. Per l'azione su $\{0, 1\}$, nessuno: lo stabilizzatore di ogni punto è $\{0, 2\}$, quindi ogni $y$ è $x \cdot g$ per due elementi $g$.
:::

::: answer chk:yon-compute
1. Cinque: le tre identità di $(0, u)$, $(0, v)$ e $(1, 1_1)$, e i morfismi $u$ e $v$ verso $(1, 1_1)$.
2. Esamina ogni applicazione $F(0) \to F(0)$ e ogni applicazione $F(1) \to F(1)$, quindi $m^m \cdot n^n$ famiglie.
:::

## Esercizi

::: solution exr:yon-abelian
Un omomorfismo $f \colon \mathbb{Z} \to A$ è determinato da $f(1)$, poiché $f(n) = n f(1)$, e ogni $a \in A$ dà l'omomorfismo $n \mapsto n a$. Quindi $f \mapsto f(1)$ è una biiezione $\operatorname{Hom}(\mathbb{Z}, A) \to A$. È naturale: per $\varphi \colon A \to B$, l'applicazione $\varphi \circ f$ va in $\varphi(f(1))$. Quindi $(\mathbb{Z}, 1)$ è un elemento universale. Lo è anche $(\mathbb{Z}, -1)$: ogni $a$ è $f(-1)$ per esattamente un $f$, cioè $f(n) = -n a$.
:::

::: solution exr:yon-products-of-sets
Sia $1 = \{\ast\}$. Un'applicazione $f \colon 1 \to X$ è determinata da $f(\ast)$, e $g \circ f$ va in $g(f(\ast))$, quindi $(1, \ast)$ è un elemento universale del funtore identità. Sia $2 = \{0, 1\}$. Un'applicazione $f \colon 2 \to X$ è determinata dalla coppia $(f(0), f(1))$, e $g \circ f$ va in $(g(f(0)), g(f(1))) = (g \times g)(f(0), f(1))$. Quindi $(2, (0, 1))$ è un elemento universale di $X \mapsto X \times X$.
:::

::: solution exr:yon-empty-presheaf
$E$ non è rappresentabile. Per ogni insieme $A$, l'insieme Hom $\operatorname{Hom}(\varnothing, A)$ ha un elemento, l'applicazione vuota, ma $E(\varnothing)$ è vuoto. Il prefascio $F$ è rappresentato da un insieme $1$ con un elemento: $\operatorname{Hom}(X, 1)$ ha esattamente un elemento per ogni $X$, e ogni applicazione $\{0\} \to \{0\}$ è l'identità, quindi le biiezioni sono naturali. L'elemento universale è $(1, 0)$.
:::

::: solution exr:yon-down-set-representable
Per la @def:yon-universal-element, $(x, \ast)$ è un elemento universale di $D$ quando, per ogni $y$ con $D(y) \ne \varnothing$, c'è esattamente un morfismo $y \to x$, e non ce n'è alcuno quando $D(y) = \varnothing$. In un insieme parzialmente ordinato c'è al massimo un morfismo $y \to x$, quindi la condizione dice: $y \in D$ esattamente quando $y \le x$. Cioè, $x \in D$, $D = \mathord{\downarrow} x$, e $x$ è l'elemento massimo di $D$. Viceversa, se $x$ è l'elemento massimo del insieme discendente $D$, allora $D = \mathord{\downarrow} x$ e $(x, \ast)$ è universale. Per la @prop:yon-universal, $D$ è rappresentabile esattamente in questo caso.
:::

::: solution exr:yon-power-units
Per la @prop:yon-ring-units, $U$ è rappresentato da $A = \mathbb{Z}[x, x^{-1}]$, con l'elemento universale $x$. Per il @cor:yon-covariant, le trasformazioni $U \Rightarrow U$ corrispondono alle unità di $A$, e l'unità $w$ dà la trasformazione che manda $u$ in $\varphi_u(w)$, dove $\varphi_u \colon A \to R$ è l'omomorfismo con $\varphi_u(x) = u$.

Le unità di $A$ sono $\pm x^n$ con $n \in \mathbb{Z}$. Scrivi un'unità come $f = x^a g$ con $g \in \mathbb{Z}[x]$ e $g(0) \ne 0$, e la sua inversa come $x^b k$ nello stesso modo. Allora $g k = x^{-a-b}$ in $\mathbb{Z}[x]$, e $g(0) k(0) \ne 0$, quindi $a + b = 0$ e $g k = 1$. Le unità di $\mathbb{Z}[x]$ sono $\pm 1$, quindi $f = \pm x^a$.

Quindi le trasformazioni sono $u \mapsto u^n$ e $u \mapsto -u^n$ per $n \in \mathbb{Z}$. Le prime sono omomorfismi di gruppi in ogni anello, poiché gli anelli sono commutativi. Le seconde non lo sono: in $\mathbb{Q}$ mandano $1$ in $-1$.
:::

::: solution exr:yon-idempotents
Sia $A = \mathbb{Z}[x]/(x^2 - x)$. Per la @prop:pring-universal, un omomorfismo $\mathbb{Z}[x] \to R$ è determinato dall'immagine $e$ di $x$, e ogni $e$ si realizza. Per la @prop:rquo-universal, si fattorizza attraverso $A$ esattamente quando manda $x^2 - x$ in $0$, cioè quando $e^2 = e$. Quindi $\varphi \mapsto \varphi(x)$ è una biiezione da $\operatorname{Hom}(A, R)$ agli idempotenti di $R$. È naturale, poiché $\psi \circ \varphi$ va in $\psi(\varphi(x))$, come nella dimostrazione della @prop:yon-ring-units.

L'omomorfismo $\mathbb{Z}[x] \to \mathbb{Z} \times \mathbb{Z}$, $p \mapsto (p(0), p(1))$, è suriettivo, poiché $a + (b - a) x$ va in $(a, b)$. Il suo nucleo è l'ideale $(x^2 - x)$: dividi $p$ per il polinomio monico $x^2 - x$ per ottenere $p = (x^2 - x) q + c + d x$. Allora $p(0) = c$ e $p(1) = c + d$, quindi entrambi si annullano esattamente quando $c = d = 0$. Il teorema di omomorfismo dà $A \cong \mathbb{Z} \times \mathbb{Z}$.
:::

::: solution exr:yon-equivalence-relations
1. Se $\sim$ è una relazione di equivalenza su $X$, allora $f(y) \sim f(y')$ è riflessiva, simmetrica e transitiva in $y$ e $y'$, quindi $Q(f)(\sim)$ è una relazione di equivalenza su $Y$. Per l'applicazione identità, $Q(1_X)(\sim) = {\sim}$. Per $g \colon Z \to Y$, sia $Q(f \circ g)(\sim)$ sia $Q(g)(Q(f)(\sim))$ mettono in relazione $z$ e $z'$ esattamente quando $f(g(z)) \sim f(g(z'))$.
2. Supponiamo che $Q \cong \operatorname{Hom}(-, A)$. Un insieme con un solo elemento ha una sola relazione di equivalenza, e $\operatorname{Hom}(\{0\}, A)$ ha $|A|$ elementi, quindi $|A| = 1$. Allora $\operatorname{Hom}(\{0, 1\}, A)$ ha un solo elemento, mentre $\{0, 1\}$ ha due relazioni di equivalenza. Questa è una contraddizione.
:::

::: solution exr:yon-down-set-meets
1. Per ogni $z$, l'enunciato $z \le x \wedge y$ equivale a $z \le x$ e $z \le y$, per la definizione di estremo inferiore. Quindi $z \in \mathord{\downarrow} (x \wedge y)$ esattamente quando $z \in \mathord{\downarrow} x \cap \mathord{\downarrow} y$.
2. $\mathord{\downarrow} 4 \cup \mathord{\downarrow} 6 = \{1, 2, 4\} \cup \{1, 2, 3, 6\} = \{1, 2, 3, 4, 6\}$, e $\mathord{\downarrow} 12$ è l'insieme di tutti e sei i divisori. L'estremo superiore di $4$ e $6$ è $12$, e l'unione non contiene $12$.
:::

::: solution exr:yon-closed-sets
Manda un'applicazione continua $\chi \colon X \to S$ in $\chi^{-1}(0)$. Questo è il complementare di $\chi^{-1}(1)$, che è aperto, quindi è chiuso. Un insieme chiuso $Z$ è $\chi^{-1}(0)$ per esattamente un $\chi$ continuo, l'applicazione $\chi_U$ della @prop:yon-sierpinski con $U = X \setminus Z$. Le biiezioni sono naturali, poiché $(\chi \circ f)^{-1}(0) = f^{-1}(\chi^{-1}(0))$. L'elemento universale è $(S, \{0\})$, il punto chiuso.

Le applicazioni $U \mapsto X \setminus U$ sono biiezioni dagli insiemi aperti agli insiemi chiusi, e formano un isomorfismo naturale, poiché $f^{-1}(X \setminus U) = Y \setminus f^{-1}(U)$ per $f \colon Y \to X$.
:::

::: solution exr:yon-covariant-power-set
L'immagine dell'immagine è l'immagine tramite il composto, $g(f(S)) = (g \circ f)(S)$, e $1_X(S) = S$, quindi $\mathcal{P}_\ast$ è un funtore. Supponiamo che $\mathcal{P}_\ast \cong \operatorname{Hom}(A, -)$. L'insieme $\mathcal{P}_\ast(\varnothing) = \{\varnothing\}$ ha un elemento, quindi $\operatorname{Hom}(A, \varnothing)$ ha un elemento, e allora $A = \varnothing$. Ma $\operatorname{Hom}(\varnothing, \{0\})$ ha un elemento, e $\mathcal{P}_\ast(\{0\})$ ne ha due. Questa è una contraddizione.
:::

::: solution exr:yon-covariant-direct
Sia $\theta(\alpha) = \alpha_X(1_X)$. Per $x \in G(X)$, sia $\alpha^x_Y(f) = G(f)(x)$ per $f \colon X \to Y$. Questa è naturale: per $g \colon Y \to Z$, $\alpha^x_Z(g \circ f) = G(g \circ f)(x) = G(g)(G(f)(x)) = G(g)(\alpha^x_Y(f))$. Allora $\theta(\alpha^x) = G(1_X)(x) = x$. Viceversa, sia $\alpha$ naturale, e $f \colon X \to Y$. Il quadrato di naturalità di $f$, applicato a $1_X$, dà $\alpha_Y(f \circ 1_X) = G(f)(\alpha_X(1_X))$, quindi $\alpha = \alpha^{\theta(\alpha)}$. Quindi $\theta$ e $x \mapsto \alpha^x$ sono biiezioni inverse.
:::

::: solution exr:yon-truth-values
1. Sia $D$ l'insieme degli $x$ con $F(x) \ne \varnothing$. Se $y \le x$ e $F(x) \ne \varnothing$, allora $F$ dà un'applicazione $F(x) \to F(y)$, quindi $F(y) \ne \varnothing$. Quindi $D$ è un insieme discendente. Il prefascio di $D$, con $\{\ast\}$ su $D$, è isomorfo a $F$, poiché le applicazioni tra insiemi con un elemento sono biiezioni e ogni loro quadrato commuta.
2. Una trasformazione richiede un'applicazione $F(x) \to G(x)$ in ogni $x$. Tale applicazione esiste esattamente quando $F(x) = \varnothing$ oppure $G(x) \ne \varnothing$, ed è unica, poiché $G(x)$ ha al massimo un elemento. Per lo stesso motivo ogni quadrato commuta. Quindi c'è una trasformazione quando $D_F \subseteq D_G$, e nessuna altrimenti.
3. Ogni $\mathsf{y}(x)$ ha al massimo un elemento in ogni insieme, e il suo insieme discendente è $\mathord{\downarrow} x$. Per il @thm:yon-embedding, $\operatorname{Hom}(x, x')$ è in biiezione con le trasformazioni $\mathsf{y}(x) \Rightarrow \mathsf{y}(x')$. Per il punto 2, un lato non è vuoto esattamente quando $x \le x'$, e l'altro esattamente quando $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$.
:::

::: solution exr:yon-frac-direct
Sia $j \colon R \to \operatorname{Frac} R$ l'applicazione $a \mapsto a/1$. La proprietà di $K$, applicata a $j$, dà $\Phi \colon K \to \operatorname{Frac} R$ con $\Phi \circ \iota = j$. Il @thm:idom-universal, applicato a $\iota$, dà $\Psi \colon \operatorname{Frac} R \to K$ con $\Psi \circ j = \iota$. Allora $\Phi \circ \Psi \circ j = j$. Anche l'identità di $\operatorname{Frac} R$ soddisfa questa proprietà, quindi l'unicità nel @thm:idom-universal, dà $\Phi \circ \Psi = 1$. Allo stesso modo $\Psi \circ \Phi \circ \iota = \iota$, e l'unicità nella proprietà di $K$ dà $\Psi \circ \Phi = 1$. Quindi $\Phi$ è un isomorfismo che manda $\iota(a)$ in $a/1$. Un qualsiasi isomorfismo di questo tipo soddisfa $\Phi \circ \iota = j$, quindi è unico.

Nella dimostrazione del @thm:yon-unique, i composti $\Phi \circ \Psi$ e $\Psi \circ \Phi$ sono nascosti in $\gamma = (\alpha^b)^{-1} \circ \alpha^a$ e nella sua inversa, e i passi di unicità sono l'iniettività di $\alpha^b_A$ e il @cor:yon-iso.
:::

::: solution exr:yon-abelian-elements
1. Gli oggetti sono le coppie $(A, a)$ di un gruppo abeliano e di un elemento. Un morfismo $(A, a) \to (B, b)$ è un omomorfismo $f$ con $f(a) = b$, e la composizione è quella degli omomorfismi.
2. Per il @thm:yon-elements, gli oggetti iniziali sono gli elementi universali. $(A, a)$ lo è esattamente quando ogni $(B, b)$ ha esattamente un $f$ con $f(a) = b$. Applicato a $(\mathbb{Z}, 1)$, questo dà un isomorfismo $A \to \mathbb{Z}$ che manda $a$ in $1$, per il @thm:yon-unique e l'@exr:yon-abelian. Quindi gli oggetti iniziali sono le coppie di un gruppo ciclico infinito e di un generatore, tra cui $(\mathbb{Z}, 1)$ e $(\mathbb{Z}, -1)$. Tra due di esse c'è esattamente un isomorfismo, l'omomorfismo che manda un generatore nell'altro.
3. Sia $(T, t)$ terminale. C'è esattamente un morfismo da $(0, 0)$, quindi $t = 0$. I morfismi $(\mathbb{Z}, 0) \to (T, 0)$ sono tutti gli omomorfismi $\mathbb{Z} \to T$, e sono $|T|$, quindi $|T| = 1$. Viceversa, un gruppo con un elemento $t$ ha esattamente un morfismo da ogni oggetto. Quindi gli oggetti terminali sono i gruppi banali con il loro unico elemento.
:::

::: solution exr:yon-ext
1. L'applicazione $q$ è suriettiva e il suo nucleo è $i(\mathbb{Z}/p)$, che ha $p$ elementi, quindi $|E| = p \cdot p$. Per il @thm:fab-structure, $E$ è $\mathbb{Z}/p^2$ oppure $\mathbb{Z}/p \times \mathbb{Z}/p$.
2. Sia $E = \mathbb{Z}/p \times \mathbb{Z}/p$. Poni $e_1 = i(1)$, e scegli $e_2$ con $q(e_2) = 1$. Allora $e_1$ ed $e_2$ sono una base di $E$ su $\mathbb{F}_p$, e l'applicazione lineare che li manda in $(1, 0)$ e $(0, 1)$ è un'equivalenza con l'estensione con $i(x) = (x, 0)$ e $q(x, y) = y$. Quindi queste estensioni formano una sola classe.

Sia $E = \mathbb{Z}/p^2$. Gli elementi di ordine $p$ sono i multipli $c p$ con $c \not\equiv 0$, quindi $i(1) = a p$ con $a \in (\mathbb{Z}/p)^{\times}$. L'applicazione $q$ è $q(1) = b$ con $b \ne 0$ in $\mathbb{Z}/p$, e il suo nucleo è $p \mathbb{Z}/p^2$, come richiesto. Un isomorfismo $E \to E$ è $x \mapsto u x$ per un'unità $u$ di $\mathbb{Z}/p^2$. È un'equivalenza da $(a, b)$ a $(a', b')$ esattamente quando $a' = u a$ e $b = u b'$ modulo $p$. Quindi il prodotto $a b$ in $(\mathbb{Z}/p)^{\times}$ non cambia, e due coppie con lo stesso prodotto sono equivalenti, con $u \equiv a'/a$. Questo dà $p - 1$ classi. Le estensioni con gruppi $E$ diversi non sono equivalenti. Quindi ci sono $1 + (p - 1) = p$ classi.
:::

::: solution exr:yon-enriched
1. Sia $M = F(\ast)$ e $m \cdot a = F(a)(m)$. Un prefascio inverte i composti, quindi $(m \cdot a) \cdot b = F(b)(F(a)(m)) = F(a b)(m) = m \cdot (a b)$, e $m \cdot 1 = m$. Ogni $F(a)$ è lineare, e $F$ è lineare in $a$, quindi l'azione è bilineare. Questo è un $A$-modulo destro. In $\operatorname{Hom}(-, \ast)$, l'applicazione di $a$ manda $h$ in $h \circ a = h a$, che è la moltiplicazione a destra.
2. Una somma e un multiplo scalare di omomorfismi di moduli sono omomorfismi di moduli, quindi formano uno spazio vettoriale, e $\varphi \mapsto \varphi(1)$ è lineare. Un omomorfismo di moduli ha $\varphi(a) = \varphi(1 \cdot a) = \varphi(1) \cdot a$, quindi è determinato da $\varphi(1)$. Ogni $m$ dà l'omomorfismo $a \mapsto m \cdot a$, che rispetta l'azione poiché $m \cdot (a b) = (m \cdot a) \cdot b$. Quindi l'applicazione è una biiezione lineare.
3. Per $M = A$, l'omomorfismo di $a$ è $\lambda_a \colon h \mapsto a h$. Allora $\lambda_a \circ \lambda_b = \lambda_{a b}$ e $\lambda_1 = 1$, quindi $a \mapsto \lambda_a$ è un isomorfismo di algebre sugli omomorfismi $A \to A$ di $A$-moduli destri.
:::

::: solution exr:yon-graph-compute
1. Per il @thm:yon-lemma, ci sono $|F(0)| = 2$ e $|F(1)| = 3$, e `Nats` trova $2$ e $3$.
2. Chiama gli archi $e_0 \colon 0 \to 1$, $e_1 \colon 1 \to 0$ ed $e_2 \colon 1 \to 1$. Un'applicazione di grafi manda ogni arco in un arco tra le immagini dei suoi estremi. Se fissa entrambi i vertici, manda ogni arco nell'unico arco con gli stessi estremi, quindi è l'identità. Se manda entrambi i vertici in $1$, manda ogni arco nel cappio $e_2$, e questa è un'applicazione di grafi. Se manda entrambi i vertici in $0$, il cappio $e_2$ non ha immagine, poiché non c'è alcun cappio in $0$. Se scambia i vertici, di nuovo $e_2$ non ha immagine. Quindi ci sono $2$ applicazioni.
3. Gli oggetti sono i $2$ vertici e i $3$ archi. I morfismi sono le $5$ identità e, per ogni arco, il morfismo $u$ dalla sua sorgente e $v$ dalla sua destinazione, quindi $5 + 6 = 11$. Nessun oggetto è terminale, come nell'@ex:yon-elements. Rimuovi gli archi $e_1$ ed $e_2$: il grafo diventa $\operatorname{Hom}(-, 1)$, e l'arco $e_0$ è terminale.
:::

::: solution exr:yon-lean-iso
L'immersione di Yoneda è pienamente fedele, quindi `preimageIso` di `Yoneda.fullyFaithful` dà l'isomorfismo:

```lean
import Mathlib.CategoryTheory.Yoneda
open CategoryTheory

example {C : Type*} [Category C] (X Y : C) (e : yoneda.obj X ≅ yoneda.obj Y) : X ≅ Y :=
  Yoneda.fullyFaithful.preimageIso e
```

Il suo morfismo $X \to Y$ è `e.hom.app (op X) (𝟙 X)`. Questo è il morfismo $h$ della dimostrazione del @cor:yon-iso, il valore in $1_X$ della trasformazione `e.hom`, per il @cor:yon-hom.
:::
