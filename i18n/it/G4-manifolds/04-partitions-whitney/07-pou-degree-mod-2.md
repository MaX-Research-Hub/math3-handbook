---
title: Il grado modulo 2 e il teorema di Brouwer
source: content/G4-manifolds/04-partitions-whitney/07-pou-degree-mod-2.md
source_hash: "3711d9d0"
translator: agent
reviewed_by: ""
---

L'applicazione $z \mapsto z^3$ della circonferenza, in notazione complessa, ricopre la circonferenza tre volte. Ogni punto ha tre controimmagini, e ogni valore regolare di un'applicazione vicina ha un numero dispari di controimmagini. Questa sezione mostra che la parità del numero di controimmagini è un invariante dell'omotopia liscia. Usa questo invariante per dimostrare che l'identità di una sfera non è omotopa a un'applicazione costante e che ogni applicazione continua di una palla chiusa in sé ha un punto fisso.

## Varietà compatte di dimensione uno

L'argomento della parità si basa su un fatto sulle curve: una curva compatta ha un numero pari di estremi.

::: proposition prop:pou-one-manifolds (Varietà compatte di dimensione 1) {lean="none: the proof is long and is left to a later pass"}
Ogni $1$-varietà liscia compatta e connessa con bordo è diffeomorfa alla circonferenza $S^1$ o all'intervallo $[0, 1]$. Quindi il bordo di ogni $1$-varietà liscia compatta con bordo ha un numero pari di punti.
:::

::: proof
Diamo uno schema in tre passi; [@milnor1965, Appendice] contiene i dettagli.

1. Si mette un prodotto scalare su ogni retta tangente, dipendente in modo liscio dal punto, mediante una partizione dell'unità come nella @sec:pou-uses. Allora ogni punto ammette una parametrizzazione per lunghezza d'arco, un'applicazione $\gamma$ da un intervallo con $\lVert \gamma' \rVert = 1$ che è un diffeomorfismo su un insieme aperto.
2. Due parametrizzazioni per lunghezza d'arco le cui immagini si incontrano possono essere confrontate. Nei parametri, l'insieme dove coincidono è formato da uno o due intervalli, e su ognuno i parametri differiscono per una traslazione o una riflessione. Se è un solo intervallo, le due parametrizzazioni si uniscono in una sola su un intervallo più lungo. Se sono due intervalli, l'unione delle immagini è una circonferenza.
3. Si prende una parametrizzazione per lunghezza d'arco che non può essere estesa. Se non compare una circonferenza, la sua lunghezza è finita per compattezza, e ognuno dei suoi due estremi converge a un punto di bordo della varietà. Quindi la varietà è un arco, con due punti di bordo.

La seconda affermazione segue, poiché una varietà compatta ha un numero finito di componenti, e ognuna ha $0$ oppure $2$ punti di bordo.
:::

## Contare le controimmagini

D'ora in poi $M$ e $N$ sono varietà lisce della stessa dimensione $n$, con $M$ compatta e senza bordo, e $F \colon M \to N$ è liscia.

::: lemma lem:pou-stack (La pila di fogli) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
Sia $y$ un valore regolare di $F$. Allora $F^{-1}(y)$ è finito, diciamo $\{ p_1, \dots, p_k \}$, e $y$ ha un intorno aperto $V$ tale che $F^{-1}(V)$ è l'unione disgiunta di insiemi aperti $U_1, \dots, U_k$, ognuno mandato da $F$ in modo diffeomorfo su $V$. In particolare ogni punto di $V$ è un valore regolare con esattamente $k$ controimmagini.
:::

::: proof
In ogni $p \in F^{-1}(y)$ il differenziale $dF_p$ è suriettivo, quindi è un isomorfismo tra spazi di dimensione $n$. Per il teorema della funzione inversa (@thm:tgt-inverse-function), $F$ manda un intorno aperto di $p$ in modo diffeomorfo su un intorno aperto di $y$. In particolare $p$ è l'unico punto di $F^{-1}(y)$ vicino a $p$. Quindi $F^{-1}(y)$ è un sottoinsieme chiuso dello spazio compatto $M$ i cui punti sono isolati, ed è finito. Si prendano questi intorni $U'_i$ dei $p_i$, a due a due disgiunti, mandati su $V_i$. L'insieme $F(M \setminus \bigcup_i U'_i)$ è compatto e non contiene $y$. Sia $V$ l'intersezione dei $V_i$ con il complementare di questo insieme compatto, e $U_i = U'_i \cap F^{-1}(V)$.
:::

