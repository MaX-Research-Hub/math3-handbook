---
title: Soluzioni
source: content/G5-algebraic-topology/06-singular-homology/solutions.md
source_hash: "5f358d07"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:shom-examples
1. $12 - 30 + 20 = 2$, lo stesso valore del cubo e del tetraedro.
2. I bordi di grado $1$ sono i multipli di $a + b - c$. La catena $a + b$ non è uno di questi multipli, quindi non è un bordo. La catena $a + b - c$ è $\partial \sigma$, quindi è un bordo.
3. Il rango è $E - V + 1 = 14 - 10 + 1 = 5$.
:::

::: answer chk:shom-chain-complex
1. $\partial_2$ è iniettiva, quindi $H_2 = 0$. Tutti gli elementi di $C_1$ sono cicli e i bordi sono $3 \mathbb{Z} \oplus 0$, quindi $H_1 \cong \mathbb{Z}/3 \oplus \mathbb{Z}$. Poiché $\partial_1 = 0$, $H_0 = \mathbb{Z}$.
2. $f_*[z] = [f(z)] = [0] = 0$ per ogni ciclo $z$. Qui $f = f' = 0$ e $\partial s + s \partial = 0 = f' - f$ per $s = 0$.
3. $b_0 = 4 - 3 = 1$, $b_1 = 6 - 3 - 3 = 0$ e $b_2 = 4 - 3 = 1$, senza torsione. Quindi $H_0 \cong \mathbb{Z}$, $H_1 = 0$ e $H_2 \cong \mathbb{Z}$. Questi sono i numeri del bordo di un tetraedro, come nell'@ex:shom-tetrahedron.
:::

::: answer chk:shom-simplicial
1. $\partial [v_0, v_1, v_2, v_3] = [v_1, v_2, v_3] - [v_0, v_2, v_3] + [v_0, v_1, v_3] - [v_0, v_1, v_2]$. Il bordo di questa somma ha dodici termini. Il lato $[v_i, v_j]$ compare nei due triangoli che lo contengono, una volta con ogni segno. Per esempio, $[v_2, v_3]$ compare con $+$ in $\partial [v_1, v_2, v_3]$ e con $-$ in $-\partial [v_0, v_2, v_3]$. Quindi la somma è $0$.
2. Prendi due triangoli $[v_0, v_1, v_2]$ con le stesse tre facce, incollati lungo i loro bordi. Servono $3$ vertici e $3$ lati. Nessuna struttura con due triangoli ne richiede meno: ogni lato è lato di due triangoli, quindi $2E = 3F = 6$, e $\chi(S^2) = 2$ dà allora $V = 3$.
3. I bordi sono $m \, \partial \sigma + n \, \partial \tau = (n - m)(a - b) + (m + n) c$. Per $c$ servono $n = m$ e $m + n = 1$, che non ha soluzione intera. Per $2 c$ prendi $m = n = 1$: $\partial (\sigma + \tau) = 2c$.
:::

::: answer chk:shom-singular
1. Ogni faccia $\sigma \circ \delta_i$ è l'1-simplesso costante $c_x$ in $x$, quindi $\partial \sigma = c_x - c_x + c_x = c_x$.
2. Le componenti per archi sono $[1, 2]$, $\{ 0 \}$ e ogni punto $1/n$ per $n \ge 2$. Un cammino nello spazio non può uscire da un punto della forma $1/n$, poiché questi punti sono isolati. Un cammino che parte da $0$ è costante: la sua immagine è connessa e contiene $0$, e ogni insieme connesso che contiene $0$ e un altro punto conterrebbe un intervallo intero. Quindi $H_0$ è abeliano libero di rango $\aleph_0$, per il @thm:shom-h0.
3. $H_0(X) \cong \mathbb{Z}^2$, quindi $\tilde{H}_0(X) \cong \mathbb{Z}$.
:::

::: answer chk:shom-invariance
1. Il punto $x$ è il $0$-simplesso singolare $\Delta^0 \to X$ di valore $x$. Allora $P x$ è il cammino $t \mapsto F(x, t)$ da $f(x)$ a $g(x)$, e $\partial P x = g(x) - f(x)$.
2. Con $G = F \circ (\sigma \times \mathrm{id})$, @eq:shom-prism dà $P \sigma = G \circ [v_0, w_0, w_1] - G \circ [v_0, v_1, w_1]$. I due triangoli scompongono il quadrato $\Delta^1 \times I$ lungo la diagonale da $v_0$ a $w_1$.
3. Il cono sulla circonferenza è contraibile, quindi la sua omologia è quella di un punto: $H_0 \cong \mathbb{Z}$ e $H_n = 0$ per $n \ge 1$.
:::

