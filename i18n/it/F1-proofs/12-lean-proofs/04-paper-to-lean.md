---
title: Dalla carta a Lean
source: content/F1-proofs/12-lean-proofs/04-paper-to-lean.md
source_hash: "b2dec4ba"
translator: agent
reviewed_by: ""
---

I Capitoli 1, 2, 3, 5, 7, 10 e 11 hanno ciascuno svolto una dimostrazione in Lean. Questa sezione mette insieme i pezzi. Elenca le tattiche di cui una breve dimostrazione ha bisogno e mostra come ogni passo di una dimostrazione su carta diventa una tattica.

::: definition def:tactic (Tattica) {lean="none: a tactic is not a declaration"}
Una **tattica** è un comando in una dimostrazione Lean che modifica l'obiettivo. Essa chiude l'obiettivo, oppure lo sostituisce con uno o più nuovi obiettivi più facili da dimostrare. Una dimostrazione in modalità tattica è la parola `by` seguita da un elenco di tattiche, e la dimostrazione è completa quando non resta alcun obiettivo.
:::

Una tattica non è un teorema, e Lean non la conserva dopo la dimostrazione. Essa costruisce soltanto un termine di dimostrazione, che Lean poi verifica. Quindi due elenchi diversi di tattiche possono costruire la stessa dimostrazione.

## L'infoview

Quando scrivi una dimostrazione in un editor con Lean, un pannello accanto al codice mostra il contesto e l'obiettivo nella posizione del cursore. Questo pannello è l'infoview. La @fig:lean-infoview la mostra in tre punti di una dimostrazione. Sposta il cursore una riga alla volta e leggi l'infoview ogni volta. Questo è il modo migliore per leggere una dimostrazione Lean, e il modo migliore per scriverne una.

::: figure fig:lean-infoview {fig=f1-lean-infoview width=1.0}
L'infoview in tre punti della dimostrazione che $a \mid b$ e $b \mid c$ comportano $a \mid c$. (a) All'inizio: tre numeri, due ipotesi e l'obiettivo. (b) Dopo `rcases` su entrambe le ipotesi: i testimoni $k$ e $l$ e due equazioni. (c) Dopo `use k * l`: l'obiettivo è un'equazione, che `rw` e `ring` dimostrano.
:::

## Le tattiche principali

Ogni tattica nella tabella qui sotto compie un passo di una dimostrazione su carta. La colonna centrale dà le parole di quel passo.

| Tattica | Su carta | Che cosa fa all'obiettivo |
| --- | --- | --- |
| `intro x h` | «Sia $x$ ...; supponiamo ...» | sposta un $\forall$ o l'ipotesi di un $\Rightarrow$ nel contesto |
| `apply t` | «Per il teorema $t$, basta dimostrare ...» | sostituisce l'obiettivo con le ipotesi di $t$ |
| `exact e` | «Questa è $e$.» | chiude l'obiettivo con la dimostrazione $e$ |
| `rw [h]` | «Sostituiamo il membro di destra di $h$ a quello di sinistra.» | riscrive l'obiettivo con l'equazione $h$ |
| `simp` | «Semplificando, ...» | usa molte equazioni note per semplificare l'obiettivo |
| `induction n with` | «Per induzione su $n$.» | suddivide l'obiettivo nel caso base e nel passo induttivo |
| `rcases h with ...` | «Sia $k$ tale che ...», «Nel primo caso ...» | scompone un $\exists$, un $\wedge$ o un $\vee$ in un'ipotesi |
| `use a` | «Prendi $a$.» | fornisce il testimone per un $\exists$ nell'obiettivo |
| `constructor` | «Dimostriamo entrambe le parti.» | suddivide un $\wedge$ o un $\Leftrightarrow$ nell'obiettivo |
| `left`, `right` | «Dimostriamo la prima (seconda) parte dell'«o».» | sceglie un lato di un $\vee$ nell'obiettivo |
| `omega` | «Per l'aritmetica.» | dimostra equazioni e disuguaglianze lineari su $\mathbb{N}$ e $\mathbb{Z}$ |
| `decide` | «Verificando tutti i casi.» | calcola la verità di un enunciato con un numero finito di casi |

Le tattiche `ring`, `norm_num` e `by_contra` dei capitoli precedenti restano in uso. La tattica `ring` dimostra equazioni mediante le regole dell'algebra, `norm_num` dimostra fatti su numeri dati, e `by_contra h` avvia una dimostrazione per assurdo.

La @fig:tactic-goals mostra come tre di queste tattiche modificano l'obiettivo. La tattica `intro` sposta una parte dell'obiettivo nel contesto. La tattica `apply` lavora a ritroso, dall'obiettivo a nuovi obiettivi. La tattica `rcases` lavora in avanti, da un'ipotesi a nuove ipotesi.

::: figure fig:tactic-goals {fig=f1-tactic-goals width=1.0}
Come tre tattiche modificano il contesto (sopra la linea) e l'obiettivo (sotto la linea). (a) `intro` sposta l'ipotesi di un'implicazione nel contesto. (b) `apply` sostituisce l'obiettivo con le ipotesi di un teorema. (c) `rcases` sostituisce un'ipotesi con «o» con due casi, ciascuno con il proprio obiettivo.
:::

## Quattro traduzioni

Ogni esempio qui sotto parte da una dimostrazione su carta e fornisce la dimostrazione Lean con gli stessi passi.

::: example ex:lp-set-distributive (Insiemi)
*Affermazione.* $A \cap (B \cup C) \subseteq (A \cap B) \cup (A \cap C)$.

