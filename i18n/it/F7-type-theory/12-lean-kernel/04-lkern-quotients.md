---
title: "Quozienti nel kernel"
source: content/F7-type-theory/12-lean-kernel/04-lkern-quotients.md
source_hash: "57faaaa9"
translator: agent
reviewed_by: ""
---

I tipi quoziente di F4 (@def:sfq-quotient-type) in Lean non sono tipi induttivi. Sono quattro costanti che il kernel aggiunge con una dichiarazione, `quotDecl`, e una regola di calcolo che il kernel conosce per nome. Con loro c'è l'assioma `Quot.sound`, e con l'assioma la dimostrazione dell'estensionalità funzionale di F4 (@prop:sfq-funext-from-quot).

## Le quattro costanti

::: definition def:lkern-quot (Le costanti del quoziente in Lean)
Per un tipo $A : \mathrm{Sort}\,u$ e una relazione $r : A \to A \to \mathrm{Prop}$, la dichiarazione `quotDecl` aggiunge quattro costanti:

$$ \begin{aligned} \mathrm{Quot}\,r &: \mathrm{Sort}\,u,\\ \mathrm{Quot.mk}\,r &: A \to \mathrm{Quot}\,r,\\ \mathrm{Quot.lift} &: (f : A \to B) \to (\forall a\,b,\ r\,a\,b \to f\,a = f\,b) \to \mathrm{Quot}\,r \to B,\\ \mathrm{Quot.ind} &: (\forall a,\ P\,(\mathrm{Quot.mk}\,r\,a)) \to \forall q : \mathrm{Quot}\,r,\ P\,q, \end{aligned} $$

con $A$, $r$, $B : \mathrm{Sort}\,v$ e $P : \mathrm{Quot}\,r \to \mathrm{Prop}$ come argomenti impliciti. Le loro regole di calcolo sono i passi ι

