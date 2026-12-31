---
title: Soluzioni
source: content/G5-algebraic-topology/03-van-kampen/solutions.md
source_hash: "4c1dbc66"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:svk-examples
1. L'applicazione $(r_a)_*$ manda $[a]$ in $1$ e $[b]$ in $0$, quindi la classe di $a \cdot b \cdot a^{-1} \cdot a \cdot a$ va in $1 + 0 - 1 + 1 + 1 = 2$.
2. $a b b^{-1} a^{-1} b$ si riduce a $b$, e $a^{-1} b a b^{-1} b a^{-1}$ si riduce a $a^{-1} b a a^{-1}$ e poi a $a^{-1} b$.
3. Se $\varphi \colon G \to A$ è un omomorfismo e $A$ è abeliano, allora $\varphi(g h g^{-1} h^{-1}) = \varphi(g) \varphi(h) \varphi(g)^{-1} \varphi(h)^{-1} = 1$, poiché i fattori commutano.
:::

::: answer chk:svk-free-product
1. La parola unita è $x y y x x y y = x y^2 x^2 y^2$. Poiché $x^2 = 1$ diventa $x y^4 = x y$. Quindi la forma normale è $x y$.
2. $\varphi(s t s) = \sigma \tau \sigma$ manda $x$ in $\sigma(\tau(-x)) = \sigma(1 + x) = -1 - x$, la riflessione in $-\frac12$. Inoltre $(s t s)^2 = s t s s t s = s t t s = s s = 1$.
3. Un omomorfismo da $G_1 \ast_H G_2$ è una coppia $\varphi_1$, $\varphi_2$ con $\varphi_1 i_1 = \varphi_2 i_2$, e allora $\varphi_1 = \varphi_2 i_2 i_1^{-1}$ è determinato da $\varphi_2$. Quindi $G_2$, con le applicazioni $i_2 i_1^{-1} \colon G_1 \to G_2$ e $\mathrm{id} \colon G_2 \to G_2$, ha la proprietà universale del pushout. Due pushout delle stesse applicazioni sono isomorfi, per l'unicità nella proprietà universale.
:::

::: answer chk:svk-theorem
1. $U$ e $V$ sono omeomorfi a $\mathbb{R}^2$ con proiezione stereografica, come nella @prop:tmap-stereographic, quindi sono semplicemente connessi, e $U \cap V$ è connesso per archi. Il teorema dà $\pi_1(S^2) \cong 1 \ast_{\pi_1(U \cap V)} 1 = 1$.
2. No. Per la @prop:svk-wedge il gruppo è $F_3$, e $a b a^{-1} b^{-1} c$ è una parola ridotta diversa dalla parola vuota, quindi non è $1$ (@thm:pres-reduced-unique).
3. Il cammino $g_i$ termina il laccio $h_i$, che deve stare in $U_i$, e inizia il laccio $h_{i+1}$, che deve stare in $U_{i+1}$. Quindi $g_i$ deve stare in tutti e due gli insiemi.
:::

::: answer chk:svk-graphs
1. $9 - 6 + 1 = 4$, quindi il gruppo è $F_4$.
2. No. Ogni albero massimale di un grafo finito connesso ha $V - 1$ lati, quindi $E - V + 1 = 7 - 5 + 1 = 3$ lati restano fuori dall'albero, qualunque albero tu prenda.
3. $4 \cdot 3^2 = 36$. Il cammino legge $a b b^{-1} a$, che si riduce ad $a^2$.
:::

::: answer chk:svk-cells
1. $\langle a, b \mid a^2 b^3 \rangle$. La sua matrice degli esponenti è $(2, 3)$, i cui elementi hanno massimo comun divisore $1$, quindi la sua forma di Smith è $(1, 0)$ e l'abelianizzazione è $\mathbb{Z}$.
2. Il gruppo di un punto è banale, e il teorema dà il gruppo banale diviso per la classe del laccio costante, che è banale. Questo è coerente con la @prop:fgrp-sphere.
3. $\pi_1(Y) \cong \pi_1(S^1) \cong \mathbb{Z}$, per la @prop:svk-higher-cells.
:::

