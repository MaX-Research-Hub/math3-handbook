---
title: I razionali come quoziente di coppie
source: content/F1-proofs/11-n-to-q/04-rationals.md
source_hash: "fb9d479f"
translator: agent
reviewed_by: ""
---

In $\mathbb{Z}$ l'equazione $2x = 1$ non ha soluzione. Si procede secondo il piano della @sec:integer-pairs. Una coppia $(a, b)$ di interi con $b \neq 0$ rappresenta la frazione $a/b$. Molte coppie rappresentano la stessa frazione: $(1, 2)$, $(2, 4)$ e $(-3, -6)$ rappresentano tutte $\frac12$. La condizione $a/b = c/d$ usa la divisione, che non abbiamo ancora, quindi la scriviamo come $ad = bc$.

## L'insieme quoziente

::: definition def:rat-pair (I razionali come classi di coppie)
Sia $\mathbb{Z}^{*}$ l'insieme degli interi diversi da 0. Su $\mathbb{Z} \times \mathbb{Z}^{*}$ poniamo $(a, b) \sim (c, d)$ se $ad = bc$. I numeri razionali sono gli elementi dell'insieme quoziente $\mathbb{Q} = (\mathbb{Z} \times \mathbb{Z}^{*})/{\sim}$. Scriviamo $\frac{a}{b}$, oppure $a/b$, per la classe di $(a, b)$.
:::

La relazione è riflessiva, poiché $ab = ba$, e simmetrica, poiché $ad = bc$ dà $cb = da$. Per la transitività, siano $ad = bc$ e $cf = de$. Moltiplichiamo la prima equazione per $f$ e usiamo la seconda:
$$ adf = bcf = bde . $$
Quindi $d(af - be) = 0$. Poiché $d \neq 0$, il punto 3 della @prop:nq-int-rules dà $af - be = 0$, cioè $(a, b) \sim (e, f)$.

Questa dimostrazione richiede $d \neq 0$, ed è il motivo della regola «non dividere per 0». Se ammettessimo la coppia $(0, 0)$, essa sarebbe in relazione con ogni coppia, poiché $0 \cdot d = 0 \cdot c$. Allora la transitività metterebbe tutte le coppie in un'unica classe, e tutte le frazioni sarebbero uguali.

La @fig:rational-lines dà un'immagine delle classi. Disegna la coppia $(a, b)$ come il punto di coordinate $(b, a)$. Due coppie sono equivalenti quando i loro punti stanno su una retta per l'origine, poiché $ad = bc$ dice che le pendenze $a/b$ e $c/d$ coincidono. Quindi un numero razionale è una retta per l'origine, diversa dalla retta verticale, che passa per un punto a coordinate intere. La classe è l'insieme dei punti a coordinate intere sulla retta, esclusa l'origine.

::: figure fig:rational-lines {fig=f1-rational-lines width=0.55}
Le coppie $(a, b)$ con $b \neq 0$, disegnate come i punti $(b, a)$. Ogni classe è l'insieme dei punti a coordinate intere su una retta per l'origine. I punti colorati $(2, 1)$, $(4, 2)$, $(-2, -1)$ e $(-4, -2)$ sono la classe $\frac12$. Le rette tratteggiate sono le classi $1$ e $-\frac23$.
:::

## Le operazioni del campo

