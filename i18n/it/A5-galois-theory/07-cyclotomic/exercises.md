---
title: Esercizi
source: content/A5-galois-theory/07-cyclotomic/exercises.md
source_hash: "dffd08d8"
translator: agent
reviewed_by: ""
---

::: exercise exr:cycl-small-phi {level=1}
Calcola $\Phi_6$, $\Phi_8$ e $\Phi_{12}$ dalla formula del prodotto della @prop:cycl-product. Poi dimostra che $\Phi_{p^k}(x) = \Phi_p(x^{p^{k-1}})$ per un primo $p$ e $k \geq 1$, e che $\Phi_{2m}(x) = \Phi_m(-x)$ per $m > 1$ dispari. (Confronta le radici dei due membri.)
:::

::: exercise exr:cycl-degree-15 {level=1}
Trova $[\mathbb{Q}(\zeta_{15}) : \mathbb{Q}]$ e scrivi $(\mathbb{Z}/15\mathbb{Z})^\times$ come prodotto di gruppi ciclici. Quanti sottocampi quadratici ha $\mathbb{Q}(\zeta_{15})$? Indicali, usando $\mathbb{Q}(\zeta_3)$ e $\mathbb{Q}(\zeta_5)$.
:::

::: exercise exr:cycl-sqrt5 {level=1}
Sia $\zeta = \zeta_5$. Dimostra che $(1 + 2\zeta + 2\zeta^4)^2 = 5$. Deduci che $\mathbb{Q}(\sqrt 5)$ è il sottocampo quadratico di $\mathbb{Q}(\zeta_5)$, e trova il sottogruppo di $(\mathbb{Z}/5\mathbb{Z})^\times$ che lo fissa.
:::

::: exercise exr:cycl-roots-fq {level=1}
Dimostra che $\mathbb{F}_q$ contiene esattamente $\gcd(n, q - 1)$ delle radici $n$-esime dell'unità. Quante radici seste dell'unità ci sono in $\mathbb{F}_7$, $\mathbb{F}_{11}$ e $\mathbb{F}_{25}$?
:::

::: exercise exr:cycl-value-at-one {level=2}
Sia $n \geq 2$. Dimostra che $\Phi_n(1) = p$ quando $n$ è una potenza di un primo $p$, e $\Phi_n(1) = 1$ altrimenti. (Dividi la formula del prodotto per $x - 1$ e poni $x = 1$.)
:::

::: exercise exr:cycl-subfields-13 {level=2}
Disegna il reticolo dei sottocampi di $\mathbb{Q}(\zeta_{13})$, con i gradi. Per ogni sottocampo, indica un periodo di Gauss che lo genera. Dimostra che il sottocampo quadratico è $\mathbb{Q}(\sqrt{13})$.
:::

::: exercise exr:cycl-roots-in-field {level=2}
Dimostra che le radici dell'unità in $\mathbb{Q}(\zeta_n)$ sono le radici $2n$-esime dell'unità quando $n$ è dispari, e le radici $n$-esime dell'unità quando $n$ è pari. (Se $\zeta_m \in \mathbb{Q}(\zeta_n)$, confronta $\varphi(n)$ con $\varphi(\operatorname{lcm}(m, n))$.)
:::

::: exercise exr:cycl-cubic-7 {level=2}
Dimostra che $\mathbb{Q}(\cos(2\pi/7))$ è l'unico sottocampo cubico di $\mathbb{Q}(\zeta_7)$, e che è di Galois su $\mathbb{Q}$ con un gruppo ciclico di ordine 3. Ponendo $\lambda = 2\cos(2\pi/7)$, scrivi le altre due radici di $x^3 + x^2 - 2x - 1$ come polinomi in $\lambda$.
:::

::: exercise exr:cycl-phi8-mod-q {level=2}
Usa il @thm:cycl-mod-q per dimostrare che $x^4 + 1$ si spezza in quattro fattori lineari modulo un primo $q \equiv 1 \pmod 8$, e in due fattori di secondo grado modulo ogni altro primo dispari. Confronta con l'@exr:ffld-x4-plus-1.
:::

::: exercise exr:cycl-periods-17-compute {level=2 compute=true}
Usa `Periods` e `PeriodPolynomial` del pacchetto `examples/A5/cyclotomic` per calcolare i periodi di Gauss di lunghezza 8, 4 e 2 per $p = 17$, e i polinomi che soddisfano. Verifica numericamente le quattro equazioni di secondo grado della @prop:cycl-periods-17, e valuta il radicale doppio dell'@ex:cycl-gauss-formula. Fai lo stesso per $p = 257$ e lunghezze 128 e 64.
:::

