---
title: Algebre di gruppo dei gruppi ciclici
source: content/A6-modules/10-semisimple-modules/05-ssm-cyclic.md
source_hash: "67c98fe8"
translator: agent
reviewed_by: ""
---

## Quando l'algebra di gruppo è semisemplice?

Sia $C_n = \langle g \rangle$ il gruppo ciclico di ordine $n$ e $k$ un campo. Per il Capitolo 1, $k[C_n] \cong k[x]/(x^n - 1)$, con $g \mapsto x$ (@def:lmod-group-algebra). Un $k[C_n]$-modulo è uno spazio vettoriale $V$ con un operatore $A$, l'azione di $g$, tale che $A^n = I$ (@prop:lmod-group-action). I suoi sottomoduli sono i sottospazi invarianti per $A$. Quindi valgono i risultati sugli operatori.

::: theorem thm:ssm-cyclic-group (L'algebra di gruppo di un gruppo ciclico) {lean="none: this library has only one direction of part 1, and not the splitting over the rational numbers"}
Sia $k$ un campo e $n \geq 1$.

1. $k[C_n]$ è un modulo semisemplice su se stesso esattamente quando $\operatorname{char} k$ non divide $n$.
2. Se $\operatorname{char} k \nmid n$, allora ogni $k[C_n]$-modulo di dimensione finita su $k$ è semisemplice.
3. Su $\mathbb{Q}$, $\mathbb{Q}[C_n] \cong \prod_{d \mid n} \mathbb{Q}[x]/(\Phi_d)$. I fattori sono campi di dimensione $\varphi(d)$ e sono $\mathbb{Q}[C_n]$-moduli semplici, due a due non isomorfi.
:::

Qui $\Phi_d$ è il polinomio ciclotomico, il prodotto di $x - \zeta$ sulle radici dell'unità complesse $\zeta$ di ordine esattamente $d$. La dimostrazione richiama i fatti che ci servono su di esso.

::: proof
1. Sia $f = x^n - 1$. La moltiplicazione per $x$ su $k[x]/(f)$ è un operatore il cui polinomio minimo è $f$, poiché $(f)$ è l'annullatore del modulo $k[x]/(f)$ (@prop:canf-annihilator-minpoly). I suoi sottomoduli su $k[x]$ e su $k[C_n]$ coincidono. Quindi per il @thm:ssm-operator, $k[C_n]$ è semisemplice esattamente quando $f$ non ha fattori quadrati.

Se $\operatorname{char} k \nmid n$, allora $n \neq 0$ in $k$, e $f' = n x^{n-1}$. Da $x f' - n f = n$ si ricava $\gcd(f, f') = 1$. Se $q^2$ dividesse $f$, allora $q$ dividerebbe anche $f'$ (@lem:irrt-squarefree), quindi $f$ non ne ha. Se $\operatorname{char} k = p$ divide $n = pm$, allora $x^n - 1 = (x^m - 1)^p$, poiché la $p$-esima potenza è additiva in caratteristica $p$. Quindi $x^m - 1$ è un fattore quadrato di $f$.

2. Sia $V$ un modulo di questo tipo e $A$ l'azione di $g$. Poiché $A^n = I$, il polinomio minimo $m_A$ divide $x^n - 1$. Per il punto 1 non ha fattori quadrati, quindi $V_A$ è semisemplice per il @thm:ssm-operator. I $k[C_n]$-sottomoduli di $V$ sono i suoi $k[x]$-sottomoduli.

3. Ogni radice complessa di $x^n - 1$ ha un ordine $d$ con $d \mid n$. Raggruppando le radici per ordine si ottiene $x^n - 1 = \prod_{d \mid n} \Phi_d$, e $\deg \Phi_d = \varphi(d)$. I $\Phi_d$ hanno coefficienti razionali e sono irriducibili su $\mathbb{Q}$ (@thm:cycl-irreducible). Sono distinti, quindi a due a due coprimi. Il teorema cinese dei resti (@thm:rcrt-crt) dà l'isomorfismo di anelli. Ogni fattore $\mathbb{Q}[x]/(\Phi_d)$ è un campo e un $\mathbb{Q}[x]$-modulo semplice. Il suo annullatore è $(\Phi_d)$, quindi due fattori diversi non sono mai isomorfi.
:::

La dimostrazione del punto 1 dice di più: i $k[x]/(q)$, al variare dei fattori irriducibili $q$ di $x^n - 1$, sono gli addendi semplici di $k[C_n]$. La @fig:ssm-cyclic li mostra per $n = 6$, il caso di apertura:
$$ x^6 - 1 = (x - 1)(x + 1)(x^2 + x + 1)(x^2 - x + 1) , $$ {#eq:ssm-x6}
quindi $\mathbb{Q}[C_6] \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(\omega) \times \mathbb{Q}(\omega)$, con $\omega = e^{2\pi i/3}$. L'ultimo fattore è $\mathbb{Q}[x]/(\Phi_6)$, e $\Phi_6$ ha la radice $-\omega$, che genera anch'essa $\mathbb{Q}(\omega)$. I campi sono uguali, ma i moduli non sono isomorfi: $g$ agisce sul terzo fattore con $g^3 = 1$ e sul quarto con $g^3 = -1$.

::: figure fig:ssm-cyclic {fig=a6-ssm-cyclic width=0.75}
Le sei radici di $x^6 - 1$ sulla circonferenza goniometrica, raggruppate per ordine $d$. La radice $1$ di $\Phi_1$ e la radice $-1$ di $\Phi_2$ danno ciascuna un addendo di dimensione $1$. Le radici $\omega, \omega^2$ di $\Phi_3$ e $-\omega, -\omega^2$ di $\Phi_6$ danno ciascuna un addendo di dimensione $2$.
:::

Su $\mathbb{C}$ il polinomio $x^n - 1$ ha $n$ radici distinte $\zeta^j$, con $\zeta = e^{2\pi i/n}$. Quindi $\mathbb{C}[C_n] \cong \mathbb{C}^n$ e i moduli semplici sono le rette su cui $g$ agisce come $\zeta^j$. Le rette si possono scrivere esplicitamente. Per $0 \leq j < n$ sia
$$ e_j = \frac{1}{n} \sum_{t=0}^{n-1} \zeta^{-jt} g^t . $$ {#eq:ssm-fourier}
Uno spostamento dell'indice $t$ dà $g e_j = \zeta^j e_j$. Quindi $g^t e_l = \zeta^{lt} e_l$, e $e_j e_l = \frac{1}{n} \sum_t \zeta^{(l - j)t} e_l = \delta_{jl} e_l$. La somma $\sum_j \zeta^{-jt}$ vale $n$ per $t = 0$ e $0$ altrimenti, quindi $\sum_j e_j = 1$. Quindi $\mathbb{C}[C_n] = \bigoplus_j \mathbb{C} e_j$, e le coordinate di un elemento nella base $e_j$ sono la sua trasformata discreta di Fourier. Per $n = 2$ i due idempotenti sono $(1 + g)/2$ e $(1 - g)/2$. Su $\mathbb{F}_p$ con $p \nmid n$, A4 ha trovato i fattori: $\Phi_d$ si spezza in $\varphi(d)/e$ fattori irriducibili di grado $e$, l'ordine di $p$ modulo $d$ (@prop:irrt-cyclotomic-mod-q). Per esempio, $x^7 - 1 = (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1)$ su $\mathbb{F}_2$, quindi $\mathbb{F}_2[C_7] \cong \mathbb{F}_2 \times \mathbb{F}_8 \times \mathbb{F}_8$.

::: algorithm alg:ssm-cyclic (Gli addendi semplici dell'algebra di un gruppo ciclico) {lean="none: the proof that the method is correct needs the factors of x^n - 1 by cyclotomic polynomials over the rationals and over finite fields, a long argument that is not in Lean yet"}
Ingressi: $n \geq 1$, e $p = 0$ per il campo $\mathbb{Q}$ oppure un primo $p$ per $\mathbb{F}_p$. Uscita: le dimensioni degli addendi semplici di $k[C_n]$, oppure «non semisemplice».

1. se $p > 0$ e $p \mid n$: restituisci «non semisemplice»
2. se $p = 0$: restituisci l'elenco dei $\varphi(d) = \deg \Phi_d$ per $d \mid n$
3. scomponi $x^n - 1$ su $\mathbb{F}_p$ e restituisci i gradi dei fattori
:::

La funzione `Dims` in `examples/A6/semisimple` segue l'algoritmo. Troviamo $\Phi_d$ con la divisione di A4 (`irreducible.Cyclotomic`) e scomponiamo su $\mathbb{F}_p$ con la ricerca di A4 (`irreducible.FactorFp`):

```go file=examples/A6/semisimple/semisimple.go region=cyclic
if p > 0 && n%p == 0 {
    return nil, false // x^n - 1 = (x^(n/p) - 1)^p has a square factor
}
if p == 0 {
    for d := 1; d <= n; d++ {
        if n%d == 0 {
            dims = append(dims, irreducible.Cyclotomic(d).Deg()) // phi(d)
        }
    }
    return dims, true
}
f := fpoly.Monomial(p, 1, n).Sub(fpoly.New(p, 1))
for _, g := range irreducible.FactorFp(f) {
    dims = append(dims, g.Deg())
}
return dims, true
```

I test verificano le dimensioni su $\mathbb{Q}$ per $n \leq 30$, e i gradi su $\mathbb{F}_2$, $\mathbb{F}_3$ e $\mathbb{F}_5$ confrontandoli con gli ordini di $p$.

## Il più piccolo caso che non funziona

::: proposition prop:ssm-f2-c2 (L'algebra di gruppo di $C_2$ su $\mathbb{F}_2$) {lean="none: the list of all submodules needs the group algebra as a concrete type and a case check, a long computation that is not in Lean yet"}
L'anello $\mathbb{F}_2[C_2] = \{0, 1, g, 1 + g\}$ ha esattamente tre sottomoduli come modulo su se stesso: $0$, $L = \{0, 1 + g\}$ e l'anello intero. Quindi $L$ non ha complemento e $\mathbb{F}_2[C_2]$ non è semisemplice.
:::

::: proof
Un sottomodulo che contiene $1$ o $g$ contiene $g \cdot g = 1$, quindi è l'anello intero. Quindi un sottomodulo proprio è contenuto in $\{0, 1 + g\}$, e $L$ è un sottomodulo, poiché $g(1 + g) = g + 1$. Un complemento di $L$ sarebbe un sottomodulo $N$ con $N \cap L = 0$ e $N \neq 0$, e non esiste nessuno.
:::

Nel linguaggio del teorema, $x^2 - 1 = (x + 1)^2$ su $\mathbb{F}_2$, e $\mathbb{F}_2[C_2] \cong \mathbb{F}_2[x]/((x + 1)^2)$. L'azione di $g$ sulla base $1, g$ è la matrice $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, con l'unica retta invariante generata da $1 + g$ (@fig:ssm-not-semisimple). È simile alla matrice di Jordan $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, poiché $g$ agisce con $(g - 1)^2 = 0$ e $g \neq 1$.

::: figure fig:ssm-not-semisimple {fig=a6-ssm-not-semisimple width=0.8}
A sinistra: i quattro elementi di $\mathbb{F}_2[C_2]$. La moltiplicazione per $g$ scambia $1$ e $g$, e fissa $0$ e $1 + g$. A destra: i tre sottomoduli, una catena. Quello centrale, $L = \{0, 1 + g\}$, è semplice e non ha complemento.
:::

Per ogni gruppo finito $G$, il teorema di Maschke afferma che $k[G]$ è semisemplice quando $\operatorname{char} k$ non divide $|G|$ [@maschke1899]. Il punto 1 del @thm:ssm-cyclic-group è il caso di un gruppo ciclico, insieme al viceversa. A8 dimostra il teorema per ogni gruppo finito, e l'@exr:ssm-maschke1899 dà il passo principale.

::: check chk:ssm-cyclic
1. Scrivi $\mathbb{C}[C_3]$ e $\mathbb{Q}[C_3]$ come prodotti di campi.
2. $\mathbb{F}_3[C_3]$ è semisemplice? E $\mathbb{F}_2[C_3]$?
3. Trova le dimensioni degli addendi semplici di $\mathbb{Q}[C_8]$.
:::
