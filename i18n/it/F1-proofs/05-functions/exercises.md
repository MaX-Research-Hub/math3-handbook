---
title: Esercizi
source: content/F1-proofs/05-functions/exercises.md
source_hash: "8b81eaac"
translator: agent
reviewed_by: ""
---

::: exercise exr:fun-which-functions {level=1}
Stabilisci se ciascuna regola è una funzione dal primo insieme al secondo. Se non lo è, indica quale condizione della @def:function non è soddisfatta.

1. $x \mapsto x^2 - 1$ da $\mathbb{Z}$ a $\mathbb{N}$.
2. $x \mapsto \lvert x \rvert$ da $\mathbb{Z}$ a $\mathbb{N}$.
3. $x \mapsto \tfrac{1}{x^2 - 4}$ da $\mathbb{R}$ a $\mathbb{R}$.
4. A una persona si associa il fratello o la sorella, dall'insieme di tutte le persone a sé stesso.
5. A un insieme $S$ si associa il suo elemento minimo, dall'insieme dei sottoinsiemi non vuoti di $\{1, 2, 3\}$ a $\{1, 2, 3\}$.
6. L'insieme $\{(1, a), (2, b), (3, a)\}$ come grafico da $\{1, 2, 3, 4\}$ a $\{a, b\}$.
:::

::: exercise exr:fun-image-preimage-compute {level=1}
1. Sia $f \colon \{1, 2, 3, 4, 5\} \to \{p, q, r, s\}$ con $f(1) = q$, $f(2) = s$, $f(3) = q$, $f(4) = p$ e $f(5) = s$. Trova $f(\{1, 3\})$, $f(\{1, 2, 3\})$, l'immagine di $f$, $f^{-1}(\{q\})$, $f^{-1}(\{r\})$ e $f^{-1}(\{p, s\})$.
2. Sia $g \colon \mathbb{R} \to \mathbb{R}$, $g(x) = x^2 - 2x$. Trova $g([0, 3])$, $g^{-1}(\{3\})$, $g^{-1}([-1, 0])$ e $g^{-1}((-\infty, -2))$.
3. Sia $h \colon \mathbb{Z} \to \mathbb{Z}$, $h(n) = n^2$. Trova $h(\{-2, -1, 0, 1, 2\})$ e $h^{-1}(\{0, 1, 2, 3, 4\})$.
:::

::: exercise exr:fun-compose-compute {level=1}
1. Sia $f(x) = x^2 + 1$ e $g(x) = 3x - 2$ su $\mathbb{R}$. Trova le formule per $g \circ f$, $f \circ g$, $f \circ f$ e $g \circ g$, e il valore di ciascuna in $x = 2$.
2. Sia $u \colon \{1, 2, 3\} \to \{1, 2, 3\}$ con $u(1) = 2$, $u(2) = 3$, $u(3) = 1$. Trova $u \circ u$ e $u \circ u \circ u$.
3. Scrivi $F(x) = \tfrac{1}{(x - 1)^2 + 4}$ come composizione di tre funzioni più semplici su $\mathbb{R}$.
:::

::: exercise exr:fun-decide-injective {level=1}
Stabilisci se ciascuna funzione è iniettiva e se è suriettiva. Dai una dimostrazione o un controesempio in ogni caso.

1. $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = 5 - 4x$.
2. $g \colon \mathbb{Z} \to \mathbb{Z}$, $g(n) = n + 7$.
3. $h \colon \mathbb{N} \to \mathbb{N}$, $h(n) = 3n$.
4. $k \colon \mathbb{R} \to \mathbb{R}$, $k(x) = x^2 + 4x$.
5. $m \colon \mathbb{R} \to [0, 1)$, $m(x) = x - \lfloor x \rfloor$, dove $\lfloor x \rfloor$ è il più grande numero intero minore o uguale a $x$.
6. $s \colon \mathbb{Z} \times \mathbb{Z} \to \mathbb{Z}$, $s(a, b) = a + b$.
:::

::: exercise exr:fun-count-maps {level=1}
Sia $A = \{1, 2, 3\}$ e $B = \{a, b\}$.

1. Elenca tutte le funzioni da $A$ a $B$ come liste di valori $(f(1), f(2), f(3))$. Quante sono?
2. Quale di queste sono suriettive? Qualcuna è iniettiva?
3. Quante funzioni ci sono da $B$ ad $A$? Quante di queste sono iniettive?
4. Quante biiezioni ci sono da $\{1, 2, 3, 4\}$ a sé stesso?
:::