Quindi il numero $\# F^{-1}(y)$ è localmente costante sui valori regolari. Può cambiare in un valore critico. Per l'altezza $(x, y) \mapsto y$ della circonferenza $S^1$, il numero di controimmagini è $2$ tra i valori critici $\pm 1$ e $0$ fuori di essi. Quindi salta di $2$ in ogni valore critico. La parità non cambia, e il lemma seguente spiega perché.

::: lemma lem:pou-homotopy-count (Invarianza omotopica della parità) {lean="none: the proof needs the classification of compact 1-manifolds, which this library has not stated yet"}
Siano $F, G \colon M \to N$ omotope in modo liscio, e sia $y$ un valore regolare di tutte e due. Allora $\# F^{-1}(y) \equiv \# G^{-1}(y) \pmod 2$.
:::

::: proof
Si prenda un'omotopia liscia $H \colon M \times \mathbb{R} \to N$ da $F$ a $G$ che coincide con $F$ per $t \le 1/3$ e con $G$ per $t \ge 2/3$, come nella @sec:pou-transversality. Per il @lem:pou-stack, $y$ ha un intorno $V$ di valori regolari di $F$ e $G$ su cui tutti e due i conteggi sono costanti. Per il @thm:pou-sard, $V$ contiene un valore regolare $z$ di $H$. Quindi si può sostituire $y$ con $z$, e supporre che $y$ sia un valore regolare anche di $H$.

Allora $H^{-1}(y)$ è una sottovarietà regolare di $M \times \mathbb{R}$ di dimensione $1$ (@thm:sie-regular-level-set), e un insieme chiuso. Per $t < 1/3$ è l'insieme $F^{-1}(y) \times (-\infty, 1/3)$, unione finita di rette verticali, e per $t > 2/3$ è $G^{-1}(y) \times (2/3, \infty)$. Quindi la parte $W = H^{-1}(y) \cap \big( M \times [0, 1] \big)$ è una $1$-varietà compatta con bordo, e il suo bordo è
$$ \partial W = \big( F^{-1}(y) \times \{ 0 \} \big) \cup \big( G^{-1}(y) \times \{ 1 \} \big) . $$
Per la @prop:pou-one-manifolds questo insieme ha un numero pari di punti.
:::

La dimostrazione accoppia le controimmagini: ogni arco di $W$ ne unisce due, due in basso, due in alto, oppure una a ogni estremo. Il conteggio cambia di $2$ in corrispondenza degli archi che tornano indietro.

Per confrontare due valori regolari di un'applicazione se ne sposta uno nell'altro mediante un diffeomorfismo.

::: lemma lem:pou-homogeneity (Omogeneità) {lean="none: this library has not stated it yet"}
Sia $N$ una varietà liscia connessa e $y, z \in N$. Esiste un diffeomorfismo $\phi \colon N \to N$ omotopo in modo liscio all'identità, con $\phi(y) = z$.
:::

::: proof
Diciamo che $y$ e $z$ sono in relazione quando esiste un $\phi$ di questo tipo. Questa è una relazione di equivalenza, per composizione e inversi dei diffeomorfismi. Si mostra che ogni classe è aperta; allora ogni classe è anche chiusa, come complementare delle altre classi, e c'è una sola classe poiché $N$ è connessa.

Sia $y \in N$, e si prenda una carta centrata in $y$ la cui immagine contiene la palla $B_3$. Sia $\beta = b_{1,2}$ la gobba dell'@eq:pou-bump-rn, e $L$ una costante che maggiora $\lVert \nabla \beta \rVert$. Per $\lVert \mathbf{v} \rVert < \min(1, 1/L)$ e $s \in [0, 1]$, poni $\phi_s(\mathbf{x}) = \mathbf{x} + s \beta(\mathbf{x}) \mathbf{v}$. Allora $\phi_s$ è l'identità fuori da $B_2$, e $\phi_1(\mathbf{0}) = \mathbf{v}$.

