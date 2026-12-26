---
title: Forme reali
source: content/A9-lie-algebras/04-killing-form/08-kill-real-forms.md
source_hash: "040dc89d"
translator: agent
reviewed_by: ""
---

Su $\mathbb{C}$ una forma simmetrica non degenere di data dimensione ha sempre la stessa espressione in una base opportuna. Su $\mathbb{R}$ essa possiede una segnatura e, per la forma di Killing, questa è un invariante dell'algebra di Lie.

## La segnatura è un invariante

::: proposition prop:kill-iso (Gli isomorfismi conservano la forma di Killing)
Sia $\varphi \colon L \to L'$ un isomorfismo di algebre di Lie su un campo $k$. Allora $\kappa_{L'}(\varphi(x), \varphi(y)) = \kappa_L(x, y)$ per ogni $x, y \in L$. Se $k = \mathbb{R}$, allora $\kappa_L$ e $\kappa_{L'}$ hanno la stessa segnatura.
:::

::: proof
Per $z \in L'$, $[\varphi(x), z] = \varphi([x, \varphi^{-1}(z)])$. Quindi $\operatorname{ad} \varphi(x) = \varphi \operatorname{ad} x\, \varphi^{-1}$ e
$$ \operatorname{tr}(\operatorname{ad} \varphi(x) \operatorname{ad} \varphi(y)) = \operatorname{tr}(\varphi \operatorname{ad} x \operatorname{ad} y\, \varphi^{-1}) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y) . $$
Sia $k = \mathbb{R}$. Un sottospazio $U$ di $L$ su cui $\kappa_L(x, x) > 0$ per $x \neq 0$ viene mandato in un sottospazio $\varphi(U)$ con la stessa proprietà, e viceversa tramite $\varphi^{-1}$. Lo stesso vale con $< 0$. Per il teorema di Sylvester (@thm:form-sylvester) la segnatura è la coppia delle dimensioni massime di tali sottospazi.
:::

::: lean prop:kill-iso
:::

Scriviamo la segnatura come coppia (numero di quadrati positivi, numero di quadrati negativi), come nella @def:form-signature. Per $\mathfrak{sl}_2(\mathbb{R})$, i vettori $h$, $e + f$ e $e - f$ sono ortogonali rispetto a $\kappa$, con valori $8$, $8$ e $-8$. Per $\mathfrak{so}_3$ si ha $\kappa(u, u) = -2|u|^2$. Quindi le segnature sono $(2, 1)$ e $(0, 3)$ (@fig:kill-signature).

::: figure fig:kill-signature {fig=a9-kill-signature width=0.95}
Le superfici $\kappa(x, x) = -1$. A sinistra (a): in $\mathfrak{so}_3$ con coordinate $u_1, u_2, u_3$ è $2(u_1^2 + u_2^2 + u_3^2) = 1$, una sfera di raggio $1/\sqrt2$. A destra (b): in $\mathfrak{sl}_2(\mathbb{R})$, per $x = ph + q(e + f) + r(e - f)$, è $8(r^2 - p^2 - q^2) = 1$, un iperboloide a due falde attorno all'asse $r$.
:::

La [[complexification|complessificazione]] di un'algebra di Lie reale $L$ è lo spazio vettoriale complesso $L_{\mathbb{C}}$ della @def:tp-complexification, con l'estensione bilineare complessa del prodotto di Lie.

::: corollary cor:kill-real-forms (Due algebre reali con una complessificazione) {lean="none: needs real forms and complexification of Lie algebras, which Mathlib does not have"}
Le algebre di Lie reali $\mathfrak{sl}_2(\mathbb{R})$ e $\mathfrak{so}_3$ non sono isomorfe, ma le loro complessificazioni sono entrambe isomorfe a $\mathfrak{sl}_2(\mathbb{C})$.
:::

::: proof
Le segnature $(2, 1)$ e $(0, 3)$ sono diverse, quindi per la @prop:kill-iso le algebre non sono isomorfe. La base $e$, $h$, $f$ di $\mathfrak{sl}_2(\mathbb{R})$ è una base complessa della sua complessificazione, con i prodotti di Lie di $\mathfrak{sl}_2(\mathbb{C})$. Per $\mathfrak{so}_3$ l'isomorfismo è nell'esempio successivo.
:::

::: example ex:kill-same-complexification (La complessificazione di $\mathfrak{so}_3$)
Siano $e_1, e_2, e_3$ la base di $\mathfrak{so}_3$ con $[e_1, e_2] = e_3$, $[e_2, e_3] = e_1$, $[e_3, e_1] = e_2$. Nella complessificazione poniamo $h' = 2ie_3$, $e' = e_1 + ie_2$ e $f' = -e_1 + ie_2$. Formano una base complessa e
$$ \begin{aligned} [h', e'] &= 2i[e_3, e_1] - 2[e_3, e_2] = 2ie_2 + 2e_1 = 2e', \\ [h', f'] &= -2i[e_3, e_1] - 2[e_3, e_2] = -2ie_2 + 2e_1 = -2f', \\ [e', f'] &= i[e_1, e_2] - i[e_2, e_1] = 2ie_3 = h' . \end{aligned} $$
Quindi $e \mapsto e'$, $h \mapsto h'$, $f \mapsto f'$ è un isomorfismo da $\mathfrak{sl}_2(\mathbb{C})$. La forma di Killing coincide: $\kappa(h', h') = (2i)^2 \cdot (-2) = 8$. Il fattore $i$ trasforma un quadrato negativo in uno positivo.
:::

