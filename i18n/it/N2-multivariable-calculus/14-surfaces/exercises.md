---
title: Esercizi
source: content/N2-multivariable-calculus/14-surfaces/exercises.md
source_hash: "6ffa46fe"
translator: agent
reviewed_by: ""
---

::: exercise exr:surf-normal-compute {level=1}
Calcola il vettore normale $\mathbf{N} = \mathbf{r}_u \times \mathbf{r}_v$ e la sua lunghezza.

1. Il piano $\mathbf{r}(u, v) = (u, \ v, \ 2u + 3v)$.
2. Il paraboloide $\mathbf{r}(u, v) = (u \cos v, \ u \sin v, \ u^2)$.
3. L'elicoide $\mathbf{r}(u, v) = (u \cos v, \ u \sin v, \ v)$.
:::

::: exercise exr:surf-cone-area {level=1}
1. Usa la parametrizzazione dell'@ex:surf-cylinder-cone per calcolare l'area del cono $z = \sqrt{x^2 + y^2}$, $0 \le z \le h$.
2. Taglia il cono lungo una retta che parte dal vertice e stendilo sul piano. Si ottiene un settore di disco il cui raggio è l'apotema $\ell$ del cono. Dimostra che la sua area è $\pi \rho \ell$, dove $\rho$ è il raggio della circonferenza di base, e confronta con il punto 1.
3. Calcola l'area della sfera di raggio $a$ con la formula dell'@eq:surf-revolution-area per le superfici di rotazione.
:::

::: exercise exr:surf-graph-area {level=1}
Calcola l'area del grafico.

1. $z = 1 + 2x + 2y$ sul quadrato $[0, 1]^2$.
2. $z = xy$ sul disco unitario.
3. $z = \tfrac{2}{3} \big( x^{3/2} + y^{3/2} \big)$ sul quadrato $[0, 1]^2$.
:::

::: exercise exr:surf-regular {level=1}
Stabilisci se l'applicazione è una parametrizzazione regolare. In caso contrario, indica quale condizione non è soddisfatta e dove.

1. $\mathbf{r}(u, v) = (u + v, \ u - v, \ uv)$ su $[0, 1]^2$.
2. $\mathbf{r}(u, v) = (\cos u, \ \sin u, \ v)$ su $[0, 4\pi] \times [0, 1]$.
3. $\mathbf{r}(u, v) = (u^2, \ v, \ 0)$ su $[-1, 1] \times [0, 1]$.
:::

::: exercise exr:surf-torus-area {level=2}
Il toro dell'@eq:surf-torus ha una metà esterna, dove $-\pi/2 \le v \le \pi/2$, e una metà interna, dove $\pi/2 \le v \le 3\pi/2$. Calcola l'area di ciascuna metà. Quale metà è più grande e perché? Verifica che la somma sia $4\pi^2 a R$.
:::

::: exercise exr:surf-radial-flux {level=2}
1. Sia $p$ un numero reale e $\mathbf{F}(\mathbf{x}) = \mathbf{x} / \lVert \mathbf{x} \rVert^p$. Calcola il flusso di $\mathbf{F}$ uscente dalla sfera di raggio $a$. Per quali valori di $p$ il flusso non dipende da $a$?
2. Calcola il flusso di $\mathbf{F}(x, y, z) = (x, y, z)$ uscente dal cilindro chiuso $x^2 + y^2 \le a^2$, $0 \le z \le h$: la superficie laterale e i due dischi. Confronta il risultato con il volume del cilindro.
:::

::: exercise exr:surf-integral-practice {level=2}
Calcola gli integrali di superficie.

1. $\iint_S (x^2 + y^2) \, dS$, dove $S$ è la sfera di raggio $a$. Usa la parametrizzazione dell'@ex:surf-sphere e confronta con il @chk:surf-integral.
2. $\iint_S z \, dS$, dove $S$ è il cono $z = \sqrt{x^2 + y^2}$, $0 \le z \le 1$.
3. $\iint_S \sqrt{x^2 + y^2} \, dS$, dove $S$ è l'elicoide dell'@exr:surf-normal-compute con $0 \le u \le 1$ e $0 \le v \le 2\pi$.
:::

