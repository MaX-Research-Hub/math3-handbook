---
title: Rivestimenti
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/09-cdiv-hurwitz.md
source_hash: "18177296"
translator: agent
reviewed_by: ""
---

## Trasporto di un differenziale

Sia $\varphi : C \to C'$ un morfismo non costante tra curve. Per confrontare i due generi prendiamo un differenziale su $C'$, lo riportiamo su $C$ con il pullback e contiamo i suoi zeri e i suoi poli.

In questa sezione $\operatorname{char} k = 0$. Sia $\omega = f \, ds$ un differenziale razionale su $C'$. Poni $\varphi^*\omega = \varphi^*f \cdot d(\varphi^*s)$. Questa definizione non dipende da $f$ e $s$. Per vederlo, considera $k(C')$ come un sottocampo di $k(C)$. Se $s \in k(C')$ non è costante e $g \in k(C')$, allora $g$ è algebrica su $k(s)$. Il polinomio minimo di $g$ dà $dg = h \, ds$ con $h \in k(C')$, e il calcolo è lo stesso su $C'$ e su $C$.

::: lemma lem:cdiv-pullback-order (Ordine del pullback) {lean="none: Mathlib has no pullbacks of rational differentials along morphisms of curves, so this formula for the order has no statement there"}
Sia $\operatorname{char} k = 0$ e sia $\varphi : C \to C'$ un morfismo non costante tra curve. Sia $p \in C$, $q = \varphi(p)$ e sia $\omega \ne 0$ un differenziale razionale su $C'$. Allora
$$ \operatorname{ord}_p(\varphi^*\omega) = e_p \cdot \operatorname{ord}_q\omega + e_p - 1 . $$ {#eq:cdiv-pullback-order}
:::

::: proof
Sia $s$ un uniformizzante in $q$ e $\omega = f \, ds$. Sia $t$ un uniformizzante in $p$ e $e = e_p$. Allora $\varphi^*s = ct^e + \dots$ con $c \ne 0$, e $d(\varphi^*s) = (ect^{e - 1} + \dots)dt$ per il @lem:cdiv-uniformizer-differential. Poiché $e \ne 0$ in $k$, questo differenziale ha ordine $e - 1$. Inoltre $\operatorname{ord}_p\varphi^*f = e \operatorname{ord}_qf$ per l'@eq:cdiv-order-pullback.
:::

::: theorem thm:cdiv-hurwitz (Formula di Hurwitz) {lean="none: Mathlib has no ramification of morphisms of smooth projective curves and no degree of canonical divisors, so the Hurwitz formula has no statement there"}
Sia $\operatorname{char} k = 0$ e sia $\varphi : C \to C'$ un morfismo non costante di grado $n$ tra curve proiettive lisce. Allora $\varphi$ è ramificato solo in un numero finito di punti e
$$ 2g(C) - 2 = n \, (2g(C') - 2) + \sum_{p \in C}(e_p - 1) . $$ {#eq:cdiv-hurwitz}
:::

::: proof
Sia $\omega \ne 0$ un differenziale razionale su $C'$. Per il @lem:cdiv-pullback-order
$$ \operatorname{div}(\varphi^*\omega) = \varphi^*(\operatorname{div}\omega) + \sum_{p \in C}(e_p - 1) \, p . $$ {#eq:cdiv-ramification-divisor}
I due divisori dei differenziali hanno un numero finito di termini, quindi anche l'ultima somma è finita. Prendi i gradi. Per la @prop:cdiv-canonical e il @cor:cdiv-canonical-degree il primo membro ha grado $2g(C) - 2$, e $\operatorname{div}\omega$ ha grado $2g(C') - 2$. Il pullback moltiplica il grado per $n$ (@eq:cdiv-pullback).
:::

Poiché $2g(C) - 2$ e $2g(C') - 2$ sono pari, la somma degli $e_p - 1$ è sempre pari.

## Rivestimenti doppi della retta

::: example ex:cdiv-double-covering (Ancora la curva $y^2 = h(x)$)
Sia $h$ di grado $2m + 1$ o $2m + 2$ e con sole radici semplici, e sia $C$ il modello liscio di $y^2 = h(x)$. La funzione $x : C \to \mathbb{P}^1$ ha grado $2$. Una fibra ha due punti con $e_p = 1$, oppure un punto con $e_p = 2$. Sopra $a \in k$ c'è un solo punto se e solo se $h(a) = 0$. Per l'@ex:cdiv-hyperelliptic-model c'è un punto sopra $\infty$ se $\deg h = 2m + 1$, e ce ne sono due se $\deg h = 2m + 2$. Quindi in tutti e due i casi ci sono $2m + 2$ punti di ramificazione (@fig:cdiv-hurwitz), e
$$ 2g - 2 = 2 \cdot (-2) + (2m + 2) , \qquad g = m . $$ {#eq:cdiv-double-genus}
Per il grado dispari abbiamo trovato questo numero nella Sezione 8.5 contando i monomi.
:::

::: figure fig:cdiv-hurwitz {fig=g7-cdiv-hurwitz width=0.9}
I punti reali di $y^2 = x(x^2 - 1)(x^2 - 4)$ sopra la retta. Sei fibre hanno un solo punto: quelle sopra le cinque radici e quella sopra $\infty$. Sopra certi intervalli non ci sono punti reali. Su $k$ ogni altra fibra ha esattamente due punti.
:::

::: example ex:cdiv-fermat-covering (Curve di Fermat)
Sia $d \ge 1$ e $C : x^d + y^d + z^d = 0$. Il punto $[0 : 0 : 1]$ non appartiene a $C$, quindi $\varphi = [x : y]$ è un morfismo in $\mathbb{P}^1$. Per un dato $[x : y]$, l'equazione $z^d = -(x^d + y^d)$ ha $d$ soluzioni se $x^d + y^d \ne 0$. Ci sono $d$ punti $[x : y]$ con $x^d + y^d = 0$. Sopra ognuno di questi c'è un solo punto, con $e_p = d$. Quindi $\deg\varphi = d$, e
$$ 2g - 2 = -2d + d(d - 1) = d(d - 3) , \qquad g = \frac{(d - 1)(d - 2)}{2} . $$ {#eq:cdiv-fermat-genus}
Questo è coerente con il @thm:cdiv-plane-genus.
:::

Nel secondo esempio abbiamo trovato il grado e l'indice di ramificazione dalle fibre. Una fibra generale ha $n = \deg\varphi$ punti, poiché $\varphi$ è ramificato solo in un numero finito di punti. Una fibra con un punto ha $e_p = n$ (@thm:cdiv-degree).

## Caratteristica p

La formula è falsa in caratteristica $p > 0$ senza un'ulteriore ipotesi. La dimostrazione divide per $e_p$, o più precisamente usa che $e_p \ne 0$ in $k$.

- Per l'applicazione di Frobenius $t \mapsto t^p$ su $\mathbb{P}^1$ ogni punto è ramificato con $e = p$ (@ex:cdiv-frobenius). La somma nella formula non è finita. Il motivo è che $d(t^p) = 0$.
- Per $\varphi(t) = t^p - t$ su $\mathbb{P}^1$ si ha $d\varphi = -dt \ne 0$. In $a \in k$ la funzione $\varphi - \varphi(a) = (t - a)^p - (t - a)$ ha ordine $1$. Quindi solo $\infty$ è ramificato, con $e = p$. La formula direbbe $-2 = -2p + p - 1$, che è falso. Qui $\varphi^*$ dell'uniformizzante $u = 1/t$ è $u^p/(1 - u^{p - 1})$. La sua serie di Taylor inizia con $u^p + u^{2p - 1} + \dots$ e il differenziale ha ordine $2p - 2$ e non $p - 1$.

Se l'estensione $k(C)/k(C')$ è separabile e nessun indice di ramificazione è divisibile per $p$, allora la stessa dimostrazione funziona, purché la @prop:cdiv-canonical sia nota in caratteristica $p$.

::: check chk:cdiv-hurwitz
1. Sia $\varphi : C \to C'$ di grado $2$, sia $C'$ di genere $1$ e supponi che $\varphi$ abbia $4$ punti di ramificazione, $\operatorname{char} k = 0$. Qual è il genere di $C$?
2. Sia $\operatorname{char} k = 0$. Dimostra che un morfismo $C \to \mathbb{P}^1$ senza punti di ramificazione ha grado $1$.
3. Verifica la formula per $t \mapsto t^3 - 3t$ della @fig:cdiv-fibres.
:::
