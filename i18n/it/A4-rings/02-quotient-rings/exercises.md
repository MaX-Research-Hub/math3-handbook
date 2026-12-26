---
title: Esercizi
source: content/A4-rings/02-quotient-rings/exercises.md
source_hash: "6f6d4938"
translator: agent
reviewed_by: ""
---

::: exercise exr:rquo-tables-z2x {level=1}
Sia $R = \mathbb{Z}[x]/(2, x^2)$ e indichiamo con $\alpha$ la classe di $x$.

1. Dimostra che $R$ ha esattamente quattro elementi: $0$, $1$, $\alpha$ e $1 + \alpha$.
2. Scrivi le tabelle della somma e del prodotto.
3. Trova gli elementi invertibili, i divisori dello zero e gli elementi nilpotenti di $R$.
4. $R$ è isomorfo a $\mathbb{Z}/4$ oppure al campo $\mathbb{F}_4$ dell'@ex:rquo-f4?
:::

::: exercise exr:rquo-x2-plus-1 {level=1}
Stabilisci se $(x^2 + 1)$ è un ideale massimale di $\mathbb{R}[x]$, di $\mathbb{C}[x]$, di $\mathbb{F}_2[x]$, di $\mathbb{F}_3[x]$ e di $\mathbb{F}_5[x]$. In ogni caso in cui non è massimale, trova un divisore dello zero nel quoziente.
:::

::: exercise exr:rquo-order-zi-3 {level=1}
Sia $n \geq 1$ un intero. Dimostra che ogni classe di $\mathbb{Z}[i]$ modulo $(n)$ ha esattamente un rappresentante $a + bi$ con $0 \leq a, b \leq n - 1$. Deduci che $\mathbb{Z}[i]/(n)$ ha $n^2$ elementi e verifica il caso $n = 3$ con la @fig:rquo-gaussian-classes.
:::

::: exercise exr:rquo-zx-mod-x {level=2}
1. Dimostra che $\mathbb{Z}[x]/(x - a) \cong \mathbb{Z}$ per ogni intero $a$.
2. Dimostra che $\mathbb{Z}[x]/(x^2)$ non è un dominio e trova i suoi elementi nilpotenti.
3. $\mathbb{Z}[x]/(x^2 - x)$ è un dominio?
:::

::: exercise exr:rquo-primes-zn {level=2}
Sia $n \geq 2$. Usa il @thm:rquo-correspondence e la @prop:rquo-third-isomorphism per dimostrare che gli ideali primi di $\mathbb{Z}/n$ sono gli ideali $(\bar p)$ per i primi $p$ che dividono $n$, e che ciascuno di essi è massimale. Elenca questi ideali per $n = 60$.
:::

::: exercise exr:rquo-zi-mod-1-plus-i {level=2}
Dimostra che $\varphi(a + bi) = \overline{a + b}$ è un omomorfismo di anelli da $\mathbb{Z}[i]$ su $\mathbb{F}_2$ con nucleo $(1 + i)$. Deduci che $\mathbb{Z}[i]/(1 + i) \cong \mathbb{F}_2$ e che $(1 + i)$ è un ideale massimale di $\mathbb{Z}[i]$.
:::

::: exercise exr:rquo-build-f8 {level=2}
Sia $K = \mathbb{F}_2[x]/(x^3 + x^2 + 1)$ e indichiamo con $\beta$ la classe di $x$.

1. Dimostra che $K$ è un campo con otto elementi.
2. Elenca le potenze $\beta^0, \dots, \beta^6$ nella forma $a + b\beta + c\beta^2$ e verifica che $\beta$ ha ordine 7.
3. Sia $\alpha$ la classe di $x$ nel campo $\mathbb{F}_2[x]/(x^3 + x + 1)$ dell'@ex:rquo-f8. Dimostra che $\gamma = \alpha^2 + 1$ è una radice di $x^3 + x^2 + 1$ e deduci che $a + b\beta + c\beta^2 \mapsto a + b\gamma + c\gamma^2$ è un isomorfismo da $K$ a quel campo.
:::

::: exercise exr:rquo-third-proof {level=2}
Dimostra la @prop:rquo-third-isomorphism. Prima mostra che $J/I$ è un ideale di $R/I$. Poi applica la @prop:rquo-universal all'applicazione quoziente $R \to R/J$ e usa il @thm:rquo-first-isomorphism.
:::

::: exercise exr:rquo-preimage-prime {level=2}
Sia $\varphi : R \to S$ un omomorfismo di anelli commutativi.

1. Dimostra che la controimmagine di un ideale primo di $S$ è un ideale primo di $R$.
2. Dimostra che se $\varphi$ è suriettiva, la controimmagine di un ideale massimale di $S$ è un ideale massimale di $R$.
3. Usa il punto 1 per dimostrare che $\{f \in \mathbb{Z}[x] : f(i) \in (2 + i)\}$ è un ideale primo di $\mathbb{Z}[x]$.
:::

::: exercise exr:rquo-prime-maximal-proof {level=3}
Dimostra il punto 2 del @thm:rquo-prime-maximal senza usare il teorema della corrispondenza.

