---
title: Soluzioni
source: content/F6-category-theory/11-kan-extensions/solutions.md
source_hash: "ac89abb2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:kan-induced
1. Per l'@eq:kan-counts, $|G \times_H X| = [G : H] \, |X| = 2 \cdot 2 = 4$. Qui $X$ è $H$ che agisce su sé stesso, quindi $[g, h] \mapsto g + h$ è un isomorfismo con $G$ che agisce su sé stesso, e c'è $1$ orbita.
2. La relazione $(g h, x) \sim (g, h \cdot x)$ mantiene $x$ in $X$ o in $X'$, quindi ogni classe sta in $G \times X$ oppure in $G \times X'$. L'applicazione che manda la classe di $(g, x)$ nella stessa classe in $G \times_H X$ o in $G \times_H X'$ è una biiezione e commuta con l'azione di $G$.
3. Per $H = \{e\}$, la condizione $\varphi(h g) = h \cdot \varphi(g)$ vale per tutte le applicazioni. Quindi $\operatorname{Hom}_H(G, X)$ è l'insieme di tutte le applicazioni $G \to X$, con $2^3 = 8$ elementi.
:::

::: answer chk:kan-definition
1. Una trasformazione $\alpha \colon F \Rightarrow S K$ dà $\beta = \alpha K^{-1} \colon F K^{-1} \Rightarrow S$, e $\beta K = \alpha$. Viceversa $\beta K = \alpha$ impone $\beta = \alpha K^{-1}$. Quindi $\beta \mapsto \beta K$ è una biiezione, che è l'@eq:kan-left con $\eta = 1$. L'estensione di Kan destra è duale.
2. Esiste esattamente una trasformazione dal funtore vuoto a $S \circ K$. Esiste esattamente una trasformazione dal funtore costante $0$ a $S$, poiché ogni componente $0 \to S(d)$ è unica. Quindi entrambi i membri dell'@eq:kan-left hanno un elemento.
3. Per il duale dell'@eq:kan-pointwise, $(\operatorname{Ran}_K F)(0)$ è il limite su $(0 \downarrow K)$, che ha un oggetto, quindi è $1$. Non esiste un morfismo $1 \to 0$ in $\mathsf{2}$, quindi $(1 \downarrow K)$ è vuota e $(\operatorname{Ran}_K F)(1)$ è l'oggetto terminale $2$. Quindi $\operatorname{Ran}_K F$ manda $0 \to 1$ in $1 \le 2$.
:::

::: answer chk:kan-pointwise
1. Poiché $0 \le K(c)$ per ogni $c$, gli oggetti sono $x$, $y$ e $z$, ciascuno con l'unico morfismo $0 \to K(c)$. I morfismi sono le $3$ identità e $x \to z$ e $y \to z$. Il limite è l'insieme delle terne $(a, b, c)$ con $a = c$ e $b = c$, quindi ha $2$ elementi.
2. La categoria $(K \downarrow d)$ è vuota, quindi $(\operatorname{Lan}_K F)(d)$ è un oggetto iniziale di $\mathcal{E}$.
3. La categoria $(i \downarrow \ast)$ è la categoria discreta sui $2$ elementi di $G$, quindi $(\operatorname{Lan}_i X)(\ast) = G \times X$ ha $6$ elementi. Dualmente, $(\operatorname{Ran}_i X)(\ast)$ è il prodotto di $2$ copie di $X$, con $3^2 = 9$ elementi.
:::

