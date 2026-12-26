---
title: Soluzioni
source: content/A5-galois-theory/10-computing-galois-groups/solutions.md
source_hash: "e39f1496"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cgal-discriminant
1. Qui $p = -4$ e $q = 1$, quindi $\Delta = -4(-4)^3 - 27 = 256 - 27 = 229$. È positivo, quindi il polinomio di terzo grado ha tre radici reali.
2. Dalle radici, $\delta = i - (-i) = 2i$ e $\Delta = \delta^2 = -4$. Dalla formula, $b^2 - 4ac = 0 - 4 = -4$.
3. Qui $n = 4$, quindi il segno è $(-1)^6 = 1$ e $a = 1$. Il prodotto delle radici è $d = -2$, quindi $\prod f'(\alpha_i) = 4^4(-2)^3 = -2048$. Questo è negativo, quindi non è un quadrato in $\mathbb{Q}$, e $\operatorname{Gal}(f)$ non è contenuto in $A_4$ per il @thm:cgal-discriminant-square.
:::

::: answer chk:cgal-cubics
1. Le uniche radici razionali possibili sono $\pm 1$, e $f(1) = -3$, $f(-1) = 1$. Quindi il polinomio di terzo grado è irriducibile. Il suo discriminante è $-4(-3)^3 - 27 = 81 = 9^2$, quindi il gruppo è $A_3$ per il @thm:cgal-cubic.
2. Il polinomio di terzo grado resta irriducibile su $K = \mathbb{Q}(\sqrt{-3})$: una radice in $K$ avrebbe grado al più 2 su $\mathbb{Q}$, ma $\sqrt[3]{2}$ ha grado 3. Il suo discriminante $-108 = (6\sqrt{-3})^2$ è un quadrato in $K$. Quindi il gruppo su $K$ è $A_3$.
3. No. Il gruppo $A_3$ richiede che $\Delta$ sia un quadrato in $\mathbb{Q}$, e i quadrati dei razionali non sono negativi.
:::

::: answer chk:cgal-quartics
1. Qui $a = c = 0$, $b = 4$ e $d = 2$, quindi $R = x^3 - 4x^2 - 8x + 32 = (x - 4)(x^2 - 8)$ e $\Delta = \Delta(R) = (4 - 2\sqrt2)^2(4 + 2\sqrt2)^2(4\sqrt2)^2 = 64 \cdot 32 = 2048$ per il @thm:cgal-quartic. Il polinomio è irriducibile per il criterio di Eisenstein con $p = 2$. Il polinomio di terzo grado $R$ ha una radice razionale $t = 4$. Allora $t^2 - 4d = 8$ e $8 \cdot 2048 = 128^2$, e $a^2 - 4(b - t) = 0$. Entrambi sono buoni, quindi $G = C_4$ per la @prop:cgal-c4-d4.
2. Le radici sono $\pm\beta, \pm\gamma$ con $\beta^2 + \gamma^2 = -b$. Accoppiando $\beta$ con $-\beta$ si ottiene $\theta = -\beta^2 - \gamma^2 = b$, una radice di $R$ in $K$. Quindi $R$ ha una radice in $K$, e il @thm:cgal-quartic colloca $G$ dentro $V_4$ o dentro un coniugato di $D_4$.
3. I cinque sottogruppi transitivi sono $S_4$, $A_4$, $D_4$, $C_4$ e $V_4$, a meno di coniugio. Un 4-ciclo è dispari, quindi $D_4$ e $C_4$ non stanno in $A_4$. Quelli contenuti in $A_4$ sono $A_4$ e $V_4$.
:::

::: answer chk:cgal-reduction
1. Modulo 11, $x^3 - 2 = (x + 4)(x^2 - 4x + 5)$, con il polinomio irriducibile di secondo grado. Lo schema è $1\,2$ e la permutazione di Frobenius è una trasposizione. Modulo 13 il polinomio di terzo grado è irriducibile, poiché 2 non è un cubo modulo 13. Lo schema è $3$ e la permutazione di Frobenius è un 3-ciclo. Entrambi appartengono a $S_3$, il gruppo di $x^3 - 2$.
2. Un primo $p \geq 5$ non divide $\Delta$. Per il @thm:cgal-dedekind lo schema è il tipo di ciclo di un elemento di $V_4$, quindi è $1\,1\,1\,1$ oppure $2\,2$. Nessuno dei due è lo schema $4$, quindi $f$ è riducibile modulo $p$.
3. Il gruppo $C_4$ è formato dall'identità, da due 4-cicli e da un prodotto di due trasposizioni. Quindi gli schemi sono $1\,1\,1\,1$, $4$ e $2\,2$. Gli schemi $1\,1\,2$ e $1\,3$ non si verificano mai.
:::