1. Sia $M$ massimale e $a \notin M$. Dimostra che $M + (a) = R$, quindi $1 = m + ra$ per opportuni $m \in M$ e $r \in R$. Deduci che $\bar a$ ha un inverso in $R/M$.
2. Sia $R/M$ un campo e sia $J$ un ideale con $M \subsetneq J$. Scegli $a \in J$ con $a \notin M$ e dimostra che $1 \in J$.
:::

::: exercise exr:rquo-finite-prime-maximal {level=3}
1. Usa l'@exr:rng-finite-domain per dimostrare che in un anello commutativo finito ogni ideale primo è massimale.
2. Trova un ideale primo di $\mathbb{Z} \times \mathbb{Z}$ che non sia massimale.
:::

::: exercise exr:rquo-sum-quotient {level=3}
Siano $I$ e $J$ ideali di un anello commutativo $R$.

1. Mostra che l'immagine di $J$ in $R/I$ è l'ideale $(I + J)/I$, e che $R/(I + J) \cong (R/I)/((I + J)/I)$.
2. Deduci che $\mathbb{Z}/(m) \big/ (\bar n) \cong \mathbb{Z}/(\gcd(m, n))$.
3. Identifica $\mathbb{Z}[x]/(x^2 + 1, x - 2)$ in due modi: elimina prima $x^2 + 1$, poi elimina prima $x - 2$. Confronta con l'@ex:rquo-gaussian-z5.
:::

::: exercise exr:rquo-2x-not-principal {level=3}
Dimostra che l'ideale $(2, x)$ di $\mathbb{Z}[x]$ non è principale. Suggerimento: se $(2, x) = (g)$, allora $g$ divide $2$ e $x$. Trova i possibili $g$ e usa l'@ex:rquo-zx-chain per escluderli uno a uno.
:::

::: exercise exr:rquo-kronecker {level=4 source=kronecker1887}
Kronecker costruì le radici dei polinomi calcolando con polinomi modulo un primo e modulo un polinomio contemporaneamente, senza supporre dato in partenza un campo di spezzamento. Sia $p$ un primo e $f \in \mathbb{Z}[x]$ un polinomio monico la cui riduzione $\bar f$ modulo $p$ è irriducibile su $\mathbb{F}_p$, di grado $n$.

1. Dimostra che $\mathbb{Z}[x]/(p, f) \cong \mathbb{F}_p[x]/(\bar f)$. Deduci che $(p, f)$ è un ideale massimale di $\mathbb{Z}[x]$ e che il quoziente è un campo con $p^n$ elementi.
2. Dimostra che $\mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1)$.
3. Dimostra che $x^2 + 1$ è irriducibile su $\mathbb{F}_p$ esattamente quando $p \equiv 3 \pmod 4$. Suggerimento: per $p \equiv 1 \pmod 4$, usa il teorema di Wilson $(p - 1)! \equiv -1 \pmod p$ per mostrare che $\bigl(\tfrac{p - 1}{2}\bigr)!$ è una radice quadrata di $-1$. Per $p \equiv 3 \pmod 4$, una radice di $x^2 + 1$ avrebbe ordine 4 nel gruppo $\mathbb{F}_p^{\times}$ di ordine $p - 1$.
4. Deduci che $(p)$ è un ideale massimale di $\mathbb{Z}[i]$ esattamente quando $p \equiv 3 \pmod 4$.
:::

::: exercise exr:rquo-primes-zx {level=4 source=dummitfoote2004}
Questo esercizio determina gli ideali primi di $\mathbb{Z}[x]$. Sia $P$ uno di essi.

1. Dimostra che $P \cap \mathbb{Z}$ è un ideale primo di $\mathbb{Z}$, quindi è $(0)$ oppure $(p)$ per un primo $p$.
2. Dimostra che ogni ideale di $\mathbb{F}_p[x]$ è $(g)$ per un opportuno $g$. Suggerimento: prendi un elemento non nullo di grado minimo e dividi per esso.
3. Supponiamo che $P \cap \mathbb{Z} = (p)$. Usa il punto 2, il @thm:rquo-correspondence e la @prop:rquo-irreducible-maximal per dimostrare che $P = (p)$ oppure $P = (p, f)$ con $f$ monico e irriducibile modulo $p$. Quali di questi ideali sono massimali?
4. Supponiamo che $P \cap \mathbb{Z} = (0)$ e $P \neq (0)$. Ammetti il fatto, dal lemma di Gauss nel Capitolo 5, che $P = (f)$ per un polinomio $f$ irriducibile in $\mathbb{Z}[x]$ di grado almeno 1. Dimostra che $P$ non è massimale. Suggerimento: trova un primo $p$ per cui $(p, f)$ è un ideale proprio.
:::

::: exercise exr:rquo-compute-tables {level=2 compute=true}
Scrivi un programma che, dati un primo $p$ e un polinomio monico $f$ su $\mathbb{F}_p$, stampi le tabelle della somma e del prodotto di $\mathbb{F}_p[x]/(f)$ e verifichi se ogni elemento non nullo ha un inverso. Puoi usare il pacchetto `examples/A4/fpoly`.

1. Esegui il programma per $x^2 + 1$ con $p = 2, 3, 5, 7, 11, 13$. Per quali valori di $p$ il quoziente è un campo? Confronta con l'@exr:rquo-kronecker.
2. Esegui il programma per gli otto polinomi monici di grado 3 su $\mathbb{F}_2$. Quali di essi danno luogo a campi?
:::