::: answer chk:shom-hurewicz
1. La parte 3 dà $(f \cdot g) \cdot k \sim (f \cdot g) + k$ e $f \cdot g \sim f + g$, quindi $(f \cdot g) \cdot k \sim f + g + k$.
2. $h(a b a^{-1} b^{-1}) = [a] + [b] - [a] - [b] = 0$, e $h(a^2 b^{-1}) = 2 [a] - [b]$.
3. Lo spazio lenticolare $L(7, r)$, per ogni $r$ primo rispetto a $7$.
:::

::: answer chk:shom-comparison
1. La caratteristica di Eulero è $V - E = b_0 - b_1$ per l'@eq:shom-euler, e $b_0 = k$ per il @thm:shom-h0. Quindi $b_1 = E - V + k$, e $b_n = 0$ per $n \ge 2$.
2. Il complesso ha un vertice, quindi è connesso e $b_0 = 1$. Allora $1 - 3 + 2 = 0 = 1 - 1 + b_2$, da cui $b_2 = 0$.
3. La tabella dà $(b_0, b_1, b_2) = (1, 0, 1)$ per $S^2$, $(1, 2, 1)$ per $T^2$, $(1, 0, 0)$ con torsione $\mathbb{Z}/2$ per $\mathbb{R}P^2$, e $(1, 1, 0)$ con torsione $\mathbb{Z}/2$ per $K$. Non ce ne sono due uguali.
:::

## Esercizi

::: solution exr:shom-dd-triangle
1. $\partial [0, 1, 2] = [1, 2] - [0, 2] + [0, 1]$. Allora $\partial \partial [0, 1, 2] = (2 - 1) - (2 - 0) + (1 - 0)$. Il vertice $0$ compare come $+0$ e $-0$, il vertice $1$ come $-1$ e $+1$, e il vertice $2$ come $+2$ e $-2$. Quindi la somma è $0$.
2. $D_1$ è la matrice dell'@ex:shom-triangle, e $D_2$ è la colonna $(1, -1, 1)$ nella base $[0, 1]$, $[0, 2]$, $[1, 2]$. Le tre righe di $D_1$ danno $-1 + 1 + 0 = 0$, $1 + 0 - 1 = 0$ e $0 - 1 + 1 = 0$, quindi $D_1 D_2 = 0$.
3. $c = (3, 3, 1)$, $r_1 = 2$ e $r_2 = 1$, e tutti i fattori invarianti sono $1$. Quindi $b_0 = 3 - 2 = 1$, $b_1 = 3 - 2 - 1 = 0$ e $b_2 = 1 - 1 = 0$. L'omologia è $\mathbb{Z}$, $0$, $0$. Lo spazio è un triangolo, che è convesso e quindi contraibile. Per il @thm:shom-simplicial-singular e il @cor:shom-contractible la sua omologia è quella di un punto.
:::

::: solution exr:shom-three-points
1. $\Delta^n$ è connesso per archi, quindi la sua immagine con un'applicazione in $X$ è un punto. Quindi esistono esattamente tre $n$-simplessi singolari, cioè le applicazioni costanti con valori $p$, $q$ e $r$. Ogni faccia di un simplesso costante è costante con lo stesso valore. Quindi $C(X) = C(\{ p \}) \oplus C(\{ q \}) \oplus C(\{ r \})$ come complessi di catene.
2. Per il @thm:shom-point e la parte 1, $H_0(X) \cong \mathbb{Z}^3$ e $H_n(X) = 0$ per $n \ge 1$. Allora $\tilde{H}_0(X) \cong \mathbb{Z}^2$ e $\tilde{H}_n(X) = 0$ per $n \ge 1$.
3. Un cammino in $\mathbb{Q}$ ha immagine connessa. Un sottoinsieme connesso di $\mathbb{Q}$ con due punti $x < y$ conterrebbe un numero irrazionale fra essi. Quindi ogni cammino è costante e le componenti per archi sono i punti. Per il @thm:shom-h0, $H_0(\mathbb{Q})$ è il gruppo abeliano libero sull'insieme numerabile $\mathbb{Q}$.
:::

