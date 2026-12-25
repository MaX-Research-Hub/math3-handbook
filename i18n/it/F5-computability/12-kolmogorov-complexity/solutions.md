---
title: Soluzioni
source: content/F5-computability/12-kolmogorov-complexity/solutions.md
source_hash: "a4c48934"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:kolm-descriptions
1. $11$ è $1011$ in binario, quindi $\mathrm{str}(10) = 011$. $\mathrm{num}(110) = 1110_2 - 1 = 13$. Il codice è $\hat{s} = 111 \, 0 \, 110$.
2. In $0 \, 100 \, 1$ il codice $100$ dà $s = 0$ e $\mathrm{num}(s) = 1$, quindi $D$ stampa $1$ una volta. In $0 \, 10$ il codice annuncia un bit di $s$ e il programma finisce prima, quindi $D$ non ha uscita.
3. Una macchina $M$ che stampa una stringa fissa $x$ con $C(x) > 0$ sul programma vuoto ha $C_M(x) = 0 < C(x)$.
:::

::: answer chk:kolm-incompressible
1. Al più $2^{15} - 1 = 32767$, il numero di descrizioni di lunghezza inferiore a $15$.
2. Per ogni $n$ qualche stringa ha $C(x) \ge n$.
3. Un programma $0 \, \hat{s} \, u$ con $k = \mathrm{num}(s)$ copie ha lunghezza $2 + 2 \lfloor \log_2(k + 1) \rfloor + n/k$, che è $4 + n/2$ per $k = 2$, almeno $6 + n/k$ per $k \ge 3$ e almeno $8 + n/k$ per $k \ge 7$. Per ogni $n \le 9$ e ogni divisore $k$ di $n$ ciò è almeno $n$.
:::

::: answer chk:kolm-uncomputable
1. Nell'affermazione che $B$ è totale: un $g(x)$ non definito bloccherebbe la ricerca per sempre.
2. Sì. Al più $31$ stringhe hanno $C(x) < 5$, quindi una tabella finita la calcola. È limitata, quindi non c'è contraddizione.
3. Né l'uno né l'altro. Il suo complementare è r.e. per la @prop:kolm-from-above, quindi se fosse r.e. sarebbe decidibile (@thm:cenum-complement). Se fosse decidibile, sarebbe un insieme r.e. infinito di stringhe incomprimibili, in contrasto con l'@exr:kolm-immune.
:::

::: answer chk:kolm-chaitin
1. Nel primo capoverso: $T$ dimostra ciò che $\mathsf{Q}$ dimostra.
2. Può darsi. Il teorema non dice nulla su $L < L_T$.
3. La dimostrazione mostra che $M_T$ gira per sempre su $\mathrm{str}(L_T)$: non esiste un teorema da trovare.
:::

::: answer chk:kolm-prefix
1. Sì. La somma è $\frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \frac{1}{8} = 1$.
2. Se $M_e(p) = p$ per ogni $p$, allora $U$ termina su $\hat{e} \, 0$ e su $\hat{e} \, 00$.
3. La parte 1 richiede $r = a < \Omega_M$. Se $\Omega_M = a$, le fasi potrebbero restare sotto $a$ per sempre.
:::

::: answer chk:kolm-uses
1. Allora ogni $n$ ha una descrizione di circa $2k \log_2 \log_2 n$ bit, molto più corta di $\mathrm{str}(n)$.
2. Allora il taglio cade nel blocco di $0$, quindi la parola incollata è $x \, 0^{2n} \, y^R$, che non è un palindromo quando $y \ne x$.
3. No. Le cifre di $\pi$ mettono in difficoltà `compress/flate` ma hanno $C$ piccola.
:::

## Esercizi

::: solution exr:kolm-zeros
La macchina $M(p) = 0^{\mathrm{num}(p)}$ stampa $0^n$ su $\mathrm{str}(n)$, quindi $C_M(0^n) = \lfloor \log_2(n + 1) \rfloor$. Applica il @thm:kolm-invariance. `DescribeD` dà $C_D(0^{16}) = 10$, con il programma $0 \, 1110001 \, 00$: otto copie di $00$.
:::

