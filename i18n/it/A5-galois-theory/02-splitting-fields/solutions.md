---
title: Soluzioni
source: content/A5-galois-theory/02-splitting-fields/solutions.md
source_hash: "38ba67da"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:splf-roots
1. Su $\mathbb{F}_2$, $x^2 + 1 = (x + 1)^2$, quindi si spezza. Su $\mathbb{F}_3$ assume i valori $1, 2, 2$ in $0, 1, 2$, quindi non ha radici e non si spezza. Su $\mathbb{F}_5$, $2^2 = 4 = -1$, quindi $x^2 + 1 = (x - 2)(x - 3)$ si spezza.
2. Su $\mathbb{Q}$: $(x^2 - 2)(x^2 + 2)$. Su $\mathbb{Q}(\sqrt 2)$: $(x - \sqrt 2)(x + \sqrt 2)(x^2 + 2)$. Su $\mathbb{Q}(\sqrt 2, i)$: $(x - \sqrt 2)(x + \sqrt 2)(x - i\sqrt 2)(x + i\sqrt 2)$. Si spezza solo sull'ultimo campo.
3. Se $f = ax^2 + bx + c$, la somma delle radici è $-b/a$, quindi l'altra radice è $-b/a - \alpha$.
:::

::: answer chk:splf-kronecker
1. In caratteristica 2 l'elevamento al quadrato rispetta le somme, quindi $(\beta^2)^3 + \beta^2 + 1 = (\beta^3 + \beta + 1)^2 = 0$.
2. I fattori irriducibili sono $x^2 - 2$ e $x^3 - 2$, quindi il primo passo ha grado 2 oppure 3.
3. Qualsiasi prodotto di quattro fattori lineari, come $(x - 1)(x - 2)(x - 3)(x - 4)$.
:::

::: answer chk:splf-splitting
1. $x^4 - 5x^2 + 6 = (x^2 - 2)(x^2 - 3)$, con campo di spezzamento $\mathbb{Q}(\sqrt 2, \sqrt 3)$ di grado 4.
2. $x^3 - 1 = (x - 1)(x^2 + x + 1)$ ha campo di spezzamento $\mathbb{Q}(\omega)$, e $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$ ha $\mathbb{Q}(i)$. Entrambi hanno grado 2.
3. No: $\pi$ è reale e trascendente su $\mathbb{Q}$. Sì: $a + bi$ è radice di $x^2 - 2ax + a^2 + b^2 \in \mathbb{R}[x]$.
4. $1.532^2 \approx 2.347$, e $2.347 - 2 = 0.347$.
:::

::: answer chk:splf-extend
1. Quattro, una per ogni radice complessa di $x^4 - 2$. Due di esse hanno immagine in $\mathbb{R}$, quelle che mandano $\sqrt[4]{2}$ in $\pm\sqrt[4]{2}$.
2. $f^\sigma = x^2 + ix - 1$.
3. Due: $\mathbb{F}_4 = \mathbb{F}_2(\alpha)$, e il polinomio minimo $x^2 + x + 1$ ha le due radici $\alpha$ e $\alpha + 1$ in $\mathbb{F}_4$.
:::

::: answer chk:splf-unique
1. $f$ si spezza su $L$, e $L = K(\alpha_1, \dots, \alpha_n) \subseteq K(\alpha)(\alpha_1, \dots, \alpha_n) \subseteq L$. Quindi $L$ è generato su $K(\alpha)$ dalle radici di $f$.
2. Due: l'identità e $\sqrt 2 \mapsto -\sqrt 2$. La limitazione $[\mathbb{Q}(\sqrt 2) : \mathbb{Q}] = 2$ è raggiunta, anche se le radici di $(x^2 - 2)^2$ non sono distinte. Radici distinte bastano per l'uguaglianza, ma non sono necessarie.
3. Due: l'identità e $\alpha \mapsto \alpha + 1$.
:::

::: answer chk:splf-automorphisms
1. L'identità e il coniugio complesso $a + bi \mapsto a - bi$.
2. $\rho^2(\theta) = \omega^2\theta$, quindi $\rho^2(\theta^2) = \omega^4\theta^2 = \omega\sqrt[3]{4}$. Inoltre $\rho(\omega\theta) = \omega^2\theta$, quindi $\kappa\rho(\omega\theta) = \kappa(\omega^2\theta) = \omega\theta$.
3. No. Manderebbe $2 = \sqrt 2 \cdot \sqrt 2$ in $2\sqrt 2 \cdot 2\sqrt 2 = 8$, ma fissa $2$.
:::

