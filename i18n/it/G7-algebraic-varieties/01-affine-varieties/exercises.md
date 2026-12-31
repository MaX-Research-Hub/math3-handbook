---
title: Esercizi
source: content/G7-algebraic-varieties/01-affine-varieties/exercises.md
source_hash: "9b6cdfeb"
translator: agent
reviewed_by: ""
---

Il campo $k$ è algebricamente chiuso, di qualsiasi caratteristica, a meno che l'esercizio non dica altro.

::: exercise exr:avar-plane-line {level=1}
Trova le componenti di $V(xy, xz) \subseteq \mathbb{A}^3$, i loro ideali e i punti che appartengono a due componenti. Dimostra che l'ideale $(xy, xz)$ è l'intersezione degli ideali delle componenti.
:::

::: exercise exr:avar-two-points {level=1}
Sia $X = \{(0, 0), (1, 1)\} \subseteq \mathbb{A}^2$. Dimostra che $I(X) = (x - y, x^2 - x)$ e trova un anello noto isomorfo a $k[X]$.
:::

::: exercise exr:avar-integers-closure {level=1}
Sia $k = \mathbb{C}$. Trova le chiusure di questi insiemi: $\mathbb{Z}$ in $\mathbb{A}^1$, $\{(n, n^2) : n \in \mathbb{Z}\}$ in $\mathbb{A}^2$ e $\{(n, 2^n) : n \in \mathbb{N}\}$ in $\mathbb{A}^2$.
:::

::: exercise exr:avar-pullback-sum {level=1}
Sia $\varphi : \mathbb{A}^1 \to \mathbb{A}^2$ l'applicazione $t \mapsto (t^2, t^3)$.

1. Calcola $\varphi^*(x + y)$ e $\varphi^*(xy - x)$.
2. Usa la parte 1 per trovare i punti in cui la retta $x + y = 0$ incontra la cubica cuspidale $y^2 = x^3$.
3. Trova un polinomio $g$ tale che $\varphi^*g = t^7$.
:::

::: exercise exr:avar-square-irreducible {level=2}
Sia $K$ un campo qualsiasi e $g \in K[x]$.

1. Dimostra che $y^2 - g(x)$ è irriducibile in $K[x, y]$ esattamente quando $g$ non è il quadrato di un polinomio in $K[x]$.
2. Deduci che $y^2 - x^3 - x^2$, $y^2 - x^3$ e $y^2 - x^3 + x^2$ sono irriducibili su ogni campo.
3. Trova le componenti di $V(y^2 - (x^2 - 1)^2) \subseteq \mathbb{A}^2$. Tratta separatamente la caratteristica $2$.
:::

::: exercise exr:avar-graph {level=2}
Sia $\varphi : X \to Y$ un'applicazione polinomiale tra varietà affini e sia $\Gamma = \{(p, \varphi(p)) : p \in X\} \subseteq X \times Y$ il suo grafico.

1. Dimostra che $\Gamma$ è chiuso in $X \times Y$ e isomorfo a $X$.
2. Sia $k$ di caratteristica $p > 0$ e sia $h : \mathbb{A}^1 \to \mathbb{A}^1$ l'applicazione con $h(a)^p = a$. Dimostra che il grafico di $h$ è chiuso in $\mathbb{A}^2$ e che $h$ non è un'applicazione polinomiale.
:::

::: exercise exr:avar-pullback-onto {level=2}
Dimostra la parte 2 della @prop:avar-pullback-properties. Poi stabilisci se le applicazioni $t \mapsto (t^2, t^3, t^4)$ e $t \mapsto (t^2, t^3, t^4 + t)$ sono isomorfismi da $\mathbb{A}^1$ su sottovarietà chiuse di $\mathbb{A}^3$.
:::

::: exercise exr:avar-hyperbola-line {level=2}
Sia $H = V(xy - 1) \subseteq \mathbb{A}^2$.

