---
title: Esercizi
source: content/A5-galois-theory/08-radicals/exercises.md
source_hash: "114901af"
translator: agent
reviewed_by: ""
---

::: exercise exr:kumm-cardano-example {level=1}
Risolvi $x^3 - 6x - 9$ con la formula di Cardano (@prop:kumm-cardano). Verifica che i tre valori coincidano con la scomposizione $(x - 3)(x^2 + 3x + 3)$.
:::

::: exercise exr:kumm-pure-degree {level=1}
Il campo $K = \mathbb{Q}(\omega)$ contiene la radice primitiva sesta dell'unità $-\omega^2$. Trova il grado $d$ del @thm:kumm-pure e il gruppo di Galois su $K$ per $x^6 - 8$ e per $x^6 - 9$. In ogni caso scomponi il polinomio su $\mathbb{Q}$ e verifica che $\alpha^d \in K$ per una radice $\alpha$.
:::

::: exercise exr:kumm-ferrari-exercise {level=1}
Risolvi $x^4 - 4x^2 + 8x - 4$ con il metodo di Ferrari (@alg:kumm-ferrari). Trova il polinomio di terzo grado $R$ del @thm:kumm-quartic e le sue radici, i due fattori di secondo grado e le quattro radici.
:::

::: exercise exr:kumm-norm-examples {level=1}
1. In $\mathbb{Q}(\sqrt 2)/\mathbb{Q}$, dimostra che $17 + 12\sqrt 2$ ha norma 1, e trova $\gamma$ tale che $17 + 12\sqrt 2 = \gamma/\sigma(\gamma)$.
2. In $\mathbb{Q}(i)/\mathbb{Q}$, fai lo stesso per $(-7 + 24i)/25$.
:::

::: exercise exr:kumm-cyclic-quartic {level=2}
Sia $\beta = \sqrt{2 + \sqrt 2}$ e $L = \mathbb{Q}(\beta)$. Dimostra che $L$ è un'estensione radicale di $\mathbb{Q}$ di grado 4. Dimostra che $\sqrt{2 - \sqrt 2} \in L$, e deduci che $L/\mathbb{Q}$ è di Galois con gruppo ciclico di ordine 4. Perché il @thm:kumm-cyclic non scrive $L$ come $\mathbb{Q}(\sqrt[4]{a})$?
:::

::: exercise exr:kumm-x6-minus-2 {level=2}
Dimostra che il campo di spezzamento di $x^6 - 2$ su $\mathbb{Q}$ ha grado 12. Dimostra che il suo gruppo di Galois è l'intero gruppo delle applicazioni $k \mapsto ak + b$ di $\mathbb{Z}/6$ con $a \in (\mathbb{Z}/6)^\times$. Dai una catena di sottogruppi con quozienti abeliani.
:::

::: exercise exr:kumm-x7-minus-3 {level=2}
Trova l'ordine del gruppo di Galois di $x^7 - 3$ su $\mathbb{Q}$, e la sua serie derivata. Quale sottogruppo ha campo fisso $\mathbb{Q}(\zeta_7)$, e quale ha campo fisso $\mathbb{Q}(\sqrt[7]{3})$?
:::

::: exercise exr:kumm-pythagorean-triples {level=2}
1. Trova $m, n$ coprimi che danno le terne $(5, 12, 13)$, $(8, 15, 17)$ e $(20, 21, 29)$ tramite la @prop:kumm-pythagorean, a meno dell'ordine dei due cateti.
2. Dimostra che se $m, n$ sono coprimi e $m - n$ è dispari, allora $m^2 - n^2$, $2mn$ e $m^2 + n^2$ non hanno un fattore comune.
:::

::: exercise exr:kumm-casus-x3-3x-1 {level=2}
Applica la formula di Cardano a $x^3 - 3x + 1$. Dimostra che $u^3 = \omega$, così che $u$ è una radice cubica di una radice dell'unità. Scegli $u = e^{2\pi i/9}$ e trova le tre radici. Confronta con l'@ex:kumm-cyclic-cubic.
:::

::: exercise exr:kumm-norm-f9 {level=2}
Sia $\mathbb{F}_9 = \mathbb{F}_3[i]$ con $i^2 = -1$, e sia $\sigma$ l'automorfismo di Frobenius su $\mathbb{F}_3$. Dimostra che $N(\beta) = \beta^4$, ed elenca gli elementi di norma 1. Per ciascuno di essi trova $\gamma$ tale che $\beta = \gamma/\sigma(\gamma)$, come promette il @thm:kumm-hilbert90.
:::

::: exercise exr:kumm-artin-schreier-fp {level=2}
Sia $p$ un primo e $a \in \mathbb{F}_p$ con $a \neq 0$. Dimostra che $x^p - x - a$ è irriducibile su $\mathbb{F}_p$, e che il suo campo di spezzamento è $\mathbb{F}_{p^p}$. Dimostra che il generatore $\beta \mapsto \beta + 1$ della @prop:kumm-artin-schreier è una potenza dell'automorfismo di Frobenius, e trova quale potenza.
:::

