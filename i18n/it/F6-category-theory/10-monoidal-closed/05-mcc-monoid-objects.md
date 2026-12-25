---
title: Oggetti monoidi
source: content/F6-category-theory/10-monoidal-closed/05-mcc-monoid-objects.md
source_hash: "400bea91"
translator: agent
reviewed_by: ""
---

Questa sezione definisce un monoide in una categoria monoidale. Monoidi, anelli, algebre, monoidi topologici e le monadi del Capitolo 8 sono casi particolari.

## La definizione

Gli assiomi di un [[monoid|monoide]] $M$ (@def:cat-monoid) sono equazioni tra applicazioni: la moltiplicazione è un'applicazione $\mu \colon M \times M \to M$, l'unità è un'applicazione $\eta \colon 1 \to M$ e l'associatività afferma che due applicazioni $(M \times M) \times M \to M$ coincidono. Queste equazioni hanno senso in ogni categoria monoidale.

::: definition def:mcc-monoid-object (Oggetto monoide)
Sia $\mathcal{C}$ una categoria monoidale. Un **oggetto monoide** $(M, \mu, \eta)$ di $\mathcal{C}$ è un oggetto $M$ con morfismi $\mu \colon M \otimes M \to M$ e $\eta \colon I \to M$ tali che
$$ \mu \circ (\mu \otimes 1_M) = \mu \circ (1_M \otimes \mu) \circ \alpha_{M, M, M} , \qquad \mu \circ (\eta \otimes 1_M) = \lambda_M , \qquad \mu \circ (1_M \otimes \eta) = \rho_M . $$
Un morfismo di oggetti monoidi $f \colon (M, \mu, \eta) \to (N, \mu', \eta')$ è un morfismo $f \colon M \to N$ tale che $f \circ \mu = \mu' \circ (f \otimes f)$ e $f \circ \eta = \eta'$.
:::

::: lean def:mcc-monoid-object
:::

La prima equazione è la legge associativa, come mostra la @fig:mcc-monoid-object, e le altre due sono le leggi unitarie. In una categoria monoidale simmetrica, un oggetto monoide è commutativo quando $\mu \circ \sigma_{M, M} = \mu$.

::: figure fig:mcc-monoid-object {fig=f6-mcc-monoid-object width=0.95}
Il diagramma di associatività di un oggetto monoide, e l'anello $\mathbb{Z}/6$ come oggetto monoide in $(\mathsf{Ab}, \otimes, \mathbb{Z})$. A sinistra: per un oggetto monoide $M$ con moltiplicazione $\mu \colon M \otimes M \to M$, scritto $M M$ per $M \otimes M$, i due cammini da $(M M) M$ a $M$ sono uguali. L'unità $\eta \colon I \to M$ soddisfa altre due equazioni, con gli unitori. A destra: la tabella di moltiplicazione di $\mathbb{Z}/6$. L'applicazione $(a, b) \mapsto a b$ è bilineare, quindi è un omomorfismo $\mu \colon \mathbb{Z}/6 \otimes \mathbb{Z}/6 \to \mathbb{Z}/6$, e l'unità è $\eta(1) = 1$. Il programma verifica la bilinearità, l'associatività e le leggi unitarie su tutti gli elementi. Verifica inoltre che $\mathbb{Z}/6 \otimes \mathbb{Z}/6$ ha sei elementi, per la formula $\mathbb{Z}/m \otimes \mathbb{Z}/n \cong \mathbb{Z}/\gcd(m, n)$, e che il generatore $1 \otimes 1$ ha ordine $6$.
:::

::: theorem thm:mcc-monoid-objects (Oggetti monoidi in quattro categorie)
1. Gli oggetti monoidi di $(\mathsf{Set}, \times, 1)$ sono i monoidi.
2. Gli oggetti monoidi di $(\mathsf{Ab}, \otimes, \mathbb{Z})$ sono gli anelli.
3. Gli oggetti monoidi di $(\mathsf{Vect}_K, \otimes, K)$ sono le algebre su $K$.
4. Gli oggetti monoidi di $(\mathsf{Top}, \times, 1)$ sono i monoidi topologici, i monoidi con moltiplicazione continua.