1. Trova tutte le unità di $k[H]$.
2. Dimostra che ogni applicazione polinomiale $\mathbb{A}^1 \to H$ è costante. Deduci che $H$ e $\mathbb{A}^1$ non sono isomorfe.
3. Trova tutti gli isomorfismi da $H$ a $H$.
:::

::: exercise exr:avar-sl2 {level=2}
1. Dimostra che $xw - yz - 1$ è irriducibile in $k[x, y, z, w]$. Deduci che $\mathrm{SL}_2(k)$ è un'ipersuperficie irriducibile in $\mathbb{A}^4$ e trova il suo ideale.
2. Dimostra che $\mathrm{SL}_n(k)$ è irriducibile per ogni $n \geq 1$. (Suggerimento: dividi la prima riga di una matrice invertibile per il determinante.)
:::

::: exercise exr:avar-diagonal {level=3}
Dota $\mathbb{A}^2 = \mathbb{A}^1 \times \mathbb{A}^1$ della topologia prodotto delle topologie di Zariski sulle due rette.

1. Dimostra che la diagonale $V(x - y)$ non è chiusa in questa topologia.
2. Dimostra che gli insiemi chiusi di questa topologia sono il piano e le unioni finite di rette verticali, rette orizzontali e punti.
3. Per quali polinomi $f \in k[x, y]$ l'insieme $V(f)$ è chiuso in questa topologia?
:::

::: exercise exr:avar-product-ring {level=3}
1. Dimostra che l'applicazione $\tau$ della @prop:avar-product-ring è iniettiva. (Suggerimento: scrivi un elemento del nucleo come $\sum_i f_i \otimes g_i$ con $g_1, \dots, g_r$ linearmente indipendenti su $k$.)
2. Deduci che $I(X \times Y)$ è generato da $I(X)$ e $I(Y)$.
3. Sia $K = \mathbb{F}_p(s)$ e $L = K[z]/(z^p - s)$. Dimostra che $L$ è un campo e che $L \otimes_K L$ ha un elemento nilpotente diverso da $0$. Perché questo non contraddice la parte 1?
:::

::: exercise exr:avar-connected {level=3}
Sia $X$ una varietà affine non vuota.

1. Dimostra che $X$ è connessa esattamente quando $0$ e $1$ sono i soli idempotenti di $k[X]$.
2. Dimostra che $k[X] \cong k[Y] \times k[Z]$ quando $X$ è l'unione di due sottoinsiemi chiusi disgiunti $Y$ e $Z$.
3. Trova un idempotente diverso da $0$ e $1$ in $k[X]$ per $X = V(xy, x^2 - x) \subseteq \mathbb{A}^2$.
:::

::: exercise exr:avar-real-one-equation {level=3}
Per un campo $K$ e un insieme $S \subseteq K[x_1, \dots, x_n]$, sia $V_K(S)$ l'insieme degli zeri comuni di $S$ in $K^n$.

1. Dimostra che per ogni $S \subseteq \mathbb{R}[x_1, \dots, x_n]$ esiste un polinomio $f$ tale che $V_{\mathbb{R}}(S) = V_{\mathbb{R}}(f)$.
2. Sia $K$ un campo non algebricamente chiuso. Trova un polinomio $h \in K[u, v]$ il cui unico zero in $K^2$ sia $(0, 0)$. Deduci che la parte 1 vale per $K$ al posto di $\mathbb{R}$.
3. Dimostra che la parte 1 non vale per ogni campo algebricamente chiuso quando $n \geq 2$.
:::

::: exercise exr:avar-space-curve {level=3}
1. Sia $X$ l'immagine di $t \mapsto (t, t^2, t^3)$ in $\mathbb{A}^3$. Dimostra che $X$ è chiuso e che $I(X) = (y - x^2, z - x^3)$.
2. Sia $Y$ l'immagine di $t \mapsto (t^3, t^4, t^5)$. Dimostra che $Y = V(xz - y^2, \, x^3 - yz, \, z^2 - x^2y)$.
3. Dimostra che $I(Y)$ non può essere generato da due elementi. (Suggerimento: dai a $x$, $y$, $z$ i pesi $3$, $4$, $5$. Trova gli elementi di $I(Y)$ di peso minimo e confronta $I(Y)$ con $\mathfrak{m}I(Y)$ per $\mathfrak{m} = (x, y, z)$.)
:::