::: solution exr:shom-triangle-boundary
1. $c = (3, 3)$ e $D_1$ è la matrice dell'@ex:shom-triangle, con $r_1 = 2$ e fattori invarianti $1$, $1$. Quindi $H_0 \cong \mathbb{Z}$ e $H_1 \cong \mathbb{Z}^{3 - 2} = \mathbb{Z}$, generato da $[0, 1] + [1, 2] - [0, 2]$.
2. Un vertice $v$ e un lato $e$ con $\partial e = v - v = 0$. Quindi $H_0 = \mathbb{Z} v$ e $H_1 = \mathbb{Z} e$.
3. $\partial e = \partial f = w - u$ per i due lati $e$ e $f$. Allora $r_1 = 1$, quindi $H_0 \cong \mathbb{Z}$, e i cicli sono i multipli di $e - f$. Quindi $H_1 = \mathbb{Z} (e - f)$. In tutti e tre i casi ottieni $H_0 \cong H_1 \cong \mathbb{Z}$, come prevede il @thm:shom-simplicial-singular.
:::

::: solution exr:shom-euler-count
L'icosaedro dà $12 - 30 + 20 = 2$. È una triangolazione di $S^2$, con $b_0 = b_2 = 1$ e $b_1 = 0$, quindi l'@eq:shom-euler dà $1 - 0 + 1 = 2$.

Per il cilindro, poni i vertici $0$, $1$, $2$ sulla circonferenza inferiore e $3$, $4$, $5$ sulla circonferenza superiore. Prendi i triangoli $\{0, 1, 3\}$, $\{1, 3, 4\}$, $\{1, 2, 4\}$, $\{2, 4, 5\}$, $\{0, 2, 5\}$ e $\{0, 3, 5\}$. I lati sono i $6$ lati delle due circonferenze e i $6$ lati obliqui, quindi $E = 12$. Allora $V - E + F = 6 - 12 + 6 = 0$. Il cilindro è omotopicamente equivalente a $S^1$, con $b_0 = b_1 = 1$, e $1 - 1 = 0$.
:::

::: solution exr:shom-lean-triangle
Il prodotto è una matrice $3 \times 1$ di interi, quindi ogni elemento si può calcolare. La tattica `decide` calcola i tre elementi e verifica che ognuno sia $0$.

```lean
import Mathlib.LinearAlgebra.Matrix.Notation

def d1 : Matrix (Fin 3) (Fin 3) ℤ := !![-1, -1, 0; 1, 0, -1; 0, 1, 1]

def d2 : Matrix (Fin 3) (Fin 1) ℤ := !![1; -1; 1]

example : d1 * d2 = 0 := by
  decide
```

Una dimostrazione che non usa `decide` prende gli elementi uno alla volta: `ext i j; fin_cases i <;> fin_cases j <;> rfl`.
:::

::: solution exr:shom-wedge
1. $\partial a = \partial b = v - v = 0$, quindi $H_0 = \mathbb{Z} v$ e $H_1 = \mathbb{Z} a \oplus \mathbb{Z} b \cong \mathbb{Z}^2$. Tutti i gruppi di grado superiore sono $0$.
2. Una circonferenza in un complesso simpliciale richiede almeno $3$ vertici. Prendi i bordi dei due triangoli $\{0, 1, 2\}$ e $\{0, 3, 4\}$ che condividono il vertice $0$. Allora $c = (5, 6)$ e il grafo è connesso, quindi $r_1 = 4$. Quindi $H_0 \cong \mathbb{Z}$ e $H_1 \cong \mathbb{Z}^{6 - 4} = \mathbb{Z}^2$.
3. $\pi_1$ è libero su $a$ e $b$ per la @prop:svk-wedge, e la sua abelianizzazione è $\mathbb{Z}^2$, come trovato. Il nucleo di $h$ è il sottogruppo dei commutatori. È fatto delle parole in cui la somma degli esponenti di $a$ è $0$ e la somma degli esponenti di $b$ è $0$, per esempio $a b a^{-1} b^{-1}$ e $a^2 b a^{-2} b^{-1}$.
:::