::: answer chk:splf-symmetric
1. $x^2y + xy^2 = xy(x + y) = e_1e_2$.
2. $p_1 = e_1 = 0$, $p_2 = e_1p_1 - 2e_2 = 2$, e $p_3 = e_1p_2 - e_2p_1 + 3e_3 = 3$.
3. $\operatorname{Res}(x^2 - 1, x^2 - 4) = g(1)g(-1) = (-3)(-3) = 9$.
4. No: scambiare $y$ e $z$ dà $x^2 + y^2 + z^2 - xz$.
:::

## Esercizi

::: solution exr:splf-x2-x-1
Su $\mathbb{Q}$ le radici sono $\omega$ e $\omega^2 = \bar\omega$, quindi il campo di spezzamento è $\mathbb{Q}(\omega) = \mathbb{Q}(\sqrt{-3})$, di grado 2. Su $\mathbb{F}_2$ è $\mathbb{F}_4$, di grado 2 (@ex:splf-kronecker-f2). Su $\mathbb{F}_3$, $(x - 1)^2 = x^2 - 2x + 1 = x^2 + x + 1$, poiché $-2 = 1$. Quindi il polinomio si spezza su $\mathbb{F}_3$ con la radice doppia 1.
:::

::: solution exr:splf-two-quadratics
Il campo di spezzamento di $(x^2 - 2)(x^2 - 3)$ è $\mathbb{Q}(\sqrt 2, \sqrt 3)$, di grado 4. Per $(x^2 - 2)(x^2 - 8)$ le radici sono $\pm\sqrt 2$ e $\pm 2\sqrt 2$, tutte in $\mathbb{Q}(\sqrt 2)$, quindi il grado è 2. Il secondo fattore non aggiunge nulla, perché $8 = 2 \cdot 2^2$ differisce da 2 per un quadrato.
:::

::: solution exr:splf-sum-squares
Per $x^2 + y^2 + z^2$, il termine direttore $x^2$ dà $b = (2, 0, 0)$, e $x^2 + y^2 + z^2 - e_1^2 = -2e_2$. Quindi $x^2 + y^2 + z^2 = e_1^2 - 2e_2$. Per $x^2y^2 + x^2z^2 + y^2z^2$, il termine direttore $x^2y^2$ ha $a = (2, 2, 0)$ e $b = (0, 2, 0)$. Poiché $e_2^2 = \sum x^2y^2 + 2xyz(x + y + z)$, la risposta è $e_2^2 - 2e_1e_3$.

Per $x^3 - 4x^2 + x + 6$, $e_1 = 4$ ed $e_2 = 1$, quindi la somma dei quadrati delle radici è $16 - 2 = 14$. Con le radici $-1, 2, 3$: $1 + 4 + 9 = 14$.
:::

::: solution exr:splf-aut-quadratic
Un $\mathbb{Q}$-automorfismo manda $\sqrt d$ in una radice di $x^2 - d$, quindi in $\pm\sqrt d$. Entrambe le scelte danno automorfismi per il @thm:splf-aut-bound, poiché $\mathbb{Q}(\sqrt d)$ è il campo di spezzamento di $x^2 - d$, di grado 2, con radici distinte. Sono l'identità e $a + b\sqrt d \mapsto a - b\sqrt d$. Allo stesso modo $\mathbb{F}_4$ è il campo di spezzamento di $x^2 + x + 1$ su $\mathbb{F}_2$, con le radici distinte $\alpha, \alpha + 1$, quindi $\operatorname{Aut}(\mathbb{F}_4/\mathbb{F}_2)$ ha due elementi. L'applicazione $\beta \mapsto \beta^2$ rispetta i prodotti, e le somme perché $2 = 0$. È iniettiva, quindi biettiva su un insieme finito. Manda $\alpha$ in $\alpha^2 = \alpha + 1$, quindi è l'elemento diverso dall'identità.
:::

