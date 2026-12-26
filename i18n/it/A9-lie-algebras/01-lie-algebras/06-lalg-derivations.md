---
title: Derivazioni
source: content/A9-lie-algebras/01-lie-algebras/06-lalg-derivations.md
source_hash: "32f3b257"
translator: agent
reviewed_by: ""
---

La Sezione 1.2 ha trovato la regola del prodotto $(fg)' = f'g + fg'$ per l'applicazione $z \mapsto [x, z]$. Questa sezione studia tutte le applicazioni lineari con questa regola.

## Derivazioni e derivazioni interne

::: definition def:lalg-derivation (Derivazione)
Una **derivazione di un'algebra di Lie** $L$ è un'applicazione lineare $D : L \to L$ tale che $D[x, y] = [Dx, y] + [x, Dy]$ per ogni $x, y \in L$. Indichiamo con $\operatorname{Der} L$ l'insieme delle derivazioni di $L$.
:::

::: lean def:lalg-derivation
:::

$\operatorname{Der} L$ è un sottospazio di $\mathfrak{gl}(L)$. Non è chiuso per composizione, come mostra $(fg)'' = f''g + 2f'g' + fg''$, ma la parentesi di Lie elimina il termine in più.

::: proposition prop:lalg-der-subalgebra (Le derivazioni formano un'algebra di Lie)
Per ogni algebra di Lie $L$, $\operatorname{Der} L$ è una sottoalgebra di Lie di $\mathfrak{gl}(L)$.
:::

::: proof
Siano $D, D' \in \operatorname{Der} L$. Applichiamo la regola due volte:
$$ DD'[x, y] = D([D'x, y] + [x, D'y]) = [DD'x, y] + [D'x, Dy] + [Dx, D'y] + [x, DD'y] . $$
Scambia $D$ e $D'$ e sottrai. I due termini centrali compaiono in entrambe le espressioni e si cancellano, il che lascia $(DD' - D'D)[x, y] = [(DD' - D'D)x, y] + [x, (DD' - D'D)y]$. Quindi $[D, D'] = DD' - D'D$ è una derivazione.
:::

::: lean prop:lalg-der-subalgebra
:::

Per $x \in L$ indichiamo con $\operatorname{ad} x$ l'applicazione lineare $L \to L$, $y \mapsto [x, y]$. La forma @eq:lalg-jacobi-leibniz dell'identità di Jacobi dice $\operatorname{ad} x \, [y, z] = [\operatorname{ad} x \, y, z] + [y, \operatorname{ad} x \, z]$. Quindi $\operatorname{ad} x$ è una derivazione.

::: definition def:lalg-inner-derivation (Derivazione interna)
Una derivazione di $L$ è una **derivazione interna** se coincide con $\operatorname{ad} x$ per un certo $x \in L$.
:::

::: lean def:lalg-inner-derivation
:::

Le derivazioni interne formano l'immagine di $\operatorname{ad} : L \to \operatorname{Der} L$, il cui nucleo è il centro $Z(L)$. Quindi hanno dimensione $\dim L - \dim Z(L)$. Formano un ideale di $\operatorname{Der} L$. Per $D \in \operatorname{Der} L$ e $x, y \in L$, $[D, \operatorname{ad} x](y) = D[x, y] - [x, Dy] = [Dx, y] = (\operatorname{ad} Dx)(y)$, quindi $[D, \operatorname{ad} x] = \operatorname{ad}(Dx)$ è ancora interna.

::: example ex:lalg-outer-derivations (Derivazioni che non sono interne)
Nell'algebra di Heisenberg, sia $D$ l'applicazione lineare definita da $Dx = x$, $Dy = 0$ e $Dz = z$. Sulla coppia $(x, y)$, $D[x, y] = Dz = z$ e $[Dx, y] + [x, Dy] = z$. Su $(x, z)$ e $(y, z)$ entrambi i membri sono $0$. Quindi $D$ è una derivazione. Non è interna, poiché ogni $\operatorname{ad} u$ annulla l'elemento centrale $z$, mentre $Dz = z$.

In $\mathfrak{gl}_2$ su un campo di caratteristica diversa da $2$, poniamo $D(x) = (\operatorname{tr} x) I$. Allora $D[x, y] = 0$, e $[Dx, y] + [x, Dy] = (\operatorname{tr} x)[I, y] + (\operatorname{tr} y)[x, I] = 0$. Quindi $D$ è una derivazione, e non è interna, poiché ogni $\operatorname{ad} u$ annulla l'elemento centrale $I$ mentre $D(I) = 2I$.
:::

