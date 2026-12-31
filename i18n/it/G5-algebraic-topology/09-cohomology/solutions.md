---
title: Soluzioni
source: content/G5-algebraic-topology/09-cohomology/solutions.md
source_hash: "e00b1c65"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:coh-examples
1. I valori sono $\delta g([0,1]) = 2$, $\delta g([1,2]) = -1$, $\delta g([0,2]) = 1$, $\delta g([3,4]) = 2$, $\delta g([4,5]) = -3$ e $\delta g([3,5]) = -1$. Attorno al triangolo interno la somma è $2 - 3 + 1 = 0$, come per ogni cobordo.
2. Non dice niente. Il grafo non ha triangoli, quindi non ci sono cocatene di grado $2$, e $\delta f = 0$ vale per ogni funzione $f$ sui lati.
3. Siano i vertici $0, 1, 2, 3$ e sia $f$ un $1$-cociclo. Poni $g(0) = 0$ e $g(i) = f([0, i])$ per $i = 1, 2, 3$. Per $0 < i < j$ la condizione di cociclo sul triangolo $[0, i, j]$ diventa $f([i, j]) - f([0, j]) + f([0, i]) = 0$, quindi $f([i, j]) = g(j) - g(i)$. Inoltre $f([0, i]) = g(i) - g(0)$. Quindi $f = \delta g$.
:::

::: answer chk:coh-coefficients
1. Per il @lem:coh-tensor-rules, $\mathbb{Z}/4 \otimes \mathbb{Z}/6 \cong \mathbb{Z}/\gcd(4, 6) = \mathbb{Z}/2$, e $(\mathbb{Z} \oplus \mathbb{Z}/3) \otimes \mathbb{Z}/6 \cong \mathbb{Z}/6 \oplus \mathbb{Z}/3$.
2. Con $\mathbb{Z} \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$, $k \otimes b \mapsto k b$, l'elemento $2 \otimes 1$ va in $0$, quindi è $0$. Il gruppo $2 \mathbb{Z}$ è isomorfo a $\mathbb{Z}$ con $2 k \mapsto k$, e questo manda $2 \otimes 1$ in $1 \otimes 1$, che non è $0$. Quindi l'inclusione $2 \mathbb{Z} \to \mathbb{Z}$ è iniettiva, ma il suo prodotto tensoriale con $\mathbb{Z}/2$ è $0$.
3. Le catene con coefficienti in $\mathbb{Z}/2$ sono $\mathbb{Z}/2$ nei gradi $0$ e $1$. Il bordo del lato è $v - v = 0$. Quindi $H_0(S^1; \mathbb{Z}/2) \cong H_1(S^1; \mathbb{Z}/2) \cong \mathbb{Z}/2$, e gli altri gruppi sono $0$.
:::

::: answer chk:coh-ext
1. Per la @prop:coh-ext-cyclic e la @prop:coh-tor-cyclic, $\operatorname{Ext}(\mathbb{Z}/6 \oplus \mathbb{Z}, \mathbb{Z}/4) \cong \mathbb{Z}/\gcd(6, 4) \oplus 0 = \mathbb{Z}/2$, e $\operatorname{Tor}(\mathbb{Z}/6 \oplus \mathbb{Z}, \mathbb{Z}/4) \cong \mathbb{Z}/2$.
2. $\operatorname{Ext}(\mathbb{Z}/n, \mathbb{Q}) \cong \mathbb{Q}/n \mathbb{Q} = 0$, poiché ogni numero razionale è $n$ volte un altro. $\operatorname{Tor}(\mathbb{Z}/n, \mathbb{Q})$ è l'insieme degli $x \in \mathbb{Q}$ tali che $n x = 0$, quindi è $0$.
3. L'applicazione $\mathbb{Z} \to \mathbb{Z}/2 \oplus \mathbb{Z}/3$, $1 \mapsto (1, 1)$, è suriettiva, poiché $(1, 1)$ ha ordine $6$. Il suo nucleo è $6 \mathbb{Z}$. Quindi $0 \to \mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/2 \oplus \mathbb{Z}/3 \to 0$ è una risoluzione libera.
:::

::: answer chk:coh-cohomology
1. Le cocatene sono $\mathbb{Z}$ nei gradi $0$ e $1$, e $\delta v^*$ è $v^*(\partial e) = v^*(v - v) = 0$ sul lato $e$. Quindi $H^0(S^1) \cong H^1(S^1) \cong \mathbb{Z}$, e gli altri gruppi sono $0$.
2. Un $0$-cociclo è una funzione costante su ogni componente per archi (@exr:coh-h0). Quindi $H^0(X; \mathbb{Z}/3) \cong (\mathbb{Z}/3)^2$.
3. Per l'@eq:coh-rp2-delta, $\delta (a^* + c^*) = (- \sigma^* + \tau^*) + (\sigma^* + \tau^*) = 2 \tau^*$. Questo non è $0$ con coefficienti interi, quindi $a^* + c^*$ non è un cociclo. Con coefficienti in $\mathbb{Z}/2$ è $0$, quindi $a^* + c^*$ è un cociclo.
:::

