---
title: Soluzioni
source: content/G17-geometric-group-theory/01-cayley-graphs/solutions.md
source_hash: "eed30b35"
translator: agent
reviewed_by: ""
---

## Controlla se hai capito

::: answer chk:wmet-opening
1. $10 = 3 + 3 + 2 + 2$ in $4$ passi, e $\lceil \frac{10}{3} \rceil = 4$.
2. $4 \cdot 3^3 = 108$.
3. $5$ passi, per esempio $5 + 5 + 1 + 1 + 1$ oppure $5 + 5 + 5 - 1 - 1$.
:::

::: answer chk:wmet-length
1. $7$. Le lettere $0$ e $-1$ non cambiano niente.
2. Due elementi qualsiasi distinti hanno distanza $1$.
3. $(1\ 3) = (1\ 2)(2\ 3)(1\ 2)$ ha lunghezza $3$. È dispari, quindi la sua lunghezza è dispari, e non è un generatore.
:::

::: answer chk:wmet-graph
1. Se $s \ne 1$ ha ordine $2$, oppure se $s^{-1}$ è un altro elemento di $S$.
2. $3.5$.
3. $\binom{4}{2} = 6$.
4. $S = \{ 2, 3 \}$. Il generatore $2$ dà i due triangoli $\{0, 2, 4\}$ e $\{1, 3, 5\}$, e $3$ dà i tre lati tra essi.
:::

::: answer chk:wmet-loops
1. Due, i quadrati sui suoi due lati.
2. $5$ vertici, $5$ lati e $5$ dischi.
3. Termina in $gr_i$, e il resto di $r$ riporta a $g$.
4. Qui $\beta(u) = a^2$, $\beta(v) = a^3$ e $\alpha(a) = u^{-1}v$. Quindi $\mathbb{Z} = \langle u, v \mid u^{-1}(u^{-1}v)^2, \ v^{-1}(u^{-1}v)^3 \rangle$.
:::

::: answer chk:wmet-dehn
1. $2$. Per l'@eq:wmet-commutator-powers due relatori bastano. Nella dimostrazione della @prop:wmet-area-square la parola va in $Z^2$, quindi uno non basta.
2. $k$, per $k \ge 0$. Nel gruppo libero $\langle a \rangle$ un prodotto di $N$ coniugati di $a^{\pm 3}$ è $a^{3j}$ con $|j| \le N$.
3. Sì, per il @thm:wmet-word-problem con $f(n) = 5n + 3$.
:::

::: answer chk:wmet-index
1. Uno con $3 \cdot 1 + 1 = 4$ generatori e $3$ relatori.
2. No. Un sottogruppo di indice finito in $\mathbb{Z}^2$ è isomorfo a $\mathbb{Z}^2$, e in $\mathbb{Z}$ a $\mathbb{Z}$.
3. Tre, i nuclei dei tre omomorfismi su $\mathbb{Z}/2$.
:::

::: answer chk:wmet-gallery
1. È $z^2$: le due lettere $x$ portano a $p = 2$ quando si legge $y$.
2. $l = 0$, $r = 4$ e $p = 0$, quindi la lunghezza è $2 + 4 + 4 = 10$.
3. $u \mapsto \frac12(2u + 1) = u + \frac12$.
4. No. Mandare $t$ in $1$ e $a$ in $0$ dà un omomorfismo in $\mathbb{Z}$, quindi $|t^k| = |k|$.
:::

::: answer chk:wmet-residual
1. Per esempio $(\mathbb{Z}/4)^2$, poiché $6$ non è divisibile per $4$.
2. Permutazioni di $\{0, 1, 2\}$ con $\sigma_a(1) = 0$ e $\sigma_b(2) = 1$, per esempio le trasposizioni $(0\ 1)$ e $(1\ 2)$.
3. No. L'applicazione $(v_0, v_1, v_2, \dots) \mapsto (v_1, v_2, \dots)$ è suriettiva, ma non iniettiva.
:::

