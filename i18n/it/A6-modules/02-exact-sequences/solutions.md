---
title: Soluzioni
source: content/A6-modules/02-exact-sequences/solutions.md
source_hash: "f13af8b3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:exsq-diagrams
1. Sì. $f(1) = 2 \neq 0$, quindi $f$ è iniettiva, e $\operatorname{im} f = \{0, 2\} = \ker g$, poiché $2x = 0$ in $\mathbb{Z}/4$ esattamente per $x \in \{0, 2\}$.
2. Il nucleo è l'insieme degli $x$ tali che $9 \mid 6x$, cioè $3 \mid x$, quindi è $\{0, 3, 6\} \cong \mathbb{Z}/3$. L'immagine è $6\mathbb{Z}/9\mathbb{Z} = \{0, 3, 6\}$, quindi il conucleo è $\mathbb{Z}/3$.
3. Il quadrato commuta quando $b(2x) = 2 \cdot 3x$ per ogni $x$. Quindi $b(1) = 3$, e $b$ è la moltiplicazione per $3$.
:::

::: answer chk:exsq-five
1. Che $a$ e $c$ siano suriettive. La dimostrazione che $b$ è iniettiva usa che $a$ e $c$ sono iniettive.
2. Sì. $c$ è suriettiva, poiché $cg = g'b$ è suriettiva. Se $c(z) = 0$, scriviamo $z = g(y)$. Allora $g'(b(y)) = 0$, quindi $b(y) = f'(a(x)) = b(f(x))$ per un certo $x$, quindi $y = f(x)$ e $z = g(f(x)) = 0$.
3. $a = 1$ ha nucleo e conucleo $0$. $b = 2$ su $\mathbb{Z}$ ha nucleo $0$ e conucleo $\mathbb{Z}/2$. $c: 0 \to \mathbb{Z}/2$ ha nucleo $0$ e conucleo $\mathbb{Z}/2$.
:::

::: answer chk:exsq-snake
1. Perché $f'$ è iniettiva.
2. Il modulo centrale $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ è annullato da $2$, quindi $b = 0$. Nel passo 3, $b(y) = 0$, quindi $x = 0$ e $\delta(z) = 0$ per ogni $z$.
3. $d = \gcd(6, 4) = 2$, e la successione è $0 \to 0 \to 0 \to \mathbb{Z}/2 \xrightarrow{\delta} \mathbb{Z}/4 \xrightarrow{6} \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$.
:::

::: answer chk:exsq-split
1. Sì. Sia $s(x) = 4x$. È ben definita, poiché $3 \cdot 4 = 12 = 0$ in $\mathbb{Z}/6$, e $g(s(1)) = 4 \bmod 3 = 1$.
2. No. Uno spezzamento $s: \mathbb{Z}/2 \to \mathbb{Z}$ soddisfa $2s(1) = s(0) = 0$, quindi $s(1) = 0$, e allora $g(s(1)) = 0 \neq 1$.
3. $\mathbb{H} \cdot (0, 1)$. Ogni $(a, b)$ è $a(1, i) + (b - ai)(0, 1)$, e $a(1, i) = (0, c)$ implica $a = 0$.
:::

::: answer chk:exsq-extensions
1. Con $e = 1$, $5e = 5$, e $f(c) = 10c = 5$ in $\mathbb{Z}/25$ significa $2c \equiv 1 \pmod 5$. Quindi $c = 3$.
2. Esiste una sola successione di questo tipo, poiché $f(1) = 2$ e $g(x) = x \bmod 2$ sono determinati, e il suo invariante è $c = 1$. Quindi ci sono $2$ classi: questa e quella spezzata.
3. $s(1) = (1, 0)$ ha $g(s(1)) = 1$ e $2s(1) = 0$, quindi $s$ è uno spezzamento.
:::

::: answer chk:exsq-index
1. La moltiplicazione per $4$ su $\mathbb{Z}/6$ ha nucleo $\{0, 3\}$ e immagine $\{0, 2, 4\}$, quindi il suo indice è $1$. L'applicazione $\mathbb{Z}/3 \to \mathbb{Z}/6$ è iniettiva con immagine $\{0, 2, 4\}$, quindi il suo indice è $2 = 6/3$, come afferma la @prop:exsq-index-endomorphism.
2. Il nucleo contiene $(2, -1)$ e tutti i suoi multipli, quindi è infinito, e l'indice non è definito. Il conucleo è $\mathbb{Z}/2$.
3. $\ker f = 0$. Il conucleo è $\mathbb{Z}^2 / \langle (3, 1), (0, 2) \rangle$, di ordine $|\det| = 6$, e $(1, 0)$ ha ordine $6$ in esso. Quindi $\operatorname{coker} f \cong \mathbb{Z}/6$ e $i(f) = 6$.
:::