::: exercise exr:surf-flux-graph {level=2}
Sia $S$ la parte del paraboloide $z = 1 - x^2 - y^2$ con $z \ge 0$, orientata verso l'alto, e sia $\mathbf{F}(x, y, z) = (x, y, z)$.

1. Calcola $\iint_S \mathbf{F} \cdot d\mathbf{S}$ con l'@eq:surf-graph-flux.
2. Calcola il flusso di $\mathbf{F}$ attraverso il disco unitario nel piano $z = 0$, orientato verso il basso.
3. Le due superfici delimitano un solido. Confronta il flusso totale uscente con il volume $\pi/2$ del solido.
:::

::: exercise exr:surf-helicoid-area {level=2}
Calcola l'area dell'elicoide $\mathbf{r}(u, v) = (u \cos v, \ u \sin v, \ v)$ con $0 \le u \le 1$ e $0 \le v \le 2\pi$. Puoi usare
$$ \int \sqrt{1 + u^2} \, du = \tfrac{1}{2} \Big( u \sqrt{1 + u^2} + \ln \big( u + \sqrt{1 + u^2} \big) \Big) . $$
:::

::: exercise exr:surf-area-compute {level=2 compute=true}
Usa la funzione `Area` degli esempi, oppure scrivi la tua regola del punto medio.

1. Calcola l'area dell'ellissoide $x^2/4 + y^2/4 + z^2 = 1$ con la parametrizzazione $(2 \sin\varphi \cos\theta, \ 2 \sin\varphi \sin\theta, \ \cos\varphi)$ per $m = n = 10, 20, 40, 80$. Confronta con il valore esatto $34.6875\ldots$ e stima come l'errore dipende da $m$.
2. Calcola l'area del grafico di $\sin x \sin y$ sul quadrato $[0, \pi]^2$ con tre cifre decimali. Confrontala con l'area $\pi^2$ del quadrato.
:::

::: exercise exr:surf-schwarz-lantern {level=3}
Sia $A(m, n)$ l'area della lanterna di Schwarz della @prop:schwarz-lantern.

1. Dimostra che $A(m, n) \ge 2mn \sin(\pi/m) (1 - \cos(\pi/m))$ e deduci che $A(m, m^3) \to \infty$ quando $m \to \infty$.
2. Sia $c > 0$ e sia $n_m$ l'intero più vicino a $c m^2$. Dimostra che $A(m, n_m) \to 2\pi \sqrt{1 + c^2 \pi^4/4}$. Deduci che ogni numero $\ge 2\pi$ è il limite delle aree di una successione di lanterne i cui triangoli diventano arbitrariamente piccoli.
3. Sia $\alpha_m$ l'angolo tra il versore normale di un triangolo di $L(m, m^3)$ e la normale del cilindro nel punto medio della sua base. Dimostra che $\alpha_m \to \pi/2$.
:::

::: exercise exr:surf-pappus {level=3}
Sia $(g(t), h(t))$ per $c \le t \le d$ una curva regolare di classe $C^1$ nel semipiano $x \ge 0$ del piano $xz$, di lunghezza $\ell$. Il baricentro della curva ha distanza $\bar{g} = \frac{1}{\ell} \int_c^d g(t) \sqrt{g'^2 + h'^2} \, dt$ dall'asse.

1. Dimostra il teorema di Pappo: la superficie di rotazione della curva ha area $2\pi \bar{g} \, \ell$.
2. Usa il teorema per calcolare l'area del toro senza ricorrere a un integrale.
3. Calcola l'area della superficie laterale di un cono troncato (un tronco di cono) con raggi $\rho_1$ e $\rho_2$ e apotema $\ell$.
:::

::: exercise exr:surf-level-set-normal {level=3}
Sia $G$ di classe $C^1$ su un aperto di $\mathbb{R}^3$ e supponi che in un intorno di un punto l'insieme di livello $G(x, y, z) = 0$ sia il grafico di una funzione $z = f(x, y)$ di classe $C^1$, con $G_z \ne 0$ in quel punto.

