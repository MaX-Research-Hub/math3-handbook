---
title: Gli elementi invertibili
source: content/T1-elementary-number-theory/01-integers-mod-n/02-zn-units.md
source_hash: "8be0a9b1"
translator: agent
reviewed_by: ""
---

Le classi che hanno un inverso sono quelle per cui si può dividere. Sono il centro di questo volume: le radici primitive nel Capitolo 2, i residui quadratici nei Capitoli 3 e 4 e RSA nel Capitolo 11 stanno tutti lì.

::: definition def:zn-unit (Elementi invertibili modulo n)
Sia $n \geq 2$. Una classe $a$ di $\mathbb{Z}/n\mathbb{Z}$ è un **elemento invertibile** modulo $n$ se $ab = 1$ per qualche classe $b$. L'insieme degli elementi invertibili è $(\mathbb{Z}/n\mathbb{Z})^{\times}$.
:::

Un elemento invertibile ha esattamente un inverso, per la @prop:inverse-mod-n, e lo scriviamo $a^{-1}$. F1 ha determinato quali classi sono invertibili. Riprendiamo il risultato nel nuovo linguaggio.

::: proposition prop:zn-unit-iff-coprime (Elementi invertibili e MCD)
Sia $n \geq 2$. Una classe $a$ è invertibile modulo $n$ se e solo se $\gcd(a, n) = 1$. Ogni classe non nulla di $\mathbb{Z}/n\mathbb{Z}$ è invertibile oppure un divisore dello zero, e non tutte e due le cose. Quindi $(\mathbb{Z}/n\mathbb{Z})^{\times}$ ha $\varphi(n)$ elementi.
:::

::: proof
La prima affermazione è la @prop:inverse-mod-n. La seconda ne segue insieme alla @prop:zn-zero-divisor-gcd, poiché $\gcd(a, n)$ è uguale a 1 oppure è maggiore di 1. Le classi coprime con $n$ sono quelle dei $\varphi(n)$ numeri contati nella @def:euler-phi.
:::

Quindi $\mathbb{Z}/p\mathbb{Z}$ per un primo $p$ ha i $p - 1$ elementi invertibili $1, \dots, p - 1$, e si può dividere per ogni classe non nulla. Modulo 20 ci sono $\varphi(20) = 8$ elementi invertibili. La @fig:zn-units-clock unisce ognuno al suo inverso.

::: figure fig:zn-units-clock {fig=t1-zn-units-clock width=0.45}
Le classi modulo 20 su un quadrante. Gli otto elementi invertibili (blu) sono le classi coprime con 20. Una corda unisce ogni elemento invertibile al suo inverso: $3 \cdot 7 = 21$ e $13 \cdot 17 = 221$ danno $1$ modulo 20. Gli elementi invertibili 1, 9, 11 e 19 (cerchi) sono inversi di se stessi.
:::

::: proposition prop:zn-units-closed (Prodotto di elementi invertibili)
Sia $n \geq 2$. Se $a$ e $b$ sono invertibili modulo $n$, allora anche $ab$ e $a^{-1}$ lo sono, con $(ab)^{-1} = a^{-1} b^{-1}$ e $(a^{-1})^{-1} = a$.
:::

::: proof
$(ab)(a^{-1} b^{-1}) = (a a^{-1})(b b^{-1}) = 1$, poiché il prodotto è commutativo e associativo. Inoltre $a^{-1} a = 1$ dice che $a$ è un inverso di $a^{-1}$.
:::

## Sistemi ridotti di residui

Nella dimostrazione del teorema di Eulero (@prop:euler-theorem), F1 ha moltiplicato i numeri coprimi con $n$ per $a$. Quell'insieme di numeri ha un nome.

::: definition def:zn-reduced-system (Sistema ridotto di residui)
Sia $n \geq 2$. Un insieme di $\varphi(n)$ interi è un **sistema ridotto di residui** modulo $n$ se contiene esattamente un intero per ogni classe che è invertibile modulo $n$.
:::

Modulo 12, $\{1, 5, 7, 11\}$ è un sistema ridotto di residui, e lo è anche $\{1, 5, -5, -1\}$. Modulo un primo $p$, i numeri $1, 2, \dots, p - 1$ ne formano uno. Se $\{r_1, \dots, r_n\}$ è un sistema completo di residui, i suoi elementi coprimi con $n$ formano un sistema ridotto di residui.

::: proposition prop:zn-reduced-scale (Moltiplicazione di un sistema ridotto)
Sia $\{r_1, \dots, r_m\}$ un sistema ridotto di residui modulo $n$, dove $m = \varphi(n)$, e sia $a$ invertibile modulo $n$. Allora $\{a r_1, \dots, a r_m\}$ è un sistema ridotto di residui modulo $n$.
:::

::: proof
Ogni $a r_i$ è invertibile, per la @prop:zn-units-closed. Se $a r_i \equiv a r_j$, allora $r_i \equiv r_j$ moltiplicando per $a^{-1}$, e quindi $i = j$. Così i $m$ numeri stanno in $m$ classi invertibili diverse, e le classi invertibili sono solo $m$.
:::

Questo è il cuore della dimostrazione del teorema di Eulero: basta moltiplicare le $m$ congruenze $a r_i \equiv r_{\sigma(i)}$ e semplificare l'elemento invertibile $r_1 \cdots r_m$ per ottenere $a^{\varphi(n)} \equiv 1 \pmod n$. A parole, l'applicazione $x \mapsto ax$ permuta gli elementi invertibili. Le righe degli elementi invertibili nella @fig:zn-opening lo mostrano per $n = 12$.

::: example ex:zn-reduce-exponent (Riduzione di un esponente)
Calcola $7^{2026} \bmod 30$. Poiché $\gcd(7, 30) = 1$ e $\varphi(30) = 8$, il teorema di Eulero dà $7^8 \equiv 1$. Ora $2026 = 8 \cdot 253 + 2$, quindi $7^{2026} = (7^8)^{253} \cdot 7^2 \equiv 49 \equiv 19 \pmod{30}$.
:::

Il teorema di Eulero dà $a^{\varphi(n)} \equiv 1$, ma spesso funziona anche un esponente più piccolo. Modulo 12, ogni elemento invertibile soddisfa $a^2 = 1$, benché $\varphi(12) = 4$. Per ogni $a$, il più piccolo esponente con questa proprietà è l'ordine di $a$, oggetto del Capitolo 2.

::: check chk:zn-units
1. Elenca gli elementi invertibili modulo 18 e abbina ognuno al suo inverso.
2. Trova l'inverso di 13 modulo 20 con la @fig:zn-units-clock, e verificalo.
3. Calcola $11^{1001} \bmod 24$.
:::