*Dimostrazione.* Sia $x \in A \cap (B \cup C)$. Allora $x \in A$, e $x \in B$ oppure $x \in C$. Se $x \in B$, allora $x \in A \cap B$. Se $x \in C$, allora $x \in A \cap C$. In entrambi i casi $x$ appartiene all'unione.

```lean
example {α : Type} (A B C : Set α) :
    A ∩ (B ∪ C) ⊆ (A ∩ B) ∪ (A ∩ C) := by
  intro x hx
  rcases hx with ⟨hA, hB | hC⟩
  · left
    exact ⟨hA, hB⟩
  · right
    exact ⟨hA, hC⟩
```

La prima riga corrisponde a «Sia $x \in A \cap (B \cup C)$». Il pattern `⟨hA, hB | hC⟩` scompone la «e» e poi l'«o» in un solo passo, quindi la seconda riga corrisponde a «Allora $x \in A$, e $x \in B$ oppure $x \in C$». I due punti elenco sono i due casi. In ogni caso `left` o `right` sceglie il lato dell'unione, e `exact` fornisce i due fatti dell'intersezione.
:::

::: example ex:lp-dvd-trans (Divisibilità)
*Affermazione.* Se $a \mid b$ e $b \mid c$, allora $a \mid c$. È il punto 2 della @prop:divides-rules.

*Dimostrazione.* Sia $b = ak$ e $c = bl$. Allora $c = (ak)l = a(kl)$, quindi $a \mid c$ con testimone $kl$.

```lean
theorem dvd_trans' (a b c : ℕ) (h1 : a ∣ b) (h2 : b ∣ c) : a ∣ c := by
  rcases h1 with ⟨k, hk⟩
  rcases h2 with ⟨l, hl⟩
  use k * l
  rw [hl, hk]
  ring
```

In Lean, `a ∣ b` significa che esiste un `k` tale che `b = a * k`. Quindi `rcases` fornisce `hk : b = a * k` e `hl : c = b * l`. Dopo `use k * l` l'obiettivo è `c = a * (k * l)`. Le riscritture mettono `b * l` al posto di `c` e poi `a * k` al posto di `b`, e `ring` dimostra `a * k * l = a * (k * l)`. Il simbolo `∣` si digita come `\mid`, e non è la barra `|` della tastiera. Il nome termina con un apice, poiché Mathlib ha già `dvd_trans`.
:::

::: example ex:lp-two-pow (Induzione)
*Affermazione.* $n + 1 \leq 2^n$ per ogni numero naturale $n$.

*Dimostrazione.* Per induzione su $n$. Per $n = 0$: $1 \leq 1$. Passo: supponiamo $k + 1 \leq 2^k$. Allora $2^{k+1} = 2^k \cdot 2 \geq 2(k + 1) \geq k + 2$.

```lean
theorem two_pow_ge (n : ℕ) : n + 1 ≤ 2 ^ n := by
  induction n with
  | zero => norm_num
  | succ k ih =>
    rw [pow_succ]
    omega
```

La riscrittura `pow_succ` trasforma $2^{k+1}$ in $2^k \cdot 2$. Poi `omega` completa il resto del passo. Tratta $2^k$ come un numero incognito $t$, e dimostra $k + 2 \leq t \cdot 2$ da $k + 1 \leq t$. La dimostrazione su carta usa lo stesso fatto.
:::

::: example ex:lp-decide (Verifiche finite)
Alcune affermazioni riguardano un numero finito di casi, e Lean può verificare ogni caso calcolando.

```lean
example : 2 ∣ 10 ∧ 3 ∣ 12 := by
  constructor
  · decide
  · decide

example : ∀ n < 20, n * n % 4 = 0 ∨ n * n % 4 = 1 := by
  decide

example (n : ℕ) (h : n % 4 = 3) : n % 2 = 1 := by
  omega
```

Il primo esempio suddivide la «e» con `constructor`, e `decide` verifica ciascuna parte. Il secondo verifica 20 casi. Non dimostra l'affermazione per ogni $n$: per quello servono l'algoritmo della divisione e quattro casi, come nel @thm:division-algorithm. Il terzo riguarda ogni $n$, e `omega` lo dimostra, poiché si tratta di un fatto di aritmetica lineare con resti.
:::

## Scrivere una dimostrazione Lean

Per scrivere una dimostrazione Lean, scrivi prima la dimostrazione su carta. Poi procedi passo per passo:

1. Scrivi l'enunciato, e concludilo con `:= by sorry`. La parola `sorry` rappresenta una dimostrazione mancante. Lean accetta il file con un avviso, così sai che l'enunciato è scritto correttamente in Lean.
2. Metti la prima tattica prima di `sorry`, e leggi il nuovo obiettivo nell'infoview.
3. Ripeti finché l'obiettivo non è chiuso, e poi cancella `sorry`.

Quando una tattica fallisce, Lean la sottolinea in rosso e fornisce un messaggio. Il messaggio più comune è «type mismatch», quando a `exact` è stata data una dimostrazione di un enunciato diverso. Un altro è «did not find instance of the pattern», quando `rw` non ha trovato nulla da riscrivere. In entrambi i casi, rileggi l'obiettivo: spesso non è quello che avevi in mente.

::: check chk:lp-lean
1. Nell'@ex:lp-set-distributive, qual è l'obiettivo dopo la riga `left`?
2. Nell'@ex:lp-dvd-trans, l'ordine `rw [hk, hl]` fallisce. Perché?
3. Quale tattica della tabella di questa sezione corrisponde al passo «Prendi $x = 3$» di una dimostrazione su carta?
:::