In ogni caso i morfismi di oggetti monoidi sono gli omomorfismi, quelli continui nel punto 4.
:::

::: proof
1. Un morfismo $\mu \colon M \times M \to M$ è un'operazione binaria, e un morfismo $\eta \colon 1 \to M$ è un elemento $e = \eta(\ast)$. Sull'elemento $((a, b), c)$ la legge associativa della @def:mcc-monoid-object diventa $(a b) c = a (b c)$. Su $(\ast, a)$ la prima legge unitaria diventa $e a = a$, e la seconda dà $a e = a$. Quindi un oggetto monoide è un monoide. Le due condizioni su $f$ dicono $f(a b) = f(a) f(b)$ e $f(e) = e'$.
2. Per la proprietà universale del prodotto tensoriale di gruppi abeliani, un omomorfismo $\mu \colon M \otimes M \to M$ è un'applicazione biadditiva $M \times M \to M$, cioè una moltiplicazione distributiva rispetto all'addizione da entrambe le parti. Un omomorfismo $\eta \colon \mathbb{Z} \to M$ è determinato dall'elemento $1_M = \eta(1)$. La legge associativa vale sui generatori $(a \otimes b) \otimes c$ esattamente quando la moltiplicazione è associativa. La prima legge unitaria su $1 \otimes a$ diventa $1_M a = a$, e vale su tutti gli $n \otimes a$ per biadditività. Quindi gli oggetti monoidi sono gli anelli con unità, e i morfismi sono gli omomorfismi di anelli.
3. Lo stesso ragionamento con applicazioni bilineari su $K$ dà una moltiplicazione associativa su $M$ che è bilineare, con unità $1_M = \eta(1)$. Questa è un'algebra su $K$.
4. Vale il ragionamento del punto 1. Un morfismo dal punto è continuo, quindi l'unica condizione nuova è che $\mu$ sia continua.
:::

::: lean thm:mcc-monoid-objects
:::

Gli oggetti monoidi commutativi sono i monoidi commutativi, gli anelli commutativi e le algebre commutative. Poiché $\mathbb{Z}/6 \otimes \mathbb{Z}/6$ è ciclico con generatore $1 \otimes 1$, una struttura di anello sul gruppo $\mathbb{Z}/6$ è data da $k = \mu(1 \otimes 1)$, che deve essere un'unità. La @fig:mcc-monoid-object mostra il caso $k = 1$.

Un funtore monoidale lasso $(F, \varphi, \varphi_0)$ manda un oggetto monoide $(M, \mu, \eta)$ nell'oggetto monoide $(F(M), F(\mu) \circ \varphi_{M, M}, F(\eta) \circ \varphi_0)$, come si verifica sugli assiomi. Seguono tre esempi.

1. Il funtore dello spazio vettoriale libero della @prop:mcc-free-strong manda un monoide $M$ nell'algebra $K^{(M)}$ con $e_m e_n = e_{m n}$. Per un gruppo $G$ questa è l'algebra di gruppo di $G$.
2. Il funtore dimenticante $\mathsf{Vect}_K \to \mathsf{Set}$ manda un'algebra su $K$ nel suo monoide moltiplicativo.
3. Il funtore monoidale forte $M \mapsto M \times -$ della @sec:mcc-coherence manda un monoide $M$ in un oggetto monoide negli endofuntori di $\mathsf{Set}$, una monade.

## Le monadi come oggetti monoidi

Gli endofuntori $[\mathcal{C}, \mathcal{C}]$ con $F \otimes G = F \circ G$ formano una categoria monoidale stretta (@sec:mcc-monoidal). Un oggetto monoide in questa categoria è un funtore $T \colon \mathcal{C} \to \mathcal{C}$ con trasformazioni naturali $\mu \colon T \circ T \Rightarrow T$ e $\eta \colon 1_{\mathcal{C}} \Rightarrow T$.

