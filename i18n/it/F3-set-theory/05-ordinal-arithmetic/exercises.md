---
title: Esercizi
source: content/F3-set-theory/05-ordinal-arithmetic/exercises.md
source_hash: "54effdf0"
translator: agent
reviewed_by: ""
---

::: exercise exr:oar-compute-sums {level=1}
Calcola ogni ordinale e scrivilo in forma normale di Cantor.

1. $3 + \omega + 5$
2. $\omega + 3 + \omega^2$
3. $(\omega + 1) + (\omega + 1)$
4. $2 \cdot \omega \cdot 3$
5. $\omega \cdot 2 \cdot \omega$
6. $(\omega \cdot 2 + 1) \cdot 2$
7. $(\omega + 5) \cdot \omega$
8. $\omega \cdot (\omega + 5)$
:::

::: exercise exr:oar-normal-forms {level=1}
1. Scrivi in forma normale di Cantor: $\omega \cdot 3 + \omega^2 \cdot 2 + \omega^3 + 4$; $(\omega^2 + \omega + 1) \cdot 3$; $(\omega + 2)^2$; $\omega^{1 + \omega} \cdot 2 + \omega^{\omega + 1}$.
2. Scrivi in forma normale di Cantor, con $2^\omega = \omega$: $2^{\omega + 3}$ e $2^{\omega \cdot 2 + 1}$.
3. Scrivi $\omega + 5$ in forma normale in base $2$.
:::

::: exercise exr:oar-which-equalities {level=1}
Quali di queste valgono per tutti gli ordinali $\alpha$, $\beta$ e $\gamma$? Per ciascuna che non vale, indica ordinali per cui non vale.

1. $\alpha + \beta = \beta + \alpha$
2. $(\alpha + \beta) \cdot \gamma = \alpha \cdot \gamma + \beta \cdot \gamma$
3. $\alpha \cdot (\beta + \gamma) = \alpha \cdot \beta + \alpha \cdot \gamma$
4. $(\alpha \cdot \beta)^\gamma = \alpha^\gamma \cdot \beta^\gamma$
5. $\alpha^{\beta + \gamma} = \alpha^\beta \cdot \alpha^\gamma$
6. se $\beta + \alpha = \gamma + \alpha$, allora $\beta = \gamma$
7. se $\alpha < \beta$, allora $\alpha + \gamma < \beta + \gamma$
8. $\alpha^2 = \alpha \cdot \alpha$
:::

::: exercise exr:oar-order-pictures {level=1}
Indica il tipo d'ordine di ciascun buon ordinamento.

1. $\mathbb{N}$ seguito da una copia di $\{0, 1, 2\}$.
2. $\{0, 1, 2\}$ seguito da una copia di $\mathbb{N}$.
3. $\mathbb{N} \times \{0, 1, 2\}$, ordinato secondo la prima coordinata e poi la seconda; e lo stesso insieme ordinato secondo la seconda coordinata e poi la prima.
4. L'insieme $\{m - \tfrac{1}{n} : m, n \ge 1\}$ con l'ordine usuale di $\mathbb{Q}$.
5. L'insieme $\mathbb{N}^3$, ordinato secondo la prima coordinata, poi la seconda, poi la terza.
6. I sottoinsiemi finiti di $\mathbb{N}$, con $A < B$ quando l'elemento massimo della differenza simmetrica $(A \setminus B) \cup (B \setminus A)$ appartiene a $B$.
:::

::: exercise exr:oar-left-cancellation {level=2}
1. Dimostra il punto 4 della @prop:oar-add-laws dal punto 3, e il punto 5 della @prop:oar-mul-laws dal punto 4.
2. Trova tutti gli ordinali $\xi$ tali che $\xi + \omega = \omega$, e tutti gli $\xi$ tali che $\xi \cdot \omega = \omega$.
3. Concludi che la cancellazione a destra non vale per nessuna delle due operazioni.
:::

::: exercise exr:oar-omega-plus-one-squared {level=2}
1. Calcola $(\omega + 1)^2$ in forma normale di Cantor. Confrontalo con $\omega^2 + \omega \cdot 2 + 1$, il valore che darebbe la formula binomiale dei numeri naturali.
2. Dimostra che $\omega^n \le (\omega + 1)^n < \omega^{n + 1}$ per ogni numero naturale $n \ge 1$, e concludi che $(\omega + 1)^\omega = \omega^\omega$.
3. Calcola $(\omega + 1)^{\omega + 1}$.
:::

