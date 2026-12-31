---
title: Differenziali di un'algebra
source: content/G13-schemes/10-smooth-morphisms/02-smo-kaehler.md
source_hash: "79445ee9"
translator: agent
reviewed_by: ""
---

## Le derivazioni e quella universale

Sia $A \to B$ un omomorfismo di anelli e $M$ un $B$-modulo. Una *$A$-derivazione* $D : B \to M$ è un'applicazione additiva tale che $D(bb') = b\,D(b') + b'D(b)$ per ogni $b, b' \in B$, e $D(a) = 0$ per le immagini $a$ degli elementi di $A$. La regola del prodotto mostra che $D$ è $A$-lineare. Le $A$-derivazioni formano un $B$-modulo $\operatorname{Der}_A(B, M)$. Vogliamo una derivazione da cui si ottengono tutte le altre.

::: definition def:smo-kaehler (Differenziali)
Sia $A \to B$ un omomorfismo di anelli. Il **modulo dei differenziali di Kähler** $\Omega_{B/A}$ è il $B$-modulo con un generatore $db$ per ogni $b \in B$, e con le relazioni
$$ d(b + b') = db + db', \qquad d(bb') = b\,db' + b'\,db, \qquad da = 0 $$ {#eq:smo-relations}
per $b, b' \in B$ e per tutte le immagini $a$ degli elementi di $A$. L'applicazione $d : B \to \Omega_{B/A}$ è una $A$-derivazione.
:::

::: lean def:smo-kaehler
:::

Un'applicazione lineare su $\Omega_{B/A}$ è una scelta dei valori dei $db$ che soddisfa le relazioni. Quindi per ogni $B$-modulo $M$ abbiamo una biiezione
$$ \operatorname{Hom}_B(\Omega_{B/A}, M) \to \operatorname{Der}_A(B, M), \qquad h \mapsto h \circ d . $$ {#eq:smo-universal}
Ogni derivazione passa in un unico modo attraverso $d$ (@fig:smo-kaehler). G7 dà un'altra definizione per una curva con campo delle funzioni $K$: un differenziale è una forma lineare sulle derivazioni di $K$ (G7, @def:cdiv-differential). Per l'@eq:smo-universal con $M = K$ le derivazioni sono lo spazio duale di $\Omega_{K/k}$. Questo spazio ha dimensione finita, quindi è il proprio biduale. Quindi le due nozioni coincidono, e $df$ è la stessa cosa.

::: figure fig:smo-kaehler {fig=g13-smo-kaehler width=0.75}
Una derivazione $D$ da $B$ a un modulo $M$ passa attraverso la derivazione universale $d$. L'applicazione lineare $h$ manda $db$ in $D(b)$, ed è l'unica che lo fa.
:::

::: proposition prop:smo-jacobian (Differenziali da equazioni) {lean="none: this library has not stated the Jacobian criterion for the quotient by the relations yet"}
Sia $P = A[x_i : i \in I]$ un anello di polinomi in un insieme qualsiasi di variabili, e sia $B = P/(f_j : j \in J)$. Allora $\Omega_{P/A}$ è libero con base $(dx_i)_{i \in I}$. Il $B$-modulo $\Omega_{B/A}$ è generato dai $dx_i$ con le relazioni
$$ \sum_i \frac{\partial f_j}{\partial x_i}\,dx_i = 0 \qquad (j \in J) . $$ {#eq:smo-jacobian}
Quindi per un numero finito di variabili ed equazioni, $\Omega_{B/A}$ è il conucleo della *matrice jacobiana* $(\partial f_j/\partial x_i)$, con una colonna per ogni equazione.
:::

::: proof
Sia $N$ il $B$-modulo con generatori $e_i$ e le relazioni $\sum_i (\partial f_j/\partial x_i)e_i = 0$. L'applicazione $D : P \to N$, $f \mapsto \sum_i (\partial f/\partial x_i)e_i$, è una $A$-derivazione. Soddisfa $D(gf_j) = g\,D(f_j) + f_jD(g) = 0$, poiché $f_j = 0$ in $B$ e $D(f_j) = 0$ per le relazioni di $N$. Quindi induce una $A$-derivazione $D : B \to N$ con $D(x_i) = e_i$. Per l'@eq:smo-universal esiste un'applicazione lineare $h : \Omega_{B/A} \to N$ con $h(dx_i) = e_i$.

Nell'altro verso manda $e_i$ in $dx_i$. Questo rispetta le relazioni, perché le regole dell'@eq:smo-relations danno $\sum_i (\partial f_j/\partial x_i)dx_i = d(f_j(x)) = 0$ in $\Omega_{B/A}$. Le due applicazioni sono inverse l'una dell'altra, perché i $dx_i$ generano $\Omega_{B/A}$. Per $J = \varnothing$ ottieni l'affermazione su $P$.
:::

Ogni $A$-algebra ha una presentazione di questo tipo, quindi la proposizione calcola tutti i moduli dei differenziali.

::: example ex:smo-node-cusp (Il nodo e la cuspide)
Sia $k$ un campo. Per il nodo $B = k[x, y]/(xy)$ il modulo $\Omega_{B/k}$ ha generatori $dx$, $dy$ e la relazione $y\,dx + x\,dy = 0$. Per la cuspide $B = k[x, y]/(y^2 - x^3)$ la relazione è $2y\,dy = 3x^2dx$. Nei due casi la matrice è $0$ nell'origine. Quindi lì la fibra di $\Omega_{B/k}$ ha dimensione $2$, per l'@eq:qcoh-rank-matrix.

In ogni altro punto del nodo, $x$ o $y$ è diverso da $0$, e la dimensione è $1$. In un altro punto della cuspide, $x$ e $y$ sono tutti e due diversi da $0$. In ogni caratteristica almeno uno dei numeri $2$ e $3$ è invertibile, quindi la dimensione è di nuovo $1$ (@fig:smo-cusp).
:::

::: figure fig:smo-cusp {fig=g13-smo-cusp width=0.75}
La dimensione della fibra dei differenziali nei punti della cuspide $y^2 = x^3$. È $1$ nei punti lisci e $2$ nell'origine. La figura a destra la mostra in funzione del parametro $t$ del punto $(t^2, t^3)$.
:::

::: example ex:smo-gaussian (I numeri interi gaussiani)
Per $\mathbb{Z}[i] = \mathbb{Z}[x]/(x^2 + 1)$ su $\mathbb{Z}$ c'è un generatore $di$ e la relazione $2i\,di = 0$. Poiché $i$ è invertibile, $\Omega_{\mathbb{Z}[i]/\mathbb{Z}} \cong \mathbb{Z}[i]/(2)$. Ha quattro elementi, e il suo supporto è il punto $(1 + i)$ sopra $2$. Questo è il primo per cui $x^2 + 1$ ha una radice doppia.
:::

## L'ideale della diagonale

C'è una seconda costruzione, che funziona sugli schemi. Due copie di $B$ danno le funzioni $b \otimes 1$ e $1 \otimes b$ su $\operatorname{Spec} B \times_{\operatorname{Spec} A}\operatorname{Spec} B$. La loro differenza è la variazione di $b$ dal primo punto al secondo. Il differenziale $db$ è questa variazione, a meno di termini del secondo ordine.

::: proposition prop:smo-diagonal (Differenziali dalla diagonale)
Sia $I$ il nucleo della moltiplicazione $B \otimes_A B \to B$. Allora $I/I^2$ è un $B$-modulo, e
$$ \Omega_{B/A} \to I/I^2, \qquad db \mapsto 1 \otimes b - b \otimes 1 $$ {#eq:smo-diagonal}
è un isomorfismo.
:::

::: proof
Poni $\delta(b) = 1 \otimes b - b \otimes 1 \in I$. Il modulo $I/I^2$ è un modulo su $(B \otimes_A B)/I = B$. Quindi $b \otimes 1$ e $1 \otimes b$ vi agiscono nello stesso modo, come $b$. La formula
$$ \delta(bb') = (1 \otimes b)\,\delta(b') + (b' \otimes 1)\,\delta(b) $$
mostra che $\delta : B \to I/I^2$ è una $A$-derivazione. Essa dà l'applicazione lineare dell'@eq:smo-diagonal. Se $\sum b_i \otimes c_i \in I$, allora $\sum b_ic_i = 0$, quindi questo elemento è $\sum (b_i \otimes 1)\,\delta(c_i)$. Quindi l'applicazione è suriettiva.

Per l'inversa, sia $B \oplus \Omega$ con $\Omega = \Omega_{B/A}$ l'anello con prodotto $(b, \omega)(b', \omega') = (bb', b\omega' + b'\omega)$. L'applicazione $b \otimes c \mapsto (bc, b\,dc)$ è un omomorfismo di anelli $B \otimes_A B \to B \oplus \Omega$. Manda $I$ in $0 \oplus \Omega$ e quindi $I^2$ in $0$. Ottieni un'applicazione lineare $I/I^2 \to \Omega$ con $\delta(b) \mapsto db$. È inversa dell'@eq:smo-diagonal, perché i $\delta(b)$ generano $I/I^2$ e i $db$ generano $\Omega$.
:::

::: lean prop:smo-diagonal
:::

L'anello in questa dimostrazione è utile in generale. Per un omomorfismo $B \to C$ e un $C$-modulo $M$, sia $C \oplus M$ l'anello con $(c, m)(c', m') = (cc', cm' + c'm)$. Per $M = C$ si ha $C[\varepsilon]$. Un'applicazione $b \mapsto (b, D(b))$ da $B$ a $C \oplus M$ è un omomorfismo di $A$-algebre esattamente quando $D$ è una $A$-derivazione. Quindi una derivazione è un vettore tangente, con valori in un modulo.

::: check chk:smo-kaehler
1. Calcola $\Omega_{B/A}$ per $B = A/I$ e per $B = A[x]/(x^2 - x)$.
2. In $\Omega_{B/k}$ per il nodo, trova un elemento $\omega \neq 0$ tale che $x\omega = 0$ e $y\omega = 0$.
3. Sia $k$ di caratteristica $p$. Dimostra che $d(b^p) = 0$ per ogni $b$ in una $k$-algebra $B$.
4. Scrivi $\delta(b)$ per $b = x^2$ in $k[x] \otimes_k k[x] = k[x, y]$, e riducilo modulo $(y - x)^2$.
:::
