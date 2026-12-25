---
title: "Irrilevanza delle dimostrazioni ed eliminazione dei subsingoletti"
source: content/F7-type-theory/10-universes/06-univ-irrelevance.md
source_hash: "dff75969"
translator: agent
reviewed_by: ""
---

Lean sceglie l'irrilevanza delle dimostrazioni e la mette nella conversione. Questa sezione enuncia la regola, individua le proposizioni che si possono ancora eliminare in ogni sort e mostra che `∃` nasconde il suo testimone.

## Irrilevanza nella conversione

Il test di conversione di Lean ha una regola che guarda i tipi: se `p : Prop` e `h₁ h₂ : p`, allora `h₁ ≡ h₂`. Questa regola è l'**irrilevanza definizionale delle dimostrazioni**. F4 ha enunciato l'irrilevanza delle dimostrazioni come teorema (@prop:typ-proof-irrelevance); in Lean vale per `rfl`.

::: proposition prop:univ-irrelevance (Irrilevanza delle dimostrazioni in Lean)
1. Se `p : Prop` e `h₁ h₂ : p`, allora `rfl : h₁ = h₂`. Il teorema `proof_irrel : ∀ {a : Prop} (h₁ h₂ : a), h₁ = h₂` lo enuncia.
2. Per ogni tipo `α` di una classe `Subsingleton α`, `Subsingleton.elim : ∀ (a b : α), a = b`, e ogni proposizione appartiene a questa classe.
:::

::: proof
Per la parte 1, `rfl : h₁ = h₁`, e il tipo `h₁ = h₁` è uguale per definizione a `h₁ = h₂` per la regola, quindi la regola di conversione dà `rfl : h₁ = h₂`. Per la parte 2, la classe `Subsingleton α` ha un solo campo, una dimostrazione che due termini qualsiasi di `α` sono uguali, e `Subsingleton.elim` la restituisce. Per una proposizione `p`, la parte 1 dà questo campo.
:::

::: lean prop:univ-irrelevance
:::

Per `Eq`, la regola rende ogni dimostrazione di `a = a` uguale a `rfl`, e trasportare lungo di essa non fa nulla (@exr:univ-subsingleton-proof). Il Capitolo 11 ritorna a questa regola, che la teoria dei tipi chiama K.

## Quali proposizioni eliminano in Type

::: definition def:univ-subsingleton-elim (Eliminazione dei subsingoletti)
Una dichiarazione induttiva in `Prop` (@def:indt-declaration), che non faccia parte di un blocco mutuo, ammette l'**eliminazione dei subsingoletti** se non ha costruttori, oppure se ha un solo costruttore i cui argomenti sono tutti dimostrazioni o indici. Qui una dimostrazione è un argomento il cui tipo è una proposizione, e un indice è uno degli indici del tipo di risultato del costruttore. Lean dà a una proposizione così un ricursore con motivo in `Sort u` per ogni livello `u`. Ogni altra proposizione induttiva ha un ricursore con motivo solo in `Prop`.
:::

::: lean def:univ-subsingleton-elim
:::

Quindi `False` (nessun costruttore), `True`, `And` (due dimostrazioni), `Eq` (nessun argomento) e `Acc` ammettono l'eliminazione grande. Per `Acc.intro (x : α) (h : ∀ y, r y x → Acc r y) : Acc r x`, l'argomento `x` è l'indice del risultato e `h` è una dimostrazione. È l'eliminazione grande che la @prop:indt-acc usava per definire funzioni per ricorsione ben fondata. `Or` ha due costruttori. In `Exists.intro (w : α) (h : p w)` il testimone `w` è un dato e non è un indice, poiché `Exists p` non ha indici. La @fig:univ-elimination dà la tabella.

::: figure fig:univ-elimination {fig=f7-univ-elimination width=1.0}
Quali proposizioni induttive eliminano in `Type`. Ogni riga dà una proposizione, il numero dei suoi costruttori, gli argomenti del suo costruttore che sono dati e non indici, e il verdetto. Le prime cinque righe, in blu, si eliminano in ogni sort. Le ultime quattro, in arancione, si eliminano solo in `Prop`.
:::