::: exercise exr:oar-absorption {level=2}
1. Sia $\alpha < \omega^\gamma \le \beta$. Dimostra che $\alpha + \beta = \beta$. Suggerimento: scrivi $\beta = \omega^\gamma + \delta$ per il @thm:oar-division, e usa il @lem:oar-absorb.
2. Dimostra che $\alpha + \beta = \beta$ vale esattamente quando $\alpha \cdot \omega \le \beta$.
:::

::: exercise exr:oar-two-to-omega {level=2}
1. Dimostra $2^\omega = \omega$ dalla @def:oar-exponentiation, e poi $n^\omega = \omega$ per ogni numero naturale $n \ge 2$.
2. Calcola $2^{\omega + 1}$, $2^{\omega \cdot 2}$ e $4^\omega$.
3. Confronta $(2^2)^\omega$ con $2^{2 \cdot \omega}$ e con $2^{\omega \cdot 2}$. Quale di queste dà il punto 3 della @prop:oar-exp-laws?
:::

::: exercise exr:oar-no-right-division {level=2}
1. Mostra che le soluzioni $\xi$ di $\xi + \omega = \omega \cdot 2$ sono gli ordinali $\omega + n$, per $n \in \omega$. Quindi una differenza a destra, quando esiste, non è per forza unica.
2. Mostra che $\xi \cdot \omega$ è $0$ o una potenza di $\omega$ per ogni $\xi$. Concludi che $\xi \cdot \omega = \omega \cdot 2$ non ha soluzione.
3. Mostra che non esistono ordinali $q$ e $r < 2$ tali che $\omega = q \cdot 2 + r$. Quindi la divisione con il divisore a destra non funziona.
:::

::: exercise exr:oar-compute-goodstein {level=2 compute=true}
Usa il pacchetto `examples/F3/cnf` o il tuo programma.

1. Calcola le successioni di Goodstein di $2$ e di $3$, con l'ordinale $o_{k + 2}(g_k)$ di ogni termine.
2. Calcola i primi 12 termini della successione di Goodstein di $4$, e gli ordinali di $g_9$ e $g_{10}$. A quali termini l'ultima cifra è $0$?
3. Calcola i primi 5 termini della successione di $5$, con i loro ordinali.
:::

::: exercise exr:oar-division-least {level=3}
Questo esercizio dà una seconda dimostrazione del punto 2 del @thm:oar-division, con un elemento minimo al posto di un estremo superiore. Sia $\beta > 0$.

1. Mostra che $\alpha < \beta \cdot (\alpha + 1)$, quindi esiste un minimo $\xi$ tale che $\alpha < \beta \cdot \xi$. Chiamalo $\xi_0$.
2. Mostra che $\xi_0$ non è $0$ e non è un limite. Suggerimento: usa il punto 8 della @prop:oar-mul-laws.
3. Scrivi $\xi_0 = q + 1$. Mostra che $\beta \cdot q \le \alpha < \beta \cdot q + \beta$, e completa la dimostrazione con la sottrazione a sinistra.
:::

::: exercise exr:oar-change-of-base {level=3}
1. Sia $\alpha = 2^{\delta_1} + \dots + 2^{\delta_k}$ la forma normale in base $2$ di $\alpha$, con $\delta_1 > \dots > \delta_k$. Dividi ogni esponente per $\omega$, come $\delta_i = \omega \cdot \eta_i + n_i$ con $n_i < \omega$. Mostra che $2^{\delta_i} = \omega^{\eta_i} \cdot 2^{n_i}$.
2. Raggruppa i termini con lo stesso $\eta_i$, e mostra che il risultato è la forma normale di Cantor di $\alpha$.
3. Usa questo risultato per scrivere $2^{\omega^2 + \omega \cdot 3 + 1} + 2^{\omega^2 + 4} + 2^{\omega + 2} + 2^{\omega}$ in forma normale di Cantor.
4. Dimostra la parte di unicità del @thm:oar-cantor-normal-form per $b = \omega$ dalla @prop:oar-normal-compare.
:::

