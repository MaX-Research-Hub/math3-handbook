---
title: Algebrico su algebrico
source: content/A5-galois-theory/01-field-extensions/07-fext-finite-algebraic.md
source_hash: "240fc032"
translator: agent
reviewed_by: ""
---

$\sqrt 2 + \sqrt[3]{3}$ è algebrico su $\mathbb{Q}$? L'@ex:fext-sqrt2-cbrt3 ne ha trovato il grado, quindi sì. Ma una somma di due numeri algebrici di grado 5 e 7 sarebbe più difficile da trattare a mano. Questa sezione mostra che somme, prodotti e quozienti di elementi algebrici sono sempre algebrici, e lo fa senza calcolare un singolo polinomio. Lo strumento è l'algebra lineare: in uno spazio di dimensione finita, le potenze di un elemento non possono restare indipendenti.

## Le estensioni finite sono algebriche

::: theorem thm:fext-finite-algebraic (Un'estensione finita è algebrica)
Sia $L/K$ un'estensione finita di grado $n$. Allora ogni $\alpha \in L$ è algebrico su $K$, e il suo grado divide $n$.
:::

::: proof
Gli $n + 1$ elementi $1, \alpha, \dots, \alpha^n$ dello spazio $L$ di dimensione $n$ sono linearmente dipendenti su $K$. Una dipendenza $c_0 + c_1\alpha + \dots + c_n\alpha^n = 0$ con qualche $c_i \neq 0$ dà un polinomio non nullo che ha $\alpha$ come radice. Il grado divide $n$ per il @cor:fext-degree-divides.
:::

::: lean thm:fext-finite-algebraic
:::

La dimostrazione è anche un metodo. Scrivi le potenze di $\alpha$ in una base di $L$ e fermati alla prima potenza che dipende dalle precedenti. I coefficienti di quella dipendenza danno il polinomio minimo, poiché nessun polinomio di grado minore ha $\alpha$ come radice.

::: algorithm alg:fext-minpoly (Il polinomio minimo tramite la prima dipendenza lineare)
1. Poni $v_0 = 1$, espresso in una base di $L$ su $K$
2. per $k = 1, 2, \dots$
3. | calcola $v_k = \alpha v_{k-1}$, le coordinate di $\alpha^k$
4. | se $v_k = \sum_{i < k} c_iv_i$ per alcuni $c_i \in K$
5. | | restituisci $x^k - c_{k-1}x^{k-1} - \dots - c_0$
:::

::: example ex:fext-minpoly-sqrt23 (Il polinomio minimo di √2 + √3)
Sia $\theta = \sqrt 2 + \sqrt 3$. Nella base $1, \sqrt 2, \sqrt 3, \sqrt 6$ di $\mathbb{Q}(\sqrt 2, \sqrt 3)$ le potenze di $\theta$ sono

| potenza | $1$ | $\sqrt 2$ | $\sqrt 3$ | $\sqrt 6$ |
|---|---|---|---|---|
| $\theta^0$ | 1 | 0 | 0 | 0 |
| $\theta^1$ | 0 | 1 | 1 | 0 |
| $\theta^2$ | 5 | 0 | 0 | 2 |
| $\theta^3$ | 0 | 11 | 9 | 0 |
| $\theta^4$ | 49 | 0 | 0 | 20 |

Le prime quattro righe sono indipendenti: le righe $\theta^1$ e $\theta^3$ usano solo $\sqrt 2$ e $\sqrt 3$, con determinante $1 \cdot 9 - 1 \cdot 11 = -2$, e le righe $\theta^0$ e $\theta^2$ usano solo $1$ e $\sqrt 6$. L'ultima riga è $10\,\theta^2 - \theta^0$, poiché $10 \cdot 5 - 1 = 49$ e $10 \cdot 2 = 20$. Quindi $\theta^4 = 10\theta^2 - 1$, e
$$ m_\theta = x^4 - 10x^2 + 1 . $$
:::

La funzione `MinPoly` del pacchetto applica questo metodo con razionali esatti. Conserva ogni vettore ridotto insieme alla combinazione di potenze che lo ha prodotto, così la dipendenza emerge dall'eliminazione senza costi aggiuntivi.

```go file=examples/A5/numfield/numfield.go region=minpoly
v, comb := pw, poly.FromRats(xk)
for _, r := range rows {
    if c := v[r.pivot]; c.Sign() != 0 {
        f := new(big.Rat).Set(c)
        v = a.Sub(v, a.Scale(f, r.v))
        comb = poly.Sub(comb, poly.Scale(f, r.comb))
    }
}
p := 0
for p < len(v) && v[p].Sign() == 0 {
    p++
}
if p == len(v) {
    return poly.Monic(comb)
}
f := new(big.Rat).Inv(v[p])
rows = append(rows, row{a.Scale(f, v), poly.Scale(f, comb), p})
```

## Un numero finito di generatori algebrici

::: proposition prop:fext-finite-generated (Finito significa generato da un numero finito di elementi algebrici)
Un'estensione $L/K$ è finita esattamente quando $L = K(\alpha_1, \dots, \alpha_r)$ per un numero finito di elementi $\alpha_i$ algebrici su $K$. In tal caso
$$ [L : K] \le \prod_{i=1}^r \deg m_{\alpha_i, K} . $$
:::

::: proof
Se $L/K$ è finita, una base $\alpha_1, \dots, \alpha_r$ genera $L$, e i suoi elementi sono algebrici per il @thm:fext-finite-algebraic. Viceversa, poni $K_0 = K$ e $K_i = K_{i-1}(\alpha_i)$, così che $K_r = L$ per la @prop:fext-adjoin-quotients. L'elemento $\alpha_i$ è radice di $m_{\alpha_i, K}$, un polinomio a coefficienti in $K \subseteq K_{i-1}$. Quindi il suo polinomio minimo su $K_{i-1}$ divide $m_{\alpha_i, K}$, e $[K_i : K_{i-1}] \le \deg m_{\alpha_i, K}$ per il @thm:fext-degree-minpoly. Per la legge della torre basta moltiplicare queste limitazioni.
:::

::: lean prop:fext-finite-generated
:::

## Gli elementi algebrici formano un campo

::: theorem thm:fext-algebraic-subfield (Gli elementi algebrici formano un sottocampo)
Sia $L/K$ un'estensione. Gli elementi di $L$ che sono algebrici su $K$ formano un campo intermedio di $L/K$. Se $\alpha$ e $\beta$ sono algebrici di grado $d$ ed $e$, allora $\alpha + \beta$, $\alpha - \beta$, $\alpha\beta$ e, per $\beta \neq 0$, $\alpha/\beta$ sono algebrici di grado al più $de$.
:::

::: proof
Il campo $K(\alpha, \beta)$ è finito su $K$ di grado al più $de$, per la @prop:fext-finite-generated. Contiene i quattro elementi, e questi sono algebrici di grado al più $de$ per il @thm:fext-finite-algebraic. Gli elementi di $K$ sono algebrici, quindi l'insieme contiene $K$, ed è chiuso rispetto alle operazioni del campo.
:::

::: lean thm:fext-algebraic-subfield
:::

Il teorema non dice quale sia il polinomio di $\alpha + \beta$. Dice solo che esiste uno, di grado al più $de$. Per trovarlo, esegui l'@alg:fext-minpoly in $K(\alpha, \beta)$, con la base dei prodotti $\alpha^i\beta^j$; è così che `numfield` trova il polinomio di grado 6 di $\sqrt 2 + \sqrt[3]{3}$ (@exr:fext-sqrt2-cbrt3-minpoly). Il grado può essere minore di $de$: $\sqrt 2 + (-\sqrt 2) = 0$ ha grado 1.

::: example ex:fext-algebraic-numbers (Il campo dei numeri algebrici)
Prendi $L = \mathbb{C}$ e $K = \mathbb{Q}$. Per il @thm:fext-algebraic-subfield, gli [[algebraic-number|numeri algebrici]] formano un sottocampo di $\mathbb{C}$, indicato con $\overline{\mathbb{Q}}$. Contiene $\sqrt 2$, $i$, $\omega$ e $\sqrt[3]{2}$, quindi contiene ogni numero costruito a partire da questi mediante le quattro operazioni, come $(1 + \sqrt[3]{2})/(i - \sqrt 2)$. La @fig:fext-algebraic-numbers mostra le radici di alcuni polinomi a coefficienti interi di piccolo grado, una piccola parte di $\overline{\mathbb{Q}}$. Il Capitolo 11 dimostra che $\overline{\mathbb{Q}}$ è algebricamente chiuso.
:::

::: figure fig:fext-algebraic-numbers {fig=a5-fext-algebraic-numbers width=0.9}
Le radici complesse dei polinomi $a_3x^3 + a_2x^2 + a_1x + a_0$ con coefficienti interi $|a_i| \le 3$, non tutti $a_1, a_2, a_3$ nulli, colorate per grado su $\mathbb{Q}$: grado 1 sulla retta reale, grado 2 e grado 3. La figura è simmetrica rispetto all'asse reale, poiché il complesso coniugato di una radice è una radice.
:::

::: pitfall pit:fext-algebraic-not-finite (Algebrico non significa finito)
Ogni elemento di $\overline{\mathbb{Q}}$ è algebrico su $\mathbb{Q}$, ma $[\overline{\mathbb{Q}} : \mathbb{Q}]$ è infinito. Per ogni $n \ge 1$, il polinomio $x^n - 2$ è irriducibile per il criterio di Eisenstein con $p = 2$ (@thm:irrt-eisenstein), quindi $\sqrt[n]{2}$ ha grado $n$, e $[\overline{\mathbb{Q}} : \mathbb{Q}] \ge n$ per il @cor:fext-degree-divides. Il @thm:fext-finite-algebraic vale solo in un senso.
:::

## Torri di estensioni algebriche

::: theorem thm:fext-algebraic-tower (Algebrico su algebrico è algebrico)
Siano $K \subseteq E \subseteq L$ campi. Supponi che ogni elemento di $E$ sia algebrico su $K$, e che $\alpha \in L$ sia algebrico su $E$. Allora $\alpha$ è algebrico su $K$.
:::

::: proof
Sia $m_{\alpha, E} = x^n + c_{n-1}x^{n-1} + \dots + c_0$, con i $c_i$ in $E$. Questi sono algebrici su $K$, quindi $E' = K(c_0, \dots, c_{n-1})$ è finito su $K$ per la @prop:fext-finite-generated. L'elemento $\alpha$ è radice di un polinomio a coefficienti in $E'$, quindi $E'(\alpha)$ è finito su $E'$. Per la legge della torre, $E'(\alpha)$ è finito su $K$, e $\alpha$ è algebrico su $K$ per il @thm:fext-finite-algebraic.
:::

::: lean thm:fext-algebraic-tower
:::

::: example ex:fext-nested-root (Una radice quadrata annidata)
Sia $\alpha = \sqrt{1 + \sqrt 2}$. È radice di $x^2 - (1 + \sqrt 2)$ su $E = \mathbb{Q}(\sqrt 2)$, e $E$ è algebrico su $\mathbb{Q}$. Quindi $\alpha$ è algebrico su $\mathbb{Q}$, e la dimostrazione dice che il suo grado è al più $2 \cdot 2 = 4$. Qui il polinomio è facile da trovare: $\alpha^2 - 1 = \sqrt 2$ dà $(\alpha^2 - 1)^2 = 2$, quindi $\alpha$ è radice di $x^4 - 2x^2 - 1$.
:::

Quindi i numeri che possiamo scrivere con interi, le quattro operazioni e radici di qualsiasi ordine sono tutti algebrici. Il Capitolo 9 mostra che il viceversa non vale: le radici di $x^5 - 4x + 2$ sono algebriche, e nessuna di esse può essere scritta in questo modo.

::: check chk:fext-finite-algebraic
1. Dai una limitazione superiore per il grado di $\sqrt 3 + \sqrt[4]{5}$ su $\mathbb{Q}$ senza calcolare un polinomio.
2. $\sqrt[3]{2 + \sqrt 5}$ è algebrico su $\mathbb{Q}$? Dai un polinomio non nullo che lo ha come radice.
3. L'insieme dei numeri reali algebrici su $\mathbb{Q}$ è un campo? È un'estensione finita di $\mathbb{Q}$?
:::