::: theorem thm:univ-subsingleton (L'eliminazione dei subsingoletti è sicura) {lean="none: the terms and the definitional equality of inductive propositions are not defined in Lean"}
Sia $T$ una proposizione induttiva che ammette l'eliminazione dei subsingoletti, con un solo costruttore $c$. Se $c\,\vec{a}$ e $c\,\vec{b}$ hanno lo stesso tipo $T\,\vec{p}\,\vec{\imath}$, allora $a_k \equiv b_k$ per ogni $k$. Quindi i ridotti ι di $T.\mathrm{rec}\,\vec{f}\,(c\,\vec{a})$ e di $T.\mathrm{rec}\,\vec{f}\,(c\,\vec{b})$ sono uguali per definizione.
:::

::: proof
Mostriamo $a_k \equiv b_k$ per induzione su $k$. Se $a_k$ è una dimostrazione, il suo tipo è il tipo del $k$-esimo ragionamento con $a_1, \dots, a_{k-1}$ sostituiti, e il tipo di $b_k$ è lo stesso con $b_1, \dots, b_{k-1}$. Questi tipi sono uguali per ipotesi induttiva, quindi $a_k \equiv b_k$ per l'irrilevanza. Altrimenti $a_k$ è il $j$-esimo indice del risultato, quindi l'$j$-esimo indice del tipo di $c\,\vec{a}$ è $a_k$ e quello di $c\,\vec{b}$ è $b_k$. Entrambi i tipi sono $T\,\vec{p}\,\vec{\imath}$, quindi $a_k \equiv \imath_j \equiv b_k$. Qui usiamo che gli argomenti della costante $T$ sono uguali quando lo sono le applicazioni: per le forme normali vale per il teorema di Church e Rosser. Il ridotto ι è $f\,\vec{a}$ seguito da una chiamata ricorsiva per ogni argomento ricorsivo (@def:indt-recursor). Ogni pezzo per $\vec{a}$ è uguale al pezzo corrispondente per $\vec{b}$, quindi i ridotti sono uguali.
:::

L'irrilevanza rende $c\,\vec{a} \equiv c\,\vec{b}$, e il teorema dice che il ricursore è d'accordo. Per `Or` i due ridotti nel @thm:univ-no-large-or sono `true` e `false`, e questo accordo manca. La condizione è un controllo sintattico, quindi rifiuta alcune dichiarazioni sicure. `Ev n` ha al massimo una dimostrazione per ogni `n`, ma ha due costruttori, e Lean non le concede l'eliminazione grande. L'eliminazione grande di `Acc` ha anche un costo: con l'irrilevanza definizionale delle dimostrazioni rende indecidibile la conversione di Lean [@carneiro2019].

Il criterio è `LargeElim` in `examples/F7/univ`, sulle dichiarazioni di `examples/F7/indt`:

::: algorithm alg:univ-subsingleton (Il criterio dei subsingoletti)
Ingressi: una dichiarazione induttiva. Uscita: se si può eliminare in ogni sort, con un motivo.

1. Se la dichiarazione non è in `Prop`, rispondi sì.
2. Se non ha costruttori, rispondi sì. Se ne ha due o più, rispondi no.
3. Per ogni argomento dell'unico costruttore: se il suo tipo è una proposizione, continua; se è uno degli indici del risultato, continua; altrimenti rispondi no e indica l'argomento.
4. Rispondi sì.
:::

::: lean alg:univ-subsingleton
:::

Il passo 3 è il ciclo di `LargeElim`. Un argomento conta come dimostrazione quando la testa del suo tipo è in `props`: un parametro il cui tipo termina in `Prop`, il tipo che si sta dichiarando, `True`, `False` o `Eq`.

```go file=examples/F7/univ/subsingleton.go region=univ-subsingleton
args, res := d.Args(d.Ctors[0])
idx := res.Args[len(d.Params):]
for _, a := range args {
    if _, r := indt.Spine(a.Ty); props[r.Head] {
        continue // a proof: its type is a proposition
    }
    if !occursIn(a.Name, idx) {
        return false, fmt.Sprintf("the argument %s : %s is data, not an index", a.Name, a.Ty)
    }
}
return true, "one constructor, every argument a proof or an index"
```

`univ -sub` stampa

```text
True      every sort  one constructor, every argument a proof or an index
False     every sort  no constructor
Eq        every sort  one constructor, every argument a proof or an index
And       every sort  one constructor, every argument a proof or an index
Acc       every sort  one constructor, every argument a proof or an index
Or        Prop only   2 constructors
Exists    Prop only   the argument w : α is data, not an index
Nonempty  Prop only   the argument val : α is data, not an index
Ev        Prop only   2 constructors
```

e Lean è d'accordo su ogni riga: i motivi di `True.rec`, `False.rec`, `Eq.rec`, `And.rec` e `Acc.rec` hanno valori in `Sort u_1`, e quelli degli altri quattro in `Prop`.

## Exists è troncato

::: proposition prop:univ-exists-truncated (Exists nasconde il suo testimone)
Sia `α : Sort u`, `p : α → Prop` e `β : Sort v`. Ogni `f : (∃ x, p x) → β` soddisfa `f h₁ ≡ f h₂` per tutti `h₁ h₂ : ∃ x, p x`. Quindi se `p a` e `p b` valgono con `a ≠ b`, nessuna funzione `w : (∃ x, p x) → α` ha `w ⟨x, h⟩ = x` per ogni `x` e `h : p x`.
:::

::: proof
Il tipo `∃ x, p x` è una proposizione, quindi `h₁ ≡ h₂` per l'irrilevanza, e `f h₁ ≡ f h₂` per congruenza. Se `w` esistesse, allora `a = w ⟨a, h_a⟩` e `w ⟨a, h_a⟩ ≡ w ⟨b, h_b⟩` e `w ⟨b, h_b⟩ = b`, quindi `a = b`.
:::

::: lean prop:univ-exists-truncated
:::

Quindi `∃ x, p x` ricorda che un testimone esiste, e nessun termine di Lean può rileggerlo. È il troncamento del sottotipo `{x // p x}` a una proposizione, e `Nonempty α` è il troncamento di `α`. L'assioma `Classical.choice : Nonempty α → α` del Capitolo 12 è l'unica via di ritorno.

::: check chk:univ-irrelevance
1. `Nonempty α` ammette l'eliminazione dei subsingoletti? Che cosa ne segue per una funzione da `Nonempty α` ad `α`?
2. Sia `f : (∃ n : ℕ, n > 3) → ℕ`, con `h₄ : 4 > 3` e `h₅ : 5 > 3`. Che cosa dice la @prop:univ-exists-truncated su `f ⟨4, h₄⟩` e `f ⟨5, h₅⟩`?
:::