::: answer chk:svk-surfaces
1. No. Numera i vertici $v_0, \dots, v_6 = v_0$. I lati $a$ incollano $v_0$ a $v_4$ e $v_1$ a $v_3$, i lati $b$ incollano $v_1$ a $v_5$ e $v_2$ a $v_4$, e i lati $c$ incollano $v_2$ a $v_0$ e $v_3$ a $v_5$. Quindi ci sono due classi, $\{ v_0, v_2, v_4 \}$ e $\{ v_1, v_3, v_5 \}$. Come nell'avvertenza, il bordo incollato è un grafo theta. Prendi il lato $a$ come albero massimale. Allora $b$ e $c$ danno una base del gruppo libero di rango $2$, e la parola diventa $b c b^{-1} c^{-1}$. Quindi il gruppo è $\langle b, c \mid b c b^{-1} c^{-1} \rangle \cong \mathbb{Z}^2$, e l'abelianizzazione è $\mathbb{Z}^2$. L'esagono è un altro modo di dire il toro.
2. $N_4$, poiché $h - 1 = 3$.
3. I punti di un segmento della retrazione hanno gli stessi angoli di $z$ e $w$, quindi hanno tutti la stessa proiezione. L'insieme $W$ è formato dai punti la cui proiezione non sta su $k$.
:::

## Esercizi

::: solution exr:svk-reduce-words
$a b b^{-1} a^{-1} b a \to a a^{-1} b a \to b a$. Poi, $a b a^{-1} a b^{-1} b a^{-1} \to a b b^{-1} b a^{-1} \to a b a^{-1}$. Infine, $b^{-1} a a^{-1} b a b a^{-1} b^{-1} \to b^{-1} b a b a^{-1} b^{-1} \to a b a^{-1} b^{-1}$. Le immagini in $\mathbb{Z}^2$ sono $(1, 1)$, $(0, 1)$ e $(0, 0)$. Quindi solo la terza parola viene mandata in $0$. Nessuna delle tre è $1$ in $F_2$, poiché ogni forma ridotta è una parola diversa dalla parola vuota, e ogni elemento ha esattamente una forma ridotta (@thm:pres-reduced-unique). La terza parola è un commutatore: appartiene al nucleo dell'applicazione in $\mathbb{Z}^2$ ma non è $1$.
:::

::: solution exr:svk-theta
Prendi $p$ come punto base. Allora $\gamma_{e_2} = e_2 \cdot \bar{e}_1$ e $\gamma_{e_3} = e_3 \cdot \bar{e}_1$, poiché il cammino in $T$ da $q$ a $p$ è $\bar{e}_1$. Per il @thm:svk-graph-free, $\pi_1(\Theta, p)$ è libero su $[\gamma_{e_2}]$ e $[\gamma_{e_3}]$, quindi è $F_2$. Il laccio $e_2 \cdot \bar{e}_3$ è omotopo a $e_2 \cdot \bar{e}_1 \cdot e_1 \cdot \bar{e}_3 = \gamma_{e_2} \cdot \bar{\gamma}_{e_3}$, quindi la sua classe è $[\gamma_{e_2}][\gamma_{e_3}]^{-1}$.
:::

::: solution exr:svk-cube-rank
Nomina i vertici con le stringhe $000, \dots, 111$, con un lato tra due stringhe che differiscono in una sola posizione. Prendi i sette lati da $000$ a $100$, $010$ e $001$, da $100$ a $110$ e $101$, da $010$ a $011$, e da $110$ a $111$. Formano un albero che contiene tutti gli $8$ vertici, quindi è un albero massimale. I cinque lati fuori dall'albero collegano $010$ a $110$, $001$ a $101$, $001$ a $011$, $101$ a $111$, e $011$ a $111$. Così $\pi_1(X) \cong F_5$, e $E - V + 1 = 12 - 8 + 1 = 5$.
:::

