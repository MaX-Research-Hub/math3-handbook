---
title: L'infoview
source: content/F4-formal-mathematics/01-lean-and-the-editor/03-ide-infoview.md
source_hash: "7bfcd57e"
translator: agent
reviewed_by: ""
---

Quando scrivi una dimostrazione su carta, tieni nella testa ciò che sai e ciò che resta da dimostrare. Lean conserva tutto questo in un elenco e te lo mostra in ogni punto della dimostrazione. L'**infoview** è il pannello dell'editor che mostra ciò che Lean sa nel punto del cursore. Mostra lo stato della dimostrazione, i risultati di `#check` e `#eval` e i messaggi relativi alla riga. L'hai incontrato nella @sec:paper-to-lean. In questa sezione la leggiamo con attenzione.

## L'obiettivo

La cosa principale nell'infoview è l'obiettivo. In F1 lo abbiamo descritto a parole. Ecco la definizione.

::: definition def:ide-goal (Obiettivo) {lean="none: a goal is a state of the elaborator, printed in the infoview, not a declaration"}
Un **obiettivo** è un enunciato che resta da dimostrare, insieme al suo contesto. Il contesto è un elenco di nomi, ciascuno con un tipo. Un nome il cui tipo è un tipo di oggetti, come `ℕ` o `Set ℝ`, è una variabile. Un nome il cui tipo è un enunciato è un'ipotesi: un fatto che puoi usare. L'enunciato che resta da dimostrare è la meta. Lean stampa un obiettivo come il suo contesto, una voce per riga, poi il simbolo `⊢` (il tornello) e la meta.
:::

Una tattica agisce sul primo obiettivo. Lo chiude, oppure lo sostituisce con nuovi obiettivi. Una dimostrazione con tattiche è completa quando non resta alcun obiettivo. Le parole «obiettivo» e «meta» vengono spesso usate per la stessa cosa, l'enunciato dopo `⊢`. In questo libro diciamo «obiettivo» per l'intero stato della @def:ide-goal e «meta» per l'enunciato dopo il tornello.

La @fig:ide-goal-anatomy mostra un obiettivo con le sue parti nominate. È l'obiettivo della @fig:ide-opening, dopo la riga `use a + b`.

::: figure fig:ide-goal-anatomy {fig=f4-ide-goal-anatomy width=1.0}
Un obiettivo con le sue parti. La prima riga nomina il caso. Poi vengono le variabili `m`, `n`, `a` e `b`, di tipo `ℕ`, e le ipotesi `ha` e `hb`, che sono uguaglianze. La riga con il tornello `⊢` contiene la meta. La graffa a destra indica ciò che puoi usare e ciò che devi dimostrare.
:::

Tre piccole cose nella figura ti aiutano a leggere un obiettivo rapidamente.

- I nomi dello stesso tipo condividono una riga: `m n a : ℕ` sta per tre righe `m : ℕ`, `n : ℕ` e `a : ℕ`.
- L'ordine del contesto è l'ordine in cui i nomi sono stati introdotti. Qui `a` e `ha` provengono da una tattica, e `b` e `hb` dalla successiva.
- La prima riga, `case h`, è il nome dell'obiettivo. Lean nomina gli obiettivi quando una tattica ne produce più di uno, o quando completa una parte di un enunciato. Ti serve il nome solo quando scegli un obiettivo per nome.

## L'obiettivo dopo ogni riga

La dimostrazione qui sotto è quella della @fig:ide-opening. Scrivila e posiziona il cursore alla fine di ogni riga, una per volta.

```lean
example (m n : ℕ) (hm : Even m) (hn : Even n) : Even (m + n) := by
  obtain ⟨a, ha⟩ := hm
  obtain ⟨b, hb⟩ := hn
  use a + b
  rw [ha, hb]
  ring
```

Alla fine della prima riga, dopo `by`, l'infoview mostra l'obiettivo prima della prima tattica. Le variabili `m` e `n` e le ipotesi `hm : Even m` e `hn : Even n` sono nel contesto, e la meta è `Even (m + n)`. In Mathlib, `Even m` afferma che esiste un `r` tale che `m = r + r`. La tattica `obtain ⟨a, ha⟩ := hm` scompone questa ipotesi, come faceva `rcases` in F1. Elimina `hm` e mette al suo posto un numero `a` e l'uguaglianza `ha`.

```text
m n : ℕ
hn : Even n
a : ℕ
ha : m = a + a
⊢ Even (m + n)
```

La @fig:ide-goal-steps mostra il resto. Ogni riga corrisponde a una riga della dimostrazione e, alla sua destra, c'è la parte dell'obiettivo che quella riga ha modificato.

