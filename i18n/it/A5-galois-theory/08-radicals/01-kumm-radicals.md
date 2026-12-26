---
title: Risoluzione per radicali
source: content/A5-galois-theory/08-radicals/01-kumm-radicals.md
source_hash: "40c60d0e"
translator: agent
reviewed_by: ""
---

Le radici di $x^2 + bx + c$ sono $(-b \pm \sqrt{b^2 - 4c})/2$. Ogni radice si ottiene dai coefficienti con le quattro operazioni di campo e una radice quadrata. Questa sezione trova una formula dello stesso tipo per il polinomio di terzo grado, e poi rende precisa l'espressione «per radicali».

## Formula di Cardano

La sostituzione $x = y - a/3$ trasforma $x^3 + ax^2 + bx + c$ in un polinomio di terzo grado in $y$ senza termine di secondo grado. Dunque basta risolvere un'equazione di terzo grado ridotta $x^3 + px + q$. Proviamo con $x = u + v$. Poiché $(u + v)^3 = u^3 + v^3 + 3uv(u + v)$,
$$ x^3 + px + q = u^3 + v^3 + q + (3uv + p)(u + v) . $$
Scegliamo $u$ e $v$ con $uv = -p/3$. Allora l'ultimo termine si annulla, e serve $u^3 + v^3 = -q$. Dunque i cubi $u^3$ e $v^3$ hanno somma $-q$ e prodotto $-p^3/27$. Sono le due radici di $z^2 + qz - p^3/27$, date dalla formula risolutiva dell'equazione di secondo grado.

::: proposition prop:kumm-cardano (Formula di Cardano)
Siano $p, q \in \mathbb{C}$, non entrambi nulli. Scegliamo una radice quadrata $d$ di $q^2/4 + p^3/27$ con $-q/2 + d \neq 0$, e una radice cubica $u$ di $-q/2 + d$. Poniamo $v = -p/(3u)$. Allora le radici di $x^3 + px + q$, con la loro molteplicità, sono
$$ u + v, \qquad \omega u + \omega^2 v, \qquad \omega^2 u + \omega v . $$
:::

::: proof
La scelta di $d$ è possibile. Se $d = 0$ e $-q/2 + d = 0$, allora $q = 0$ e $p^3 = 27d^2 = 0$, contro l'ipotesi. Se $d \neq 0$, i due valori $-q/2 \pm d$ sono distinti, quindi uno di essi non è 0.

Poiché $(-q/2 + d)(-q/2 - d) = q^2/4 - d^2 = -p^3/27$, si ha $v^3 = -p^3/(27u^3) = -q/2 - d$. Dunque $u^3 + v^3 = -q$ e $uv = -p/3$. Inoltre, sviluppando il membro destro con $\omega^3 = 1$ e $1 + \omega + \omega^2 = 0$ si ottiene l'identità
$$ a^3 + b^3 + c^3 - 3abc = (a + b + c)(a + \omega b + \omega^2 c)(a + \omega^2 b + \omega c) . $$
Poniamo $a = -x$, $b = u$ e $c = v$. Il membro sinistro diventa $-x^3 + u^3 + v^3 + 3uvx = -(x^3 + px + q)$. Il membro destro è $(-x + u + v)(-x + \omega u + \omega^2 v)(-x + \omega^2 u + \omega v)$. Moltiplicando entrambi i membri per $-1$ si ottiene
$$ x^3 + px + q = (x - (u + v))(x - (\omega u + \omega^2 v))(x - (\omega^2 u + \omega v)) . $$
:::

::: lean prop:kumm-cardano
:::

Le tre espressioni della @prop:kumm-cardano costituiscono la **formula di Cardano**. Scritta esplicitamente, la prima radice è
$$ x = \sqrt[3]{-\frac q2 + \sqrt{\frac{q^2}{4} + \frac{p^3}{27}}} + \sqrt[3]{-\frac q2 - \sqrt{\frac{q^2}{4} + \frac{p^3}{27}}} , $$
dove le due radici cubiche devono avere prodotto $-p/3$. L'algoritmo che segue applica la proposizione. Sceglie la seconda radice cubica dalla prima, come fa la dimostrazione.