::: solution exr:svk-lean-commutator
Mathlib dispone di un'istanza di `DecidableEq` su `FreeGroup α`, che confronta le parole ridotte, e `decide` la esegue.

```lean
import Mathlib.GroupTheory.FreeGroup.Reduce

open FreeGroup

example : (of 0 * of 1 * (of 0)⁻¹ * (of 1)⁻¹ : FreeGroup (Fin 2)) ≠ 1 := by
  decide
```
:::

::: solution exr:svk-pseudo-projective
Sia $\varphi(z) = z^n$ su $S^1$, e sia $Y = S^1 \cup_\varphi D^2$. Due punti di $S^1$ hanno la stessa immagine secondo $\varphi$ esattamente quando $z^n = w^n$, cioè quando $w = e^{2 \pi i k / n} z$ per qualche $k$. Queste sono le classi della relazione generata da $z \sim e^{2 \pi i / n} z$. Ora ragiona con due applicazioni inverse, come nella dimostrazione del @lem:svk-polygon. L'applicazione $\varphi$ è suriettiva, ed è chiusa poiché $S^1$ è compatta e di Hausdorff, quindi è un'applicazione quoziente (@prop:spq-closed-surjection). L'applicazione quoziente $D^2 \to X_n$, sulla circonferenza del bordo, è costante sulle fibre di $\varphi$. Quindi induce un'applicazione continua $S^1 \to X_n$ (@thm:spq-quotient-universal), e insieme all'applicazione quoziente su $D^2$ un'applicazione continua $Y \to X_n$. Nella direzione opposta, l'applicazione $D^2 \to Y$ è costante sulle classi di $X_n$, quindi induce un'applicazione continua $X_n \to Y$. Le due applicazioni sono inverse l'una dell'altra, quindi $X_n$ è omeomorfa a $Y$, e per l'@ex:svk-cyclic il suo gruppo è $\mathbb{Z}/n$. Gruppi di ordini diversi non sono isomorfi, quindi gli spazi $X_n$ hanno tipi omotopici diversi (@thm:fgrp-homotopy-invariance). Lo spazio $X_2$ identifica $z$ con $-z$, quindi è il piano proiettivo.
:::

::: solution exr:svk-sphere-wedge-circle
Per $S^2 \vee S^1$, prendi il punto base di $S^2$ al polo nord, con una calotta aperta come suo intorno, e un piccolo arco aperto attorno al punto base di $S^1$. Tutti e due si retraggono per deformazione sul punto base. Quindi la @prop:svk-wedge dà $\pi_1(S^2) \ast \pi_1(S^1) = 1 \ast \mathbb{Z} \cong \mathbb{Z}$. Per $S^1 \vee S^2 \vee \mathbb{R}P^2$ prendi il punto base di $\mathbb{R}P^2$ nell'immagine del centro del disco, con l'immagine di un piccolo disco aperto attorno al centro, che si retrae radialmente sul centro. Il gruppo è $\mathbb{Z} \ast 1 \ast \mathbb{Z}/2 \cong \mathbb{Z} \ast \mathbb{Z}/2$. Non è abeliano: con generatori $a$ di $\mathbb{Z}$ e $t$ di $\mathbb{Z}/2$, le parole ridotte $a t$ e $t a$ sono diverse.
:::

