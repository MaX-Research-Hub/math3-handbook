---
title: Soluzioni
source: content/A6-modules/07-injective-flat/solutions.md
source_hash: "9e50990e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:injf-injective
1. Immergiamo $\mathbb{Z}/3$ in $\mathbb{Z}/9$ con $1 \mapsto 3$. Un complemento $C$ avrebbe ordine $3$ e intersecerebbe $\{0, 3, 6\}$ in $0$. Ma $\{0, 3, 6\}$ è l'unico sottogruppo di ordine $3$ del gruppo ciclico $\mathbb{Z}/9$. Quindi l'immersione non si spezza.
2. Un'estensione $g$ soddisfa $3g(1) = g(3) = 1$, quindi $g(1) = 1/3$. Esiste esattamente un'estensione, $g(x) = x/3$.
3. L'identità di $E$ si estende a $r: B \to E$ con $r(e) = e$ per $e \in E$. Allora $fr$ è un omomorfismo $B \to M$ che estende $f$.
:::

::: answer chk:injf-baer
1. Gli ideali di $R = \mathbb{Z}/9$ sono $0$, $3R = \{0, 3, 6\}$ e $R$. Per $I = 3R$ e un'applicazione lineare $f: I \to R$, sia $c = f(3)$. Allora $3c = f(9) = 0$, quindi $c = 3d$ per un certo $d$, e $g(x) = dx$ estende $f$. Per $I = 0$ e $I = R$ non c'è nulla da dimostrare.
2. $\mathbb{Z} \oplus \mathbb{Q}$ non è divisibile, poiché $2y = (1, 0)$ non ha soluzione. $\mathbb{Q}/\mathbb{Z} \oplus \mathbb{Q}$ è divisibile, quindi è iniettivo. In $\mathbb{Z}[1/2]$, $3y = 1$ non ha soluzione. Quindi solo il secondo è iniettivo.
3. $n = 2$ e $d = 1$: i multipli di $2$ in $\mathbb{Z}/6$ sono $0$, $2$ e $4$.
:::

::: answer chk:injf-divisible
1. $H_2 = \{0, 1/9, 2/9, \dots, 8/9\}$. Le soluzioni di $3y = 1/3$ sono $1/9$, $4/9$ e $7/9$.
2. $1/12 = 3/4 + 1/3$ in $\mathbb{Q}/\mathbb{Z}$, poiché $3/4 + 1/3 = 13/12$.
3. Sia $\varphi(a, b) = b/6$. È ben definita, poiché $6 \cdot 1/6 = 0$ in $\mathbb{Q}/\mathbb{Z}$, e $\varphi(0, 3) = 1/2$.
:::

::: answer chk:injf-flat
1. La moltiplicazione per $3$ su $\mathbb{Z}$ è iniettiva. Dopo il prodotto tensoriale con $\mathbb{Z} \oplus \mathbb{Z}/3$ diventa la moltiplicazione per $3$ su $\mathbb{Z} \oplus \mathbb{Z}/3$, che manda $(0, 1)$ in $0$.
2. $\mathbb{Z}[1/2]$ e $\mathbb{Z}^3 \oplus \mathbb{Q}$ sono privi di torsione, quindi sono piatti per il @thm:injf-flat-torsion-free. $\mathbb{Q}/\mathbb{Z}$ ha torsione, quindi non è piatto.
3. Per la @prop:tnsm-unit, $\mathbb{Z}/4 \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$, e $\mathbb{Z}/2 \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$ non è $0$. L'applicazione manda $1 \otimes 1$ in $2 \otimes 1 = 1 \otimes 2 = 0$. Quindi è $0$ su un gruppo non nullo, e $\mathbb{Z}/2$ non è un $\mathbb{Z}/4$-modulo piatto.
:::

::: answer chk:injf-localization
1. Il numero $2$ non sta in $3\mathbb{Z}$ e annulla $9$. Nessun numero primo con $3$ annulla un altro elemento non nullo. Quindi $\ker \lambda = \{0, 9\}$, e $(\mathbb{Z}/18)_{(3)} \cong \mathbb{Z}/9$, come dà l'@eq:injf-zp-zn.
2. In $2$ si ha $\mathbb{Z}/2 \oplus \mathbb{Z}/4$, e in $3$ si ha $\mathbb{Z}/9$.
3. Per il @thm:injf-localization-tensor il gruppo è $S^{-1}(\mathbb{Z}/6)$. Il numero $2$ annulla $\{0, 3\}$, quindi questo è il nucleo di $\lambda$. Ogni potenza di $2$ è un elemento invertibile modulo $3$, quindi $\lambda$ è suriettiva come nell'@ex:injf-z12, e il gruppo è $\mathbb{Z}/6 / \{0, 3\} \cong \mathbb{Z}/3$.
:::