::: solution exr:splf-x4-minus-2
1. $x^4 - 2$ è irriducibile per il criterio di Eisenstein con $p = 2$, quindi $[\mathbb{Q}(\delta) : \mathbb{Q}] = 4$. Il campo $\mathbb{Q}(\delta)$ è contenuto in $\mathbb{R}$ e $i$ non lo è, quindi $x^2 + 1$ è il polinomio minimo di $i$ su $\mathbb{Q}(\delta)$. Per la legge della torre il grado è $4 \cdot 2 = 8$.
2. Le radici di $x^4 - 2$ sono distinte, quindi $\lvert\operatorname{Aut}(L/\mathbb{Q})\rvert = 8$ per il @thm:splf-aut-bound. Ogni $\sigma$ manda $\delta$ in una radice di $x^4 - 2$ e $i$ in una radice di $x^2 + 1$, e questi valori determinano $\sigma$ (@prop:splf-roots-permuted). Ci sono $4 \cdot 2 = 8$ coppie, quindi ogni coppia si realizza.
3. Due vertici di un quadrato sono adiacenti quando il loro rapporto è $\pm i$. Se $\gamma'/\gamma = \pm i$, allora $\sigma(\gamma')/\sigma(\gamma) = \sigma(\pm i) = \pm i$. Quindi $\sigma$ manda vertici adiacenti in vertici adiacenti, e agisce come una simmetria del quadrato. Questo dà un omomorfismo iniettivo in $D_4$, un gruppo di ordine 8, quindi è un isomorfismo. La rotazione è $\delta \mapsto i\delta$, $i \mapsto i$, e il coniugio complesso è una riflessione.
:::

::: solution exr:splf-x6-minus-1
$x^6 - 1 = (x - 1)(x + 1)(x^2 + x + 1)(x^2 - x + 1)$, con le radici $\pm 1$, $\omega, \omega^2$ e $-\omega, -\omega^2$. Tutte stanno in $\mathbb{Q}(\omega)$, e il campo di spezzamento contiene $\omega$. Quindi è $\mathbb{Q}(\omega)$, di grado 2.

Per $x^6 + 3$, sia $\gamma = \sqrt[6]{3}\,e^{\pi i/6}$. Allora $\gamma^6 = 3e^{\pi i} = -3$, e $\gamma^3 = \sqrt 3\, i = \sqrt{-3}$. Quindi $\omega = (-1 + \sqrt{-3})/2$ sta in $\mathbb{Q}(\gamma)$, e così pure tutte le radici seste dell'unità $\pm 1, \pm\omega, \pm\omega^2$. Le radici di $x^6 + 3$ sono $\gamma$ moltiplicate per queste, quindi il campo di spezzamento è $\mathbb{Q}(\gamma)$. Ha grado 6, poiché $x^6 + 3$ è irriducibile per il criterio di Eisenstein con $p = 3$. Una sola radice le dà tutte e sei.
:::

::: solution exr:splf-aut-fourth-root
Sia $\delta = \sqrt[4]{2}$. Un $\mathbb{Q}$-automorfismo manda $\delta$ in una radice di $x^4 - 2$ in $\mathbb{Q}(\delta) \subset \mathbb{R}$, quindi in $\pm\delta$. Per il @thm:splf-extension con $\alpha' = -\delta$, esiste un isomorfismo $\mathbb{Q}(\delta) \to \mathbb{Q}(-\delta) = \mathbb{Q}(\delta)$ con $\delta \mapsto -\delta$. Quindi il gruppo ha ordine 2. L'automorfismo $\delta \mapsto -\delta$ manda $a + b\delta + c\delta^2 + d\delta^3$ in $a - b\delta + c\delta^2 - d\delta^3$. Quindi fissa esattamente $\mathbb{Q}(\delta^2) = \mathbb{Q}(\sqrt 2)$.
:::

::: solution exr:splf-f2-cubic
1. $x^3 + x + 1$ assume il valore 1 in 0 e in 1, quindi non ha radici in $\mathbb{F}_2$. Un polinomio di terzo grado senza radici è irriducibile, quindi $[L : \mathbb{F}_2] = 3$ e $L$ ha $2^3 = 8$ elementi. Per l'@ex:splf-kronecker-f2 le sue radici $\beta$, $\beta^2$ e $\beta^4 = \beta^2 + \beta$ sono distinte e stanno in $L$. Quindi $L$ è il campo di spezzamento.
2. $\phi$ rispetta i prodotti, e le somme perché $(a + b)^2 = a^2 + b^2$ in caratteristica 2. È iniettiva, quindi biettiva, e fissa 0 e 1. Il gruppo $L^\times$ ha ordine 7, quindi $\gamma^7 = 1$ per $\gamma \neq 0$, e $\phi^3(\gamma) = \gamma^8 = \gamma$ per ogni $\gamma$. Poiché $\phi(\beta) = \beta^2 \neq \beta$, $\phi$ ha ordine 3. Per il @thm:splf-aut-bound il gruppo ha ordine al più 3, quindi è $\{1, \phi, \phi^2\}$.
:::

