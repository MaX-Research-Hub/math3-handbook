---
title: Soluzioni
source: content/G9-differential-topology/02-transversality/solutions.md
source_hash: "7bbf31ec"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:trnv-opening
1. I punti comuni soddisfano $x^3 = tx$. Per $x = 0$ le pendenze sono $0$ e $t$. Per $x = \pm\sqrt{t}$, con $t > 0$, sono $3t$ e $t$. Quindi la retta è trasversale alla curva esattamente se $t \neq 0$.
2. La funzione $x^2 + \varepsilon$ con $\varepsilon > 0$ non ha zeri. Se $|g' - f'| < 1$, allora $g'(1) > 2 - 1 > 0$ e $g'(-1) < -2 + 1 < 0$. Per il teorema dei valori intermedi $g'$ ha uno zero in $[-1, 1]$.
3. La codimensione di $Z$ è $3$ e $\dim S^2 = 2 < 3$. Quindi $f \pitchfork Z$ significa che $f(S^2)$ non incontra $Z$.
:::

::: answer chk:trnv-preimages
1. Vale $f^{-1}(Z) = \{0, 1\}$ e $f'(0) = 1$, $f'(1) = -1$, quindi $f \pitchfork Z$. Il bordo $\partial X = \{0, 1\}$ ha dimensione $0$ e $\partial f$ manda tutti e due i punti in $Z$. Quindi $\partial f$ non è trasversale a $Z$. Il teorema non si applica: $f^{-1}(Z)$ è una varietà di dimensione $0$ con bordo vuoto, ma sta in $\partial X$.
2. Il cilindro va da $x = 3 - b$ a $x = 3 + b$. Per $b < 2$ l'intersezione è vuota. Per $b = 2$ è il punto $(1, 0, 0)$. Per $2 < b < 4$ è una curva chiusa. Per $b = 4$ è il punto $(-1, 0, 0)$, e per $b > 4$ è di nuovo vuota, con la sfera all'interno del cilindro. Le superfici sono trasversali per tutti i valori di $b$ tranne $2 = |1 - 3|$ e $4 = |1 + 3|$.
3. Le carte di $X$ e di $S$ danno carte di $X \times S$ con valori in $\mathbb{H}^m \times \mathbb{R}^p$, che è un semispazio. Se $S$ avesse un bordo, allora il prodotto avrebbe angoli nei punti di $\partial X \times \partial S$.
:::

::: answer chk:trnv-approximation
1. La retta normale in $y \in S^{n-1}$ è la retta per $\mathbf{0}$ e $y$. I segmenti possono andare verso l'interno fino a $\mathbf{0}$ escluso e verso l'esterno senza limite. Quindi $U = \mathbb{R}^n \setminus \{\mathbf{0}\}$ è possibile, con $\rho(u) = u/|u|$. È il più grande. Il punto $\mathbf{0}$ appartiene alle rette normali di tutti i punti $y$ e $\rho$ può assumere lì un solo valore.
2. Il gradino rende $H'$ costante in $t$ per $t \leq 1/3$ e per $t \geq 2/3$. Quindi $H'$ è liscia vicino all'insieme chiuso $X \times ((-\infty, 0] \cup [1, \infty))$, dove $f_0$ e $f_1$ devono restare costanti.
3. Si applica se $E$ è iniettiva su $C$, cioè esattamente per gli intervalli di lunghezza minore di $2\pi$.
:::

::: answer chk:trnv-theorem
1. Se $\dim X < \operatorname{codim} Z$, un'applicazione trasversale evita $Z$. Quindi $f$ è omotopa a un'applicazione vicina ad essa la cui immagine evita $Z$.
2. In uno zero di $\gamma$ la derivata di $\gamma^2$ è $2\gamma \, d\gamma = 0$. Quindi $dG$ lì non ha nessuna componente dalla spinta, ed è $df_x$ nelle direzioni di $X$. Con $\gamma$ al posto di $\gamma^2$ vale lo stesso, poiché $\gamma \geq 0$ ha un minimo nei suoi zeri; ma su $\partial X$ un minimo non rende la derivata $0$, e il quadrato elimina questo caso.
3. Per il @cor:trnv-smooth-homotopy esiste un'omotopia liscia da $f$ a $g$. Su $M \times [0, 1]$ la sua applicazione al bordo è data da $f$ e $g$, che sono trasversali a $Z$. Ora il @cor:trnv-fixed-boundary la modifica all'interno.
:::

::: answer chk:trnv-complement
1. La codimensione di $L$ è $n - 1$. Per $n = 1$ il complementare è vuoto, mentre per $n = 2$ ha due componenti. Per $n \geq 3$ è connesso. Per $n = 3$ il suo gruppo è $\mathbb{Z}$, poiché il complementare si ritrae su una circonferenza attorno a $L$. Per $n \geq 4$ è semplicemente connesso.
2. Il complementare di un insieme chiuso è aperto, quindi $M \setminus Z$ è una varietà e piccole perturbazioni restano dentro. Inoltre il @thm:trnv-extension richiede che $Z$ sia chiuso, per sapere che un'applicazione che evita $Z$ su $C$ è buona in un intorno di $C$.
3. Una traslazione sposta tutti i punti allo stesso modo. Per $N = \mathbb{R}^n$ si ha $f(x) + \mathbf{a} = f(y) + \mathbf{a}$ esattamente quando $f(x) = f(y)$, quindi nessun punto doppio scompare.
:::