::: answer chk:cgal-chebotarev
1. Il gruppo di $x^4 + 1$ è $V_4$, quindi la densità è $1/4$ per il @cor:cgal-frobenius-density. Il polinomio di quarto grado si spezza modulo un primo dispari $p$ esattamente quando $\mathbb{F}_p$ contiene una radice di $x^4 + 1$, cioè una radice primitiva ottava dell'unità. Ciò accade quando $8 \mid p - 1$, quindi i primi sono quelli con $p \equiv 1 \pmod 8$.
2. Il gruppo $A_3$ ha l'identità e due 3-cicli. Quindi il tipo $1\,1\,1$ ha densità $1/3$, il tipo $3$ ha densità $2/3$, e il tipo $1\,2$ non si verifica mai.
3. Per il @thm:cgal-dedekind, $G$ contiene un 3-ciclo e un 4-ciclo. Quindi $12$ divide $\lvert G\rvert$ e $G$ contiene una permutazione dispari. L'unico sottogruppo con questa proprietà di $S_4$ è $S_4$ stesso.
:::

::: answer chk:cgal-resolvents
1. Una permutazione fissa $x_1 + x_2$ esattamente quando manda $\{1, 2\}$ in sé stessa. Dunque lo stabilizzatore è $\langle (12), (34) \rangle$, di ordine 4, e $R_F$ ha grado $24/4 = 6$. Le sue radici sono le sei somme $\alpha_i + \alpha_j$.
2. No. Per la @prop:cgal-resolvent-root, una radice razionale semplice metterebbe $G$ dentro un coniugato di $\langle (12), (34) \rangle$. Quel gruppo conserva una coppia di indici, quindi non è transitivo. Invece il gruppo di un polinomio irriducibile è transitivo.
3. Il 4-ciclo $k \mapsto 2k$ appartiene a $F_{20}$ ed è dispari. Dunque $F_{20} \not\subseteq A_5$, e $F_{20} \cap A_5$ ha indice 2 in $F_{20}$, quindi ordine 10. Contiene le cinque traslazioni e le cinque applicazioni $k \mapsto -k + b$. Ognuna di queste applicazioni fissa un punto e scambia due coppie, quindi è pari. Queste dieci applicazioni sono le simmetrie del pentagono, il gruppo $D_5$.
:::

::: answer chk:cgal-inverse
1. Qui $A = C_5$, quindi $r = 1$ e $n_1 = 5$. Il più piccolo primo $p \equiv 1 \pmod 5$ è $p = 11$. La dimostrazione usa $\mathbb{Q}(\zeta_{11})$, con gruppo $(\mathbb{Z}/11)^\times \cong C_{10}$, e prende $E$ come campo fisso del suo sottogruppo di ordine 2. Quel campo è $\mathbb{Q}(\zeta_{11} + \zeta_{11}^{-1})$, di grado 5.
2. Con $p_1 = p_2 = p$ il gruppo sarebbe $(\mathbb{Z}/p)^\times$ oppure $(\mathbb{Z}/p^2)^\times$, che è ciclico per un primo dispari $p$. Un quoziente di un gruppo ciclico è ciclico, quindi $C_2 \times C_2$ non è un quoziente. La dimostrazione richiede il prodotto di due gruppi, che i primi distinti forniscono tramite la @prop:rcrt-units-product.
3. Sì. Si ottiene dal polinomio generale $x^4 - t_1x^3 + t_2x^2 - t_3x + t_4$ in $t = (0, 0, 0, 1)$, e il suo gruppo è $V_4$. Non c'è contraddizione. Il teorema di Hilbert afferma che il gruppo resta $S_4$ per molte specializzazioni, non per tutte.
:::

## Esercizi

::: solution exr:cgal-x3-9x-9
È irriducibile per il criterio di Eisenstein con $p = 3$. Qui $p = -9$ e $q = 9$, quindi $\Delta = -4(-729) - 27 \cdot 81 = 2916 - 2187 = 729 = 27^2$. Dunque il gruppo è $A_3$ per il @thm:cgal-cubic. Poiché $\Delta > 0$, tutte e tre le radici sono reali.
:::

