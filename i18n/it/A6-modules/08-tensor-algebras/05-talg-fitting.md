---
title: Ideali di Fitting
source: content/A6-modules/08-tensor-algebras/05-talg-fitting.md
source_hash: "d540cea8"
translator: agent
reviewed_by: ""
---

## Ideali dei minori

Su un dominio a ideali principali, la @prop:snf-minors ricava i fattori invarianti dai minori di una matrice di presentazione. Su anelli generali potrebbe non esistere la forma di Smith, ma Fitting dimostrò che gli ideali dei minori dipendono solo dal modulo [@fitting1936].

Per una matrice $B$ a coefficienti in $R$, sia $I_r(B)$ l'ideale generato dai suoi minori $r \times r$, con $I_0(B) = R$, e $I_r(B) = 0$ se $B$ non ha sottomatrici $r \times r$. Lo sviluppo lungo una colonna dà $I_r(B) \subseteq I_{r-1}(B)$. Sia $M$ generato da $m_1, \dots, m_n$. Le relazioni, cioè i vettori $v \in R^n$ con $\sum_i v_i m_i = 0$, formano un sottomodulo $K$, e $M \cong R^n / K$.

::: definition def:talg-fitting-ideal (Ideali di Fitting)
Sia $M$ generato da $m_1, \dots, m_n$, con modulo delle relazioni $K$. Per $0 \leq j < n$, l'**ideale di Fitting** $\operatorname{Fitt}_j(M)$ è l'ideale generato dai minori $(n - j) \times (n - j)$ di tutte le matrici $n \times p$ le cui colonne stanno in $K$, per ogni $p$. Per $j \geq n$, poniamo $\operatorname{Fitt}_j(M) = R$. Quindi
$$ \operatorname{Fitt}_0(M) \subseteq \operatorname{Fitt}_1(M) \subseteq \operatorname{Fitt}_2(M) \subseteq \dots \subseteq R . $$
:::

::: lean def:talg-fitting-ideal
:::

Nella pratica usiamo una matrice di presentazione $A$ (@def:modh-presentation), le cui colonne generano $K$.

::: lemma lem:talg-fitting-matrix (Minori di una matrice di presentazione) {lean="none: Mathlib has no Fitting ideals, and a change of the presentation matrix needs a long argument on minors"}
Supponiamo che le colonne di una matrice $A$ di tipo $n \times k$ generino le relazioni $K$ di $m_1, \dots, m_n$. Allora $\operatorname{Fitt}_j(M) = I_{n-j}(A)$ per $0 \leq j < n$. Per matrici $B$ e $C$ vale $I_r(BC) \subseteq I_r(B)$, e $I_r(PB) = I_r(B)$ per ogni $P$ invertibile.
:::

::: proof
Ogni colonna di una sottomatrice $r \times r$ di $BC$ è una combinazione delle colonne di $B$ nelle stesse righe. Sviluppiamo il determinante per linearità in ogni colonna: ogni termine è un multiplo di un minore $r \times r$ di $B$. Quindi $I_r(BC) \subseteq I_r(B)$. Lo stesso ragionamento sulle righe dà $I_r(PB) \subseteq I_r(B)$; applicandolo a $P^{-1}$ si ottiene l'inclusione inversa. Le colonne di $A$ stanno in $K$, quindi $I_{n-j}(A) \subseteq \operatorname{Fitt}_j(M)$. Se le colonne di $B$ stanno in $K$, allora $B = AC$, quindi $I_{n-j}(B) \subseteq I_{n-j}(A)$.
:::

## Gli ideali non dipendono dai generatori

::: theorem thm:talg-fitting-invariant (Gli ideali di Fitting sono invarianti) {lean="none: the proof rests on the lemma on the minors of a presentation matrix, which is not in Lean yet"}
Sia $M$ un modulo finitamente generato. Gli ideali $\operatorname{Fitt}_j(M)$ non dipendono dalla scelta dei generatori. Moduli isomorfi hanno gli stessi ideali di Fitting.
:::