::: answer chk:wmet-computing
1. $4 \cdot b(2) = 4 \cdot 17 = 68$.
2. Parole diverse possono denominare uno stesso elemento. La ricerca le conterrebbe tutte.
3. $l = -2$ e $r = 5$, quindi la lunghezza è $3 + 7 + \min(9, 5) = 15$.
:::

## Esercizi

::: solution exr:wmet-two-five
La palla ha $13$ elementi: $0$, $\pm 2$, $\pm 5$ di lunghezza al più $1$, e $\pm 4$, $\pm 3$, $\pm 7$, $\pm 10$ di lunghezza $2$. Il numero $1$ non ne fa parte. Ha lunghezza $3$, poiché $1 = 5 - 2 - 2$.
:::

::: solution exr:wmet-plane-sphere
Per $(1, 0)$ e $(0, 1)$ la lunghezza di $(p, q)$ è $|p| + |q|$. I punti con $|p| + |q| = n$ stanno sui quattro lati di un quadrato, $n$ su ogni lato se assegni ogni vertice a un solo lato. Quindi ci sono $4n$.

Con $(1, 1)$, un passo cambia $p$, $q$ e $p - q$ ognuno di al più $1$. Quindi la lunghezza di $(p, q)$ è almeno $m = \max(|p|, |q|, |p - q|)$. È proprio $m$: se $p$ e $q$ hanno lo stesso segno, usa il passo diagonale il più spesso possibile, altrimenti solo gli altri passi. I punti con $m = n$ e $p, q \ge 0$ sono $2n + 1$, lo stesso numero ha $p, q \le 0$, e $2(n - 1)$ punti hanno $p$ e $q$ di segno opposto. In totale ce ne sono $6n$. La palla di raggio $2$ è un quadrato con $13$ punti nel primo caso, e un esagono con $1 + 6 + 12 = 19$ punti nel secondo.
:::

::: solution exr:wmet-six
Per $(1, 0)$ e $(0, 1)$ il grafo è un prisma triangolare: due triangoli per i due valori della prima coordinata, e tre lati tra loro. L'elemento $(1, 1)$ ha ordine $6$, quindi genera il gruppo, e il grafo è un esagono.
:::

::: solution exr:wmet-loop-eight
Prendi $x^2y^2x^{-2}y^{-2}$. Per la @prop:wmet-area-square con $n = 2$ la sua area è $4$.
:::

::: solution exr:wmet-triangle-tree
I lati per $u$ uniscono $g$, $gu$ e $gu^2$, quindi formano un triangolo per ogni classe laterale $g\langle u \rangle$, e classi laterali diverse sono disgiunte. In ogni vertice $g$ c'è un lato in più, da $g$ a $gc$. Porta a un'altra classe laterale, poiché $c \notin \langle u \rangle$.

Sia $T$ il grafo che si ha contraendo i triangoli. È connesso, poiché lo è il grafo di Cayley. Supponi che $T$ abbia un cammino chiuso di $k \ge 1$ lati in cui nessun lato sia seguito da se stesso, tranne forse nel punto iniziale. Solleva il cammino al grafo di Cayley. Tra due lati con etichetta $c$ il sollevamento si muove lungo un lato di un triangolo, altrimenti userebbe di nuovo lo stesso lato. Quindi legge
$$ c \, u^{e_1} c \, u^{e_2} \cdots c \, u^{e_{k-1}} c , \quad e_i = \pm 1 , $$
e termina nel triangolo dove è cominciato. Quindi questa parola sta in $\langle u \rangle$. Ma è una forma normale del prodotto libero con prima lettera $c$ (@prop:svk-reduced-words), quindi non sta in $\langle u \rangle$. Questa è una contraddizione, e $T$ è un albero.
:::

::: solution exr:wmet-more-isometries
L'applicazione $n \mapsto -n$ conserva $|m - n|$ e fissa $0$. Una moltiplicazione a sinistra $n \mapsto k + n$ che fissa $0$ ha $k = 0$ ed è l'identità.

