---
title: Esercizi
source: content/F4-formal-mathematics/06-lemma-search/exercises.md
source_hash: "a1d11072"
translator: agent
reviewed_by: ""
---

::: exercise exr:srch-exact-ten {level=1 lean=true}
Trova un lemma per ogni obiettivo con `exact?`, poi sostituisci `exact?` con la riga che stampa. Le variabili sono numeri reali salvo dove l'obiettivo dice altrimenti. (a) $|a \cdot b| = |a| \cdot |b|$. (b) $a \le |a|$. (c) $0 < e^x$. (d) $a < b \to e^a < e^b$. (e) $0 \le \sqrt{x}$. (f) $\ln 1 = 0$. (g) per $n : \mathbb{N}$, $n < n + 1$. (h) per $m, n : \mathbb{N}$, $\gcd(m, n) \mid m$. (i) per un insieme finito $s$ di numeri naturali, $s \subseteq t \to |s| \le |t|$. (j) $\min(a, b) \le a$.
:::

::: exercise exr:srch-loogle-five {level=1}
Scrivi una query Loogle per ogni fatto, eseguila e indica il nome che trova. (a) L'esponenziale di una somma è il prodotto degli esponenziali. (b) Il logaritmo è strettamente crescente su $(0, \infty)$, come `↔`. (c) Un primo che divide un prodotto divide uno dei fattori. (d) Il valore assoluto di una differenza è simmetrico. (e) Un divisore di un numero naturale positivo è al più il numero. Per ogni query indica quante dichiarazioni hanno superato il primo passo.
:::

::: exercise exr:srch-guess-family {level=1 lean=true}
Il lemma `Real.add_one_le_exp` afferma $x + 1 \le e^x$. Indovina i nomi di questi vicini e verifica ogni ipotesi con `#check`: (a) $x + 1 < e^x$ per $x \ne 0$; (b) $0 < e^x$; (c) $e^a \le e^b \leftrightarrow a \le b$; (d) $e^a < e^b \leftrightarrow a < b$.
:::

::: exercise exr:srch-rw-choose {level=1 lean=true}
Esegui `rw?` sull'obiettivo `(a + b) * c = c * (a + b)` per numeri reali. Quale lemma suggerisce e perché è una scelta strana? Quale riscrittura scriveresti tu?
:::

::: exercise exr:srch-f1-steps {level=2 lean=true}
La dimostrazione di F1 che ci sono infiniti primi prende un fattore primo $p$ di $n! + 1$ e mostra $p > n$. Trova con i metodi di questo capitolo un lemma per ogni passaggio e dimostra ogni obiettivo in una riga.

```text
example (n : ℕ) : 0 < n ! := sorry
example (n : ℕ) : n ! + 1 ≠ 1 := sorry
example (m : ℕ) (h : m ≠ 1) : (Nat.minFac m).Prime := sorry
example (m : ℕ) : Nat.minFac m ∣ m := sorry
example (p n : ℕ) (hp : 0 < p) (h : p ≤ n) : p ∣ n ! := sorry
```

Metti `open Nat` sopra gli obiettivi, per la notazione `n !`.
:::

::: exercise exr:srch-missing-style {level=2 lean=true}
Mostra che il fatto $0 < x^2 + x + 1$ per $x$ reale non è in Mathlib, con `exact?` e con una query Loogle. Dimostralo con `nlinarith` e una somma di quadrati. Poi enuncialo nello stile di Mathlib: nel tipo più generale possibile, con il nome secondo le convenzioni, una docstring e nel tuo namespace.
:::

::: exercise exr:srch-apply-read {level=2 lean=true}
Esegui `apply?` sull'obiettivo `a ^ 2 + 1 < b ^ 2 + 1` per numeri naturali con `h : a < b`. Tra i primi dieci suggerimenti, segna quelli che lasciano un obiettivo falso. Scegline uno che lasci solo obiettivi veri e completa la dimostrazione.
:::