::: answer chk:exsq-homology
1. $H_1 = \ker 2 = 0$ e $H_0 = \mathbb{Z}/2$.
2. $r_1 = 0$ e $r_2 = 1$, con elementi di Smith $2$. Quindi $H_0 = \mathbb{Z}^2$, $H_1 = \mathbb{Z} \oplus \mathbb{Z}/2$, e $H_2 = \mathbb{Z}$, generato da $e_2$.
3. L'esattezza significa $\ker d_k = \operatorname{im} d_{k+1}$ in ogni posizione, quindi ogni $H_k$ è $0$.
:::

## Esercizi

::: solution exr:exsq-z3-exact
Nel primo $\mathbb{Z}$: $3n = 0$ implica $n = 0$. In $\mathbb{Z}/3$: $g$ è suriettiva. Nel mezzo, $\operatorname{im} f = 3\mathbb{Z} = \ker g$. Non si spezza: uno spezzamento $s: \mathbb{Z}/3 \to \mathbb{Z}$ soddisfa $3s(1) = s(0) = 0$, quindi $s(1) = 0$.
:::

::: solution exr:exsq-ker-coker
1. $\det A = 16 - 24 = -8 \neq 0$, quindi $A$ è iniettiva su $\mathbb{Q}$ e $\ker A = 0$.
2. Il massimo comune divisore degli elementi è $2$, e il prodotto dei due fattori invarianti è $|\det A| = 8$ (@prop:snf-minors). Quindi la forma normale di Smith è $\operatorname{diag}(2, 4)$, e il conucleo è $\mathbb{Z}/2 \oplus \mathbb{Z}/4$.
3. Il conucleo ha $8 = |\det A|$ elementi.
:::

::: solution exr:exsq-alternating
Sia $K_j$ l'immagine di $V_{j-1} \to V_j$, con $K_1 = K_{n+1} = 0$. Le successioni $0 \to K_j \to V_j \to K_{j+1} \to 0$ sono esatte, quindi $\dim V_j = \dim K_j + \dim K_{j+1}$. In $\sum_j (-1)^j \dim V_j$ ogni $\dim K_j$ con $2 \le j \le n$ compare due volte con segni opposti, quindi la somma è $0$.
:::

::: solution exr:exsq-commute
Il quadrato sinistro richiede $\beta \cdot 2x = 2 \cdot \alpha x$, quindi $\beta = \alpha$. Il quadrato destro richiede $c(x \bmod 2) = \beta x \bmod 2$, quindi $c$ è la moltiplicazione per $\beta$ modulo $2$: l'identità per $\beta$ dispari e $0$ per $\beta$ pari. Quindi il diagramma commuta esattamente quando $\alpha = \beta$ e $c = \beta \bmod 2$.
:::

::: solution exr:exsq-homology-small
$\det d_1 = -2 \neq 0$, quindi $H_1 = \ker d_1 = 0$. Il massimo comune divisore degli elementi è $1$, quindi la forma di Smith è $\operatorname{diag}(1, 2)$ e $H_0 = \mathbb{Z}^2 / \operatorname{im} d_1 \cong \mathbb{Z}/2$.
:::

::: solution exr:exsq-not-split
$f$ e $g$ sono $k[x]$-lineari: $f(x \cdot a) = 0 = a x^2 = x f(a)$, e $g(xp) = 0 = x \cdot g(p)$. $f$ è iniettiva, $g$ è suriettiva, e $\operatorname{im} f = kx = \ker g$. Uno spezzamento $s$ avrebbe $x s(1) = s(x \cdot 1) = s(0) = 0$. Gli elementi di $k[x]/(x^2)$ annullati da $x$ sono quelli di $kx$, quindi $s(1) \in kx$ e $g(s(1)) = 0 \neq 1$. Come $k$-moduli si spezza, per la @prop:exsq-division-ring-splits, con $s(1) = 1$.
:::