## Derivazioni tramite algebra lineare

Sia $L$ dotata di una base $x_1, \dots, x_n$ con costanti di struttura $c_{ij}^{k}$. Scrivi $D x_a = \sum_b d_{ab} x_b$. Espandi $D[x_i, x_j] = [Dx_i, x_j] + [x_i, Dx_j]$ con le costanti di struttura e confronta i coefficienti di $x_l$:
$$ \sum_{k=1}^{n} c_{ij}^{k} d_{kl} - \sum_{a=1}^{n} c_{aj}^{l} d_{ia} - \sum_{a=1}^{n} c_{ia}^{l} d_{ja} = 0 \qquad (1 \le i, j, l \le n) . $$ {#eq:lalg-der-system}
Queste sono $n^3$ equazioni lineari nelle $n^2$ incognite $d_{ab}$, e $\operatorname{Der} L$ è lo spazio delle loro soluzioni.

::: algorithm alg:lalg-derivations (Le derivazioni di un'algebra di Lie)
Ingressi: costanti di struttura $c_{ij}^{k}$ di un'algebra di Lie $L$ con base $x_1, \dots, x_n$. Uscita: una base di $\operatorname{Der} L$, come matrici $n \times n$ $(d_{ab})$.

1. Per ogni terna $(i, j, l)$, scrivi l'equazione dell'@eq:lalg-der-system come una riga di $n^2$ coefficienti, uno per ogni incognita $d_{ab}$.
2. Porta la matrice di queste $n^3$ righe a forma a scala ridotta su $\mathbb{Q}$.
3. Per ogni incognita libera, ponila a $1$ e le altre incognite libere a $0$, e risolvi rispetto alle incognite pivot. Restituisci le soluzioni.
:::

Il Passo 2 richiede al più circa $n^7$ operazioni, e per $n \le 8$ l'esecuzione richiede meno di un secondo.

```go file=examples/A9/brackets/brackets.go region=derivations
n := len(t)
var rows [][]*big.Rat // one equation for each i, j and each coordinate l
for i := range n {
    for j := range n {
        for l := range n {
            r := make([]*big.Rat, n*n)
            for k := range r {
                r[k] = new(big.Rat)
            }
            for k := range n { // D[x_i, x_j] = sum_k C[i][j][k] D x_k
                r[k*n+l].Add(r[k*n+l], t[i][j][k])
            }
            for a := range n { // minus [D x_i, x_j] and minus [x_i, D x_j]
                r[i*n+a].Sub(r[i*n+a], t[a][j][l])
                r[j*n+a].Sub(r[j*n+a], t[i][a][l])
            }
            rows = append(rows, r)
        }
    }
}
return kernel(rows, n)
```

Il programma fornisce le seguenti dimensioni. Calcola il centro come nucleo comune delle applicazioni $\operatorname{ad} x_i$.

| Algebra di Lie $L$ | $\dim L$ | $\dim Z(L)$ | interne | $\dim \operatorname{Der} L$ |
|---|---|---|---|---|
| $[x, y] = y$ | $2$ | $0$ | $2$ | $2$ |
| Heisenberg | $3$ | $1$ | $2$ | $6$ |
| $\mathfrak{b}_2$ | $3$ | $1$ | $2$ | $4$ |
| $\mathfrak{sl}_2$ | $3$ | $0$ | $3$ | $3$ |
| $\mathfrak{gl}_2$ | $4$ | $1$ | $3$ | $4$ |
| $\mathfrak{sl}_3$ | $8$ | $0$ | $8$ | $8$ |

Nell'algebra con $[x, y] = y$, in $\mathfrak{sl}_2$ e in $\mathfrak{sl}_3$, ogni derivazione è interna, e l'@exr:lalg-der-two lo dimostra per la prima. L'algebra di Heisenberg ha quattro dimensioni in più, che l'@exr:lalg-heisenberg-der determina. In $\mathfrak{gl}_2$ la dimensione in più è $x \mapsto (\operatorname{tr} x) I$. Il Capitolo 4 spiega le righe di $\mathfrak{sl}_2$ e $\mathfrak{sl}_3$: ogni derivazione di un'algebra di Lie semisemplice su $\mathbb{C}$ è interna.

::: check chk:lalg-derivations
1. Dimostra che una derivazione $D$ manda il centro $Z(L)$ in sé stesso.
2. Dimostra che una derivazione manda l'algebra derivata $[L, L]$ in sé stessa.
3. In un'algebra di Lie abeliana di dimensione $n$, cos'è $\operatorname{Der} L$, e quali derivazioni sono interne?
:::