::: algorithm alg:kumm-cardano (Formula di Cardano)
1. sia $d$ una radice quadrata di $q^2/4 + p^3/27$
2. sia $u$ una radice cubica di $-q/2 + d$, e se $u = 0$, una radice cubica di $-q/2 - d$
3. se $u \neq 0$, poni $v \gets -p/(3u)$, e altrimenti $v \gets 0$
4. restituisci $u + v$, $\omega u + \omega^2 v$, $\omega^2 u + \omega v$
:::

```go file=examples/A5/radicals/radicals.go region=cardano
d := cmplx.Sqrt(q*q/4 + p*p*p/27) // the square root in the formula
u := Cbrt(-q/2 + d)
if cmplx.Abs(u) < 1e-12 {
    u = Cbrt(-q/2 - d) // use the other sign when this cube root is 0
}
var v complex128
if u != 0 {
    v = -p / (3 * u) // choose v so that uv = -p/3
}
w := Omega
return [3]complex128{u + v, w*u + w*w*v, w*w*u + w*v}
```

::: example ex:kumm-bombelli (Tre radici reali da radici cubiche complesse)
Prendiamo $x^3 - 15x - 4$, quindi $p = -15$ e $q = -4$. Allora $q^2/4 + p^3/27 = 4 - 125 = -121$, e $d = 11i$. Una radice cubica di $2 + 11i$ è $u = 2 + i$, poiché
$$ (2 + i)^3 = 8 + 12i - 6 - i = 2 + 11i . $$
Dunque $v = 15/(3(2 + i)) = 5/(2 + i) = 2 - i$, e la prima radice è $u + v = 4$. Poiché $v = \bar u$ e $\omega^2 = \bar\omega$, le altre due radici sono $2\operatorname{Re}(\omega u) = -2 - \sqrt 3$ e $2\operatorname{Re}(\omega^2 u) = -2 + \sqrt 3$.
:::

Tutte e tre le radici sono reali, ma la formula le raggiunge attraverso i numeri complessi $2 \pm 11i$. Questo accade per ogni polinomio di terzo grado con tre radici reali distinte: allora $q^2/4 + p^3/27 < 0$, come mostra la @sec:kumm-cubic-quartic. Quando il polinomio di terzo grado è irriducibile, il nome antico per questo caso è casus irreducibilis, e l'@exr:kumm-casus dimostra che allora nessuna formula con radicali reali lo evita.

::: pitfall pit:kumm-pair-roots (Le radici cubiche devono essere accoppiate)
Ognuna delle due radici cubiche nella formula scritta ha tre valori, il che produce nove somme. Solo tre di esse sono radici. Per $x^3 - 15x - 4$, la somma $(2 + i) + \omega(2 - i)$ non è reale, quindi non è una radice. La condizione $uv = -p/3$ seleziona le coppie giuste.
:::

## Estensioni radicali

Una formula per radicali costruisce la risposta per passi. Ogni passo estrae una radice $n$-esima di un elemento già costruito. Per $x^3 + px + q$ su un campo $K \subseteq \mathbb{C}$, i passi sono
$$ K \subseteq K(d) \subseteq K(d, \omega) \subseteq K(d, \omega, u) , $$
con $d^2 \in K$, $\omega^3 = 1 \in K$ e $u^3 = -q/2 + d \in K(d)$. Qui $d$ è scelto come nella @prop:kumm-cardano, quindi $u \neq 0$ a meno che $p = q = 0$. Quando $u \neq 0$, tutte e tre le radici del polinomio di terzo grado stanno nell'ultimo campo, poiché $v = -p/(3u)$. Quando $p = q = 0$, l'unica radice è 0.

::: definition def:kumm-radical-extension (Estensione radicale)
Sia $K$ un campo di caratteristica 0. Una **torre radicale** su $K$ è una catena di campi
$$ K = K_0 \subseteq K_1 \subseteq \dots \subseteq K_r $$
con $K_i = K_{i-1}(\alpha_i)$ e $\alpha_i^{n_i} \in K_{i-1}$ per un intero $n_i \geq 1$, per ogni $i$. Un'estensione $L/K$ è un'**estensione radicale** quando $L = K_r$ per una qualche torre radicale su $K$.
:::