Ogni $\phi_s$ è iniettiva: se $\phi_s(\mathbf{x}) = \phi_s(\mathbf{x}')$, allora $\lVert \mathbf{x} - \mathbf{x}' \rVert = s \lvert \beta(\mathbf{x}) - \beta(\mathbf{x}') \rvert \lVert \mathbf{v} \rVert \le L \lVert \mathbf{v} \rVert \lVert \mathbf{x} - \mathbf{x}' \rVert$, il che impone $\mathbf{x} = \mathbf{x}'$. Il suo determinante jacobiano è $1 + s \nabla\beta(\mathbf{x}) \cdot \mathbf{v} > 0$, quindi è un diffeomorfismo locale. Manda $B_2$ in $B_2$, poiché $\beta(\mathbf{x}) \le L(2 - \lVert \mathbf{x} \rVert)$, e l'immagine di $B_2$ è aperta e chiusa nell'insieme connesso $B_2$. Quindi $\phi_s$ è un diffeomorfismo di $\mathbb{R}^n$. Trasportata su $N$ mediante la carta ed estesa con l'identità, $\phi_1$ è un diffeomorfismo di $N$ che sposta $y$ nel punto di coordinate $\mathbf{v}$. L'applicazione $(p, t) \mapsto \phi_{h(t)}(p)$, con il gradino $h$ dell'@eq:pou-step, è un'omotopia liscia dall'identità a $\phi_1$. Quindi tutti i punti vicini a $y$ sono in relazione con $y$.
:::

## Il grado modulo 2

::: theorem thm:pou-mod2-degree (Il grado modulo 2 è ben definito) {lean="none: the proof needs Sard's theorem for manifolds, which Mathlib does not have"}
Sia $M$ una $n$-varietà liscia compatta senza bordo, $N$ una $n$-varietà liscia connessa, e $F \colon M \to N$ liscia. Allora la parità di $\# F^{-1}(y)$ è la stessa per tutti i valori regolari $y$ di $F$. Se $G$ è omotopa in modo liscio a $F$, allora $G$ dà la stessa parità.
:::

::: proof
Siano $y$ e $z$ valori regolari di $F$. Si prenda $\phi$ come nel @lem:pou-homogeneity con $\phi(y) = z$. Se $K$ è un'omotopia liscia dall'identità di $N$ a $\phi$, allora $(p, t) \mapsto K\big( F(p), t \big)$ è un'omotopia liscia da $F$ a $\phi \circ F$. La controimmagine di $z$ con $\phi \circ F$ è $F^{-1}(y)$, e $z$ è un valore regolare di $\phi \circ F$, poiché $\phi$ è un diffeomorfismo. Per il @lem:pou-homotopy-count applicato a $F$ e $\phi \circ F$ nel valore $z$,
$$ \# F^{-1}(z) \equiv \# (\phi \circ F)^{-1}(z) = \# F^{-1}(y) \pmod 2 . $$
Per la seconda affermazione, si prenda un valore $y$ che sia regolare sia per $F$ sia per $G$; esiste per il @thm:pou-sard, poiché l'unione di due insiemi di misura nulla ha misura nulla. Allora il @lem:pou-homotopy-count si applica.
:::

::: definition def:pou-mod2-degree (Grado modulo 2) {lean="none: this library has no degree modulo 2 yet"}
Nella situazione del @thm:pou-mod2-degree, il **grado modulo 2** di $F$ è il numero $\deg_2 F \in \{ 0, 1 \}$ con $\deg_2 F \equiv \# F^{-1}(y) \pmod 2$ per ogni valore regolare $y$ di $F$.
:::

Alcuni esempi, con $n \ge 1$:

1. L'identità di $M$, con $M$ compatta e connessa, ha $\deg_2 = 1$: ogni punto è un valore regolare con una controimmagine.
2. Un'applicazione costante $F = c$ ha $\deg_2 F = 0$: ogni punto $y \ne c$ è un valore regolare senza controimmagini.
3. L'applicazione $z \mapsto z^k$ di $S^1$ ha $\deg_2 = k \bmod 2$: ogni punto ha $\lvert k \rvert$ controimmagini, tutte regolari per $k \ne 0$.
4. L'applicazione quoziente $S^2 \to \mathbb{R}P^2$ ha $\deg_2 = 0$: ogni punto ha due controimmagini.

Per gli esempi 1 e 2, l'identità di una varietà compatta e connessa di dimensione positiva non è omotopa in modo liscio a un'applicazione costante.

Per un'applicazione $F \colon S^1 \to S^1$ il conteggio può essere raffinato. In un punto regolare $p$, il differenziale $dF_p$ conserva oppure inverte il verso della circonferenza; si conta $+1$ o $-1$ rispettivamente. Il conteggio con segno di $F^{-1}(y)$ non dipende dal valore regolare $y$, ed è il grado intero, il numero di volte che $F$ avvolge la circonferenza su se stessa. Il Capitolo 10 lo definisce per applicazioni di varietà orientabili di qualsiasi dimensione. La @fig:pou-degree mostra un'applicazione di grado $1$ con pieghe.

::: figure fig:pou-degree {fig=g4-pou-degree width=1.0}
Un'applicazione $F \colon S^1 \to S^1$ di grado $1$ che si piega due volte, disegnata come l'angolo $F(\theta) = \theta + 1.6 \sin 2\theta$ per $\theta \in [0, 2\pi]$. I valori di $F$ restano in $[0, 2\pi]$. (a) Il grafico con le rette orizzontali di due valori regolari $y_1 = 3$ e $y_2 = 1.5$. Le controimmagini sono segnate, piene dove $F$ cresce e vuote dove decresce. (b) Le stesse controimmagini sulla circonferenza del dominio, con i segni di $F'$: $y_1$ ha $1$ controimmagine e $y_2$ ne ha $3$, tutte e due dispari, e tutti e due i conteggi con segno sono $1$.
:::

::: algorithm alg:pou-degree (Il grado di un'applicazione della circonferenza)
In ingresso: un'applicazione liscia $F$ di $S^1$ data in termini di angoli, un valore $y$, e un numero $m$ di punti campione.

1. Per $i = 0, \dots, m$ poni $\theta_i = 2\pi i/m$ e $d_i = F(\theta_i) - y$, ridotto all'intervallo $(-\pi, \pi]$.
2. Per ogni $i < m$ con $d_i$ e $d_{i+1}$ di segno opposto e $\lvert d_{i+1} - d_i \rvert < \pi$, conta una controimmagine in $[\theta_i, \theta_{i+1}]$, con segno $+1$ se $d_{i+1} > d_i$ e $-1$ altrimenti.
3. Riporta il numero di controimmagini e la somma dei segni.

In uscita: il numero $\# F^{-1}(y)$, la sua parità $\deg_2 F$, e il grado intero.
:::

La condizione $\lvert d_{i+1} - d_i \rvert < \pi$ evita il salto della differenza ridotta da $\pi$ a $-\pi$, che non è una controimmagine. Per $m$ abbastanza grande, ogni controimmagine di un valore regolare è contata una volta. Il pacchetto `examples/G4/whitney` esegue l'algoritmo sull'applicazione della @fig:pou-degree, per molti valori $y$, e il suo test verifica che i conteggi siano dispari e che i conteggi con segno siano tutti $1$.

```go file=examples/G4/whitney/degree.go region=degree
// Reduce returns the angle x reduced to the interval (-pi, pi].
func Reduce(x float64) float64 {
    x = math.Mod(x+math.Pi, 2*math.Pi)
    if x <= 0 {
        x += 2 * math.Pi
    }
    return x - math.Pi
}

// Count counts the preimages of the value y under a map f of the circle, given on angles, from m samples. A
// preimage is a sign change of d(t) = f(t) - y reduced to (-pi, pi], with no jump across pi. It returns the number
// of preimages and the sum of their signs, +1 where f increases and -1 where it decreases.
func Count(f func(float64) float64, y float64, m int) (count, signed int) {
    prev := Reduce(f(0) - y)
    for i := 1; i <= m; i++ {
        t := 2 * math.Pi * float64(i) / float64(m)
        d := Reduce(f(t) - y)
        if math.Abs(d-prev) < math.Pi && ((prev < 0 && d >= 0) || (prev >= 0 && d < 0)) {
            count++
            if d > prev {
                signed++
            } else {
                signed--
            }
        }
        prev = d
    }
    return count, signed
}

// Folded is the map of the circle with the lift F(t) = t + 1.6 sin 2t, of degree 1 with two folds.
func Folded(t float64) float64 { return t + 1.6*math.Sin(2*t) }

// Power returns the map z -> z^k of the circle, on angles t -> kt.
func Power(k int) func(float64) float64 {
    return func(t float64) float64 { return float64(k) * t }
}
```

## Ritrazioni e teorema di Brouwer

Sia $\bar{B}^n$ la palla unitaria chiusa di $\mathbb{R}^n$, una varietà liscia con bordo $S^{n-1}$ (@ex:smf-closed-ball). Un'applicazione su $\bar{B}^n$ è liscia quando si estende a un'applicazione liscia in un intorno di ogni punto, come nel Capitolo 1.

::: proposition prop:pou-no-retraction (Non c'è una ritrazione della palla sulla sfera) {lean="none: the proof needs the theorem that the degree modulo 2 is well defined, which this library has not stated yet"}
Non esiste un'applicazione liscia $r \colon \bar{B}^n \to S^{n-1}$ con $r(\mathbf{x}) = \mathbf{x}$ per ogni $\mathbf{x} \in S^{n-1}$.
:::

Un'applicazione di uno spazio su un sottoinsieme che fissa ogni punto del sottoinsieme è una **ritrazione**. La proposizione afferma che la sfera non è un retratto liscio della palla.

::: proof
Per $n = 1$ la palla $[-1, 1]$ è connessa e $S^0 = \{ \pm 1 \}$ non lo è, quindi non esiste nemmeno un'applicazione continua della palla su $S^0$. Sia $n \ge 2$, e supponi che $r$ esista. Sia
$$ H(\mathbf{x}, t) = r\big( h(t) \mathbf{x} \big) , \qquad \mathbf{x} \in S^{n-1}, \ t \in \mathbb{R} , $$
con il gradino $h$ dell'@eq:pou-step. È liscia, poiché $h(t)\mathbf{x}$ appartiene alla palla e $r$ è liscia lì. $H(\mathbf{x}, 0) = r(\mathbf{0})$ è costante, e $H(\mathbf{x}, 1) = r(\mathbf{x}) = \mathbf{x}$. Quindi l'identità di $S^{n-1}$ è omotopa in modo liscio a un'applicazione costante. Ma $\deg_2$ dell'identità è $1$ e $\deg_2$ di un'applicazione costante è $0$, per il @thm:pou-mod2-degree, poiché $S^{n-1}$ è compatta, connessa e di dimensione $n - 1 \ge 1$.
:::

::: theorem thm:pou-brouwer (Teorema del punto fisso di Brouwer) {lean="none: Mathlib has no Brouwer fixed point theorem"}
Ogni applicazione continua $f \colon \bar{B}^n \to \bar{B}^n$ ha un punto fisso.
:::

Questo è il **teorema del punto fisso di Brouwer** [@brouwer1911]. La dimostrazione trasforma un'applicazione senza punti fissi in una ritrazione, come nella @fig:pou-retraction.

::: figure fig:pou-retraction {fig=g4-pou-retraction width=0.6}
La ritrazione della dimostrazione del @thm:pou-brouwer. Se $g(\mathbf{x}) \ne \mathbf{x}$ per ogni $\mathbf{x}$, il raggio da $g(\mathbf{x})$ per $\mathbf{x}$ incontra la circonferenza in un punto $r(\mathbf{x})$. Sono disegnati tre punti $\mathbf{x}$ con i loro raggi; un punto $\mathbf{x}$ sulla circonferenza è la propria immagine $r(\mathbf{x})$.
:::

::: proof
Sia dapprima $g \colon \bar{B}^n \to \bar{B}^n$ liscia, e supponi che $g(\mathbf{x}) \ne \mathbf{x}$ per ogni $\mathbf{x}$. Sia $\mathbf{u} = \mathbf{x} - g(\mathbf{x})$, e sia $r(\mathbf{x}) = \mathbf{x} + t \mathbf{u}$, dove $t \ge 0$ risolve $\lVert \mathbf{x} + t\mathbf{u} \rVert^2 = 1$:
$$ t(\mathbf{x}) = \frac{-\mathbf{x} \cdot \mathbf{u} + \sqrt{(\mathbf{x} \cdot \mathbf{u})^2 + \lVert \mathbf{u} \rVert^2 \big( 1 - \lVert \mathbf{x} \rVert^2 \big)}}{\lVert \mathbf{u} \rVert^2} . $$
Il termine sotto la radice è positivo su $\bar{B}^n$. Potrebbe annullarsi solo dove $\lVert \mathbf{x} \rVert = 1$ e $\mathbf{x} \cdot \mathbf{u} = 0$, cioè $\mathbf{x} \cdot g(\mathbf{x}) = 1$; con $\lVert g(\mathbf{x}) \rVert \le 1$ questo impone $g(\mathbf{x}) = \mathbf{x}$. Quindi $r$ è liscia, per la formula, in un intorno di $\bar{B}^n$. Per $\lVert \mathbf{x} \rVert = 1$ si ha $\mathbf{x} \cdot \mathbf{u} = 1 - \mathbf{x} \cdot g(\mathbf{x}) \ge 0$, quindi $t(\mathbf{x}) = 0$ e $r(\mathbf{x}) = \mathbf{x}$. Questo contraddice la @prop:pou-no-retraction. Quindi ogni $g$ liscia ha un punto fisso.

Ora sia $f$ continua senza punti fissi. La funzione $\lVert f(\mathbf{x}) - \mathbf{x} \rVert$ è continua e positiva sul compatto $\bar{B}^n$, quindi è almeno un certo $\varepsilon \in (0, 1)$. Per il teorema di Stone-Weierstrass (@thm:sw-stone-weierstrass) esiste un'applicazione $P$ a componenti polinomiali con $\lVert P - f \rVert < \varepsilon/3$ su $\bar{B}^n$. Allora $g = P/(1 + \varepsilon/3)$ è liscia, manda $\bar{B}^n$ in $\bar{B}^n$, e soddisfa $\lVert g - f \rVert < 2\varepsilon/3$. Quindi $\lVert g(\mathbf{x}) - \mathbf{x} \rVert > \varepsilon/3$ per ogni $\mathbf{x}$, in contraddizione con la prima parte.
:::

Lo stesso argomento con il teorema di approssimazione di Whitney (@prop:pou-approximation) dà la forma continua della @prop:pou-no-retraction, e la forma continua degli esempi 1 e 2.

::: corollary cor:pou-sphere-identity (L'identità di una sfera) {lean="none: the proof needs the theorem that the degree modulo 2 is well defined, which this library has not stated yet"}
Per $n \ge 1$, l'applicazione identità di $S^n$ non è omotopa a un'applicazione costante.
:::

::: proof
Per la @prop:pou-approximation, parte 2, un'omotopia tra le due applicazioni lisce darebbe un'omotopia liscia. Allora avrebbero lo stesso grado modulo $2$, ma l'identità ha $\deg_2 = 1$ e un'applicazione costante ha $\deg_2 = 0$.
:::

::: check chk:pou-degree-mod-2
1. Calcola $\deg_2$ dell'applicazione antipodale $\mathbf{x} \mapsto -\mathbf{x}$ di $S^n$.
2. Trova tutte le controimmagini del valore $\pi$ per l'applicazione $\theta \mapsto 2\theta$ di $S^1$, e verifica che il loro numero sia pari.
3. L'applicazione $f(\mathbf{x}) = -\mathbf{x}$ di $\bar{B}^2$ ha un punto fisso? La rotazione di $\bar{B}^2$ di un angolo $\alpha$?
:::