::: answer chk:trnv-stability
1. No. Per l'identità della circonferenza le applicazioni $g_n(x) = x + \tfrac2n \sin nx$ soddisfano $d_0(f, g_n) \leq 2/n$ e non sono immersioni.
2. La dimostrazione usa il fatto che $g(M_0)$ è aperto in $N_0$. In un punto di bordo questo può fallire. Per il disco chiuso le applicazioni $x \mapsto (1 - \varepsilon) x$ sono vicine all'identità quanto si vuole e non sono suriettive.
3. Sì. Il numero $0$ è un valore regolare di $g$ esattamente quando $g \pitchfork \{0\}$, e $\{0\}$ è una sottovarietà chiusa di $\mathbb{R}$.
:::

::: answer chk:trnv-jets
1. $2 + \binom{4}{2} = 8$. Le coordinate sono $x_1$, $x_2$, il valore $y$, due derivate prime e tre derivate seconde.
2. L'insieme in cui tutte e due le coordinate derivate sono $0$. È chiuso e la sua codimensione è $2$. La circonferenza ha dimensione $1$, quindi un 2-getto trasversale evita questo insieme. Le funzioni sulla circonferenza prive di questi punti sono aperte e dense.
3. Una traslazione costante cambia il valore di $f$ ma non le sue derivate prime. Quindi $(x, p) \mapsto j^1 f_p(x)$ non è una submersione e la famiglia non raggiunge tutti i 1-getti vicini a $j^1 f(x)$.
:::

::: answer chk:trnv-generic
1. La codimensione è $(3 - 1)(3 - 1) = 4 > 3$. Quindi un'applicazione in posizione generale non ha punti di rango $1$.
2. Per $(x, y^2 + xy)$ si ha $g_y = 0$ e $g_{yy} = 2$, quindi $\mathbf{0}$ è un punto di piega. Per $(x, y^4 + xy)$ si ha $g_{xy} = 1$ e $g_{yy} = g_{yyy} = 0$. Il 1-getto è trasversale, ma il punto non è né di piega né di cuspide. Per $(x, y^3)$ si ha $g_{xy} = g_{yy} = 0$, quindi il 1-getto non è trasversale e il punto non è nessuno dei due.
3. Punti di piega. Il nucleo in un punto dell'equatore è la direzione $z$, e l'equatore è orizzontale, quindi il nucleo non gli è tangente. Lì il 1-getto è trasversale: vicino a $(1, 0, 0)$ l'applicazione è $(y, z) \mapsto (y, \sqrt{1 - y^2 - z^2})$ a meno dell'ordine delle coordinate, e la sua derivata seconda in $z$ è $-1$ nel punto. Per le rotazioni attorno all'asse $z$ questo vale su tutto l'equatore.
:::

::: answer chk:trnv-computing
1. Per le circonferenze che si toccano, la risposta è «indeterminato» per ogni $w$. Una spinta che avvicina i centri produce due intersezioni certificate. Una spinta che li allontana dà un elenco vuoto, il che dimostra che le circonferenze non si incontrano.
2. Uno zero su un bordo di $B$ non è mai nell'interno di $B$, quindi nessun certificato per $B$ può trovarlo. In $B'$ è un punto interno.
3. L'applicazione $F$ varia al più di $2 \cdot 10^{-4} \leq \mu$ in ogni componente, e ogni derivata parziale al più di $10^{-4}$. Quindi la coppia ha anch'essa esattamente 6 intersezioni ed è trasversale.
:::

::: answer chk:trnv-g29-link
1. Qui $g_y = 4y^3 + x + 2\varepsilon y$, $g_{yy} = 12y^2 + 2\varepsilon$, $g_{yyy} = 24y$ e $g_{xy} = 1$. Per $\varepsilon > 0$ si ha $g_{yy} > 0$, quindi esistono solo punti di piega. Per $\varepsilon < 0$ ci sono due punti di cuspide, in $y = \pm\sqrt{-\varepsilon/6}$, dove $g_{yyy} \neq 0$. Tutti gli altri punti singolari sono punti di piega.
:::

## Esercizi

::: solution exr:trnv-line-plane
Gli spazi tangenti sono $\mathbb{R}\mathbf{v}$ e $\{ \mathbf{w} : \mathbf{a} \cdot \mathbf{w} = 0 \}$. Generano $\mathbb{R}^3$ esattamente quando $\mathbf{a} \cdot \mathbf{v} \neq 0$. Se $\mathbf{a} \cdot \mathbf{v} = 0$, allora $\mathbf{a} \cdot (\mathbf{p} + t\mathbf{v})$ non dipende da $t$. Quindi la retta è contenuta in $E$ e non è trasversale, oppure non incontra $E$ ed è trasversale.

Per due rette gli spazi tangenti generano al più un piano. Quindi due rette sono trasversali esattamente se non hanno alcun punto in comune.
:::