::: answer chk:injf-local
1. $f_{(2)}$ è la moltiplicazione per $2$ su $\mathbb{Z}/4$, che annulla $2$. $f_{(3)}$ è la moltiplicazione per $2$ su $\mathbb{Z}/3$, che è biiettiva. Per gli altri primi entrambi i gruppi sono $0$. Quindi $p = 2$ è l'unico primo.
2. Il numero $p \neq q$ appartiene a $S = \mathbb{Z} \setminus q\mathbb{Z}$ e annulla $\mathbb{Z}/p$. Quindi $M_{(q)} \cong (\mathbb{Z}/q)_{(q)} \cong \mathbb{Z}/q$.
3. Per $p = 2$ e $p = 3$, il numero $6$ non è un elemento invertibile di $\mathbb{Z}_{(p)}$, quindi $1$ non sta nell'immagine. Per gli altri primi $6$ è invertibile, e $f_{(p)}$ è suriettiva. Per il @thm:injf-local-global, $f$ non è suriettiva.
:::

## Esercizi

::: solution exr:injf-q-mod-z
1. $y = a/(nb)$.
2. Le soluzioni differiscono da $1/30$ per le soluzioni di $10y = 0$, che sono $i/10$. Quindi sono $(1 + 3i)/30$ per $i = 0, \dots, 9$: $1/30$, $2/15$, $7/30$, $1/3$, $13/30$, $8/15$, $19/30$, $11/15$, $5/6$ e $14/15$.
3. Solo $1/3$ ha ordine potenza di $3$. Nell'@alg:injf-prufer, $p = 3$, $k = 1$, $j = 0$ e $m = 10$, con $m' = 1$, quindi $y_0 = 1/3$ è l'unica soluzione.
:::

::: solution exr:injf-z-not-divisible
1. Un'estensione $g$ darebbe $2g(1) = g(2) = 1$, ma $2g(1) = 0$ in $\mathbb{Z}/2$.
2. Prendiamo $x = (1, 0)$. Per $y = (a, q)$, $ny = (na, nq) = (0, nq)$, e questo non è $x$, poiché $1 \neq 0$ in $\mathbb{Z}/n$.
3. $n = 3$ e $x = 1$. Se $y = a/2^k$, allora $3a = 2^k$, il che non è possibile.
:::

::: solution exr:injf-zp-tensor
1. $\mathbb{Z}/p^k$ per l'@eq:injf-zp-zn, e $0$, poiché $q^k$ è un elemento invertibile di $\mathbb{Z}_{(p)}$ che annulla $\mathbb{Z}/q^k$.
2. Per la @prop:tnsm-direct-sums e l'@eq:injf-zp-zn è $\mathbb{Z}/3 \oplus \mathbb{Z}_{(3)}$.
3. Il numero $4$ annulla $\{0, 3, 6, 9\}$, e nessun elemento $(x, n)$ con $n \neq 0$ è annullato da un intero non nullo. Il nucleo è $\{(x, 0) : x \in \{0, 3, 6, 9\}\}$.
:::

::: solution exr:injf-quotient-divisible
1. Sia $\pi: D \to D/H$ e sia dato $\pi(x)$. Scegliamo $y$ con $ny = x$; allora $n\pi(y) = \pi(x)$. In una somma o in un prodotto, dividiamo in ogni coordinata.
2. $\mathbb{R}$ è divisibile, quindi anche il suo quoziente $\mathbb{R}/\mathbb{Z}$ lo è. In $\mathbb{C}^\times$, scriviamo $z = re^{i\theta}$. Allora $w = r^{1/n} e^{i\theta/n}$ soddisfa $w^n = z$.
3. $\mathbb{Z} \subseteq \mathbb{Q}$.
:::