::: solution exr:cgal-x3-3x-3
Qui $p = -3$ e $q = 3$, quindi $\Delta = 108 - 243 = -135 = -15 \cdot 3^2$. Il polinomio di terzo grado è irriducibile per il criterio di Eisenstein con $p = 3$. Il discriminante non è un quadrato, quindi il gruppo su $\mathbb{Q}$ è $S_3$. Poiché $\Delta < 0$ c'è una sola radice reale.

Su $K = \mathbb{Q}(\sqrt{-15})$ il polinomio di terzo grado resta irriducibile, poiché una radice in $K$ avrebbe grado al più 2 su $\mathbb{Q}$. Ora $\Delta = (3\sqrt{-15})^2$ è un quadrato in $K$, quindi il gruppo su $K$ è $A_3$.
:::

::: solution exr:cgal-x3-2-patterns
Modulo 17 il polinomio di terzo grado è $(x - 8)(x^2 + 8x - 4)$, poiché $8^3 = 512 = 30 \cdot 17 + 2$ e il polinomio di secondo grado non ha radici. Lo schema è $1\,2$, una trasposizione. Modulo 19 il polinomio di terzo grado è irriducibile, poiché 2 non è un cubo modulo 19, quindi lo schema è $3$, un 3-ciclo. Modulo 43 ha le tre radici $-9$, $-11$ e $20$, quindi lo schema è $1\,1\,1$, l'identità. Tutti e tre i tipi di ciclo si realizzano in $S_3$.
:::

::: solution exr:cgal-x4-plus-3
Qui $a = b = c = 0$ e $d = 3$. La formula dà $R = x^3 - 12x = x(x^2 - 12)$, con l'unica radice razionale $t = 0$. Il discriminante è $256 \cdot 27 = 6912 = 2^8 \cdot 3^3$, che non è un quadrato. Il polinomio di quarto grado è irriducibile per il criterio di Eisenstein con $p = 3$.

Quindi ci troviamo al passo 6 dell'@alg:cgal-quartic. Qui $a^2 - 4(b - t) = 0$ è buono, ma $t^2 - 4d = -12$ non è un quadrato, e nemmeno $-12 \cdot 6912 < 0$ è un quadrato. Dunque $G = D_4$.
:::

::: solution exr:cgal-x4-5x-5
È irriducibile per il criterio di Eisenstein con $p = 5$. Qui $a = b = 0$, $c = d = 5$, quindi $R = x^3 - 20x - 25 = (x - 5)(x^2 + 5x + 5)$. Il polinomio di secondo grado ha discriminante 5, quindi $t = 5$ è l'unica radice razionale. Il discriminante $5^3 \cdot 11^2$ non è un quadrato.

Allora $t^2 - 4d = 5$ e $a^2 - 4(b - t) = 20$. Qui $5\Delta = (5^2 \cdot 11)^2$ e $20\Delta = (2 \cdot 5^2 \cdot 11)^2$. Entrambi sono buoni, quindi $G = C_4$ per la @prop:cgal-c4-d4.
:::

::: solution exr:cgal-cyclic-cubic-7
Sia $\zeta = e^{2\pi i/7}$, quindi $c_k = \zeta^k + \zeta^{-k}$. Allora $c_1 + c_2 + c_3 = \zeta + \dots + \zeta^6 = -1$. Inoltre $c_1c_2 = c_1 + c_3$, $c_1c_3 = c_2 + c_3$ e $c_2c_3 = c_1 + c_2$, quindi $c_1c_2 + c_1c_3 + c_2c_3 = 2(c_1 + c_2 + c_3) = -2$. Inoltre $c_1c_2c_3 = (c_1 + c_3)c_3 = c_2 + c_3 + (c_1 + 2) = 1$, usando $c_3^2 = c_6 + 2 = c_1 + 2$. Dunque i $c_k$ sono le radici di $x^3 + x^2 - 2x - 1$.