::: solution exr:shom-klein-again
1. Chiama i vertici $P_0 = (0, 0)$, $P_1 = (1, 0)$, $P_2 = (1, 1)$ e $P_3 = (0, 1)$. La parola $a a b b$ letta in senso antiorario porta $a$ da $P_0$ a $P_1$ e da $P_1$ a $P_2$, e $b$ da $P_2$ a $P_3$ e da $P_3$ a $P_0$. Taglia lungo $P_0 P_2$. Il triangolo $P_0 P_2 P_3$ ha le frecce $P_2 \to P_3 \to P_0$. Se la diagonale punta da $P_0$ a $P_2$, le tre frecce percorrono un ciclo. Se punta da $P_2$ a $P_0$, il triangolo $P_0 P_1 P_2$ ha il ciclo $P_0 \to P_1 \to P_2 \to P_0$. L'altra diagonale non funziona per lo stesso motivo. Con il centro $O$, prendi i quattro triangoli $T_0 = [P_0, P_1, O]$, $T_1 = [P_1, P_2, O]$, $T_2 = [P_2, P_3, O]$ e $T_3 = [P_3, P_0, O]$. I vertici sono un unico vertice $v$, e i raggi sono quattro lati $e_0, \ldots, e_3$ da $v$ a $O$. L'orientamento di ogni triangolo coincide con le frecce sui suoi lati, quindi questo è un complesso Delta.
2. Le facce danno $\partial T_0 = e_1 - e_0 + a$, $\partial T_1 = e_2 - e_1 + a$, $\partial T_2 = e_3 - e_2 + b$ e $\partial T_3 = e_0 - e_3 + b$. Inoltre $\partial e_i = O - v$ e $\partial a = \partial b = 0$. Quindi $r_1 = 1$ e $H_0 \cong \mathbb{Z}$. Se $\sum m_i T_i$ è un ciclo, i coefficienti di $a$ ed $e_1$ danno $m_0 + m_1 = 0$ e $m_0 = m_1$, quindi $m_0 = m_1 = 0$, e allora $m_2 = m_3 = 0$. Quindi $H_2 = 0$ e $r_2 = 4$, e $b_1 = 6 - 1 - 4 = 1$. I cicli hanno per base $a$, $b$, $e_1 - e_0$, $e_2 - e_1$, $e_3 - e_2$. Le prime tre relazioni di bordo danno gli ultimi tre vettori della base come $-a$, $-a$ e $-b$. Il quarto diventa allora $2a + 2b = 0$. Quindi $H_1 \cong \langle a, b \mid 2(a + b) \rangle \cong \mathbb{Z} \oplus \mathbb{Z}/2$, come nella @prop:shom-klein.
3. Il ciclo $a + b$ ha ordine $2$: è il lato inferiore seguito dal lato superiore, due lacci in $v$. Il suo doppio è $\partial (T_0 + T_1 + T_2 + T_3)$.
:::

