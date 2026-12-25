---
title: Oltre il piano
source: content/G2-classical-geometry/12-erlangen/06-erl-beyond.md
source_hash: "a7c3ff4c"
translator: agent
reviewed_by: ""
---

Nella dimostrazione del @thm:erl-three-reflections abbiamo usato due fatti sulla forma: ogni vettore $w \ne e_3$ con $B(w, w) = B(e_3, e_3)$ dà $w - e_3$ anisotropo, e $B$ è definita su $e_3^{\perp}$. Per una forma qualsiasi nessuno dei due è vero. La forma $x_1 y_1 + x_2 y_2 - x_3 y_3 - x_4 y_4$ ha piani isotropi, e un vettore $w$ può avere $w - e_4$ isotropo. Il **teorema di Cartan e Dieudonné** vale comunque per tutte le forme non degeneri.

::: theorem thm:erl-cartan-dieudonne (Cartan e Dieudonné) {lean="none: Mathlib has no theorem of Cartan and Dieudonné"}
Sia $B$ una forma bilineare simmetrica non degenere su uno spazio vettoriale reale $V$ di dimensione $n$. Ogni elemento di $\mathrm{O}(B)$ è un prodotto di al massimo $n$ riflessioni di $B$.
:::

::: proof
Usiamo l'induzione su $n$. Per $n = 1$, $\mathrm{O}(B) = \{1, -1\}$, l'identità è il prodotto vuoto e $-1 = r_v$ per ogni $v \ne 0$. Sia $n \ge 2$ e sia $f$ un elemento di $\mathrm{O}(B)$. Ci sono tre casi.

(a) $f$ fissa un vettore anisotropo $x$. Allora $V = \mathbb{R} x \oplus x^{\perp}$ e $B$ è non degenere su $x^{\perp}$. L'applicazione $f$ manda in sé $x^{\perp}$, poiché $B(f y, x) = B(f y, f x) = B(y, x)$. Per induzione la sua restrizione a $x^{\perp}$ è un prodotto di al massimo $n - 1$ riflessioni $r_u$ con $u$ in $x^{\perp}$. Ciascuna $r_u$ fissa $x$, quindi lo stesso prodotto coincide con $f$ su tutto $V$.

(b) C'è un vettore anisotropo $x$ tale che $f(x) - x$ è anisotropo. Per il @lem:erl-reflection-moves-vector, $g = r_{f(x) - x} f$ fissa $x$. Per il caso (a), $g$ è un prodotto di al massimo $n - 1$ riflessioni, e $f = r_{f(x) - x} g$ è un prodotto di al massimo $n$.

(c) Né (a) né (b). Allora $q(x) = B(f x - x, f x - x)$ è nullo per ogni $x$ anisotropo. I vettori anisotropi sono il complemento dell'insieme degli zeri del polinomio non nullo $B(x, x)$, quindi sono densi in $V$. Il polinomio $q$ è nullo su un insieme denso, quindi è nullo su $V$. Sia $W$ l'immagine di $f - 1$. Allora $B(w, w) = 0$ per ogni $w$ in $W$, e per polarizzazione $B$ è nullo su $W \times W$. Per ogni $x$ e $y$,
$$B(f x - x, y) = B(f x, y) - B(f x, f y) = -B(f x, f y - y).$$
Poiché $f$ è suriettiva e $B$ è non degenere, $y$ appartiene a $W^{\perp}$ esattamente quando $f y = y$. Quindi $W^{\perp}$ è l'insieme dei vettori fissi di $f$. Contiene $W$, quindi $(f - 1)^2 = 0$ e $\det f = 1$. Per l'ipotesi di (c), $W^{\perp}$ non contiene nessun vettore anisotropo, quindi $B$ è nullo su $W^{\perp}$ e $W^{\perp} \subseteq W$. Quindi $W = W^{\perp}$ e $n = \dim W + \dim W^{\perp}$ è pari. Scegliamo un vettore anisotropo $v$ e poniamo $g = r_v f$. Allora $\det g = -1$, quindi $g$ non rientra nel caso (c) e $g$ è prodotto di al massimo $n$ riflessioni. Ogni riflessione ha determinante $-1$, quindi il numero di riflessioni è dispari e, poiché $n$ è pari, è al massimo $n - 1$. Quindi $f = r_v g$ è prodotto di al massimo $n$ riflessioni.
:::