::: solution exr:injf-prufer-index
1. Sia $H$ di indice $n$. Allora $nx \in H$ per ogni $x$, quindi $n\mathbb{Z}(p^\infty) \subseteq H$. Ma $n\mathbb{Z}(p^\infty) = \mathbb{Z}(p^\infty)$, poiché il gruppo è divisibile.
2. L'applicazione $x \mapsto p^k x$ è suriettiva, poiché il gruppo è divisibile. Il suo nucleo è l'insieme degli $x$ di ordine che divide $p^k$, che è $H_k$.
3. La dimostrazione del punto 1 si applica a ogni gruppo divisibile, quindi a $\mathbb{Q}$. Il sottogruppo $\mathbb{Z}$ ha indice infinito, poiché $\mathbb{Q}/\mathbb{Z}$ è infinito.
:::

::: solution exr:injf-z6
1. $(\mathbb{Z}/6)_{(2)} \cong \mathbb{Z}/2$ con nucleo $\{0, 2, 4\}$, annullato da $3$. $(\mathbb{Z}/6)_{(3)} \cong \mathbb{Z}/3$ con nucleo $\{0, 3\}$, annullato da $2$. $(\mathbb{Z}/6)_{(5)} = 0$, poiché $6$ sta in $S$, e il nucleo è $\mathbb{Z}/6$.
2. Il numero $3$ annulla $\{0, 2, 4\}$, e ogni potenza di $3$ è un elemento invertibile modulo $2$. Come nell'@ex:injf-z12, $S^{-1}(\mathbb{Z}/6) \cong \mathbb{Z}/2$, con nucleo $\{0, 2, 4\}$.
3. Ogni $m/s$ è uguale a $6m/(6s) = 0$. Per la @prop:tnsm-direct-sums, $S^{-1}(\mathbb{Z}/6 \oplus \mathbb{Z}) \cong S^{-1}\mathbb{Z} = \mathbb{Z}[1/6]$, le frazioni $a/6^k$.
:::

::: solution exr:injf-products
1. Sia $i: A \to B$ iniettiva e $f: A \to \prod_k E_k$. Ogni coordinata $f_k = \pi_k f$ si estende a $g_k: B \to E_k$. L'applicazione $g = (g_k)$ soddisfa $gi = f$.
2. Sia $E = E' \oplus E''$, con inclusione $\iota$ e proiezione $\pi$ per $E'$. Per $f: A \to E'$, estendiamo $\iota f$ a $g: B \to E$. Allora $\pi g$ estende $f$.
3. $(\mathbb{Q}/\mathbb{Z})^{\mathbb{N}}$ è un prodotto di moduli iniettivi. Se $\mathbb{Q} \oplus \mathbb{Z}$ fosse iniettivo, il suo addendo $\mathbb{Z}$ sarebbe iniettivo per il punto 2.
:::

::: solution exr:injf-z6-ring
1. Gli ideali sono $0$, $2R = \{0, 2, 4\}$, $3R = \{0, 3\}$ e $R$. Allora $R = 2R \oplus 3R$, poiché $1 = 4 + 3$, e $R = 0 \oplus R$.
2. Sia $M$ un $R$-modulo, $I$ un ideale con $R = I \oplus J$, e $f: I \to M$ lineare. Poniamo $g(i + j) = f(i)$. Allora $g$ è lineare ed estende $f$. Quindi la condizione del @thm:injf-baer vale per $M$.
3. Sì per il punto 2. No, poiché $\mathbb{Z}/2$ non è divisibile.
:::

::: solution exr:injf-local-groups
1. In $\mathbb{Q}$, nessun $s \neq 0$ annulla un elemento non nullo, quindi $\lambda$ è iniettiva. Inoltre $x/s = (x/s)/1$, quindi $\lambda$ è suriettiva. In $\mathbb{Z}(q^\infty)$, ogni elemento è annullato da una potenza di $q$, che sta in $S$. Quindi la localizzazione è $0$.
2. Per il @thm:injf-localization-tensor e la @prop:tnsm-direct-sums, la localizzazione commuta con le somme dirette. Con il punto 3 della @prop:injf-prufer e il punto 1, $(\mathbb{Q}/\mathbb{Z})_{(p)} \cong \mathbb{Z}(p^\infty)_{(p)}$. Su $\mathbb{Z}(p^\infty)$, ogni $s$ primo con $p$ non annulla alcun elemento non nullo. Per l'@alg:injf-prufer con $j = 0$, $sy = x$ ha una soluzione $y$, quindi $x/s = y/1$. Quindi $\lambda$ è biiettiva.
3. La successione esatta $0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$ resta esatta in ogni posizione dopo la localizzazione. Con il punto 1 si ottiene la successione esatta $0 \to \mathbb{Z}_{(p)} \to \mathbb{Q} \to (\mathbb{Q}/\mathbb{Z})_{(p)} \to 0$, e il punto 2 conclude la dimostrazione.
:::