::: solution exr:svk-two-lines
Ogni retta per l'origine è unione di raggi da $0$, quindi $X$ è unione di raggi aperti da $0$. La retrazione per deformazione $(x, t) \mapsto (1 - t) x + t x / |x|$ di $\mathbb{R}^3 \setminus \{ 0 \}$ su $S^2$ (@prop:htpy-punctured-space) sposta ogni punto lungo il suo raggio. Si restringe quindi a una retrazione per deformazione di $X$ su $S^2$ meno i quattro punti $\pm u$, $\pm v$ dove le rette incontrano $S^2$. Ruota in modo che $u$ e $v$ stiano sull'equatore. La proiezione stereografica da $u$ manda $S^2 \setminus \{ u \}$ omeomorficamente sul piano per $0$ perpendicolare a $u$, come nella @prop:tmap-stereographic. Manda l'equatore meno $u$ su una retta, quindi i tre punti $-u$, $v$, $-v$ vanno in tre punti su una retta. Un omeomorfismo $(x, y) \mapsto (h(x), y)$ del piano, con $h$ lineare a tratti e crescente, li porta in $(-1, 0)$, $(0, 0)$ e $(1, 0)$. Sia $U = \{ x < \frac12 \}$ meno i primi due punti e $V = \{ x > \frac14 \}$ meno il terzo. Un'applicazione $(x, y) \mapsto (k(x), y)$, con $k$ omeomorfismo crescente di $(-\infty, \frac12)$ su $\mathbb{R}$ che manda $-1$ in $-1$ e $0$ in $1$, manda $U$ sul piano meno $(\pm 1, 0)$. Quindi $\pi_1(U) \cong F_2$ per l'@ex:svk-figure-eight. L'insieme $V$ è un insieme convesso meno un punto, quindi $\pi_1(V) \cong \mathbb{Z}$, e $U \cap V$ è una striscia convessa. Quindi $\pi_1(X) \cong F_2 \ast \mathbb{Z} \cong F_3$. Se le due rette sono parallele, $X$ è il prodotto del piano meno due punti per $\mathbb{R}$. Per la @prop:fgrp-product il suo gruppo è $F_2 \times 1 \cong F_2$.
:::

::: solution exr:svk-dihedral-index-two
Per il @thm:pres-dyck esiste un omomorfismo $\varepsilon \colon G \to \mathbb{Z}/2$ con $\varepsilon(s) = \varepsilon(t) = 1$, poiché $s^2$ e $t^2$ vanno in $0$. Manda una parola ridotta nella sua lunghezza modulo $2$. Quindi le parole di lunghezza pari formano il suo nucleo, un sottogruppo di indice $2$, poiché $\varepsilon$ è suriettivo. Per l'@ex:svk-infinite-dihedral ogni elemento è $c^k$ oppure $c^k t$ con $c = t s$. Ora $\varepsilon(c^k) = 0$ e $\varepsilon(c^k t) = 1$, quindi il nucleo è $\{ c^k \}$, il sottogruppo generato da $c$, oppure da $c^{-1} = s t$. L'applicazione $\varphi$ manda $c^k$ nella traslazione di $k$, quindi le potenze di $c$ sono tutte diverse e il nucleo è isomorfo a $\mathbb{Z}$.
:::

::: solution exr:svk-rp2-wedge
Scegli come punto base di ogni $\mathbb{R}P^2$ l'immagine del centro del disco. L'immagine di un piccolo disco aperto attorno al centro è aperta e si retrae radialmente sul centro, quindi si applica la @prop:svk-wedge. Il gruppo è $\mathbb{Z}/2 \ast \mathbb{Z}/2$, il gruppo diedrale infinito dell'@ex:svk-infinite-dihedral. Se $s$ e $t$ sono i generatori, allora $t s$ ha ordine infinito, poiché $\varphi(t s)$ è la traslazione $x \mapsto x + 1$.
:::

::: solution exr:svk-abelianize-compute
`Reduce` restituisce `ba`, `abA` e `abAB`. `Abelianize` fornisce questi risultati. Per $\langle a, b \mid a^3 b^{-2} \rangle$ la matrice è $(3, -2)$, con massimo comun divisore $1$, quindi il gruppo è $\mathbb{Z}$. Per $\langle a, b \mid a^2 b^2 \rangle$ la matrice $(2, 2)$ diventa $(2, 0)$ sottraendo la prima colonna dalla seconda, quindi il gruppo è $\mathbb{Z} \oplus \mathbb{Z}/2$. Per $\langle a, b, c \mid a^2 b^4 c^6 \rangle$ il massimo comun divisore della riga è $2$, quindi il gruppo è $\mathbb{Z}^2 \oplus \mathbb{Z}/2$. Per $\langle a, b \mid a b a^{-1} b^{-2} \rangle$ la riga è $(0, -1)$, quindi il gruppo è $\mathbb{Z}$. Per l'ultimo gruppo le righe sono $(0, 0, 0)$ e $(2, 0, -3)$, con forma di Smith diagonale $(1)$, quindi il gruppo è $\mathbb{Z}^2$.
:::

