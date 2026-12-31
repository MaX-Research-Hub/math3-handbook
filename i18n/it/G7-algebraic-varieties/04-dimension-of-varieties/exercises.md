---
title: Esercizi
source: content/G7-algebraic-varieties/04-dimension-of-varieties/exercises.md
source_hash: "b75237a4"
translator: agent
reviewed_by: ""
---

Come sempre in questo libro, $k$ è un campo algebricamente chiuso.

::: exercise exr:vdim-axes {level=1}
Sia $X = V(xy, yz, zx) \subseteq \mathbb{A}^3$. Trova le componenti e la dimensione di $X$. Poi trova due polinomi con insieme degli zeri $X$.
:::

::: exercise exr:vdim-sl {level=1}
Trova la dimensione del gruppo $\mathrm{SL}_n(k)$, come sottoinsieme chiuso di $\mathbb{A}^{n^2}$.
:::

::: exercise exr:vdim-conics {level=1}
Le coniche $V(F) \subseteq \mathbb{P}^2$, con $F \ne 0$ di grado $2$ a meno di un fattore costante, formano un $\mathbb{P}^5$. Dimostra che le coniche per due punti dati formano un sottospazio lineare di questo $\mathbb{P}^5$, e trova la sua dimensione.
:::

::: exercise exr:vdim-cusp {level=1}
Sia $C = V(y^2 - x^3) \subseteq \mathbb{A}^2$. Dimostra che le due applicazioni $C \to \mathbb{A}^1$ date da $x$ e da $y$ sono morfismi finiti. Quanti punti ha la fibra sopra $0$, e quanti quella sopra $1$, in ogni caratteristica?
:::

::: exercise exr:vdim-proper-subset {level=2}
1. Sia $X$ una varietà quasi-proiettiva irriducibile e $Y \subsetneq X$ un sottoinsieme chiuso. Dimostra che $\dim Y < \dim X$.
2. Dai un esempio di un $X$ riducibile per cui questo non vale.
:::

::: exercise exr:vdim-product {level=2}
Dimostra la formula $\dim(X \times Y) = \dim X + \dim Y$ della @prop:vdim-product per varietà quasi-proiettive non vuote $X$ e $Y$.
:::

::: exercise exr:vdim-curve-finite {level=2}
Sia $X$ una curva proiettiva irriducibile e $\varphi : X \to Y$ un morfismo non costante verso una varietà quasi-proiettiva. Dimostra che $\varphi$ è un morfismo finito e che $\varphi(X)$ è una curva chiusa irriducibile in $Y$.
:::

::: exercise exr:vdim-plane-to-line {level=2}
Sia $n \ge 2$. Dimostra che ogni morfismo $\mathbb{P}^n \to \mathbb{P}^1$ è costante.
:::

::: exercise exr:vdim-two-surfaces {level=2}
1. Trova due superfici irriducibili in $\mathbb{A}^4$ che hanno esattamente un punto in comune. Confronta con il @thm:vdim-intersection.
2. La varietà $Q = V(xw - yz) \subseteq \mathbb{A}^4$ ha dimensione $3$. Dimostra che contiene i piani $x = y = 0$ e $z = w = 0$. Concludi che la parte 1 del @thm:vdim-intersection diventa falsa se si sostituisce $\mathbb{A}^4$ con $Q$.
:::

::: exercise exr:vdim-codimension-one {level=3}
Sia $n \ge 1$, e sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva di dimensione pura $n - 1$. Dimostra che $X$ è un'ipersuperficie e che l'ideale $I(X)$ è generato da una sola forma.
:::

::: exercise exr:vdim-semicontinuous {level=3}
Dimostra il @cor:vdim-semicontinuous. *Suggerimento:* per la parte 1 riduci a $X$ irriducibile e $\varphi$ dominante, e usa l'induzione su $\dim X$.
:::

::: exercise exr:vdim-nilpotent {level=3}
Sia $N \subseteq \mathbb{A}^{n^2}$ l'insieme delle matrici nilpotenti $n \times n$. Dimostra che $N$ è una varietà irriducibile di dimensione $n^2 - n$. *Suggerimento:* trova $n$ equazioni per $N$. Poi usa il fatto che ogni matrice nilpotente ha la forma $gug^{-1}$ con $g$ invertibile e $u$ strettamente triangolare superiore.
:::

::: exercise exr:vdim-linear-subspace {level=3}
Sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva non vuota di dimensione $r$.