::: solution exr:shom-chain-homotopic
1. $f \simeq f$ per $s = 0$. Se $s$ dà $f \simeq f'$, allora $-s$ dà $f' \simeq f$. Se $s$ dà $f \simeq f'$ e $s'$ dà $f' \simeq f''$, allora $\partial (s + s') + (s + s') \partial = (f' - f) + (f'' - f') = f'' - f$.
2. Poiché $g \partial = \partial g$, ottieni $\partial (g s) + (g s) \partial = g (\partial s + s \partial) = g f' - g f$.
3. Un'omotopia da $0$ all'identità è un'applicazione $s_0 \colon C_0 \to C_1$, $s_0(1) = k$. In grado $0$ darebbe $\partial_1 s_0 (1) = 2k = 1$, che non ha soluzione intera. Quindi questa omotopia non esiste. Poiché $\partial_1$ è iniettiva, $H_1(C) = 0$, e tutte e due le applicazioni inducono $0$ su di esso. Ma $H_0(C) = \mathbb{Z}/2$, dove l'identità induce l'identità e $0$ induce $0$. Questo è coerente con la @prop:shom-chain-homotopy.
:::

::: solution exr:shom-reduced-point
1. Ogni $C_n$ è $\mathbb{Z}$, con il simplesso costante come generatore, per $n \ge -1$. L'applicazione $\partial_n$ è $\sum_{i=0}^{n} (-1)^i$, che è $0$ per $n$ dispari e $1$ per $n \ge 2$ pari, e $\partial_0 = \varepsilon$ è l'identità. Quindi il complesso è $\cdots \xrightarrow{1} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{1} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{1} \mathbb{Z} \to 0$. In ogni posizione una delle due applicazioni è un isomorfismo e l'altra è $0$. Quindi il nucleo coincide con l'immagine ovunque e il complesso è esatto.
2. Per $n \ge 1$ i due complessi coincidono nei gradi $n - 1$, $n$ e $n + 1$, quindi $\tilde{H}_n(X) = H_n(X)$. Inoltre $H_0(X) \cong \tilde{H}_0(X) \oplus \mathbb{Z}$, e $\tilde{H}_{-1}(X) = 0$ poiché $\varepsilon$ è suriettiva per $X \ne \emptyset$. Quindi tutti i gruppi ridotti si annullano esattamente quando $H_0(X) \cong \mathbb{Z}$ e $H_n(X) = 0$ per $n \ge 1$. Per il @thm:shom-h0, $H_0(X) \cong \mathbb{Z}$ significa che $X$ ha una sola componente per archi.
3. Sia $i$ l'inclusione di $\{ x_0 \}$ e $r$ l'applicazione costante, quindi $r \circ i$ è l'identità. Allora $C(X) = \operatorname{im} i_\sharp \oplus \ker r_\sharp$ come complessi di catene, e $C(X) / C(\{ x_0 \}) \cong \ker r_\sharp$. Quindi la sua omologia è il nucleo di $r_* \colon H_n(X) \to H_n(\{ x_0 \})$. Per $n \ge 1$ il codominio è $0$, e il nucleo è $H_n(X) = \tilde{H}_n(X)$. Per $n = 0$ l'applicazione $r_*$ manda ogni classe $[x]$ in $1$, quindi è l'applicazione che $\varepsilon$ induce su $H_0(X)$. Il suo nucleo è $\ker \varepsilon / B_0(X) = \tilde{H}_0(X)$.
:::

::: solution exr:shom-mobius
1. Gli angoli formano due vertici, $v = (0, 0) = (1, 1)$ e $w = (1, 0) = (0, 1)$. Sia $b$ il lato sinistro da $v$ a $w$, incollato al lato destro da $(1, 1)$ a $(1, 0)$. Sia $e$ il lato inferiore da $v$ a $w$, $f$ il lato superiore da $w$ a $v$ e $c$ la diagonale da $(0, 0)$ a $(1, 1)$, un laccio in $v$. I triangoli $\sigma = [(0, 0), (1, 1), (1, 0)]$ e $\tau = [(0, 0), (0, 1), (1, 1)]$ hanno facce compatibili con queste frecce, quindi questo è un complesso Delta.
2. $\partial b = \partial e = w - v$, $\partial f = v - w$ e $\partial c = 0$, quindi $H_0 \cong \mathbb{Z}$ e $r_1 = 1$. Le facce danno $\partial \sigma = b - e + c$ e $\partial \tau = f - c + b$. I cicli hanno come base $b - e$, $b + f$, $c$, e in questa base $\partial \sigma = (b - e) + c$ e $\partial \tau = (b + f) - c$. Questi due vettori e $c$ formano una base, quindi $H_1 \cong \mathbb{Z}$, generato da $c$. I due bordi sono indipendenti, quindi $H_2 = 0$.
3. Il nastro si retrae per deformazione sulla sua circonferenza mediana, per l'@ex:htpy-mobius. Quindi il @thm:shom-homotopy-invariance e il @cor:shom-h1-examples danno $H_1 \cong \mathbb{Z}$, come trovato. Il bordo del nastro è il ciclo $e + f$, e $e + f = (b + c) + (c - b) = 2c$ modulo i bordi. Quindi il bordo è omologo al doppio del generatore.
:::

::: solution exr:shom-dunce-hat
1. Chiama i vertici $P_0$, $P_1$, $P_2$ del triangolo. La parola porta $a$ da $P_0$ a $P_1$, da $P_1$ a $P_2$ e da $P_0$ a $P_2$, poiché l'ultima lettera $a^{-1}$ va da $P_2$ di nuovo a $P_0$. Le tre frecce sono concordi con l'ordine $P_0 < P_1 < P_2$. Quindi il triangolo $T = [P_0, P_1, P_2]$ non richiede nessun taglio e dà un complesso Delta con un vertice, un lato e un triangolo, con $d_0 T = d_1 T = d_2 T = a$.
2. $\partial a = 0$ e $\partial T = a - a + a = a$. Quindi $H_0 \cong \mathbb{Z}$, $H_1 = \mathbb{Z} a / \mathbb{Z} a = 0$ e $H_2 = 0$ poiché $\partial (m T) = m a$.
3. La @prop:cw-presentation dà $\pi_1 = \langle a \mid a a a^{-1} \rangle = \langle a \mid a \rangle = 1$, quindi $H_1 = 0$ per il @thm:shom-hurewicz. Uno spazio contraibile ha l'omologia di un punto, il che è coerente con la parte 2.
:::

::: solution exr:shom-compute-snf
1. Il programma stampa $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$ per il toro, $\mathbb{Z}$, $\mathbb{Z}/2$, $0$ per il piano proiettivo e $\mathbb{Z}$, $0$, $0$, $\mathbb{Z}$ per il bordo del $4$-simplesso. Il test `TestTriangulations` in `homology_test.go` controlla questi valori.
2. Per il toro, $D_1$ ha sei fattori invarianti $1$ e $D_2$ ne ha tredici. Per il piano proiettivo, $D_1$ ha cinque fattori $1$ e $D_2$ ha nove fattori $1$ e un fattore $2$. Per il bordo del $4$-simplesso, $c = (5, 10, 10, 5)$ e i ranghi sono $4$, $6$, $4$, con tutti i fattori uguali a $1$. La caratteristica di Eulero del toro è $7 - 21 + 14 = 0 = 1 - 2 + 1$. Per il piano proiettivo è $6 - 15 + 10 = 1 = 1 - 0 + 0$. Per il bordo del $4$-simplesso è $5 - 10 + 10 - 5 = 0 = 1 - 0 + 0 - 1$.
3. I conteggi diventano $c = (7, 21, 13)$, poiché ogni lato del triangolo tolto sta anche in un altro triangolo. Gli unici $2$-cicli del toro sono i multipli della somma segnata di tutti i $14$ triangoli e nessuno di quelli non nulli evita il triangolo tolto. Quindi $Z_2 = 0$, $b_2 = 0$ e $r_2 = 13$. Il rango $r_1 = 6$ non cambia, quindi $b_1 = 21 - 6 - 13 = 2$ resta invariato. La toro privata di un triangolo aperto è omotopicamente equivalente a un wedge di due circonferenze, e $\chi = 7 - 21 + 13 = -1 = 1 - 2$.
:::

::: solution exr:shom-prism-proof
1. Sia $G = F \circ (\sigma \times \mathrm{id})$ e scrivi $[\ldots]$ per $G \circ [\ldots]$. Allora $P \sigma = [v_0, w_0, w_1] - [v_0, v_1, w_1]$. Il suo bordo è
$$ \big( [w_0, w_1] - [v_0, w_1] + [v_0, w_0] \big) - \big( [v_1, w_1] - [v_0, w_1] + [v_0, v_1] \big) . $$
La diagonale $[v_0, w_1]$ si cancella. Qui $[w_0, w_1] = g \circ \sigma$ e $[v_0, v_1] = f \circ \sigma$. I lati sono $[v_0, w_0] = P(\sigma(e_0))$ e $[v_1, w_1] = P(\sigma(e_1))$, e $P \partial \sigma = [v_1, w_1] - [v_0, w_0]$. La somma è $\partial P \sigma + P \partial \sigma = g \circ \sigma - f \circ \sigma$.
2. Ora $P \sigma = Q_0 - Q_1 + Q_2$ con $Q_0 = [v_0, w_0, w_1, w_2]$, $Q_1 = [v_0, v_1, w_1, w_2]$ e $Q_2 = [v_0, v_1, v_2, w_2]$. Le dodici facce con i loro segni in $\partial P \sigma$ sono
$$ \begin{aligned} & [w_0, w_1, w_2] - [v_0, w_1, w_2] + [v_0, w_0, w_2] - [v_0, w_0, w_1] \\ & - [v_1, w_1, w_2] + [v_0, w_1, w_2] - [v_0, v_1, w_2] + [v_0, v_1, w_1] \\ & + [v_1, v_2, w_2] - [v_0, v_2, w_2] + [v_0, v_1, w_2] - [v_0, v_1, v_2] . \end{aligned} $$
Le due facce interne $[v_0, w_1, w_2]$ e $[v_0, v_1, w_2]$ si cancellano. Per la parte 1 applicata ai tre lati di $\sigma$,
$$ P \partial \sigma = [v_1, w_1, w_2] - [v_1, v_2, w_2] - [v_0, w_0, w_2] + [v_0, v_2, w_2] + [v_0, w_0, w_1] - [v_0, v_1, w_1] . $$
Questo cancella le sei facce sui lati del prisma. Ciò che resta è $[w_0, w_1, w_2] - [v_0, v_1, v_2] = g \circ \sigma - f \circ \sigma$.
3. Sia $z$ un $1$-ciclo. La parte 1, estesa linearmente, dà $g_\sharp z - f_\sharp z = \partial P z + P \partial z = \partial P z$. Quindi $g_*[z] = f_*[z]$ in $H_1$. La parte 2 dà lo stesso risultato per $H_2$.
:::

::: solution exr:shom-hurewicz-proof
1. La dimostrazione del @thm:shom-hurewicz mostra che $\Phi$ si annulla su $B_1(X)$. Quindi $\Phi$ ristretta a $Z_1(X)$ si fattorizza attraverso $Z_1(X) / B_1(X) = H_1(X)$.
2. Prendi $\gamma_{x_0}$ costante. Per un laccio $f$ in $x_0$, $\bar{\Phi} \bar{h} (q[f]) = \Phi(f) = q[\langle f \rangle] = q[f]$, poiché $\langle f \rangle \simeq_p f$.
3. Sia $z = \sum_k m_k \sigma_k$ un ciclo. Allora $\bar{\Phi}[z] = \sum_k m_k \, q[\langle \sigma_k \rangle]$, e il calcolo della dimostrazione che $h$ è suriettiva dà $\bar{h} \bar{\Phi} [z] = h \big( \prod_k [\langle \sigma_k \rangle]^{m_k} \big) = [z]$.
4. Siano $\gamma'_x$ altri cammini, e poni $\lambda(x) = q[\gamma'_x \cdot \bar{\gamma}_x]$, una classe di lacci in $x_0$. Per $\sigma$ da $x$ a $y$, $\gamma'_x \cdot \sigma \cdot \bar{\gamma}'_y \simeq_p (\gamma'_x \cdot \bar{\gamma}_x) \cdot (\gamma_x \cdot \sigma \cdot \bar{\gamma}_y) \cdot (\gamma_y \cdot \bar{\gamma}'_y)$. Quindi $\Phi'(\sigma) = \Phi(\sigma) + \lambda(x) - \lambda(y)$. Estendi $\lambda$ linearmente a $C_0(X)$. Allora $\Phi' = \Phi - \lambda \circ \partial$, e le due coincidono sui cicli.
:::