Sia $\varphi$ un'isometria e $c = \varphi(0)$. Allora $\varphi(1) = c + \varepsilon$ con $\varepsilon = \pm 1$. L'applicazione $\psi(n) = \varepsilon(\varphi(n) - c)$ è un'isometria che fissa $0$ e $1$. Quindi $|\psi(n)| = |n|$ e $|\psi(n) - 1| = |n - 1|$. Per $\psi(n) = -n$ la seconda equazione dà $n = 0$. Quindi $\psi(n) = n$, e $\varphi(n) = c + \varepsilon n$. Le isometrie sono le applicazioni $n \mapsto \pm n + c$.
:::

::: solution exr:wmet-heisenberg-plane
Una lettera $x^{\pm 1}$ o $y^{\pm 1}$ cambia la coordinata $p$ di al più $1$, quindi $|x^k| \ge |k|$, e $|x^k| = |k|$. Quindi $\Delta(n) = n$ per $\langle x \rangle$.

Gli elementi $x$ e $z$ commutano, e $x^iz^j = (i, 0, j)$. Quindi $\langle x, z \rangle \cong \mathbb{Z}^2$, e $z^k$ ha lunghezza $k$ rispetto ai generatori $x, z$. In $H(\mathbb{Z})$ si ha $|z^{n^2}| \le 4n$ per la @prop:wmet-heisenberg-centre. Quindi $\Delta(4n) \ge n^2$, e nessuna stima $\Delta(n) \le Cn$ vale.
:::

::: solution exr:wmet-rationals
Sia $\varphi$ un omomorfismo da $\mathbb{Q}$ a un gruppo finito con $m$ elementi. Per $g \in \mathbb{Q}$ si ha $g = m \cdot \frac{g}{m}$, quindi $\varphi(g) = \varphi(\frac{g}{m})^m = 1$. Quindi tutti gli omomorfismi in gruppi finiti sono banali, e $\mathbb{Q}$ non è residualmente finito.

Sia $\varphi \colon \mathbb{Q} \to \mathbb{Q}$ un omomorfismo e $c = \varphi(1)$. Da $n \varphi(\frac{m}{n}) = \varphi(m) = mc$ si ricava $\varphi(q) = cq$. Se $\varphi$ è suriettiva, allora $c \ne 0$, e $\varphi$ è iniettiva. Quindi $\mathbb{Q}$ è hopfiano. Il @thm:wmet-malcev vale solo in un senso: non afferma che un gruppo hopfiano sia residualmente finito.
:::

::: solution exr:wmet-finite-dehn
Sia $\langle S \mid R \rangle$ la presentazione. Per ogni $g \in G$ scegli una parola $v_g$ che rappresenta $g$, con $v_1$ vuota. Sia $w = x_1 \cdots x_n$ una parola con $w = 1$ in $G$, e sia $g_i$ l'elemento rappresentato da $x_1 \cdots x_i$. Allora $g_0 = g_n = 1$ e
$$ w = \prod_{i=1}^{n} v_{g_{i-1}} x_i v_{g_i}^{-1} \quad \text{in } F(S) . $$
Ogni fattore rappresenta $1$, ed è una delle al più $2|S| \cdot |G|$ parole $v_g x v_{gx}^{-1}$ con $g \in G$ e una lettera $x$. Sia $C$ il massimo delle loro aree. Allora $\operatorname{Area}(w) \le Cn$, quindi $\delta(n) \le Cn$.
:::

::: solution exr:wmet-extension
Siano $N = \langle X \mid P \rangle$ e $G/N = \langle Y \mid Q \rangle$ presentazioni finite. Per ogni $y \in Y$ scegli un elemento di $G$ nella sua classe laterale, e scrivi $y$ anche per quello. Per $q \in Q$ la parola $q$ rappresenta un elemento di $N$ in $G$. Scegli per esso una parola $v_q$ in $X$. Per $x \in X$, $y \in Y$ e $\varepsilon = \pm 1$ scegli una parola $w_{x,y,\varepsilon}$ in $X$ che rappresenti $y^{\varepsilon} x y^{-\varepsilon} \in N$. Sia $\Gamma$ il gruppo con generatori $X \cup Y$ e con i relatori, in numero finito,
$$ P , \quad q v_q^{-1} , \quad y^{\varepsilon} x y^{-\varepsilon} w_{x,y,\varepsilon}^{-1} . $$
Tutti i relatori rappresentano $1$ in $G$, quindi esiste un omomorfismo $\pi \colon \Gamma \to G$. È suriettivo, poiché $X$ genera $N$ e $Y$ genera $G$ modulo $N$.