1. Deriva l'identità $G(x, y, f(x, y)) = 0$ per dimostrare che $f_x = -G_x/G_z$ e $f_y = -G_y/G_z$.
2. Dimostra che la normale $(-f_x, -f_y, 1)$ del grafico è un multiplo di $\nabla G$, e che $dS = \lVert \nabla G \rVert / |G_z| \, dx \, dy$.
3. Applica il risultato a $G = x^2 + y^2 + z^2 - a^2$ e confronta con l'@ex:surf-hemisphere-graph.
:::

::: exercise exr:surf-full-twist {level=3}
Modifica il nastro di Möbius dell'@eq:surf-mobius in modo che il segmento compia un giro completo: sia
$$ \mathbf{r}(u, v) = \big( (2 + v \cos u) \cos u, \ (2 + v \cos u) \sin u, \ v \sin u \big) , \quad (u, v) \in [0, 2\pi] \times \big[ -\tfrac{1}{2}, \tfrac{1}{2} \big] . $$

1. Dimostra che $\mathbf{r}(2\pi, v) = \mathbf{r}(0, v)$, quindi le estremità vengono incollate senza torsione.
2. Calcola $\mathbf{N}(u, 0)$ sulla circonferenza centrale e dimostra che $\mathbf{N}(2\pi, 0) = \mathbf{N}(0, 0)$.
3. Supponi che $\mathbf{N}(u, v) \ne \mathbf{0}$ sul dominio. Dimostra che $\mathbf{N}/\lVert \mathbf{N} \rVert$ è un'orientazione di questo nastro. Dove si interrompe la dimostrazione della @prop:mobius-not-orientable in questo caso?
:::

::: exercise exr:surf-cross-lean {level=3 lean=true}
Mathlib definisce il prodotto vettoriale di vettori `u v : Fin 3 → R` come `crossProduct u v`, con notazione `u ⨯₃ v`, e il prodotto scalare come `u ⬝ᵥ v` [@mathlib2026]. Usa i teoremi `cross_anticomm`, `dot_self_cross`, `cross_dot_cross` e `crossProduct_ne_zero_iff_linearIndependent` per enunciare e dimostrare in Lean, per vettori a componenti reali:

1. $\mathbf{v} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{v})$ e $\mathbf{u} \cdot (\mathbf{u} \times \mathbf{v}) = 0$;
2. $(\mathbf{u} \times \mathbf{v}) \cdot (\mathbf{u} \times \mathbf{v}) = (\mathbf{u} \cdot \mathbf{u})(\mathbf{v} \cdot \mathbf{v}) - (\mathbf{u} \cdot \mathbf{v})^2$, l'identità alla base della @prop:cross-orthogonal;
3. $\mathbf{u} \times \mathbf{v} \ne \mathbf{0}$ esattamente quando $\mathbf{u}$ e $\mathbf{v}$ sono linearmente indipendenti, la condizione della @def:regular-surface-patch.
:::

::: lean exr:surf-cross-lean
:::

::: exercise exr:surf-hat-box {level=4 source=heath1897}
Nel *Trattato sulla sfera e il cilindro*, Archimede dimostrò che la sfera di raggio $a$ ha la stessa area della superficie laterale del cilindro circoscritto, di raggio $a$ e altezza $2a$ [@heath1897]. Dimostra la seguente formulazione del teorema, nota come teorema della cappelliera. Sia $Z$ il cilindro $x^2 + y^2 = a^2$, $-a \le z \le a$, e sia $T$ l'applicazione che porta su $Z$ ogni punto della sfera diverso dai poli, in orizzontale e allontanandosi dall'asse $z$:
$$ T(x, y, z) = \Big( \frac{a x}{\sqrt{x^2 + y^2}}, \ \frac{a y}{\sqrt{x^2 + y^2}}, \ z \Big) . $$
Dimostra che $T$ conserva l'area: ogni regione della sfera ha la stessa area della sua immagine su $Z$. Deduci che una fascia della sfera compresa tra i piani $z = c$ e $z = d$ ha area $2\pi a (d - c)$.
:::
