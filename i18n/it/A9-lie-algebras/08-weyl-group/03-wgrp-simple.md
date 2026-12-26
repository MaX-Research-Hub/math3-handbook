---
title: Riflessioni semplici
source: content/A9-lie-algebras/08-weyl-group/03-wgrp-simple.md
source_hash: "d02a0394"
translator: agent
reviewed_by: ""
---

Il gruppo $W$ è definito con tutte le riflessioni. Una base ci dà un insieme più piccolo di generatori, uno per ogni radice semplice.

::: definition def:wgrp-simple-reflection (Riflessione semplice)
Sia $\Delta = \{\alpha_1, \dots, \alpha_\ell\}$ una base di $\Phi$. Le **riflessioni semplici** di $\Delta$ sono $s_i = s_{\alpha_i}$ per $1 \leq i \leq \ell$.
:::

::: lean def:wgrp-simple-reflection
:::

## Una riflessione semplice toglie una sola radice positiva

::: lemma lem:wgrp-simple-permutes (Una riflessione semplice e le radici positive)
La riflessione semplice $s_i$ manda $\alpha_i$ in $-\alpha_i$ e permuta le altre radici positive: $s_i(\Phi^+ \setminus \{\alpha_i\}) = \Phi^+ \setminus \{\alpha_i\}$.
:::

::: proof
Sia $\beta = \sum_j k_j\alpha_j$ una radice positiva con $\beta \neq \alpha_i$. Per (R2), $\beta$ non è un multiplo di $\alpha_i$. Quindi esiste $j \neq i$ con $k_j > 0$. La radice $s_i(\beta) = \beta - \langle\beta, \alpha_i\rangle\alpha_i$ ha lo stesso coefficiente $k_j > 0$ in $\alpha_j$. Per (B2) è una radice positiva. Non è $\alpha_i$, poiché $k_j \neq 0$. Quindi $s_i$ manda l'insieme finito $\Phi^+ \setminus \{\alpha_i\}$ in sé stesso ed è iniettiva.
:::

::: lean lem:wgrp-simple-permutes
:::

Per le camere questo significa quanto segue. Sia $\gamma \in C$. Per una radice positiva $\beta \neq \alpha_i$ si ha $(s_i\gamma, \beta) = (\gamma, s_i\beta) > 0$, e $(s_i\gamma, \alpha_i) < 0$. Quindi $C$ e $s_iC$ stanno dallo stesso lato di ogni specchio tranne lo specchio di $\alpha_i$. L'@exr:wgrp-simple-permutes va nella direzione opposta e dimostra il lemma dalla figura delle camere.

## Le riflessioni semplici generano $W$

::: theorem thm:wgrp-generated (Le riflessioni semplici generano $W$) {lean="none: Mathlib does not prove that the simple reflections of a base generate the Weyl group"}
Sia $\Delta$ una base di $\Phi$.

1. Per ogni radice $\beta$ esistono $\alpha_i \in \Delta$ e un prodotto $w$ di riflessioni semplici tali che $\beta = w\alpha_i$.
2. $W$ è generato da $s_1, \dots, s_\ell$.
:::

::: proof
1. Se $\beta$ è positiva, questo è il punto 3 della @prop:rsys-add-simple. Se $\beta$ è negativa, allora $-\beta = w\alpha_i$ con un prodotto $w$ di riflessioni semplici, e $\beta = w(-\alpha_i) = ws_i\alpha_i$.

2. Sia $\beta \in \Phi$. Per il punto 1, $\beta = w\alpha_i$ con un prodotto $w$ di riflessioni semplici. Per il punto 3 della @prop:wgrp-finite, $s_\beta = ws_iw^{-1}$. L'inversa di un prodotto di riflessioni semplici è il prodotto nell'ordine opposto. Quindi $s_\beta$ è un prodotto di riflessioni semplici. Le riflessioni $s_\beta$ generano $W$.
:::

Quindi un sistema di radici di rango $\ell$ ha un gruppo di Weyl con $\ell$ generatori. Per $A_n$ le riflessioni semplici sono le trasposizioni $(i\ \ i{+}1)$ di lettere contigue, e il punto 2 è il punto 2 della @prop:alt-transpositions-generate. Per $B_n$ e $C_n$ si hanno le stesse trasposizioni di coordinate contigue e un cambio di segno, sull'ultima coordinata. Per $D_n$ l'ultima riflessione semplice scambia le ultime due coordinate e cambia entrambi i segni.