::: solution exr:trnv-diagonal
Un punto comune è $(x, x)$ con $f(x) = x$. Gli spazi tangenti in quel punto sono generati da $(1, f'(x))$ e $(1, 1)$. Generano $\mathbb{R}^2$ esattamente quando $f'(x) \neq 1$.

Per $f(x) = x^2 + c$ un punto fisso non buono soddisfa $2x = 1$ e $x = x^2 + c$, quindi $x = 1/2$ e $c = 1/4$. Il grafico è trasversale alla diagonale esattamente per $c \neq 1/4$. Per $c < 1/4$ ci sono due punti fissi, mentre per $c > 1/4$ non ce n'è nessuno.
:::

::: solution exr:trnv-subspaces
Lo spazio tangente di un sottospazio lineare in ognuno dei suoi punti è il sottospazio stesso. Il punto $\mathbf{0}$ è comune a $V$ e $W$, quindi la trasversalità implica $V + W = \mathbb{R}^n$. Viceversa, se $V + W = \mathbb{R}^n$, allora la condizione è soddisfatta in ogni punto comune.

Gli spazi affini hanno un punto in comune esattamente quando $\mathbf{q} - \mathbf{p} \in V + W$. Quindi sono trasversali esattamente quando $V + W = \mathbb{R}^n$ oppure $\mathbf{q} - \mathbf{p} \notin V + W$. Nel secondo caso sono disgiunti.
:::

::: solution exr:trnv-sphere-hyperboloid
I vettori normali in un punto comune sono $(x, y, z)$ e $(x, y, -z)$. Sono paralleli esattamente se $z = 0$ oppure $x = y = 0$. L'iperboloide non ha alcun punto con $x = y = 0$. Se $z = 0$, allora $x^2 + y^2 = 1$, e il punto sta nella sfera esattamente per $r = 1$. Quindi le superfici sono trasversali esattamente per $r \neq 1$.

Sull'intersezione $x^2 + y^2 = 1 + z^2$ e $1 + 2z^2 = r^2$. Per $r < 1$ è vuota. Per $r = 1$ è la circonferenza $x^2 + y^2 = 1$, $z = 0$, dove le superfici si toccano. Per $r > 1$ sono due circonferenze alle quote $z = \pm\sqrt{(r^2 - 1)/2}$.
:::

::: solution exr:trnv-lean-dimension
Mathlib contiene la formula della dimensione per la somma e l'intersezione di due sottospazi. Inseriamo l'ipotesi in essa.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.LinearAlgebra.Dimension.Constructions
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

example {n : ℕ} (V W : Submodule ℝ (Fin n → ℝ)) (h : V ⊔ W = ⊤) :
    Module.finrank ℝ ↥(V ⊓ W) + n = Module.finrank ℝ V + Module.finrank ℝ W := by
  have key := Submodule.finrank_sup_add_finrank_inf_eq V W
  rw [h, finrank_top, Module.finrank_fin_fun] at key
  omega
```

Con le codimensioni afferma che $\operatorname{codim}(V \cap W) = \operatorname{codim} V + \operatorname{codim} W$. Questo è il caso lineare del @thm:trnv-preimage-boundary.
:::

::: solution exr:trnv-near-homotopic
1. Sia $\rho \colon U \to N$ la retrazione del @lem:trnv-retraction. La funzione che manda $y \in N$ nella sua distanza dall'insieme chiuso $\mathbb{R}^K \setminus U$ è continua e positiva, quindi ammette un minimo $\varepsilon > 0$ sull'insieme compatto $N$. (Se $U = \mathbb{R}^K$, prendi $\varepsilon = 1$.) Sia $|f(x) - g(x)| < \varepsilon$. I punti $(1 - t) f(x) + t g(x)$ hanno distanza minore di $\varepsilon$ da $f(x)$, quindi stanno in $U$. Così $H(x, t) = \rho((1 - t) f(x) + t g(x))$ è un'omotopia da $f$ a $g$. Se $f(x) = g(x)$, allora $H(x, t) = \rho(f(x)) = f(x)$. Se $f$ e $g$ sono lisce, allora $H(x, h(t))$ è liscia su $X \times \mathbb{R}$, con il passo $h$ del @lem:pou-step.
2. Per $S^n$ prendi $U = \mathbb{R}^{n+1} \setminus \{\mathbf{0}\}$ e $\rho(u) = u/|u|$. Se $|f(x) - g(x)| < 2$, allora $f(x)$ e $g(x)$ non sono antipodali. Quindi il segmento che li unisce non contiene $\mathbf{0}$, e $H$ è definita. Due punti di $S^1$ hanno distanza al più $2$. Così per $\varepsilon > 2$ tutte le applicazioni in $S^1$ sarebbero omotope tra loro. Ma l'identità di $S^1$ ha grado $1$ e un'applicazione costante ha grado $0$, quindi non sono omotope (@prop:fgrp-circle-classes).
:::

::: solution exr:trnv-composite
Sia $f(x) \in Z$, quindi $g(f(x)) = c$. L'applicazione lineare $dg$ in $f(x)$ è suriettiva con nucleo $T_{f(x)}Z$. Per un'applicazione lineare $A \colon V \to W$ suriettiva e un sottospazio $V' \subseteq V$, si ha $A(V') = W$ esattamente quando $V' + \ker A = V$. Con $V' = df_x(T_xM)$ ciò dice: $d(g \circ f)_x$ è suriettiva esattamente quando $df_x(T_xM) + T_{f(x)}Z = T_{f(x)}N$. I punti $x$ con $f(x) \in Z$ sono quelli con $(g \circ f)(x) = c$. Quindi le due condizioni coincidono.
:::

::: solution exr:trnv-special-linear
La derivata di $\det$ in un $A$ invertibile è $B \mapsto \det(A) \operatorname{tr}(A^{-1}B)$. Quindi $SL(n, \mathbb{R})$ è il livello del valore regolare $1$, e il suo spazio tangente in $A$ è $\{ B : \operatorname{tr}(A^{-1}B) = 0 \}$, di codimensione $1$. Sia $A \in V \cap SL(n, \mathbb{R})$. La matrice $B = A$ sta in $V$, che è lo spazio tangente di $V$ in $A$, e $\operatorname{tr}(A^{-1}A) = n \neq 0$. Quindi $V$ non è contenuto nello spazio tangente di $SL(n, \mathbb{R})$, e i due spazi generano tutte le matrici.

Per il @thm:trnv-preimage-boundary l'intersezione è vuota oppure ha dimensione $\dim V - 1$. Per le matrici diagonali questa è $n - 1$, e $I$ è un punto comune. Per le matrici antisimmetriche è $\tfrac12 n(n - 1) - 1$. Se $n$ è dispari, allora $\det A = \det(-A^{\mathsf T}) = -\det A$, quindi $\det A = 0$ e l'intersezione è vuota. Se $n$ è pari, la matrice a blocchi con blocchi $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ sulla diagonale è antisimmetrica e ha determinante $1$.
:::

::: solution exr:trnv-sphere-off
Per il @thm:trnv-whitney-approximation l'applicazione è omotopa a un'applicazione liscia, e per il @thm:trnv-homotopy questa è omotopa a un'applicazione $g \pitchfork Z$. Poiché $k < c$, l'applicazione $g$ evita $Z$.

Sia $k + 1 < c$ e siano $f_0, f_1 \colon S^k \to N \setminus Z$ omotope in $N$. Poiché $Z$ è chiuso, $N \setminus Z$ è una varietà e in essa $f_0$ e $f_1$ sono omotope a applicazioni lisce. Possiamo quindi supporre che siano lisce. Per il @cor:trnv-smooth-homotopy esiste un'omotopia liscia $G$ in $N$ da $f_0$ a $f_1$. La consideriamo come un'applicazione sulla varietà $X = S^k \times [0, 1]$. La sua applicazione al bordo evita $Z$, quindi è trasversale a $Z$. Per il @cor:trnv-fixed-boundary esiste un'applicazione $G' \pitchfork Z$ su $X$ con la stessa applicazione al bordo. Poiché $\dim X = k + 1 < c$, l'applicazione $G'$ evita $Z$. È un'omotopia da $f_0$ a $f_1$ in $N \setminus Z$.
:::

::: solution exr:trnv-sphere-null
Per il @thm:trnv-whitney-approximation possiamo supporre che l'applicazione $f \colon S^k \to S^n$ sia liscia. Poiché $k < n$, ogni punto di $S^k$ è un punto critico. Per il teorema di Sard (@thm:pou-sard) l'immagine $f(S^k)$ ha misura nulla, quindi esiste un punto $q \in S^n$ che non le appartiene. La proiezione stereografica da $q$ è un omeomorfismo $S^n \setminus \{q\} \to \mathbb{R}^n$. In $\mathbb{R}^n$ l'applicazione $t \mapsto (1 - t) u$ porta ogni punto $u$ in $\mathbf{0}$. Quindi $f$ è omotopa a un'applicazione costante in $S^n \setminus \{q\}$.

Il primo passaggio è necessario. Un'applicazione continua $S^k \to S^n$ può essere suriettiva, come mostrano le curve di Peano.
:::

::: solution exr:trnv-compute-cubic
1. Ci sono tre radici esattamente quando $4a^3 + 27b^2 < 0$, cioè per $a = -u$ con $u > 0$ e $|b| < 2u^{3/2}/\sqrt{27}$. Per $u \leq c \leq 27/4$ si ha $2u^{3/2}/\sqrt{27} \leq c$, quindi la regione è contenuta nel quadrato. La sua area è
$$ \int_0^c \frac{4 u^{3/2}}{\sqrt{27}} \, du = \frac{8 \, c^{5/2}}{5 \sqrt{27}} . $$
Il quadrato ha area $4c^2$. Quindi la frazione è $\dfrac{2 \sqrt c}{5\sqrt{27}} \approx 0.0770 \sqrt c$.
2. La funzione `ShareOfThree` in `examples/G9/transversality/cubic.go` fa questo. La funzione $y^3 + ay + b$ ha tre radici esattamente quando $a < 0$ ed è positiva in $-\sqrt{-a/3}$ e negativa in $\sqrt{-a/3}$. La tabella mostra un'esecuzione con $1000$ coppie per ogni $c$. Nessuna coppia ha dato un segno di $4a^3 + 27b^2$ discordante. Le tre esecuzioni usano gli stessi numeri casuali, quindi i loro errori vanno nella stessa direzione. Le deviazioni standard delle frazioni contate sono $0.006$, $0.008$ e $0.011$.

| $c$ | tre radici | parte attesa |
| --- | --- | --- |
| $1/4$ | $0.049$ | $0.0385$ |
| $1$ | $0.097$ | $0.0770$ |
| $4$ | $0.178$ | $0.1540$ |

3. Le radici sono le controimmagini di $(-a, -b)$ con $(x, y) \mapsto (x, y^3 - xy)$, l'applicazione dell'@ex:trnv-cusp. Una radice doppia significa che $(-a, -b)$ sta nell'immagine di $S(f)$, un insieme di valori critici. Per il teorema di Sard (@thm:pou-sard) questo insieme ha misura nulla, quindi una coppia casuale sta fuori con probabilità $1$.
:::

::: solution exr:trnv-noncompact
Sia $\beta \colon \mathbb{R} \to [0, 1]$ liscia con $\beta(0) = 1$ e $\beta(x) = 0$ per $|x| \geq 1$. Sia $q(x) = 1/(1 + x^2)$ e $g_n(x) = (x, \, q(x)(1 - \beta(x - n)))$. La seconda componente è almeno $0$ e vale $0$ in $x = n$. Quindi la sua derivata in quel punto è $0$ e $g_n$ non è trasversale all'asse $x$ in $n$. La differenza $g_n - f$ ha seconda componente $-q(x) \beta(x - n)$, che è $0$ fuori da $[n - 1, n + 1]$. Poiché $q$ e $q'$ tendono a $0$ all'infinito e $\beta$, $\beta'$ sono limitate, la differenza e la sua derivata tendono a $0$ uniformemente.

Quindi le applicazioni trasversali all'insieme chiuso $Z$ non sono aperte né rispetto a limiti uniformi sugli insiemi compatti né rispetto a un singolo limite uniforme su $\mathbb{R}$. Sia $\delta(x) = q(x)/2$. Se $|g - f| < \delta$, allora la seconda componente di $g$ è maggiore di $q/2 > 0$. Quindi $g$ evita $Z$ ed è trasversale ad esso.
:::

::: solution exr:trnv-embeddings-open
1. Intanto, $|g'(t)| > 1 - 2/\pi > 0$, quindi $g$ definisce un'immersione. Siano $s < t$ parametri di punti distinti. Possiamo supporre che $d = t - s \in (0, \pi]$, aggiungendo un periodo a uno di essi e cambiando i nomi. Allora $|\gamma(t) - \gamma(s)| = 2 \sin(d/2) \geq 2d/\pi$, poiché il seno è concavo su $[0, \pi/2]$. Ponendo $u = g - \gamma$ si ha $|u(t) - u(s)| \leq \int_s^t |u'| < 2d/\pi$. Quindi $g(t) - g(s) \neq \mathbf{0}$. Un'immersione iniettiva della circonferenza compatta è un embedding.
2. Sia $c > 2/\pi$. Scegli una funzione liscia $\lambda$ di periodo $2\pi$, con $|\lambda| \leq c$, con integrale $2$ su $[0, \pi]$ e integrale $-2$ su $[\pi, 2\pi]$. Questo è possibile poiché $c\pi > 2$: prendi una costante tra $2/\pi$ e $c$ sulla maggior parte dell'intervallo $[0, \pi]$, un decadimento liscio a $0$ vicino agli estremi, e la negativa su $[\pi, 2\pi]$. Poni $g(t) = \gamma(t) + \bigl( \int_0^t \lambda, \, 0 \bigr)$. Ha periodo $2\pi$ e $|g' - \gamma'| \leq c$. Ma $g(0) = (1, 0)$ e $g(\pi) = (-1 + 2, 0) = (1, 0)$, quindi $g$ non è iniettiva.
3. *Il numero $a$.* Se non esiste un tale numero, allora esistono $x_j \neq y_j$ con $|f(x_j) - f(y_j)|/|x_j - y_j| \to 0$. Dopo aver estratto una sottosuccessione, $x_j \to x$ e $y_j \to y$. Allora $f(x) = f(y)$, quindi $x = y$. Come nell'@eq:trnv-difference-quotient, in una carta i quozienti tendono a $|df_x(u)|$ per un vettore $u \neq \mathbf{0}$, a meno di un fattore limitato inferiormente. Quindi $df_x(u) = \mathbf{0}$, una contraddizione. *Il numero $C$.* Prendi un numero finito di carte le cui immagini contengono palle chiuse $\overline{B_i}$ tali che le palle aperte coprano $M$. Per un numero di Lebesgue esiste un $\eta > 0$ tale che i punti di $M$ con $|x - y| < \eta$ stanno in una palla comune. *Vicino alla diagonale:* se $|x - y| < \eta$, integra la derivata di $u$ lungo il segmento nella palla. È al più una costante per $d_1(f, g)$, e la distanza nella carta è al più una costante per $|x - y|$. *Lontano dalla diagonale:* se $|x - y| \geq \eta$, allora $|u(x) - u(y)| \leq 2 d_1(f, g) \leq (2/\eta) \, d_1(f, g) \, |x - y|$. La costante maggiore è $C$. Ora sia $d_1(f, g) < \delta = a/(2C)$. Allora $|g(x) - g(y)| \geq (a - a/2)|x - y|$, quindi $g$ è iniettiva. Per una curva in $M$ passante per $x$ con velocità $v$, la stessa stima dà $|dg_x(v)| \geq (a/2)|v|$. Quindi $g$ è un'immersione iniettiva, e un embedding.
:::

::: solution exr:trnv-symmetric-rank
Sia $A_0$ simmetrica di rango $i$. L'immagine di $A_0$ è il complemento ortogonale di $\ker A_0$. In una base ortonormale formata dagli ultimi $n - i$ vettori che generano $\ker A_0$, la matrice $A_0$ ha blocchi $P_0$, $0$, $0$, $0$ con una $P_0$ simmetrica invertibile di ordine $i$. Il passaggio a un'altra base ortonormale è un isomorfismo lineare dello spazio delle matrici simmetriche e non cambia il rango. Per una matrice simmetrica $A$ vicina ad $A_0$ indichiamo con $P$, $Q$, $Q^{\mathsf T}$, $S$ i suoi blocchi. Per l'@eq:trnv-block il rango è $i$ esattamente quando
$$ \Psi(A) = S - Q^{\mathsf T} P^{-1} Q = 0 . $$
La matrice $\Psi(A)$ è simmetrica di ordine $n - i$ e $\Psi$ è una submersione nello spazio di queste matrici, poiché $S$ è libera. Questo spazio ha dimensione $\tfrac12(n - i)(n - i + 1)$, che è la codimensione.

In $A_0$ si ha $Q = 0$, quindi la derivata di $\Psi$ manda $B$ nel suo blocco al posto di $S$. Il suo nucleo è formato dalle matrici simmetriche $B$ per cui tale blocco è $0$. Questo significa che $\mathbf{v}^{\mathsf T} B \mathbf{w} = 0$ per ogni $\mathbf{v}, \mathbf{w} \in \ker A_0$.

Le codimensioni per i nuclei di dimensione $1$, $2$, $3$ sono $1$, $3$, $6$. Una famiglia con uno o due parametri trasversale a tutte queste sottovarietà ha solo matrici il cui nucleo ha dimensione al più $1$. In una famiglia con tre parametri un nucleo di dimensione $2$ può comparire in punti isolati e persistervi dopo una spinta.
:::

::: solution exr:trnv-distinct-values
Chiamiamo buone le funzioni dell'esercizio.

*Densa.* Per il @cor:trnv-generic esiste, vicino a una funzione data, una funzione $f$ con hessiane invertibili nei suoi punti critici $p_1, \dots, p_l$. Scegli funzioni lisce $\beta_i \geq 0$ con supporti disgiunti, tali che $\beta_i = 1$ su un intorno $V_i$ di $p_i$. Sia $f_{\mathbf{c}} = f + \sum c_i \beta_i$. Sull'insieme compatto $M \setminus \bigcup V_i$ il differenziale $df$ non si annulla. Quindi per $|\mathbf{c}|$ abbastanza piccolo il differenziale di $f_{\mathbf{c}}$ non si annulla nemmeno lì. Su $V_i$ si ha $df_{\mathbf{c}} = df$. Quindi $f_{\mathbf{c}}$ ha gli stessi punti critici con le stesse hessiane, e i valori sono $f(p_i) + c_i$. Per $\mathbf{c}$ abbastanza piccolo questi sono tutti distinti. Per $\mathbf{c} \to \mathbf{0}$ si ha $d_q(f_{\mathbf{c}}, f) \to 0$ per ogni $q$.

*Aperto.* Sia $f$ buona. Attorno a ogni $p_i$ prendi una carta e una piccola palla chiusa $K_i$ al suo interno con centro $p_i$, tale che la matrice $A = \operatorname{Hess} f(p_i)$ soddisfi $|\operatorname{Hess} f(x) - A| \leq \tfrac14 |A^{-1}|^{-1}$ su $K_i$, rispetto alla norma operatore. Se $d_2(f, g)$ è piccola, allora $|\operatorname{Hess} g(x) - A| \leq \tfrac12 |A^{-1}|^{-1}$ su $K_i$. Per il teorema del valore medio $|\nabla g(x) - \nabla g(y) - A(x - y)| \leq \tfrac12 |A^{-1}|^{-1} |x - y|$, e $|A(x - y)| \geq |A^{-1}|^{-1}|x - y|$. Quindi $\nabla g$ è iniettiva su $K_i$ e $g$ ha al più un punto critico in $K_i$. La sua hessiana in quel punto è invertibile. Fuori dagli interni delle $K_i$ il differenziale $df$ non si annulla su un insieme compatto, quindi $dg$ non ha zeri per $d_1(f, g)$ abbastanza piccolo. Scegli le $K_i$ abbastanza piccole che gli intervalli $f(K_i)$ siano disgiunti. Per $d_0(f, g)$ abbastanza piccolo gli insiemi $g(K_i)$ sono anch'essi disgiunti. Quindi punti critici distinti di $g$ hanno valori distinti.
:::

::: solution exr:trnv-circle-maps
Chiama $f$ buona se soddisfa la condizione. Vicino a ogni applicazione esiste un'applicazione buona. Intanto, il @thm:trnv-jet per $L_0(S^1, S^1)$, che ha codimensione $1$, dà un'applicazione vicina a essa la cui derivata seconda non è $0$ in ogni punto critico. Poi rendiamo i valori distinti come nella soluzione dell'@exr:trnv-distinct-values. Se $f$ è stabile, allora $f = \psi \circ g \circ \varphi$ con una $g$ buona e diffeomorfismi $\psi$, $\varphi$. I punti critici di $f$ sono i punti $\varphi^{-1}(q)$ al variare dei punti critici $q$ di $g$. Per la regola della derivazione composta lì risulta $f'' \neq 0$, poiché i termini con $g'(q) = 0$ si annullano. I valori sono $\psi(g(q))$, e sono tutti distinti. Quindi $f$ è buona.

Ora sia $f$ buona e sia $g$ vicina a $f$.

*Nessun punto critico.* Siano $F, G \colon \mathbb{R} \to \mathbb{R}$ dei sollevamenti, con $F(x + 2\pi) = F(x) + 2\pi d$. Le derivate $F'$ e $G'$ non hanno zeri e hanno lo stesso segno. Le applicazioni $f$ e $g$ hanno lo stesso grado $d$, poiché le applicazioni vicine sono omotope (@exr:trnv-near-homotopic). Qui $d \neq 0$, poiché $F$ è monotona. Quindi $F$ e $G$ sono diffeomorfismi di $\mathbb{R}$. Sia $\Phi = F^{-1} \circ G$. Allora $F(\Phi(x) + 2\pi) = G(x) + 2\pi d = G(x + 2\pi)$, quindi $\Phi(x + 2\pi) = \Phi(x) + 2\pi$. Quindi $\Phi$ definisce un diffeomorfismo $\varphi$ di $S^1$ con $g = f \circ \varphi$.

*Con punti critici.* Siano $p_1, \dots, p_l$ i punti critici di $f$ in ordine ciclico. Per la dimostrazione dell'@exr:trnv-distinct-values, $g$ ha al più un punto critico vicino a ogni $p_i$ e nessun altro. Poiché $f'$ cambia segno in $p_i$, anche $g'$ cambia segno vicino a $p_i$. Quindi esiste esattamente un punto critico $q_i$ di $g$ vicino a $p_i$. I valori $w_i = g(q_i)$ sono vicini ai punti distinti $v_i = f(p_i)$, quindi hanno lo stesso ordine ciclico su $S^1$. Esiste un diffeomorfismo $\psi$ di $S^1$ vicino all'identità tale che $\psi(v_i) = w_i$ per ogni $i$: si spostano i $v_i$ all'interno di archi piccoli e disgiunti. Sostituisci $f$ con $\psi \circ f$ e possiamo assumere $v_i = w_i$.

Scegli sollevamenti $F$ e $G$ che sono vicini tra loro. Allora $F(p_i) = G(q_i)$, poiché tutti e due sono sollevamenti di $v_i$ e sono vicini tra loro. Sull'arco da $p_i$ a $p_{i+1}$ la funzione $F$ è strettamente monotona, e lo stesso vale per $G$ sull'arco da $q_i$ a $q_{i+1}$, con gli stessi valori agli estremi. Sia $\varphi$ la funzione $F^{-1} \circ G$ su ogni arco, con l'inversa della restrizione di $F$. Queste applicazioni si incollano in un omeomorfismo $\varphi$ di $S^1$ tale che $f \circ \varphi = g$. È liscio con $\varphi' > 0$ all'interno degli archi. Vicino a $p_i$ si ha $F(x) = v \pm (x - p_i)^2 k(x)$ con una funzione liscia $k > 0$, per la formula di Taylor, quindi $F = v \pm u^2$ con la coordinata liscia $u = (x - p_i)\sqrt{k(x)}$. Allo stesso modo $G = v \pm w^2$ vicino a $q_i$ con una coordinata $w$, e con lo stesso segno, poiché le derivate seconde sono vicine. L'applicazione $\varphi$ mantiene i lati dei punti critici, quindi è data da $u = w$. Quindi $\varphi$ è liscia con $\varphi' > 0$ anche in $q_i$. Così $g = f \circ \varphi$ con un diffeomorfismo $\varphi$, e $f$ è stabile.
:::

::: solution exr:trnv-triple-points
*La famiglia.* Sia $j \colon S \to \mathbb{R}^a$ un'immersione e sia $\mathcal{P}$ lo spazio delle applicazioni polinomiali $\mathbb{R}^a \to \mathbb{R}^3$ di grado al più $3$. Sia $g_p = f + p \circ j$. Per $p$ piccolo questa è un'immersione vicino a $f$ in ogni $d_q$, per il @thm:trnv-stability.

*Valori in punti diversi.* Siano $u_1, \dots, u_4 \in \mathbb{R}^a$ distinti. Per ogni $i$ esiste un polinomio di grado al più $3$ che vale $1$ in $u_i$ e $0$ negli altri tre punti. È un prodotto di tre funzioni affini. Ognuna di esse vale $1$ in $u_i$ e $0$ in un altro punto. Quindi $p \mapsto (p(u_1), \dots, p(u_4))$ è suriettiva su $(\mathbb{R}^3)^4$. Lo stesso vale per due e per tre punti.

*Trasversalità.* Sia $S^{(k)}$ la varietà delle $k$-ple di punti distinti di $S$, di dimensione $2k$. L'applicazione $(x_1, \dots, x_k, p) \mapsto (g_p(x_1), \dots, g_p(x_k))$ da $S^{(k)} \times \mathcal{P}$ a $(\mathbb{R}^3)^k$ è una submersione per $k \leq 4$. Quindi per il @thm:trnv-parametric, per quasi ogni $p$ l'applicazione $S^{(k)} \to (\mathbb{R}^3)^k$ è trasversale a $\Delta_k = \{ (y, \dots, y) \}$ per $k = 2, 3, 4$. La codimensione di $\Delta_k$ è $3(k - 1)$. Fissato un $p$ di questo tipo piccolo, poni $g = g_p$.

*Quattro punti.* Qui $8 < 9$, quindi non ce ne sono.

*Compattezza.* Poiché $g$ è un'immersione, ogni punto di $S$ ha un intorno su cui $g$ è iniettiva. Per un numero di Lebesgue esiste un $\eta > 0$ tale che $g(x) = g(y)$ e $x \neq y$ implicano che $x$ e $y$ hanno distanza almeno $\eta$. Quindi l'insieme $W_k$ delle tuple in $S^{(k)}$ con valori uguali è chiuso nel prodotto di $k$ copie di $S$, ed è compatto.

*Tre punti.* La dimensione di $S^{(3)}$ è $6$, che è la codimensione di $\Delta_3$. Quindi $W_3$ è una varietà compatta di dimensione $0$, un insieme finito.

*Due punti.* L'insieme $W_2$ è una sottovarietà compatta di dimensione $4 - 3 = 1$. In $(x, y) \in W_2$ la trasversalità afferma che i vettori $(dg_x(v), dg_y(w))$ e $(z, z)$ generano $\mathbb{R}^3 \times \mathbb{R}^3$. Con l'applicazione $(a, b) \mapsto a - b$, che è suriettiva con nucleo $T\Delta_2$, questo significa $dg_x(T_xS) + dg_y(T_yS) = \mathbb{R}^3$. Quindi i due piani tangenti sono diversi e i fogli si incontrano con un angolo non nullo.
:::

::: solution exr:trnv-cusp-form
*Preparazione.* Sostituisci la coordinata $Y$ del codominio con $Y - g_x(\mathbf{0}) X$. Allora $g_x(\mathbf{0}) = 0$ e le condizioni $g_y = g_{yy} = 0$, $g_{xy} \neq 0$, $g_{yyy} \neq 0$ in $\mathbf{0}$ restano invariate. Così la serie di Taylor di $g$ in $\mathbf{0}$ non ha termini di grado al più $1$, nessun termine $y^2$, un termine $g_{xy} \, xy$ e un termine $e y^3$ con $e = g_{yyy}/6 \neq 0$.

*Divisione.* Scrivi l'enunciato dato per $u = y^3$ come
$$ y^3 = 3a(f) \, y^2 + b(f) \, y + c(f) $$
con funzioni lisce $a$, $b$, $c$ di $(X, Y)$ vicino a $\mathbf{0}$. Confrontiamo i coefficienti di Taylor in $\mathbf{0}$, dove $f = (x, g)$.

- Il termine costante dà $c(\mathbf{0}) = 0$. Il termine $y$ dà $b(\mathbf{0}) = 0$, e il termine $y^2$ dà $a(\mathbf{0}) = 0$, poiché $g$ non li contiene.
- Il termine $x$ dà $c_X(\mathbf{0}) = 0$.
- Il termine $y^3$ dà $1 = c_Y(\mathbf{0}) \, e$. I prodotti $a(f)y^2$ e $b(f)y$ non contengono $y^3$, poiché $g(0, y)$ inizia con $e y^3$. Quindi $c_Y(\mathbf{0}) \neq 0$.
- Il termine $xy$ dà $0 = b_X(\mathbf{0}) + c_Y(\mathbf{0}) \, g_{xy}$. I termini di grado $2$ di $c$ contribuiscono solo con $x^2$ e termini di grado almeno $3$. Quindi $b_X(\mathbf{0}) \neq 0$.

*Completamento del cubo.* Poni $y' = y - a(f)$. Poiché $y^3 - 3a y^2 - b y - c = 0$ con $y = y' + a$, otteniamo
$$ y'^3 - (b + 3a^2) \, y' - (c + ab + 2a^3) = 0 . $$
Siano $b' = b + 3a^2$ e $c' = c + ab + 2a^3$, due funzioni di $(X, Y)$. L'equazione dice che $c'(f) = y'^3 - b'(f) \, y'$.

*Le coordinate.* Nel codominio prendi $X' = b'(X, Y)$ e $Y' = c'(X, Y)$. In $\mathbf{0}$ le funzioni $a$, $b$ e $c$ si annullano, quindi $b'_X = b_X \neq 0$, $c'_X = c_X = 0$ e $c'_Y = c_Y \neq 0$. Il determinante jacobiano è $b_X c_Y \neq 0$. Nel dominio prendi $x' = b'(f(x, y))$ e $y' = y - a(f(x, y))$. Poiché $f$ ha derivate parziali $(1, 0)$ e $(0, 0)$ in $\mathbf{0}$, le derivate parziali di $x'$ sono $b_X$ e $0$, e $\partial y'/\partial y = 1$. Il determinante è $b_X \neq 0$. Per il teorema della funzione inversa tutte e due le coppie sono coordinate vicino a $\mathbf{0}$. In esse l'applicazione $f$ è
$$ X' = x' , \qquad Y' = y'^3 - x' y' . $$
:::
