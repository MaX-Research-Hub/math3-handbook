---
title: Esercizi
source: content/A5-galois-theory/09-quintic/exercises.md
source_hash: "bc12955a"
translator: agent
reviewed_by: ""
---

::: exercise exr:quin-x5-6x-3-roots {level=1}
Dimostra che $x^5 - 6x + 3$ ha esattamente tre radici reali e trova un intervallo di lunghezza 1 con estremi interi attorno a ciascuna.
:::

::: exercise exr:quin-x5-5x-12-irreducible {level=1}
Il polinomio $f = x^5 - 5x + 12$ è irriducibile su $\mathbb{Q}$? Il criterio di Eisenstein non si applica a $f$ per nessun primo. Calcola $f(x - 2)$ e applica il criterio a questo polinomio.
:::

::: exercise exr:quin-which-transpositions {level=1}
1. Per quali delle dieci trasposizioni $\tau$ di $S_5$ il ciclo $(1\ 2\ 3\ 4\ 5)$ e $\tau$ generano $S_5$?
2. Dimostra che $(1\ 2\ 3\ 4\ 5\ 6)$ e $(1\ 4)$ non generano $S_6$. (Trova tre coppie di punti che ogni elemento del gruppo manda in coppie dello stesso insieme.)
:::

::: exercise exr:quin-conjugation-type {level=1}
Sia $f \in \mathbb{Q}[x]$ separabile di grado 5, con $r$ radici reali. Dimostra che $r$ vale 1, 3 oppure 5 e dai il tipo di ciclo del coniugio complesso sulle radici in ciascun caso.
:::

::: exercise exr:quin-x5-6x-3-group {level=2}
Dimostra che il gruppo di Galois di $x^5 - 6x + 3$ su $\mathbb{Q}$ è $S_5$. Qual è il grado del suo campo di spezzamento?
:::

::: exercise exr:quin-s4-not-generated {level=2}
1. Dimostra che $(1\ 2\ 3\ 4)$ e $(1\ 3)$ generano un gruppo di ordine 8 in $S_4$, il gruppo delle simmetrie di un quadrato con vertici $1, 2, 3, 4$ in ordine.
2. Dimostra che $(1\ 2\ 3\ 4)$ e $(1\ 2)$ generano $S_4$.
3. Quale passaggio della dimostrazione della @prop:quin-cycle-transposition non funziona nel punto 1?
:::

::: exercise exr:quin-x5-x-1 {level=2}
Sia $f = x^5 - x - 1$.

1. Dimostra che $f$ ha esattamente una radice reale.
2. Spiega perché la dimostrazione del @thm:quin-example non fornisce una trasposizione per $f$.
3. Modulo 2, verifica che $f = (x^2 + x + 1)(x^3 + x^2 + 1)$. Poiché $f$ è privo di quadrati modulo 2, il teorema di Dedekind (@thm:cgal-dedekind) dà allora un elemento del gruppo con tipo di ciclo $(2, 3)$. Supponendo questo e che $f$ sia irriducibile, dimostra che il gruppo di $f$ è $S_5$.
:::

::: exercise exr:quin-x5-2-two-roots {level=2}
Sia $\alpha = \sqrt[5]{2}$ e $\zeta = e^{2\pi i/5}$. Dimostra che $\mathbb{Q}(\alpha, \alpha\zeta)$ è il campo di spezzamento di $x^5 - 2$, di grado 20. Quali radici fissa un automorfismo che fissa $\alpha$ e $\alpha\zeta$? Confronta con il @thm:quin-galois-prime.
:::

::: exercise exr:quin-cos11 {level=2}
Sia $\zeta = e^{2\pi i/11}$ e $c = \zeta + \zeta^{-1}$. Usando $1 + \zeta + \dots + \zeta^{10} = 0$, dimostra che $c^5 + c^4 - 4c^3 - 3c^2 + 3c + 1 = 0$. Deduci che questo polinomio di grado cinque è irriducibile su $\mathbb{Q}$, sapendo che $[\mathbb{Q}(\zeta) : \mathbb{Q}] = 10$.
:::

::: exercise exr:quin-septic {level=2}
Sia $f = x^7 - 18x^5 + 24x^3 + 128x - 2$ e $g = f + 2$. Verifica che $g(\pm 1) = \pm 135$, $g(\pm 3) = \mp 1155$ e $g(\pm 5) = \pm 25515$. Deduci che $f$ ha almeno cinque radici reali e che $f$ è irriducibile. Dato che $f$ ha esattamente cinque radici reali, qual è il suo gruppo di Galois?
:::

::: exercise exr:quin-compute-search {level=2 compute=true}
Usa `RealRoots`, `Eisenstein` e `Search` del pacchetto `examples/A5/quintic`.

1. Conta le radici reali di $x^5 - 4x + 2$, $x^5 - x - 1$ e del polinomio dell'@exr:quin-septic con le successioni di Sturm.
2. Esegui `Search(20)`. Elenca i polinomi $x^5 + ax + b$ con $\lvert a\rvert, \lvert b\rvert \le 20$ che soddisfano il criterio di Eisenstein per un primo opportuno e hanno esattamente tre radici reali. Quanti sono? Perché ciascuno ha gruppo $S_5$?
3. Senza la condizione di Eisenstein, quanti di questi trinomi hanno tre radici reali? Ciascuno di essi è irriducibile?
:::