::: lean def:kumm-radical-extension
:::

Ad esempio, $\mathbb{Q}(\sqrt[3]{2}, \omega)$ è radicale su $\mathbb{Q}$, con $\alpha_1 = \omega$, $n_1 = 3$, $\alpha_2 = \sqrt[3]{2}$ e $n_2 = 3$. Il campo $\mathbb{Q}(\sqrt{1 + \sqrt 2})$ è radicale, con $\alpha_1 = \sqrt 2$ e $\alpha_2 = \sqrt{1 + \sqrt 2}$. Un'estensione radicale può non essere normale: $\mathbb{Q}(\sqrt[3]{2})$ è radicale ma non normale su $\mathbb{Q}$.

Possiamo prendere ogni $n_i$ primo. Se $\alpha^{ab} \in K$, allora $\beta = \alpha^b$ soddisfa $\beta^a \in K$, e $\alpha^b = \beta \in K(\beta)$. Dunque il passo $K \subseteq K(\alpha)$ si spezza in $K \subseteq K(\beta) \subseteq K(\beta, \alpha)$ con esponenti $a$ e $b$. Ripetendo il procedimento si scompone ogni esponente nei suoi fattori primi.

::: definition def:kumm-solvable-radicals (Risolubile per radicali)
Sia $K$ un campo di caratteristica 0. Un polinomio $f \in K[x]$ è **risolubile per radicali** su $K$ quando esistono un'estensione radicale $R/K$ e un campo di spezzamento $L$ di $f$ su $K$ con $L \subseteq R$.
:::

::: lean def:kumm-solvable-radicals
:::

La torre precedente mostra che ogni polinomio di terzo grado su un sottocampo di $\mathbb{C}$ è risolubile per radicali. La definizione richiede solo che le radici stiano in un'estensione radicale. Il campo di spezzamento può non essere radicale, come mostra l'avvertenza seguente.

::: pitfall pit:kumm-contained (Risolubile non significa che il campo di spezzamento sia radicale)
Le radici di $x^3 - 3x + 1$ sono $a_k = 2\cos(2\pi k/9)$ per $k = 1, 2, 4$, e $a_1^2 - 2 = a_2$, $a_2^2 - 2 = a_4$. Dunque il campo di spezzamento è $L = \mathbb{Q}(a_1)$, di grado 3 e contenuto in $\mathbb{R}$. È contenuto nell'estensione radicale $\mathbb{Q}(\omega, \zeta)$ con $\zeta = e^{2\pi i/9}$ e $\zeta^3 = \omega$, poiché $a_1 = \zeta + \zeta^{-1}$. Ma $L$ non è radicale su $\mathbb{Q}$. In una torre radicale con in cima $L$ il prodotto dei gradi è 3. Dunque un passo ha grado 3 e gli altri hanno grado 1, e quel passo è $\mathbb{Q} \subseteq \mathbb{Q}(\beta) = L$ con $\beta^n \in \mathbb{Q}$. Le coniugate di $\beta$ sono radici di $x^n - \beta^n$, quindi hanno la forma $\eta\beta$ con $\eta^n = 1$. Queste coniugate stanno in $L \subseteq \mathbb{R}$, poiché $L$ è un campo di spezzamento. Le uniche reali sono $\pm\beta$. Dunque $\beta$ ha al più due coniugate, contro il grado 3.
:::

::: check chk:kumm-radicals
1. Risolvi $x^3 + 6x - 20$ con la formula di Cardano. Dimostra che $1 + \sqrt 3$ è una radice cubica di $10 + 6\sqrt 3$.
2. Scrivi una torre radicale su $\mathbb{Q}$ la cui cima contenga $\sqrt{2} + \sqrt[3]{1 + \sqrt 5}$.
3. $\mathbb{Q}(\sqrt 2, \sqrt 3)$ è un'estensione radicale di $\mathbb{Q}$? È normale?
:::
