---
title: Di nuovo l'equazione di terzo e di quarto grado
source: content/A5-galois-theory/08-radicals/06-kumm-cubic-quartic.md
source_hash: "3b14d44a"
translator: agent
reviewed_by: ""
---

La dimostrazione del criterio di Galois costruisce una formula a partire da una catena di sottogruppi. Per il terzo grado la catena è $S_3 \supset A_3 \supset 1$, e per il quarto grado è $S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$. Questa sezione segue entrambe le catene e ritrova le formule di Cardano e di Ferrari, con ogni passo della formula abbinato a un passo del gruppo.

## Il terzo grado

Sia $f = x^3 + px + q$ con radici distinte $x_1, x_2, x_3$. I loro polinomi simmetrici elementari (@def:splf-symmetric) sono $e_1 = 0$, $e_2 = p$ e $e_3 = -q$. Poniamo
$$ \delta = (x_1 - x_2)(x_1 - x_3)(x_2 - x_3) . $$
Una permutazione delle radici moltiplica $\delta$ per il suo segno. Dunque $\delta$ è fissata da $A_3$ e cambia segno sotto le trasposizioni.

::: theorem thm:kumm-cubic (Il terzo grado con le risolventi)
Sia $K$ di caratteristica 0 e sia $f = x^3 + px + q \in K[x]$ con radici distinte $x_1, x_2, x_3$ in un campo che contiene $\omega$. Poniamo
$$ r_1 = x_1 + \omega x_2 + \omega^2 x_3, \qquad r_2 = x_1 + \omega^2 x_2 + \omega x_3 . $$
Allora:

1. $r_1 r_2 = -3p$, $\ r_1^3 + r_2^3 = -27q$ e $r_1^3 - r_2^3 = 3(\omega - \omega^2)\delta$;
2. $\delta^2 = -4p^3 - 27q^2$, che sta in $K$;
3. $x_1 = (r_1 + r_2)/3$, $\ x_2 = (\omega^2 r_1 + \omega r_2)/3$ e $x_3 = (\omega r_1 + \omega^2 r_2)/3$.
:::

::: proof
1. Moltiplicando e usando $\omega + \omega^2 = -1$,
$$ r_1 r_2 = x_1^2 + x_2^2 + x_3^2 - (x_1x_2 + x_1x_3 + x_2x_3) = e_1^2 - 3e_2 = -3p , $$
poiché $e_1 = 0$ e $e_2 = p$. Inoltre $r_1 + r_2 = 2x_1 - x_2 - x_3 = 3x_1$, quindi
$$ r_1^3 + r_2^3 = (r_1 + r_2)^3 - 3r_1r_2(r_1 + r_2) = 27x_1^3 + 27px_1 = -27q . $$
Per la differenza, $r_1^3 - r_2^3 = (r_1 - r_2)(r_1 - \omega r_2)(r_1 - \omega^2 r_2)$, e
$$ r_1 - r_2 = (\omega - \omega^2)(x_2 - x_3), \quad r_1 - \omega r_2 = (1 - \omega)(x_1 - x_2), \quad r_1 - \omega^2 r_2 = (1 - \omega^2)(x_1 - x_3) . $$
Poiché $(1 - \omega)(1 - \omega^2) = 2 - \omega - \omega^2 = 3$, il prodotto è $3(\omega - \omega^2)\delta$.
2. Dal punto 1, $(r_1^3 - r_2^3)^2 = (r_1^3 + r_2^3)^2 - 4(r_1r_2)^3 = 729q^2 + 108p^3$. Inoltre $(\omega - \omega^2)^2 = \omega^2 - 2 + \omega = -3$, quindi $(r_1^3 - r_2^3)^2 = -27\delta^2$. Dividendo per $-27$ si ottiene $\delta^2 = -27q^2 - 4p^3$.
3. La somma $r_1 + r_2$ è $3x_1$. Le altre due si ottengono allo stesso modo da $1 + \omega + \omega^2 = 0$ e $x_1 + x_2 + x_3 = 0$.
:::

::: lean thm:kumm-cubic
:::

Il teorema dà la formula di Cardano con $u = r_1/3$ e $v = r_2/3$: allora $uv = -p/3$ e $u^3 + v^3 = -q$, come nella @prop:kumm-cardano. Il teorema mostra anche che ogni passo della formula è un passo del gruppo (@fig:kumm-cubic). Supponiamo che $f$ sia irriducibile su $K$ con gruppo $S_3$, e sia $L$ il suo campo di spezzamento.