::: solution exr:shom-torus-ranks
1. Ogni coppia dei $7$ vertici determina un lato, poiché $21 = \binom{7}{2}$. Quindi lo $1$-scheletro è il grafo completo, che è connesso. Allora $b_0 = 1 = 7 - r_1$, da cui $r_1 = 6$.
2. Ogni lato appartiene esattamente a due triangoli. In $\partial z$, il coefficiente di un lato è $\pm m \pm m'$, dove $m$ e $m'$ sono i coefficienti dei due triangoli che lo contengono. Quindi un ciclo soddisfa $m' = \pm m$. I sei triangoli nel vertice $0$ sono $\{0, 1, 3\}$, $\{0, 2, 3\}$, $\{0, 2, 6\}$, $\{0, 4, 6\}$, $\{0, 4, 5\}$ e $\{0, 1, 5\}$. In questo ordine ciclico ognuno condivide un lato con il successivo. L'applicazione $i \mapsto i + 1$ dà lo stesso per ogni vertice. Un lato sta in un triangolo di ognuno dei suoi estremi, e lo $1$-scheletro è connesso per la parte 1. Quindi due triangoli qualsiasi sono uniti da una catena di triangoli con lati in comune. Quindi un ciclo è determinato da un solo coefficiente, e $Z_2$ ha rango al più $1$. Il rango è $1$, poiché $H^\Delta_2 \cong H_2(T^2) \cong \mathbb{Z}$ per il @thm:shom-simplicial-singular e la @prop:shom-torus. Quindi $r_2 = 14 - 1 = 13$.
3. $b_1 = 21 - 6 - 13 = 2$. Per il @thm:shom-simplicial-singular e il @cor:shom-h1-examples, $H^\Delta_1 \cong H_1(T^2) \cong \mathbb{Z}^2$, che non ha torsione. Quindi tutti i fattori invarianti di $D_2$ sono $1$.
:::