::: exercise exr:quin-lean-s5 {level=2 lean=true}
Mathlib dimostra che $S_n$ non è risolubile per $n \ge 5$ nel lemma `Equiv.Perm.not_isSolvable`, che riceve un tipo $X$ e una dimostrazione di $5 \le \#X$ tra cardinali. Usalo per dimostrare l'enunciato seguente.

```lean
example (n : ℕ) (hn : 5 ≤ n) : ¬ Group.IsSolvable (Equiv.Perm (Fin n)) := by
  sorry
```
:::

::: lean exr:quin-lean-s5
:::

::: exercise exr:quin-transitive-transposition {level=3}
Sia $p$ un primo e $G \subseteq S_p$ un sottogruppo transitivo che contiene una trasposizione. Dimostra che $G = S_p$. (Scrivi $i \sim j$ quando $i = j$ oppure $(i\ j) \in G$. Dimostra che $\sim$ è una relazione di equivalenza, che $G$ permuta le sue classi e che le classi hanno tutte la stessa dimensione.)
:::

::: exercise exr:quin-cycle-gcd {level=3}
Sia $n \ge 2$, $\sigma = (1\ 2\ \dots\ n)$ e $1 \le a < b \le n$. Dimostra che $\sigma$ e $(a\ b)$ generano $S_n$ esattamente quando $\gcd(b - a, n) = 1$.
:::

::: exercise exr:quin-solvable-prime {level=3}
Sia $p$ un primo e $G \subseteq S_p$ un sottogruppo transitivo risolubile.

1. Sia $N$ un sottogruppo normale minimale di $G$. Dimostra che $N$ è abeliano e che ogni elemento di $N$ diverso da $e$ ha lo stesso ordine primo $q$. (L'ultimo termine non banale della serie derivata di $N$ è normale in $G$.)
2. Dimostra che le orbite di $N$ hanno tutte la stessa dimensione, così che $N$ è transitivo. Deduci che $q = p$ e $\lvert N\rvert = p$.
3. Deduci che $G$ è contenuto nel normalizzatore di un sottogruppo di ordine $p$, il gruppo delle applicazioni $k \mapsto ak + b$ di $\mathbb{Z}/p$, e che solo l'identità di $G$ fissa due punti.
:::

::: exercise exr:quin-general-discriminant {level=3}
Siano $t_1, \dots, t_n$ indeterminate su $K$ di caratteristica 0 e sia $\delta = \prod_{i < j}(t_i - t_j)$. Dimostra che $\sigma(\delta) = \operatorname{sgn}(\sigma)\delta$ per $\sigma \in S_n$. Deduci che il campo fisso di $A_n$ in $K(t_1, \dots, t_n)$ è $E(\delta)$ con $E = K(e_1, \dots, e_n)$ e che $\delta^2 \in E$.
:::

::: exercise exr:quin-abel1826b {level=4 source=abel1826b}
Abel [@abel1826b] dimostrò che l'equazione di quinto grado generale non è risolubile per radicali. Ammetti il suo lemma: ogni radicale in una formula per una radice è una funzione razionale delle radici $t_1, \dots, t_5$. Supponi inoltre che $K$ contenga le radici dell'unità, e poni $E = K(e_1, \dots, e_5)$.

1. Sia $r \in K(t_1, \dots, t_5)$ con $r^p = u \in E$ per un primo $p$, e $r \notin E$. Dimostra che ogni $\sigma \in S_5$ manda $r$ in $\zeta^{k(\sigma)}r$ per una radice $p$-esima dell'unità $\zeta$, e che $\sigma \mapsto k(\sigma)$ è un omomorfismo su $\mathbb{Z}/p$.
2. Deduci che $p = 2$ e che $r$ è un multiplo di $\delta$ per un elemento di $E$, con $\delta$ come nell'@exr:quin-general-discriminant.
3. Ripeti il ragionamento su $E(\delta)$ con $A_5$ al posto di $S_5$. Perché la torre si ferma a $E(\delta)$, che non contiene $t_1$? Confronta con la @fig:quin-tower-fails.
:::

::: exercise exr:quin-ruffini1799 {level=4 source=ruffini1799}
Ruffini [@ruffini1799] diede la prima dimostrazione che l'equazione generale di quinto grado non è risolubile per radicali. Suppose, senza dimostrarlo, che ogni radicale in una soluzione sia una funzione razionale delle radici. Abel dimostrò questo passo nel 1826.

1. Dimostra che questo passo vale per la formula di secondo grado: $\sqrt{b^2 - 4c}$ è $\pm(t_1 - t_2)$ per le radici $t_1, t_2$ di $x^2 + bx + c$.
2. Per $x^3 - 2$, il radicale $\sqrt[3]{2}$ appartiene al campo di spezzamento. Dai una torre radicale per $\sqrt[3]{2}$ su $\mathbb{Q}$ la cui cima non è contenuta nel campo di spezzamento di $x^3 - 2$.
3. Spiega come la @prop:kumm-radical-galois-closure e il criterio di Galois evitano la lacuna nella dimostrazione di Ruffini.
:::