::: solution exr:svk-klein-mobius
Sia $F \colon F(a, b) \to F(x, y)$ l'omomorfismo che manda $a \mapsto x y$ e $b \mapsto y^{-1}$. Allora $F(a b a b^{-1}) = x y y^{-1} x y y = x^2 y^2$. Sia $G \colon F(x, y) \to F(a, b)$ l'omomorfismo che manda $x \mapsto a b$ e $y \mapsto b^{-1}$. Allora $G(x^2 y^2) = a b a b b^{-1} b^{-1} = a b a b^{-1}$. Quindi per il @thm:pres-dyck tutte e due le applicazioni passano ai quozienti. Inoltre $G F(a) = a b b^{-1} = a$, $G F(b) = b$, $F G(x) = x y y^{-1} = x$ e $F G(y) = y$. Quindi le applicazioni indotte sono isomorfismi inversi, poiché un omomorfismo è determinato dai suoi valori sui generatori.
:::

::: solution exr:svk-arcs-circle
Sia $U$ che $V$ sono omeomorfi a un intervallo aperto, quindi sono contraibili, e $\pi_1(U) \ast \pi_1(V)$ è banale. Ma $\pi_1(S^1) \cong \mathbb{Z}$ (per il @thm:fgrp-circle), quindi $\Phi$ non è suriettiva. L'intersezione $U \cap V$ è la semicirconferenza aperta superiore, che contiene $i$, insieme alla semicirconferenza inferiore. Nella dimostrazione della parte 1, un laccio attorno alla circonferenza ha punti di rottura $f(s_i)$ sulla semicirconferenza inferiore, e non esiste alcun cammino $g_i$ in $U \cap V$ da $i$ a un tale punto. Ogni laccio in $i$ in $U$ o in $V$ è nullomotopo lì, quindi ogni prodotto di questi lacci è nullomotopo in $S^1$, mentre il laccio che compie un giro completo non lo è.
:::

::: solution exr:svk-universal-proof
Definisci $\varphi$ su tutte le parole ponendo $\varphi(g_1, \dots, g_m) = \varphi_{\alpha_1}(g_1) \cdots \varphi_{\alpha_m}(g_m)$. Una riduzione elementare non cambia questo valore: cancellare un elemento identità elimina il fattore $\varphi_\alpha(1) = 1$, e fondere $g$ e $h$ di $G_\alpha$ usa $\varphi_\alpha(g) \varphi_\alpha(h) = \varphi_\alpha(g h)$. Quindi $\varphi(w) = \varphi(\operatorname{red}(w))$ per ogni parola $w$. Per $u$ e $v$ ridotti ottieni $\varphi(u \cdot v) = \varphi(\operatorname{red}(u v)) = \varphi(u v) = \varphi(u) \varphi(v)$. Quindi $\varphi$ è un omomorfismo sul prodotto libero, e $\varphi(\iota_\alpha(g)) = \varphi_\alpha(g)$. Un secondo omomorfismo $\psi$ con $\psi \iota_\alpha = \varphi_\alpha$ coincide con $\varphi$ su ogni $G_\alpha$. Questi sottogruppi generano il prodotto libero, poiché $(g_1, \dots, g_m) = g_1 \cdots g_m$, quindi $\psi = \varphi$.
:::

