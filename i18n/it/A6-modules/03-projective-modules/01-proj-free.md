---
title: Ancora moduli liberi
source: content/A6-modules/03-projective-modules/01-proj-free.md
source_hash: "4a7fb475"
translator: agent
reviewed_by: ""
---

## Applicazioni da un modulo libero

Sia $R$ un anello. Un $R$-modulo sinistro $F$ con una base $(b_j)_{j \in J}$ è libero, e un omomorfismo $F \to M$ può mandare la base in qualsiasi famiglia $(m_j)$ di elementi di $M$. Esiste esattamente un omomorfismo con $b_j \mapsto m_j$, cioè $\sum r_j b_j \mapsto \sum r_j m_j$ (@thm:modh-free-universal). Il Capitolo 1 ha notato che la dimostrazione di A4 non moltiplica mai due scalari nell'altro ordine, quindi vale su qualsiasi anello. Su un anello commutativo scriviamo gli elementi di $R^n$ come colonne e facciamo agire una matrice a sinistra, come fa A4. Su altri anelli usiamo righe e matrici a destra, come nel Capitolo 1.

La proprietà universale dà immediatamente la proprietà di sollevamento dei moduli liberi.

::: lemma lem:proj-free-lift (Le applicazioni da un modulo libero si sollevano)
Sia $F$ un $R$-modulo sinistro libero, sia $p: M \to N$ un omomorfismo suriettivo e sia $f: F \to N$ un omomorfismo. Allora esiste un omomorfismo $g: F \to M$ tale che $pg = f$.
:::

::: proof
Sia $(b_j)$ una base di $F$. Poiché $p$ è suriettivo, per ogni $j$ scegliamo $m_j \in M$ con $p(m_j) = f(b_j)$. Sia $g: F \to M$ l'omomorfismo con $g(b_j) = m_j$. Allora $pg$ e $f$ coincidono sulla base, quindi $pg = f$ per l'unicità del @thm:modh-free-universal.
:::

::: lean lem:proj-free-lift
:::

Il sollevamento $g$ non è unico: qualsiasi elemento della classe laterale $m_j + \ker p$ va bene. La @fig:proj-lifting mostra un caso.

::: figure fig:proj-lifting {fig=a6-proj-lifting width=0.95}
Un sollevamento del modulo libero $F = \mathbb{Z}^2$ attraverso la suriezione $p: \mathbb{Z}^3 \to \mathbb{Z}^2$, $p(a, b, c) = (a + c, b + c)$, dell'applicazione $f$ di matrice $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$. Basta mandare ogni vettore della base $e_i$ in una controimmagine di $f(e_i)$. Qui $g(e_1) = (1, 0, 1)$ e $g(e_2) = (0, 0, 1)$. Aggiungendo un multiplo di $(1, 1, -1)$, che genera $\ker p$, si ottiene un altro sollevamento.
:::

## Ogni modulo è un quoziente di un modulo libero

Sia $M$ un $R$-modulo sinistro e sia $(m_j)_{j \in J}$ una famiglia che lo genera, per esempio tutti gli elementi di $M$. Il modulo libero $R^{(J)}$ con base $(b_j)$ ha un omomorfismo suriettivo su $M$, dato da $b_j \mapsto m_j$ (@prop:modh-quotient-of-free). Se $M$ è generato da $n$ elementi, allora $M$ è un quoziente di $R^n$. Anche qui la dimostrazione di A4 vale su qualsiasi anello.

Applichiamo questo due volte. Il nucleo $K$ di $R^{(J)} \to M$ è a sua volta un modulo, quindi è un quoziente di un modulo libero $R^{(I)}$. La composizione $R^{(I)} \to K \to R^{(J)}$ dà una successione esatta
$$ R^{(I)} \xrightarrow{\ a\ } R^{(J)} \to M \to 0 . $$ {#eq:proj-presentation}
Una tale successione è una presentazione di $M$: la base di $R^{(J)}$ dà i generatori di $M$, e le immagini della base di $R^{(I)}$ danno le relazioni tra essi. Il modulo $M$ è finitamente presentato quando ammette una presentazione con $I$ e $J$ finiti. Su un anello commutativo una presentazione finita è una matrice $A$ di tipo $n \times m$, e $M \cong R^n / AR^m$ è il conucleo di $A$.

::: example ex:proj-presentations (Tre presentazioni)
1. Su $\mathbb{Z}$, la matrice $A = \begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$ presenta $\mathbb{Z}^2 / A\mathbb{Z}^2$. La sua forma normale di Smith è $\operatorname{diag}(2, 4)$, poiché il massimo comune divisore degli elementi è $2$ e $|\det A| = 8$. Quindi il modulo è $\mathbb{Z}/2 \oplus \mathbb{Z}/4$ (@thm:snf-smith).
2. Sia $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ e rendiamo $k^2$ un $k[x]$-modulo con $x$ che agisce tramite $N$. A4 presenta questo modulo mediante la matrice $xI - N$ su $k[x]$, come conucleo di $k[x]^2 \to k[x]^2$. La sua forma di Smith è $\operatorname{diag}(1, x^2)$, quindi il modulo è $k[x]/(x^2)$.
3. Sia $S = M_2(k)$ e sia $V = k^2$ l'$S$-modulo sinistro delle colonne. L'applicazione $S \to V$, $a \mapsto ae_1$, manda una matrice nella sua prima colonna, ed è suriettiva. Il suo nucleo è l'insieme delle matrici con prima colonna $0$, che è $Se_{22}$, dove $e_{22}$ è la matrice elementare. Quindi $S \xrightarrow{\ \cdot e_{22}\ } S \to V \to 0$ è una presentazione, con la moltiplicazione a destra per $e_{22}$ come prima applicazione.
:::

La terza presentazione ha una proprietà che manca alle prime due. Il nucleo $Se_{22}$ di $S \to V$ è un addendo diretto di $S$, con complemento $Se_{11}$. Quindi la successione $0 \to Se_{22} \to S \to V \to 0$ si spezza. Su $\mathbb{Z}$ la successione $0 \to 2\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$ non si spezza, poiché $\mathbb{Z}$ non ha elementi di ordine $2$. La sezione seguente trasforma questa differenza in una definizione.

::: check chk:proj-free
1. Su $\mathbb{Z}$, solleva l'applicazione $f: \mathbb{Z} \to \mathbb{Z}/6$, $f(1) = 5$, attraverso la riduzione $\mathbb{Z} \to \mathbb{Z}/6$. Trova tutti i sollevamenti.
2. Scrivi una presentazione di $\mathbb{Z}/4 \oplus \mathbb{Z}$ su $\mathbb{Z}$ con due generatori e una relazione.
3. Su $S = M_2(k)$, dimostra che $a \mapsto ae_2$ è anch'essa suriettiva su $k^2$, e trova il suo nucleo.
:::