::: solution exr:exsq-extension-pq
Sia $0 \to \mathbb{Z}/p \xrightarrow{f} E \xrightarrow{g} \mathbb{Z}/q \to 0$ esatta, e sia $g(e) = 1$. Allora $g(qe) = 0$, quindi $qe = f(c)$. Poiché $q$ è un elemento invertibile modulo $p$, esiste $a$ tale che $qa = -c$ in $\mathbb{Z}/p$. Allora $e' = e + f(a)$ soddisfa $g(e') = 1$ e $qe' = f(c + qa) = 0$. Quindi $s(j) = je'$ è un omomorfismo ben definito $\mathbb{Z}/q \to E$ con $gs = \mathrm{id}$. C'è una sola classe, quella spezzata, mentre per $q = p$ ci sono $p$ classi.
:::

::: solution exr:exsq-snake-three
Qui $m = 6$, $n = 3$ e $d = 3$. La moltiplicazione per $3$ su $\mathbb{Z}$ ha nucleo $0$ e conucleo $\mathbb{Z}/3$. Su $\mathbb{Z}/6$ il suo nucleo è $\{0, 2, 4\}$ e la sua immagine è $\{0, 3\}$, quindi il suo conucleo è $\mathbb{Z}/3$. La successione è $0 \to 0 \to 0 \to \{0, 2, 4\} \xrightarrow{\delta} \mathbb{Z}/3 \xrightarrow{6} \mathbb{Z}/3 \to \mathbb{Z}/3 \to 0$, dove l'applicazione $6$ è $0$, quindi $\delta$ è un isomorfismo. Per $\delta(2)$: solleva $2$ a $y = 2 \in \mathbb{Z}$; allora $b(y) = 6 = f'(1)$, quindi $x = 1$ e $\delta(2) = 1 + 3\mathbb{Z}$.
:::

::: solution exr:exsq-index-matrix
$\det A = 6 \neq 0$, quindi $\ker A = 0$. Gli elementi hanno massimo comune divisore $1$, quindi la forma di Smith è $\operatorname{diag}(1, 6)$ e il conucleo è $\mathbb{Z}/6$. L'indice è $6$.
:::

::: solution exr:exsq-four-lemma
1. I quattro passaggi della dimostrazione del punto 1 usano l'esattezza della riga superiore in $A_2$ e $A_3$ e della riga inferiore in $B_2$. Usano anche che $\delta$ e $\beta$ sono iniettive e che $\alpha$ è suriettiva. Non usano mai $A_5$, $B_5$ o $\varepsilon$.
2. Se le righe $A_2 \to A_3 \to A_4 \to A_5$ e $B_2 \to B_3 \to B_4 \to B_5$ sono esatte, $\beta$ e $\delta$ sono suriettive e $\varepsilon$ è iniettiva, allora $\gamma$ è suriettiva.
3. Le righe sono esatte: la riga superiore ha $A_1 = A_4 = 0$, e nella riga inferiore $\ker 0 = \mathbb{Z} = \operatorname{im} 1$ e $\ker 1 = 0 = \operatorname{im} 0$. Il quadrato da $A_2$ a $B_3$ dà $\gamma \circ 1 = 0 \circ \beta = 0$, quindi $\gamma = 0$, che non è iniettiva. Qui $\beta$ e $\delta: 0 \to \mathbb{Z}$ sono iniettive, ma $\alpha: 0 \to \mathbb{Z}$ non è suriettiva.
:::

::: solution exr:exsq-compute-homology
Entrambi i prodotti sono $0$; per il piano, $(-1, 1, 0)$ e $(1, -1, 0)$ sono ortogonali a entrambe le colonne $(1, 1, -1)$ e $(1, 1, 1)$.

Toro: $r_1 = 0$, e $d_2$ ha rango $1$ con forma di Smith $\operatorname{diag}(1, 0)$. Quindi $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}^{3 - 0 - 1} = \mathbb{Z}^2$ e $H_2 = \mathbb{Z}^{2 - 1} = \mathbb{Z}$.

Piano: $d_1$ ha rango $1$ ed elementi di Smith $1$. I minori $2 \times 2$ di $d_2$ sono $0$, $2$ e $2$, quindi la sua forma di Smith è $\operatorname{diag}(1, 2)$ e $r_2 = 2$. Quindi $H_0 = \mathbb{Z}^{2 - 1} = \mathbb{Z}$, $H_1 = \mathbb{Z}^{3 - 1 - 2} \oplus \mathbb{Z}/2 = \mathbb{Z}/2$, e $H_2 = \mathbb{Z}^{2 - 2} = 0$. Questi sono i valori che `TestHomology` verifica.
:::