Copiamo le regole per le frazioni dalla scuola:
$$ \frac{a}{b} + \frac{c}{d} = \frac{ad + bc}{bd}, \qquad \frac{a}{b} \cdot \frac{c}{d} = \frac{ac}{bd} . $$ {#eq:nq-rat-ops}
Il nuovo denominatore $bd$ non è 0, per il punto 3 della @prop:nq-int-rules, quindi i membri di destra sono classi di coppie in $\mathbb{Z} \times \mathbb{Z}^{*}$.

::: proposition prop:rat-pair-field-ops (Le operazioni del campo su ℚ)
1. L'addizione e la moltiplicazione dell'@eq:nq-rat-ops sono ben definite.
2. Con $0 = \frac01$ e $1 = \frac11$, le regole 1, 2 e 3 della @prop:nq-int-rules valgono in $\mathbb{Q}$.
3. Ogni $x \in \mathbb{Q}$ con $x \neq 0$ ha un inverso $x^{-1}$, con $x \cdot x^{-1} = 1$: se $x = \frac{a}{b}$, allora $a \neq 0$ e $x^{-1} = \frac{b}{a}$.
4. L'applicazione $\mathbb{Z} \to \mathbb{Q}$, $a \mapsto \frac{a}{1}$, è iniettiva e conserva somme e prodotti.
:::

::: proof
1. Cambiamo la prima coppia; per la seconda si procede allo stesso modo. Sia $(a, b) \sim (a', b')$, quindi $ab' = a'b$. Per la somma dobbiamo mostrare $(ad + bc, bd) \sim (a'd + b'c, b'd)$:
$$ (ad + bc) \, b'd = (ab') \, d^2 + bb'cd = (a'b) \, d^2 + bb'cd = (a'd + b'c) \, bd . $$
Per il prodotto dobbiamo mostrare $(ac, bd) \sim (a'c, b'd)$: $ac \cdot b'd = (ab') cd = (a'b) cd = a'c \cdot bd$.

2. Ogni regola si traduce in una regola di $\mathbb{Z}$ sui rappresentanti. Per esempio, $\frac{a}{b} + \frac{0}{1} = \frac{a \cdot 1 + b \cdot 0}{b \cdot 1} = \frac{a}{b}$, e $\frac{a}{b} + \frac{-a}{b} = \frac{ab - ba}{b^2} = \frac{0}{b^2} = \frac01$, poiché $0 \cdot 1 = b^2 \cdot 0$. Inoltre $0 \neq 1$, poiché $(0, 1) \sim (1, 1)$ richiederebbe $0 \cdot 1 = 1 \cdot 1$.

3. Se $a = 0$, allora $(a, b) \sim (0, 1)$, poiché $0 \cdot 1 = b \cdot 0$. Quindi $x \neq 0$ implica $a \neq 0$, e $(b, a)$ è una coppia in $\mathbb{Z} \times \mathbb{Z}^{*}$. Allora $\frac{a}{b} \cdot \frac{b}{a} = \frac{ab}{ba} = \frac11$, poiché $ab \cdot 1 = ba \cdot 1$.

4. Se $\frac{a}{1} = \frac{a'}{1}$, allora $a \cdot 1 = 1 \cdot a'$. Inoltre $\frac{a}{1} + \frac{a'}{1} = \frac{a + a'}{1}$ e $\frac{a}{1} \cdot \frac{a'}{1} = \frac{aa'}{1}$.
:::

::: lean prop:rat-pair-field-ops
:::

Un insieme con un'addizione e una moltiplicazione che soddisfano le regole dei punti 2 e 3 è un campo. I numeri razionali sono il primo campo di questo libro. Come prima, identifichiamo l'intero $a$ con $\frac{a}{1}$. Allora $\frac{a}{b} = a \cdot b^{-1}$, quindi la frazione $\frac{a}{b}$ è il quoziente $a \div b$, e la notazione coincide con quella scolastica. Ogni equazione $bx = a$ con $b \neq 0$ ha ora la soluzione $x = \frac{a}{b}$.

## Ordine e riduzione ai minimi termini

Ogni numero razionale ha una coppia con il secondo elemento positivo, poiché $(a, b) \sim (-a, -b)$. Per coppie con $b > 0$ e $d > 0$, poniamo
$$ \frac{a}{b} \leq \frac{c}{d} \quad \text{significhi} \quad ad \leq bc . $$
La verifica che questa definizione sia ben definita è analoga a quella per $\mathbb{Z}$, e usa il fatto che un fattore positivo conserva una disuguaglianza. Con questo ordine, $\mathbb{Q}$ è un campo ordinato: valgono le regole del punto 4 della @prop:nq-int-rules. Tra due razionali $x < y$ ne esiste un terzo, la loro media $\frac{x + y}{2}$. Quindi non esiste il più piccolo razionale positivo e non esiste il successivo di un razionale $x$. Per questo aspetto l'ordine di $\mathbb{Q}$ differisce dall'ordine di $\mathbb{N}$ (punto 1 della @prop:nq-nat-order).

::: proposition prop:nq-lowest-terms (Riduzione ai minimi termini)
Ogni numero razionale ha esattamente una coppia $(a, b)$ con $b > 0$ e $\gcd(a, b) = 1$.
:::

::: proof
Sia $x = \frac{a}{b}$ con $b > 0$ e sia $g = \gcd(a, b)$. Allora $a = ga'$ e $b = gb'$ con $b' > 0$ e $\gcd(a', b') = 1$, e $(a, b) \sim (a', b')$, poiché $ab' = ga'b' = a'b$. Per l'unicità, sia $\frac{a}{b} = \frac{c}{d}$, entrambi con secondo elemento positivo e massimo comun divisore 1. Allora $ad = bc$. Poiché $\gcd(a, b) = 1$, l'identità di Bézout del Capitolo 8 fornisce interi $u, v$ con $ua + vb = 1$. Allora $d = uad + vbd = ubc + vbd = b(uc + vd)$, quindi $b$ divide $d$. Allo stesso modo $d$ divide $b$. Entrambi sono positivi, quindi $b = d$, e allora $a = c$.
:::

## Espansione decimale

La divisione in colonna scrive una frazione come decimale. Per $\frac17$, dividi 10 per 7: la cifra è 1 e il resto è 3. Dividi 30 per 7: la cifra è 4 e il resto è 2. Continua, e i resti sono $1, 3, 2, 6, 4, 5$, poi di nuovo 1. Da lì la divisione si ripete, quindi
$$ \frac17 = 0.142857142857\ldots = 0.\overline{142857} , $$
dove la barra indica il blocco di cifre che si ripete. La @fig:decimal-expansion disegna i resti come un ciclo.

::: figure fig:decimal-expansion {fig=f1-decimal-expansion width=0.42}
La divisione in colonna di 1 per 7. Ogni cerchio è un resto $r$. La freccia da $r$ porta la cifra $10r \operatorname{div} 7$ e conduce al resto successivo $10r \bmod 7$. Dopo sei passi il resto 1 ritorna, quindi le cifre 142857 si ripetono all'infinito.
:::

In ogni passo, il resto $r$ dà la cifra $10r \operatorname{div} q$ e il resto successivo $10r \bmod q$. Quindi il resto determina tutte le cifre successive. La funzione Go degli esempi esegue la divisione in colonna e si ferma quando un resto ritorna:

```go file=examples/F1/decimals/decimals.go region=expand
// Expand gives the digits of p/q after the point, for 0 <= p < q, split into
// the part before the repeating block and the repeating block itself. A
// terminating decimal has the repeating block "0".
func Expand(p, q int) (head, block string) {
    digits := []byte{}
    seen := map[int]int{} // the remainder -> the place where it first came
    r := p
    for {
        if at, ok := seen[r]; ok { // r came before, at place at
            return string(digits[:at]), string(digits[at:])
        }
        seen[r] = len(digits)
        digits = append(digits, byte('0'+10*r/q)) // the next digit
        r = 10 * r % q                            // the next remainder
    }
}
```

Il test della funzione verifica, per esempio, che $\frac{1}{12} = 0.08\overline{3}$, $\frac{5}{22} = 0.2\overline{27}$ e che $\frac{1}{17}$ ha un blocco di 16 cifre.

::: proposition prop:nq-decimal-repeats (I decimali delle frazioni sono periodici)
Siano $p, q$ interi con $0 \leq p < q$. Lo sviluppo decimale di $\frac{p}{q}$ ottenuto con la divisione in colonna è periodico: dopo al massimo $q$ cifre, un blocco di al massimo $q - 1$ cifre si ripete all'infinito. Il blocco è $0$ se l'espansione termina.
:::

::: proof
I resti $r_0 = p, r_1, r_2, \dots$ della divisione appartengono a $\{0, 1, \dots, q - 1\}$, un insieme di $q$ elementi. Per il principio dei cassetti (@cor:card-pigeonhole), due tra i $q + 1$ resti $r_0, \dots, r_q$ sono uguali, diciamo $r_i = r_j$ con $i < j \leq q$. Ogni resto determina tutte le cifre e i resti successivi, quindi dalla posizione $i$ in poi le cifre si ripetono con il blocco dalle posizioni $i$ a $j - 1$. Se qualche resto è 0, tutte le cifre successive sono 0 e l'espansione termina. Se nessun resto è 0, i resti appartengono a $\{1, \dots, q - 1\}$, e lo stesso ragionamento con $q - 1$ caselle dà un blocco di al massimo $q - 1$ cifre.
:::

Vale anche il viceversa: un decimale periodico è lo sviluppo di una frazione. Per esempio, se $x = 0.\overline{27}$, allora $100x - x = 27$, quindi $x = \frac{27}{99} = \frac{3}{11}$. L'@exr:nq-decimals-rational chiede la dimostrazione in generale. Ciò che un decimale infinito significa come numero è una questione di limiti, e se ne occupa N1. Qui consideriamo lo sviluppo come la lista di cifre che la divisione in colonna scrive.

::: check chk:nq-rat
1. Mostra che $(2, -4) \sim (-1, 2)$ e riduci ai minimi termini questo numero razionale.
2. Calcola $\frac12 + \frac13$ e $\frac23 \cdot \frac94$ usando l'@eq:nq-rat-ops, e riduci i risultati ai minimi termini.
3. Usa la @fig:decimal-expansion per scrivere lo sviluppo decimale di $\frac27$ senza una nuova divisione.
:::
