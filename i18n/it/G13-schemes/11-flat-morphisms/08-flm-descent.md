---
title: Discesa
source: content/G13-schemes/11-flat-morphisms/08-flm-descent.md
source_hash: "e5abf175"
translator: agent
reviewed_by: ""
---

## Incollamento con un anello

Siano $f_1, \dots, f_r$ generatori dell'ideale unità di un anello $A$. Un modulo su $A$ si può ottenere incollando moduli $N_i$ sugli anelli $A_{f_i}$, perché i fasci si possono incollare. I dati sono isomorfismi sugli anelli $A_{f_if_j}$, e la condizione è sugli anelli $A_{f_if_jf_l}$. Metti tutto questo in un unico anello: sia $B = \prod_i A_{f_i}$ e $N = \prod_i N_i$. L'applicazione $A \to B$ è fedelmente piatta, perché $\coprod_i D(f_i) \to \operatorname{Spec} A$ è piatto e suriettivo (@thm:flt-faithful). Inoltre
$$ B \otimes_A B = \prod_{i, j} A_{f_if_j}, \qquad B \otimes_A B \otimes_A B = \prod_{i, j, l} A_{f_if_jf_l} . $$
Puoi fare lo stesso per *ogni* applicazione fedelmente piatta $A \to B$, per esempio per $\mathbb{R} \to \mathbb{C}$? Qui $\operatorname{Spec} \mathbb{R}$ è un punto, e non c'è nulla da incollare nella topologia di Zariski.

In questa sezione $A \to B$ è un omomorfismo di anelli, e tutti i prodotti tensoriali sono su $A$. Scrivi $B^{\otimes n}$ per $B \otimes \dots \otimes B$ con $n$ fattori.

## Il complesso di Amitsur