::: answer chk:coh-uct
1. Per l'@eq:coh-uct-space, $H^0 \cong \mathbb{Z}$, $H^1 \cong \operatorname{Hom}(\mathbb{Z}^2 \oplus \mathbb{Z}/3, \mathbb{Z}) \cong \mathbb{Z}^2$, $H^2 \cong \operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}) \oplus \operatorname{Ext}(\mathbb{Z}^2 \oplus \mathbb{Z}/3, \mathbb{Z}) \cong \mathbb{Z}/3$ e $H^3 \cong \operatorname{Ext}(\mathbb{Z}/4, \mathbb{Z}) \cong \mathbb{Z}/4$. I gruppi $H^n$ per $n \ge 4$ sono $0$.
2. Con $G = \mathbb{Z}/2$, la coomologia è $\mathbb{Z}/2$, $(\mathbb{Z}/2)^2$, $\mathbb{Z}/2 \oplus 0$ e $\operatorname{Ext}(\mathbb{Z}/4, \mathbb{Z}/2) \cong \mathbb{Z}/2$ nei gradi da $0$ a $3$. Per il @thm:coh-uct-homology l'omologia è $\mathbb{Z}/2$, $(\mathbb{Z}/2)^2$, $\mathbb{Z}/4 \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$ e $\operatorname{Tor}(\mathbb{Z}/4, \mathbb{Z}/2) \cong \mathbb{Z}/2$ nei gradi da $0$ a $3$. Il $\mathbb{Z}/3$ scompare in tutti e due i casi.
3. Il Passo 1 richiede che $B_{n-1}$ sia libero, perché l'@eq:coh-uct-split si spezzi e il suo duale sia esatto. Senza gruppi liberi il teorema non vale. Il complesso con $\mathbb{Z}/2$ in grado $0$ e $0$ altrove ha $H_0 = \mathbb{Z}/2$, ma le sue cocatene a valori in $\mathbb{Z}$ sono tutti $0$. Quindi $H^1 = 0$, mentre la formula dà $\operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}/2$.
:::

::: answer chk:coh-computations
1. Per l'@eq:coh-rpn, $H^k(\mathbb{R}P^5)$ è $\mathbb{Z}, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2, \mathbb{Z}$ per $k = 0, \dots, 5$, e $H^k(\mathbb{R}P^6)$ è $\mathbb{Z}, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2$ per $k = 0, \dots, 6$. Tutti i gruppi di grado superiore sono $0$.
2. Per l'@exr:coh-lens con $d = \gcd(6, 4) = 2$, i gruppi sono $\mathbb{Z}/4, \mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/4$ nei gradi da $0$ a $3$, e $0$ sopra.
3. Per l'@eq:coh-uct-z, $H^1(N_3) \cong \mathbb{Z}^2$ e $H^2(N_3) \cong \mathbb{Z}/2$.
:::

::: answer chk:coh-circle-maps
1. La sfera $S^2$ è semplicemente connessa, quindi $H^1(S^2) \cong \operatorname{Hom}(\pi_1(S^2), \mathbb{Z}) = 0$ per la @prop:coh-h1-hom. Per il @thm:coh-circle-maps l'insieme $[S^2, S^1]$ ha un solo elemento.
2. L'applicazione è $f_{3, -1}$ dell'@eq:coh-torus-map. Il suo avvolgimento lungo $a$ è $3$ e lungo $b$ è $-1$, quindi $\Theta[f]$ è la classe che assume i valori $3$ su $a$ e $-1$ su $b$.
3. $H^1(S^1 \vee S^1) \cong \mathbb{Z}^2$, quindi le classi sono un'infinità numerabile, una per ogni coppia di interi. Una classe è determinata dai gradi dell'applicazione sulle due circonferenze.
:::

## Esercizi

::: solution exr:coh-tensor-zero
In ogni prodotto tensoriale $a \otimes 0 = a \otimes (0 + 0) = 2 (a \otimes 0)$, quindi $a \otimes 0 = 0$, e nello stesso modo $0 \otimes b = 0$. In $\mathbb{Z}/2 \otimes \mathbb{Z}/3$,
$$ a \otimes b = 3 (a \otimes b) - 2 (a \otimes b) = a \otimes 3 b - 2 a \otimes b = a \otimes 0 - 0 \otimes b = 0 . $$
Gli elementi $a \otimes b$ generano il gruppo, quindi è $0$. Se $\gcd(m, n) = 1$ scegli gli interi $s$, $t$ con $s m + t n = 1$. Allora $a \otimes b = s (m a \otimes b) + t (a \otimes n b) = 0$ per $a \in \mathbb{Z}/m$ e $b \in \mathbb{Z}/n$.
:::

::: solution exr:coh-h0
Non ci sono cocatene in grado $(-1)$, quindi $H^0(X; G)$ è il gruppo delle $0$-cocatene. Una $0$-cocatena è una funzione $\varphi$ dai punti di $X$ a $G$. Per un $1$-simplesso singolare $\sigma$, cioè un cammino, $(\delta \varphi)(\sigma) = \varphi(\sigma(1)) - \varphi(\sigma(0))$. Quindi $\varphi$ è un cociclo se e solo se assume lo stesso valore ai due estremi di ogni cammino, cioè se è costante su ogni componente per archi.

