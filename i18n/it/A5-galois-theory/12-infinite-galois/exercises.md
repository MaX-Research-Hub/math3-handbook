---
title: Esercizi
source: content/A5-galois-theory/12-infinite-galois/exercises.md
source_hash: "48b8f065"
translator: agent
reviewed_by: ""
---

::: exercise exr:igal-family-values {level=1}
Trova $e_{14}$, $e_{18}$ e $e_{36}$ per la famiglia $e$ dell'@ex:igal-not-power. Verifica che $e_{36}$ si riduce a $e_{18}$ modulo 18, a $e_{12}$ modulo 12 e a $e_9$ modulo 9.
:::

::: exercise exr:igal-three-adic {level=1}
Scrivi gli interi 3-adici $-1$ e $1/2$ come successioni di resti modulo $3, 9, 27, 81$. Spiega perché 3 non ha inverso in $\mathbb{Z}_3$.
:::

::: exercise exr:igal-fixed-fields {level=1}
In $\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p) \cong \widehat{\mathbb{Z}}$, trova il campo fisso di $\operatorname{Fr}^6$ e il campo fisso del sottogruppo generato da $\operatorname{Fr}^4$ e $\operatorname{Fr}^6$. Trova le chiusure dei due sottogruppi.
:::

::: exercise exr:igal-count-3 {level=1}
Trova i numeri $N_1, N_2, N_3, N_4$ di polinomi irriducibili monici di grado da 1 a 4 su $\mathbb{F}_3$. Verifica la formula $\sum_{d \mid n} d\,N_d = 3^n$ per $n = 4$.
:::

::: exercise exr:igal-sign-vector {level=1}
Sia $\varepsilon$ l'elemento di $\operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5, \dots)/\mathbb{Q})$ che cambia i segni di $\sqrt 2$ e $\sqrt 5$ e fissa ogni altro $\sqrt p$. Quali tra $\sqrt 6$, $\sqrt{10}$, $\sqrt{15}$ e $\sqrt{30}$ sono fissati? Quali dei sottogruppi $H_d$ della @prop:igal-square-roots lo contengono, per $d$ tra questi quattro?
:::

::: exercise exr:igal-compute {level=2 compute=true}
Usa il pacchetto `examples/A5/profinite`. Verifica con `Compatible` che la famiglia `Odd` è compatibile fino al livello 1000. Esegui `Match` sui livelli $1, \dots, n$ per $n = 1, \dots, 15$, e annota dove cresce la minima potenza $k$. Fai la tabella di `CountIrreducible(2, n)` per $n \leq 12$, confronta con `BruteIrreducible` per $n \leq 8$, e verifica $\sum_{d \mid 12} d\,N_d = 2^{12}$. Trova `FrobOrder` per $x^4 + x + 1$ e per $x^5 + x^4 + 1 = (x^2 + x + 1)(x^3 + x + 1)$ su $\mathbb{F}_2$, e spiega la seconda risposta.
:::

::: exercise exr:igal-lean {level=2 lean=true}
Dimostra in Lean che un campo intermedio di un'estensione di Galois è fissato dal suo gruppo: due campi intermedi con lo stesso gruppo $\operatorname{Gal}(L/F)$ sono uguali. Questa è la metà iniettiva del @thm:igal-fundamental, per ogni estensione di Galois. Mathlib afferma $L^{\operatorname{Gal}(L/F)} = F$ come `InfiniteGalois.fixedField_fixingSubgroup`.

```lean
import Mathlib.FieldTheory.Galois.Infinite

example {k K : Type*} [Field k] [Field K] [Algebra k K] [IsGalois k K]
    (L M : IntermediateField k K) (h : L.fixingSubgroup = M.fixingSubgroup) : L = M := by
  sorry
```
:::

::: lean exr:igal-lean
:::

::: exercise exr:igal-finite-closed {level=2}
Sia $L/K$ un'estensione di Galois. Dimostra che ogni sottogruppo finito $H$ di $\operatorname{Gal}(L/K)$ è chiuso nella topologia di Krull. (Per $\sigma \notin H$, ogni $h^{-1}\sigma$ con $h \in H$ sposta qualche elemento di $L$.) Deduci che $\{1\}$ è chiuso, e che la chiusura di $\{\sigma\}$ è $\{\sigma\}$.
:::

::: exercise exr:igal-orders-two {level=2}
Trova l'ordine di 2 modulo 3, 9, 27 e 81. Spiega perché le potenze di $\sigma_2$, con $\sigma_2(\zeta) = \zeta^2$ per ogni radice dell'unità $\zeta$ di ordine potenza di 3, sono dense in $\operatorname{Gal}(\mathbb{Q}(\zeta_{3^\infty})/\mathbb{Q})$. Il sottogruppo $\langle\sigma_2\rangle$ è l'intero gruppo?
:::

::: exercise exr:igal-sign-subgroup {level=2}
Nel gruppo delle successioni di segni della @prop:igal-square-roots, sia $H$ l'insieme degli $\varepsilon$ con $\varepsilon_1 = \varepsilon_2 = \varepsilon_3$, cioè i cui segni di $\sqrt 2$, $\sqrt 3$ e $\sqrt 5$ coincidono. Dimostra che $H$ è aperto, trova il suo indice e trova il suo campo fisso.
:::

::: exercise exr:igal-three-part {level=2}
Sia $f \in \widehat{\mathbb{Z}}$ l'elemento che è 1 in $\mathbb{Z}_3$ e 0 in ogni altro $\mathbb{Z}_\ell$, secondo la @prop:igal-zhat-product. Scrivi $f_n$ per $n = 1, \dots, 9$. Trova il campo fisso di $\sigma_f$ in $\overline{\mathbb{F}}_p$, e la chiusura di $\langle\sigma_f\rangle$.
:::