::: solution exr:injf-zp-not-projective
1. Sia $f: \mathbb{Z}_{(p)} \to \mathbb{Z}$ e $a = f(1)$. Per ogni $n$ primo rispetto a $p$, $n f(1/n) = a$, quindi ogni $n$ di questo tipo divide $a$ e $a = 0$. Allora $s f(r/s) = f(r) = ra = 0$, quindi $f(r/s) = 0$. Per $\mathbb{Z}[1/2]$, usiamo $n = 2^k$ per ogni $k$ nello stesso modo.
2. È piatto per il punto 2 della @prop:injf-localization-exact. Supponiamo che sia proiettivo. Per il @thm:proj-equivalent è un addendo diretto di un gruppo libero, e almeno una funzione coordinata di quel gruppo libero è non nulla su di esso. Questo dà un'applicazione non nulla in $\mathbb{Z}$, in contraddizione con il punto 1. La stessa dimostrazione funziona per $\mathbb{Z}[1/2]$.
3. $py = 1$ non ha soluzione: $y = a/s$ con $p \nmid s$ darebbe $pa = s$. Quindi $\mathbb{Z}_{(p)}$ non è divisibile, e il punto 1 del @thm:injf-pid-divisible conclude la dimostrazione.
:::

::: solution exr:injf-compute
1. $360 = 2^3 \cdot 3^2 \cdot 5$, quindi le localizzazioni sono $\mathbb{Z}/8$, $\mathbb{Z}/9$ e $\mathbb{Z}/5$, e $8 \cdot 9 \cdot 5 = 360$.
2. I fattori invarianti sono $12 \mid 360 \mid 2520$. In $2$: $\mathbb{Z}/4 \oplus \mathbb{Z}/8 \oplus \mathbb{Z}/8$. In $3$: $\mathbb{Z}/3 \oplus \mathbb{Z}/9 \oplus \mathbb{Z}/9$. In $5$: $\mathbb{Z}/5 \oplus \mathbb{Z}/5$. In $7$: $\mathbb{Z}/7$. Gli ordini sono $256$, $243$, $25$ e $7$, con prodotto $10886400 = 12 \cdot 360 \cdot 2520$. `TestLocalize` verifica questi numeri.
3. Per $12y = 1/8$: $j = 2$, $m = 3$ e $m' = 11$ modulo $32$, quindi $y_0 = 11/32$. Le soluzioni sono $3/32$, $11/32$, $19/32$ e $27/32$. Per $12y = 1/9$: $j = 1$, $m = 4$ e $m' = 7$ modulo $27$. Le soluzioni sono $7/27$, $16/27$ e $25/27$. `TestDivide` verifica entrambi.
:::

::: solution exr:injf-lean
Prendiamo $r = q/n$. Dopo `nsmul_eq_mul` l'obiettivo è `n * (q / n) = q`, e `field_simp` lo chiude quando sa che `(n : ℚ) ≠ 0`.

```lean
example : ∀ (q : ℚ) (n : ℕ), n ≠ 0 → ∃ r : ℚ, n • r = q := by
  intro q n hn
  have h : (n : ℚ) ≠ 0 := Nat.cast_ne_zero.mpr hn
  refine ⟨q / n, ?_⟩
  rw [nsmul_eq_mul]
  field_simp
```
:::

::: solution exr:injf-reduced
1. Sia $x = x_1 + \dots + x_r$ con $x_i$ in un sottogruppo divisibile $D_i$, e sia $n \geq 1$. Scegliamo $y_i \in D_i$ con $ny_i = x_i$. Allora $y = y_1 + \dots + y_r$ sta in $dA$ e $ny = x$.
2. $dA$ è iniettivo per il @thm:injf-pid-divisible, quindi l'inclusione $dA \to A$ si spezza per la @prop:injf-injective-forms, e $A = dA \oplus C$. Un sottogruppo divisibile di $C$ sta in $dA \cap C = 0$.
3. Per $\mathbb{Q} \oplus \mathbb{Z}/4$: un sottogruppo divisibile $D$ si proietta su un sottogruppo divisibile finito di $\mathbb{Z}/4$, che è $0$ (@exr:injf-z-not-divisible). Quindi $D \subseteq \mathbb{Q}$, $dA = \mathbb{Q}$ e $C = \mathbb{Z}/4$. Nello stesso modo $dA = \mathbb{Z}(2^\infty)$ e $C = \mathbb{Z}$ nel secondo caso, poiché $\mathbb{Z}$ non ha sottogruppi divisibili diversi da $0$.
:::

