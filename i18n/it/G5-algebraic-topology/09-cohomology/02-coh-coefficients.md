---
title: Prodotti tensoriali e coefficienti
source: content/G5-algebraic-topology/09-cohomology/02-coh-coefficients.md
source_hash: "224cd29e"
translator: agent
reviewed_by: ""
---

Questa sezione definisce il prodotto tensoriale di gruppi abeliani e l'omologia a coefficienti, e calcola $H_n(\mathbb{R}P^2; \mathbb{Z}/2)$.

## Il prodotto tensoriale di gruppi abeliani

Come in A2 (@def:tp-bilinear), un'applicazione $\beta \colon A \times B \to C$ di gruppi abeliani è *bilineare* se è un omomorfismo in ogni variabile quando l'altra è fissata.

::: definition def:coh-tensor (Prodotto tensoriale di gruppi abeliani)
Siano $A$ e $B$ gruppi abeliani. Sia $F$ il gruppo abeliano libero con base formata dalle coppie $(a, b) \in A \times B$, e sia $R \subseteq F$ il sottogruppo generato dagli elementi
$$ (a + a', b) - (a, b) - (a', b) , \qquad (a, b + b') - (a, b) - (a, b') . $$
Il prodotto tensoriale di $A$ e $B$ è $A \otimes B = F / R$. La classe di $(a, b)$ si scrive $a \otimes b$.
:::

Questo è il **prodotto tensoriale di gruppi abeliani**. È la costruzione di A2 (@def:tp-tensor-product) con $\mathbb{Z}$ al posto del campo. L'applicazione $(a, b) \mapsto a \otimes b$ è bilineare, per la scelta di $R$. Ogni elemento di $A \otimes B$ è una somma finita $\sum_i a_i \otimes b_i$, e $(n a) \otimes b = n (a \otimes b) = a \otimes (n b)$ per ogni intero $n$. In particolare $0 \otimes b = a \otimes 0 = 0$.

Come in A2 (@thm:tp-universal), per ogni applicazione bilineare $\beta \colon A \times B \to C$ esiste un unico omomorfismo $\bar{\beta} \colon A \otimes B \to C$ tale che $\bar{\beta}(a \otimes b) = \beta(a, b)$. Per omomorfismi $f \colon A \to A'$ e $g \colon B \to B'$ ottieni l'applicazione $f \otimes g \colon A \otimes B \to A' \otimes B'$ con $a \otimes b \mapsto f(a) \otimes g(b)$.

::: lemma lem:coh-tensor-rules (Regole per i prodotti tensoriali)
Siano $A$, $A'$ e $B$ gruppi abeliani e $n \ge 1$.

1. $\mathbb{Z} \otimes B \cong B$, con $k \otimes b \mapsto k b$.
2. $(A \oplus A') \otimes B \cong (A \otimes B) \oplus (A' \otimes B)$, e lo stesso vale per una somma diretta di qualsiasi famiglia di gruppi.
3. $\mathbb{Z}/n \otimes B \cong B / n B$, con $[k] \otimes b \mapsto k b + n B$.
4. $A \otimes B \cong B \otimes A$, con $a \otimes b \mapsto b \otimes a$.
:::