Infine, $c_1^2 - 2 = \zeta^2 + \zeta^{-2} = c_2$, e analogamente $c_2^2 - 2 = \zeta^4 + \zeta^{-4} = c_3$. Quindi $\mathbb{Q}(c_1)$ contiene tutte e tre le radici ed è il campo di spezzamento. Il polinomio di terzo grado non ha radice razionale, poiché $f(1) = -1$ e $f(-1) = 1$, quindi è irriducibile e questo campo ha grado 3. Quindi il gruppo ha ordine 3 ed è $A_3$. Il risultato è coerente con il @thm:cgal-cubic, poiché $\Delta = 49 = 7^2$ è un quadrato.
:::

::: solution exr:cgal-c3-c3
Il discriminante di $f_1f_2$ è $\Delta(f_1)\Delta(f_2)\operatorname{Res}(f_1, f_2)^2 = 49 \cdot 81$, poiché il suo $\delta$ è il prodotto delle differenze tra le radici di $f_1$, di quelle di $f_2$ e delle differenze $\alpha_i - \beta_j$. Quindi 13 non lo divide e $f_1f_2$ ha radici distinte. Lo schema di $f_1f_2$ modulo 13 è $1\,1\,1\,3$. Per il @thm:cgal-dedekind il gruppo di $f_1f_2$ contiene un elemento $\sigma$ che fissa le tre radici di $f_1$ e permuta le radici di $f_2$ in un 3-ciclo.

Se $L_1 = L_2$, allora $\sigma$ fissa $L_1$, quindi fissa anche $L_2$ e le radici di $f_2$. Questo è falso, dunque $L_1 \neq L_2$. Allora $L_1 \cap L_2$ è un sottocampo proprio di $L_1$, e poiché $[L_1 : \mathbb{Q}] = 3$ è primo, si ha $L_1 \cap L_2 = \mathbb{Q}$. Il campo di spezzamento di $f_1f_2$ è $L_1L_2$. La restrizione manda il suo gruppo in $\operatorname{Gal}(L_1/\mathbb{Q}) \times \operatorname{Gal}(L_2/\mathbb{Q}) \cong C_3 \times C_3$, ed è iniettiva. Quindi l'ordine $[L_1L_2 : \mathbb{Q}]$ divide 9, ed è maggiore di 3, poiché $L_1L_2 \neq L_2$. Dunque è 9. Così il gruppo è $C_3 \times C_3$.
:::

::: solution exr:cgal-a4-patterns
Il discriminante è $576^2 = 2^{12} \cdot 3^4$, quindi ogni primo $p \geq 5$ è ammesso nel @thm:cgal-dedekind. Il gruppo è $A_4$, i cui elementi sono l'identità, otto 3-cicli e tre prodotti di due trasposizioni. Nessuno è un 4-ciclo, quindi lo schema non è mai $4$ e $f$ è riducibile modulo $p$. Gli schemi sono $1\,1\,1\,1$, $1\,3$ e $2\,2$, con densità $1/12$, $2/3$ e $1/4$ per il @cor:cgal-frobenius-density.
:::

::: solution exr:cgal-guess-from-shares
Il test conta gli schemi $1\,1\,1\,1$, $1\,1\,2$, $2\,2$, $1\,3$ e $4$ per i primi 2000 numeri primi, escludendo i primi che dividono $\Delta$.

| $f$ | conteggi | primi usati | gruppo più vicino |
| --- | --- | --- | --- |
| $x^4 - x - 1$ | 69, 517, 247, 673, 493 | 1999 | $S_4$ |
| $x^4 + 8x + 12$ | 167, 0, 497, 1334, 0 | 1998 | $A_4$ |
| $x^4 + 1$ | 486, 0, 1513, 0, 0 | 1999 | $V_4$ |
| $x^4 - 4x^2 + 2$ | 500, 0, 494, 0, 1005 | 1999 | $C_4$ |
| $x^4 - 2$ | 236, 508, 755, 0, 500 | 1999 | $D_4$ |

Riportate a un totale di 24, le quote dei tipi di ciclo sono queste. $S_4$ dà 1, 6, 3, 8, 6 e $A_4$ dà 2, 0, 6, 16, 0. $D_4$ dà 3, 6, 9, 0, 6, $C_4$ dà 6, 0, 6, 0, 12 e $V_4$ dà 6, 0, 18, 0, 0. Per $x^4 - 2$, le quote contate sono $0.118$, $0.254$, $0.378$, $0$ e $0.250$. Sono vicine alle quote di $D_4$, che sono $0.125$, $0{,}25$, $0.375$, $0$ e $0{,}25$. In ogni riga il gruppo più vicino è quello che `Group` restituisce. Gli zeri da soli escludono la maggior parte dei gruppi. Per $x^4 + 8x + 12$, gli zeri in $1\,1\,2$ e $4$ lasciano solo $A_4$ e $V_4$, e i numerosi 3-cicli escludono $V_4$.
:::