- Il primo passo aggiunge $\delta = \sqrt{-4p^3 - 27q^2}$. Questo elemento è fissato da $A_3$ e da nessun gruppo più grande, quindi $K(\delta) = L^{A_3}$.
- Il secondo passo aggiunge $\omega$, e il terzo aggiunge la radice cubica $r_1$ di $(-27q + 3(\omega - \omega^2)\delta)/2$. La rotazione $(1\,2\,3)$ manda $r_1$ in $\omega^2 r_1$, un passo di Kummer con gruppo $A_3 \cong \mathbb{Z}/3$.
- Poi $r_2 = -3p/r_1$ quando $p \neq 0$, e il punto 3 dà tutte e tre le radici.

::: figure fig:kumm-cubic {fig=a5-kumm-cubic width=0.95}
A sinistra: la catena $S_3 \supset A_3 \supset 1$. A destra: la torre $K \subset K(\delta) \subset L$ di un'equazione di terzo grado con gruppo $S_3$. Accanto a ogni passo c'è la parte della formula di Cardano che gli corrisponde: la radice quadrata $\delta$ di $-4p^3 - 27q^2$, poi, dopo l'aggiunta di $\omega$, la radice cubica $r_1$ di $(-27q + 3(\omega - \omega^2)\delta)/2$, che raggiunge $L(\omega)$.
:::

Il punto 2 spiega il segno della @sec:kumm-radicals. In $\mathbb{C}$ con $\omega = (-1 + i\sqrt 3)/2$, la radice quadrata $d$ della formula di Cardano è $(r_1^3 - r_2^3)/54 = i\delta/(6\sqrt 3)$. Se $p, q$ sono reali e le tre radici sono reali e distinte, allora $\delta$ è reale e diversa da 0. Dunque $q^2/4 + p^3/27 = d^2 = -\delta^2/108 < 0$, e la formula passa per numeri complessi. Per $x^3 - 15x - 4$ si ha $\delta^2 = 13500 - 432 = 13068$ e $q^2/4 + p^3/27 = -121$.

## Il quarto grado

Sia $f = x^4 + px^2 + qx + r$ con radici distinte $x_1, x_2, x_3, x_4$, così che $e_1 = 0$, $e_2 = p$, $e_3 = -q$ e $e_4 = r$. Le somme a coppie
$$ s_1 = x_1 + x_2, \qquad s_2 = x_1 + x_3, \qquad s_3 = x_1 + x_4 $$
svolgono il ruolo delle risolventi. Poiché $x_1 + x_2 + x_3 + x_4 = 0$, la somma complementare di ogni coppia è $-s_i$.

::: theorem thm:kumm-quartic (Il quarto grado tramite un polinomio di terzo grado)
Sia $K$ di caratteristica 0 e sia $f = x^4 + px^2 + qx + r \in K[x]$ con radici distinte $x_1, \dots, x_4$. Poniamo $\theta_i = -s_i^2$, così che $\theta_1 = (x_1 + x_2)(x_3 + x_4)$, $\theta_2 = (x_1 + x_3)(x_2 + x_4)$ e $\theta_3 = (x_1 + x_4)(x_2 + x_3)$. Allora:

1. $\theta_1, \theta_2, \theta_3$ sono distinte e sono le radici del polinomio di terzo grado
$$ R(z) = z^3 - 2pz^2 + (p^2 - 4r)z + q^2 ; $$
2. $s_1s_2s_3 = -q$;
3. $x_1 = (s_1 + s_2 + s_3)/2$, $x_2 = (s_1 - s_2 - s_3)/2$, $x_3 = (-s_1 + s_2 - s_3)/2$ e $x_4 = (-s_1 - s_2 + s_3)/2$;
4. ogni permutazione in $V_4 = \{e, (1\,2)(3\,4), (1\,3)(2\,4), (1\,4)(2\,3)\}$ fissa ogni $\theta_i$, e $S_4$ permuta le $\theta_i$ tramite un omomorfismo suriettivo $S_4 \to S_3$ con kernel $V_4$.
:::