::: solution exr:splf-newton-cubes
Con $p_1 = e_1$ e $p_2 = e_1^2 - 2e_2$,
$$ p_3 = e_1p_2 - e_2p_1 + 3e_3 = e_1^3 - 3e_1e_2 + 3e_3 , $$
come nell'@ex:splf-sum-cubes. Quindi
$$ p_4 = e_1p_3 - e_2p_2 + e_3p_1 - 4e_4 = e_1^4 - 4e_1^2e_2 + 4e_1e_3 + 2e_2^2 - 4e_4 . $$
Per $n = 3$ poni $e_4 = 0$.
:::

::: solution exr:splf-resultant-sextic
Un programma nel modulo `examples` lo fa:

```text
f := poly.New(-2, 0, 1)
g := symmetric.Bivariate{poly.New(-3, 0, 0, 1), poly.New(0, 0, -3), poly.New(0, 3), poly.New(-1)}
h, err := symmetric.ResultantY(f, g)
```

Stampa i coefficienti $1, -36, 12, -6, -6, 0, 1$ da $y^0$ a $y^6$, che è il test `TestResultantSum`. Per la @prop:splf-resultant-sum con $\alpha = \sqrt 2$ e $\beta = \sqrt[3]{3}$, $h$ è monico con la radice $\gamma = \sqrt 2 + \sqrt[3]{3}$. Per l'@ex:fext-sqrt2-cbrt3, $\gamma$ ha grado 6 su $\mathbb{Q}$. Il suo polinomio minimo divide $h$ e ha lo stesso grado, quindi coincide con $h$. Questo è il polinomio dell'@exr:fext-sqrt2-cbrt3-minpoly, e $h$ è irriducibile perché un polinomio minimo lo è. Il risultante ha richiesto un determinante di ordine 5 per ciascuno dei 7 valori di $y$, e nessun calcolo in $\mathbb{Q}(\sqrt 2, \sqrt[3]{3})$.
:::

::: solution exr:splf-lean-algebraic
Il teorema prende i due campi come argomenti espliciti:

```lean
example (K L : Type*) [Field K] [Field L] [Algebra K L] [FiniteDimensional K L] :
    Algebra.IsAlgebraic K L := by
  exact Algebra.IsAlgebraic.of_finite K L
```

Un campo di spezzamento è finito per la @prop:splf-degree-bound, quindi è un'estensione algebrica, come dice la @sec:splf-splitting.
:::

::: solution exr:splf-extension-count
Sia $L_k = K(\gamma_1, \dots, \gamma_k)$, quindi $L_0 = K$ e $L_r = L$. Mostriamo per induzione su $k$ che ci sono al più $[L_k : K]$ omomorfismi $L_k \to M$ che fissano $K$. Per $k = 0$ ce n'è uno. Ogni omomorfismo $\rho \colon L_k \to M$ si restringe a uno su $L_{k-1}$. Fissato $\rho_0 \colon L_{k-1} \to M$, è un isomorfismo sulla sua immagine $\rho_0(L_{k-1})$. Sia $m$ il polinomio minimo di $\gamma_k$ su $L_{k-1}$. Per il @thm:splf-extension, le estensioni di $\rho_0$ a $L_k = L_{k-1}(\gamma_k)$ corrispondono alle radici distinte di $m^{\rho_0}$ in $M$. Quindi ce ne sono al più $\deg m = [L_k : L_{k-1}]$. Dunque il numero per $L_k$ è al più $[L_{k-1} : K][L_k : L_{k-1}] = [L_k : K]$, per la legge della torre.
:::

::: solution exr:splf-uniqueness-tower
1. $f$ si spezza su $L$, e $L = K(\alpha_1, \dots, \alpha_n) \subseteq E(\alpha_1, \dots, \alpha_n) \subseteq L$.
2. L'immagine $\sigma(E)$ è un campo compreso tra $K$ e $L$, quindi per il punto 1, $L$ è un campo di spezzamento di $f$ su $E$ e su $\sigma(E)$. Poiché $f$ ha coefficienti in $K$, $f^\sigma = f$. Ora applica il @thm:splf-uniqueness all'isomorfismo $\sigma \colon E \to \sigma(E)$, con $L$ in entrambi i ruoli.
3. Qui $E = \mathbb{Q}(\sqrt[3]{2})$ e $[L : E] = 2$. Le radici di $x^3 - 2$ sono distinte, quindi il punto 3 del @thm:splf-uniqueness dà esattamente due estensioni. Nella notazione della @prop:splf-cbrt2-s3 sono $\rho$ e $\rho\kappa$.
:::

