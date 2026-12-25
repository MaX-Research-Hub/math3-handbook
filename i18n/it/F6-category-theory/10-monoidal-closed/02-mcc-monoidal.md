---
title: Categorie monoidali
source: content/F6-category-theory/10-monoidal-closed/02-mcc-monoidal.md
source_hash: "b7e897a7"
translator: agent
reviewed_by: ""
---

Questa sezione definisce una categoria monoidale, dà sette esempi e calcola in coordinate gli associatori degli spazi vettoriali.

## La definizione

Un funtore $\otimes \colon \mathcal{C} \times \mathcal{C} \to \mathcal{C}$ dalla categoria prodotto (@def:cat-product-category) è un funtore di due variabili (@thm:fnt-bifunctor). Manda gli oggetti $A$ e $B$ in un oggetto $A \otimes B$ e i morfismi $f \colon A \to A'$ e $g \colon B \to B'$ in un morfismo $f \otimes g \colon A \otimes B \to A' \otimes B'$, con
$$ (f' \circ f) \otimes (g' \circ g) = (f' \otimes g') \circ (f \otimes g) , \qquad 1_A \otimes 1_B = 1_{A \otimes B} . $$

::: definition def:mcc-monoidal (Categoria monoidale)
Una **categoria monoidale** $(\mathcal{C}, \otimes, I, \alpha, \lambda, \rho)$ è una categoria $\mathcal{C}$ con un funtore $\otimes \colon \mathcal{C} \times \mathcal{C} \to \mathcal{C}$, un oggetto $I$ e isomorfismi naturali
$$ \alpha_{A, B, C} \colon (A \otimes B) \otimes C \to A \otimes (B \otimes C) , \qquad \lambda_A \colon I \otimes A \to A , \qquad \rho_A \colon A \otimes I \to A , $$
tali che per tutti gli oggetti $A$, $B$, $C$ e $D$ il pentagono e il triangolo commutano:
$$ (1_A \otimes \alpha_{B, C, D}) \circ \alpha_{A, B \otimes C, D} \circ (\alpha_{A, B, C} \otimes 1_D) = \alpha_{A, B, C \otimes D} \circ \alpha_{A \otimes B, C, D} , $$ {#eq:mcc-pentagon}
$$ (1_A \otimes \lambda_B) \circ \alpha_{A, I, B} = \rho_A \otimes 1_B . $$ {#eq:mcc-triangle}
Il funtore $\otimes$ è il prodotto monoidale, $I$ è l'**oggetto unità**, $\alpha$ è l'associatore, e $\lambda$ e $\rho$ sono l'unitore sinistro e l'unitore destro. La categoria monoidale è stretta quando $\alpha$, $\lambda$ e $\rho$ sono identità.
:::

::: lean def:mcc-monoidal
:::

L'associatore è naturale nelle sue tre variabili insieme, come nella @sec:mcc-opening. Il pentagono confronta due modi di spostare le parentesi di $((A \otimes B) \otimes C) \otimes D$ verso destra, come nella @fig:mcc-pentagon. Il triangolo collega l'associatore con gli unitori.

::: figure fig:mcc-pentagon {fig=f6-mcc-pentagon width=0.95}
Il pentagono di una categoria monoidale, e il pentagono in $\mathsf{Vect}_\mathbb{Q}$ sulle dimensioni $1$, $2$, $2$ e $3$. A sinistra: i cinque modi di mettere le parentesi in $A \otimes B \otimes C \otimes D$, scritti $A B$ per $A \otimes B$, uniti da associatori. I due cammini da $((A \otimes B) \otimes C) \otimes D$ ad $A \otimes (B \otimes (C \otimes D))$ sono uguali. A destra: per $U$, $V$, $W$ e $X$ di dimensioni $1$, $2$, $2$ e $3$, il vettore di base con indici $(i, k, l, m)$ occupa la stessa posizione nell'ordine di Kronecker di ogni parentesizzazione. Perciò ogni associatore ha la matrice identità di dimensione $12$. Il programma segue i $12$ vettori di base lungo entrambi i cammini come coppie annidate, e verifica che i cammini coincidono e che i cinque ordini coincidono.
:::

## Esempi

Seguono sette esempi.

1. *Prodotti.* Sia $\mathcal{C}$ una categoria con un oggetto terminale $1$ e un prodotto scelto $A \times B$ per ogni coppia di oggetti (@def:lim-terminal, @def:lim-product). L'associatore $(A \times B) \times C \to A \times (B \times C)$ è il morfismo le cui componenti sono le tre proiezioni su $A$, $B$ e $C$. L'unitore $1 \times A \to A$ è la proiezione. Entrambi i membri dell'@eq:mcc-pentagon hanno le quattro proiezioni come componenti, quindi sono uguali. Il triangolo segue nello stesso modo. Questa è la struttura monoidale cartesiana. Dà $(\mathsf{Set}, \times, 1)$, $(\mathsf{Top}, \times, 1)$, $(\mathsf{Cat}, \times, 1)$ e $(\mathsf{Vect}_K, \oplus, 0)$.
2. *Coprodotti.* Dualmente, una categoria con un oggetto iniziale $0$ e coprodotti $A + B$ è monoidale, con $\alpha$ dato dalle inclusioni del coprodotto. In $\mathsf{Set}$ questa è l'unione disgiunta $A + B$ con l'insieme vuoto come oggetto unità (@exr:mcc-set-sum).
3. *Spazi vettoriali.* $(\mathsf{Vect}_K, \otimes, K)$ è monoidale, con gli isomorfismi della @sec:mcc-opening e $\rho(v \otimes c) = c v$. Entrambi i membri dell'@eq:mcc-pentagon mandano $((a \otimes b) \otimes c) \otimes d$ in $a \otimes (b \otimes (c \otimes d))$. Nell'@eq:mcc-triangle entrambi i membri mandano $(a \otimes c) \otimes b$ in $c (a \otimes b)$ per $c \in K$. I tensori puri generano gli spazi, quindi valgono entrambe le uguaglianze.
4. *Gruppi abeliani e moduli.* $(\mathsf{Ab}, \otimes, \mathbb{Z})$ è monoidale con il prodotto tensoriale di gruppi abeliani, con le stesse formule. Per un anello commutativo $R$, i moduli su $R$ con $\otimes_R$ e oggetto unità $R$ formano una categoria monoidale nello stesso modo. A6 costruisce il prodotto tensoriale di moduli.
5. *Endofuntori.* Per una categoria $\mathcal{C}$, sia $F \otimes G = F \circ G$ per oggetti di $[\mathcal{C}, \mathcal{C}]$. Per trasformazioni naturali $\theta \colon F \Rightarrow F'$ e $\psi \colon G \Rightarrow G'$, sia $\theta \otimes \psi = \theta \ast \psi \colon F \circ G \Rightarrow F' \circ G'$ la composizione orizzontale (@def:fnt-horizontal). La legge di scambio (@thm:fnt-interchange) dice che $\otimes$ è un funtore. Con $I = 1_{\mathcal{C}}$ questa è una categoria monoidale stretta.
6. *Un monoide.* Sia $(M, \cdot, e)$ un monoide. La categoria discreta sull'insieme $M$ (@def:cat-discrete) ha solo morfismi identità. Con $m \otimes n = m \cdot n$, $1_m \otimes 1_n = 1_{m \cdot n}$ e $I = e$ è una categoria monoidale stretta (@exr:mcc-discrete).
7. *Matrici.* Nella categoria $\mathrm{Mat}_K$ delle matrici (@def:cat-matrices), sia $m \otimes n = m n$ e sia $A \otimes B$ il prodotto di Kronecker. La regola $(A \otimes B)(C \otimes D) = A C \otimes B D$ della @prop:tp-kronecker-rules dice che $\otimes$ è un funtore. Con $I = 1$ questa è una categoria monoidale stretta, poiché $(A \otimes B) \otimes C = A \otimes (B \otimes C)$ e $(1) \otimes A = A = A \otimes (1)$.

Nei primi quattro esempi l'associatore non è un'identità. Una categoria monoidale il cui prodotto è il prodotto categorico si dice cartesiana, e $(\mathsf{Vect}_K, \otimes, K)$ non è cartesiana (@sec:mcc-opening).

## Il pentagono in coordinate

L'ultimo esempio spiega gli associatori degli spazi vettoriali. Siano $U$, $V$ e $W$ con le basi $e_i$, $f_k$ e $g_l$ per $0 \le i < m$, $0 \le k < n$ e $0 \le l < p$. Ordina la base di $U \otimes V$ come fa il prodotto di Kronecker, con $e_i \otimes f_k$ nella posizione $i n + k$. Allora $(e_i \otimes f_k) \otimes g_l$ si trova nella posizione $(i n + k) p + l$ di $(U \otimes V) \otimes W$, ed $e_i \otimes (f_k \otimes g_l)$ si trova nella posizione $i (n p) + (k p + l)$ di $U \otimes (V \otimes W)$. Questi numeri sono uguali. Perciò la matrice di $\alpha_{U, V, W}$ è la matrice identità di dimensione $m n p$. Il funtore $\mathrm{Mat}_K \to \mathsf{Vect}_K$ che manda $n$ in $K^n$ è un'equivalenza sugli spazi a dimensione finita (@thm:eqv-mat-vect), e trasforma la struttura stretta di $\mathrm{Mat}_K$ nella struttura di $\mathsf{Vect}_K$. La @fig:mcc-pentagon verifica ciò per quattro spazi.

Il pacchetto `monoidal` calcola il prodotto tensoriale di due matrici con il seguente algoritmo.

::: algorithm alg:mcc-kronecker (Prodotto tensoriale di due matrici)
1. sia $A$ di tipo $n \times m$ e $B$ di tipo $p \times q$, e sia $C$ la matrice nulla $n p \times m q$
2. per $0 \le i < n$, $0 \le j < m$, $0 \le k < p$ e $0 \le l < q$
3. | poni $c_{i p + k, j q + l} = a_{ij} b_{kl}$
4. restituisci $C$
:::

::: lean alg:mcc-kronecker
:::

L'algoritmo usa $n m p q$ moltiplicazioni. Siano $e_i$ e $f_k$ le basi delle destinazioni di $A$ e $B$, ed $e'_j$ e $f'_l$ le basi delle loro sorgenti. La riga $i p + k$ di $C$ appartiene a $e_i \otimes f_k$ e la colonna $j q + l$ a $e'_j \otimes f'_l$, quindi $C$ è la matrice di $A \otimes B$ nell'ordine di Kronecker.

```go file=examples/F6/monoidal/monoidal.go region=kronecker
n, m, p, q := a.Rows(), a.Cols(), b.Rows(), b.Cols()
c := Zero(n*p, m*q)
for i := 0; i < n; i++ {
    for j := 0; j < m; j++ {
        for k := 0; k < p; k++ {
            for l := 0; l < q; l++ { // (e_i ⊗ f_k)-th row, (e'_j ⊗ f'_l)-th column
                c[i*p+k][j*q+l].Mul(a[i][j], b[k][l])
            }
        }
    }
}
```

La funzione `Assoc` costruisce la matrice di $\alpha_{U, V, W}$ dalle posizioni dei vettori di base. I test verificano che è l'identità, e verificano le regole della @prop:tp-kronecker-rules su matrici razionali casuali.

::: check chk:mcc-monoidal
1. In $(\mathsf{Set}, \times, 1)$, scrivi $\alpha$, $\lambda$ e $\rho$ sugli elementi, e verifica il triangolo sull'elemento $((a, \ast), b)$.
2. Calcola $A \otimes B$ con l'@alg:mcc-kronecker per $A = \begin{pmatrix} 1 & 2 \end{pmatrix}$ e $B = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$. Quali oggetti di $\mathrm{Mat}_K$ sono la sua sorgente e la sua destinazione?
3. Nella categoria monoidale di un monoide $M$, cosa sono $\alpha_{a, b, c}$, $\lambda_a$ e $\rho_a$?
:::