::: answer chk:kan-adjoints
1. La categoria $(4 \downarrow G)$ è $\{y : 4 \le 3 y\} = \{2\}$, e il suo limite in $Q$ è il suo elemento minimo $2$. Quindi $(\operatorname{Ran}_G 1_Q)(4) = 2 = \lceil 4/3 \rceil = F(4)$.
2. Per il @thm:kan-adjoints con $F = \Delta$ e $G$ il funtore prodotto, $(A, B) \mapsto A \times B$ è $\operatorname{Lan}_{\Delta} 1_{\mathsf{Set}}$. L'unità $X \to X \times X$ è l'applicazione diagonale $x \mapsto (x, x)$.
3. Per l'@eq:kan-pointwise, $(\operatorname{Lan}_c \{\ast\})(d)$ è il coprodotto di un punto per ogni morfismo $1 \to d$. Quindi è $\varnothing$ in $0$ e un punto in $1$, cioè $\operatorname{Hom}(1, -)$.
:::

::: answer chk:kan-density
1. Gli oggetti sono $(0, b)$, $(1, a)$ e $(1, a')$. Poiché $P(u)(a) = P(u)(a') = b$, i morfismi che non sono identità sono $u \colon (0, b) \to (1, a)$ e $u \colon (0, b) \to (1, a')$.
2. La categoria degli elementi ha gli oggetti $(0, v)$ e $(1, e)$, e i morfismi $s, t \colon (0, v) \to (1, e)$. Quindi il colimite incolla entrambi gli estremi di un intervallo in un punto, e il risultato è una circonferenza.
3. Un arco da $x$ a $x$ è un cammino $\gamma \colon [0, 1] \to X$ con $\gamma(0) = \gamma(1) = x$, cioè un cappio in $x$.
:::

::: answer chk:kan-coends
1. Il gruppo $\mathbb{Z}/3$ è abeliano, quindi ogni classe di coniugio ha un elemento e il centro è tutto il gruppo. Il coend e l'end hanno entrambi $3$ elementi.
2. Il coend è $\{1_0, 1_1\}$ rispetto alla relazione per $u \colon 0 \to 1$, che usa gli elementi di $\mathcal{C}(1, 0) = \varnothing$. Quindi il coend ha $2$ elementi. L'end è dato dalle famiglie $(x_0, x_1)$ con $x_c = 1_c$, e la condizione per $u$ si legge $u = u$, quindi l'end ha $1$ elemento, la trasformazione identità.
3. L'applicazione $[a, h] \mapsto a h$ è ben definita, poiché $(a h', h)$ e $(a, h' h)$ vanno entrambi in $a h' h$. L'applicazione $a \mapsto [a, e]$ è la sua inversa, poiché $[a, h] = [a h, e]$.
:::

::: answer chk:kan-compute
1. Ogni oggetto $c$ della catena ha un morfismo $c \to 2$, e $(K \downarrow 2)$ è la catena stessa, con $3$ oggetti e $6$ morfismi.
2. Il coequalizzatore di $(0, 1)$ e $(1, 2)$ incolla $0$ con $1$ e $1$ con $2$. Quindi Lan ha $1$ elemento nel vertice del cono.
3. Per $g \colon d \to e$ e un oggetto $(c, a)$ di $(e \downarrow K)$, il morfismo $a \colon e \to K(c)$ si compone con $g$ solo a sinistra. Quindi $a \circ g \colon d \to K(c)$ è un oggetto di $(d \downarrow K)$, mentre $g \circ a$ non è definito.
:::

## Esercizi

::: solution exr:kan-restriction-functor
Le componenti di $\beta K$ sono $\beta_{K(c)}$ e sono naturali poiché $\beta$ è naturale nei morfismi $K(f)$. Allora $(\beta' \circ \beta) K = \beta' K \circ \beta K$ e $1_S K = 1_{S K}$, in ogni componente. Un $G$-insieme è un funtore $\mathsf{B}G \to \mathsf{Set}$ per la @prop:fnt-actions, e un'applicazione equivariante è una trasformazione naturale. Quindi la restrizione è $i^\ast$ per $i \colon \mathsf{B}H \to \mathsf{B}G$, ed è un funtore.
:::

::: solution exr:kan-colimit-point
Per la @prop:kan-limits, $\operatorname{Lan}_{!} F$ è il coprodotto, con $2 + 3 + 4 = 9$ elementi, e l'unità è data dalle tre coproiezioni. L'estensione di Kan destra è il prodotto, con $2 \cdot 3 \cdot 4 = 24$ elementi, e la counità è data dalle tre proiezioni.
:::

::: solution exr:kan-trivial-induced
L'applicazione $[g, x] \mapsto (g H, x)$ è ben definita, poiché $(g h, x)$ e $(g, h \cdot x) = (g, x)$ vanno entrambi in $(g H, x)$. L'applicazione $(g H, x) \mapsto [g, x]$ è ben definita, poiché $[g h, x] = [g, h \cdot x] = [g, x]$, ed è l'inversa. Entrambe commutano con l'azione di $G$. Per $|X| = 3$, il $G$-insieme ha $3 \cdot 3 = 9$ elementi, in $3$ orbite $G/H \times \{x\}$ di $3$ elementi ciascuna.
:::

::: solution exr:kan-comma-identity
Un oggetto di $(1_{\mathcal{D}} \downarrow d)$ è una coppia $(c, a)$ con $a \colon c \to d$. Un morfismo $(c, a) \to (d, 1_d)$ è un $h$ con $1_d \circ h = a$, quindi $h = a$ è l'unico. Quindi $(d, 1_d)$ è terminale. Un colimite su una categoria con un oggetto terminale $t$ è il valore in $t$, quindi l'@eq:kan-pointwise dà $(\operatorname{Lan}_{1} F)(d) = F(d)$, con $\eta$ l'identità. Allo stesso modo, $(d, 1_d)$ è iniziale in $(d \downarrow 1_{\mathcal{D}})$, e il limite è $F(d)$.
:::

::: solution exr:kan-induced-orbits
La relazione $(g h, x) \sim (g, h \cdot x)$ è già una relazione di equivalenza, poiché $H$ è un gruppo. Quindi $[g, x] = [e, x']$ esattamente quando $g \in H$ e $x' = g \cdot x$. Ogni classe $[g, x] = g \cdot [e, x]$ sta nell'orbita di $[e, x]$. Le orbite di $[e, x]$ e $[e, x']$ si incontrano esattamente quando $[e, x'] = [g, x]$ per un certo $g$, cioè quando $x' \in H x$. Questo dà la biiezione tra le orbite. Inoltre $g \cdot [e, x] = [e, x]$ esattamente quando $g \in H$ e $g \cdot x = x$, quindi lo stabilizzatore è $H_x$. Per la biiezione orbita-stabilizzatore, l'orbita di $[e, x]$ è isomorfa a $G/H_x$. Quindi $|G \times_H X| = \sum [G : H_x] = [G : H] \sum [H : H_x] = [G : H] \, |X|$, con un termine per ogni orbita $H x$ di $H$, poiché $[H : H_x] = |H x|$.
:::

::: solution exr:kan-coinduced
Sia $s = (1\,2)$ e $t = (1\,2\,3)$. Le classi laterali destre di $H$ sono $H$, $H t$ e $H t^2$. Un'applicazione $\varphi$ è determinata dai valori $(\varphi(e), \varphi(t), \varphi(t^2)) \in \{0, 1\}^3$, e poi $\varphi(s g) = 1 - \varphi(g)$. Quindi ci sono $8$ applicazioni. Il gruppo agisce tramite $(g' \cdot \varphi)(g) = \varphi(g g')$. Le due applicazioni costanti su $\{e, t, t^2\}$ sono fissate da $t$, e formano un'orbita di $2$ elementi. Le altre $6$ applicazioni formano un'orbita, su cui $S_3$ agisce liberamente.
:::

::: solution exr:kan-discrete-inclusion
La categoria $(K \downarrow 0)$ ha l'unico oggetto $(0, 1_0)$, quindi $(\operatorname{Lan}_K F)(0) = A$. La categoria $(K \downarrow 1)$ è discreta, con gli oggetti $(0, u)$ e $(1, 1_1)$, quindi $(\operatorname{Lan}_K F)(1) = A \sqcup B$, e l'applicazione su $u$ è l'inclusione di $A$. Dualmente, $(0 \downarrow K)$ è discreta con due oggetti e $(1 \downarrow K)$ ne ha uno, quindi $\operatorname{Ran}_K F$ è la proiezione $A \times B \to B$. Le cardinalità sono $2$ e $5$ per Lan, e $6$ e $3$ per Ran.
:::

::: solution exr:kan-discrete-presheaf
Un morfismo di $\operatorname{el}(P)$ è un morfismo di $\mathcal{C}$, quindi è un'identità, e $\operatorname{el}(P)$ è discreta. Un colimite su una categoria discreta è un coprodotto. Quindi l'@eq:kan-density diventa $P \cong \coprod_c \coprod_{p \in P(c)} \mathsf{y}(c)$, con $|P(c)|$ copie di $\mathsf{y}(c)$.
:::

::: solution exr:kan-end-nat-compute
Il prodotto ha $2^2 \cdot 2 = 8$ famiglie $(\alpha_0, \alpha_1)$. La condizione per $u$ è $G(u) \circ \alpha_0 = \alpha_1 \circ F(u)$, cioè $\alpha_0(x) = \alpha_1(0)$ per entrambi i valori di $x$. Quindi $\alpha_0$ è costante con valore $\alpha_1(0)$, e l'end ha $2$ famiglie.
:::

::: solution exr:kan-adjoint-pointwise
Scegli i colimiti del @thm:kan-pointwise per ogni $F$, e sia $(\operatorname{Lan}_K F, \eta^F)$ il risultato. Per $\tau \colon F \Rightarrow F'$, l'@eq:kan-left dà esattamente un $\operatorname{Lan}_K \tau$ con $(\operatorname{Lan}_K \tau) K \circ \eta^F = \eta^{F'} \circ \tau$. L'unicità dà $\operatorname{Lan}_K(\tau' \circ \tau) = \operatorname{Lan}_K \tau' \circ \operatorname{Lan}_K \tau$ e $\operatorname{Lan}_K 1 = 1$. Ciascun $(\operatorname{Lan}_K F, \eta^F)$ è una freccia universale da $F$ a $K^\ast$, quindi per il @thm:adj-universal-arrows si ha $\operatorname{Lan}_K \dashv K^\ast$, con unità $\eta$.
:::

::: solution exr:kan-ran-pointwise
Per ogni $d$, sia $(R(d), \rho^d)$ un limite di $F \circ P_d$ su $(d \downarrow K)$. Per $g \colon d \to d'$, la famiglia $\rho^d_{(c, a \circ g)}$ sugli oggetti $(c, a)$ di $(d' \downarrow K)$ è un cono, e $R(g) \colon R(d) \to R(d')$ è l'unico morfismo con $\rho^{d'}_{(c, a)} \circ R(g) = \rho^d_{(c, a \circ g)}$. L'unicità fa di $R$ un funtore. Poni $\varepsilon_c = \rho^{K(c)}_{(c, 1_{K(c)})}$. Dati $S$ e $\alpha \colon S K \Rightarrow F$, i morfismi $\alpha_c \circ S(a) \colon S(d) \to F(c)$ formano un cono, poiché $F(h) \circ \alpha_c \circ S(a) = \alpha_{c'} \circ S(K(h) \circ a)$. Quindi esiste esattamente un $\beta_d$ con $\rho^d_{(c, a)} \circ \beta_d = \alpha_c \circ S(a)$. Sia $R(g) \circ \beta_d$ sia $\beta_{d'} \circ S(g)$ danno $\alpha_c \circ S(a \circ g)$ dopo ogni $\rho^{d'}_{(c, a)}$, quindi $\beta$ è naturale. In $(c, 1_{K(c)})$ si ottiene $\varepsilon_c \circ \beta_{K(c)} = \alpha_c$. Viceversa, ogni $\beta$ con $\varepsilon \circ \beta K = \alpha$ soddisfa $\rho^d_{(c, a)} \circ \beta_d = \varepsilon_c \circ R(a) \circ \beta_d = \varepsilon_c \circ \beta_{K(c)} \circ S(a)$, quindi è quello di sopra.
:::

::: solution exr:kan-density-covariant
Il funtore $F$ è un prefascio su $\mathcal{C}^{\mathrm{op}}$. Per esso, un morfismo $(c', p') \to (c, p)$ della categoria degli elementi è un morfismo $f \colon c \to c'$ di $\mathcal{C}$ con $F(f)(p) = p'$. Questo è un morfismo $(c, p) \to (c', p')$ di $\operatorname{el}(F)$ nel senso della @def:yon-elements, quindi la categoria degli indici è $\operatorname{el}(F)^{\mathrm{op}}$. Il prefascio rappresentabile di $c$ su $\mathcal{C}^{\mathrm{op}}$ è $\operatorname{Hom}_{\mathcal{C}}(c, -)$. Quindi il @thm:kan-density per $\mathcal{C}^{\mathrm{op}}$ dà $F \cong \operatorname{colim} \operatorname{Hom}(c, -)$ su $\operatorname{el}(F)^{\mathrm{op}}$. La coproiezione in $(c, p)$ è la trasformazione $f \mapsto F(f)(p)$ del @cor:yon-covariant.
:::

::: solution exr:kan-yoneda-unique
Per il punto 2, un morfismo dal colimite dell'@eq:kan-realization a $e$ è un cocono. È una famiglia $\varphi_{(c, p)} \in \mathcal{E}(F(c), e) = R(e)(c)$ con $\varphi_{(c', p')} \circ F(f) = \varphi_{(c, p)}$ per ogni $f \colon (c, p) \to (c', p')$. La condizione dice $R(e)(f)(\varphi_{(c', p')}) = \varphi_{(c, p)}$ quando $P(f)(p') = p$. Quindi la famiglia $p \mapsto \varphi_{(c, p)}$ è una trasformazione naturale $P \Rightarrow R(e)$, e ogni trasformazione dà un cocono. La biiezione è naturale in $P$ ed $e$.

Ora poni $\Phi(F) = \operatorname{Lan}_{\mathsf{y}} F$, un funtore di $F$ per l'unicità nell'@eq:kan-left, come nell'@exr:kan-adjoint-pointwise. Conserva i colimiti, poiché è un aggiunto sinistro per il @thm:kan-yoneda-extension. Poni $\Psi(L) = L \circ \mathsf{y}$. L'unità dà $F \cong \Psi \Phi(F)$, naturale in $F$, per il punto 1. Il punto 3 dà $\Phi \Psi(L) \cong L$. Questo isomorfismo deriva dall'@eq:kan-left applicata all'isomorfismo $L \circ \mathsf{y} \cong L \circ \mathsf{y}$, quindi è naturale in $L$. I funtori che conservano i colimiti formano una sottocategoria piena, quindi $\Phi$ e $\Psi$ sono equivalenze inverse.
:::

::: solution exr:kan-prove-adjoints
L'applicazione $\beta_Y$ va da $A G(Y)$ a $S(Y)$, ed è naturale in $Y$ come composto di trasformazioni naturali. La naturalità di $\alpha$ in $\eta_X$ e l'identità triangolare $\varepsilon_{F(X)} \circ F(\eta_X) = 1$ del @thm:adj-unit-counit danno
$$ \beta_{F(X)} \circ A(\eta_X) = S(\varepsilon_{F(X)}) \circ S F(\eta_X) \circ \alpha_X = \alpha_X . $$
Quindi $\beta F \circ A \eta = \alpha$. Viceversa, sia $\beta'$ una qualsiasi trasformazione con $\beta' F \circ A \eta = \alpha$. L'altra identità triangolare $G(\varepsilon_Y) \circ \eta_{G(Y)} = 1$ e la naturalità di $\beta'$ in $\varepsilon_Y$ danno
$$ \beta'_Y = \beta'_Y \circ A G(\varepsilon_Y) \circ A(\eta_{G(Y)}) = S(\varepsilon_Y) \circ \beta'_{F G(Y)} \circ A(\eta_{G(Y)}) = S(\varepsilon_Y) \circ \alpha_{G(Y)} . $$
Quindi $\beta' = \beta$.
:::

::: solution exr:kan-realization
Sia $F$ il funtore che manda $[n]$ nel simplesso standard $\Delta^n = \{t \in \mathbb{R}^{n+1} : t_i \ge 0, \sum t_i = 1\}$, e un'applicazione monotona nell'applicazione affina sui vertici. Per l'@eq:kan-realization, la realizzazione di un insieme simpliciale $X$ è il colimite dei simplessi $\Delta^n$, uno per ogni $n$-simplesso $x$ di $X$, incollati lungo le facce e le degenerazioni. Per $X = \mathsf{y}([n])$, la categoria degli elementi ha l'oggetto terminale $([n], 1_{[n]})$, quindi il colimite è $\Delta^n$. Per il punto 2 del @thm:kan-yoneda-extension, l'aggiunto destro manda uno spazio $T$ nell'insieme simpliciale con gli $n$-simplessi $\operatorname{Hom}(\Delta^n, T)$, il complesso singolare.
:::

::: solution exr:kan-nerve
Per il punto 2 del @thm:kan-yoneda-extension, $R(\mathcal{A})([n]) = \operatorname{Hom}([n], \mathcal{A})$, le stringhe di $n$ morfismi componibili di $\mathcal{A}$. Questo è il nervo. Un'applicazione tra nervi manda oggetti in oggetti e morfismi in morfismi, e i $2$-simplessi la obbligano a conservare i composti. Un $n$-simplesso è determinato dai suoi $n$ spigoli successivi, quindi l'applicazione deriva da esattamente un funtore, e il nervo è pienamente fedele. L'aggiunto sinistro è il colimite delle catene $[n]$ sui simplessi di $X$. Ciascuna catena $[n]$ è generata dai suoi spigoli $i \to i + 1$. Quindi il colimite è la categoria generata dai $1$-simplessi, con $h = g \circ f$ per ogni $2$-simplesso con facce $f$, $g$ e $h$, e con ogni $1$-simplesso degenere come identità.
:::

::: solution exr:kan-compute
Un programma costruisce $K$ e le applicazioni casuali come nel test `TestCoequalizerAsLan`, chiama `Lan` e `Ran`, e confronta `L.Size[2]` con il conteggio di `finlim.Coequalizer`. Nessun morfismo va da $2$ a $0$ o a $1$, quindi $(2 \downarrow K)$ è vuota. Il limite su una categoria vuota è un oggetto terminale, quindi Ran in $2$ ha un elemento.
:::

::: solution exr:kan-lean
L'aggiunzione è `L.lanAdjunction H`:

```lean
import Mathlib.CategoryTheory.Functor.KanExtension.Adjunction
open CategoryTheory

example {C D H : Type*} [Category C] [Category D] [Category H] (L : C ⥤ D)
    [∀ F : C ⥤ H, L.HasLeftKanExtension F] :
    Nonempty (L.lan ⊣ (Functor.whiskeringLeft C D H).obj L) :=
  ⟨L.lanAdjunction H⟩
```

L'enunciato usa `Nonempty`, poiché un'aggiunzione è un dato e `lanAdjunction` non è calcolabile.

:::
