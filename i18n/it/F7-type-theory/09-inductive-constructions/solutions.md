---
title: Soluzioni
source: content/F7-type-theory/09-inductive-constructions/solutions.md
source_hash: "97f72ec5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cic-rules
1. $\mathrm{Prop}$ ha tipo $\mathrm{Sort}\,1$ e $A : \mathrm{Prop}$ ha sort $\mathrm{Sort}\,0$, quindi $\Pi A{:}\mathrm{Prop}.\,A$ ha sort $\mathrm{Sort}\,(\mathrm{imax}(1, 0)) = \mathrm{Prop}$. $\mathrm{Type}$ ha tipo $\mathrm{Sort}\,2$ e $A : \mathrm{Type}$ ha sort $\mathrm{Sort}\,1$, quindi $\Pi A{:}\mathrm{Type}.\,A$ ha sort $\mathrm{Sort}\,(\mathrm{imax}(2, 1)) = \mathrm{Type}\,1$.
2. Un passo δ sviluppa $\mathrm{add}$, due passi β danno $\mathrm{Nat.rec}\,(\lambda \_.\,\mathrm{Nat})\,2\,(\lambda (k\,\mathit{ih} : \mathrm{Nat}).\,\mathrm{Nat.succ}\,\mathit{ih})\,0$ e un passo ι dà $2$.
:::

::: answer chk:cic-inductives
1. Sì. $W\,\alpha : \mathrm{Type}\,1 = \mathrm{Sort}\,2$, quindi $\ell = 2$. Il tipo dell'argomento $\alpha \to \mathrm{Type}$ ha sort $\mathrm{Sort}\,(\mathrm{imax}(1, 2)) = \mathrm{Sort}\,2$, e $2 \le 2$, quindi la condizione 5 è soddisfatta. Le altre condizioni sono soddisfatte poiché $W$ non compare nell'argomento.
2. `RoseList.nil : RoseList` e `RoseList.cons : Rose → RoseList → RoseList`, i costruttori di `List` con il parametro uguale a `Rose` e `List Rose` sostituito da `RoseList`.
:::

::: answer chk:cic-kernel
1. `δ double, β, δ Nat.add, β, β, ι Nat.rec, β, β, ι Nat.rec, β, β, ι Nat.rec`. Un passo δ e un passo β danno `Nat.add 2 2`. Poiché `4` è un costruttore, il kernel sviluppa `Nat.add` e tre giri di β, β e ι portano il ricursore attraverso $2 = \mathrm{Nat.succ}\,(\mathrm{Nat.succ}\,0)$, con l'ultimo passo ι sul confronto interno degli argomenti.
2. Argomenti convertibili rendono i due lati convertibili senza nessuna espansione, e questo test è spesso molto più breve del calcolo. Se fallisce, il kernel espande comunque, quindi nessuna risposta va perduta.
:::

## Esercizi

::: solution exr:cic-which-rule
1. La regola const dà $\mathrm{Nat.succ} : \mathrm{Nat} \to \mathrm{Nat}$ e $\mathrm{Nat.zero} : \mathrm{Nat}$, e la regola app alla radice dà $\mathrm{Nat.succ}\,\mathrm{Nat.zero} : \mathrm{Nat}$.
2. La regola var dà $x : \mathrm{Nat}$ nel contesto $x : \mathrm{Nat}$. Per la seconda premessa di λ, la regola Π applicata a due usi di const per `Nat`, con il livello $\mathrm{imax}(1, 1) = 1$, dà $\mathrm{Nat} \to \mathrm{Nat} : \mathrm{Type}$. La regola λ alla radice dà $\lambda x{:}\mathrm{Nat}.\,x : \mathrm{Nat} \to \mathrm{Nat}$.
3. La regola sort dà $\mathrm{Prop} : \mathrm{Sort}\,1$, e la regola var dà $A : \mathrm{Prop}$ nel contesto $A : \mathrm{Prop}$. La regola Π alla radice dà il livello $\mathrm{imax}(1, 0) = 0$, quindi il tipo è $\mathrm{Prop}$.
:::