::: solution exr:cgal-lean-cubic-disc
La definizione `Cubic.discr` è la formula della @prop:cgal-cubic-formula nei quattro campi. Svolgendola resta solo aritmetica, e a quella pensa `norm_num`.

```lean
example : (⟨1, 0, -3, 1⟩ : Cubic ℚ).discr = 81 := by
  norm_num [Cubic.discr]
```

Mathlib dimostra anche che `Cubic.discr` è uguale al prodotto dei quadrati delle differenze delle radici, in `Cubic.discr_eq_prod_three_roots`. Questo è il legame con la @def:cgal-discriminant.
:::

::: solution exr:cgal-biquadratic
Qui $a = c = 0$, quindi la formula dà $R = x^3 - bx^2 - 4dx + 4bd = (x - b)(x^2 - 4d)$. Per la @prop:cgal-cubic-formula con $f'(\alpha) = 4\alpha^3 + 2b\alpha$, il prodotto degli $f'(\alpha_i)$ è $16d$ volte $\prod(2\alpha_i^2 + b)$. I numeri $2\alpha^2 + b$ sono $\pm\sqrt{b^2 - 4d}$, ciascuno due volte, per cui quel prodotto è $(b^2 - 4d)^2$ e $\Delta = 16d(b^2 - 4d)^2$.

Se $d$ è un quadrato, $R$ ha tre radici in $\mathbb{Q}$, quindi $G = V_4$. Altrimenti $R$ ha l'unica radice $t = b$, e $t^2 - 4d = b^2 - 4d$, $a^2 - 4(b - t) = 0$. Ora $b^2 - 4d$ non è un quadrato, perché altrimenti $f$ si scomporrebbe nel prodotto di due polinomi di secondo grado in $x^2$, e non è 0, poiché $f$ ha radici distinte. Quindi è buono esattamente quando $(b^2 - 4d)\Delta = 16d(b^2 - 4d)^3$ è un quadrato, cioè quando $d(b^2 - 4d)$ è un quadrato. Allora $G = C_4$, e altrimenti $G = D_4$, per la @prop:cgal-c4-d4.
:::

::: solution exr:cgal-trinomial
Per una radice $\alpha$, $\alpha f'(\alpha) = n\alpha^n + a\alpha = n(-a\alpha - b) + a\alpha = -(n - 1)a\alpha - nb$. Supponiamo dapprima che $ab \neq 0$ e poniamo $c = (n - 1)a$. Allora
$$ \prod_i \alpha_if'(\alpha_i) = \prod_i(-c\alpha_i - nb) = c^n\prod_i\Big(-\frac{nb}{c} - \alpha_i\Big) = c^nf\Big(-\frac{nb}{c}\Big) . $$
Sviluppando il prodotto, $c^nf(-nb/c) = (-1)^nn^nb^n - nbac^{n-1} + bc^n = (-1)^nn^nb^n - b(n - 1)^{n-1}a^n$. Inoltre $\prod\alpha_i = (-1)^nb$. Dividendo,
$$ \prod_i f'(\alpha_i) = n^nb^{n-1} + (-1)^{n-1}(n - 1)^{n-1}a^n , $$
e la @prop:cgal-cubic-formula dà la formula. Entrambi i membri sono polinomi in $a$ e $b$ che coincidono ogni volta che $ab \neq 0$, quindi coincidono ovunque.

Per $n = 2$ la formula dà $-(4b - a^2) = a^2 - 4b$. Per $n = 3$ dà $-(27b^2 + 4a^3)$, la formula $-4p^3 - 27q^2$ con $p = a$, $q = b$.
:::