::: solution exr:exsq-lean-exact
Svolgi `Function.Exact` con `intro y`. L'obiettivo diventa `(y : ZMod 3) = 0 ↔ y ∈ Set.range (fun n => 3 * n)`. Riscriviamo entrambi i membri, in modo che dica $3 \mid y$ esattamente quando $y = 3c$ per un certo $c$, e dimostra ciascuna direzione dal testimone $c$.

```lean
example : Function.Exact (fun n : ℤ => 3 * n) (fun n : ℤ => (n : ZMod 3)) := by
  intro y
  rw [ZMod.intCast_zmod_eq_zero_iff_dvd, Set.mem_range]
  constructor
  · rintro ⟨c, rfl⟩
    exact ⟨c, by norm_num⟩
  · rintro ⟨c, rfl⟩
    exact ⟨c, by norm_num⟩
```
:::

::: solution exr:exsq-five-onto
Sia $u \in B_3$. Poiché $\delta$ è suriettiva, $g_3(u) = \delta(v)$ per un certo $v \in A_4$. Allora $\varepsilon(f_4(v)) = g_4(\delta(v)) = g_4(g_3(u)) = 0$, e $\varepsilon$ è iniettiva, quindi $f_4(v) = 0$ e $v = f_3(w)$ per un certo $w \in A_3$. Ora $g_3(u - \gamma(w)) = \delta(v) - \delta(f_3(w)) = 0$, quindi $u - \gamma(w) = g_2(t)$ per un certo $t \in B_2$, e $t = \beta(s)$ poiché $\beta$ è suriettiva. Allora $\gamma(f_2(s)) = g_2(\beta(s)) = u - \gamma(w)$, quindi $u = \gamma(w + f_2(s))$.
:::

::: solution exr:exsq-snake-ends
In $\ker b$: la composizione $\ker a \to \ker b \to \ker c$ è $gf = 0$. Se $y \in \ker b$ e $g(y) = 0$, allora $y = f(x)$, e $f'(a(x)) = b(f(x)) = 0$, quindi $a(x) = 0$ poiché $f'$ è iniettiva. In $\operatorname{coker} b$: $\bar g' \bar f' = 0$ poiché $g'f' = 0$. Se $\bar g'$ manda la classe di $y'$ in $0$, allora $g'(y') = c(z)$ per un certo $z = g(y)$, poiché $g$ è suriettiva. Quindi $g'(y' - b(y)) = 0$, $y' - b(y) = f'(x')$, e la classe di $y'$ è $\bar f'$ della classe di $x'$. L'applicazione $\ker a \to \ker b$ è una restrizione di $f$, quindi è iniettiva quando $f$ lo è. Se $g'$ è suriettiva, ogni classe in $\operatorname{coker} c$ è la classe di qualche $g'(y')$, quindi $\bar g'$ è suriettiva.
:::

::: solution exr:exsq-extensions-z4
Sia $g(e) = 1$. Allora $4e \in \ker g$, quindi $4e = f(c)$ con $c \in \mathbb{Z}/2$, e $c$ non cambia quando $e$ diventa $e + f(a)$, poiché $4f(a) = f(4a) = 0$. La dimostrazione della @prop:exsq-zp-extensions, con $4$ al posto di $p$ nel secondo e terzo passaggio, mostra che due estensioni sono equivalenti esattamente quando hanno lo stesso $c$. Per $c = 0$ l'applicazione $s(j) = je$ spezza la successione, e $E \cong \mathbb{Z}/2 \oplus \mathbb{Z}/4$. Per $c = 1$ l'elemento $4e = f(1)$ ha ordine $2$, quindi $e$ ha ordine $8 = |E|$, e $E \cong \mathbb{Z}/8$ con $f(1) = 4$ e $g(x) = x \bmod 4$. Quindi ci sono $2$ classi.
:::