Il punto 1 dice che ogni orbita di $W$ in $\Phi$ contiene una radice semplice. In $B_2$ ci sono due orbite, le radici lunghe e le radici corte, poiché $W$ conserva le lunghezze. In $A_2$ c'è una sola orbita: $s_1s_2(\alpha_1) = \alpha_2$.

## Calcolo di un'orbita

Per calcolare con $W$ servono solo i numeri interi $a_{ij} = \langle\alpha_i, \alpha_j\rangle$. Descriviamo un vettore $v$ mediante i numeri interi o reali $p_j = \langle v, \alpha_j\rangle$ per $1 \leq j \leq \ell$. Questi numeri determinano $v$, poiché $\Delta$ è una base di $E$. Il vettore $s_iv = v - p_i\alpha_i$ ha i numeri
$$ \langle s_iv, \alpha_j\rangle = p_j - p_ia_{ij} . $$ {#eq:wgrp-point}

```go file=examples/A9/weyl/weyl.go region=reflect
q := make([]int, len(p))
for j := range p {
    q[j] = p[j] - p[i]*a[i][j]
}
```

::: algorithm alg:wgrp-orbit (L'orbita di un vettore)
Ingressi: i numeri interi $a_{ij}$ e un vettore $v$ mediante i suoi numeri $p_j$. Uscita: l'orbita $Wv$ e, per ogni punto, il numero minimo di riflessioni semplici che porta da $v$ a esso.

1. Metti $v$ in un elenco con il numero $0$.
2. Prendi i punti dell'elenco nel loro ordine. Per ogni punto $u$ e ogni $i$ calcola $s_iu$ mediante l'@eq:wgrp-point. Se è nuovo, aggiungilo con il numero di $u$ più $1$.
3. Fermati quando ogni punto dell'elenco è stato trattato.
:::

L'orbita è finita, quindi l'algoritmo si ferma. L'elenco è allora chiuso rispetto a ogni $s_i$, quindi per il @thm:wgrp-generated è chiuso rispetto a $W$. Questo è l'algoritmo dell'orbita (@alg:act-orbit), una ricerca in ampiezza. I punti arrivano nell'ordine dei loro numeri, e i numeri sono i più piccoli possibili. Nel programma `k` è il numero di riflessioni semplici in uso, quindi `k` è $\ell$ per l'intero gruppo.

```go file=examples/A9/weyl/weyl.go region=orbit
orbit, steps = [][]int{p}, []int{0}
found := map[string]bool{fmt.Sprint(p): true}
for n := 0; n < len(orbit); n++ {
    for i := 0; i < k; i++ {
        q := Reflect(a, orbit[n], i) // s_i applied to the point
        if !found[fmt.Sprint(q)] {
            found[fmt.Sprint(q)] = true
            orbit = append(orbit, q)
            steps = append(steps, steps[n]+1)
        }
    }
}
```

::: example ex:wgrp-orbit-a2 (Due orbite di $A_2$)
Qui $a_{11} = a_{22} = 2$ e $a_{12} = a_{21} = -1$, quindi $s_1(p_1, p_2) = (-p_1, p_1 + p_2)$ e $s_2(p_1, p_2) = (p_1 + p_2, -p_2)$. Da $(1, 0)$ l'applicazione $s_1$ dà $(-1, 1)$, poi $s_2$ dà $(0, -1)$, e non segue nulla di nuovo. L'orbita ha $3$ punti. Da $(1, 1)$ si ottiene $(-1, 2)$ e $(2, -1)$ dopo un passo, $(1, -2)$ e $(-2, 1)$ dopo due passi, e $(-1, -1)$ dopo tre. Questa orbita ha $6$ punti.
:::

::: check chk:wgrp-simple
1. Calcola $s_1$ di ogni radice positiva di $B_2$, con $\alpha_1 = \varepsilon_1 - \varepsilon_2$ e $\alpha_2 = \varepsilon_2$.
2. Scrivi la riflessione in $\alpha_1 + \alpha_2$ di $A_2$ come prodotto di riflessioni semplici.
3. In $B_2$ avvia l'algoritmo da $(p_1, p_2) = (0, 1)$. Quanti punti ha l'orbita?
:::
