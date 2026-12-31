---
title: Limiti al calcolatore
source: content/G13-schemes/11-flat-morphisms/10-flm-computing.md
source_hash: "c94af35f"
translator: agent
reviewed_by: ""
---

## L'ideale di un limite

Il @cor:flm-limit-ideal trasforma un limite piatto in una saturazione, e una [[groebner-basis|base di Gröbner]] la calcola.

::: algorithm alg:flm-limit (Il limite piatto e la sua funzione di Hilbert)
*Input:* polinomi $F_1, \dots, F_r \in k[t, x_0, \dots, x_n]$, omogenei in $x_0, \dots, x_n$, che definiscono una famiglia piatta su $t \neq 0$, e un grado massimo $d$. *Output:* generatori dell'ideale $J_0$ del limite piatto in $t = 0$, e le funzioni di Hilbert della fibra generale e di $J_0$ fino al grado $d$.

1. Aggiungi una variabile $u$ e calcola una base di Gröbner di $(F_1, \dots, F_r, 1 - ut)$ in ordine lessicografico con $u$ come variabile maggiore. Tieni gli elementi senza $u$.
2. Sostituisci $t = 0$ in questi elementi. I risultati diversi da $0$ generano $J_0$.
3. Calcola una base di Gröbner di $J_0$ e conta, per ogni $m \le d$, i monomi di grado $m$ che nessun monomio iniziale divide.
4. Fai lo stesso per $F_1, \dots, F_r$ sul campo $k(t)$.
:::

*Perché è corretto.* Sia $I = (F_1, \dots, F_r)$. L'anello $k[t, u, x_0, \dots, x_n]/(1 - ut)$ è $k[t, 1/t, x_0, \dots, x_n]$. Quindi un polinomio senza $u$ appartiene a $(I, 1 - ut)$ esattamente quando appartiene a $I k[t, 1/t, x_0, \dots, x_n]$, cioè a $(I : t^\infty)$. Per il @thm:grob-elimination il passo 1 trova generatori di questo ideale. Quindi il passo 2 è il @cor:flm-limit-ideal. I conteggi sono le funzioni di Hilbert per la @prop:grob-macaulay. Per l'@eq:flm-limit-hilbert i conteggi dei passi 3 e 4 devono essere uguali in ogni grado.

In `examples/G13/flat/` i passi 1 e 2 sono questa funzione, per $k = \mathbb{Q}$. Usa la saturazione `Quotient` del Capitolo 7.

```go file=examples/G13/flat/flat.go region=limit
// Limit returns generators of the ideal of the flat limit at t = 0. The polynomials fs in t, x_1, ..., x_n are forms in
// the x_i. The limit is given by forms in x_1, ..., x_n.
func Limit(n int, fs []groebner.Poly) []groebner.Poly {
    var out []groebner.Poly
    for _, f := range proj.Quotient(n+1, fs, 0) { // the ideal of all F with t^N F in (fs)
        var g groebner.Poly
        for _, s := range f {
            if s.E[0] == 0 { // the terms without t
                g = append(g, groebner.Term{C: s.C, E: s.E[1:]})
            }
        }
        if len(g) > 0 {
            out = append(out, g)
        }
    }
    return out
}
```

Per la cubica sghemba l'input è $z^2 - t^2w(x + w)$, $xz - tyw$, $yz - tx(x + w)$. La saturazione trova la forma cubica $y^2w - x^2(x + w)$, che si perderebbe ponendo subito $t = 0$. Il programma restituisce l'ideale dell'@eq:flm-cubic-limit e i valori $1, 4, 7, 10, 13, 16, 19$ nei gradi da $0$ a $6$, per tutte e due le fibre. Questo è $3m + 1$. Per le due rette i valori sono $1, 4, 6, 8, 10, 12, 14$, quindi $2m + 2$ per $m \ge 1$.

## Vettori fissi su un campo finito

Sia $q = p^n$. Il gruppo di Galois di $\mathbb{F}_q$ su $\mathbb{F}_p$ è generato da $\sigma(c) = c^p$. Quindi un'azione semilineare su $\mathbb{F}_q^d$ è data da un'unica applicazione $\Phi(v) = M\sigma(v)$ con una matrice $M$ di tipo $d \times d$, dove $\sigma$ agisce su ogni coordinata. La condizione $\Phi^n = \operatorname{id}$ è
$$ M \cdot \sigma(M) \cdot \sigma^2(M) \cdots \sigma^{n - 1}(M) = 1 . $$ {#eq:flm-norm}

::: algorithm alg:flm-descend (Vettori fissi di un'applicazione semilineare)
*Input:* una matrice $M$ su $\mathbb{F}_q$ con l'@eq:flm-norm. *Output:* una base su $\mathbb{F}_p$ dei vettori $v$ con $M\sigma(v) = v$.

1. Scegli una base $a_1, \dots, a_n$ di $\mathbb{F}_q$ su $\mathbb{F}_p$, e siano $e_1, \dots, e_d$ la base standard di $\mathbb{F}_q^d$.
2. Scrivi i vettori $M\sigma(a_ie_j) - a_ie_j$ nella base $a_le_m$. Questi sono le colonne di una matrice $nd \times nd$ su $\mathbb{F}_p$.
3. Calcola il nucleo di questa matrice per eliminazione.
:::

*Perché è corretto.* L'applicazione $\Phi - \operatorname{id}$ è lineare su $\mathbb{F}_p$, e il suo nucleo è l'insieme dei vettori fissi. Per il @thm:flm-galois il nucleo ha dimensione $d$ su $\mathbb{F}_p$, e la sua base è una base di $\mathbb{F}_q^d$ su $\mathbb{F}_q$. I test usano matrici invertibili casuali $g$ su $\mathbb{F}_4$, $\mathbb{F}_8$, $\mathbb{F}_9$ e $\mathbb{F}_{25}$ e $M = g\sigma(g)^{-1}$, e trovano $d$ ogni volta.

La condizione @eq:flm-norm è necessaria. Per $d = 1$ e $M = (c)$ su $\mathbb{F}_9$ un vettore $v \neq 0$ è fisso se $cv^2 = 1$. Questo ha soluzione solo per i quattro quadrati $c$ in $\mathbb{F}_9^\times$. Sono gli elementi con $c \cdot c^3 = 1$, come dice l'@eq:flm-norm.

::: check chk:flm-computing
1. Esegui il passo 1 e il passo 2 a mano per il punto $(t : 1)$ in $\mathbb{P}^1$ e per $F = tx_0 - t^2x_1$.
2. Perché le equazioni devono essere omogenee? Prendi $F_1 = tx - 1$ sulla retta affine e rendila omogenea.
3. Trova una base dei vettori fissi per $q = 4$, $d = 1$ e $M = (\omega)$ con $\omega^2 + \omega + 1 = 0$.
4. Supponi che i conteggi dei passi 3 e 4 siano diversi per qualche $m$. Che cosa dimostra questo sul programma o sul suo input?
:::