::: exercise exr:igal-factorial-limit {level=2}
Dimostra che $\operatorname{Fr}^{k!}$ coincide con l'identità su $\mathbb{F}_{p^n}$ quando $k \geq n$. Deduci che ogni insieme aperto che contiene l'identità contiene $\operatorname{Fr}^{k!}$ per ogni $k$ sufficientemente grande. In che senso gli interi $k!$ tendono a 0 in $\widehat{\mathbb{Z}}$, e gli interi $k! - 1$ tendono a $-1$?
:::

::: exercise exr:igal-chain {level=3}
Sia $L/K$ un'estensione di Galois con $L$ numerabile. Dimostra che $L$ è l'unione di una catena $E_1 \subseteq E_2 \subseteq \cdots$ di estensioni di Galois finite di $K$. Deduci che $\operatorname{Gal}(L/K) \cong \varprojlim \operatorname{Gal}(E_n/K)$ sugli interi con l'ordine usuale. Scrivi la catena per $\overline{\mathbb{F}}_p$ e per $\mathbb{Q}^{\mathrm{ab}}$.
:::

::: exercise exr:igal-finite-index {level=3}
Dimostra che il kernel della proiezione $\widehat{\mathbb{Z}} \to \mathbb{Z}/n$ è $n\widehat{\mathbb{Z}}$. (Dato $a$ con $a_n = 0$, poni $b_m = a_{mn}/n$ modulo $m$.) Dimostra che ogni sottogruppo di indice finito in $\widehat{\mathbb{Z}}$ contiene qualche $n\widehat{\mathbb{Z}}$, e quindi è aperto. Confronta con $(\mathbb{Z}/2)^{\mathbb{N}}$ nella @prop:igal-index-two.
:::

::: exercise exr:igal-units-2 {level=3}
Dimostra che 5 ha ordine $2^{k-2}$ modulo $2^k$ per $k \geq 3$, e che $-1$ non è una potenza di 5 modulo 8. Deduci che $(\mathbb{Z}/2^k)^\times = \{\pm 1\} \times \langle 5\rangle$, e che $a \mapsto 5^a$ si estende a un isomorfismo $\mathbb{Z}_2 \to 1 + 4\mathbb{Z}_2$. Concludi che $\mathbb{Z}_2^\times \cong \{\pm 1\} \times \mathbb{Z}_2$.
:::

::: exercise exr:igal-units-3 {level=3}
Dimostra che 4 ha ordine $3^{k-1}$ modulo $3^k$, e che $a \mapsto 4^a$ si estende a un isomorfismo di gruppi $\mathbb{Z}_3 \to 1 + 3\mathbb{Z}_3$. Dai a $\mathbb{Z}_3$ la topologia i cui aperti di base sono le classi laterali $a + 3^k\mathbb{Z}_3$. Poi dimostra che i sottogruppi chiusi di $\mathbb{Z}_3$ sono $\{0\}$ e i $3^k\mathbb{Z}_3$ per $k \geq 0$. (Per $H \neq \{0\}$, prendi $x \in H$ divisibile per la minima potenza di 3, e usa il fatto che $\mathbb{Z}$ è denso in $\mathbb{Z}_3$.)
:::

::: exercise exr:igal-two-power-field {level=3}
Sia $F = \mathbb{F}_{p^{2^\infty}}$ l'unione dei campi $\mathbb{F}_{p^{2^j}}$. Dimostra che ogni sottocampo di $F$ diverso da $F$ è uno dei campi finiti $\mathbb{F}_{p^{2^j}}$. Dimostra che nessun elemento di $F$ ha grado 3 su $\mathbb{F}_p$, cosicché $x^3 - a$ non ha radice in $F$ per un certo $a \in \mathbb{F}_p$ quando $p \equiv 1 \pmod 3$.
:::

::: exercise exr:igal-krull1928 {level=4 source=krull1928}
Leggi l'articolo di Krull [@krull1928]. Krull definisce la topologia sul gruppo di Galois attraverso intorni dell'identità, i sottogruppi che fissano un'estensione finita. Confronta le sue definizioni con la @def:igal-krull, e trova il suo enunciato della corrispondenza tra sottogruppi chiusi e campi intermedi. Poi confronta la sua dimostrazione con quella del @thm:igal-fundamental. La nostra dimostrazione suppone che $L$ sia numerabile. Quale passaggio richiede più attenzione quando $L$ non è numerabile, e che cosa serve?
:::

::: exercise exr:igal-steinitz {level=4 source=steinitz1910}
Steinitz [@steinitz1910] descrive le estensioni algebriche di $\mathbb{F}_p$ mediante prodotti formali $\prod_\ell \ell^{k_\ell}$ con $0 \leq k_\ell \leq \infty$, oggi chiamati numeri di Steinitz. Dimostra che i sottocampi di $\overline{\mathbb{F}}_p$ corrispondono biunivocamente ai numeri di Steinitz, con $F \subseteq F'$ esattamente quando ogni esponente di $F$ è al più quello di $F'$. Trova il sottogruppo chiuso di $\widehat{\mathbb{Z}} = \prod_\ell \mathbb{Z}_\ell$ corrispondente al numero di Steinitz $2^\infty \cdot 3$. Deduci che i sottocampi di $\overline{\mathbb{F}}_p$ sono una quantità non numerabile.
:::
