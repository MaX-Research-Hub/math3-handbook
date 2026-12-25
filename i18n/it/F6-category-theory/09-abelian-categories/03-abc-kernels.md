---
title: Nuclei e conuclei
source: content/F6-category-theory/09-abelian-categories/03-abc-kernels.md
source_hash: "5056be66"
translator: agent
reviewed_by: ""
---

Questa sezione definisce il nucleo e il conucleo di un morfismo in una categoria con un oggetto nullo, tramite proprietà universali. Un nucleo è un equalizzatore del morfismo nullo, ed è un monomorfismo. In una categoria preadditiva, un morfismo è un monomorfismo esattamente quando il suo nucleo è zero. Per le matrici intere, la forma normale di Smith calcola sia il nucleo sia il conucleo.

## La definizione

Il nucleo di un omomorfismo $f \colon A \to B$ di gruppi abeliani è un sottogruppo $K$ con l'inclusione $k \colon K \to A$, e $f \circ k = 0$. Ogni omomorfismo $g \colon W \to A$ con $f \circ g = 0$ prende i suoi valori in $K$, quindi $g = k \circ u$ per un unico $u \colon W \to K$. Questa proprietà determina $k$ a meno di isomorfismo, senza usare gli elementi.

::: definition def:abc-kernel (Nucleo e conucleo)
Sia $\mathcal{C}$ una categoria con un oggetto nullo e sia $f \colon X \to Y$ un morfismo. Un **nucleo del morfismo** $f$ è un morfismo $k \colon K \to X$ con $f k = 0$, tale che per ogni morfismo $g \colon W \to X$ con $f g = 0$ esista un unico $u \colon W \to K$ con $g = k u$. Un **conucleo** di $f$ è un morfismo $c \colon Y \to C$ con $c f = 0$, tale che per ogni $h \colon Y \to V$ con $h f = 0$ esista un unico $v \colon C \to V$ con $h = v c$.
:::

::: lean def:abc-kernel
:::

Scriviamo $\ker f \to X$ per un nucleo e $Y \to \operatorname{coker} f$ per un conucleo, e scriviamo anche $\ker f$ e $\operatorname{coker} f$ per i rispettivi oggetti. Un nucleo di $f$ è un [[equalizer|equalizzatore]] di $f$ e $0 \colon X \to Y$ (@def:lim-equalizer), poiché $f g = 0 g$ significa $f g = 0$. In $\mathsf{Ab}$ questa è la @prop:lim-kernel-equalizer. Un conucleo è un [[coequalizer|coequalizzatore]] di $f$ e $0$. Quindi un nucleo è unico a meno di un unico isomorfismo, come ogni [[categorical-limit|limite]]. Un nucleo è un monomorfismo: se $k u = k u'$, allora $g = k u$ soddisfa $f g = 0$, e l'unicità di $u$ dà $u = u'$. Dualmente, un conucleo è un epimorfismo. Seguono quattro casi.

1. *Moduli.* In $\mathsf{Ab}$ e in $\mathsf{Mod}_R$, il nucleo di $f$ è l'inclusione del sottomodulo $\{x : f(x) = 0\}$, e il conucleo è l'applicazione quoziente $B \to B / \operatorname{im} f$ (@def:modh-quotient). Un omomorfismo $h \colon B \to V$ con $h f = 0$ si annulla su $\operatorname{im} f$, quindi si fattorizza attraverso il quoziente in un unico modo.
2. *Gruppi.* In $\mathsf{Grp}$ il nucleo di $f \colon G \to H$ è l'inclusione del solito [[group-kernel|nucleo]]. Il conucleo è il quoziente $H \to H / N$, dove $N$ è la [[normal-closure|chiusura normale]] di $f(G)$. Un omomorfismo che annulla $f(G)$ annulla $N$. L'immagine $f(G)$ è un sottogruppo che non è necessariamente normale, quindi $H/N$ può essere più piccolo di quanto ci si aspetti.
3. *Insiemi puntati.* In $\mathsf{Set}_\ast$ il nucleo di $f \colon (X, x_0) \to (Y, y_0)$ è l'inclusione della controimmagine $f^{-1}(y_0)$, con il punto base $x_0$. Il conucleo è l'applicazione $Y \to Y / f(X)$ che contrae $f(X)$ al punto base e lascia gli altri punti invariati.
4. *Matrici.* In $\mathrm{Mat}_K$, sia $A \colon m \to n$ una matrice $n \times m$ di rango $r$. Un nucleo è la matrice $m \times (m - r)$ le cui colonne formano una base dello spazio nullo di $A$. Un conucleo è una matrice $(n - r) \times n$ le cui righe formano una base dello spazio nullo di $A^{\mathsf{T}}$.

