---
title: Esercizi
source: content/F5-computability/09-incompleteness-theorems/exercises.md
source_hash: "e8c7bd39"
translator: agent
reviewed_by: ""
---

::: exercise exr:ginc-is-sigma-one {level=1}
Quali di queste formule sono $\Sigma_1$ e quali sono equivalenti in $\mathfrak{N}$ a una formula $\Sigma_1$?

1. $\exists z \, (x \cdot z = y)$.
2. $\forall z < y \, \exists u \, (u + z = y)$.
3. $\neg \exists u \, (u \cdot u = x)$.
4. $\forall z \, \exists u \, (z < u \wedge x < u)$.
:::

::: exercise exr:ginc-composite {level=1}
Scrivi una formula limitata $\gamma(x)$ che definisce i numeri composti in $\mathfrak{N}$. Spiega perché $\mathsf{Q} \vdash \gamma(\overline{91})$ e $\mathsf{Q} \vdash \neg \gamma(\overline{13})$.
:::

::: exercise exr:ginc-two-plus-two {level=1}
Dimostra $\bar{2} + \bar{2} = \bar{4}$ a partire dagli assiomi Q4 e Q5 della @def:pa-robinson, e indica l'assioma usato a ogni riga.
:::

::: exercise exr:ginc-search {level=1}
`Search` prova i codici $z = 0, 1, 2, \dots$ e legge $z$ come la coppia $(x, y)$ con $\pi(x, y) = z$ (@alg:rgm-pair). Quale coppia trova per prima per $\exists x \, \exists y \, (x + y = \bar{3} \wedge x \cdot y = \bar{2})$, e con quale codice?
:::

::: exercise exr:ginc-factorial {level=2}
Scrivi una formula $\Sigma_1$ per il grafo $y = x!$ del fattoriale, usando la formula $B(c, d, i, w)$ di F2 per la funzione $\beta$. Non passare per un programma a registri.
:::

::: exercise exr:ginc-q-theorems-ce {level=2}
Mostra che i teoremi di $\mathsf{Q}$ formano un insieme r.e. non decidibile. L'insieme degli enunciati che $\mathsf{Q}$ confuta è r.e.? È decidibile?
:::

::: exercise exr:ginc-pi-one {level=2}
Mostra che $\mathsf{Q}$ non dimostra il vero enunciato $\Pi_1$ $\forall x \, (\bar{0} + x = x)$. Prendi come modello $\mathbb{N}$ con due nuovi elementi $a$ e $b$, e definisci $S$, $+$ e $\cdot$ su di essi esplicitamente.
:::

::: exercise exr:ginc-presburger-fails {level=2}
L'aritmetica di Presburger $\mathsf{Pr}$, nel linguaggio di $(\mathbb{N}, 0, S, +, <)$, è decidibile (@thm:pa-presburger-complete). Dove fallisce per essa la dimostrazione del @thm:ginc-undecidable? Quali insiemi restano senza una definizione?
:::

::: exercise exr:ginc-self-inconsistent {level=2}
Sia $T$ uguale a $\mathsf{PA} + \neg \mathrm{Con}_{\mathsf{PA}}$. Mostra che $T$ è coerente, che $T \vdash \neg \mathrm{Con}_T$ e che $T$ non ha modelli standard.
:::

::: exercise exr:ginc-lob-cases {level=2}
Sia $T$ come nel @thm:ginc-lob e coerente. Per quali degli enunciati $\bar{0} = \bar{0}$, $\bot$ e $\mathrm{Con}_T$ dimostra $T$ che $\Box \varphi \to \varphi$?
:::

::: exercise exr:ginc-graph-sigma-one {level=3}
Mostra che una funzione parziale $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ è calcolabile esattamente quando il suo grafo è $\Sigma_1$. Mostra inoltre che una funzione totale $f$ è calcolabile esattamente quando il suo grafo è decidibile.
:::

::: exercise exr:ginc-represented-computable {level=3}
Dimostra il viceversa del @thm:ginc-representability: ogni funzione totale $f \colon \mathbb{N} \to \mathbb{N}$ rappresentabile in $\mathsf{Q}$ è calcolabile.
:::

::: exercise exr:ginc-productive {level=3}
Sia $T \supseteq \mathsf{Q}$ con assiomi r.e. e teoremi veri, e sia $W_i = \{ e : T \vdash \neg \kappa(\bar{e}) \}$. Mostra che $\neg \kappa(\bar{i})$ è vero e non dimostrabile in $T$. Quindi l'enunciato vero e non dimostrabile della @prop:ginc-th-n-not-ce è calcolabile a partire da $T$.
:::

::: exercise exr:ginc-lob-from-second {level=3}
Ricava il teorema di Löb dal secondo teorema di incompletezza. Supponi $T \vdash \Box \varphi \to \varphi$ e $T \nvdash \varphi$, e applica il secondo teorema a $T + \neg \varphi$. Usa il fatto che $\mathsf{PA}$ dimostra $\mathrm{Con}_{T + \neg \varphi} \leftrightarrow \neg \Box \varphi$, il teorema di deduzione reso formale.
:::

::: exercise exr:ginc-godel1931 {level=4 source=godel1931}
Gödel suppone la $\omega$-coerenza: nessuna $\varphi(x)$ soddisfa $T \vdash \exists x \, \varphi(x)$ e $T \vdash \neg \varphi(\bar{n})$ per ogni $n$. Sia $T \supseteq \mathsf{Q}$ con assiomi decidibili, e sia $T \vdash G \leftrightarrow \neg \Box G$. Mostra che $T \nvdash \neg G$ quando nessun enunciato $\Sigma_1$ falso è un teorema di $T$, un'ipotesi più debole. Mostra che la teoria dell'@exr:ginc-self-inconsistent è coerente e non $\omega$-coerente.
:::

::: exercise exr:ginc-tennenbaum1959 {level=4 source=tennenbaum1959}
Il teorema di Tennenbaum riguarda $+$ e $\cdot$, non l'ordine. Costruisci un ordine lineare calcolabile su $\mathbb{N}$ del tipo di un modello non standard numerabile di $\mathsf{PA}$: $\mathbb{N}$ seguito da $\mathbb{Q}$ copie di $\mathbb{Z}$ (@thm:pa-order-type).
:::

::: exercise exr:ginc-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/arith`.

1. Esegui `Formula` sui programmi `Add`, `Mult` e `Monus` di `examples/F5/regm`, per addizione, moltiplicazione e sottrazione troncata, con $k = 2$. Conta gli atomi $B$ con `Count` e verifica con `IsSigmaOne` che ogni formula sia $\Sigma_1$.
2. Costruisci i testimoni per l'ingresso $(2, 1)$ con `Witness`. Riporta $t$ e il numero di cifre di $d$ e di $c$.
3. Verifica con `Check` che ogni formula valga per l'uscita corretta e non valga per un'uscita sbagliata, per tutti gli ingressi con $x + y \leq 3$.
:::

::: exercise exr:ginc-lean-beta {level=2 lean=true}
In Lean con Mathlib, dimostra `Nat.beta (Nat.unbeta [2, 7, 1]) 1 = 7` a partire da `Nat.beta_unbeta_coe`. Quale passo dell'@alg:ginc-witness realizza `Nat.unbeta`?
:::

::: lean exr:ginc-lean-beta
:::