::: solution exr:splf-symmetric-induction
Per $n = 1$ ogni polinomio in $x_1$ è un polinomio in $e_1 = x_1$. Sia $n \geq 2$. Ogni parte omogenea di un polinomio simmetrico è simmetrica, quindi possiamo supporre $p$ omogeneo di grado $d$, e procedere per induzione su $d$. Il caso $d = 0$ è chiaro.

1. Una permutazione di $x_1, \dots, x_{n-1}$ fissa $p$ e si può scambiare con l'operazione di porre $x_n = 0$, quindi $\bar p$ è simmetrico. I $\bar e_k$ con $k < n$ sono i polinomi simmetrici elementari in $n - 1$ variabili, e $\bar e_n = 0$. Per induzione su $n$, $\bar p = \bar q(\bar e_1, \dots, \bar e_{n-1})$, e tenendo solo i termini di peso $d$ in $\bar q$ possiamo supporre che $\bar q(e_1, \dots, e_{n-1})$ sia omogeneo di grado $d$.
2. $r = p - \bar q(e_1, \dots, e_{n-1})$ è simmetrico e omogeneo di grado $d$, e ponendo $x_n = 0$ si ottiene $\bar p - \bar p = 0$. Quindi ogni monomio di $r$ contiene $x_n$. Poiché $r$ è simmetrico, ogni monomio contiene ogni $x_i$, quindi $r = e_n r'$. Il polinomio $r'$ è simmetrico: $e_n\,\pi r' = \pi r = r = e_n r'$, e $e_n$ non è uno divisore dello zero.
3. $r'$ è nullo oppure omogeneo di grado $d - n < d$, quindi per induzione è un polinomio negli $e_k$. Lo stesso vale per $p = \bar q(e_1, \dots, e_{n-1}) + e_n r'$.
:::

::: solution exr:splf-degree-divides
Dimostriamo per induzione su $n$ che per ogni campo $K$ e ogni $f \in K[x]$ di grado $n$, il campo di spezzamento $L$ ha $[L : K] \mid n!$. Per $n = 1$, $L = K$. Sia $n \geq 2$.

Se $f$ è irriducibile, sia $\alpha \in L$ una radice. Allora $[K(\alpha) : K] = n$, e $L$ è un campo di spezzamento su $K(\alpha)$ di $f/(x - \alpha)$, di grado $n - 1$. Per induzione $[L : K(\alpha)]$ divide $(n - 1)!$, quindi $[L : K]$ divide $n \cdot (n - 1)! = n!$.

Se $f = gh$ con $\deg g = k$ e $1 \le k < n$, sia $E \subseteq L$ il campo generato su $K$ dalle radici di $g$. È un campo di spezzamento di $g$, quindi $[E : K] \mid k!$. Inoltre $L$ è generato su $E$ dalle radici di $h$, quindi è un campo di spezzamento di $h$ su $E$, e $[L : E] \mid (n - k)!$. Quindi $[L : K]$ divide $k!\,(n - k)!$, che divide $n!$ perché il coefficiente binomiale $\binom{n}{k}$ è un intero.
:::

::: solution exr:splf-sylvester
1. Sia $\gamma = \alpha_i = \beta_j$. I polinomi $u = g/(x - \gamma)$ e $v = -f/(x - \gamma)$ hanno gradi $n - 1$ e $m - 1$, non sono entrambi nulli, e soddisfano $uf + vg = 0$. Le righe di $S$ sono i vettori dei coefficienti di $x^{n-1}f, \dots, f$ e $x^{m-1}g, \dots, g$. Quindi i coefficienti di $u$ e $v$ danno una dipendenza lineare non nulla tra le righe, e $\det S = 0$.
2. Su $\mathbb{Q}$, $\det S$ è un polinomio negli $\alpha_i$ e nei $\beta_j$ che si annulla quando $\alpha_i = \beta_j$. Quindi $\alpha_i - \beta_j$ lo divide, per il teorema del fattore nella variabile $\alpha_i$. I $mn$ fattori $\alpha_i - \beta_j$ sono irriducibili e non associati a due a due, quindi il loro prodotto divide $\det S$.
3. L'elemento di $S$ nella riga $r$ e colonna $c$ è un coefficiente di grado $c - r$ nelle radici, per le righe di $f$, e di grado $c - (r - n)$ per le righe di $g$. Quindi ogni prodotto nello sviluppo di $\det S$ ha grado $\sum_c c - \sum_{r < n} r - \sum_{r < m} r$, che è $mn$. Il prodotto $\prod(\alpha_i - \beta_j)$ ha anch'esso grado $mn$, quindi $\det S = c\prod(\alpha_i - \beta_j)$ con $c$ costante. Quando ogni $\alpha_i = 0$, $f = x^m$, e le prime $n$ righe di $S$ sono vettori della base canonica. Allora $\det S$ è il determinante di un blocco triangolare con $b_0$ sulla diagonale, che è $b_0^m = (-1)^{mn}(\beta_1 \cdots \beta_n)^m$. Il prodotto assume lo stesso valore, ed è non nullo, quindi $c = 1$. Per $f$ e $g$ con coefficienti direttori $a$ e $b$, entrambi i membri guadagnano il fattore $a^nb^m$.
:::