::: figure fig:ide-goal-steps {fig=f4-ide-goal-steps width=1.0}
Una dimostrazione, con l'obiettivo dopo ogni riga. Le due righe `obtain` introducono ciascuna un numero e un'uguaglianza nel contesto. La riga `use a + b` dà il testimone, e la meta diventa un'uguaglianza. La riga `rw [ha, hb]` sostituisce `a + a` al posto di `m` e `b + b` al posto di `n`. La riga `ring` chiude l'obiettivo, e non resta alcun obiettivo.
:::

Leggi la figura dall'alto in basso e di' ogni passaggio a voce. «Sia $m = a + a$ e $n = b + b$. Prendiamo $a + b$ come testimone, quindi dobbiamo dimostrare $m + n = (a + b) + (a + b)$. In termini di $a$ e $b$ questo diventa $(a + a) + (b + b) = (a + b) + (a + b)$, che è vero per i calcoli algebrici.» Questa è la dimostrazione su carta, e l'infoview ne ha mostrato ogni passaggio.

## Un obiettivo che contiene un nuovo fatto

La tattica `have` aggiunge un fatto al contesto, con la sua dimostrazione. L'obiettivo è lo stesso, ma il contesto è più grande.

```lean
example (x : ℝ) (h : 0 < x) : 0 < x ^ 2 + x := by
  have h2 : 0 < x ^ 2 := by positivity
  linarith
```

Dopo la riga `have`, l'infoview mostra la nuova ipotesi `h2`.

```text
x : ℝ
h : 0 < x
h2 : 0 < x ^ 2
⊢ 0 < x ^ 2 + x
```

Ora la meta segue da `h` e `h2` sommandole, e `linarith` lo trova. La tattica `positivity` dimostra che un'espressione è positiva (o non negativa) a partire dalla sua forma: qui, un quadrato di un numero non nullo. Il Capitolo 7 dice di più su entrambe le tattiche.

## Obiettivi multipli

Alcune tattiche producono due obiettivi o più. La tattica `constructor` suddivide un obiettivo `p ∧ q` in un obiettivo per `p` e un obiettivo per `q`. L'infoview mostra allora tutti gli obiettivi, e una tattica agisce sul primo.

```lean
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  constructor
  · exact hp
  · exact hq
```

Dopo `constructor`, l'infoview mostra due obiettivi, con i nomi `left` e `right`.

```text
case left
p q : Prop
hp : p
hq : q
⊢ p

case right
p q : Prop
hp : p
hq : q
⊢ q
```

Il punto `·` (si scrive `\.`) avvia la dimostrazione di un obiettivo. Le righe dopo il punto, rientrate, devono chiudere completamente quell'obiettivo; se non lo fanno, Lean produce un errore. Usa un punto per ciascun obiettivo quando una tattica ne produce più di uno. Così la forma della dimostrazione mostra i casi, come fanno le parole «Nel primo caso» su carta.

## Il tipo atteso e il riquadro del mouse

L'infoview mostra altro oltre agli obiettivi. Quando il cursore è dentro un termine, l'infoview mostra il tipo atteso: il tipo che un termine in quella posizione deve avere. Un buon modo per vederlo è scrivere `_` al posto di una parte di un termine. Lean ti dice allora cosa deve essere il buco.

```text
example (x : ℝ) (h : 0 < x) : 0 ≤ x := le_of_lt _
```

Il lemma `le_of_lt` trasforma una dimostrazione di `a < b` in una dimostrazione di `a ≤ b`. Quindi il buco deve essere una dimostrazione di `0 < x`, e il messaggio di errore lo dice: non sa come riempire il buco e mostra l'obiettivo del buco.

```text
don't know how to synthesize placeholder for argument `hab`
context:
x : ℝ
h : 0 < x
⊢ 0 < x
```

Ora `h` riempie il buco, e `le_of_lt h` è una dimostrazione.

Il riquadro del mouse è l'altro aiuto che hai sempre a portata di mano. Passa il mouse su un nome, una tattica o un simbolo, e un riquadro mostra che cosa è. Per un nome mostra il tipo e la documentazione, per una tattica la documentazione, per un simbolo l'abbreviazione. Un clic su un nome tenendo premuto Ctrl (Cmd su Mac) apre il file in cui è definito. Insieme, l'infoview e il riquadro del mouse rispondono alla maggior parte delle domande del tipo «cos'è questo?».

::: check chk:ide-infoview
1. Nell'obiettivo `x y : ℝ`, `hx : 0 < x`, `hxy : x < y`, `⊢ 0 < y`, quali nomi sono variabili e quali sono ipotesi? Qual è la meta?
2. Dopo `obtain ⟨a, ha⟩ := hm` nella dimostrazione qui sopra, l'ipotesi `hm` non è più nel contesto. Perché la dimostrazione non ne ha bisogno?
3. Un obiettivo è `⊢ p ∧ q ∧ r`. Quanti obiettivi ci sono dopo un `constructor`, e quali sono le loro mete?
:::