1. Dimostra con gli iperpiani, senza il @thm:vdim-projection, che esiste un sottospazio lineare di dimensione $n - r - 1$ che non incontra $X$. (L'insieme vuoto ha dimensione $-1$.)
2. Dimostra che ogni sottospazio lineare di dimensione almeno $n - r$ incontra $X$.
3. Considera gli elenchi $(L_0, \dots, L_r)$ di $r + 1$ forme lineari come punti di $\mathbb{A}^{(r + 1)(n + 1)}$. Dimostra che gli elenchi senza uno zero comune in $X$ formano un aperto non vuoto.
:::

::: exercise exr:vdim-two-quadrics {level=3}
Dimostra che la cubica sghemba $C \subseteq \mathbb{P}^3$ non è l'insieme degli zeri comuni di due forme quadratiche. *Suggerimento:* trova tutte le forme quadratiche che si annullano su $C$. Scrivile come determinanti $3 \times 3$ con righe $(c_1, c_2, c_3)$, $(x, y, z)$ e $(y, z, w)$, dove i $c_i$ sono costanti.
:::

::: exercise exr:vdim-lang-weil {level=4 source=langweil1954}
Sia $k$ una chiusura algebrica di $\mathbb{F}_q$, e sia $X \subseteq \mathbb{A}^n$ un insieme degli zeri non vuoto di polinomi con coefficienti in $\mathbb{F}_q$, di dimensione $r$.

1. Dimostra che esiste una costante $c$ tale che $\lvert X(\mathbb{F}_{q^m}) \rvert \le c\, q^{mr}$ per ogni $m \ge 1$.
2. Supponi che ogni componente di $X$ sia l'insieme degli zeri di polinomi con coefficienti in $\mathbb{F}_q$, e che esattamente $l$ componenti abbiano dimensione $r$. Usa il teorema di Lang e Weil @eq:vdim-lang-weil, senza dimostrazione, per mostrare che $\lvert X(\mathbb{F}_{q^m}) \rvert = l\,q^{mr} + R_m$ con $\lvert R_m \rvert \le c'\, q^{m(r - 1/2)}$ per una costante $c'$.
3. Sia $q = 3$ e $X = V(x^2 + y^2) \subseteq \mathbb{A}^2$. Trova $\lvert X(\mathbb{F}_{3^m}) \rvert$ per ogni $m$. Quale ipotesi dell'@eq:vdim-lang-weil non è soddisfatta, benché $x^2 + y^2$ sia irriducibile su $\mathbb{F}_3$?
:::

::: exercise exr:vdim-n-hypersurfaces {level=4 source=eisenbudevans1973}
Sia $n \ge 1$. Dimostra il teorema di Eisenbud ed Evans per lo spazio proiettivo: ogni varietà proiettiva non vuota $X \subseteq \mathbb{P}^n$ è l'insieme degli zeri comuni di $n$ forme. (La forma $0$ è ammessa.) Puoi usare questi passi.

1. Sia $p = [0 : \dots : 0 : 1] \in X$, e sia $\pi$ la proiezione da $p$. Per un insieme chiuso $B \subseteq \mathbb{P}^{n - 1}$ sia $C_B = \{ p \} \cup \pi^{-1}(B)$. Dimostra che basta provare l'enunciato: *esistono $\dim B + 1$ forme in $I(X)$ i cui zeri comuni in $C_B$ sono i punti di $X \cap C_B$.*
2. Sia $B$ irriducibile. Considera le forme di $I(X)$ come polinomi in $x_n$ con coefficienti modulo $I(B)$. Dimostra che una sola forma $g \in I(X)$ basta fuori da $C_{B'}$, per un insieme chiuso $B' \subsetneq B$.
3. Estendi il passo 2 a un $B$ riducibile, e dimostra l'enunciato per induzione su $\dim B$.
:::

::: exercise exr:vdim-monomials {level=2 compute=true}
Per $n \ge 2$ sia $P_n \subseteq \mathbb{A}^n$ l'insieme degli zeri dei monomi $x_1x_2, x_2x_3, \dots, x_{n - 1}x_n$.

1. Usa l'@alg:vdim-monomial per trovare $\dim P_n$ per $n = 2, \dots, 6$, e conta i punti di $P_n$ su $\mathbb{F}_2$, $\mathbb{F}_3$ e $\mathbb{F}_5$ con un elenco di tutti i punti.
2. Sia $N_n(q)$ il numero dei punti di $P_n$ su $\mathbb{F}_q$. Trova una ricorsione per $N_n(q)$ e dimostrala. Calcola $N_n(q)$ come polinomio in $q$ per $n \le 6$, e confronta il suo grado e il suo coefficiente direttore con $P_n$.
:::

::: exercise exr:vdim-lean {level=2 lean=true}
In Mathlib `topologicalKrullDim X` è l'estremo superiore delle lunghezze delle catene di sottoinsiemi chiusi irriducibili di uno spazio topologico `X`. Dimostra che un sottospazio non ha mai una dimensione maggiore dello spazio. Il lemma `Topology.IsInducing.topologicalKrullDim_le` riguarda le applicazioni che inducono la topologia.

```lean
import Mathlib.Topology.KrullDimension

example {X : Type*} [TopologicalSpace X] (Y : Set X) :
    topologicalKrullDim Y ≤ topologicalKrullDim X := by
  sorry
```
:::

## Approfondimenti

- Spiega a un amico perché le soluzioni comuni di due equazioni nello spazio possono contenere un piano, benché ognuna delle due equazioni da sola descriva una superficie.
- Discuti con il tuo gruppo: l'applicazione $(x, y) \mapsto (x, xy)$ schiaccia una retta in un punto. Quali altre applicazioni tra superfici conosci con una fibra troppo grande, e dove nel codominio possono trovarsi questi punti?
- Spiega l'idea principale con parole tue: come si può trovare la dimensione di un insieme di matrici senza risolvere un'equazione per i loro elementi?
- Progetto: conta le soluzioni di tre sistemi di equazioni a tua scelta su $\mathbb{F}_2$, $\mathbb{F}_3$, $\mathbb{F}_5$ e $\mathbb{F}_7$ con un programma. Disegna il logaritmo del numero di soluzioni in funzione di $\log q$, ricava una dimensione da ogni pendenza, e confrontala con una dimostrazione.