::: solution exr:kolm-count-short
Ci sono $2^k$ stringhe di lunghezza $k$, quindi $1 + 2 + \dots + 2^{n - 1} = 2^n - 1$ hanno lunghezza inferiore a $n$, e $2^{n + 1} - 1$ hanno lunghezza al massimo $n$.
:::

::: solution exr:kolm-go-program
```go file=examples/F5/kolm/pattern/main.go region=program
package main

import (
    "fmt"
    "strings"
)

func main() { fmt.Print(strings.Repeat("01", 4096)) }
```

Questo file ha $98$ byte, cioè $784$ bit, contro $C_D = 28$ e $8 \cdot 14 = 112$ bit da `compress/flate`. L'ambiente Go, $D$ e il decompressore sono macchine, quindi il @thm:kolm-invariance trasforma ciascuna lunghezza in un limite su $C$, con la propria costante.
:::

::: solution exr:kolm-reverse
Applica la parte 2 della @prop:kolm-upper a $f(x) = x^R$. Poiché $(x^R)^R = x$, lo stesso limite vale in senso inverso.
:::

::: solution exr:kolm-double
Applica la parte 2 della @prop:kolm-upper a $f(x) = xx$.
:::

::: solution exr:kolm-half
Per $n \ge 1$ prendi $c = 1$ nel @thm:kolm-incompressible: almeno $2^n - 2^{n - 1} + 1 = 2^{n - 1} + 1$ stringhe hanno $C(x) \ge n - 1$. Per $n = 0$ la stringa $\varepsilon$ soddisfa la condizione.
:::

::: solution exr:kolm-not-monotone
Sia $x$ incomprimibile di lunghezza $m$ e $y = 0^{m + 1}$. Allora $C(y) \le \log_2(m + 2) + c$ per l'@exr:kolm-zeros, e questo è minore di $m \le C(x)$ per $m$ abbastanza grande.
:::