Lo spazio $X = \{ 0 \} \cup \{ 1/k : k \ge 1 \}$ è numerabile e un cammino al suo interno è costante, poiché la sua immagine è connessa. Quindi ogni punto è una componente per archi. Allora $H_0(X)$ è libero sull'insieme numerabile $X$, quindi è numerabile. Ma $H^0(X; \mathbb{Z})$ è il gruppo di tutte le funzioni $X \to \mathbb{Z}$, e già le funzioni a valori in $\{ 0, 1 \}$ formano un insieme non numerabile.
:::

::: solution exr:coh-delta-squared
Poni $g_i = g(i)$. Allora $\delta g$ assume i valori $g_1 - g_0$ su $[0, 1]$, $g_2 - g_1$ su $[1, 2]$ e $g_2 - g_0$ su $[0, 2]$. Sul triangolo,
$$ \delta \delta g ([0, 1, 2]) = (g_2 - g_1) - (g_2 - g_0) + (g_1 - g_0) = 0 . $$
In generale, $\delta \delta \varphi = \varphi \circ \partial \circ \partial = \varphi \circ 0 = 0$ per ogni cocatena $\varphi$.
:::

::: solution exr:coh-lean-hom
L'elemento $1 \in \mathbb{Z}/2$ soddisfa $1 + 1 = 0$. Quindi $2 f(x) = f(x + x) = f(0) = 0$ in $\mathbb{Z}$ per ogni $x$, e $f(x) = 0$.

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic

example (f : ZMod 2 →+ ℤ) : f = 0 := by
  apply AddMonoidHom.ext
  intro x
  have hx : x + x = 0 := by
    revert x
    decide
  have h : f x + f x = 0 := by
    rw [← map_add, hx, map_zero]
  rw [AddMonoidHom.zero_apply]
  omega