::: solution exr:cic-delta-step
Il passo δ è $\mathrm{double} \to_\delta \lambda (n : \mathrm{Nat}).\,\mathrm{Nat.add}\,n\,n$. Poi $\mathrm{double}\,1$ diventa per δ e β $\mathrm{Nat.add}\,1\,1$, per δ e due passi β diventa $\mathrm{Nat.rec}\,M\,1\,S\,1$ con $M = \lambda \_.\,\mathrm{Nat}$ e $S = \lambda (k\,\mathit{ih} : \mathrm{Nat}).\,\mathrm{Nat.succ}\,\mathit{ih}$, con un passo ι diventa $S\,0\,(\mathrm{Nat.rec}\,M\,1\,S\,0)$, e con due passi β diventa
$$ \mathrm{Nat.succ}\,(\mathrm{Nat.rec}\,M\,1\,S\,0), $$
una forma normale debole di testa, poiché la sua testa è un costruttore. Un altro passo ι all'interno dà $\mathrm{Nat.succ}\,1 = 2$. `cic -conv 'double 1' -with 2` stampa `true` e i passi `δ double, β, δ Nat.add, β, β, ι Nat.rec, β, β, ι Nat.rec`: il criterio confronta $\mathrm{Nat.succ}\,(\ldots)$ con $\mathrm{Nat.succ}\,1$ tramite i loro argomenti, e l'ultimo passo riduce l'argomento.
:::

::: solution exr:cic-is-nested
1. Nidificato, poiché `List Tm` ha `Tm` come parametro di `List`. È ammissibile: la traduzione sostituisce `List Tm` con un tipo che ha i costruttori `nil` e `cons : Tm → L → L`, e i due tipi sono strettamente positivi.
2. Non annidato. È una dichiarazione ordinaria, e `T` è strettamente positivo in `Nat → T`.
3. Non annidato, poiché `List Nat` non contiene `T`. È una dichiarazione ordinaria.
4. Nidificato, con `Option T`. È ammissibile, poiché `Option` usa il proprio parametro solo nell'argomento di `some`.
5. Nidificato secondo la @def:cic-nested, poiché il tipo dell'argomento contiene `List T`. Non è ammissibile: dopo la traduzione, `mk` ha argomento `L → Nat`, dove `L` compare a sinistra di una freccia, quindi la dichiarazione mutua non soddisfa la condizione 4.
:::

::: solution exr:cic-universe-check
1. Sì. $\mathrm{Box} : \mathrm{Type}\,1 = \mathrm{Sort}\,2$ e il tipo dell'argomento `Type` ha per sort $\mathrm{Sort}\,2$.
2. Sì. $P$ sta in `Prop`, dove la condizione 5 non si applica. Allora `P.rec` ha un motivo a valori in `Prop` soltanto.
3. No. $S : \mathrm{Type} = \mathrm{Sort}\,1$ e il tipo dell'argomento `Type` di $\alpha$ ha per sort $\mathrm{Sort}\,2$. Il secondo argomento, di tipo $\alpha$, ha per sort $\mathrm{Sort}\,1$ e non è il problema.
4. Sì. Il parametro non viene controllato e il tipo dell'argomento $\alpha$ ha per sort $\mathrm{Type}\,1 = \mathrm{Sort}\,2 \le 2$.
:::

::: solution exr:cic-even-odd
In Lean 4.36.0:

```lean
inductive EO : Bool → Nat → Prop
  | zero : EO true 0
  | esucc : (n : Nat) → EO false n → EO true (n + 1)
  | osucc : (n : Nat) → EO true n → EO false (n + 1)

def Ev (n : Nat) : Prop := EO true n
def Od (n : Nat) : Prop := EO false n
example : Ev 2 := EO.esucc 1 (EO.osucc 0 EO.zero)
```

`#check @EO.rec` stampa

```text
@EO.rec : ∀ {motive : (a : Bool) → (a_1 : Nat) → EO a a_1 → Prop},
  motive true 0 EO.zero →
    (∀ (n : Nat) (a : EO false n), motive false n a → motive true (n + 1) ⋯) →
      (∀ (n : Nat) (a : EO true n), motive true n a → motive false (n + 1) ⋯) →
        ∀ {a : Bool} {a_1 : Nat} (t : EO a a_1), motive a a_1 t
```