::: exercise exr:kumm-compute-formulas {level=2 compute=true}
Usa `Cubic` e `Ferrari` del pacchetto `examples/A5/radicals` per risolvere i polinomi di terzo grado $x^3 + x^2 - 2x + 5$ e $x^3 - 3x^2 + 7$ e i polinomi di quarto grado $x^4 + x^3 + x^2 + x + 1$ e $x^4 + 5x^2 + 4$. Confronta i risultati con `NewtonRoots`, come fa il test `TestAgainstNewton`. Per il primo polinomio di quarto grado, verifica che le quattro radici sono le radici primitive quinte dell'unità.
:::

::: exercise exr:kumm-lean-x5-minus-2 {level=2 lean=true}
Mathlib dimostra che il gruppo di Galois di $x^n - a$ è risolubile su qualsiasi campo, nel lemma `gal_X_pow_sub_C_isSolvable`. Usalo per dimostrare che il gruppo di $x^5 - 2$ su $\mathbb{Q}$ è risolubile, il gruppo $F_{20}$ della @prop:kumm-x5-minus-2.

```lean
open Polynomial in
example : Group.IsSolvable ((X ^ 5 - C (2 : ℚ)).Gal) := by
  sorry
```
:::

::: lean exr:kumm-lean-x5-minus-2
:::

::: exercise exr:kumm-xp-minus-a {level=3}
Sia $K$ un campo di caratteristica 0, sia $p$ un primo e sia $a \in K$. Dimostra che $x^p - a$ è irriducibile su $K$ oppure ha una radice in $K$. (Sia $\alpha$ una radice in un campo di spezzamento. Se $g$ è un fattore monico di grado $d$ con $0 < d < p$, il suo termine noto è $\pm\eta\alpha^d$ per una radice $p$-esima dell'unità $\eta$. Usa $ud + vp = 1$.)
:::

::: exercise exr:kumm-same-field {level=3}
Sia $p$ un primo, sia $K$ di caratteristica 0 e contenga una radice primitiva $p$-esima dell'unità, e siano $a, b \in K$ non nulli e non potenze $p$-esime in $K$. Siano $\alpha^p = a$ e $\beta^p = b$ in un'estensione qualsiasi. Dimostra che $K(\alpha) = K(\beta)$ esattamente quando $b = a^kc^p$ per un certo $c \in K$ e qualche $k$ con $1 \leq k < p$.
:::

::: exercise exr:kumm-casus {level=3}
Sia $K \subseteq \mathbb{R}$ un campo, e sia $f \in K[x]$ un polinomio irriducibile di terzo grado con tre radici reali. Dimostra che nessuna radice di $f$ appartiene a un'estensione radicale $R/K$ con $R \subseteq \mathbb{R}$. Dunque per un polinomio irriducibile di terzo grado, come $x^3 - 3x + 1$ dell'@exr:kumm-casus-x3-3x-1, la deviazione di Cardano attraverso $\mathbb{C}$ non si può evitare. Per il polinomio riducibile dell'@ex:kumm-bombelli invece si può, poiché le sue radici appartengono a $\mathbb{Q}(\sqrt 3)$. (Aggiungi prima $\delta$. Prendi una torre radicale dentro $\mathbb{R}$ con esponenti primi, e il primo campo su cui $f$ ha una radice. Usa l'@exr:kumm-xp-minus-a.)
:::

::: exercise exr:kumm-prime-degree {level=3}
Sia $p \geq 5$ un primo, e sia $f \in \mathbb{Q}[x]$ irriducibile di grado $p$ con esattamente $p - 2$ radici reali. Dimostra che un $p$-ciclo e una trasposizione generano $S_p$, come fa l'@exr:solv-generate-s5 per $p = 5$. Deduci che il gruppo di Galois di $f$ è $S_p$, e che $f$ non è risolubile per radicali. Applica questo a $x^5 - 6x + 3$.
:::

::: exercise exr:kumm-ars-magna {level=4 source=cardano1545}
Nell'Ars Magna [@cardano1545], Cardano propose un problema che solo il metodo di Ferrari poteva risolvere. Dividi 10 in tre parti in proporzione continua, in modo che il prodotto della prima e della seconda sia 6.

1. Con la parte centrale $x$, dimostra che le parti sono $6/x$, $x$ e $x^3/6$, e che $x^4 + 6x^2 + 36 = 60x$.
2. Trova il polinomio di terzo grado in $m$ del metodo di Ferrari, la sua radice reale $m$ a quattro cifre decimali, e le due soluzioni reali $x$.
:::

::: exercise exr:kumm-lagrange-quartic {level=4 source=lagrange1771}
Lagrange [@lagrange1771] risolse il polinomio di quarto grado attraverso i tre valori di $x_1x_2 + x_3x_4$ sotto le permutazioni delle radici. Sia $f = x^4 + px^2 + qx + r$ con radici $x_1, \dots, x_4$, e poniamo $\varphi_1 = x_1x_2 + x_3x_4$, $\varphi_2 = x_1x_3 + x_2x_4$ e $\varphi_3 = x_1x_4 + x_2x_3$.

1. Dimostra che $\varphi_i = p - \theta_i$, con $\theta_i$ come nel @thm:kumm-quartic.
2. Deduci che le $\varphi_i$ sono le radici di $z^3 - pz^2 - 4rz + 4pr - q^2$.
3. Dimostra che lo stabilizzatore di $\varphi_1$ in $S_4$ è un gruppo diedrale di ordine 8.
:::