::: exercise exr:srch-worked-exp {level=2 lean=true}
N1 dimostra $\ln(1 + x) < x$ da $e^x > 1 + x$. Segui questa strada in Lean. Parti da `Real.add_one_lt_exp` e trova con una ricerca il lemma che trasforma $1 + x < e^x$ in $\ln(1 + x) < x$ per $1 + x > 0$. Confronta la lunghezza della tua dimostrazione con quella della Sezione 6.6.
:::

::: exercise exr:srch-unify {level=2}
Per ogni coppia di un obiettivo e la conclusione di un lemma, indica i valori delle incognite che le unificano, oppure spiega perché non ce ne sono. (a) `a * c ≤ b * c` e `?a * ?c ≤ ?b * ?c`. (b) `2 * x = x + x` e `2 * ?a = ?a + ?a`. (c) `x + x = 2 * x` e `2 * ?a = ?a + ?a`. (d) `Real.log (x * y) = Real.log x + Real.log y` e `Real.log (?a * ?b) = Real.log ?a + Real.log ?b`. (e) `Real.log (1 + x) < x` e `Real.log ?y < ?y - 1`. Quante di queste può ancora chiudere `exact?`, con lo scambio dei due membri di un'equazione?
:::

::: exercise exr:srch-words-translate {level=2 lean=true}
Scrivi ogni fatto come enunciato Lean, trova il lemma con qualsiasi metodo e indica il nome. (a) La composizione di due funzioni iniettive è iniettiva. (b) Un primo divide un prodotto di due numeri naturali se e solo se divide uno di essi. (c) La radice quadrata di $x^2$ è $|x|$. (d) La somma di due funzioni continue da $\mathbb{R}$ a $\mathbb{R}$ è continua.
:::

::: exercise exr:srch-a1-fact {level=3 lean=true}
A1 dimostra che un'applicazione lineare $T \colon V \to V$ su uno spazio di dimensione finita è iniettiva se e solo se è suriettiva. Trova questo fatto in Mathlib con una ricerca, senza usare il nome. Scrivi ogni query che hai provato e il relativo risultato, poi enuncia il fatto in Lean per un campo `K` e uno spazio `V`, e dimostralo con il lemma.
:::

::: exercise exr:srch-time-imports {level=3 lean=true}
Misura il tempo del primo `exact?` in un file sull'obiettivo `a + c ≤ b + c` per numeri naturali, una volta con `import Mathlib` e una volta con `import Mathlib.Order.Basic`. Poi metti un secondo `exact?` con un altro obiettivo in ciascun file. Spiega perché la seconda ricerca costa meno della prima, con i passaggi della Sezione 6.2.
:::

::: exercise exr:srch-generalize {level=3 lean=true}
Dimostra $2ab \le a^2 + b^2$ per numeri reali. Poi trova il tipo più generale in cui la tua dimostrazione funziona, enuncia il lemma lì con un nome secondo le convenzioni e cercalo in Mathlib. Se c'è, confronta il suo nome e le sue classi con i tuoi.
:::

::: exercise exr:srch-discrimination-tree {level=4 source=lean2026librarysearch}
Leggi il codice sorgente della ricerca nella libreria in Lean 4 (`src/Lean/Meta/Tactic/LibrarySearch.lean` alla versione `v4.36.0`) e gli alberi di discriminazione che usa. Spiega in una pagina come l'albero memorizza la conclusione di un lemma. Di' perché un lemma la cui conclusione è solo un'incognita, come `?p`, richiede un'attenzione particolare, e cosa fa la ricerca con un `↔`.
:::

::: exercise exr:srch-history {level=4 source=mathlib2020}
L'articolo su Mathlib del 2020 dice che alcune tattiche di ricerca di Lean 3 potevano riportare la traccia di una ricerca riuscita, così che la chiamata potesse sostituirsi da sola. Leggi quel passaggio. Poi confrontalo con quello che `exact?`, `apply?` e `simp?` stampano in Lean 4, e scrivi una pagina sui vantaggi e i limiti delle chiamate che si sostituiscono da sole.
:::