Il solo motivo prende prima l'indice booleano. Il suo valore per `true` è `motive_1` di `Even.rec`, e il suo valore per `false` è `motive_2`. Come nella dimostrazione della @prop:cic-mutual, il motivo del ricursore della famiglia `EO` è definito a partire dai due con `Bool.rec` sul primo indice.
:::

::: solution exr:cic-rose-rec
Con le premesse secondarie nell'ordine in cui Lean le stampa:

```lean
noncomputable def Rose.size : Rose → Nat :=
  @Rose.rec (fun _ => Nat) (fun _ => Nat) (fun _ s => s + 1) 0 (fun _ _ a b => a + b)

example : Rose.size (Rose.node [Rose.node [], Rose.node []]) = 3 := rfl
```

Scrivi $R_1$ per il ricursore su `Rose` e $R_2$ per il suo omologo su `List Rose`. Allora $R_1\,(\mathrm{node}\,l) \to_\iota R_2\,l + 1$, $R_2\,[\,] \to_\iota 0$ e $R_2\,(h :: t) \to_\iota R_1\,h + R_2\,t$. Quindi $R_1\,(\mathrm{node}\,[\,]) \to 0 + 1 = 1$, e
$$ R_1\,(\mathrm{node}\,[a, b]) \to R_2\,[a, b] + 1 \to R_1\,a + R_2\,[b] + 1 \to 1 + (1 + 0) + 1 = 3. $$
Lean 4.36.0 accetta la dimostrazione con `rfl`. La definizione è `noncomputable` poiché il compilatore di Lean non compila i ricursori.
:::

::: solution exr:cic-four-reductions
Le regole const e app danno $\mathrm{Eq.refl}\,(\mathrm{Nat} \to \mathrm{Nat})\,\mathrm{Nat.succ} : \mathrm{Eq}\,(\mathrm{Nat} \to \mathrm{Nat})\,\mathrm{Nat.succ}\,\mathrm{Nat.succ}$. La regola di conversione cambia l'ultimo argomento. Scrivi $M$ e $S$ come nell'@exr:cic-delta-step. Allora:

1. η: $\mathrm{Nat.succ} \equiv \lambda x{:}\mathrm{Nat}.\,\mathrm{Nat.succ}\,x$, quindi basta mostrare che $\mathrm{Nat.succ}\,x \equiv \mathrm{Nat.add}\,x\,1$ per una variabile $x$;
2. δ: $\mathrm{Nat.add}\,x\,1 \to_\delta (\lambda (n\,m : \mathrm{Nat}).\,\ldots)\,x\,1$;
3. β, β: il risultato è $\mathrm{Nat.rec}\,M\,x\,S\,1$;
4. ι: $\mathrm{Nat.rec}\,M\,x\,S\,(\mathrm{Nat.succ}\,0) \to_\iota S\,0\,(\mathrm{Nat.rec}\,M\,x\,S\,0)$;
5. β, β: il risultato è $\mathrm{Nat.succ}\,(\mathrm{Nat.rec}\,M\,x\,S\,0)$;
6. ι, sull'argomento: $\mathrm{Nat.rec}\,M\,x\,S\,0 \to_\iota x$.

Compaiono tutte e quattro le specie. L'@alg:cic-defeq usa η per prima, quando incontra una λ e `Nat.succ`, poi sviluppa `Nat.add` e calcola. Il kernel stampa `η, δ Nat.add, β, β, ι Nat.rec, β, β, ι Nat.rec`.
:::