::: solution exr:shom-genus-two
1. Chiama i vertici $P_0, \ldots, P_7$. Tutti i vertici sono un unico vertice. Taglia lungo le diagonali $u_i$ da $P_0$ a $P_i$ per $i = 2, \ldots, 6$, e orienta ogni diagonale in modo che si allontani da $P_0$. I lati in $P_0$ sono $a_1$ da $P_0$ a $P_1$ e $b_2$ da $P_0$ a $P_7$, che si allontanano anche loro da $P_0$. Quindi in ogni triangolo $P_0 P_i P_{i+1}$ il vertice $P_0$ viene per primo. Il lato opposto decide l'ordine degli altri due vertici. Questo dà un complesso Delta con $1$ vertice, $4 + 5 = 9$ lati e $6$ triangoli.
2. Poni $u_1 = a_1$ e $u_7 = b_2$. Sia $\ell_i$ la lettera sul lato $P_i P_{i+1}$, e $\eta_i = \pm 1$ il suo esponente, per $i = 1, \ldots, 6$. Sia $T_i$ il triangolo su $P_0 P_i P_{i+1}$, e $y_i = \eta_i T_i$. Allora $\partial y_i = \eta_i \ell_i + u_i - u_{i+1}$, quindi
$$ \partial y_1 = a_1 + b_1 - u_2 , \quad \partial y_2 = u_2 - a_1 - u_3 , \quad \partial y_3 = u_3 - b_1 - u_4 , $$
$$ \partial y_4 = u_4 + a_2 - u_5 , \quad \partial y_5 = u_5 + b_2 - u_6 , \quad \partial y_6 = u_6 - a_2 - b_2 . $$
Tutti i lati sono cicli. Le prime cinque relazioni esprimono $u_2, \ldots, u_6$ in termini di $a_1$, $b_1$, $a_2$, $b_2$, e allora la sesta vale già. Quindi $H_1 \cong \mathbb{Z}^4$, con base $a_1, b_1, a_2, b_2$, e $r_2 = 5$. La somma $y_1 + \cdots + y_6$ ha bordo $0$, quindi $H_2 \cong \mathbb{Z}^{6 - 5} = \mathbb{Z}$. Inoltre $H_0 \cong \mathbb{Z}$.
3. $\chi = 1 - 9 + 6 = -2 = 1 - 4 + 1$, che è $2 - 2g$ per $g = 2$, come nella tabella.
:::