Sia $M$ un $A$-modulo. Per $0 \le i \le n$ sia $e_i : M \otimes B^{\otimes n} \to M \otimes B^{\otimes (n + 1)}$ l'applicazione che inserisce un $1$ dopo i primi $i$ fattori di $B$:
$$ e_i(m \otimes b_1 \otimes \dots \otimes b_n) = m \otimes b_1 \otimes \dots \otimes b_i \otimes 1 \otimes b_{i + 1} \otimes \dots \otimes b_n . $$
Sia $d = \sum_{i = 0}^{n} (-1)^ie_i$. Si ha $e_je_i = e_ie_{j - 1}$ per $i < j$, quindi i termini di $d \circ d$ si cancellano a coppie, e $d \circ d = 0$. La successione
$$ 0 \to M \xrightarrow{d} M \otimes B \xrightarrow{d} M \otimes B \otimes B \xrightarrow{d} \cdots $$ {#eq:flm-amitsur}
è il **complesso di Amitsur** di $M$ per $A \to B$. Le sue prime due applicazioni sono $m \mapsto m \otimes 1$ e $m \otimes b \mapsto m \otimes 1 \otimes b - m \otimes b \otimes 1$.

::: theorem thm:flm-amitsur (Il complesso di Amitsur è esatto) {lean="none: Mathlib has no Amitsur complex"}
Sia $A \to B$ fedelmente piatto e $M$ un $A$-modulo. Allora la successione @eq:flm-amitsur è esatta.
:::

::: proof
*Primo caso: esiste un omomorfismo $\sigma : B \to A$ di $A$-algebre.* Per $n \ge 0$ definisci
$$ h : M \otimes B^{\otimes (n + 1)} \to M \otimes B^{\otimes n}, \qquad h(m \otimes b_1 \otimes \dots \otimes b_{n + 1}) = \sigma(b_1)m \otimes b_2 \otimes \dots \otimes b_{n + 1} . $$
Allora $he_0 = \operatorname{id}$ e $he_i = e_{i - 1}h$ per $i \ge 1$. Su $M$ questo dà $hd = \operatorname{id}$. Su $M \otimes B^{\otimes n}$ con $n \ge 1$ dà
$$ hd = \operatorname{id} + \sum_{i = 1}^{n} (-1)^ie_{i - 1}h = \operatorname{id} - dh . $$
Se $dx = 0$, allora $x = d(hx)$. Quindi la successione è esatta.

*Caso generale.* Una successione di $A$-moduli è esatta se è esatta dopo $\otimes_A B$, perché $B$ è fedelmente piatto (@prop:flt-faithful-module). Scrivi $A' = B$, $B' = B \otimes_A A'$ e $M' = M \otimes_A A'$. Il complesso di Amitsur di $M$, tensorizzato con $A'$, è il complesso di Amitsur di $M'$ per $A' \to B'$, $a' \mapsto 1 \otimes a'$. Questa applicazione ha la sezione $B' \to A'$, $b \otimes a' \mapsto ba'$. Quindi vale il primo caso.
:::

In particolare $m \mapsto m \otimes 1$ è iniettiva. Un elemento $x \in M \otimes B$ proviene da $M$ esattamente quando le sue due immagini in $M \otimes B \otimes B$ sono uguali. Per $B = \prod_i A_{f_i}$ questa è la condizione di fascio per $\widetilde{M}$.

## Dati di discesa

Quando un $B$-modulo proviene da $A$? Per un $B$-modulo $N$ i due moduli $N \otimes B$ e $B \otimes N$ su $B \otimes B$ sono i pullback di $N$ lungo le due proiezioni di $\operatorname{Spec} B \times_{\operatorname{Spec} A} \operatorname{Spec} B$. Se $N = M \otimes B$, allora sono tutti e due il pullback di $M$, quindi sono isomorfi in modo naturale.

::: definition def:flm-descent-datum (Dato di discesa) {lean="none: the definition is left to a later pass, with the results that use it"}
Sia $N$ un $B$-modulo e $\varphi : N \otimes B \to B \otimes N$ un isomorfismo di $B \otimes B$-moduli. Esso dà tre isomorfismi di $B \otimes B \otimes B$-moduli
$$ \varphi_{12} = \varphi \otimes \operatorname{id} : N \otimes B \otimes B \to B \otimes N \otimes B, \qquad \varphi_{23} = \operatorname{id} \otimes \varphi : B \otimes N \otimes B \to B \otimes B \otimes N $$
e $\varphi_{13} : N \otimes B \otimes B \to B \otimes B \otimes N$, dove $\varphi$ agisce sui fattori esterni: se $\varphi(n \otimes c) = \sum_i b_i \otimes n_i$, allora $\varphi_{13}(n \otimes b \otimes c) = \sum_i b_i \otimes b \otimes n_i$. Se
$$ \varphi_{13} = \varphi_{23} \circ \varphi_{12} , $$ {#eq:flm-cocycle}
allora $\varphi$ è un **dato di discesa** su $N$. Un'applicazione $B$-lineare $g : N \to N'$ è *compatibile* con i dati di discesa $\varphi$ e $\varphi'$ se $\varphi' \circ (g \otimes \operatorname{id}) = (\operatorname{id} \otimes g) \circ \varphi$.
:::

La condizione @eq:flm-cocycle è la condizione di cociclo per l'incollamento (@fig:flm-descent). Per un $A$-modulo $M$ il modulo $M \otimes B$ ha il *dato di discesa canonico*
$$ \varphi_M\bigl((m \otimes b) \otimes b'\bigr) = b \otimes (m \otimes b') . $$ {#eq:flm-canonical}
I due membri dell'@eq:flm-cocycle mandano $(m \otimes b) \otimes b' \otimes b''$ in $b \otimes b' \otimes (m \otimes b'')$.

::: figure fig:flm-descent {fig=g13-flm-descent width=0.95}
Discesa per $A \to B$. In basso: gli anelli e le applicazioni che inseriscono un $1$. In alto: un modulo $N$ su $B$, i suoi due pullback a $B \otimes B$ con l'isomorfismo $\varphi$, e i suoi tre pullback a $B \otimes B \otimes B$. Il triangolo deve commutare. Allora $N$ proviene da un modulo $M$ su $A$.
:::

::: theorem thm:flm-descent (Discesa fedelmente piatta per i moduli) {lean="none: the proof needs the exactness of the Amitsur complex, which this library has not stated yet"}
Sia $A \to B$ fedelmente piatto.

1. Per $A$-moduli $M$ e $M'$ l'applicazione $f \mapsto f \otimes \operatorname{id}$ è una biiezione da $\operatorname{Hom}_A(M, M')$ alle applicazioni $B$-lineari $M \otimes B \to M' \otimes B$ compatibili con i dati di discesa canonici.
2. Sia $\varphi$ un dato di discesa sul $B$-modulo $N$, e sia
$$ M = \{ n \in N : \varphi(n \otimes 1) = 1 \otimes n \} . $$ {#eq:flm-descended}
Allora $M$ è un $A$-sottomodulo di $N$, e $\lambda : M \otimes B \to N$, $m \otimes b \mapsto bm$, è un isomorfismo compatibile con $\varphi_M$ e $\varphi$.
:::

::: proof
*Parte 1.* Poiché $M' \to M' \otimes B$ è iniettiva, $f$ è determinata da $f \otimes \operatorname{id}$. Sia $g$ compatibile, $m \in M$ e $g(m \otimes 1) = \sum_i m_i \otimes b_i$. La condizione per l'elemento $(m \otimes 1) \otimes 1$ è $\sum_i b_i \otimes (m_i \otimes 1) = \sum_i 1 \otimes (m_i \otimes b_i)$ in $B \otimes (M' \otimes B)$. Quindi $\sum_i m_i \otimes b_i \otimes 1 = \sum_i m_i \otimes 1 \otimes b_i$. Per il @thm:flm-amitsur esiste un unico $f(m) \in M'$ con $g(m \otimes 1) = f(m) \otimes 1$. L'applicazione $f$ è $A$-lineare, perché lo è $g$. Le applicazioni $B$-lineari $g$ e $f \otimes \operatorname{id}$ coincidono su tutti gli $m \otimes 1$, quindi sono uguali.

*Parte 2.* L'applicazione $\delta : N \to B \otimes N$, $\delta(n) = 1 \otimes n - \varphi(n \otimes 1)$, è $A$-lineare con nucleo $M$. Considera il diagramma con le righe
$$ 0 \to M \otimes B \to N \otimes B \xrightarrow{\delta \otimes \operatorname{id}} B \otimes N \otimes B , $$
$$ 0 \to N \xrightarrow{\iota} B \otimes N \xrightarrow{\partial} B \otimes B \otimes N , $$
dove $\iota(n) = 1 \otimes n$ e $\partial(b \otimes n) = 1 \otimes b \otimes n - b \otimes 1 \otimes n$. La prima riga è esatta, perché $B$ è piatto su $A$. La seconda riga è l'inizio del complesso di Amitsur dell'$A$-modulo $N$, con i fattori in un ordine diverso e un segno diverso. Quindi anche questa è esatta. Le applicazioni verticali dalla prima riga alla seconda sono $\lambda$, $\varphi$ e $\varphi_{23}$.

Il quadrato sinistro commuta: $\varphi(m \otimes b) = (1 \otimes b)\varphi(m \otimes 1) = 1 \otimes bm = \iota(\lambda(m \otimes b))$. Per il quadrato destro sia $\varphi(n \otimes c) = \sum_i b_i \otimes n_i$. Allora
$$ \varphi_{23}(1 \otimes n \otimes c) = \sum_i 1 \otimes b_i \otimes n_i, \qquad \varphi_{23}\bigl(\varphi(n \otimes 1) \otimes c\bigr) = \varphi_{23}\varphi_{12}(n \otimes 1 \otimes c) = \sum_i b_i \otimes 1 \otimes n_i , $$
dove l'ultima uguaglianza è la condizione di cociclo. La differenza è $\partial(\varphi(n \otimes c))$. Quindi il quadrato destro commuta.

Le applicazioni $\varphi$ e $\varphi_{23}$ sono biiettive. Quindi $\varphi$ dà una biiezione dal nucleo di $\delta \otimes \operatorname{id}$ al nucleo di $\partial$. Per il quadrato sinistro $\lambda$ è biiettiva. Infine
$$ \varphi\bigl(\lambda(m \otimes b) \otimes b'\bigr) = (b \otimes b')\varphi(m \otimes 1) = b \otimes b'm = (\operatorname{id} \otimes \lambda)\bigl(\varphi_M((m \otimes b) \otimes b')\bigr) , $$
quindi $\lambda$ è compatibile con i dati di discesa.
:::

Questa è la **discesa fedelmente piatta**: i moduli su $A$ sono gli stessi dei moduli su $B$ con un dato di discesa. La condizione di cociclo è necessaria, come mostra il caso $B = A$. In questo caso $\varphi$ è un automorfismo di $N$, e l'@eq:flm-cocycle dice $\varphi = \varphi^2$, quindi $\varphi = \operatorname{id}$. Per $\varphi = -\operatorname{id}$ su $N = \mathbb{Z}$ ottieni $M = 0$, e $\lambda$ non è un isomorfismo.

## Discesa per gli schemi

Se $N$ è una $B$-algebra e $\varphi$ un isomorfismo di anelli, allora $M$ è un sottoanello di $N$, e $\lambda$ è un isomorfismo di $B$-algebre. Quindi uno schema affine su $\operatorname{Spec} B$ con un dato di discesa proviene da uno e un solo schema affine su $\operatorname{Spec} A$. Allo stesso modo i fasci quasicoerenti discendono lungo ogni morfismo fedelmente piatto e quasicompatto. Questo resta qui senza dimostrazione [@grothendieck1971, Exposé VIII, Théorème 1.1]. Per schemi generali un dato di discesa può non provenire da uno schema sulla base; vedi [@gortzwedhorn2010, Capitolo 14].

Anche le proprietà discendono. Se un morfismo ha una buona proprietà dopo un cambio di base fedelmente piatto, spesso l'ha anche prima. Per «isomorfismo» e «finito» vedi l'@exr:flm-isomorphism e l'@exr:flm-finite.

::: check chk:flm-descent
1. Sia $x \in L$ per un'estensione $L/K$, e supponi che $x \otimes 1 = 1 \otimes x$ in $L \otimes_K L$. Dimostra che $x \in K$.
2. L'applicazione $\mathbb{Z} \to \mathbb{Q}$ è piatta. Per quali moduli $M$ l'applicazione $M \to M \otimes \mathbb{Q}$ non è iniettiva? In quale punto non funziona la dimostrazione del @thm:flm-amitsur?
3. Sia $B = A \times A$. Che cos'è un $B$-modulo, e che cos'è un dato di discesa su di esso?
4. Sia $\varphi$ un dato di discesa su $N$, e sia $\psi : N \to N$ il suo pullback lungo la moltiplicazione $B \otimes B \to B$. Dimostra che $\psi = \operatorname{id}$.
:::