::: solution exr:cic-guard-fail
1. È accettato. Il pattern `S (S k)` è un `match` su `n` e poi un `match` sulla sua parte, e `k` è legato all'argomento ricorsivo del secondo, quindi è strutturalmente più piccolo di `n`.
2. È rifiutato: l'argomento `pred (S k)` della chiamata è un'applicazione di `pred`, non una variabile legata in un ramo. Eppure $\mathrm{pred}\,(S\,k) \twoheadrightarrow k$, e `f n` termina per ogni ingresso, dopo $n$ chiamate, con il valore 0. La guardia della @def:cic-guard è un controllo sulla sintassi, quindi rifiuta questo punto fisso, e accetta la stessa funzione scritta con `f k`.
3. È accettato. L'argomento ricorsivo è il primo, per `{struct n}`, e nella chiamata `g k (S m)` si ha `k`, legato nel ramo `S k` del `match` su `n`. Il secondo argomento può crescere.
4. È rifiutato: l'argomento della chiamata è `n` stesso, non una sua parte. Il punto fisso non terminerebbe.
:::

::: solution exr:cic-imax
1. $\mathrm{Type} : \mathrm{Sort}\,2$, e $A \to A : \mathrm{Sort}\,(\mathrm{imax}(1, 1)) = \mathrm{Sort}\,1$, quindi il tipo è $\mathrm{Sort}\,(\mathrm{imax}(2, 1)) = \mathrm{Type}\,1$.
2. $\mathrm{Prop} : \mathrm{Sort}\,1$, e $P \to P : \mathrm{Sort}\,(\mathrm{imax}(0, 0)) = \mathrm{Prop}$, quindi il tipo è $\mathrm{Sort}\,(\mathrm{imax}(1, 0)) = \mathrm{Prop}$.
3. $\mathrm{Nat} : \mathrm{Sort}\,1$ e il corpo è una proposizione, quindi il tipo è $\mathrm{Sort}\,(\mathrm{imax}(1, 0)) = \mathrm{Prop}$.
4. $\mathrm{Nat} : \mathrm{Sort}\,1$ e $\mathrm{Prop} : \mathrm{Sort}\,1$, quindi il tipo è $\mathrm{Sort}\,1 = \mathrm{Type}$.
5. $\mathrm{Type}\,1 : \mathrm{Sort}\,3$, e $\alpha \to \mathrm{Prop} : \mathrm{Sort}\,(\mathrm{imax}(2, 1)) = \mathrm{Sort}\,2$, quindi il tipo è $\mathrm{Sort}\,3 = \mathrm{Type}\,2$.

Con $\max$ cambiano i punti 2 e 3: il sort diventa $\mathrm{Sort}\,1 = \mathrm{Type}$, e `Prop` non è più impredicativo. I punti 1, 4 e 5 hanno un corpo di livello superiore a 0, dove $\mathrm{imax}$ e $\max$ coincidono.
:::

::: solution exr:cic-lazy-delta
`Nat.add` ha altezza 1, `double` ha altezza 2, poiché il suo valore usa `Nat.add`, e `quad` ha altezza 3. Su $\mathrm{quad}\,1 \equiv \mathrm{double}\,(\mathrm{double}\,1)$ le teste sono definizioni diverse e `quad` è più alta. Il kernel la espande ed esegue un passo β, e i due membri diventano uguali. I passi sono `δ quad, β`. Su $\mathrm{double}\,(\mathrm{double}\,1) \equiv \mathrm{Nat.add}\,(\mathrm{double}\,1)\,(\mathrm{double}\,1)$, il kernel sviluppa `double` in testa al membro di sinistra, di altezza 2, ed esegue un passo β, che dà il membro di destra: `δ double, β`. Il kernel del capitolo, con `quad` aggiunta, stampa questi passi.

Su $\mathrm{quad}\,1 \equiv 4$ il lato destro è un costruttore, quindi il kernel deve calcolare il lato sinistro, e non ci sono due applicazioni di una stessa definizione da confrontare.
:::

::: solution exr:cic-compute
Dichiara `Vec` e `TF` in Lean con i costruttori del capitolo. Lean 4.36.0 stampa gli stessi ricursori di `cic -env`, tranne che in questi punti:

1. Lean ha una variabile di universo, `Nat.rec.{u}` con il motivo in `Sort u`, mentre il kernel del capitolo stampa un solo livello, `Nat.rec.{1}` con il motivo in `Type`. `List` prende `α : Type u` in Lean.
2. Lean rende impliciti i parametri, il motivo e gli indici, e dà a ciascuna premessa secondaria il nome del suo costruttore, come `(zero : motive Nat.zero)`.
3. Lean stampa `Nat.zero` e `n.succ` dove il kernel stampa `0` e `Nat.succ n`, e `[]` per `List.nil α`.
4. `Eq.rec.{u, u_1}` di Lean prende `α : Sort u_1` e il suo motivo ha valori in `Sort u`: `Eq` si elimina in ogni universo, e `#print` dice che ammette una riduzione di tipo K. Il kernel del capitolo dà a `Eq.rec` un motivo in `Prop` soltanto.

Delle dichiarazioni rifiutate, Lean rifiuta `D` con il messaggio che `D.lam` presenta un'occorrenza non positiva, `Big` con il messaggio sull'universo della @sec:cic-inductives, e `V` perché il parametro `α` non è fisso. Accetta `Rose`, grazie alla traduzione del @thm:cic-nested-reduction.
:::

::: solution exr:cic-lean
`#print Nat.rec` dà `recursor Nat.rec.{u} {motive : Nat → Sort u} (zero : motive Nat.zero) (succ : (n : Nat) → motive n → motive n.succ) (t : Nat) : motive t`, con le regole `Nat.rec zero succ Nat.zero ==> zero` e `Nat.rec zero succ n.succ ==> succ n (Nat.rec zero succ n)`. `#check @Nat.add` dà `Nat.add : Nat → Nat → Nat`.

```lean
example (n : Nat) : Nat.add n 0 = n := rfl

theorem zero_add2 (n : Nat) : Nat.add 0 n = n :=
  Nat.rec (motive := fun m => Nat.add 0 m = m) rfl (fun _ ih => congrArg Nat.succ ih) n
```

`Nat.add` è ricorsiva sul secondo argomento. Con `0` in quella posizione, il ricursore incontra un costruttore e calcola, quindi entrambi i lati si riducono a `n`. Con la variabile `n` in quella posizione, il ricursore resta bloccato, come nella @prop:cic-nat-add, e i due lati sono forme normali diverse. Il caso di `Nat.succ k` vale poiché `Nat.add 0 (Nat.succ k)` si riduce a `Nat.succ (Nat.add 0 k)`.
:::

::: solution exr:cic-vec-iota
Sia $M$ il motivo, di tipo $\Pi (a : \mathrm{Nat}).\,\mathrm{Vec}\,\alpha\,a \to \mathrm{Type}$, $z : M\,0\,(\mathrm{Vec.nil}\,\alpha)$ e
$$ s : \Pi (a : \alpha).\,\Pi (n : \mathrm{Nat}).\,\Pi (v : \mathrm{Vec}\,\alpha\,n).\,M\,n\,v \to M\,(\mathrm{Nat.succ}\,n)\,(\mathrm{Vec.cons}\,\alpha\,a\,n\,v). $$
Sia $i : \mathrm{Nat}$ l'argomento di indice, e sia $\mathrm{Vec.cons}\,\alpha\,a\,n\,v : \mathrm{Vec}\,\alpha\,i$. La generazione dà $\mathrm{Vec}\,\alpha\,(\mathrm{Nat.succ}\,n) \equiv \mathrm{Vec}\,\alpha\,i$, quindi $i \equiv \mathrm{Nat.succ}\,n$ per la parte 1 del @thm:cic-confluence. Il membro di sinistra $\mathrm{Vec.rec}\,\alpha\,M\,z\,s\,i\,(\mathrm{Vec.cons}\,\alpha\,a\,n\,v)$ ha tipo $M\,i\,(\mathrm{Vec.cons}\,\alpha\,a\,n\,v)$. Il passo ι dà
$$ s\,a\,n\,v\,(\mathrm{Vec.rec}\,\alpha\,M\,z\,s\,n\,v). $$
Qui $\mathrm{Vec.rec}\,\alpha\,M\,z\,s\,n\,v : M\,n\,v$, che è il tipo del quarto argomento di $s$, quindi il membro di destra ha tipo $M\,(\mathrm{Nat.succ}\,n)\,(\mathrm{Vec.cons}\,\alpha\,a\,n\,v)$. Poiché $i \equiv \mathrm{Nat.succ}\,n$, la congruenza lo rende convertibile con il tipo del membro di sinistra.
:::