::: solution exr:shom-poincare1900
1. Scrivi $D_n = U \operatorname{diag}(d_1, \ldots, d_{r_n}, 0, \ldots) V$ con i fattori invarianti $d_i$ di $D_n$, e con $U$ e $V$ unimodulari. I loro determinanti sono $\pm 1$, quindi restano invertibili modulo $p$. Quindi il rango di $D_n$ su $\mathbb{Z}/p$ è il numero di $d_i$ non divisibili per $p$. Per il @thm:shom-snf-homology, i fattori $d_i > 1$ di $D_n$ sono i coefficienti di torsione di $H_{n-1}$. Quindi questo rango è $r_n - t_{n-1}(p)$. Allora $b_n^{(p)} = c_n - (r_n - t_{n-1}(p)) - (r_{n+1} - t_n(p)) = b_n + t_n(p) + t_{n-1}(p)$.
2. $\mathbb{R}P^2$ ha $b = (1, 0, 0)$ e la torsione $\mathbb{Z}/2$ in $H_1$. Quindi $b^{(2)} = (1, 1, 1)$ e $b^{(3)} = (1, 0, 0)$. La bottiglia di Klein ha $b = (1, 1, 0)$ e la torsione $\mathbb{Z}/2$ in $H_1$. Quindi $b^{(2)} = (1, 2, 1)$ e $b^{(3)} = (1, 1, 0)$.
3. $\sum_n (-1)^n (t_n(p) + t_{n-1}(p)) = 0$, poiché ogni $t_n(p)$ compare due volte con segni opposti.
4. Il primo $2$: $b_1^{(2)}(\mathbb{R}P^2) = 1$, mentre un punto ha $b_1^{(2)} = 0$.
:::

::: solution exr:shom-noether1925
1. Sia $f(z) = z^2$. Il laccio $\omega_1$ che compie un giro completo va in $\omega_2$, e il @lem:shom-paths, parte 3, dà $\omega_2 \sim \omega_1 + \omega_1$. Quindi $f_*[\omega_1] = 2 [\omega_1]$ e $f_*$ è la moltiplicazione per $2$. I numeri di Betti sono $b_1 = 1$ da tutte e due le parti. Sono gli stessi per l'identità e per $f$, quindi non vedono $f$.
2. $i_*$ manda il generatore di $H_1(S^1)$ in $[a]$, quindi $i_*(m) = (m, 0)$ nella base $[a]$, $[b]$. L'applicazione $q$ manda $a$ in un giro completo e $b$ in un punto, quindi $q_*(m, n) = m$. Inoltre $q_* \circ i_*$ è l'identità, poiché anche $q \circ i$ lo è.
3. Se $2x = 0$, allora $2 f_*(x) = 0$ in $\mathbb{Z}$, quindi $f_*(x) = 0$. Con l'incollaggio della @prop:shom-klein, l'applicazione $(s, t) \mapsto e^{2 \pi i s}$ è ben definita, poiché $(0, t)$ e $(1, 1 - t)$ vanno nello stesso punto. Le sue fibre sono le circonferenze $s = \mathrm{const}$. Manda $a$ in un giro completo, quindi $f_*[a]$ è un generatore e $f_*$ è suriettiva.
4. Un isomorfismo è un'applicazione tra gruppi, e il teorema ne dà uno particolare, naturale in $X$. I numeri registrano solo i tipi di isomorfismo dei due gruppi. Non possono dire quali classi corrispondano, come agiscono le applicazioni, né qual è $\pi_1$ quando non è abeliano.
:::
