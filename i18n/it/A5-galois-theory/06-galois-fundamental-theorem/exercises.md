---
title: Esercizi
source: content/A5-galois-theory/06-galois-fundamental-theorem/exercises.md
source_hash: "3a0a23c2"
translator: agent
reviewed_by: ""
---

::: exercise exr:ftgt-x2-minus-3 {level=1}
Trova il gruppo di Galois di $x^2 - 3$ su $\mathbb{Q}$, su $\mathbb{Q}(\sqrt 3)$ e su $\mathbb{Q}(\sqrt 2)$. In ogni caso spiega come il gruppo agisce sulle radici.
:::

::: exercise exr:ftgt-galois-or-not {level=1}
Quali di queste estensioni sono di Galois? Spiega il perché per ciascuna: $\mathbb{Q}(\sqrt 2 + \sqrt 3)/\mathbb{Q}$, $\mathbb{Q}(\sqrt[3]{5})/\mathbb{Q}$, $\mathbb{Q}(i, \sqrt[3]{2})/\mathbb{Q}$, $\mathbb{Q}(e^{2\pi i/5})/\mathbb{Q}$ e $\mathbb{F}_9/\mathbb{F}_3$.
:::

::: exercise exr:ftgt-fourth-root-2 {level=1}
Sia $\delta = \sqrt[4]{2}$ reale. Trova $\operatorname{Aut}(\mathbb{Q}(\delta)/\mathbb{Q})$ e il suo campo fisso. Quali delle quattro condizioni del @thm:ftgt-galois-equiv non valgono per $\mathbb{Q}(\delta)/\mathbb{Q}$?
:::

::: exercise exr:ftgt-orbit-v4 {level=1}
In $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$, trova l'orbita di $\sqrt 2 + \sqrt 6$ sotto $V_4$ e il suo polinomio minimo su $\mathbb{Q}$. $\sqrt 2 + \sqrt 6$ genera $L$? Quali elementi di $V_4$ fissano $\sqrt 2\sqrt 3$?
:::

::: exercise exr:ftgt-zeta7-real {level=1}
Sia $\zeta = e^{2\pi i/7}$ e $c = \zeta + \zeta^6 = 2\cos(2\pi/7)$. Dimostra che il coniugio complesso è $\sigma_6$, e che il suo campo fisso è $\mathbb{Q}(c)$, di grado 3. Trova il polinomio minimo di $c$ come prodotto lungo la sua orbita $\{\zeta + \zeta^6, \zeta^2 + \zeta^5, \zeta^3 + \zeta^4\}$.
:::

::: exercise exr:ftgt-three-quadratics {level=2 compute=true}
Sia $L$ il campo di spezzamento di $(x^2 - 2)(x^2 - 3)(x^2 - 5)$ su $\mathbb{Q}$. Dimostra che $\operatorname{Gal}(L/\mathbb{Q}) \cong (\mathbb{Z}/2)^3$. Dimostra che il gruppo ha 7 sottogruppi di indice 2, ed elenca i 7 campi quadratici contenuti in $L$. Poi esegui `Correspondence` del pacchetto `examples/A5/galois` sulle sei radici, e verifica il numero di sottogruppi e i campi quadratici che trova.
:::

::: exercise exr:ftgt-zeta8 {level=2}
Sia $\zeta = e^{2\pi i/8}$. Dimostra che $\operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q}) \cong (\mathbb{Z}/8)^\times$ è un gruppo di Klein. Trova i suoi tre sottogruppi di ordine 2 e i loro campi fissi, ciascuno con un generatore che è una somma orbitale di una potenza di $\zeta$.
:::

::: exercise exr:ftgt-x4-minus-5-over-i {level=2}
Trova il gruppo di Galois di $x^4 - 5$ su $\mathbb{Q}(i)$, e tutti i campi compresi tra $\mathbb{Q}(i)$ e il campo di spezzamento.
:::

::: exercise exr:ftgt-cyclic-four {level=2}
Sia $L/K$ un'estensione di Galois con gruppo ciclico di ordine 4. Dimostra che esiste esattamente un campo strettamente compreso tra $K$ e $L$, e che è di Galois su $K$. Trovalo per $L = \mathbb{Q}(\zeta)$ con $\zeta = e^{2\pi i/5}$.
:::

::: exercise exr:ftgt-a4-fields {level=2}
Sia $L/K$ un'estensione di Galois con gruppo $A_4$. Quanti campi intermedi ci sono di ciascun grado su $K$? Quali di essi sono di Galois su $K$? Dimostra che non esiste un campo di grado 2 su $K$ contenuto in $L$.
:::

::: exercise exr:ftgt-sylow-subfield {level=2}
Sia $L/K$ un'estensione di Galois di grado $2^km$ con $m$ dispari. Dimostra che esiste un campo intermedio $E$ con $[E : K] = m$. Se il gruppo è $S_4$, qual è il grado di un tale $E$? È di Galois su $K$?
:::