::: solution exr:cic-defeq-ends
Sia $\succ^+$ la chiusura transitiva di $\succ$ e ordina le coppie con $(a, b) > (a', b')$ quando $a \succ^+ a'$ oppure $a = a'$, e $b \succ^+ b'$ oppure $b = b'$, e le coppie sono diverse. Poiché $a$ e $b$ sono fortemente normalizzanti, lo sono anche i loro ridotti e le loro parti, e una catena discendente da $(a, b)$ produce una catena discendente da $a$ oppure da $b$, quindi è finita. Mostriamo che ogni chiamata dell'@alg:cic-defeq su $(a, b)$ fa un numero finito di chiamate e di giri, ciascuno su una coppia più piccola: per induzione rispetto a questo ordine, la chiamata termina.

Il passo 2 termina, poiché compie passi di $\to$ a partire da un termine fortemente normalizzante. Ogni passo del passo 3 che espande sostituisce $a$, oppure $b$, oppure entrambi, con un termine raggiunto in uno o più passi di $\to$, che è più piccolo. Quando le teste sono la stessa definizione, il confronto degli argomenti chiama l'algoritmo su coppie di parti proprie di $a$ e $b$, che sono più piccole, e sono in numero finito. Il passo 4 confronta parti delle forme normali deboli di testa $a^*$ e $b^*$, con $a \twoheadrightarrow a^*$ e $b \twoheadrightarrow b^*$. Una parte di $a^*$ è più piccola di $a$, poiché $a \twoheadrightarrow a^*$ e poi si passa a una parte propria. I corpi delle λ e dei tipi Π si confrontano dopo aver rinominato le variabili legate, che conserva la normalizzazione forte e l'ordine. Senza η non ci sono altre chiamate.
:::

::: solution exr:cic-nested-twice
La dichiarazione mutua è
```text
T'  | node' : L2 → T'
L1  | nil1 : L1 | cons1 : T' → L1 → L1
L2  | nil2 : L2 | cons2 : L1 → L2 → L2
```
e i tre tipi compaiono l'uno nell'altro, quindi formano un unico blocco mutuo. Definisci $\varphi_1$ e $\varphi_2$ con il ricursore mutuo, e le inverse con `List.rec`:
$$ \varphi_1\,\mathrm{nil1} = [\,], \quad \varphi_1\,(\mathrm{cons1}\,t\,l) = t :: \varphi_1\,l, \qquad \varphi_2\,\mathrm{nil2} = [\,], \quad \varphi_2\,(\mathrm{cons2}\,l\,r) = \varphi_1\,l :: \varphi_2\,r, $$
$$ \psi_1\,[\,] = \mathrm{nil1}, \quad \psi_1\,(t :: l) = \mathrm{cons1}\,t\,(\psi_1\,l), \qquad \psi_2\,[\,] = \mathrm{nil2}, \quad \psi_2\,(l :: r) = \mathrm{cons2}\,(\psi_1\,l)\,(\psi_2\,r). $$
Per $\psi_2\,(\varphi_2\,x) = x$, usa il ricursore mutuo in `Prop` con i motivi $\lambda l.\,\psi_1\,(\varphi_1\,l) = l$ su `L1`, $\lambda r.\,\psi_2\,(\varphi_2\,r) = r$ su `L2`, e $\mathrm{True}$ su `T'`. I casi `nil1` e `nil2` valgono per conversione. Nel caso `cons1 t l`, i passi ι danno $\psi_1\,(\varphi_1\,(\mathrm{cons1}\,t\,l)) \equiv \mathrm{cons1}\,t\,(\psi_1\,(\varphi_1\,l))$, e l'ipotesi su $l$ dà $\mathrm{cons1}\,t\,l$. Nel caso `cons2 l r`, $\psi_2\,(\varphi_2\,(\mathrm{cons2}\,l\,r)) \equiv \mathrm{cons2}\,(\psi_1\,(\varphi_1\,l))\,(\psi_2\,(\varphi_2\,r))$, e le ipotesi su $l$ e su $r$ danno $\mathrm{cons2}\,l\,r$. L'equazione su `L2` richiede quella su `L1`, ed è per questo che i due livelli di annidamento si dimostrano insieme. Allora `node : List (List T') → T'` è `node'` composto con $\psi_2$.
:::