::: solution exr:injf-hom-local
1. Se $f/s = f'/s'$, allora $u(s'f - sf') = 0$ per un certo $u \in S$. Allora $u(s'f(m) - sf'(m)) = 0$, quindi $f(m)/(st) = f'(m)/(s't)$. Se $m/t = m'/t'$ con $v(t'm - tm') = 0$, applichiamo $f$ per ottenere $f(m)/(st) = f(m')/(st')$. L'applicazione è lineare nello stesso modo.
2. Entrambi i membri sono additivi in $M$, e $\theta$ rispetta le somme finite, quindi basta prendere $M = R$. Allora $\operatorname{Hom}_R(R, N) \cong N$ tramite $f \mapsto f(1)$, e $\operatorname{Hom}_{S^{-1}R}(S^{-1}R, S^{-1}N) \cong S^{-1}N$ nello stesso modo. Rispetto a queste identificazioni, $\theta$ è l'identità di $S^{-1}N$.
3. $\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$, quindi il membro sinistro è $0$. Per $S = \mathbb{Z} \setminus \{0\}$, $S^{-1}\mathbb{Q} = \mathbb{Q}$, poiché ogni $s$ è già un elemento invertibile di $\mathbb{Q}$. Quindi il membro destro è $\operatorname{Hom}_{\mathbb{Q}}(\mathbb{Q}, \mathbb{Q}) \cong \mathbb{Q}$.
:::

::: solution exr:injf-flat-local
1. Sia $N$ privo di torsione e $a \cdot x/s = 0$ con $a \neq 0$. Allora $uax = 0$ per un certo $u \in S$, e $ua \neq 0$, quindi $x = 0$. Viceversa, sia $T$ il sottogruppo di torsione di $N$. Per la @prop:injf-localization-exact, $T_{(p)}$ è un sottogruppo di $N_{(p)}$. Ogni $t/s$ è annullato dall'ordine di $t$, quindi $T_{(p)}$ è di torsione e dunque $0$. Per il @thm:injf-local-global, $T = 0$.
2. Su $\mathbb{Z}$, piatto significa privo di torsione (@thm:injf-flat-torsion-free), e il punto 1 si applica.
3. $(\mathbb{Q}/\mathbb{Z})_{(p)} \cong \mathbb{Z}(p^\infty)$ è di torsione per ogni primo $p$. Per $N = \mathbb{Z}/2$, $N_{(p)} = 0$ per $p \neq 2$, e $N_{(2)} \cong \mathbb{Z}/2$ non è piatto.
:::

::: solution exr:injf-eckmannschopf1953
1. Un sottogruppo non nullo di $\mathbb{Q}$ contiene qualche $a/b \neq 0$, e allora $a = b \cdot a/b$ è un intero non nullo in esso. Un sottogruppo non nullo di $\mathbb{Z}(p^\infty)$ contiene $H_1$ per il punto 2 della @prop:injf-prufer, e $H_1 \subseteq H_n$, l'immagine di $\mathbb{Z}/p^n$.
2. $\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$ sta in $\mathbb{Z}(2^\infty) \oplus \mathbb{Z}(3^\infty)$, che è divisibile. Un sottogruppo non nullo contiene un elemento di ordine $2$ o $3$, e gli unici elementi di questo tipo sono quelli di $H_1 \oplus H_1 \cong \mathbb{Z}/6$. Il sottogruppo $\mathbb{Z}(5^\infty)$ di $\mathbb{Q}/\mathbb{Z}$ interseca l'immagine di $\mathbb{Z}/6$ in $0$.
3. L'unione di una catena di sottomoduli in cui $M$ è essenziale è ancora un sottomodulo di questo tipo, quindi il lemma di Zorn dà $K$. Scegliamo $L \subseteq E$ massimale con $L \cap K = 0$, di nuovo per il lemma di Zorn. Allora $K \to E/L$ è iniettiva, e la sua immagine è essenziale, per la scelta di $L$. Poiché $E$ è iniettivo, l'inclusione $K \to E$ si estende a $h: E/L \to E$. Il nucleo di $h$ interseca l'immagine di $K$ in $0$, quindi $h$ è iniettiva. L'immagine $h(E/L)$ contiene $K$, e $M$ è essenziale in esso. Per la scelta di $K$, $h(E/L) = K$. Quindi $E \to E/L \to K$ è l'identità su $K$, e $K$ è un addendo diretto di $E$. Per l'@exr:injf-products, $K$ è iniettivo.
:::