::: theorem thm:mcc-endofunctor-monads (Le monadi sono oggetti monoidi)
Sia $\mathcal{C}$ una categoria. Una terna $(T, \eta, \mu)$ è una monade su $\mathcal{C}$ (@def:mnd-monad) esattamente quando $(T, \mu, \eta)$ è un oggetto monoide di $([\mathcal{C}, \mathcal{C}], \circ, 1_{\mathcal{C}})$.
:::

::: proof
La categoria monoidale è stretta, quindi $\alpha$, $\lambda$ e $\rho$ sono identità. Il prodotto dei morfismi è la composizione orizzontale, con $(\theta \ast \psi)_X = F'(\psi_X) \circ \theta_{G(X)}$ per $\theta \colon F \Rightarrow F'$ e $\psi \colon G \Rightarrow G'$ (@def:fnt-horizontal). Quindi
$$ (\mu \otimes 1_T)_X = T(1_{T(X)}) \circ \mu_{T(X)} = \mu_{T(X)} , \qquad (1_T \otimes \mu)_X = T(\mu_X) . $$
 Allo stesso modo $(\eta \otimes 1_T)_X = \eta_{T(X)}$ e $(1_T \otimes \eta)_X = T(\eta_X)$. Nell'oggetto $X$ le tre equazioni della @def:mcc-monoid-object diventano
$$ \mu_X \circ \mu_{T(X)} = \mu_X \circ T(\mu_X) , \qquad \mu_X \circ \eta_{T(X)} = 1_{T(X)} , \qquad \mu_X \circ T(\eta_X) = 1_{T(X)} , $$
e queste sono le leggi della @def:mnd-monad. Due trasformazioni naturali sono uguali quando le loro componenti sono uguali, quindi i due insiemi di condizioni coincidono.
:::

::: lean thm:mcc-endofunctor-monads
:::

Questo è il significato dell'espressione «una monade è un monoide nella categoria degli endofuntori». La @fig:mcc-endofunctors illustra la legge associativa per la monade $T = M \times -$ di un monoide $M$, che è il terzo esempio qui sopra. La sua moltiplicazione è $\mu_X(m, (n, x)) = (m n, x)$ e la sua unità è $\eta_X(x) = (e, x)$.

::: figure fig:mcc-endofunctors {fig=f6-mcc-endofunctors width=0.95}
Una monade è un oggetto monoide negli endofuntori con la composizione, qui per la monade $T = M \times -$ di un monoide $M$. A sinistra: l'associatività di $\mu \colon T T \to T$ come oggetto monoide, dove $T T$ è la composizione $T \circ T$. Il morfismo $\mu \otimes 1_T$ è la composizione orizzontale $\mu T$, e $1_T \otimes \mu$ è $T \mu$. A destra: la monade $T = M \times -$ su $\mathsf{Set}$ per $M = \mathbb{Z}/3$ con l'addizione, sull'insieme $X = \{a, b\}$. L'elemento $(1, (2, (0, a)))$ di $T T T(X)$ va in $(0, a)$ lungo entrambi i cammini. Il programma verifica entrambi i cammini su tutti i $54$ elementi di $T T T(X)$, e le leggi unitarie con $\eta(x) = (0, x)$. Esamina inoltre tutte le $3^9$ operazioni binarie su $\{0, 1, 2\}$. Le leggi della monade valgono per esattamente $11$ di esse, le operazioni associative con $0$ come unità.
:::

L'ultimo controllo della figura mostra il viceversa in un caso piccolo. La monade delle liste del Capitolo 8 è anch'essa un oggetto monoide, la cui moltiplicazione appiattisce una lista di liste.

::: check chk:mcc-monoid-objects
1. Trova tutti gli oggetti monoidi di $(\mathsf{Set}, \times, 1)$ il cui oggetto è un insieme con due elementi, a meno di isomorfismo.
2. Scrivi l'algebra $K^{(M)}$ per il monoide $M = \{1, x\}$ con $x^2 = 1$, e trova la sua moltiplicazione sulla base.
3. Per la monade $T = M \times -$ con $M = \mathbb{Z}/3$, calcola $\mu_X \circ T(\mu_X)$ sull'elemento $(2, (2, (1, b)))$.
:::