::: proof
1. Raggruppiamo le radici come $\{x_1, x_2\}$ e $\{x_3, x_4\}$, e poniamo $s = s_1$, $a = x_1x_2$ e $b = x_3x_4$. Allora
$$ f = (x^2 - sx + a)(x^2 + sx + b) = x^4 + (a + b - s^2)x^2 + s(a - b)x + ab , $$
quindi $p = a + b - s^2$, $q = s(a - b)$ e $r = ab$. Dunque $s^2(a + b)^2 - s^2(a - b)^2 = 4abs^2$ diventa
$$ s^2(p + s^2)^2 - q^2 = 4rs^2 . $$
Con $t = s^2 = -\theta_1$ questa è $t^3 + 2pt^2 + (p^2 - 4r)t - q^2 = 0$, cioè $R(\theta_1) = 0$. Gli altri raggruppamenti danno $R(\theta_2) = R(\theta_3) = 0$. Inoltre, sviluppando si ottiene
$$ \theta_1 - \theta_2 = -(x_1 - x_4)(x_2 - x_3) , $$
e allo stesso modo le altre differenze sono prodotti di differenze di radici. Dunque le $\theta_i$ sono distinte e sono le tre radici del polinomio monico di terzo grado $R$.
2. Poiché $x_2 + x_3 + x_4 = -x_1$, sviluppando si ha $s_1s_2s_3 = x_1(x_2x_3 + x_2x_4 + x_3x_4) + x_2x_3x_4 = e_3 = -q$.
3. Per esempio $s_1 - s_2 - s_3 = x_2 - x_1 - x_3 - x_4 = 2x_2$. Le altre sono analoghe.
4. Ogni $\theta_i$ dipende solo da una partizione di $\{1, 2, 3, 4\}$ in due coppie, e tali partizioni sono tre. Una permutazione dei quattro indici permuta le tre partizioni, e questo dà un omomorfismo $S_4 \to S_3$. Ogni elemento di $V_4$ manda ogni partizione in sé stessa. La trasposizione $(1\,2)$ scambia la seconda e la terza partizione, e $(2\,3)$ scambia la prima e la seconda. Dunque l'immagine è tutto $S_3$, e il kernel ha $24/6 = 4$ elementi, quindi è $V_4$.
:::

::: lean thm:kumm-quartic
:::

I numeri $x_1x_2 + x_3x_4 = p - \theta_1$, e i due simili, sono le radici di un polinomio di terzo grado che il Capitolo 10 chiama risolvente cubica. Questo polinomio differisce da $R$ per la traslazione $z \mapsto p - z$, e l'@exr:kumm-lagrange-quartic lo trova.

Il teorema dà una torre radicale che segue la catena $S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$ (@fig:kumm-quartic). Supponiamo che $f$ abbia gruppo $S_4$, con campo di spezzamento $L$.

- Risolviamo il polinomio di terzo grado $R$ con il @thm:kumm-cubic. Il suo passo con la radice quadrata aggiunge il prodotto delle differenze $\theta_i - \theta_j$, che per la dimostrazione del punto 1 è un prodotto delle sei differenze $x_i - x_j$. È fissato da $A_4$. Dopo $\omega$, il passo con la radice cubica raggiunge un campo che contiene $K(\theta_1, \theta_2, \theta_3) = L^{V_4}$.
- Aggiungiamo $s_1 = \sqrt{-\theta_1}$. È fissato da $(1\,2)(3\,4)$, che genera un sottogruppo $\mathbb{Z}/2$ di $V_4$.
- Aggiungiamo $s_2 = \sqrt{-\theta_2}$. Poi $s_3 = -q/(s_1s_2)$ quando $q \neq 0$, e il punto 3 dà le radici.

::: figure fig:kumm-quartic {fig=a5-kumm-quartic width=0.95}
A sinistra: la catena $S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$ con indici 2, 3, 2, 2. A destra: la torre corrispondente di campi per un'equazione di quarto grado con gruppo $S_4$. Accanto a ogni passo c'è la sua parte del metodo: una radice quadrata e una radice cubica per risolvere il polinomio di terzo grado $R$, poi le radici quadrate $s_1$ e $s_2$.
:::

Ferrari trovò il metodo nel 1540 in un'altra forma. Completò il quadrato:
$$ \Big(x^2 + \frac p2 + m\Big)^2 = 2mx^2 - qx + \Big(\frac p2 + m\Big)^2 - r . $$
Il membro di destra è un quadrato in $x$ quando il suo discriminante si annulla, cioè $q^2 = 8m((p/2 + m)^2 - r)$. Dividendo per 8 si ottiene
$$ m^3 + pm^2 + \frac{p^2 - 4r}{4}m - \frac{q^2}{8} = 0 , $$
che è il polinomio di terzo grado $R$ con $m = -\theta/2$. Prendiamo una sua radice $m \neq 0$ e poniamo $s = \sqrt{2m}$ e $t = q/(2s)$. Allora il membro di destra è $(sx - t)^2$, e l'equazione di quarto grado si spezza in due equazioni di secondo grado,
$$ x^2 - sx + \frac p2 + m + t = 0, \qquad x^2 + sx + \frac p2 + m - t = 0 . $$
Qui $s^2 = 2m = -\theta$, quindi $s$ è una delle somme a coppie. Se $q = 0$, l'equazione di quarto grado è di secondo grado in $x^2$ e non serve nessuna equazione di terzo grado.