## Nuclei e monomorfismi

In $\mathsf{Ab}$ un omomorfismo è iniettivo esattamente quando il suo nucleo è $0$. La dimostrazione usa la sottrazione: $f(x) = f(x')$ dà $f(x - x') = 0$. Una categoria non ha elementi da sottrarre, ma una categoria preadditiva ha differenze di morfismi.

::: proposition prop:abc-mono-kernel (Monomorfismi e nuclei)
Sia $\mathcal{C}$ una categoria con un oggetto nullo e sia $f \colon X \to Y$.

1. Se $f$ è un [[monomorphism|monomorfismo]], allora $0 \to X$ è un nucleo di $f$.
2. Se $\mathcal{C}$ è preadditiva, allora le seguenti condizioni sono equivalenti: $f$ è un monomorfismo; ogni $g$ con $f g = 0$ è $0$; il morfismo $0 \to X$ è un nucleo di $f$.
:::

::: proof
Per il punto 1, sia $g \colon W \to X$ con $f g = 0$. Allora $f g = f 0$, quindi $g = 0$ poiché $f$ è mono. Quindi $g$ si fattorizza attraverso $0 \to X$, e la fattorizzazione $W \to 0$ è unica. Quindi $0 \to X$ è un nucleo di $f$.

Per il punto 2, il primo enunciato implica il secondo, come nel punto 1. Supponiamo il secondo, e sia $f g = f g'$. Allora $f (g - g') = f g - f g' = 0$ per bilinearità, quindi $g - g' = 0$ e $g = g'$. Quindi $f$ è mono. Il secondo e il terzo enunciato sono equivalenti, poiché un morfismo $g \colon W \to X$ si fattorizza attraverso $0 \to X$ esattamente quando $g = 0$.
:::

::: lean prop:abc-mono-kernel
:::

Il punto 2 non vale senza la struttura preadditiva. In $\mathsf{Set}_\ast$ sia $f \colon \{\ast, a, b\} \to \{\ast, c\}$ che manda $\ast$ in $\ast$ e sia $a$ sia $b$ in $c$. La controimmagine del punto base è $\{\ast\}$, quindi il nucleo di $f$ è $0$. Ma $f$ non è iniettiva, quindi non è un monomorfismo. Il duale della @prop:abc-mono-kernel dice che in una categoria preadditiva $f$ è un [[epimorphism|epimorfismo]] esattamente quando $Y \to 0$ è un conucleo di $f$. In $\mathsf{Ab}$ questo dice che un epimorfismo è suriettivo, poiché $B / \operatorname{im} f = 0$.

## Calcolo dei nuclei di matrici intere

Una matrice intera $A$ di tipo $n \times k$ è un omomorfismo $\mathbb{Z}^k \to \mathbb{Z}^n$. Il suo nucleo in $\mathsf{Ab}$ è un sottogruppo di $\mathbb{Z}^k$, che è libero (@thm:snf-submodule-free). Il suo conucleo è il gruppo $\mathbb{Z}^n / A \mathbb{Z}^k$. La [[smith-normal-form|forma normale di Smith]] $P A Q = D$ (@thm:snf-smith) calcola entrambi. Qui $P$ e $Q$ sono matrici intere invertibili, e $D$ ha gli elementi diagonali $d_1 \mid d_2 \mid \dots \mid d_r$, tutti non nulli, e zeri altrove.