::: exercise exr:fun-image-intersection {level=2}
Sia $f \colon A \to B$, e siano $S$ e $S'$ sottoinsiemi di $A$.

1. Dimostra che $f(S \cup S') = f(S) \cup f(S')$.
2. Dimostra che $f(S \cap S') \subseteq f(S) \cap f(S')$.
3. Dimostra che $f(S \cap S') = f(S) \cap f(S')$ per tutti i sottoinsiemi $S$ e $S'$ di $A$ se e solo se $f$ è iniettiva.
:::

::: exercise exr:fun-preimage-operations {level=2}
Sia $f \colon A \to B$, e sia $(T_i)_{i \in I}$ una famiglia di sottoinsiemi di $B$. Dimostra che
$$ f^{-1}\Bigl(\bigcup_{i \in I} T_i\Bigr) = \bigcup_{i \in I} f^{-1}(T_i), \qquad f^{-1}\Bigl(\bigcap_{i \in I} T_i\Bigr) = \bigcap_{i \in I} f^{-1}(T_i) $$
e che $f^{-1}(T \setminus U) = f^{-1}(T) \setminus f^{-1}(U)$ per sottoinsiemi $T$ e $U$ di $B$. Poi mostra con un esempio che $f(S \setminus S') = f(S) \setminus f(S')$ può non valere.
:::

::: exercise exr:fun-prove-bijective {level=2}
Sia $A = \mathbb{R} \setminus \{1\}$ e $f \colon A \to A$, $f(x) = \tfrac{x + 1}{x - 1}$.

1. Verifica che $f(x) \neq 1$ per ogni $x \in A$, in modo che $f$ sia una funzione da $A$ ad $A$.
2. Calcola $f(f(x))$.
3. Concludi che $f$ è una biiezione e trova $f^{-1}$.
:::

::: exercise exr:fun-image-preimage-equal {level=2}
Sia $f \colon A \to B$.

1. Dimostra che $f(f^{-1}(T)) = T$ per ogni $T \subseteq B$ se e solo se $f$ è suriettiva.
2. Dimostra che $f^{-1}(f(S)) = S$ per ogni $S \subseteq A$ se e solo se $f$ è iniettiva.
:::

::: exercise exr:fun-lean-surjective-comp {level=2 lean=true}
In Lean con Mathlib, `Function.Surjective f` significa `∀ b, ∃ a, f a = b`. Completa la dimostrazione della @prop:comp-surjective:

```lean
example {α β γ : Type} (f : α → β) (g : β → γ)
    (hf : Function.Surjective f) (hg : Function.Surjective g) :
    Function.Surjective (g ∘ f) := by
  intro c
  obtain ⟨b, hb⟩ := hg c
  sorry
```

La tattica `obtain ⟨b, hb⟩ := hg c` prende l'elemento $b$ tale che $g(b) = c$ che `hg` fornisce per `c`, e dà il nome `hb` all'equazione. Sostituisci `sorry` con altre due righe: un altro `obtain`, e poi `exact` con una coppia di un elemento e una dimostrazione. Confronta la tua dimostrazione con quella nel testo.
:::

::: exercise exr:fun-right-inverse-choice {level=3}
Sia $f \colon A \to B$ suriettiva.

1. Usa l'assioma della scelta per la famiglia $(f^{-1}(\{b\}))_{b \in B}$ per costruire un'inversa destra $h$ di $f$.
2. Dimostra che ogni inversa destra di $f$ è iniettiva.
3. Trova tutte le inverse destre di $f \colon \{1, 2, 3, 4\} \to \{a, b\}$ con $f(1) = f(2) = a$ e $f(3) = f(4) = b$.
4. Spiega perché $f \colon \mathbb{R} \to [0, \infty)$, $f(x) = x^2$, ammette un'inversa destra che puoi scrivere senza usare l'assioma della scelta.
:::

::: exercise exr:fun-comp-injective-converse {level=3}
Siano $f \colon A \to B$ e $g \colon B \to C$.