Sia $\pi(\gamma) = 1$ e sia $M$ il sottogruppo di $\Gamma$ generato da $X$. Per gli ultimi relatori $M$ è normale. Il gruppo $\Gamma/M$ è generato da $Y$ e in esso valgono i relatori $Q$. Quindi per il @thm:pres-dyck esiste un omomorfismo suriettivo $G/N \to \Gamma/M$ che fissa le lettere $y$. La sua composizione con $\Gamma/M \to G/N$ è l'identità, quindi $\Gamma/M \to G/N$ è un isomorfismo. Quindi $\gamma \in M$. Allo stesso modo i relatori $P$ valgono in $M$, quindi esiste un omomorfismo suriettivo $N \to M$ che fissa le lettere $x$, e $\pi \colon M \to N$ è un isomorfismo. Quindi $\gamma = 1$ e $\pi$ è un isomorfismo.

Per l'ultima affermazione, sia $H \le G$ di indice finito e con presentazione finita. Per il @lem:wmet-finitely-many contiene un sottogruppo normale $N$ di $G$ di indice finito. Per il @thm:wmet-finite-index $N$ è finitamente presentato. Il gruppo finito $G/N$ è anch'esso finitamente presentato, quindi si applica la prima parte.
:::

::: solution exr:wmet-simple-group
Sia $G = \langle S \mid R \rangle$ semplice con $S$ e $R$ finiti, quindi $G \ne 1$. Sia $w$ una parola. Il gruppo $\langle S \mid R \cup \{w\} \rangle$ è $G$ se $w = 1$ in $G$. Se $w \ne 1$, è banale, poiché la chiusura normale di $w$ in $G$ è $G$. Quindi esegui due ricerche a turno. La prima elenca i prodotti di coniugate degli elementi di $R$ e dei loro inversi, e si ferma quando appare la forma ridotta di $w$. La seconda elenca i prodotti di coniugate degli elementi di $R \cup \{w\}$ e dei loro inversi, e si ferma quando è apparsa ogni lettera $s \in S$. Se $w = 1$ in $G$, si ferma solo la prima. Se $w \ne 1$, si ferma solo la seconda.
:::

::: solution exr:wmet-automorphisms
Sia $\alpha \ne \mathrm{id}$ un automorfismo. Scegli $g$ con $\alpha(g) \ne g$, e sia $h = g^{-1}\alpha(g) \ne 1$. Poiché $G$ è residualmente finito, qualche sottogruppo di indice $m$ non contiene $h$. Sia $K$ l'intersezione di tutti i sottogruppi di indice $m$ in $G$. Per il @lem:wmet-finitely-many ce ne sono solo in numero finito, quindi $K$ ha indice finito. Ogni automorfismo di $G$ permuta i sottogruppi di indice $m$, quindi manda $K$ su $K$. In particolare $K$ è normale, per gli automorfismi $x \mapsto kxk^{-1}$.

Quindi ogni automorfismo di $G$ induce un automorfismo del gruppo finito $G/K$, e questo è un omomorfismo $\operatorname{Aut}(G) \to \operatorname{Aut}(G/K)$ in un gruppo finito. L'immagine di $\alpha$ manda $gK$ in $\alpha(g)K$. Questo non è $gK$, poiché $g^{-1}\alpha(g) = h \notin K$. Quindi $\alpha$ non va nell'identità.
:::

::: solution exr:wmet-heisenberg-spheres
Il programma in `examples/G17/cayley/` usa l'@alg:wmet-ball con la forma normale $(p, q, r)$.