::: solution exr:cgal-sn-every-n
1. Il coefficiente direttore è $-15 + 10 + 6 = 1$. Modulo 2, $-15 \equiv 1$ e $10 \equiv 6 \equiv 0$, quindi $f \equiv f_2$. Allo stesso modo $f \equiv f_3 \pmod 3$ e $f \equiv f_5 \pmod 5$. I polinomi irriducibili di ogni grado esistono su ogni $\mathbb{F}_p$ per il @thm:ffld-factor-xq, quindi esistono $f_2, f_3, f_5$. Per $f_5$, scriviamo $n - 2$ come un numero dispari oppure come $1 + (n - 3)$ e scegliamo fattori distinti.
2. Ciascuno tra $f_2, f_3, f_5$ ha fattori irriducibili distinti modulo il proprio primo, quindi ha radici distinte lì, e $p \nmid \Delta(f)$ per $p = 2, 3, 5$. Modulo 2 lo schema è $n$, quindi $f$ è irriducibile e $G$ contiene un $n$-ciclo. Dunque $G$ è transitivo. Modulo 3 lo schema è $1\,(n - 1)$, che dà un $(n - 1)$-ciclo. Modulo 5 lo schema è $2$ più parti dispari, che dà una $\sigma$ con un 2-ciclo e cicli dispari. Se $m$ è il minimo comune multiplo delle parti dispari, allora $\sigma^m$ è una trasposizione.
3. L'$(n - 1)$-ciclo fissa un punto $i$ e permuta gli altri in un unico ciclo. Quindi lo stabilizzatore di $i$ è transitivo sugli altri punti e, insieme alla transitività di $G$, questo rende $G$ transitivo sulle coppie ordinate di punti distinti. Coniugando la trasposizione $(jk)$ con un elemento che manda $j, k$ in qualsiasi $j', k'$ si ottiene $(j'k')$. Quindi $G$ contiene ogni trasposizione e $G = S_n$ per la @prop:alt-transpositions-generate.
:::

::: solution exr:cgal-q8
1. Sia $N$ la norma da $K$ a $\mathbb{Q}(\sqrt 3)$, il prodotto di un elemento con la sua immagine tramite $s$. Allora $N(u) = (2 + \sqrt 2)(2 - \sqrt 2)(3 + \sqrt 3)^2 = 2(3 + \sqrt 3)^2$. Se $u = w^2$ con $w \in K$, allora $N(u) = N(w)^2$ è un quadrato in $\mathbb{Q}(\sqrt 3)$. Allora $2$ sarebbe un quadrato in $\mathbb{Q}(\sqrt 3)$, il che è falso. Quindi $x^2 - u$ è irriducibile su $K$, e $[L : \mathbb{Q}] = 8$.
2. Sia $t$ l'applicazione che cambia il segno di $\sqrt 3$. Allora $u\,s(u) = 2(3 + \sqrt 3)^2$, $u\,t(u) = 6(2 + \sqrt 2)^2$ e $u\,st(u) = 12$. Quindi
$$ s(u) = \Big(\frac{\sqrt 2(3 + \sqrt 3)}{a}\Big)^2, \quad t(u) = \Big(\frac{\sqrt 6(2 + \sqrt 2)}{a}\Big)^2, \quad st(u) = \Big(\frac{2\sqrt 3}{a}\Big)^2 . $$
Il polinomio minimo di $a$ su $\mathbb{Q}$ ha come radici $\pm\sqrt{u}$ e le radici quadrate dei coniugati di $u$. Tutte appartengono a $L$, e $L = \mathbb{Q}(a)$ poiché $K \subseteq \mathbb{Q}(a)$ per motivi di grado. Quindi $L$ è un campo di spezzamento, e $L/\mathbb{Q}$ è di Galois.
3. Un elemento $\rho$ che si restringe a $s$ su $K$ manda $a$ in una radice quadrata di $s(u)$, quindi $\rho(a) = \varepsilon\sqrt 2(3 + \sqrt 3)/a$ con $\varepsilon = \pm 1$. Allora
$$ \rho^2(a) = \frac{\varepsilon\rho(\sqrt 2)(3 + \sqrt 3)}{\rho(a)} = \frac{-\varepsilon\sqrt 2(3 + \sqrt 3)\,a}{\varepsilon\sqrt 2(3 + \sqrt 3)} = -a . $$
Lo stesso calcolo funziona per $t$ e $st$, poiché $t$ e $st$ cambiano il segno di $\sqrt 6$ e $\sqrt 3$ nelle formule. Quindi i sei elementi che spostano $K$ hanno tutti quadrato $z\colon a \mapsto -a$, che fissa $K$. Il gruppo ha ordine 8, e il suo unico elemento di ordine 2 è $z$. Non è ciclico, poiché ha sei elementi di ordine 4 e nessuno di ordine 8. I gruppi di ordine 8 con un solo elemento di ordine 2 sono $C_8$ e $Q_8$, quindi il gruppo è $Q_8$.
:::