::: proof
1. L'applicazione $(k, b) \mapsto k b$ è bilineare, quindi induce $\mu \colon \mathbb{Z} \otimes B \to B$. L'applicazione $b \mapsto 1 \otimes b$ è un omomorfismo $B \to \mathbb{Z} \otimes B$. Le due composizioni sono identità: $\mu(1 \otimes b) = b$, e $k \otimes b = 1 \otimes k b$ per ogni generatore.
2. L'applicazione bilineare $((a, a'), b) \mapsto (a \otimes b, a' \otimes b)$ induce un'applicazione verso il secondo membro. Le applicazioni $A \otimes B \to (A \oplus A') \otimes B$ e $A' \otimes B \to (A \oplus A') \otimes B$ indotte dalle inclusioni danno un'applicazione inversa. Tutte e due le composizioni fissano i generatori. Per una famiglia $(A_i)$, un elemento di $\bigoplus_i A_i$ ha solo un numero finito di componenti non nulle, e la stessa dimostrazione funziona.
3. L'applicazione $([k], b) \mapsto k b + n B$ è ben definita, poiché $k$ e $k + n$ danno valori che differiscono di $n b \in n B$. È bilineare, quindi induce un'applicazione $\mathbb{Z}/n \otimes B \to B / n B$. L'applicazione $b \mapsto [1] \otimes b$ annulla $n B$, poiché $[1] \otimes n b = [n] \otimes b = 0$. Quindi induce un'applicazione inversa, e tutte e due le composizioni fissano i generatori.
4. L'applicazione $(a, b) \mapsto b \otimes a$ è bilineare, e lo è anche quella inversa.
:::

Il prodotto tensoriale di due gruppi abeliani finitamente generati si riduce quindi ai prodotti dei loro fattori ciclici (@thm:fab-structure). Per la regola 3, $\mathbb{Z}/m \otimes \mathbb{Z}/n \cong (\mathbb{Z}/n) / m (\mathbb{Z}/n) \cong \mathbb{Z}/d$ con $d = \gcd(m, n)$. Inoltre $\mathbb{Q} \otimes \mathbb{Z}/n = 0$, poiché $\mathbb{Q} = n \mathbb{Q}$, e $\mathbb{Z}^m \otimes \mathbb{Z}^k \cong \mathbb{Z}^{m k}$ per le regole 1 e 2.

Il prodotto tensoriale non conserva le applicazioni iniettive. La moltiplicazione per $2$ su $\mathbb{Z}$ è iniettiva, ma dopo il prodotto con $\mathbb{Z}/2$ diventa la moltiplicazione per $2$ su $\mathbb{Z}/2$, cioè l'applicazione nulla. Conserva però l'altra metà dell'esattezza.

::: lemma lem:coh-right-exact (Il prodotto tensoriale è esatto a destra)
Sia esatta la successione $A' \xrightarrow{i} A \xrightarrow{j} A'' \to 0$, e sia $B$ un gruppo abeliano. Allora la successione $A' \otimes B \xrightarrow{i \otimes 1} A \otimes B \xrightarrow{j \otimes 1} A'' \otimes B \to 0$ è esatta. Se $0 \to A' \to A \to A'' \to 0$ è una successione esatta che si spezza, lo è anche $0 \to A' \otimes B \to A \otimes B \to A'' \otimes B \to 0$.
:::

::: proof
L'applicazione $j \otimes 1$ è suriettiva, poiché $a'' \otimes b = j(a) \otimes b$ quando $j(a) = a''$. Inoltre $(j \otimes 1)(i \otimes 1) = j i \otimes 1 = 0$. Sia $Q$ il quoziente di $A \otimes B$ per l'immagine di $i \otimes 1$, così che $j \otimes 1$ induca un'applicazione $\bar{j} \colon Q \to A'' \otimes B$. Costruiamo l'inversa di $\bar{j}$. Per $a'' \in A''$ e $b \in B$ scegli $a$ tale che $j(a) = a''$, e manda $(a'', b)$ nella classe di $a \otimes b$ in $Q$. Un'altra scelta è $a + i(a')$, che cambia $a \otimes b$ di $i(a') \otimes b$, un elemento dell'immagine. Quindi l'applicazione è ben definita, ed è bilineare. L'omomorfismo indotto è inverso di $\bar{j}$ sui generatori. Quindi $\bar{j}$ è un isomorfismo, e il nucleo di $j \otimes 1$ è l'immagine di $i \otimes 1$.

Per una successione che si spezza, $A \cong A' \oplus A''$ con $i$ e $j$ l'inclusione e la proiezione, e la regola 2 del @lem:coh-tensor-rules dà la tesi.
:::

## Omologia a coefficienti

Sia $C$ un complesso di catene e $G$ un gruppo abeliano. I gruppi $C_n \otimes G$ con le applicazioni $\partial \otimes 1$ formano un complesso di catene $C \otimes G$, poiché $(\partial \otimes 1)(\partial \otimes 1) = \partial \partial \otimes 1 = 0$. La sua omologia è l'**omologia a coefficienti** in $G$, che si scrive $H_n(C; G)$. Per uno spazio $X$ poni $C_n(X; G) = C_n(X) \otimes G$ e
$$ H_n(X; G) = H_n(C(X) \otimes G) , \qquad H_n(X, A; G) = H_n(C(X, A) \otimes G) . $$ {#eq:coh-coefficients}
Poiché $C_n(X)$ è libero sui simplessi singolari, le regole 1 e 2 del @lem:coh-tensor-rules identificano $C_n(X; G)$ con le somme finite $\sum_i g_i \sigma_i$ di simplessi singolari a coefficienti in $G$. Il bordo è $\partial (g \sigma) = g \, \partial \sigma$, con $\partial \sigma$ come nell'@eq:shom-singular-boundary. Un'applicazione $f \colon X \to Y$ induce l'applicazione di catene $f_\sharp \otimes 1$ e l'applicazione $f_*$ su $H_n(X; G)$.

I risultati dei Capitoli 6 e 7 valgono a coefficienti, con le stesse dimostrazioni: un'omotopia di catene $s$ induce $s \otimes 1$, e le successioni esatte di catene che si spezzano restano esatte dopo $\otimes G$ (@lem:coh-right-exact).

Su $\mathbb{Z}/2$ una catena è un insieme finito di simplessi, e il suo bordo è l'insieme delle facce che compaiono un numero dispari di volte.

## Il piano proiettivo modulo due

Prendi il complesso Delta di $\mathbb{R}P^2$ dalla Sezione 6.3 (@prop:shom-rp2). Ha due vertici $v$ e $w$, tre lati $a$, $b$, $c$ e due triangoli $\sigma$ e $\tau$, con
$$ \partial \sigma = b - a + c , \quad \partial \tau = a - b + c , \quad \partial a = \partial b = w - v , \quad \partial c = 0 . $$ {#eq:coh-rp2-boundary}

::: proposition prop:coh-rp2 (Il piano proiettivo con coefficienti in $\mathbb{Z}/2$) {lean="none: the statement uses simplicial homology with coefficients, which this library has not defined yet"}
Per questo complesso Delta, $H^\Delta_n(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$ per $n = 0, 1, 2$, e i gruppi sono $0$ per $n \ge 3$. La classe in grado $2$ è la classe di $\sigma + \tau$.
:::

::: proof
Modulo $2$ i bordi sono $\partial \sigma = \partial \tau = a + b + c$, $\partial a = \partial b = v + w$ e $\partial c = 0$. In grado $2$ i cicli sono $0$ e $\sigma + \tau$, quindi $H_2 \cong \mathbb{Z}/2$. In grado $1$ i cicli $x a + y b + z c$ sono quelli con $x + y = 0$ in $\mathbb{Z}/2$. Formano uno spazio di dimensione $2$ su $\mathbb{Z}/2$, con base $a + b$ e $c$. I bordi formano la retta generata da $a + b + c$. Quindi $H_1$ ha dimensione $2 - 1 = 1$, e la classe di $c$ la genera. In grado $0$ i bordi sono generati da $v + w$, quindi $H_0 \cong (\mathbb{Z}/2)^2 / \langle v + w \rangle \cong \mathbb{Z}/2$.
:::

I gruppi integrali $H_n(\mathbb{R}P^2) \cong \mathbb{Z}, \mathbb{Z}/2, 0$ moltiplicati per $\mathbb{Z}/2$ con $\otimes$ danno $\mathbb{Z}/2, \mathbb{Z}/2, 0$. Quindi $H_2(\mathbb{R}P^2; \mathbb{Z}/2)$ non è $H_2(\mathbb{R}P^2) \otimes \mathbb{Z}/2$. La nuova classe $\sigma + \tau$ è un ciclo modulo $2$, ma il suo bordo integrale è $2 c$. La Sezione 9.5 misura questo effetto con il gruppo $\operatorname{Tor}$ della sezione seguente.

::: check chk:coh-coefficients
1. Calcola $\mathbb{Z}/4 \otimes \mathbb{Z}/6$ e $(\mathbb{Z} \oplus \mathbb{Z}/3) \otimes \mathbb{Z}/6$.
2. È $2 \otimes 1 = 0$ in $\mathbb{Z} \otimes \mathbb{Z}/2$? È $2 \otimes 1 = 0$ in $2 \mathbb{Z} \otimes \mathbb{Z}/2$, dove $2 \mathbb{Z} \subseteq \mathbb{Z}$?
3. Calcola $H_n(S^1; \mathbb{Z}/2)$ dal complesso Delta con un vertice e un lato.
:::