## Calcolo della segnatura

L'eliminazione simmetrica dell'@alg:form-inertia determina la segnatura usando solo aritmetica razionale.

::: algorithm alg:kill-signature (La segnatura di una forma simmetrica)
Ingressi: la matrice simmetrica su $\mathbb{Q}$ di una forma in una base $x_1, \dots, x_d$. Uscita: il numero di elementi diagonali positivi, negativi e nulli in una base ortogonale.

1. Cerca un vettore di base $x_p$ con $(x_p, x_p) \neq 0$. Se non ce ne sono, cerca $i < j$ con $(x_i, x_j) \neq 0$, sostituisci $x_i$ con $x_i + x_j$ e poni $p = i$. Ora $(x_i, x_i)$ è il doppio del vecchio $(x_i, x_j)$. Se non esiste alcuna coppia di questo tipo, la forma sui vettori rimasti è $0$. Contali allora come zeri e fermati.
2. Conta il segno di $(x_p, x_p)$.
3. Sostituisci ogni altro $x_i$ con $x_i - \frac{(x_i, x_p)}{(x_p, x_p)} x_p$, che è ortogonale a $x_p$, ed elimina $x_p$. Torna al passo 1 con i vettori rimasti.
:::

I conti non dipendono dalle scelte, per il @thm:form-sylvester. Il programma conserva solo la matrice `a` della forma.

```go file=examples/A9/killing/killing.go region=signature
for len(a) > 0 {
    p := pivot(a) // the first p with a[p][p] != 0, or -1
    if p < 0 {
        i, j := entry(a) // the first i < j with a[i][j] != 0, or -1, -1
        if i < 0 {
            break // the form that is left is 0
        }
        addVector(a, i, j) // x_i becomes x_i + x_j, and a[i][i] becomes 2 a[i][j]
        p = i
    }
    if a[p][p].Sign() > 0 {
        plus++
    } else {
        minus++
    }
    a = split(a, p) // the form on the orthogonal space of x_p
}
return plus, minus, len(a)
```

Il pacchetto Go produce la tabella seguente. L'ultima riga considera l'algebra complessa $\mathfrak{sl}_2(\mathbb{C})$ come algebra reale di dimensione $6$, con base $e, h, f, ie, ih, if$.

| Algebra di Lie reale | dimensione | segnatura di $\kappa$ |
| --- | --- | --- |
| $\mathfrak{so}_3$ | $3$ | $(0, 3)$ |
| $\mathfrak{sl}_2(\mathbb{R})$ | $3$ | $(2, 1)$ |
| $\mathfrak{so}_4$ | $6$ | $(0, 6)$ |
| $\mathfrak{sl}_3(\mathbb{R})$ | $8$ | $(5, 3)$ |
| $\mathfrak{so}_5$ | $10$ | $(0, 10)$ |
| $\mathfrak{sl}_2(\mathbb{C})$ su $\mathbb{R}$ | $6$ | $(3, 3)$ |

## Forme di Killing definite negative

Per $n \ge 3$, la forma $\kappa(x, x) = (n - 2)\operatorname{tr}(x^2) = -(n - 2)\sum_{i,j} x_{ij}^2$ su $\mathfrak{so}_n$ su $\mathbb{R}$ è definita negativa. Sia $L$ un'algebra di Lie reale qualsiasi la cui forma di Killing sia definita negativa. Allora $L$ è semisemplice, oppure $0$, e $-\kappa$ è un prodotto scalare su $L$. Per l'@eq:kill-skew ogni $\operatorname{ad} x$ è una matrice antisimmetrica in una base ortonormale rispetto a $-\kappa$. Quindi $\operatorname{ad} x$ è diagonalizzabile su $\mathbb{C}$ con autovalori immaginari (@cor:spec-real-normal-form). Per $x \neq 0$ non è nilpotente, poiché $\operatorname{tr}((\operatorname{ad} x)^2) = \kappa(x, x) < 0$. In $\mathfrak{sl}_2(\mathbb{R})$ l'applicazione $\operatorname{ad} e$ è nilpotente.

Un'algebra di Lie reale $L$ si dice una forma reale di un'algebra di Lie complessa $M$ quando $L_{\mathbb{C}} \cong M$. Quindi $\mathfrak{sl}_2(\mathbb{C})$ ha le forme reali $\mathfrak{sl}_2(\mathbb{R})$ e $\mathfrak{so}_3$. Cartan classificò le forme reali di tutte le algebre di Lie complesse semplici. Questo libro non usa la sua classificazione. Dal Capitolo 5 in poi lavoriamo su $\mathbb{C}$.

::: check chk:kill-real-forms
1. Trova la segnatura di $\kappa$ su $\mathfrak{so}_3 \times \mathfrak{sl}_2(\mathbb{R})$.
2. $\mathfrak{sl}_2(\mathbb{C})$ su $\mathbb{R}$ è isomorfa a $\mathfrak{so}_4$? È isomorfa a $\mathfrak{sl}_2(\mathbb{R}) \times \mathfrak{sl}_2(\mathbb{R})$?
3. L'algebra reale $\mathfrak{b}_2$ ha la matrice dell'@ex:kill-b2. Quale segnatura restituisce l'@alg:kill-signature?
:::