::: algorithm alg:abc-kernel (Nucleo e conucleo di una matrice intera) {lean="none: Mathlib proves only that a Smith normal form exists and does not compute the two invertible matrices and the diagonal, and the other steps read off this form"}
1. calcola $P$, $Q$ e $D = P A Q$ in forma normale di Smith, con rango $r$
2. sia $K$ la matrice $k \times (k - r)$ formata dalle colonne $r + 1, \dots, k$ di $Q$
3. sia $T$ la lista dei $d_i$ con $d_i > 1$
4. restituisci $K$ come base di $\ker A$, e $\operatorname{coker} A \cong \mathbb{Z}^{n - r} \oplus \bigoplus_{d \in T} \mathbb{Z}/d$
:::

Le colonne nel passo 2 appartengono al nucleo, poiché $A Q = P^{-1} D$ e la colonna $j$ di $D$ è zero per $j > r$. Inoltre generano il nucleo. Se $A x = 0$, scrivi $x = Q y$, allora $D y = P A x = 0$, quindi $y_j = 0$ per $j \le r$. Sono indipendenti, poiché $Q$ è invertibile. Per il conucleo, $P$ manda $A \mathbb{Z}^k = A Q \mathbb{Z}^k$ su $D \mathbb{Z}^k$, quindi $\mathbb{Z}^n / A \mathbb{Z}^k \cong \mathbb{Z}^n / D \mathbb{Z}^k$, che è la somma nel passo 4. Il costo è quello della forma normale di Smith (@alg:snf-smith). La funzione `KernelCokernel` chiama il pacchetto `smith` di A4.

```go file=examples/F6/abelian/abelian.go region=kernel
s := smith.Smith[*big.Int](smith.Int{}, smith.Ints(a))
k := len(a[0])
var ker [][]*big.Int
for j := s.Rank; j < k; j++ { // A Q e_j = P^{-1} D e_j = 0
    v := make([]*big.Int, k)
    for i := range v {
        v[i] = s.Q[i][j]
    }
    ker = append(ker, v)
}
coker := smith.StructureOf(a) // Z^{n-r} ⊕ Z/d_1 ⊕ ... ⊕ Z/d_r
```

La @fig:abc-kernel esegue l'algoritmo su una matrice $2 \times 3$.

::: figure fig:abc-kernel {fig=f6-abc-kernel width=0.95}
Il nucleo e il conucleo della matrice intera $A$ con righe $(2, 4, 4)$ e $(-6, 6, 12)$, come applicazione $\mathbb{Z}^3 \to \mathbb{Z}^2$, tramite la sua forma normale di Smith. A sinistra: le matrici intere invertibili $P$ e $Q$ con $P A Q = D$, dove $D$ ha gli elementi diagonali $2$ e $6$ e una terza colonna nulla. A destra: la successione esatta $0 \to \mathbb{Z} \to \mathbb{Z}^3 \to \mathbb{Z}^2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/6 \to 0$. La terza colonna $(-2, 4, -3)$ di $Q$ genera il nucleo, e la diagonale di $D$ dà il conucleo. Il programma verifica $P A Q = D$, $\det P = 1$ e $\det Q = -1$. Verifica che $A k = 0$ e che il massimo comun divisore degli elementi di $k$ è $1$, e che $\mathbb{Z}^2 / A \mathbb{Z}^3$ ha $12$ classi, il massimo comun divisore dei minori $2 \times 2$ di $A$, cioè $36$, $48$ e $24$.
:::

Su $\mathbb{Q}$ la stessa matrice ha un nucleo di dimensione $1$ e conucleo $0$, poiché il suo rango è $2$. Su $\mathbb{Z}$ il conucleo $\mathbb{Z}/2 \oplus \mathbb{Z}/6$ registra la torsione che il calcolo razionale omette. Il nucleo su $\mathbb{Z}$ è l'insieme dei punti interi sulla retta del nucleo razionale, generato dal vettore primitivo $(-2, 4, -3)$.

::: check chk:abc-kernels
1. Trova il nucleo e il conucleo della moltiplicazione per $4$ su $\mathbb{Z}/12$.
2. In $\mathsf{Grp}$, trova il conucleo dell'inclusione del gruppo alternato $A_3$ in $S_3$.
3. Trova il nucleo e il conucleo della matrice intera $\left(\begin{smallmatrix} 2 & 4 \end{smallmatrix}\right)$ come applicazione $\mathbb{Z}^2 \to \mathbb{Z}$.
:::