| Lunghezza | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $x, y$ | 1 | 4 | 12 | 36 | 82 | 164 | 294 | 476 | 724 | 1052 |
| $x, y, z$ | 1 | 6 | 22 | 54 | 106 | 190 | 318 | 502 | 754 | 1086 |

Il secondo elenco ha numeri più grandi a partire dalla lunghezza $1$, poiché $z$ è un nuovo elemento breve, ma il rapporto è massimo in lunghezza $2$, dove vale $\frac{22}{12} \approx 1.83$, e poi scende a $\frac{1086}{1052} \approx 1.03$. Poiché $|z| = 4$ per $x$ e $y$, la @prop:wmet-change-generators dà $C = 4$. Per le palle $b$ del primo elenco e $b'$ del secondo questo significa $b(n) \le b'(n) \le b(4n)$. Per esempio le palle di raggio $2$ hanno rispettivamente $17$ e $29$ elementi, e $b(8) = 1793$.
:::

::: solution exr:wmet-lean-heisenberg
I primi tre teoremi danno le potenze delle matrici, per induzione. Nell'ultimo passo di ogni `simp` si moltiplicano due matrici e si confrontano i nove elementi. Il quarto teorema moltiplica le potenze.

```lean
import Mathlib

abbrev M3 := Matrix (Fin 3) (Fin 3) ℤ
def X : M3 := !![1, 1, 0; 0, 1, 0; 0, 0, 1]
def Y : M3 := !![1, 0, 0; 0, 1, 1; 0, 0, 1]
def Z : M3 := !![1, 0, 1; 0, 1, 0; 0, 0, 1]

theorem X_pow (n : ℕ) : X ^ n = !![1, (n : ℤ), 0; 0, 1, 0; 0, 0, 1] := by
  induction n with
  | zero => ext i j; fin_cases i <;> fin_cases j <;> simp
  | succ n ih =>
    rw [pow_succ, ih, X]
    ext i j; fin_cases i <;> fin_cases j <;>
      simp [Matrix.mul_apply, Fin.sum_univ_three, add_comm]

theorem Y_pow (n : ℕ) : Y ^ n = !![1, 0, 0; 0, 1, (n : ℤ); 0, 0, 1] := by
  induction n with
  | zero => ext i j; fin_cases i <;> fin_cases j <;> simp
  | succ n ih =>
    rw [pow_succ, ih, Y]
    ext i j; fin_cases i <;> fin_cases j <;>
      simp [Matrix.mul_apply, Fin.sum_univ_three, add_comm]

theorem Z_pow (n : ℕ) : Z ^ n = !![1, 0, (n : ℤ); 0, 1, 0; 0, 0, 1] := by
  induction n with
  | zero => ext i j; fin_cases i <;> fin_cases j <;> simp
  | succ n ih =>
    rw [pow_succ, ih, Z]
    ext i j; fin_cases i <;> fin_cases j <;>
      simp [Matrix.mul_apply, Fin.sum_univ_three, add_comm]

theorem X_pow_mul_Y_pow (n m : ℕ) :
    X ^ n * Y ^ m = Z ^ (n * m) * Y ^ m * X ^ n := by
  rw [X_pow, Y_pow, Z_pow]
  ext i j; fin_cases i <;> fin_cases j <;>
    simp [Matrix.mul_apply, Fin.sum_univ_three]

theorem commutator_pow {G : Type*} [Group G] (x y z : G) (n m : ℕ)
    (h : x ^ n * y ^ m = z ^ (n * m) * y ^ m * x ^ n) :
    x ^ n * y ^ m * (x ^ n)⁻¹ * (y ^ m)⁻¹ = z ^ (n * m) := by
  rw [h]; group
```

Le matrici hanno determinante $1$, quindi appartengono al gruppo $\mathrm{GL}(3, \mathbb{Z})$. Lì si applica l'ultimo teorema, che insieme al quarto dà $X^nY^mX^{-n}Y^{-m} = Z^{nm}$.
:::