::: exercise exr:ftgt-lean-card-aut {level=2 lean=true}
Dimostra in Lean che un'estensione di Galois di grado 6 ha esattamente 6 automorfismi, il conteggio della condizione (c) nel @thm:ftgt-galois-equiv. Riscrivi con `IsGalois.card_aut_eq_finrank`.

```lean
example (K L : Type*) [Field K] [Field L] [Algebra K L] [FiniteDimensional K L]
    [IsGalois K L] (h : Module.finrank K L = 6) :
    Nat.card (L ≃ₐ[K] L) = 6 := by
  sorry
```
:::

::: lean exr:ftgt-lean-card-aut
:::

::: exercise exr:ftgt-dedekind-embeddings {level=3}
Sia $L/K$ un'estensione finita, $M$ un campo, e $\sigma_1, \dots, \sigma_n \colon L \to M$ omomorfismi di campi distinti che coincidono su $K$.

1. Dimostra che $\sigma_1, \dots, \sigma_n$ sono linearmente indipendenti su $M$.
2. Deduci che $n \leq [L : K]$, con il ragionamento della prima metà della dimostrazione del @thm:ftgt-artin.
:::

::: exercise exr:ftgt-rational-functions {level=3}
Sia $k$ un campo e $L = k(t)$ il campo delle funzioni razionali. Sostituendo $t \mapsto r(t)$ per ciascuno di
$$ t, \quad 1 - t, \quad \frac{1}{t}, \quad \frac{1}{1 - t}, \quad \frac{t - 1}{t}, \quad \frac{t}{t - 1} $$
si ottengono sei automorfismi di $L$ su $k$, che formano un gruppo $H \cong S_3$. Dimostra che
$$ j = \frac{(t^2 - t + 1)^3}{t^2(t - 1)^2} $$
è fissato da $H$, e che $L^H = k(j)$. (Usa il @thm:ftgt-artin, e trova un polinomio di grado 6 su $k(j)$ con radice $t$.)
:::

::: exercise exr:ftgt-normal-closure-core {level=3}
Sia $L/K$ finita e separabile, $M$ una chiusura normale di $L/K$, $G = \operatorname{Gal}(M/K)$ e $H = \operatorname{Gal}(M/L)$.

1. Dimostra che $M$ è il composto dei campi $\sigma(L)$ per $\sigma \in G$.
2. Dimostra che l'intersezione dei coniugati $\sigma H\sigma^{-1}$, $\sigma \in G$, è banale.
3. Verifica entrambe le affermazioni per $L = \mathbb{Q}(\sqrt[3]{2})$ su $\mathbb{Q}$.
:::

::: exercise exr:ftgt-finitely-many-fields {level=3}
1. Dimostra che un'estensione finita separabile $L/K$ ha solo un numero finito di campi intermedi.
2. Dimostra che uno spazio vettoriale su un campo infinito non è unione di un numero finito di sottospacci propri.
3. Deduci che se $K$ è infinito, allora $L = K(\alpha)$ per un certo $\alpha \in L$.
:::

::: exercise exr:ftgt-galois1846 {level=4 source=galois1846}
Galois definì il gruppo di un'equazione tramite le relazioni tra le sue radici. Sia $f \in K[x]$ separabile con radici $\alpha_1, \dots, \alpha_n$ in un campo di spezzamento $L$. Chiama una permutazione $\pi$ di $\{1, \dots, n\}$ ammissibile quando ogni polinomio $P \in K[x_1, \dots, x_n]$ con $P(\alpha_1, \dots, \alpha_n) = 0$ soddisfa anche $P(\alpha_{\pi(1)}, \dots, \alpha_{\pi(n)}) = 0$.

1. Dimostra che le permutazioni ammissibili sono esattamente le permutazioni $\pi_\sigma$ delle radici date da $\sigma \in \operatorname{Gal}(f)$.
2. La Proposizione I di Galois aggiunge che un'espressione razionale nelle radici il cui valore non cambia per nessuna permutazione ammissibile appartiene a $K$. Dimostra questo fatto.
:::

::: exercise exr:ftgt-artin1944 {level=4 source=artin1944}
Artin elencò i campi intermedi di un'estensione di Galois tramite polinomi. Sia $L/K$ un'estensione di Galois, $L = K(\gamma)$, e $H$ un sottogruppo di $\operatorname{Gal}(L/K)$. Sia
$$ g_H = \prod_{h \in H}\,(x - h(\gamma)) . $$
Dimostra che i coefficienti di $g_H$ generano $L^H$ su $K$. Deduci che $L/K$ ha al più $2^{[L : K]}$ campi intermedi, poiché ciascuno è generato dai coefficienti di un fattore monico di $m_\gamma$ in $L[x]$.
:::