::: solution exr:injf-baer1940
1. Se $x \in T$ e $ny = x$, allora $y$ ha ordine finito, quindi $T$ è divisibile. Per il @thm:injf-pid-divisible e la @prop:injf-injective-forms, $D = T \oplus V$. Il gruppo $V \cong D/T$ è divisibile e privo di torsione, quindi $ny = x$ ha esattamente una soluzione in $V$. Questo fa di $V$ uno spazio vettoriale su $\mathbb{Q}$.
2. La dimostrazione del punto 3 della @prop:injf-prufer dà $T = \bigoplus_p T_p$ per ogni gruppo di torsione. Se $x \in T_p$ e $ny = x$ con $n = p^j m$, allora $y$ è di torsione e $y = \sum_q y_q$ con $y_q \in T_q$. Confrontando le componenti, $ny_p = x$, quindi $T_p$ è divisibile.
3. Sia $E = \bigoplus_B \mathbb{Z}(p^\infty)$, che è divisibile, con $E[p] \cong T_p[p]$. Poiché $T_p$ è iniettivo, l'applicazione $E[p] \to T_p$ si estende a $g: E \to T_p$. Ogni sottogruppo non nullo di $E$ ha un elemento di ordine $p$, quindi $\ker g = 0$. Allora $T_p = g(E) \oplus C$, poiché $g(E)$ è iniettivo. Gli elementi di ordine $p$ stanno in $g(E)$, quindi $C$ non ne ha, e $C = 0$.
4. I punti da 1 a 3 danno $D \cong \bigoplus_I \mathbb{Q} \oplus \bigoplus_p \bigoplus_{B_p} \mathbb{Z}(p^\infty)$. La cardinalità di $I$ è la dimensione di $D/T$ su $\mathbb{Q}$. La cardinalità di $B_p$ è la dimensione di $D[p]$ su $\mathbb{Z}/p$. Entrambe dipendono solo da $D$.
:::

::: solution exr:injf-lambek1964
1. Per il @thm:hadj-adjunction, $\operatorname{Hom}_R(-, \operatorname{Hom}_R(N, E)) \cong \operatorname{Hom}_R(- \otimes_R N, E)$. Se $N$ è piatto, il membro destro trasforma le applicazioni iniettive in applicazioni suriettive. Viceversa, prendiamo $E = \operatorname{Hom}_{\mathbb{Z}}(R, \mathbb{Q}/\mathbb{Z})$, che è iniettivo per il @thm:injf-enough-injectives. Allora $\operatorname{Hom}_R(N, E) \cong \operatorname{Hom}_{\mathbb{Z}}(R \otimes_R N, \mathbb{Q}/\mathbb{Z}) \cong N^+$, e si applica la @prop:injf-lambek.
2. Per un $R$-modulo destro $A$, l'applicazione $\varphi \mapsto (a \mapsto (n \mapsto \varphi(a \otimes n)))$ è un isomorfismo $(A \otimes_R N)^+ \cong \operatorname{Hom}_R(A, N^+)$. La sua dimostrazione è quella del @thm:hadj-adjunction con i lati scambiati. Con il punto 2 della @prop:injf-character, la dimostrazione della @prop:injf-lambek si applica allora senza modifiche.
3. Un omomorfismo $\mathbb{Z}/2 \to \mathbb{Q}/\mathbb{Z}$ manda $1$ in $0$ o $1/2$, quindi $(\mathbb{Z}/2)^+ \cong \mathbb{Z}/2$. Non è iniettivo su $\mathbb{Z}/4$, poiché l'applicazione iniettiva $1 \mapsto 2$ in $\mathbb{Z}/4$ non si spezza: $\{0, 2\}$ è l'unico sottogruppo di ordine $2$. Quindi $\mathbb{Z}/2$ non è piatto, come ha mostrato il @chk:injf-flat.
:::