::: solution exr:svk-tree-contractible
Un albero non ha lati da un vertice a se stesso, poiché tale lato sarebbe un cammino chiuso formato da lati distinti. Gli estremi di un lato hanno valori di $d$ che differiscono al più di $1$. Prima di tutto, un cammino chiuso $u_0, u_1, \dots, u_m = u_0$ con $m > 0$ che non torna mai indietro contiene un cammino chiuso formato da lati distinti. Prendi $i < j$ con $u_i = u_j$ e con $j - i$ il più piccolo possibile. Allora $u_i, \dots, u_{j-1}$ sono distinti. Se $j - i \ge 3$, due lati del tratto da $u_i$ a $u_j$ hanno coppie di estremi diverse, quindi sono distinti. Se $j - i = 2$, i due lati sono distinti perché il cammino non torna indietro in $u_{i+1}$. Se $j - i = 1$, il lato è un lacerto. Un cammino minimo da $x_0$ non torna mai indietro. Sia $e$ il lato che unisce $v$ e $w$ con $d(v) = d(w) = n$. Segui un cammino minimo da $x_0$ a $v$, poi $e$, poi un cammino minimo da $w$ di ritorno a $x_0$. L'ultimo lato del primo cammino ha l'altro estremo a distanza $n - 1$, mentre $e$ lo ha a distanza $n$, quindi il cammino non torna indietro né in $v$ né in $w$. Questo contraddice il primo passo, quindi $d(w) = d(v) \pm 1$ per ogni lato. Allo stesso modo, supponi che un vertice $v$ con $d(v) = n + 1$ abbia due lati $e \neq e'$ verso vertici $w$ e $w'$ con $d = n$. Allora il cammino verso $w$, poi $e$, poi $e'$ fino a $w'$, poi di ritorno a $x_0$, non torna indietro, il che è impossibile. L'ultimo lato di un cammino minimo verso $v$ è uno di questi lati, quindi $e_v$ esiste ed è unico. Ogni lato è $e_v$ per il suo estremo $v$ più lontano da $x_0$.

Parametrizza $e_v$ con $s \in I$, con $s = 0$ al suo estremo inferiore $u$ e $s = 1$ in $v$. Definisci $H(x_0, t) = x_0$ e, per un punto $s$ di $e_v$ con $d(v) = n + 1$, poni
$$ H(s, t) = \begin{cases} s & t \le 2^{-n-1}, \\ \bigl( 2 - 2^{n+1} t \bigr) s & 2^{-n-1} \le t \le 2^{-n}, \\ H(u, t) & t \ge 2^{-n} , \end{cases} $$
dove la riga centrale è un punto di $e_v$. Così definisci $H$ per induzione su $n$. Su $e_v \times I$ usa soltanto i lati $e_v, e_u, \dots$ fino a $x_0$, quindi è continua lì, per il lemma di incollaggio sui tre pezzi chiusi. I casi coincidono in $t = 2^{-n}$, poiché $u$ non si muove prima di quel momento. In un vertice $v$ la formula per $e_v$ in $s = 1$ e le formule per i lati sopra $v$ in $s = 0$ danno tutte $H(v, t)$, poiché $v$ non si muove prima di $2^{-n-1}$. Quindi $H$ rispetta l'incollaggio. Lo spazio $T \times I$ è un quoziente dell'unione disgiunta degli insiemi $I_e \times I$ e $T^0 \times I$ (@lem:htpy-quotient-product), quindi $H$ è continua su di esso (@thm:spq-quotient-universal). Ora $H_0$ è l'identità e $H_1$ è l'applicazione costante $x_0$. In $t = 1$ ogni punto di un lato $e_v$ con $d(v) = 1$ si trova in $x_0$ e, per induzione, ogni altro punto segue un vertice fino a $x_0$. Quindi $T$ è contraibile.
:::