1. Dimostra che se $g \circ f$ è iniettiva, allora $f$ è iniettiva.
2. Dimostra che se $g \circ f$ è suriettiva, allora $g$ è suriettiva.
3. Trova $f$ e $g$ tali che $g \circ f$ sia biiettiva, ma $f$ non suriettiva e $g$ non iniettiva.
4. Dimostra che se $g \circ f$ è iniettiva e $f$ è suriettiva, allora $g$ è iniettiva.
:::

::: exercise exr:fun-cancel {level=3}
Sia $f \colon A \to B$.

1. Dimostra che $f$ è iniettiva se e solo se, per ogni insieme $X$ e per tutte le funzioni $u, v \colon X \to A$, l'equazione $f \circ u = f \circ v$ implica $u = v$.
2. Dimostra che $f$ è suriettiva se e solo se, per ogni insieme $Y$ e per tutte le funzioni $u, v \colon B \to Y$, l'equazione $u \circ f = v \circ f$ implica $u = v$.
:::

::: exercise exr:fun-finite-inj-surj {level=3}
Sia $A$ un insieme finito e $f \colon A \to A$.

1. Dimostra che $f$ è iniettiva se e solo se $f$ è suriettiva. Usa le cardinalità di $A$ e di $f(A)$.
2. Mostra che entrambe le implicazioni non valgono per $A = \mathbb{N}$: trova una funzione iniettiva da $\mathbb{N}$ a $\mathbb{N}$ che non è suriettiva, e una suriettiva che non è iniettiva.
3. Sia $f \colon A \to A$ iniettiva, con $A$ finito. Dimostra che una composizione $f \circ f \circ \cdots \circ f$ di $k \geq 1$ copie di $f$ è uguale a $\operatorname{id}_A$. (Considera la lista $\operatorname{id}_A, f, f \circ f, \dots$ delle biiezioni di $A$, che sono in numero finito.)
:::

::: exercise exr:fun-lean-left-inverse {level=3 lean=true}
In Lean con Mathlib, `Function.LeftInverse g f` significa `∀ x, g (f x) = x`. Dimostra il punto 1 della @prop:left-inverse-injective:

```lean
example {α β : Type} (f : α → β) (g : β → α)
    (h : Function.LeftInverse g f) : Function.Injective f := by
  sorry
```

Inizia con `intro a b hab`, come nella @sec:functions-in-lean. Poi riscrivi l'obiettivo `a = b` con le due equazioni `h a` e `h b`, leggendo da destra a sinistra. Trova il lemma di Mathlib che dà il risultato in una riga.
:::

::: exercise exr:fun-imo-1987 {level=4 source=djukic2006}
Dimostra che non esiste alcuna funzione $f \colon \mathbb{N} \to \mathbb{N}$ tale che $f(f(n)) = n + 1987$ per ogni $n \in \mathbb{N}$. Era il Problema 4 delle Olimpiadi Internazionali della Matematica del 1987 [@djukic2006].

1. Dimostra che $f(n + 1987) = f(n) + 1987$ per ogni $n$. (Calcola $f(f(f(n)))$ in due modi.)
2. Concludi che il resto di $f(n)$ nella divisione per 1987 dipende solo dal resto di $n$, così che $f$ induce una funzione $r$ da $\{0, 1, \dots, 1986\}$ a sé stesso.
3. Dimostra che $r \circ r$ è l'identità e che $r$ ha un punto fisso, cioè un $k$ con $r(k) = k$.
4. Ricava una contraddizione dal punto fisso.
5. Per quali numeri $m \geq 1$ esiste una funzione $f \colon \mathbb{N} \to \mathbb{N}$ tale che $f(f(n)) = n + m$ per ogni $n$?
:::

## Parliamone

- Spiega a un amico perché «la funzione $x^2$» non è ancora una funzione nel senso di questo capitolo. Quali due insiemi devi indicare, e come cambiano le risposte alle domande «è iniettiva?» e «è suriettiva?» al variare di essi?
- Le persone di una città e i loro numeri di telefono: «da persona a numero di telefono» è una funzione? E «da numero di telefono a persona»? Discuti che cosa non va in ciascun senso, e che cosa significherebbe una biiezione tra i due insiemi.
- Perché la composizione si legge da destra a sinistra? Discuti con un compagno se una notazione come $f ; g$ per «prima $f$, poi $g$» sarebbe migliore, e trova situazioni nella vita quotidiana in cui l'ordine di due passi conta.