::: solution exr:cic-kernel-complete
Chiamiamo semplici i tipi costruiti da `Nat` e $\to$. Un tipo semplice non ha redex e nessuna costante diversa da `Nat`. Quindi per la parte 1 del @thm:cic-confluence due tipi semplici sono convertibili esattamente quando sono uguali, e il passo 1 dell'@alg:cic-defeq risponde sì. Supponiamo che $\Gamma$ dia alle sue variabili tipi semplici.

Ora mostriamo per induzione su $t$ che se $t$ ha un tipo in $\Gamma$, allora il kernel restituisce un tipo semplice $A'$ con $\mathcal{E}; \Gamma \vdash t : A'$. Una variabile ottiene il suo tipo in $\Gamma$, `Nat.zero` ottiene `Nat` e `Nat.succ` ottiene $\mathrm{Nat} \to \mathrm{Nat}$. Per $\lambda x{:}A_0.b$, il kernel trova il sort di $A_0$ tramite const e Π, e un tipo semplice $B$ di $b$ per ipotesi induttiva, e restituisce $\Pi x{:}A_0.B$, che è $A_0 \to B$ poiché $B$ non ha variabili. Per $f\,a$, l'ipotesi induttiva dà tipi semplici $T_f$ di $f$ e $A_2$ di $a$. La generazione dà un tipo $\Pi x{:}A_1.B_1$ di $f$ con $a : A_1$. Per la @prop:cic-unique-type, $T_f \equiv \Pi x{:}A_1.B_1$, quindi $T_f$ è una freccia $A_3 \to B_3$, con $A_3 \equiv A_1$ per l'iniettività di Π. Allora $A_2 \equiv A_1 \equiv A_3$, quindi $A_2 = A_3$, e il confronto al passo 5 risponde sì al passo 1 dell'@alg:cic-defeq. Il kernel restituisce $B_3$. Ogni chiamata è su una parte propria, quindi il kernel termina. Infine, se $\mathcal{E}; \Gamma \vdash t : A$ con $A$ semplice, allora $A \equiv A'$ per la @prop:cic-unique-type, quindi $A = A'$, e il confronto finale risponde sì al passo 1.

Con $\mathrm{Nat.rec}.\{1\}$, i tipi che si formano contengono il motivo applicato a termini, come $(\lambda \_.\,\mathrm{Nat})\,n$, quindi non sono più normali e il test di conversione deve calcolare. La dimostrazione richiede allora che l'@alg:cic-whnf e l'@alg:cic-defeq terminino su questi tipi, e questo segue dalla normalizzazione del sistema T (@thm:indt-system-t-sn) quando il motivo è costante.
:::

::: solution exr:cic-coquand1990
(1) Sia $0 = \lambda X\,z\,s.\,z$ e $S = \lambda n\,X\,z\,s.\,s\,(n\,X\,z\,s)$. Con le coppie $A \times A$ codificate in $*$, iteriamo $\lambda \langle x, y \rangle.\,\langle y, S\,y \rangle$ a partire da $\langle 0, 0 \rangle$ e prendiamo la prima componente: $\mathrm{pred}\,n = \pi_1\,(n\,(N \times N)\,\langle 0, 0 \rangle\,(\lambda p.\,\langle \pi_2\,p, S\,(\pi_2\,p) \rangle))$. Sul numerale $n$ la funzione passo si applica $n$ volte e la riduzione nell'ordine normale contrae ciascuno di questi $n$ redex, quindi servono almeno $n$ passi β. Con `Nat.rec`, $\mathrm{pred} = \mathrm{Nat.rec}\,(\lambda \_.\,\mathrm{Nat})\,0\,(\lambda k\,\_.\,k)$, e $\mathrm{pred}\,(\mathrm{Nat.succ}\,k)$ richiede un passo ι e due passi β, qualunque sia $k$.