::: exercise exr:cycl-lean-phi12 {level=2 lean=true}
Dimostra in Lean che $\Phi_{12}$ ha grado $\varphi(12) = 4$. Il lemma `Polynomial.natDegree_cyclotomic` dà il grado come `Nat.totient 12`, e `decide` o `rfl` lo calcola.

```lean
example : (Polynomial.cyclotomic 12 ℚ).natDegree = 4 := by
  sorry
```
:::

::: lean exr:cycl-lean-phi12
:::

::: exercise exr:cycl-integer-galois {level=3}
Dai una seconda dimostrazione del @thm:cycl-integer-coeffs. Mostra prima che ogni automorfismo di $\mathbb{Q}(\zeta_n)$ permuta le radici primitive $n$-esime, senza usare il @thm:cycl-irreducible. Deduci che i coefficienti di $\Phi_n$ sono razionali. Poi usa la @prop:pring-irreducible-over-fraction-field per dimostrare che sono interi.
:::

::: exercise exr:cycl-phi12-direct {level=3}
Dimostra che $\Phi_{12} = x^4 - x^2 + 1$ è irriducibile su $\mathbb{Q}$ senza il @thm:cycl-irreducible: mostra che non ha radici razionali, né una scomposizione in due fattori monici di secondo grado in $\mathbb{Z}[x]$. Poi poni $n = 12$ e $p = 2$ nel passo 2 della dimostrazione del @thm:cycl-irreducible, e trova due punti in cui il ragionamento non funziona.
:::

::: exercise exr:cycl-wantzel-tower {level=3}
Dimostra la parte «se» del @thm:cycl-gauss-wantzel senza il @thm:ftgt-constructible-2group. Supponi $\varphi(n) = 2^k$. Prendi una catena di sottogruppi di $(\mathbb{Z}/n\mathbb{Z})^\times$, ciascuno di indice 2 nel precedente (@prop:jh-p-group-series). Dimostra che i loro campi fissi formano una torre di passi quadratici da $\mathbb{Q}$ a $\mathbb{Q}(\zeta_n)$, e applica il @thm:rcc-tower.
:::

::: exercise exr:cycl-fermat-factors {level=3}
Sia $F_m = 2^{2^m} + 1$. Dimostra che $F_m = \Phi_{2^{m+1}}(2)$. Deduci dalla @prop:cycl-primes-1-mod-n che ogni fattore primo di $F_m$ è $\equiv 1 \pmod{2^{m+1}}$. Verifica questo per il fattore $641$ di Eulero di $F_5$, e deduci che ci sono infiniti primi $\equiv 1 \pmod{2^k}$ per ogni $k$.
:::

::: exercise exr:cycl-real-subfield {level=3}
Sia $n \geq 3$. Dimostra che $\mathbb{Q}(\zeta_n) \cap \mathbb{R} = \mathbb{Q}(\cos(2\pi/n))$, che ha grado $\varphi(n)/2$ su $\mathbb{Q}$, e che il suo gruppo di Galois è $(\mathbb{Z}/n\mathbb{Z})^\times/\{\pm 1\}$. Trova tutti gli $n$ per cui $\cos(2\pi/n)$ ha grado 3.
:::

::: exercise exr:cycl-gauss-17 {level=4 source=gauss1801}
Leggi la Sezione VII delle *Disquisitiones Arithmeticae* di Gauss [@gauss1801], dove divide la circonferenza e tratta il poligono di 17 lati. Gauss scrive i periodi con la notazione $(f, \lambda)$, il periodo di $f$ termini passante per $\zeta^\lambda$. Traduci i suoi passi nella @prop:cycl-periods-17. Poi segui il suo metodo per $p = 257$ fino ai periodi di lunghezza 64. Trova l'equazione di secondo grado soddisfatta dai due periodi di lunghezza 128. Poi trova le equazioni, con i coefficienti in quel campo, per i quattro periodi di lunghezza 64.
:::

::: exercise exr:cycl-kummer {level=4 source=kummer1847}
Kummer [@kummer1847] studiò l'anello $\mathbb{Z}[\zeta_p]$ dei numeri ciclotomici interi. Dimostra che $\prod_{a=1}^{p-1}(1 - \zeta_p^a) = p$, e che $(1 - \zeta_p^a)/(1 - \zeta_p)$ è un elemento invertibile di $\mathbb{Z}[\zeta_p]$ per $p \nmid a$. Deduci che $p = u(1 - \zeta_p)^{p-1}$ con $u$ invertibile. Poi leggi l'esposizione di Kummer sui numeri ideali, e spiega cosa non va nella fattorizzazione unica in $\mathbb{Z}[\zeta_{23}]$.
:::