::: solution exr:exsq-index-det
1. Per il @thm:snf-smith esistono $P$, $Q$ con inverse intere tali che $PAQ = D = \operatorname{diag}(d_1, \dots, d_n)$. Allora $\det P, \det Q = \pm 1$, quindi $\prod d_i = \pm \det A \neq 0$. $D$ è iniettiva, quindi anche $A = P^{-1} D Q^{-1}$ lo è. Le applicazioni $P$ e $Q$ sono isomorfismi di $\mathbb{Z}^n$, quindi $\mathbb{Z}^n / A\mathbb{Z}^n \cong \mathbb{Z}^n / D\mathbb{Z}^n = \bigoplus \mathbb{Z}/d_i$, di ordine $|\prod d_i| = |\det A|$.
2. $i(A) = |\det A| / 1$.
3. $AB$ ha $\det \neq 0$ anch'esso, quindi $|\det AB| = i(AB) = i(A) \, i(B) = |\det A| \, |\det B|$.
:::

::: solution exr:exsq-three-by-three
1. Sia $v_j: B_j \to C_j$ l'applicazione tra colonne. Sono suriettive con nuclei le immagini di $A_j$. Il lemma del serpente per l'applicazione dalla riga $B$ alla riga $C$ dà la successione esatta $0 \to \ker v_1 \to \ker v_2 \to \ker v_3 \to \operatorname{coker} v_1 = 0$. Le applicazioni $\ker v_j \to \ker v_{j+1}$ sono restrizioni di $B_j \to B_{j+1}$, e i quadrati tra le righe $A$ e $B$ commutano, quindi sotto $A_j \cong \ker v_j$ sono le applicazioni della riga $A$. Quindi la riga $A$ è esatta breve.
2. $C_2 \to C_3$ è suriettiva, poiché $B_2 \to B_3 \to C_3$ è suriettiva e coincide con $B_2 \to C_2 \to C_3$. La composizione $C_1 \to C_3$ è $0$, poiché ogni elemento di $C_1$ proviene da $B_1$ e $B_1 \to B_3$ è $0$. Iniettiva: sia $z = v_1(b)$ che va in $0$ in $C_2$. L'immagine $b_2$ di $b$ in $B_2$ soddisfa $v_2(b_2) = 0$, quindi proviene da $a_2 \in A_2$. L'immagine di $a_2$ in $A_3$ va in $0$ in $B_3$, e $A_3 \to B_3$ è iniettiva, quindi $a_2$ proviene da $a_1 \in A_1$. Allora $a_1$ e $b$ hanno la stessa immagine in $B_2$, e $B_1 \to B_2$ è iniettiva, quindi $b$ proviene da $a_1$ e $z = 0$. Esattezza in $C_2$: sia $z_2 = v_2(b_2)$ che va in $0$ in $C_3$. L'immagine di $b_2$ in $B_3$ proviene da $a_3 \in A_3$, e $a_3$ proviene da $a_2 \in A_2$. Allora $b_2$ meno l'immagine di $a_2$ va in $0$ in $B_3$, quindi proviene da $b_1 \in B_1$, e $z_2$ è l'immagine di $v_1(b_1)$.
:::

::: solution exr:exsq-mod-two
1. Ogni $C_k$ è libero, quindi $2: C_k \to C_k$ è iniettiva, e il suo conucleo è $C_k / 2C_k$. È un'applicazione di catene poiché $d(2x) = 2d(x)$, e $d$ induce le applicazioni bordo di $C/2C$.
2. Nella successione esatta lunga $H_k(C) \xrightarrow{2} H_k(C) \to H_k(C/2C) \xrightarrow{\delta} H_{k-1}(C) \xrightarrow{2} H_{k-1}(C)$ le applicazioni $2$ sono indotte dalla moltiplicazione per $2$. L'applicazione $H_k(C) \to H_k(C/2C)$ ha nucleo $2H_k(C)$, e $\delta$ ha immagine $H_{k-1}(C)[2]$, il nucleo di $2$. Questo dà le successioni esatte brevi.
3. Con $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}/2$ e $H_2 = 0$: in grado $0$, $\mathbb{Z}/2$ e $0$; in grado $1$, $\mathbb{Z}/2$ e $\mathbb{Z}[2] = 0$; in grado $2$, $0$ e $(\mathbb{Z}/2)[2] = \mathbb{Z}/2$. Quindi ogni $H_k(C/2C)$ ha dimensione $1$. Modulo $2$, $d_1 = \begin{pmatrix} 1 & 1 & 0 \\ 1 & 1 & 0 \end{pmatrix}$ e $d_2 = \begin{pmatrix} 1 & 1 \\ 1 & 1 \\ 1 & 1 \end{pmatrix}$ hanno entrambi rango $1$, quindi le dimensioni sono $2 - 1 = 1$, $3 - 1 - 1 = 1$ e $2 - 1 = 1$.
:::
