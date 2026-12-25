---
title: Che cosa verifica Lean
source: content/F1-proofs/12-lean-proofs/06-what-lean-checks.md
source_hash: "9e36d6d7"
translator: agent
reviewed_by: ""
---

Quando Lean accetta una dimostrazione, ogni passo di essa segue dalle regole della logica, dalle definizioni e dagli assiomi. Nessun passo viene saltato e nessun caso viene dimenticato. Questo è molto più di quanto un lettore possa verificare a mano. Ma Lean verifica la dimostrazione dell'enunciato che hai scritto. Non verifica che l'enunciato dica ciò che intendevi. Questa sezione mostra che cosa verifica Lean, e quattro modi in cui una dimostrazione corretta dimostra la cosa sbagliata.

## Gli assiomi dietro una dimostrazione

Il comando `#print axioms` elenca gli assiomi che un teorema usa, attraverso tutti i lemmi che la sua dimostrazione usa. Ecco un esempio applicato a `exists_prime_gt`, il teorema dell'@exr:pc-lean-euclid: per ogni $n$ esiste un primo $p$ con $n < p$. La sua dimostrazione completa è nelle soluzioni del Capitolo 9.

```lean
#print axioms exists_prime_gt
```

```text
'exists_prime_gt' depends on axioms: [propext, Classical.choice, Quot.sound]
```

Questi sono i tre assiomi standard di Mathlib. L'assioma `propext` dice che due enunciati equivalenti sono uguali, `Classical.choice` è l'assioma della scelta, e `Quot.sound` è la regola per gli insiemi quoziente, che il Capitolo 6 ha costruito a partire dalle classi di equivalenza. Mathlib li usa ovunque, e una dimostrazione che contiene solo questi tre è completa.

Una dimostrazione che usa `sorry` non è completa. Lean accetta il file con un avviso, e `#print axioms` mostra la lacuna:

```lean
theorem bad_sorry (n : ℕ) : n * n = n + n := by sorry
#print axioms bad_sorry
```

```text
'bad_sorry' depends on axioms: [sorryAx]
```

L'assioma `sorryAx` dimostra ogni enunciato, anche quelli falsi: l'enunciato qui sopra è falso per $n = 1$. Quindi il primo controllo di una dimostrazione in Lean è che non contenga né `sorry` né il relativo avviso.

## Un enunciato che dice meno del suo nome

Il nome di un teorema è solo un nome. Lean non lo legge.

```lean
theorem infinitely_many_primes : ∃ p : ℕ, p.Prime := ⟨2, Nat.prime_two⟩
```

Lean lo accetta, dato che 2 è un primo. Ma l'enunciato dice solo che esiste un primo. Un enunciato sull'infinitudine dei primi deve dire che per ogni $n$ esiste un primo maggiore di $n$, come fa `exists_prime_gt`, oppure che l'insieme dei primi è infinito. La @fig:statement-intent mette i due enunciati uno accanto all'altro.

::: figure fig:statement-intent {fig=f1-statement-intent width=1.0}
Due enunciati che Lean accetta. (a) Il teorema chiamato `infinitely_many_primes` afferma solo $\exists p$, $p$ primo, e il primo 2 è una dimostrazione. (b) Il teorema `exists_prime_gt` afferma $\forall n \; \exists p$, $n < p$ e $p$ primo. Solo (b) dice che ci sono infiniti primi.
:::

## Ipotesi che non possono essere soddisfatte

Un teorema con ipotesi contraddittorie dimostra qualsiasi cosa.

```lean
theorem odd_bad (n : ℕ) (h1 : n < 3) (h2 : 5 < n) : n = 100 := by
  omega
```

Nessun numero naturale è minore di 3 e maggiore di 5, quindi il teorema vale per ogni $n$, perché «se $P$ allora $Q$» è vero quando $P$ è falso (Capitolo 1). Un teorema del genere è vero e inutile. Spesso l'errore è meno evidente, per esempio un'ipotesi `0 < x` insieme a `x < 0` nascosta in una definizione. Quando la dimostrazione di un enunciato difficile è sospettosamente breve, controlla che le sue ipotesi possano essere soddisfatte, dando un esempio che le soddisfi tutte.

## Operazioni diverse da quelle su carta

In Lean ogni funzione è definita per tutti gli ingressi. Quindi la sottrazione su $\mathbb{N}$ e la divisione devono dare qualche valore nei casi in cui su carta si direbbe «non definita».

```lean
#eval (2 : ℕ) - 5      -- 0
#eval (7 : ℕ) / 2      -- 3
#eval (1 : ℚ) / 0      -- 0
```

La sottrazione su $\mathbb{N}$ si ferma a 0, la divisione su $\mathbb{N}$ scarta il resto, e la divisione per 0 dà 0. Queste sono definizioni, non errori, e rendono molti lemmi più semplici da enunciare. Ma un enunciato può essere vero in Lean e falso su carta, o viceversa. Per esempio, `a - b + b = a` è falso in $\mathbb{N}$ per $a = 2$ e $b = 5$, ed è vero con l'ipotesi `b ≤ a`:

```lean
theorem sub_add_cancel' (a b : ℕ) (h : b ≤ a) : a - b + b = a := by
  omega
```

Quando un enunciato contiene una sottrazione o una divisione, controlla i casi in cui su carta non la permetteresti.

## Definizioni diverse dalle intenzioni

Una definizione può essere sbagliata nello stesso modo di un enunciato. Ecco una definizione di numero primo che riprende le parole «i suoi unici divisori sono 1 ed esso stesso»:

```lean
def MyPrime (p : ℕ) : Prop := ∀ d, d ∣ p → d = 1 ∨ d = p

example : MyPrime 1 := by
  intro d hd
  left
  exact Nat.dvd_one.mp hd
```

Il numero 1 soddisfa la definizione, ma 1 non è un primo. Le parole hanno omesso la condizione $p \geq 2$: un primo è un numero naturale $p \geq 2$ i cui unici divisori positivi sono 1 e $p$ (@def:prime). Ogni teorema su `MyPrime` è ora un teorema su un insieme diverso di numeri. Un modo di verificare una definizione è dimostrare che coincide con la definizione di Mathlib, oppure controllarla su pochi casi: 0, 1, 2, 4.

::: check chk:lp-checks
1. È vero che `∀ n : ℕ, n - 1 < n` in Lean? Se no, dai un controesempio e correggi l'enunciato.
2. Scrivi in Lean un enunciato, con il suo nome, che Lean dimostra subito e che dice meno del suo nome.
3. Quale numero accetta `MyPrime` che non è primo? 0 è accettato?
:::