::: exercise exr:avar-commuting {level=4 source=motzkintaussky1955}
Sia $C_n \subseteq \mathbb{A}^{2n^2}$ la varietà delle coppie $(A, B)$ di matrici $n \times n$ su $k$ con $AB = BA$. Dimostra che $C_n$ è irriducibile.

Una matrice $B$ si dice ciclica se esiste un vettore $v$ tale che $v, Bv, \dots, B^{n-1}v$ sia una base di $k^n$.

1. Sia $B$ ciclica e $AB = BA$. Dimostra che $A$ è un polinomio in $B$.
2. Dimostra che la chiusura dell'insieme delle coppie $(A, B) \in C_n$ con $B$ ciclica è irriducibile.
3. Dimostra che per ogni matrice $A$ esiste una matrice ciclica $R$ con $AR = RA$.
4. Sia $(A, B) \in C_n$. Considera le coppie $(A, (1 - s)B + sR)$ per $s \in k$ e completa la dimostrazione.
:::

::: exercise exr:avar-ax {level=4 source=ax1969}
Sia $X \subseteq \mathbb{A}^n$ una varietà affine e $\varphi : X \to X$ un'applicazione polinomiale iniettiva. Dimostra che $\varphi$ è suriettiva. (Suggerimento: un'applicazione da un insieme finito in sé ha questa proprietà. Se $c \in X$ non è nell'immagine, usa il Nullstellensatz per esprimere questo fatto e l'iniettività come identità tra polinomi. Un campo generato come anello da un numero finito di elementi è finito, per A7, @prop:nlst-z-residue.) Ogni applicazione polinomiale suriettiva $\mathbb{A}^1 \to \mathbb{A}^1$ è iniettiva?
:::

::: exercise exr:avar-node-points {level=2 compute=true}
1. Usa l'@alg:avar-points per contare i punti di $y^2 = x^3 + x^2$ su $\mathbb{F}_p$ per i primi $p \leq 31$. Spiega i numeri ottenuti.
2. Per $p = 7$ e $p = 11$, conta i punti di $y^2 = x^3 + cx^2$ su $\mathbb{F}_p$ per ogni $c \neq 0$. Trova una regola per il numero di punti e dimostrala per ogni primo dispari.
:::

::: exercise exr:avar-lean {level=2 lean=true}
In Mathlib, `MvPolynomial.zeroLocus k J` è l'insieme degli zeri in $k^n$ di un ideale `J`, e `X 0`, `X 1` sono le variabili di `MvPolynomial (Fin 2) k`. Dimostra che $V(xy) = V(x) \cup V(y)$. Il lemma `MvPolynomial.zeroLocus_span` descrive gli zeri di un ideale dato per generatori.

```lean
import Mathlib

open MvPolynomial

example (k : Type*) [Field k] :
    zeroLocus k (Ideal.span {(X 0 * X 1 : MvPolynomial (Fin 2) k)}) =
      zeroLocus k (Ideal.span {(X 0 : MvPolynomial (Fin 2) k)}) ∪
      zeroLocus k (Ideal.span {(X 1 : MvPolynomial (Fin 2) k)}) := by
  sorry
```
:::

## Approfondimenti

- Spiega a un amico perché la figura reale di una curva può nascondere punti.
- Discuti: due aperti non vuoti di una retta si incontrano sempre. Quali abitudini di $\mathbb{R}^n$ non valgono qui?
- Spiega l'idea principale: come fa un anello di funzioni a conoscere la forma di una varietà?
- Progetto: scegli una curva piana parametrizzata. Conta i suoi punti su $\mathbb{F}_7$ dall'equazione e dal parametro, e spiega ogni differenza.