(2) Sia $P = \mathrm{Nat.rec}.\{1\}\,(\lambda \_.\,\mathrm{Prop})\,\mathrm{True}\,(\lambda \_\,\_.\,\mathrm{False})$, così che $P\,0 \equiv \mathrm{True}$ e $P\,1 \equiv \mathrm{False}$ con passi ι. Da $h : \mathrm{Eq}\,\mathrm{Nat}\,0\,1$, `Eq.rec` con il motivo $\lambda m\,\_.\,P\,m$ trasforma la dimostrazione di `True` in una dimostrazione di $P\,1 \equiv \mathrm{False}$. In Lean 4.36.0:

```lean
theorem zero_ne_one2 : (0 : Nat) = 1 → False := fun h =>
  @Eq.rec Nat 0 (fun m _ => Nat.rec (motive := fun _ => Prop) True (fun _ _ => False) m) True.intro 1 h
```

Il motivo $\lambda \_.\,\mathrm{Prop}$ di $P$ sta in `Type`. Questa è l'eliminazione grande.

(3) Interpretiamo $*$ come l'insieme $\{\emptyset, \{\emptyset\}\}$ e un tipo $A : *$ come uno di questi due insiemi. Interpretiamo ogni termine il cui tipo $A$ è in $*$ come $\emptyset$, l'elemento di $\{\emptyset\}$, e $\square$ e i tipi in $\square$ come insiemi, nel modo usuale. Allora $\Pi x{:}A.B$ con $B : *$ è $\{\emptyset\}$ quando $B$ è $\{\emptyset\}$ per ogni $x$ e $\emptyset$ altrimenti. Le regole sono corrette per questo modello, e un modello di questo genere, in cui le dimostrazioni non portano informazioni, dimostra la coerenza del calcolo delle costruzioni. Qui $N : *$ è abitato, quindi sia $0$ sia $1$ sono $\emptyset$, e $\mathrm{Eq}\,N\,0\,1 = \Pi P{:}N \to *.\,P\,0 \to P\,1$ è $\{\emptyset\}$. Quindi $\neg(\mathrm{Eq}\,N\,0\,1)$ è l'insieme vuoto, e nessun termine chiuso ha questo tipo. L'induttivo `Nat` vive in `Type`, fuori da $*$, e la sua eliminazione grande rompe il modello.
:::

::: solution exr:cic-werner1994
(1) Sia $\mathrm{El} = \mathrm{U.rec}\,(\lambda \_.\,\mathrm{Prop})\,(\lambda A.\,A)$. Il motivo $\lambda \_.\,\mathrm{Prop}$ ha tipo $U \to \mathrm{Type}$, e la regola ι dà $\mathrm{El}\,(\mathrm{mk}\,A) \to_\iota (\lambda A.\,A)\,A \to_\beta A$.

(2) I termini $\mathrm{mk}\,\mathrm{True}$ e $\mathrm{mk}\,\mathrm{False}$ sono dimostrazioni della proposizione `U`, quindi sono uguali per definizione, e per congruenza
$$ \mathrm{True} \equiv \mathrm{El}\,(\mathrm{mk}\,\mathrm{True}) \equiv \mathrm{El}\,(\mathrm{mk}\,\mathrm{False}) \equiv \mathrm{False}. $$
La regola di conversione dà allora $\mathrm{True.intro} : \mathrm{False}$.

(3) Il costruttore `mk` prende un argomento di tipo `Prop`, il sort $*$ del calcolo delle costruzioni, che è un tipo in $\square$. Quindi `U` non è piccolo e il @thm:cic-sn non gli dà nessun ricursore in $\square$. Lean 4.36.0 dà a `U.rec` il motivo `U → Prop`. Una proposizione si elimina in ogni sort solo quando ha al massimo un costruttore, e ogni argomento di quel costruttore è una dimostrazione oppure compare negli indici del risultato. L'argomento `A : Prop` non è né l'una né l'altra cosa.
:::