::: algorithm alg:kumm-ferrari (Metodo di Ferrari)
1. risolvi il polinomio di terzo grado $m^3 + pm^2 + \frac{p^2 - 4r}{4}m - \frac{q^2}{8}$ e prendine la radice $m$ di modulo massimo
2. Poni $s \gets \sqrt{2m}$
3. se $s \neq 0$, poni $t \gets q/(2s)$, altrimenti poni $t \gets \sqrt{p^2/4 - r}$
4. restituisci le radici di $x^2 - sx + (p/2 + m + t)$ e di $x^2 + sx + (p/2 + m - t)$
:::

```go file=examples/A5/radicals/radicals.go region=ferrari
// the resolvent cubic 8m^3 + 8pm^2 + (2p^2 - 8r)m - q^2 = 0
ms := Cubic(p, (p*p-4*r)/4, -q*q/8)
m := ms[0]
for _, x := range ms[1:] {
    if cmplx.Abs(x) > cmplx.Abs(m) {
        m = x // a root m != 0, the largest one for accuracy
    }
}
s := cmplx.Sqrt(2 * m)
var t complex128 // then y^4 + py^2 + qy + r = (y^2 + p/2 + m)^2 - (sy - t)^2
if s != 0 {
    t = q / (2 * s)
} else {
    t = cmplx.Sqrt(p*p/4 - r) // q = 0, a quadratic in y^2
}
y := [4]complex128{}
// y^2 - sy + (p/2 + m + t) = 0 and y^2 + sy + (p/2 + m - t) = 0
y[0], y[1] = quadratic(-s, p/2+m+t)
y[2], y[3] = quadratic(s, p/2+m-t)
```

La radice di modulo massimo non è 0 a meno che $p = q = r = 0$. Sceglierla evita di dividere per un $s$ piccolo.

::: example ex:kumm-ferrari (Un'equazione di quarto grado con il metodo di Ferrari)
Prendiamo $x^4 - 2x^2 - 8x - 3$, quindi $p = -2$, $q = -8$ e $r = -3$. Il polinomio di terzo grado del @thm:kumm-quartic è
$$ R(z) = z^3 + 4z^2 + 16z + 64 = (z + 4)(z^2 + 16) , $$
con radici $-4$ e $\pm 4i$. Prendiamo $\theta_1 = -4$, quindi $s_1 = 2$, e $\theta_2 = -4i$, quindi $s_2 = \sqrt 2(1 + i)$. Allora $s_3 = -q/(s_1s_2) = 8/(2\sqrt 2(1 + i)) = \sqrt 2(1 - i)$. Il punto 3 dà
$$ x_1 = 1 + \sqrt 2, \quad x_2 = 1 - \sqrt 2, \quad x_3 = -1 + i\sqrt 2, \quad x_4 = -1 - i\sqrt 2 . $$
Nella forma di Ferrari, $m = -\theta_1/2 = 2$, $s = 2$ e $t = -2$. I due fattori di secondo grado sono $x^2 - 2x - 1$ e $x^2 + 2x + 3$, e il loro prodotto è il polinomio di partenza.
:::

Il file di test del pacchetto verifica l'@ex:kumm-bombelli e l'@ex:kumm-ferrari. Confronta inoltre le formule con le radici trovate con il metodo di Newton su diverse equazioni di terzo e quarto grado, come chiede di fare l'@exr:kumm-compute-formulas.

::: check chk:kumm-cubic-quartic
1. Calcola $\delta^2$ per $x^3 - 3x + 1$ e verifica che sia un quadrato in $\mathbb{Q}$. Che cosa ci dice sul gruppo?
2. Trova il polinomio di terzo grado $R$ del @thm:kumm-quartic per $x^4 + 4x^2 + 2$ e le sue radici.
3. Quali elementi di $S_4$ fissano $s_1 = x_1 + x_2$?
:::