```
:::

::: solution exr:coh-sphere-wedge
Lo spazio $S^2 \vee S^4$ ha una struttura CW con una cella in ognuna delle dimensioni $0$, $2$ e $4$. Non ci sono celle in dimensioni consecutive, quindi tutti i bordi cellulari sono $0$. Per il @thm:cell-cellular-singular, $H_n(S^2 \vee S^4)$ è $\mathbb{Z}$ per $n = 0, 2, 4$ e $0$ altrimenti. Per la @prop:coh-free-case, $H^n(S^2 \vee S^4)$ è $\mathbb{Z}$ per $n = 0, 2, 4$ e $0$ altrimenti. Il toro ha $H_n = \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$ per $n = 0, 1, 2$ (@prop:cell-surfaces), quindi $H^n(S^1 \times S^1)$ è $\mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$.

Per la @prop:cell-cpn, anche $\mathbb{C}P^2$ ha una cella in ognuna delle dimensioni $0$, $2$, $4$, con gli stessi gruppi. Quindi i gruppi di coomologia non distinguono i due spazi. Non sono omotopicamente equivalenti, ma la dimostrazione richiede il prodotto in coomologia del prossimo capitolo.
:::

::: solution exr:coh-ext-tor-cyclic
Usa la risoluzione $0 \to \mathbb{Z} \xrightarrow{m} \mathbb{Z} \to \mathbb{Z}/m \to 0$. Con la dimostrazione della @prop:coh-ext-cyclic, $\operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/n) \cong (\mathbb{Z}/n) / m (\mathbb{Z}/n)$. Il sottogruppo $m (\mathbb{Z}/n)$ è generato da $d$, quindi il quoziente è ciclico di ordine $d$. È generato dalla classe dell'omomorfismo $F_1 = \mathbb{Z} \to \mathbb{Z}/n$ con $1 \mapsto 1$. Con la @prop:coh-tor-cyclic, $\operatorname{Tor}(\mathbb{Z}/m, \mathbb{Z}/n)$ è l'insieme degli $x \in \mathbb{Z}/n$ tali che $m x = 0$. Questi sono i multipli di $n/d$, un gruppo ciclico di ordine $d$ generato da $n/d$.

Per la seconda parte, scrivi $A \cong \mathbb{Z}^b \oplus \mathbb{Z}/t_1 \oplus \cdots \oplus \mathbb{Z}/t_s$ (@thm:fab-structure). Per la @prop:coh-tor-cyclic, $\operatorname{Tor}(\mathbb{Z}, \mathbb{Q}/\mathbb{Z}) = 0$, e $\operatorname{Tor}(\mathbb{Z}/t, \mathbb{Q}/\mathbb{Z})$ è l'insieme degli $x \in \mathbb{Q}/\mathbb{Z}$ tali che $t x = 0$. Questo insieme è generato dalla classe di $1/t$ ed è ciclico di ordine $t$. Quindi $\operatorname{Tor}(A, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/t_1 \oplus \cdots \oplus \mathbb{Z}/t_s$, che è il sottogruppo di torsione di $A$.
:::

::: solution exr:coh-klein
Con coefficienti in $\mathbb{Z}/2$ i segni scompaiono. Ognuno dei tre $\delta a^*$, $\delta b^*$ e $\delta c^*$ è $\sigma^* + \tau^*$, e $\delta v^* = 0$. Quindi $H^0(K; \mathbb{Z}/2) \cong \mathbb{Z}/2$. La cocatena $x a^* + y b^* + z c^*$ è un cociclo quando $x + y + z = 0$ in $\mathbb{Z}/2$. Questi cocicli formano un gruppo di ordine $4$, e non ci sono cobordi in grado $1$. Quindi $H^1(K; \mathbb{Z}/2) \cong (\mathbb{Z}/2)^2$, con base $a^* + c^*$, $a^* + b^*$. In grado $2$ i cobordi sono $0$ e $\sigma^* + \tau^*$, quindi $H^2(K; \mathbb{Z}/2) \cong \mathbb{Z}/2$, generato dalla classe di $\sigma^*$.

Per il @thm:coh-uct con $H_0(K) = \mathbb{Z}$, $H_1(K) = \mathbb{Z} \oplus \mathbb{Z}/2$ e $H_2(K) = 0$:
$$ H^1(K; \mathbb{Z}/2) \cong \operatorname{Hom}(\mathbb{Z} \oplus \mathbb{Z}/2, \mathbb{Z}/2) \cong (\mathbb{Z}/2)^2 , \qquad H^2(K; \mathbb{Z}/2) \cong \operatorname{Ext}(\mathbb{Z} \oplus \mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2 . $$
I due metodi coincidono.
:::

::: solution exr:coh-lens
Il complesso delle cocatene cellulari della Sezione 9.6 con coefficienti in $\mathbb{Z}/k$ è
$$ \mathbb{Z}/k \xrightarrow{0} \mathbb{Z}/k \xrightarrow{m} \mathbb{Z}/k \xrightarrow{0} \mathbb{Z}/k . $$
Quindi $H^0$ e $H^3$ sono $\mathbb{Z}/k$. $H^1$ è il nucleo della moltiplicazione per $m$ su $\mathbb{Z}/k$, cioè i multipli di $k/d$, un gruppo di ordine $d$. $H^2$ è $(\mathbb{Z}/k) / m (\mathbb{Z}/k)$, e $m (\mathbb{Z}/k)$ è generato da $d$, quindi $H^2 \cong \mathbb{Z}/d$. Per la @prop:coh-cellular questi sono i gruppi singolari.

Con il @thm:coh-uct e $H_* = \mathbb{Z}, \mathbb{Z}/m, 0, \mathbb{Z}$: $H^1 \cong \operatorname{Hom}(\mathbb{Z}/m, \mathbb{Z}/k) \cong \mathbb{Z}/d$ (@prop:modh-hom-cyclic), $H^2 \cong \operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/k) \cong \mathbb{Z}/d$ e $H^3 \cong \operatorname{Hom}(\mathbb{Z}, \mathbb{Z}/k) \cong \mathbb{Z}/k$.
:::

::: solution exr:coh-hom-z2-z
Un omomorfismo $f \colon \mathbb{Z}/2 \to \mathbb{Z}$ soddisfa $2 f(1) = f(0) = 0$, quindi $f(1) = 0$ e $f = 0$. Un omomorfismo $\mathbb{Z}/2 \to \mathbb{Q}/\mathbb{Z}$ manda $1$ in un elemento $x$ con $2 x = 0$, cioè in $0$ oppure nella classe di $1/2$. Tutte e due le scelte danno omomorfismi, quindi $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/2$.

Qui $H_0(\mathbb{R}P^2) = \mathbb{Z}$, $H_1(\mathbb{R}P^2) = \mathbb{Z}/2$ e $H_2(\mathbb{R}P^2) = 0$ (@prop:shom-rp2). In grado $1$, il @thm:coh-uct dà la successione esatta $0 \to \operatorname{Ext}(\mathbb{Z}, \mathbb{Z}) \to H^1(\mathbb{R}P^2) \xrightarrow{\operatorname{ev}} \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) \to 0$. Tutti e due i gruppi esterni sono $0$, il primo perché $\mathbb{Z}$ è libero. Quindi $H^1(\mathbb{R}P^2) = 0$. In grado $2$ l'applicazione $\operatorname{ev}$ va in $\operatorname{Hom}(H_2(\mathbb{R}P^2), \mathbb{Z}) = 0$, quindi $H^2(\mathbb{R}P^2) \cong \operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}/2$ per la @prop:coh-ext-cyclic. Con $G = \mathbb{Q}/\mathbb{Z}$, il @thm:coh-uct dà $H^0 \cong \mathbb{Q}/\mathbb{Z}$ e
$$ H^1(\mathbb{R}P^2; \mathbb{Q}/\mathbb{Z}) \cong \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/2 , \qquad H^2(\mathbb{R}P^2; \mathbb{Q}/\mathbb{Z}) \cong \operatorname{Ext}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) . $$
L'ultimo gruppo è $(\mathbb{Q}/\mathbb{Z}) / 2 (\mathbb{Q}/\mathbb{Z}) = 0$, poiché ogni elemento di $\mathbb{Q}/\mathbb{Z}$ è il doppio di un altro. Quindi con questi coefficienti la torsione appare in grado $1$, dove $\operatorname{ev}$ la rileva.
:::

::: solution exr:coh-mv-torus
Ognuno dei due aperti $A$ e $B$ è una corona circolare, quindi è omotopicamente equivalente a $S^1$, con $H^0 \cong H^1 \cong \mathbb{Z}$. L'intersezione è fatta di due corone circolari, con $H^0 \cong H^1 \cong \mathbb{Z}^2$. Tutti gli $H^2$ di questi spazi sono $0$. La successione del @thm:coh-cohomology-axioms è
$$ 0 \to H^0(T) \to \mathbb{Z}^2 \xrightarrow{\alpha} \mathbb{Z}^2 \to H^1(T) \to \mathbb{Z}^2 \xrightarrow{\beta} \mathbb{Z}^2 \to H^2(T) \to 0 . $$
L'applicazione $\alpha$ è la differenza delle due restrizioni, $(x, y) \mapsto (x - y, x - y)$. La circonferenza centrale di ogni componente di $A \cap B$ è omotopa in $A$ alla circonferenza centrale di $A$, e in $B$ a quella di $B$. Con queste circonferenze orientate nello stesso modo, anche $\beta$ è $(x, y) \mapsto (x - y, x - y)$. Quindi $\ker \alpha \cong \mathbb{Z}$, $\operatorname{coker} \alpha \cong \mathbb{Z}$, $\ker \beta \cong \mathbb{Z}$ e $\operatorname{coker} \beta \cong \mathbb{Z}$. Questo dà $H^0(T) \cong \mathbb{Z}$ e $H^2(T) \cong \mathbb{Z}$, e una successione esatta breve $0 \to \mathbb{Z} \to H^1(T) \to \mathbb{Z} \to 0$. Si scinde poiché il gruppo di destra è libero, quindi $H^1(T) \cong \mathbb{Z}^2$. Questo è coerente con la @prop:coh-free-case e con $H_*(T) = \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$.
:::

::: solution exr:coh-ext-compute
Il pacchetto `examples/G5/cohomology` contiene le funzioni `Coker` e `ExtZ`, che applicano la forma normale di Smith a $P$ e a $P^T$. Le funzioni `Ext` e `Tor` applicano le regole del massimo comun divisore della @prop:coh-ext-cyclic e della @prop:coh-tor-cyclic a ogni addendo ciclico.

Per $P$ con righe $(2, 4)$ e $(6, 8)$, il massimo comun divisore degli elementi è $2$ e il determinante è $-8$, quindi la forma di Smith è $\operatorname{diag}(2, 4)$. Allora $A \cong \mathbb{Z}/2 \oplus \mathbb{Z}/4$, e $\operatorname{Ext}(A, \mathbb{Z}) \cong \operatorname{Ext}(A, \mathbb{Z}/4) \cong \operatorname{Tor}(A, \mathbb{Z}/4) \cong \mathbb{Z}/2 \oplus \mathbb{Z}/4$.

Per $P$ con righe $(2, 0)$, $(0, 3)$ e $(0, 0)$, ottieni $A \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}$ e $\operatorname{Ext}(A, \mathbb{Z}) \cong \mathbb{Z}^2 / P^T \mathbb{Z}^3 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$. Con $q = 4$, $\operatorname{Ext}(A, \mathbb{Z}/4) \cong \operatorname{Tor}(A, \mathbb{Z}/4) \cong \mathbb{Z}/2$, poiché $\gcd(3, 4) = 1$ e la parte libera non dà niente.
:::

::: solution exr:coh-cohomology-compute
Il metodo `Cohomology` del pacchetto `examples/G5/cohomology` segue l'@alg:coh-coboundary, e `CohomologyModP` fa lo stesso con i ranghi su $\mathbb{Z}/p$. La funzione `UCT` segue l'@alg:coh-uct. Il test `TestTwoMethods` esegue tutti e due sul toro, su $\mathbb{R}P^2$, sulla bottiglia di Klein e su $S^1 \vee S^1$ con i coefficienti $\mathbb{Z}$, $\mathbb{Z}/2$, $\mathbb{Z}/3$ e $\mathbb{Z}/5$. I risultati sono la tabella della Sezione 9.5. Per i coefficienti $\mathbb{Z}/3$ e $\mathbb{Z}/5$, le due superfici non orientabili perdono la loro torsione: $\mathbb{R}P^2$ dà $\mathbb{Z}/p, 0, 0$, e la bottiglia di Klein dà $\mathbb{Z}/p, \mathbb{Z}/p, 0$. Lo stesso test confronta i due metodi su $\mathbb{R}P^5$, $\mathbb{R}P^6$, i complessi di celle di $L(4, r)$ e $L(5, r)$, e il test `TestProjective` verifica l'@eq:coh-rpn per tutti gli $n \le 6$ a partire dalle cocatene.
:::

::: solution exr:coh-uct-proof
Scrivi $Z_n$, $B_n$ come nella dimostrazione del @thm:coh-uct. La successione @eq:coh-uct-split si spezza, quindi $C_{n+1} = Z_{n+1} \oplus D_{n+1}$, e $\partial$ manda $D_{n+1}$ isomorficamente su $B_n$. Per la forma normale di Smith (il @thm:snf-smith) applicata all'inclusione $B_n \subseteq Z_n$ di gruppi liberi di rango finito, esiste una base $z_1, \dots, z_k$ di $Z_n$ e interi $d_1, \dots, d_r \ge 1$ tali che $d_1 z_1, \dots, d_r z_r$ sia una base di $B_n$. Sia $c_i \in D_{n+1}$ l'elemento tale che $\partial c_i = d_i z_i$. Allora i $c_i$ formano una base di $D_{n+1}$. Facendo questo in ogni grado scrivi $C$ come somma diretta dei complessi $\mathbb{Z} z_i$ per $i > r$, con $\mathbb{Z}$ in grado $n$, e $\mathbb{Z} c_i \xrightarrow{d_i} \mathbb{Z} z_i$ per $i \le r$.

Per $\mathbb{Z}$ in grado $n$, l'omologia è $\mathbb{Z}$ in grado $n$ e la coomologia è $G = \operatorname{Hom}(\mathbb{Z}, G)$ in grado $n$. Il teorema vale. Per $\mathbb{Z} \xrightarrow{d} \mathbb{Z}$ nei gradi $n + 1$ e $n$, l'omologia è $\mathbb{Z}/d$ in grado $n$. Le cocatene sono $G \xrightarrow{d} G$ nei gradi $n$ e $n + 1$. Quindi $H^n = \{ g : d g = 0 \} \cong \operatorname{Hom}(\mathbb{Z}/d, G)$ e $H^{n+1} = G / d G \cong \operatorname{Ext}(\mathbb{Z}/d, G)$ per la @prop:coh-ext-cyclic. Il teorema vale ancora.

Omologia, coomologia, $\operatorname{Hom}(\cdot, G)$ e $\operatorname{Ext}(\cdot, G)$ mandano somme dirette finite in somme dirette (@prop:coh-ext-cyclic per $\operatorname{Ext}$). Quindi vale l'@eq:coh-uct per $C$.
:::

::: solution exr:coh-hom-ext-sequence
Poiché $F_0$ e $F_1$ sono liberi, un omomorfismo da $F_i$ è una scelta libera dei valori su una base. Quindi $\operatorname{Hom}(F_i, \cdot)$ trasforma la successione esatta breve $0 \to G' \to G \to G'' \to 0$ in una successione esatta breve. Considera $\operatorname{Hom}(F_0, G) \xrightarrow{r^*} \operatorname{Hom}(F_1, G)$ come un complesso di cocatene nei gradi $0$ e $1$. Ottieni allora una successione esatta breve di complessi di cocatene
$$ 0 \to \operatorname{Hom}(F, G') \to \operatorname{Hom}(F, G) \to \operatorname{Hom}(F, G'') \to 0 . $$
La sua coomologia in grado $1$ è $\operatorname{Ext}(A, \cdot)$ per la @def:coh-ext. In grado $0$ è $\ker r^*$. Un'applicazione $F_0 \to G$ che si annulla su $r(F_1) = \ker q$ si fattorizza attraverso $q$, in un solo modo. Quindi $\ker r^* \cong \operatorname{Hom}(A, G)$. La successione esatta lunga @eq:coh-long-exact è la successione a sei termini, e termina con $0$ poiché i complessi sono $0$ in grado $2$.

Per una seconda risoluzione, il @thm:coh-ext-well-defined con $\alpha = 1$ dà le applicazioni $f_0$, $f_1$. Inducono un'applicazione di catene tra i due complessi, per ogni gruppo di coefficienti, e queste applicazioni commutano con le applicazioni sui coefficienti. Per la naturalità dell'@eq:coh-long-exact le due successioni a sei termini coincidono. Per il teorema le applicazioni su $\operatorname{Ext}$ sono isomorfismi che non dipendono dalle scelte, quindi le applicazioni della successione non dipendono dalla risoluzione.

Per $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$ la successione diventa
$$ 0 \to \operatorname{Hom}(A, \mathbb{Z}) \xrightarrow{n} \operatorname{Hom}(A, \mathbb{Z}) \to \operatorname{Hom}(A, \mathbb{Z}/n) \to \operatorname{Ext}(A, \mathbb{Z}) \xrightarrow{n} \operatorname{Ext}(A, \mathbb{Z}) \to \operatorname{Ext}(A, \mathbb{Z}/n) \to 0 . $$
Per $A = \mathbb{Z}/m$ e $d = \gcd(m, n)$ ottieni $0 \to 0 \to 0 \to \mathbb{Z}/d \to \mathbb{Z}/m \xrightarrow{n} \mathbb{Z}/m \to \mathbb{Z}/d \to 0$.
:::

::: solution exr:coh-h1-direct
Sia $\varphi$ un $1$-cociclo. Tre fatti sui simplessi singolari danno le affermazioni.

1. Un $1$-simplesso costante $\kappa_1$ è il bordo del $2$-simplesso costante $\kappa_2$, poiché $\partial \kappa_2 = \kappa_1 - \kappa_1 + \kappa_1$. Quindi $\varphi(\kappa_1) = (\delta \varphi)(\kappa_2) = 0$.
2. Un'omotopia di cammini a estremi fissi, da $\lambda$ a $\lambda'$, è un'applicazione di un quadrato. Tagliando il quadrato in due triangoli ottieni una $2$-catena con bordo $\lambda - \lambda'$ più $1$-simplessi costanti. Quindi $\varphi(\lambda) = \varphi(\lambda')$.
3. Per cammini $\lambda$ e $\mu$ con $\lambda(1) = \mu(0)$ esiste un $2$-simplesso singolare $\tau$ con facce $\mu$, $\lambda \cdot \mu$ e $\lambda$, tale che $\partial \tau = \mu - \lambda \cdot \mu + \lambda$. Allora $\varphi(\lambda \cdot \mu) = \varphi(\lambda) + \varphi(\mu)$. Con le parti 1 e 2, $\varphi(\bar{\lambda}) = - \varphi(\lambda)$ per il cammino inverso.

Per le parti 2 e 3, $[\gamma] \mapsto \varphi(\gamma)$ è un omomorfismo ben definito $\pi_1(X, x_0) \to \mathbb{Z}$. Se $\varphi = \delta g$, allora $\varphi(\gamma) = g(x_0) - g(x_0) = 0$ per ogni laccio, quindi l'omomorfismo dipende solo dalla classe di $\varphi$.

Scegli per ogni $x \in X$ un cammino $\alpha_x$ da $x_0$ a $x$, con $\alpha_{x_0}$ costante. Supponi $\varphi(\gamma) = 0$ per tutti i lacci. Per un cammino $\sigma$ da $x$ a $y$, il laccio $\alpha_x \cdot \sigma \cdot \bar{\alpha}_y$ dà $\varphi(\sigma) = \varphi(\alpha_y) - \varphi(\alpha_x)$. Quindi $\varphi = \delta g$ con $g(x) = \varphi(\alpha_x)$, e l'applicazione è iniettiva. Per la suriettività, sia $\psi \colon \pi_1(X, x_0) \to \mathbb{Z}$ un omomorfismo e poni $\varphi(\sigma) = \psi[\alpha_{\sigma(0)} \cdot \sigma \cdot \bar{\alpha}_{\sigma(1)}]$. Per un $2$-simplesso singolare $\tau$, i tre lacci delle sue facce si compongono in un laccio nullomotopo attraverso $\tau$, quindi $(\delta \varphi)(\tau) = 0$. Per un laccio $\gamma$ in $x_0$, $\varphi(\gamma) = \psi[\gamma]$.
:::

::: solution exr:coh-circle-graphs
Scrivi $w(f) = (\deg (f \circ \gamma_e))_e$. Un'omotopia di applicazioni induce un'omotopia dei lacci $f \circ \gamma_e$, quindi $w$ è definita sulle classi (@prop:fgrp-circle-classes). È un omomorfismo per l'@eq:coh-degree-product.

*Suriettiva.* Dati gli interi $n_e$, sia $f = 1$ su $T$ e sul lato $e$ fai avvolgere $f$ $n_e$ volte, come nel passo 1 della dimostrazione del @thm:coh-circle-maps. Allora $w(f) = (n_e)$.

*Iniettiva.* Sia $w(f) = 0$. Per il @thm:svk-graph-free ogni laccio in $x_0$ è omotopo a un prodotto dei lacci $\gamma_e$ e dei loro inversi. Quindi $f \circ \gamma$ ha grado $0$ per ogni laccio $\gamma$ ed è nullomotopo. Un grafo è connesso per archi e localmente connesso per archi, quindi per il @thm:covr-lifting-criterion $f$ si solleva a $\tilde{f} \colon X \to \mathbb{R}$. Allora $F_s = \exp \circ ((1 - s) \tilde{f})$ è un'omotopia da $f$ all'applicazione costante $1$.

Le cocatene del grafo sono $\mathbb{Z}^V$ e $\mathbb{Z}^E$. Poiché $X$ è connesso, $\ker \delta^0$ è formato dalle costanti, quindi $\delta^0$ ha rango $V - 1$. Per il @thm:coh-uct, $H^1(X) \cong \operatorname{Hom}(H_1(X), \mathbb{Z})$ è libero, e il suo rango è $E - (V - 1)$. Quindi tutti e due i membri del @thm:coh-circle-maps sono $\mathbb{Z}^{E - V + 1}$.
:::

::: solution exr:coh-alexander
Se $\varphi$ e $\varphi'$ si annullano sulle tuple piccole dei ricoprimenti $\mathcal{U}$ e $\mathcal{U}'$, allora $\varphi + \varphi'$ si annulla sulle tuple piccole del ricoprimento formato dagli insiemi $U \cap U'$. Ogni faccia di una tupla $\mathcal{U}$-piccola è $\mathcal{U}$-piccola, quindi anche $\delta \varphi$ è localmente nulla. Quindi le funzioni localmente nulle formano un sottocomplesso.

Una 0-cocatena localmente nulla si annulla in ogni punto, poiché ogni punto sta in un insieme del ricoprimento. Quindi il quoziente in grado $0$ è $\bar{C}^0$ e $H^0_{AS}$ è il gruppo delle $\varphi \colon X \to G$ con $\delta \varphi$ localmente nulla. Questo significa che esiste un ricoprimento aperto $\mathcal{U}$ tale che $\varphi(x_1) = \varphi(x_0)$ ogni volta che $x_0$ e $x_1$ appartengono a uno stesso insieme di $\mathcal{U}$. Questo vale esattamente quando $\varphi$ è localmente costante.

Su $X = \{ 0 \} \cup \{ 1/k \}$ una funzione localmente costante è costante vicino a $0$, quindi assume il valore $\varphi(0)$ in ogni $1/k$ per tutti i $k$ abbastanza grandi. Una funzione così è determinata da un numero finito di valori, quindi $H^0_{AS}(X; \mathbb{Z})$ è numerabile. Per l'@exr:coh-h0, $H^0(X; \mathbb{Z})$ non è numerabile. La teoria di Alexander vede il punto limite $0$, mentre la coomologia singolare non lo vede.
:::

::: solution exr:coh-group-extensions
Scrivi l'estensione come $0 \to G \xrightarrow{i} E \xrightarrow{p} A \to 0$ e la risoluzione come $0 \to F_1 \xrightarrow{r} F_0 \xrightarrow{q} A \to 0$.

*La classe.* Poiché $F_0$ è libero, $q$ si solleva a $f_0 \colon F_0 \to E$ con $p f_0 = q$ (per il @thm:modh-free-universal). Allora $p f_0 r = q r = 0$, quindi $f_0 r = i f_1$ per un opportuno $f_1 \colon F_1 \to G$. Un altro sollevamento è $f_0 + i g$ con $g \colon F_0 \to G$, e questo trasforma $f_1$ in $f_1 + g r = f_1 + r^* g$. Quindi la classe di $f_1$ in $\operatorname{Ext}(A, G)$ è ben definita. Un'equivalenza di estensioni manda sollevamenti in sollevamenti, quindi estensioni equivalenti danno la stessa classe. Per l'estensione che si spezza $E = G \oplus A$ il sollevamento $f_0 = (0, q)$ dà $f_1 = 0$.

*Suriettiva.* Dato $\phi \colon F_1 \to G$, sia $E_\phi$ il quoziente di $G \oplus F_0$ per gli elementi $(\phi(x), - r(x))$. Sia $i(g)$ la classe di $(g, 0)$ e sia $p$ l'applicazione che manda la classe di $(g, y)$ in $q(y)$. L'applicazione $p$ è ben definita e suriettiva. Se $q(y) = 0$, allora $y = r(x)$ e $(g, r(x))$ ha la classe di $(g + \phi(x), 0)$, quindi $\ker p = i(G)$. Se $(g, 0) = (\phi(x), - r(x))$, allora $r(x) = 0$, quindi $x = 0$ e $g = 0$, e $i$ è iniettiva. Il sollevamento $f_0$ che manda $y$ nella classe di $(0, y)$ dà $f_0 r = i \phi$. Quindi $E_\phi$ ha la classe di $\phi$.

*Iniettiva.* Data un'estensione $E$ con il sollevamento $f_0$ e l'applicazione $f_1$, l'applicazione $E_{f_1} \to E$ che manda la classe di $(g, y)$ in $i(g) + f_0(y)$ è ben definita, poiché $i f_1 (x) - f_0 r(x) = 0$. È l'identità su $G$ e su $A$, quindi è un isomorfismo per la @prop:exc-five-lemma. Se due estensioni hanno la stessa classe, possiamo scegliere i loro sollevamenti con lo stesso $f_1$, così tutte e due sono equivalenti a $E_{f_1}$.

Per $A = G = \mathbb{Z}/p$ e la risoluzione $\mathbb{Z} \xrightarrow{p} \mathbb{Z}$, poni $\phi(1) = k$. Per $k = 0$ l'estensione si spezza. Per $k \ne 0$ la classe $y$ di $(0, 1)$ soddisfa $p y$ uguale alla classe di $(0, p)$, che è $i(k) \ne 0$, quindi $E_\phi \cong \mathbb{Z}/p^2$. Le $p$ estensioni sono quella scissa e, per $j = 1, \dots, p - 1$, le successioni $0 \to \mathbb{Z}/p \to \mathbb{Z}/p^2 \to \mathbb{Z}/p \to 0$ con la prima applicazione $1 \mapsto j p$ e la seconda applicazione la riduzione. Non sono equivalenti tra loro, benché i loro gruppi centrali siano isomorfi.
:::
