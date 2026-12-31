---
title: Parentesi di Poisson
source: content/C8-classical-mechanics/08-canonical-transformations/02-cano-poisson.md
source_hash: "80ac6a9a"
translator: agent
reviewed_by: ""
---

Sia $(N, \omega)$ una varietà simplettica, per esempio $T^*Q$. Ogni funzione liscia $g$ su $N$ ha un campo $X_g$. Ci chiediamo come varia un'altra funzione $f$ lungo il flusso di $X_g$.

## Definizione e regole

::: definition def:cano-poisson-bracket (Parentesi di Poisson)
La **parentesi di Poisson** di due funzioni lisce $f$ e $g$ su $N$ è la funzione liscia
$$ \{f, g\} = \omega(X_f, X_g) . $$ {#eq:cano-bracket}
:::

Poiché $i_{X_f}\omega = df$, si ha $\omega(X_f, X_g) = df(X_g)$. Quindi
$$ \{f, g\} = df(X_g) = X_gf , $$ {#eq:cano-bracket-derivative}
la rapidità di variazione di $f$ lungo il flusso di $g$. In coordinate canoniche l'@eq:dfm-hamilton-equations dà
$$ \{f, g\} = \sum_{i = 1}^n \Bigl( \frac{\partial f}{\partial q^i}\frac{\partial g}{\partial p_i} - \frac{\partial f}{\partial p_i}\frac{\partial g}{\partial q^i} \Bigr) = (\nabla f)^{\mathsf T}J\,\nabla g . $$ {#eq:cano-bracket-coordinates}
In particolare le coordinate stesse soddisfano le parentesi
$$ \{q^i, q^j\} = 0 , \qquad \{p_i, p_j\} = 0 , \qquad \{q^i, p_j\} = \delta^i_j . $$ {#eq:cano-canonical-brackets}
Alcuni testi, come [@landau1976, §42], usano il segno opposto.

::: proposition prop:cano-bracket-rules (Regole della parentesi)
Per funzioni lisce $f, g, h$ su $N$:

1. la parentesi è bilineare su $\mathbb{R}$, e $\{g, f\} = -\{f, g\}$;
2. $\{fg, h\} = f\{g, h\} + \{f, h\}g$, e $\{f, c\} = 0$ per una costante $c$;
3. se $F$ è liscia su un aperto di $\mathbb{R}^k$ che contiene i valori di $(f_1, \dots, f_k)$, allora
$$ \{F(f_1, \dots, f_k), h\} = \sum_{j = 1}^k \frac{\partial F}{\partial x_j}(f_1, \dots, f_k)\,\{f_j, h\} . $$ {#eq:cano-bracket-chain}
:::

Dimostra questa proposizione nell'@exr:cano-bracket-rules. Con la regola 2 possiamo calcolare parentesi di polinomi senza derivate. Per esempio
$$ \{q^2, p^2\} = 2q\{q, p^2\} = 4qp . $$ {#eq:cano-square-bracket}

## Un programma per la parentesi

Per funzioni date da un programma usiamo le differenze centrali.

::: algorithm alg:cano-bracket (La parentesi di Poisson in un punto)
1. in ingresso funzioni $f$ e $g$ di $z = (q, p) \in \mathbb{R}^{2n}$, un punto $z$, e un passo $d > 0$
2. per una funzione $f$ e un indice $i$, sia $\delta_if = \bigl( f(z + de_i) - f(z - de_i) \bigr)/(2d)$
3. poni $s = 0$
4. per $i = 1, \dots, n$: aggiungi $\delta_if \cdot \delta_{n + i}g - \delta_{n + i}f \cdot \delta_ig$ a $s$
5. restituisci $s$
:::

```go file=examples/C8/symplectic/symplectic.go region=bracket
n := len(z) / 2
diff := func(f Function, i int) float64 {
    a := append([]float64(nil), z...)
    b := append([]float64(nil), z...)
    a[i] += d
    b[i] -= d
    return (f(a) - f(b)) / (2 * d)
}
sum := 0.0
for i := 0; i < n; i++ {
    sum += diff(f, i)*diff(g, n+i) - diff(f, n+i)*diff(g, i)
}
return sum
```

Per funzioni lisce l'errore è $O(d^2)$ in aritmetica esatta, e l'arrotondamento aggiunge un errore della grandezza $\varepsilon/d$ con la precisione di macchina $\varepsilon$. Se $f$ e $g$ sono polinomi di grado al più $2$, le differenze centrali sono esatte e resta solo l'arrotondamento.

## La parentesi dei campi

::: proposition prop:cano-bracket-fields (Parentesi dei campi hamiltoniani)
Per funzioni lisce $f$ e $g$ su $N$,
$$ [X_f, X_g] = -X_{\{f, g\}} . $$ {#eq:cano-bracket-fields}
:::

::: proof
Sia $Y$ un campo liscio. Per il @thm:dfm-hamiltonian-flow, $\mathcal{L}_{X_f}\omega = 0$. Quindi la @prop:tlie-product-rule, parte 3, dà
$$ X_f\bigl( \omega(X_g, Y) \bigr) = \omega([X_f, X_g], Y) + \omega(X_g, [X_f, Y]) . $$
Qui $\omega(X_g, \cdot) = dg$. Quindi il primo termine è $X_f(Yg)$ e l'ultimo è $[X_f, Y]g = X_f(Yg) - Y(X_fg)$. Quindi $\omega([X_f, X_g], Y) = Y(X_fg)$. Per l'@eq:cano-bracket-derivative $X_fg = \{g, f\} = -\{f, g\}$. Quindi $i_{[X_f, X_g]}\omega = -d\{f, g\}$, ed è la tesi.
:::

Il segno meno viene dalle nostre due convenzioni, $i_{X_H}\omega = dH$ e $[X, Y]f = X(Yf) - Y(Xf)$. Lo verifichiamo per $f = \frac12q^2$ e $g = p$. Allora $X_f = -q\,\partial_p$ e $X_g = \partial_q$, quindi $[X_f, X_g] = -[\partial_q, -q\,\partial_p] = \partial_p$. D'altra parte $\{f, g\} = q$ e $X_q = -\partial_p$.

Per la @prop:vff-bracket-gap la parentesi di due campi è lo scarto dei quattro flussi. Parti da $z$, segui $X_f$ per il tempo $s$, poi $X_g$ per il tempo $s$, poi $X_f$ per il tempo $-s$, e $X_g$ per il tempo $-s$. In una carta l'ultimo punto è
$$ z + s^2[X_f, X_g](z) + O(s^3) = z - s^2X_{\{f, g\}}(z) + O(s^3) . $$ {#eq:cano-gap}

La @fig:cano-commutator lo mostra per il pendolo, con una deriva e un colpo. Per $f = \frac12p^2$ e $g = -\cos q$ ottieni $\{f, g\} = -p\sin q$, e il campo $-X_{\{f, g\}} = (\sin q, -p\cos q)$.

::: figure fig:cano-commutator {fig=c8-cano-commutator width=1.0}
Lo scarto dei quattro flussi per $f = \frac12p^2$ e $g = -\cos q$ dal punto $(1, 0.8)$. (a) I lati per $s = 0.5$, nell'ordine $X_f$, $X_g$, $X_{-f}$, $X_{-g}$. Non si chiudono. (b) Lo scarto diviso per $s^2$ per cinque valori di $s$. Tende al vettore $-X_{\{f, g\}}(1, 0.8) = (0.841, -0.432)$ (freccia).
:::

## Identità di Jacobi

::: theorem thm:cano-jacobi-identity (Identità di Jacobi)
Per funzioni lisce $f, g, h$ su $N$,
$$ \{f, \{g, h\}\} + \{g, \{h, f\}\} + \{h, \{f, g\}\} = 0 . $$ {#eq:cano-jacobi}
:::

Dimostra questa identità nell'@exr:cano-jacobi. L'identità dice che $\{\cdot, h\}$ è anch'esso una derivazione della parentesi. Con l'antisimmetria diventa
$$ \{\{f, g\}, h\} = \{\{f, h\}, g\} + \{f, \{g, h\}\} . $$ {#eq:cano-jacobi-derivation}

Quindi le funzioni lisce su $N$ con la parentesi di Poisson formano un'algebra di Lie reale (@def:lgp-lie-algebra). L'applicazione $f \mapsto X_f$ inverte la parentesi, per l'@eq:cano-bracket-fields. L'applicazione $f \mapsto -X_f$ la conserva. Se $N$ è connessa, le funzioni con $X_f = 0$ sono le costanti [@arnold1989, §40].

::: check chk:cano-poisson
1. Calcola $\{q, H\}$ e $\{p, H\}$ per $H = \frac1{2m}p^2 + U(q)$. Cosa riconosci?
2. Calcola $\{qp, q^ap^b\}$ per interi $a, b \ge 0$.
3. Siano $f$ e $g$ funzioni di $q$ soltanto. Trova $\{f, g\}$ e $\{f, p_ig\}$.
:::