::: proof
Aggiungiamo prima un generatore $y = \sum_i c_i m_i$. Un vettore $(v, s) \in R^{n+1}$ è una nuova relazione esattamente quando $v + sc \in K$. Quindi le nuove relazioni sono generate dalle coppie $(v, 0)$ con $v \in K$ e da $(-c, 1)$, e ogni matrice delle nuove relazioni è $B'C$ per una certa $C$, con
$$ B' = \begin{bmatrix} B & -c \\ 0 & 1 \end{bmatrix} \qquad \text{con le colonne di } B \text{ in } K . $$
Aggiungiamo $c_i$ volte l'ultima riga alla riga $i$, per ogni $i \leq n$. Si ottiene $B' \mapsto PB'$ con $P$ invertibile, e si arriva a $B'' = \begin{bmatrix} B & 0 \\ 0 & 1 \end{bmatrix}$. Un minore $(r + 1) \times (r + 1)$ di $B''$ è un minore $r \times r$ di $B$, oppure $0$, oppure un minore $(r + 1) \times (r + 1)$ di $B$. Quindi per il @lem:talg-fitting-matrix vale $I_{r+1}(B'C) \subseteq I_{r+1}(B') = I_{r+1}(B'') = I_r(B)$, e $B'$ è essa stessa una matrice delle nuove relazioni. Con $r = n - j$, il nuovo $\operatorname{Fitt}_j$ coincide con quello vecchio.

Con due insiemi di generatori, aggiungiamo il secondo al primo, un elemento alla volta, e il primo al secondo. In entrambi i casi si ottiene l'unione, in due ordini diversi. Una matrice di permutazione $P$ non cambia gli ideali, per il @lem:talg-fitting-matrix, quindi gli ideali coincidono. Un isomorfismo conserva generatori e relazioni.
:::

Se $M$ ha $j$ generatori, allora $\operatorname{Fitt}_j(M) = R$. Quindi $\operatorname{Fitt}_j(M) \neq R$ significa che $M$ richiede più di $j$ generatori. Sia $\operatorname{Ann}(M) = \{r \in R : rM = 0\}$.

::: proposition prop:talg-fitting-annihilator (L'ideale $\operatorname{Fitt}_0$ annulla il modulo) {lean="none: the proof rests on the lemma on the minors of a presentation matrix, which is not in Lean yet"}
Per ogni modulo finitamente generato $M$ vale $\operatorname{Fitt}_0(M) \subseteq \operatorname{Ann}(M)$.
:::

::: proof
Sia $B$ una matrice $n \times n$ con colonne in $K$, e $m$ la colonna dei generatori. Allora $B^{\mathsf{T}} m = 0$. Moltiplicando per $\operatorname{adj}(B^{\mathsf{T}})$ si ottiene $(\det B)\, m_i = 0$ per l'@eq:talg-adjugate.
:::

## Esempi

Su un dominio a ideali principali, se $M$ ha matrice di presentazione $\operatorname{diag}(d_1, \dots, d_n)$ con $d_1 \mid d_2 \mid \dots \mid d_n$, allora la @prop:snf-minors dà
$$ \operatorname{Fitt}_j(M) = (d_1 d_2 \cdots d_{n-j}) \qquad (0 \leq j \leq n) . $$ {#eq:talg-fitting-pid}
Quindi gli ideali di Fitting determinano $M$ a meno di isomorfismo (@exr:talg-fitting1936).

::: example ex:talg-fitting-zmzn (I gruppi $\mathbb{Z}/m \oplus \mathbb{Z}/n$)
La matrice di presentazione $\operatorname{diag}(m, n)$ dà
$$ \operatorname{Fitt}_0 = (mn) , \qquad \operatorname{Fitt}_1 = (m, n) = (\gcd(m, n)) , \qquad \operatorname{Fitt}_2 = \mathbb{Z} . $$
Quindi $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ e $\mathbb{Z}/2 \oplus \mathbb{Z}/12$ danno entrambi $(24) \subseteq (2) \subseteq \mathbb{Z}$, e sono isomorfi. $\mathbb{Z}/24$ ha $\operatorname{Fitt}_1 = \mathbb{Z}$, quindi è diverso.
:::

::: example ex:talg-fitting-xy (Due moduli su $k[x, y]$)
Sia $R = k[x, y]$ su un campo $k$. Il modulo $k = R/(x, y)$ ha matrice di presentazione $\begin{bmatrix} x & y \end{bmatrix}$, quindi $\operatorname{Fitt}_0(k) = (x, y)$, l'annullatore, e $\operatorname{Fitt}_1(k) = R$.

Ora prendiamo $I = (x, y)$ con generatori $x$ e $y$. Se $ax + by = 0$, allora il primo $x$ divide $by$, quindi $b = xg$ e $a = -yg$. Quindi la matrice di presentazione è la colonna $(-y, x)$, senza minori $2 \times 2$, e
$$ \operatorname{Fitt}_0(I) = 0 , \qquad \operatorname{Fitt}_1(I) = (x, y) , \qquad \operatorname{Fitt}_2(I) = R . $$
Poiché $\operatorname{Fitt}_1(I) \neq R$, $I$ non è principale: questo dimostra di nuovo la @prop:pring-not-principal.
:::

## Calcoli sugli interi

::: algorithm alg:talg-fitting (Ideali di Fitting sugli interi) {lean="none: the proof that the method is correct rests on the lemma on the minors of a presentation matrix, which is not in Lean yet"}
Ingressi: una matrice $A$ di tipo $n \times k$ a coefficienti interi. Uscita: interi $g_0, \dots, g_n \geq 0$ con $\operatorname{Fitt}_j(\mathbb{Z}^n / A\mathbb{Z}^k) = (g_j)$.

1. per $j = 0, 1, \dots, n$:
2. $\quad r \gets n - j$; se $r = 0$, poni $g_j \gets 1$ e passa al $j$ successivo
3. $\quad g_j \gets 0$
4. $\quad$ per ogni insieme di $r$ righe e ogni insieme di $r$ colonne: $g_j \gets \gcd(g_j, \text{il minore})$
5. restituisci $g_0, \dots, g_n$
:::

In $\mathbb{Z}$ un ideale generato da alcuni interi è generato dal loro massimo comune divisore, quindi l'algoritmo è corretto per il @lem:talg-fitting-matrix. Calcoliamo $\binom{n}{r}\binom{k}{r}$ minori per ogni $j$ (@fig:talg-fitting). La funzione `Fitting` in `examples/A6/algebras` lo realizza:

```go file=examples/A6/algebras/algebras.go region=fitting
r := n - j
if r == 0 {
    g[j] = 1 // the empty minor is 1
    continue
}
for _, rows := range subsets(n, r) {
    for _, cols := range subsets(k, r) {
        m := make([][]int64, r)
        for p, i := range rows {
            for _, l := range cols {
                m[p] = append(m[p], a[i][l])
            }
        }
        g[j] = gcd(g[j], Det(m))
    }
}
```

::: figure fig:talg-fitting {fig=a6-talg-fitting width=0.95}
Il gruppo $M \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2$ con matrice di presentazione $A = \begin{bmatrix} 2 & 0 & 6 \\ 0 & 4 & 2 \end{bmatrix}$. I minori $2 \times 2$ $[ij]$, sulle colonne $i$ e $j$, danno $\operatorname{Fitt}_0(M) = (4)$ e gli elementi danno $\operatorname{Fitt}_1(M) = (2)$. Per l'@eq:talg-fitting-pid, $d_1 = 2$ e $d_1 d_2 = 4$.
:::

::: check chk:talg-fitting
1. Trova gli ideali di Fitting di $\mathbb{Z}/6 \oplus \mathbb{Z}/10$ su $\mathbb{Z}$, e scrivi il gruppo in forma di Smith.
2. Trova gli ideali di Fitting del $\mathbb{Z}$-modulo $\mathbb{Z}^2$ e di $\mathbb{Z} \oplus \mathbb{Z}/5$.
3. Sia $R = k[x]$. Trova gli ideali di Fitting di $R/(x^2)$ e di $R/(x) \oplus R/(x)$.
:::
