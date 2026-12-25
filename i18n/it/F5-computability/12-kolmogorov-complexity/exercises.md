---
title: Esercizi
source: content/F5-computability/12-kolmogorov-complexity/exercises.md
source_hash: "dd469ebe"
translator: agent
reviewed_by: ""
---

::: exercise exr:kolm-zeros {level=1}
Dimostra che $C(0^n) \le \log_2(n + 1) + c$ per una costante $c$ e per ogni $n$. Calcola $C_D(0^{16})$.
:::

::: exercise exr:kolm-count-short {level=1}
Quante stringhe hanno lunghezza minore di $n$? Quante ne hanno lunghezza al massimo $n$?
:::

::: exercise exr:kolm-go-program {level=1}
Scrivi un breve programma Go che stampi $(01)^{4096}$, lo schema di lunghezza $8192$. Confronta la sua lunghezza in bit con $C_D$ e con il limite ottenuto da `compress/flate` nella @sec:kolm-uses. Perché tutti e tre sono limiti superiori per $C$, a meno di costanti?
:::

::: exercise exr:kolm-reverse {level=1}
Dimostra che $C(x^R) \le C(x) + c$, dove $x^R$ è la stringa $x$ invertita. Deduci che $|C(x^R) - C(x)| \le c$.
:::

::: exercise exr:kolm-double {level=2}
Dimostra che $C(xx) \le C(x) + c$ per una costante $c$ e per ogni $x$.
:::

::: exercise exr:kolm-half {level=2}
Dimostra che più della metà delle stringhe di lunghezza $n$ soddisfa $C(x) \ge n - 1$.
:::

::: exercise exr:kolm-not-monotone {level=2}
Dimostra che $C$ non cresce con la lunghezza: esistono stringhe $x, y$ con $|x| < |y|$ e $C(x) > C(y)$.
:::

::: exercise exr:kolm-prefix-code {level=2}
Per un numero $n$ sia $d(n) = \widehat{\ell} \, \mathrm{str}(n)$, dove $\ell = |\mathrm{str}(n)|$ e $\widehat{\ell}$ è il codice di $\mathrm{str}(\ell)$. Dimostra che queste stringhe formano un insieme senza prefissi, e che $|d(n)| \le \log_2(n + 1) + 2 \log_2(\log_2(n + 1) + 1) + 1$.
:::

::: exercise exr:kolm-pair {level=2}
Dimostra che $C(xy) \le C(x) + C(y) + 2 \log_2(C(x) + 1) + c$.
:::

::: exercise exr:kolm-k-upper {level=2}
Dimostra che $K(x) \le |x| + 2 \log_2(|x| + 1) + c$.
:::

::: exercise exr:kolm-immune {level=3}
Dimostra che nessun insieme r.e. infinito di stringhe è composto da stringhe incomprimibili. Deduci che $\{ x : C(x) < |x| \}$ è semplice (@def:tdeg-simple).
:::

::: exercise exr:kolm-partial {level=3}
Sia $g$ una funzione calcolabile parziale da stringhe a $\mathbb{N}$ tale che $g(x) \le C(x)$ ovunque $g(x)$ sia definita. Dimostra che $g$ è limitata sul suo dominio.
:::

::: exercise exr:kolm-kraft-converse {level=3}
Sia $\ell_0 \le \ell_1 \le \cdots$ una successione calcolabile di interi positivi con $\sum_i 2^{-\ell_i} \le 1$. Costruisci una macchina senza prefissi $M$ tale che $K_M(\mathrm{str}(i)) \le \ell_i$ per ogni $i$. Usa la costruzione della @prop:grd-kraft.
:::

::: exercise exr:kolm-omega-degree {level=3}
Sia $A = \{ i : \omega_i = 1 \}$ l'insieme delle posizioni dei bit $1$ di $\Omega$. Dimostra che $A \equiv_T K$ (@def:ahier-turing-reducible).
:::

::: exercise exr:kolm-kolmogorov1965 {level=4 source=kolmogorov1965}
Leggi l'articolo di Kolmogorov. Egli confronta tre modi di definire la quantità di informazione: combinatorio, probabilistico e algoritmico. Enuncia ciascuno e spiega perché preferisce il terzo.
:::

::: exercise exr:kolm-chaitin1974 {level=4 source=chaitin1974}
Leggi l'articolo di Chaitin. Come misura l'informazione in un sistema formale, e quale forma del @thm:kolm-chaitin dimostra? Confronta il suo limite con la costante $L_T$ del testo.
:::

::: exercise exr:kolm-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/kolm`.

1. Esegui `Upper` su `Pattern(n)`, `PiBits(n)` e `Flips(n)` per $n = 64$ e $n = 8192$. Quale limite è migliore per quale stringa, e perché?
2. Esegui `Count(n, c)` per $n \le 16$ e $c \le 4$, e confronta ogni conteggio con il limite $2^{n - c} - 1$. Per quali valori di $n$ il risultato di `Count(n, 0)` è zero, e perché?
3. Esegui `OmegaStages(1024)`. In quali fasi $\Omega_{H, s}$ raggiunge per la prima volta $3/4$ e $7/8$?
:::

::: exercise exr:kolm-lean {level=2 lean=true}
In Lean con Mathlib, dimostra `∑ k ∈ Finset.range n, 2 ^ k < 2 ^ n` per ogni numero naturale `n`, usando `Nat.geomSum_eq`. Quale passo del @thm:kolm-incompressible verifica questa disuguaglianza?
:::

::: lean exr:kolm-lean
:::