Il numero $n$ non si può abbassare. Un prodotto di $k$ riflessioni fissa ogni vettore dell'intersezione di $k$ iperpiani $v_i^{\perp}$, un sottospazio di dimensione almeno $n - k$. L'applicazione $-1$ fissa solo $0$, quindi ha bisogno di $n$ riflessioni. Su $S^2$ questa è l'applicazione antipodale, il prodotto delle riflessioni rispetto ai tre piani coordinati. In $\mathbb{R}^2$ e in $\mathbf{H}^2$ anche una glissoriflessione ha bisogno di tre riflessioni.

La non degenerazione è necessaria. Sia $B(x, y) = x_1 y_1$ su $\mathbb{R}^2$. Ogni vettore anisotropo $v$ ha $v_1 \ne 0$, e $r_v$ fissa $e_2$, poiché $B(e_2, v) = 0$. Quindi ogni prodotto di riflessioni fissa $e_2$. Ma l'applicazione $(x_1, x_2) \mapsto (x_1, 2 x_2)$ conserva $B$ e non fissa $e_2$.

Per le segnature $(n, 0)$ e $(n - 1, 1)$ i passi della @sec:erl-three-reflections danno una dimostrazione più breve. Scriviamo $B = \operatorname{diag}(1, \ldots, 1, \varepsilon)$. Una riflessione riporta $f(e_n)$ in $e_n$, come nel passo 1, usando la disuguaglianza di Cauchy-Schwarz o il @thm:hyb-reverse-cauchy-schwarz. Il resto manda in sé $e_n^{\perp}$, dove $B$ è il prodotto scalare e ogni vettore non nullo è anisotropo. Lì una riflessione riporta l'immagine di $e_{n-1}$, poi quella di $e_{n-2}$, e così via, per un totale di al massimo $n$ riflessioni. Quindi ogni isometria della sfera $S^{n-1}$ o dello spazio iperbolico $\mathbf{H}^{n-1}$ è un prodotto di al massimo $n$ riflessioni rispetto a sfere massime o iperpiani. Tramite la carta lo stesso vale per $\mathrm{E}(n-1)$. In ogni caso le matrici sono $n \times n$, una riga in più della dimensione dello spazio, e lo stabilizzatore del punto base è $\mathrm{O}(n-1)$, come nel @thm:erl-homogeneous.

## Geometrie di Klein in dimensione tre

Una geometria modello, nel senso di Thurston, è una varietà semplicemente connessa $X$ con un gruppo di Lie $G$ di diffeomorfismi che agisce transitivamente, con stabilizzatori compatti. Il gruppo $G$ deve essere massimale tra i gruppi di questo tipo, e almeno una varietà compatta deve avere $X$ come modello. In dimensione $2$ ce ne sono tre: $S^2$, $\mathrm{E}^2$ e $\mathbf{H}^2$, le tre geometrie di questo capitolo. In dimensione $3$ Thurston ne trovò otto [@thurston1982]:
$$S^3, \quad \mathrm{E}^3, \quad \mathbf{H}^3, \quad S^2 \times \mathbb{R}, \quad \mathbf{H}^2 \times \mathbb{R}, \quad \mathrm{Nil}, \quad \mathrm{Sol}, \quad \widetilde{\mathrm{SL}_2(\mathbb{R})}.$$
Le prime tre sono gli spazi a curvatura costante, e i loro gruppi di isometrie sono $\mathrm{O}(4)$, $\mathrm{E}(3)$ e $\mathrm{O}^+(3,1)$. Le due successive sono prodotti. Le ultime tre sono gruppi di Lie che agiscono su sé stessi, con rotazioni aggiuntive. La congettura di geometrizzazione di Thurston, dimostrata da Perelman nel 2003, afferma che ogni varietà compatta di dimensione $3$ può essere suddivisa in pezzi lungo sfere e tori, e che ogni pezzo porta una delle otto geometrie.

::: check chk:erl-beyond
1. Quante riflessioni richiede $-1$ in $\mathrm{O}(5)$? E l'identità?
2. Per la forma $x_1 y_1 - x_2 y_2$ su $\mathbb{R}^2$, scrivi la riflessione $r_v$ per $v = (1, 0)$ e verifica che conserva $B$.
3. Quali delle otto geometrie di Thurston hanno il gruppo di isometrie di uno spazio a curvatura costante?
:::