$$
\mathrm{Quot.lift}\,f\,h\,(\mathrm{Quot.mk}\,r\,a) \to f\,a, \qquad \mathrm{Quot.ind}\,h\,(\mathrm{Quot.mk}\,r\,a) \to h\,a .
$$ {#eq:lkern-quot-iota}

L'assioma `Quot.sound` ha tipo $r\,a\,b \to \mathrm{Quot.mk}\,r\,a = \mathrm{Quot.mk}\,r\,b$.
:::

::: lean def:lkern-quot
:::

Prima di aggiungere le quattro costanti, il kernel verifica che l'ambiente contenga `Eq` con il suo unico costruttore `Eq.refl`, poiché il tipo di `Quot.lift` menziona `Eq`. La regola dell'@eq:lkern-quot-iota si trova in `whnf_core` (@def:lkern-whnf, passo 3, e la @fig:lkern-quot). Se il sesto argomento di `Quot.lift`, o il quinto di `Quot.ind`, ha forma normale debole di testa `Quot.mk r a`, il kernel applica la funzione ad `a`.

::: figure fig:lkern-quot {fig=f7-lkern-quot width=1.0}
Le quattro costanti del quoziente in Lean. `Quot` e `Quot.mk` costruiscono il tipo e i suoi elementi; `Quot.lift` e `Quot.ind` prendono una funzione o una dimostrazione su $A$ e ne danno una su `Quot r`. Il passo ι di `Quot.lift` è la freccia in basso; l'assioma `Quot.sound`, in ombra, è l'unico assioma nella figura.
:::

La regola per `Quot.ind` costruisce una dimostrazione, e le dimostrazioni sono comunque uguali per la @prop:lkern-proof-irrelevance, quindi solo la regola per `Quot.lift` cambia ciò che il kernel può dimostrare. L'assioma `Quot.sound` non ha regole, quindi un cast lungo una delle sue dimostrazioni si blocca. Prendiamo $r\,a\,b := \mathrm{True}$ su `Nat` ed `e01 : Quot.mk r 0 = Quot.mk r 1` dato da `Quot.sound trivial`. Il termine chiuso `Eq.rec 5 e01`, con motivo costante `Nat`, non si riduce a un letterale, e Lean rifiuta `rfl` per la sua equazione con 5.

## Perché l'assioma è corretto

Il teorema seguente, che enunciamo senza dimostrarlo, è il motivo per cui l'assioma `Quot.sound` è sicuro.

::: theorem thm:lkern-quot-sound (Correttezza di Quot.sound) {lean="none: the set model of Lean is not defined in Lean"}
Interpretiamo ogni tipo come un insieme, come nel modello di Lean 3 nella tesi di Carneiro [@carneiro2019]. Sia $\mathrm{Quot}\,r$ l'insieme delle classi della più piccola relazione di equivalenza che contiene $r$, sia $\mathrm{Quot.mk}\,r\,a$ la classe di $a$, e sia $\mathrm{Quot.lift}\,f\,h$ la funzione che manda la classe di $a$ in $f\,a$. Allora le quattro costanti della @def:lkern-quot hanno i loro tipi, le regole dell'@eq:lkern-quot-iota valgono come equazioni, e `Quot.sound` è vera. Quindi Lean con `Quot.sound` è coerente se in questo modello lo è Lean senza.
:::

Ogni parte è un fatto sugli insiemi. `Quot.lift f h` è ben definita perché $h$ afferma che $f$ assume valori uguali su elementi in relazione, e quindi sulle classi della più piccola relazione di equivalenza che contiene $r$. `Quot.ind` vale perché ogni classe è la classe di qualche $a$. `Quot.sound` vale perché elementi in relazione hanno la stessa classe. Carneiro dà la dimostrazione completa nell'intero modello [@carneiro2019, Capitolo 6].

## Estensionalità funzionale, passo per passo

In Lean, l'estensionalità funzionale (@def:sfq-funext) è il teorema `funext`, dimostrato nel file `Init/Prelude.lean` con questo termine:

```lean
theorem funext {α : Sort u} {β : α → Sort v} {f g : (x : α) → β x}
    (h : ∀ x, Eq (f x) (g x)) : Eq f g :=
  let eqv (f g : (x : α) → β x) := ∀ x, Eq (f x) (g x)
  let extfunApp (f : Quot eqv) (x : α) : β x :=
    Quot.liftOn f
      (fun (f : ∀ (x : α), β x) => f x)
      (fun _ _ h => h x)
  congrArg extfunApp (Quot.sound h)
```

::: theorem thm:lkern-funext (Estensionalità funzionale dai quozienti)
Per funzioni $f, g : \Pi x{:}A.\,B\,x$, una dimostrazione di $\forall x,\ f\,x = g\,x$ dà una dimostrazione di $f = g$ che usa l'assioma `Quot.sound` e nessun altro. Il termine di prima è una dimostrazione di questo tipo, e il kernel di Lean la accetta.
:::

::: proof
Sia $E\,f\,g := \forall x,\ f\,x = g\,x$, una relazione sul tipo $\Pi x{:}A.\,B\,x$, e sia $e := \lambda q\,x.\,\mathrm{Quot.lift}\,(\lambda k.\,k\,x)\,(\lambda k\,k'\,p.\,p\,x)\,q$, di tipo $\mathrm{Quot}\,E \to \Pi x{:}A.\,B\,x$. Il secondo argomento di `Quot.lift` ha il tipo giusto: per $p : E\,k\,k'$, il termine $p\,x$ dimostra $k\,x = k'\,x$. Poiché $h : E\,f\,g$, l'assioma dà $\mathrm{Quot.sound}\,h : \mathrm{Quot.mk}\,E\,f = \mathrm{Quot.mk}\,E\,g$, e `congrArg e` applicato a questo termine ha tipo

$$
e\,(\mathrm{Quot.mk}\,E\,f) = e\,(\mathrm{Quot.mk}\,E\,g).
$$ {#eq:lkern-funext-type}

Il kernel deve mostrare che questo tipo è uguale per definizione a $f = g$. I passi ζ tolgono i due `let` quando il kernel inferisce il tipo del corpo (@def:lkern-whnf), e `Quot.liftOn q f h` è una definizione che un passo δ espande in `Quot.lift f h q`. Entrambi i lati dell'@eq:lkern-funext-type e $f = g$ hanno in testa `Eq`, quindi il kernel confronta gli argomenti (@def:lkern-defeq, passo 7). Sul lato sinistro, il kernel confronta $e\,(\mathrm{Quot.mk}\,E\,f)$ con la variabile libera $f$:

1. un passo β dà $\lambda x.\,\mathrm{Quot.lift}\,(\lambda k.\,k\,x)\,(\ldots)\,(\mathrm{Quot.mk}\,E\,f)$, un λ-termine, mentre $f$ è una variabile;
2. η per funzioni (passo 8) confronta il corpo con $f\,x$, per una nuova variabile $x$;
3. il passo ι di `Quot.lift`, l'@eq:lkern-quot-iota, dà $(\lambda k.\,k\,x)\,f$;
4. un passo β dà $f\,x$, che è il lato destro.

Gli stessi quattro passi mostrano $e\,(\mathrm{Quot.mk}\,E\,g) \equiv g$. Le costanti del termine sono `Quot`, `Quot.mk`, `Quot.lift`, `Quot.liftOn`, `congrArg`, `Eq` e `Quot.sound`, e solo quest'ultima è un assioma, quindi `#print axioms funext` dà `[Quot.sound]`.
:::

::: lean thm:lkern-funext
:::

Il passo ι al punto 3 fa il lavoro che F4 faceva con la regola del @thm:sfq-lift (@exr:lkern-funext-proof).

::: check chk:lkern-quotients
1. Perché al kernel non serve la regola per `Quot.ind` per decidere l'uguaglianza di due dimostrazioni?
2. A quale passo la dimostrazione del @thm:lkern-funext usa l'assioma `Quot.sound`, e a quale passo usa la regola di `Quot.lift`?
:::