::: solution exr:kolm-prefix-code
Un lettore decodifica $\widehat{\ell}$, che termina in una posizione individuabile, e poi legge $\ell$ bit. Se $d(n)$ è un prefisso di $d(n')$, le lunghezze dei due codici coincidono, poiché i codici sono senza prefissi, quindi $\ell = \ell'$ e $\mathrm{str}(n) = \mathrm{str}(n')$. La lunghezza è $2 \lfloor \log_2(\ell + 1) \rfloor + 1 + \ell$ con $\ell \le \log_2(n + 1)$.
:::

::: solution exr:kolm-pair
Sia $M$ la macchina che legge $\widehat{m}$, poi $m$ bit $p$, e prende il resto come $q$. Essa stampa $U(p) \, U(q)$. Con $p$ e $q$ descrizioni minime di $x$ e $y$, il programma ha lunghezza $C(x) + C(y) + 2 \lfloor \log_2(C(x) + 1) \rfloor + 1$. Applica il @thm:kolm-invariance.
:::

::: solution exr:kolm-k-upper
Sia $M$ la macchina che legge $\widehat{\ell}$ e poi $\ell$ bit $u$, stampa $u$ e non ha uscita su nessuna altra stringa. Per l'@exr:kolm-prefix-code il suo dominio è senza prefissi, e $K_M(x) = |x| + 2 \lfloor \log_2(|x| + 1) \rfloor + 1$. Applica l'invarianza di $K$ nella @sec:kolm-prefix.
:::

::: solution exr:kolm-immune
Supponiamo che $A$ sia un insieme r.e. infinito di stringhe incomprimibili. Sia $B$ la macchina che su $p$ pone $L = \mathrm{num}(p)$, elenca $A$ e stampa il primo elemento $x$ con $|x| > L$. Allora $B$ è totale, e $L < |x| \le C(x) \le \log_2(L + 1) + c_B$, il che fallisce per $L$ abbastanza grande. L'insieme $\{ x : C(x) < |x| \}$ è r.e. per la @prop:kolm-from-above, e il suo complementare è infinito per il @thm:kolm-incompressible.
:::

::: solution exr:kolm-partial
Supponiamo che $g$ non sia limitata sul suo dominio. Sia $B$ la macchina che su $p$ pone $L = \mathrm{num}(p)$, esegue $g$ su tutte le stringhe con un'esecuzione intrecciata (@alg:halt-dovetail) e stampa la prima $x$ trovata con $g(x) > L$. Allora $B$ è totale, e la dimostrazione del @thm:kolm-uncomputable porta a una contraddizione.
:::

::: solution exr:kolm-kraft-converse
Sia $c_i = \sum_{j < i} 2^{-\ell_j}$ e sia $p_i$ la stringa delle prime $\ell_i$ cifre binarie di $c_i$. Come nella @prop:grd-kraft, nessun $p_i$ è un prefisso di un altro. Gli $\ell_i$ non sono limitati, poiché la somma è finita. Quindi $M$ su $p$ calcola $p_0, p_1, \dots$ finché $\ell_i > |p|$, stampa $\mathrm{str}(i)$ se $p = p_i$ e gira per sempre altrimenti.
:::

::: solution exr:kolm-omega-degree
$K \le_T A$: con la $g$ della @sec:kolm-prefix, $e \in K$ esattamente quando $V$ termina su $\widehat{g(e)}$, e la parte 3 del @thm:kolm-omega-halting lo decide dai primi $|\widehat{g(e)}|$ bit di $\Omega$. $A \le_T K$: poiché $\Omega$ è irrazionale e $\Omega_{V, s}$ cresce verso $\Omega$, i primi $i$ bit di $\Omega_{V, s}$ coincidono con quelli di $\Omega$ per ogni $s$ abbastanza grande. Quindi $A$ è calcolabile al limite, e $A \le_T \emptyset' \equiv_T K$ per il @thm:ahier-limit e la @prop:ahier-empty-jump.
:::

::: solution exr:kolm-kolmogorov1965
Combinatorio: un elemento di un insieme finito $A$ porta $\log_2 |A|$ bit. Probabilistico: l'entropia di Shannon di una variabile casuale. Algoritmico: la lunghezza di un programma più corto per l'oggetto, rispetto a un metodo ottimale. Kolmogorov preferisce il terzo perché misura un singolo oggetto e non richiede una distribuzione di probabilità.
:::

::: solution exr:kolm-chaitin1974
Chaitin misura un sistema formale dalla dimensione di un programma che elenca i suoi teoremi. Un sistema di dimensione $n$ dimostra «$C(x) > L$» solo per $L < n + c$, con $c$ indipendente dal sistema. Nel testo $L_T$ supera $c_T = |\hat{e}|$, per un indice $e$ di $M_T$, di circa $\log_2 c_T$.
:::

::: solution exr:kolm-compute
1. Le coppie $(C_D, 8 \cdot \text{flate})$ per lo schema, $\pi$ e i lanci sono $(14, 72)$, $(65, 120)$, $(65, 112)$ per $n = 64$, e $(28, 112)$, $(8193, 8272)$, $(8193, 8272)$ per $n = 8192$. $D$ vince ogni volta: il suo letterale costa un bit in più, mentre `compress/flate` aggiunge delle intestazioni.
2. Ogni conteggio è inferiore al proprio limite. `Count(n, 0)` è zero per $n \le 9$, per il @chk:kolm-incompressible.
3. $\Omega_{H, s}$ raggiunge per la prima volta $3/4$ a $s = 3$ e $7/8$ a $s = 7$.
:::

::: solution exr:kolm-lean
```lean
example (n : ℕ) : ∑ k ∈ Finset.range n, 2 ^ k < 2 ^ n := by
  rw [Nat.geomSum_eq (le_refl 2) n]
  have h : 1 ≤ 2 ^ n := Nat.one_le_two_pow
  omega
```

`Nat.geomSum_eq` trasforma la somma in $(2^n - 1)/(2 - 1)$ e `omega` conclude con $1 \le 2^n$. Questo è il conteggio all'inizio della @sec:kolm-incompressible: ci sono meno programmi più corti di $n$ di quante siano le stringhe di lunghezza $n$.
:::
