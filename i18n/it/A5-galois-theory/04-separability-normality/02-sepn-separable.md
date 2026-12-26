---
title: Polinomi separabili
source: content/A5-galois-theory/04-separability-normality/02-sepn-separable.md
source_hash: "88b1561c"
translator: agent
reviewed_by: ""
---

Un polinomio le cui radici sono distinte ha tante radici quanto il suo grado, e sono proprio questi i polinomi per cui i conteggi del Capitolo 2 danno un'uguaglianza. Hanno un nome.

## Polinomi ed elementi separabili

::: definition def:sepn-separable (Separabile)
Sia $K$ un campo.

1. Un polinomio $f \in K[x]$ di grado almeno 1 è un **polinomio separabile** quando non ha radici multiple in un campo di spezzamento. Altrimenti $f$ è un **polinomio inseparabile**.
2. Sia $L/K$ un'estensione. Un elemento $\alpha \in L$ algebrico su $K$ è un **elemento separabile** su $K$ quando il suo polinomio minimo $m_\alpha$ su $K$ è separabile.
3. Un'estensione algebrica $L/K$ è un'**estensione separabile** quando ogni elemento di $L$ è separabile su $K$.
:::

::: lean def:sepn-separable
:::

Per il @thm:sepn-multiple-root, $f$ è separabile esattamente quando $\gcd(f, f') = 1$, e ciò non dipende dal campo di spezzamento. Il polinomio $x^2 - 2$ è separabile su $\mathbb{Q}$. Il polinomio $(x - 1)^2$ non lo è, su nessun campo. Alcuni libri più vecchi chiamano separabile un polinomio quando ciascuno dei suoi fattori irriducibili ha radici distinte, e allora $(x - 1)^2$ andrebbe bene. Noi seguiamo Mathlib, dove `Polynomial.Separable f` afferma che $f$ e $f'$ sono coprimi.

Per un polinomio irriducibile il criterio del massimo comune divisore si riduce a un criterio su $f'$ da solo.

::: theorem thm:sepn-char-zero (Polinomi irriducibili e derivata)
Sia $f \in K[x]$ irriducibile.

1. $f$ è separabile esattamente quando $f' \neq 0$.
2. Se $K$ ha caratteristica 0, allora $f$ è separabile. Quindi ogni estensione algebrica di un campo di caratteristica 0 è separabile.
:::

::: proof
1. Il massimo comune divisore $d$ di $f$ e $f'$ divide $f$. Poiché $f$ è irriducibile, $d$ è 1 oppure $f$ diviso per il suo coefficiente direttore. Se $f' \neq 0$, allora $\deg f' < \deg f$, quindi $f$ non divide $f'$, e $d = 1$. Se $f' = 0$, allora $d = \gcd(f, 0)$ ha il grado di $f$, che è almeno 1. Per il @thm:sepn-multiple-root, $f$ è separabile nel primo caso e non nel secondo.

2. Sia $f = a_nx^n + \dots + a_0$ con $n \geq 1$ e $a_n \neq 0$. Il coefficiente di $x^{n-1}$ in $f'$ è $na_n$, che non è 0 in caratteristica 0. Quindi $f' \neq 0$, e si applica il punto 1. Per un'estensione algebrica, ogni polinomio minimo è irriducibile e quindi separabile.
:::

::: lean thm:sepn-char-zero
:::

Quindi su $\mathbb{Q}$, $\mathbb{R}$ e $\mathbb{C}$ ogni polinomio irriducibile ha radici distinte, e ogni estensione algebrica è separabile. L'ipotesi «irriducibile» conta: $x^2$ non è separabile su $\mathbb{Q}$.

## Caratteristica $p$

In caratteristica $p$, il punto 1 del @thm:sepn-char-zero vale ancora, ma può accadere che $f' = 0$. La proposizione seguente dice esattamente quando.

::: proposition prop:sepn-inseparable-form (La forma di un polinomio inseparabile)
Sia $K$ di caratteristica $p > 0$ e $f \in K[x]$.

1. $f' = 0$ esattamente quando $f = g(x^p)$ per un certo $g \in K[x]$, cioè quando in $f$ compaiono solo potenze $x^{kp}$.
2. Un $f$ irriducibile e inseparabile ha la forma $g(x^p)$.
:::

::: proof
1. Il coefficiente di $x^{i-1}$ in $f'$ è $ia_i$. In un campo di caratteristica $p$, $i \cdot 1 = 0$ esattamente quando $p \mid i$. Quindi $ia_i = 0$ esattamente quando $a_i = 0$ oppure $p \mid i$. Tutti questi coefficienti si annullano esattamente quando $a_i = 0$ per ogni $i$ primo con $p$.

2. Per il @thm:sepn-char-zero, un $f$ irriducibile e inseparabile ha $f' = 0$, e si applica il punto 1.
:::

::: lean prop:sepn-inseparable-form
:::

Su $\mathbb{F}_p$ stesso un tale $f$ non è mai irriducibile, come mostra la sezione seguente. Ci serve un campo più grande. Sia $K = \mathbb{F}_p(t)$ il campo delle frazioni di $\mathbb{F}_p[t]$, le funzioni razionali in una variabile $t$ (@thm:idom-fraction-field).

::: example ex:sepn-xp-t (Un polinomio irriducibile e inseparabile)
Sia $K = \mathbb{F}_p(t)$ e $f = x^p - t \in K[x]$. Allora $f' = px^{p-1} = 0$.

Sia $\beta$ una radice di $f$ in un campo di spezzamento $L$, quindi $\beta^p = t$. Per la @prop:idom-frobenius-hom l'elevamento alla $p$-esima potenza è un omomorfismo di anelli di $L[x]$, quindi
$$ x^p - t = x^p - \beta^p = (x - \beta)^p . $$
Quindi $f$ ha l'unica radice $\beta$, di molteplicità $p$.

Il polinomio $f$ è irriducibile. Un fattore monico di $f$ in $K[x]$ è anche un fattore monico di $(x - \beta)^p$ in $L[x]$. Per la fattorizzazione unica in $L[x]$ esso è $(x - \beta)^k$ per un certo $k$. Supponiamo $1 \leq k \leq p - 1$. Il coefficiente di $x^{k-1}$ in $(x - \beta)^k$ è $-k\beta$, e appartiene a $K$. Poiché $k \cdot 1 \neq 0$ in $K$, si ottiene $\beta \in K$. Scriviamo $\beta = a/b$ con $a, b \in \mathbb{F}_p[t]$ e $b \neq 0$. Allora $tb^p = a^p$. I loro gradi in $t$ danno $1 + p\deg b = p\deg a$, il che è falso modulo $p$. Quindi nessun tale $k$ esiste, e $f$ è irriducibile.
:::

La @fig:sepn-inseparable accosta questo caso alla caratteristica 0. Su $\mathbb{C}$, il polinomio $x^5 - 2$ ha cinque radici distinte su una circonferenza. Su $\mathbb{F}_5(t)$, le cinque radici di $x^5 - t$ si riducono a una sola.

::: figure fig:sepn-inseparable {fig=a5-sepn-inseparable width=0.9}
A sinistra: le cinque radici di $x^5 - 2$ in $\mathbb{C}$, distinte e distribuite su una circonferenza, come per ogni polinomio irriducibile in caratteristica 0. A destra: su $K = \mathbb{F}_5(t)$, il polinomio $x^5 - t$ è irriducibile ed è uguale a $(x - \beta)^5$, con un'unica radice $\beta$ di molteplicità 5.
:::

L'elemento $\beta$ dell'esempio è algebrico su $K$ di grado $p$, e non è separabile. Quindi $K(\beta)/K$ è un'estensione di grado $p$ che non è separabile. Ciò non può accadere su $\mathbb{Q}$, per il @thm:sepn-char-zero.

## Scomposizione priva di quadrati

Il massimo comune divisore con la derivata fa di più che rilevare le radici multiple. Ripetuto, ordina i fattori di $f$ per molteplicità. Su $\mathbb{Q}$, scriviamo
$$ f = c\,a_1a_2^2a_3^3\cdots a_k^k , $$
dove i $a_i$ sono monici, hanno radici distinte e non hanno radici comuni tra loro. Questa è la scomposizione priva di quadrati di $f$. Ogni $a_i$ è il prodotto dei fattori irriducibili di $f$ di molteplicità $i$, ma lo troviamo senza scomporre $f$.

Per il @thm:sepn-multiple-root, punto 4, $g = \gcd(f, f') = a_2a_3^2\cdots a_k^{k-1}$. Quindi $b = f/g$ ha ogni radice di $f$ una volta sola. L'algoritmo di Yun stacca poi $a_1$, $a_2$ e così via, uno alla volta.

::: algorithm alg:sepn-squarefree (Scomposizione priva di quadrati)
1. $g \gets \gcd(f, f')$, $b \gets f/g$, $c \gets f'/g$, $d \gets c - b'$
2. finché $\deg b > 0$:
3. | $a \gets \gcd(b, d)$ e aggiungi $a$ all'elenco
4. | $b \gets b/a$, $c \gets d/a$, $d \gets c - b'$
5. restituisci l'elenco $a_1, a_2, \dots$
:::

```go file=examples/A5/separable/separable.go region=yun
g := poly.GCD(f, Derivative(f)) // the multiple part of f
b, _ := poly.DivMod(f, g)       // each root once
c, _ := poly.DivMod(Derivative(f), g)
d := poly.Sub(c, Derivative(b))
for b.Degree() > 0 {
    a := poly.GCD(b, d) // the roots of multiplicity len(out) + 1
    out = append(out, a)
    b, _ = poly.DivMod(b, a)
    c, _ = poly.DivMod(d, a)
    d = poly.Sub(c, Derivative(b))
}
```

```go file=examples/A5/separable/separable.go region=yunfp
c := fpoly.GCD(f, DerivativeFp(f))
w, _ := f.DivMod(c) // the factors of multiplicity prime to p, once each
for i := 1; w.Deg() > 0; i++ {
    y := fpoly.GCD(w, c)
    if z, _ := w.DivMod(y); z.Deg() > 0 {
        out[i] = z // the factors of multiplicity exactly i
    }
    w = y
    c, _ = c.DivMod(y)
}
if c.Deg() > 0 { // now c' = 0, so c = h(x^p) = h(x)^p
    for k, g := range SquareFreeFp(PthRoot(c)) {
        out[k*p] = g
    }
}
```

Per esempio, su $\mathbb{F}_5$ il polinomio $x^5 - 2$ ha derivata 0. Il ciclo non trova nulla, la radice $p$-esima è $x - 2$, e il risultato è $x^5 - 2 = (x - 2)^5$.

::: check chk:sepn-separable
1. $x^4 + 1$ è separabile su $\mathbb{Q}$? $x^4 + x^2 + 1$ è irriducibile su $\mathbb{Q}$, ed è separabile?
2. Su $\mathbb{F}_3(t)$, quali tra $x^3 - t$, $x^6 - t$ e $x^3 - x - t$ hanno derivata 0?
3. Perché il ragionamento dell'@ex:sepn-xp-t non funziona per $x^p - t^p$?
:::