::: solution exr:svk-genus-onto-free
L'applicazione manda il relatore $[a_1, b_1][a_2, b_2] \cdots [a_g, b_g]$ in $[a, 1][b, 1] \cdot 1 \cdots 1 = 1$, quindi è ben definita per il @thm:pres-dyck. La sua immagine contiene $a$ e $b$, quindi è suriettiva. L'immagine di un gruppo abeliano è abeliana, e $F_2$ non lo è, quindi il gruppo di $M_g$ non è abeliano. Per l'applicazione, sia $r$ l'applicazione che manda la circonferenza $a_1$ del bouquet di $2g$ circonferenze sulla circonferenza $a$ di $S^1 \vee S^1$ con l'identità, la circonferenza $a_2$ su $b$, e le altre circonferenze nel punto. Allora $r \circ \varphi_w$ è il laccio della parola $a a^{-1} b b^{-1}$, con pause costanti, che è nullomotopo. Quindi si estende al disco (@prop:htpy-nullhomotopic-extends), e $r$ e l'estensione coincidono sul bordo incollato, quindi definiscono un'applicazione $M_g \to S^1 \vee S^1$ per il @lem:svk-polygon e il @thm:spq-quotient-universal. Manda i lacci $a_1$ e $a_2$ in $a$ e $b$ e gli altri in lacci costanti, quindi induce l'omomorfismo sopra.
:::

::: solution exr:svk-torus-knot
Poiché $p$ e $q$ sono coprimi, esistono interi $r$ e $s$ tali che $p s - q r = 1$. L'applicazione lineare con matrice $\left(\begin{smallmatrix} p & r \\ q & s \end{smallmatrix}\right)$ induce un omeomorfismo del toro $T$ che manda la retta $v = 0$ in $k_{p, q}$. Quindi $T \setminus k_{p, q}$ è una corona circolare aperta, la cui circonferenza centrale $k'$ è l'immagine della retta $v = \pi$, cioè la curva con angoli $(p \theta + \pi r, q \theta + \pi s)$. Gli insiemi $U$, $V$ e $W$ sono definiti come nella dimostrazione della @prop:svk-trefoil, con $k_{p, q}$ al posto di $k$, e si retraggono su $C_1$, $C_2$ e $T \setminus k_{p, q}$ nello stesso modo. La retrazione di $U$ manda $k'$ in $\theta \mapsto (0, e^{i (q \theta + \pi s)})$, che percorre $q$ volte $C_1$, e la retrazione di $V$ manda $k'$ in un laccio che percorre $p$ volte $C_2$. Quindi il gruppo è $\langle x, y \mid x^q = y^p \rangle$, che è $\langle x, y \mid x^p = y^q \rangle$ dopo lo scambio dei nomi. Per $p = 1$ le applicazioni $x \mapsto q$, $y \mapsto 1$ da $\langle x, y \mid x = y^q \rangle$ a $\mathbb{Z}$ e $1 \mapsto y$ all'indietro sono isomorfismi inversi, per il @thm:pres-dyck. Per $p, q \ge 2$ il gruppo ha un omomorfismo suriettivo su $\mathbb{Z}/p \ast \mathbb{Z}/q$, con $x$ e $y$ che vanno nei generatori. Quel gruppo non è abeliano, poiché $x y$ e $y x$ sono parole ridotte diverse.
:::