::: solution exr:splf-lagrange
1. Il ciclo di ordine 3 $\alpha_1 \to \alpha_2 \to \alpha_3 \to \alpha_1$ manda $t$ in $\alpha_2 + \omega\alpha_3 + \omega^2\alpha_1 = \omega^2 t$, e $t'$ in $\omega t'$. Lo scambio tra $\alpha_2$ e $\alpha_3$ scambia $t$ e $t'$. Queste due permutazioni generano $S_3$, quindi ogni permutazione manda $t$ in $\omega^k t$ oppure $\omega^k t'$, e $t^3$ in $t^3$ oppure $t'^3$.
2. Sviluppando con $\omega + \omega^2 = -1$ si ottiene $tt' = \sum\alpha_i^2 - \sum_{i<j}\alpha_i\alpha_j = p_2 - e_2 = e_1^2 - 3e_2 = -3p$. Poiché $e_1 = 0$, $t + t' = 2\alpha_1 - \alpha_2 - \alpha_3 = 3\alpha_1$. Quindi
$$ t^3 + t'^3 = (t + t')^3 - 3tt'(t + t') = 27\alpha_1^3 + 27p\alpha_1 = 27(\alpha_1^3 + p\alpha_1) = -27q . $$
3. $t^3$ e $t'^3$ hanno somma $-27q$ e prodotto $(tt')^3 = -27p^3$. Quindi sono le radici di $z^2 + 27qz - 27p^3$, e $\alpha_1 = (t + t')/3$ con $t = \sqrt[3]{t^3}$ e $t' = -3p/t$. L'intuizione di Lagrange era che l'espressione $t^3$ assume solo due valori sotto $S_3$, quindi è radice di un'equazione di secondo grado su $K$. Il Capitolo 8 ne fa il metodo di risoluzione per radicali.
:::

::: solution exr:splf-newton-arithmetica
1. La somma è $p_m - e_1p_{m-1} + \dots + (-1)^ne_np_{m-n} = 0$, con $p_0 = n$. Per $m = n$ l'ultimo termine è $(-1)^n n\,e_n$, e per $m > n$ i termini con $e_k$, $k > n$, sono nulli. Questa è l'identità per $p_m$.
2. Se poni $x_{m+1} = \dots = x_n = 0$, trasformi ogni $e_k$ e $p_k$ nello stesso polinomio in $x_1, \dots, x_m$, e $e_k$ in 0 per $k > m$. Quindi $P$ diventa l'identità per $p_m$ in $m$ variabili, che è 0 per il punto 1 con $n = m$.
3. Sia $P \neq 0$ simmetrico di grado $m < n$, e $c\,x^a$ un termine con $c \neq 0$. Al più $m$ variabili compaiono in $x^a$. Una permutazione le porta in $x_1, \dots, x_m$, e $P$ ha il termine permutato con lo stesso coefficiente $c$. Porre $x_{m+1}, \dots, x_n$ uguali a 0 non tocca quel termine, quindi il risultato non è 0.
4. Con $e = (6, 11, 6)$ e $p_2, p_3, p_4 = 14, 36, 98$: $p_5 = 6 \cdot 98 - 11 \cdot 36 + 6 \cdot 14 = 276$ e $p_6 = 6 \cdot 276 - 11 \cdot 98 + 6 \cdot 36 = 794$. Direttamente, $1 + 32 + 243 = 276$ e $1 + 64 + 729 = 794$.
:::