::: exercise exr:oar-weak-goodstein {level=3}
La *successione debole di Goodstein* di $n$ scrive ogni termine in base $b$ nel modo usuale, senza scrivere gli esponenti in base $b$. Quindi $h_0 = n$, e se $h_k = \sum_i (k + 2)^{e_i} \cdot d_i$ in base $k + 2$, allora $h_{k + 1} = \sum_i (k + 3)^{e_i} \cdot d_i - 1$, finché $h_k > 0$.

1. Assegna a $h_k$ l'ordinale $\sum_i \omega^{e_i} \cdot d_i$, e mostra che questi ordinali decrescono strettamente. Concludi che ogni successione debole di Goodstein raggiunge $0$, con ordinali minori di $\omega^\omega$.
2. Calcola la successione debole di Goodstein di $4$, e mostra che raggiunge $0$ in $h_{21}$.
3. Spiega dove la dimostrazione del @thm:oar-goodstein richiede gli ordinali fino a $\varepsilon_0$, mentre questa dimostrazione richiede solo quelli minori di $\omega^\omega$.
:::

::: exercise exr:oar-epsilon-countable {level=3}
1. Mostra che $\alpha + \beta$ e $\alpha \cdot \beta$ sono numerabili quando $\alpha$ e $\beta$ lo sono. Suggerimento: la @prop:oar-add-type e la @prop:oar-mul-type.
2. Mostra che $\alpha^\beta$ è numerabile quando $\alpha$ e $\beta$ lo sono. Suggerimento: la @prop:oar-finite-support.
3. Concludi che ogni $e_n$ dell'@eq:oar-epsilon-zero è numerabile.
4. Dimostra che $\varepsilon_0$ è numerabile senza usare l'assioma della scelta: scrivi ogni ordinale minore di $\varepsilon_0$ come una stringa finita di simboli, tramite il suo albero, e usa il @thm:oar-cantor-normal-form.
:::

::: exercise exr:oar-normal-product {level=3}
Siano $\alpha > 0$ e $\alpha' > 0$ con esponenti dominanti $\beta_1$ e $\beta'_1$.

1. Mostra che il membro di destra della formula del prodotto nella @sec:oar-computing è già, così com'è, una forma normale di Cantor, senza termini assorbiti o fusi, e che l'esponente dominante di $\alpha \cdot \alpha'$ è $\beta_1 + \beta'_1$.
2. Deduci che l'esponente dominante di $\alpha^n$ è $\beta_1 \cdot n$ per ogni numero naturale $n \ge 1$.
3. Dimostra che $\alpha^\omega = \omega^{\beta_1 \cdot \omega}$ quando $\alpha \ge \omega$. Calcola $(\omega^2 + 1)^\omega$ e $(\omega^\omega + \omega)^\omega$.
:::

::: exercise exr:oar-cantor-paper {level=4 source=cantor1897}
Leggi le sezioni da 14 a 20 della seconda parte dei *Beiträge* di Cantor [@cantor1897], in tedesco o nella traduzione inglese di Jourdain. Come definisce Cantor la somma e il prodotto di due tipi d'ordine, e da quale parte mette il moltiplicatore? Confronta la sua forma normale del paragrafo 19 con il @thm:oar-cantor-normal-form, e i suoi numeri epsilon del paragrafo 20 con la @def:oar-epsilon-number. Quali numeri copre la sua teoria, e quali la nostra?
:::

::: exercise exr:oar-goodstein-paper {level=4 source=goodstein1944}
Leggi l'articolo di Goodstein del 1944 [@goodstein1944], insieme al resoconto di Rathjen [@rathjen2015]. Che cos'è il teorema ristretto sugli ordinali, e a quale enunciato sui numeri naturali Goodstein dimostra che è equivalente? Spiega come la dimostrazione del @thm:oar-goodstein usa una direzione di questa equivalenza. Perché il teorema di Gentzen [@gentzen1936] rendeva interessanti, nel 1944, gli ordinali minori di $\varepsilon_0$?
:::

::: exercise exr:oar-kirby-paris {level=4 source=kirby1982}
Leggi l'articolo di Kirby e Paris [@kirby1982]. Enuncia il loro risultato sulle successioni di Goodstein, e indica in quale teoria vale. Descrivi il loro gioco dell'idra, e il ruolo che gli ordinali minori di $\varepsilon_0$ vi giocano. Perché il risultato non contraddice il @thm:oar-goodstein?
:::