::: solution exr:svk-seifert
Chiama il risultato $Y$, con i tori pieni $T_1$ e $T_2$ e il toro comune $\partial T_1$, e sia $\kappa$ la circonferenza centrale di $T_2$. Sia $U = Y \setminus \kappa$ e $V$ l'interno di $T_2$. Spingere radialmente i punti di $T_2 \setminus \kappa$ verso $\partial T_2$ è una retrazione per deformazione di $U$ su $T_1$, e $T_1$ si retrae per deformazione sulla propria circonferenza centrale. Quindi $\pi_1(U) \cong \mathbb{Z}$, generato dalla circonferenza $\ell = S^1 \times \{ 1 \}$, e la circonferenza $m = \{ 1 \} \times S^1$ di $\partial T_1$ è banale in $U$, poiché è il bordo di un disco. L'insieme $V$ si retrae su $\kappa$, quindi $\pi_1(V) \cong \mathbb{Z}$, generato da $\kappa$. L'insieme $U \cap V$ è $T_2 \setminus \kappa$ privato del bordo, che si retrae su un toro, con gruppo $\mathbb{Z}^2$ sulle circonferenze $m_2 = \{ 1 \} \times S^1$ e $\ell_2 = S^1 \times \{ 1 \}$ di $T_2$. In $V$, $m_2$ è $1$ e $\ell_2$ è $\kappa$. In $U$, $m_2$ è $h(m_2) = \ell^p m^q = \ell^p$, e $\ell_2$ è una qualche potenza $\ell^k$, poiché $\pi_1(U)$ è ciclico. Per il @thm:svk-van-kampen e la @prop:svk-amalgam-presentation, $\pi_1(Y) \cong \langle \ell, \kappa \mid \ell^p, \ell^k \kappa^{-1} \rangle \cong \langle \ell \mid \ell^p \rangle \cong \mathbb{Z}/p$. Prendi $S^3 = T_1 \cup T_2$ come nella @prop:svk-trefoil. La circonferenza di $T_2$ che è il bordo di un disco in $T_2$ mantiene l'angolo di $z$ e ruota l'angolo di $w$, quindi percorre una volta $C_1$. Questo è $p = 1$, e il gruppo è banale. Per $p = 0$, $q = \pm 1$, il gruppo è $\mathbb{Z}$.
:::

::: solution exr:svk-van-kampen
Fissa un cammino $\delta_U$ da $a$ a $b$ in $U$ e un cammino $\delta_V$ da $b$ a $a$ in $V$, in modo che $\gamma = \delta_U \cdot \delta_V$. Sia $f$ un laccio in $a$. Come nella dimostrazione del @thm:svk-van-kampen, spezza $f$ in pezzi $f_i$, ognuno in $U$ o in $V$, e unisci i pezzi contigui che stanno nello stesso insieme. Allora ogni punto di rottura $f(s_i)$ appartiene a $U \cap V$, quindi ad $A$ o a $B$. Collegalo ad $a$ con un cammino in $A$, oppure a $b$ con un cammino in $B$, e inserisci questo cammino e il suo inverso. Ora $f$ è un prodotto di cammini $k_i$, ognuno in un solo insieme e con gli estremi in $\{ a, b \}$. Per un cammino $k$ in $U$ da $x$ a $y$, sia $c_a$ il cammino costante in $a$ e sia $c_b = \delta_U$. Scrivi $k \simeq \bar{c}_x \cdot (c_x \cdot k \cdot \bar{c}_y) \cdot c_y$, dove il termine centrale è un laccio in $a$ in $U$. Per i cammini in $V$ usa $c_b = \bar{\delta}_V$. Dove un pezzo in $U$ incontra un pezzo in $V$ in $b$, i cammini residui danno $\delta_U \cdot \delta_V = \gamma$ oppure $\bar{\delta}_V \cdot \bar{\delta}_U = \bar{\gamma}$. Quindi $[f]$ è un prodotto di classi di $\pi_1(U, a)$, di $\pi_1(V, a)$ e di $[\gamma]^{\pm 1}$. Per il toro $S^1 \times S^1$, prendi $U = S^1 \times J_1$ e $V = S^1 \times J_2$ per due archi aperti $J_1$, $J_2$ che coprono $S^1$ e si incontrano in due archi. Le immagini di $\pi_1(U)$ e $\pi_1(V)$ sono tutte e due generate dalla circonferenza $S^1 \times \{ \ast \}$ per $a$, e $\gamma$ si può prendere come $\{ \ast \} \times S^1$. Quindi le due circonferenze generano $\pi_1(T^2)$, in accordo con $\mathbb{Z}^2$. Se $U$ e $V$ sono semplicemente connessi, $[\gamma]$ genera da solo, quindi il gruppo è ciclico. La circonferenza, coperta da due archi, è un esempio, e lì il gruppo è $\mathbb{Z}$.
:::