::: solution exr:cgal-stickelberger
Poiché $p \nmid \Delta(f)$, la riduzione $\bar f$ ha radici distinte in un campo di spezzamento $\bar L$ su $\mathbb{F}_p$. Il gruppo $\operatorname{Gal}(\bar L/\mathbb{F}_p)$ è generato da $x \mapsto x^p$ (@thm:ffld-galois-cyclic). Questa applicazione permuta le radici di ogni fattore irriducibile di grado $k$ in un unico $k$-ciclo, quindi il suo segno è $(-1)^{n-r}$. La dimostrazione del @thm:cgal-discriminant-square mostra che $\bar\delta$ è fissato da un elemento esattamente quando l'elemento è pari, poiché $\bar\delta \neq -\bar\delta$. Quindi $\Delta(f) \bmod p = \bar\delta^2$ è un quadrato in $\mathbb{F}_p$ esattamente quando $\bar\delta \in \mathbb{F}_p$, esattamente quando $n - r$ è pari.

Per $x^3 - 2$ si ha $\Delta = -108$. Modulo 5, $-108 \equiv 2$, che non è un quadrato, e $x^3 - 2 = (x + 2)(x^2 - 2x - 1)$ ha $r = 2$, quindi $n - r = 1$ è dispari. Modulo 7, $-108 \equiv 4 = 2^2$ e $x^3 - 2$ è irriducibile, quindi $r = 1$ e $n - r = 2$ è pari.
:::

::: solution exr:cgal-frobenius-divisions
1. Se $\tau = g\sigma g^{-1}$, allora $\langle\tau\rangle = g\langle\sigma\rangle g^{-1}$, quindi elementi coniugati appartengono a una stessa divisione. Una divisione è quindi unione di classi. Se $\langle\sigma\rangle = g\langle\tau\rangle g^{-1}$, allora $\sigma = g\tau^kg^{-1}$ con $k$ primo rispetto all'ordine di $\tau$. Ogni ciclo di $\tau$ ha una lunghezza $\ell$ che divide tale ordine, quindi $\tau^k$ sposta gli stessi punti in cicli di lunghezza $\ell$. Così $\tau^k$ e $\sigma$ hanno lo stesso tipo di cicli di $\tau$.
2. In $S_n$ due permutazioni con lo stesso tipo di cicli sono coniugate (@thm:alt-conjugacy). Per il punto 1, $\sigma$ ha lo stesso tipo di cicli di $\tau$, quindi $\sigma$ e $\tau$ sono coniugate.
3. Il gruppo $C_5 = \langle\sigma\rangle$ è abeliano, quindi ha cinque classi, una per elemento. Le sue divisioni sono $\{1\}$ e $\{\sigma, \sigma^2, \sigma^3, \sigma^4\}$, poiché tutti e quattro generano lo stesso sottogruppo. Il teorema di Frobenius dà le densità $1/5$ e $4/5$, e quindi le quote dei tipi $1^5$ e $5$. Il teorema di Chebotarev assegna la densità $1/5$ a ciascun $\sigma^k$ separatamente, distinguendo così le quattro classi della seconda divisione.
:::

::: solution exr:cgal-hilbert-x5-x-t
1. Modulo 2, $x^5 - x - 1 = (x^2 + x + 1)(x^3 + x^2 + 1)$, con entrambi i fattori irriducibili, poiché nessuno dei due ha una radice in $\mathbb{F}_2$. Modulo 3 è irriducibile. Né 2 né 3 dividono $2869$. Quindi $f_1$ è irriducibile su $\mathbb{Q}$ e per il @thm:cgal-dedekind $G$ contiene un 5-ciclo e un elemento $\sigma$ di tipo $2\,3$. Allora $\sigma^3$ è una trasposizione. Un 5-ciclo e una trasposizione generano $S_5$, come nell'@ex:cgal-quintic-s5. Quindi $G = S_5$.
2. $f_0 = x(x^4 - 1)$ e $f_{30}(2) = 32 - 2 - 30 = 0$, quindi $f_{30} = (x - 2)(x^4 + 2x^3 + 4x^2 + 8x + 15)$. Entrambi sono riducibili, quindi i loro gruppi non sono transitivi e non sono $S_5$.
:::
