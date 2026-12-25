---
title: "Dichiarazioni induttive"
source: content/F7-type-theory/09-inductive-constructions/03-cic-inductives.md
source_hash: "26c7be33"
translator: agent
reviewed_by: ""
---

Il Capitolo 8 leggeva una dichiarazione come regole. Prima che il kernel aggiunga quelle regole all'ambiente, controlla che esse rendano il calcolo coerente. Riduce poi le dichiarazioni mutue e annidate al tipo semplice.

::: definition def:cic-inductive (Condizioni su una dichiarazione)
Sia $\mathcal{E}$ un ambiente ben formato. Una dichiarazione di $T$ con i parametri $(\vec{p} : \vec{P})$ e il costruttore di tipi
$$ T : (\vec{p} : \vec{P}) \to (\vec{\imath} : \vec{I}) \to \mathrm{Sort}\,\ell, $$
con costruttori $c_j : (\vec{p} : \vec{P}) \to (a_1 : A_1) \to \cdots \to (a_m : A_m) \to T\,\vec{p}\,\vec{e}$, è *ammissibile* in $\mathcal{E}$ quando:

1. il tipo di $T$ è un tipo in $\mathcal{E}$;
2. il tipo di ogni $c_j$ è un tipo in $\mathcal{E}$ con $T$ aggiunta come assioma;
3. ogni costruttore e ogni occorrenza di $T$ in esso ha $\vec{p}$, in ordine, come primi argomenti, cioè i parametri sono uniformi;
4. $T$ è strettamente positivo in ogni $A_i$ (@def:indt-positive);
5. se $\ell > 0$, allora ogni $A_i$ ha un tipo $\mathrm{Sort}\,u_i$ con $u_i \le \ell$.

Il ricursore $T.\mathrm{rec}$ della @def:indt-recursor prende allora tutti gli argomenti in modo esplicito, nell'ordine: parametri, motivo, premesse secondarie, indici, premessa principale. Il suo motivo termina in $\mathrm{Sort}\,u$ per ogni livello $u$ se $\ell > 0$, e in `Prop` se $\ell = 0$.
:::

::: lean def:cic-inductive
:::

La condizione 5 è il vincolo sugli universi, e non si applica ai parametri: `List (α : Type) : Type` è ammissibile. Un costruttore `Big.mk : Type → Big` di `Big : Type` viola il vincolo, poiché `Type` ha come sort `Type 1`. Lean 4.36.0 rifiuta `Big`: il parametro di `Big.mk` ha tipo `Type` al livello di universo 2, che non è minore o uguale al livello 1, il livello di `Big`. Con `Big`, il tipo `Type` starebbe dentro `Type`, e seguirebbe il paradosso del Capitolo 10. In `Prop` il vincolo non è necessario, perché un sort impredicativo può contenere qualsiasi cosa. Al posto del vincolo si limita il motivo: nel kernel del capitolo un tipo in `Prop` si elimina solo in `Prop`. Lean lascia che alcune proposizioni, come `Eq` e `Acc`, si eliminino in ogni sort, e il Capitolo 10 dice quali.

Il kernel del capitolo controlla le cinque condizioni in questo ordine. Rifiuta le quattro dichiarazioni di `Rejected` in `chapter.go`:

```text
rejected: positivity: D.lam, argument 1 of type D → D: D occurs to the left of an arrow, in D
rejected: positivity: Rose.node, argument 1 of type List Rose: Rose occurs inside an argument of List, in List Rose
rejected: Big.mk: the argument A : Type lives in Type 1, above Type
rejected: positivity: V.mk returns V Nat: the parameter α is replaced by Nat
```

La seconda riga rifiuta una dichiarazione che Lean accetta. Il resto di questa sezione mostra come Lean la riduce a dichiarazioni che soddisfano la @def:cic-inductive.

I **tipi induttivi mutui** si dichiarano insieme, e ciascuno può comparire nei costruttori degli altri. Pari e dispari sono una coppia di questo genere:

```lean
mutual
  inductive Even : Nat → Prop
    | zero : Even 0
    | succ : (n : Nat) → Odd n → Even (n + 1)
  inductive Odd : Nat → Prop
    | succ : (n : Nat) → Even n → Odd (n + 1)
end
```

Lean 4.36.0 dà a `Even.rec` due motivi, `motive_1` per `Even` e `motive_2` per `Odd`, e una premessa secondaria per ciascuno dei tre costruttori. Il kernel di Lean controlla le dichiarazioni mutue così come sono. Per il risultato seguente, non aggiungono nulla di nuovo.

::: proposition prop:cic-mutual (Tipi mutui come un'unica famiglia)
Siano $T_1, \dots, T_n$ tipi induttivi mutui con i parametri $\vec{p} : \vec{P}$ e senza indici, ciascuno in $\mathrm{Sort}\,\ell$. Sia $K$ un tipo induttivo in `Type` con $n$ costruttori $k_1, \dots, k_n$ e senza argomenti. Sia $U : (\vec{p} : \vec{P}) \to K \to \mathrm{Sort}\,\ell$, con $\vec{p}$ esplicito a sinistra, la famiglia con un costruttore $c'$ per ogni costruttore $c$ di ogni $T_j$. Il costruttore $c'$ ha gli argomenti di $c$ con ogni $T_m$ sostituito da $U\,k_m$, e termina in $U\,k_j$. Allora $T_j := U\,k_j$ con i costruttori $c'$ soddisfa le regole della dichiarazione mutua. I costruttori hanno i tipi giusti, e il ricursore mutuo e le sue regole ι sono definibili da $U.\mathrm{rec}$, e ogni regola ι vale per conversione.
:::

::: proof
I tipi dei costruttori sono giusti per definizione di $U$. Prendiamo i motivi $M_j : T_j \to \mathrm{Sort}\,u$ per $j = 1, \dots, n$. Definiamo il motivo $M$ di $U$ per casi sull'indice con $K.\mathrm{rec}$, che si elimina in ogni sort, in modo che $M\,k_j\,t \to_\iota M_j\,t$ a meno di β. La premessa secondaria di $U.\mathrm{rec}$ per $c'$ con motivo $M$ è allora convertibile con la premessa secondaria del ricursore mutuo per $c$ con i motivi $M_1, \dots, M_n$. Sia $T_j.\mathrm{rec}$ uguale a $\lambda \vec{f}\,t.\,U.\mathrm{rec}\,M\,\vec{f}\,k_j\,t$. Un passo ι di $U.\mathrm{rec}$ su $c'\,\vec{a}$ dà il caso per $c$ applicato ad $\vec{a}$ e alle ipotesi $U.\mathrm{rec}\,M\,\vec{f}\,k_m\,a_l$ per gli argomenti ricorsivi $a_l : U\,k_m$. A meno di β queste sono $T_m.\mathrm{rec}\,\vec{f}\,a_l$, e questa è la regola ι del ricursore mutuo.
:::

::: lean prop:cic-mutual
:::

Per due tipi l'indice può essere `Bool`. Il kernel del capitolo dichiara alberi e foreste così, con `TF Bool.true` per gli alberi e `TF Bool.false` per le foreste, le liste di alberi:

```text
inductive TF : Bool → Type | node : (cs : TF Bool.false) → TF Bool.true | nil : TF Bool.false | cons : (t : TF Bool.true) → (f : TF Bool.false) → TF Bool.false
```

e stampa il ricursore con un solo motivo $\Pi(a : \mathrm{Bool}).\,\mathrm{TF}\,a \to \mathrm{Type}$ al posto dei due motivi di Lean.

::: definition def:cic-nested (Tipo induttivo annidato)
Sia $F$ un tipo induttivo dichiarato prima di $T$. Una dichiarazione di $T$ è un **tipo induttivo annidato** quando un argomento di un costruttore di $T$ ha un tipo che contiene $F\,\vec{q}$, e $T$ compare come parametro tra $\vec{q}$. La dichiarazione è ammissibile quando, sostituendo $F\,\vec{q}$ con un nuovo tipo nel modo seguente, si ottengono dichiarazioni mutue ammissibili.
:::

::: lean def:cic-nested
:::

Gli alberi con un numero qualsiasi di rami (*rose trees*) sono il primo esempio: `inductive Rose | node : List Rose → Rose`, dove un albero ha una lista di sottoalberi. L'occorrenza di `Rose` dentro `List Rose` non è strettamente positiva nel senso della @def:indt-positive, che ammette $T$ solo in testa. È innocua, perché `List` usa il suo parametro solo in posizioni strettamente positive. Lean sostituisce `List Rose` con un nuovo tipo `RoseList` con i costruttori di `List`, e controlla la coppia mutua. Per `#check @Rose.rec`, Lean 4.36.0 stampa

```text
@Rose.rec : {motive_1 : Rose → Sort u_1} → {motive_2 : List Rose → Sort u_1} →
  ((a : List Rose) → motive_2 a → motive_1 (Rose.node a)) → motive_2 [] →
  ((head : Rose) → (tail : List Rose) → motive_1 head → motive_2 tail → motive_2 (head :: tail)) →
  (t : Rose) → motive_1 t
```

Il secondo motivo e le ultime due premesse secondarie provengono dalla coppia mutua, con `RoseList` tradotto di nuovo in `List Rose`. La @fig:cic-nested disegna la traduzione.

::: figure fig:cic-nested {fig=f7-cic-nested width=1.0}
Un tipo annidato e la sua traduzione mutua. A sinistra, `Rose` con un costruttore il cui argomento è `List Rose`. A destra, la coppia mutua `Rose` e `RoseList`, dove `RoseList` ha una copia di ogni costruttore di `List` con il parametro uguale a `Rose`. Le applicazioni tra `RoseList` e `List Rose` mandano ogni costruttore in quello con lo stesso nome.
:::

::: theorem thm:cic-nested-reduction (I tipi annidati sono tipi mutui)
Sia $F$ un tipo induttivo con un parametro $\alpha$ e senza indici, in cui $\alpha$ compare solo in modo strettamente positivo e i cui argomenti ricorsivi hanno tipo $F\,\alpha$. Sia $T$ annidato, con $F\,T$ negli argomenti dei suoi costruttori. Siano $T'$ e $F'$ la coppia mutua in cui ogni $F\,T$ nei costruttori di $T$ diventa $F'$. Per ogni costruttore di $F$, il tipo $F'$ ha un costruttore con $\alpha$ sostituito da $T'$ e $F\,\alpha$ sostituito da $F'$. Allora esistono applicazioni $\varphi : F' \to F\,T'$ e $\psi : F\,T' \to F'$ con $\psi\,(\varphi\,x) = x$ e $\varphi\,(\psi\,y) = y$ in `Eq` per ogni $x$ e $y$.
:::

::: proof
Definiamo $\varphi$ con il ricursore della coppia mutua, con motivo $T'$ su $T'$ e $F\,T'$ su $F'$. Ogni caso manda un elemento di $T'$ in sé stesso, e un costruttore $d'$ di $F'$ nel costruttore $d$ di $F$, con gli argomenti ricorsivi di tipo $F'$ sostituiti dalle loro immagini. Definiamo $\psi$ con il ricursore di $F$ al parametro $T'$, nella direzione opposta: $d$ va in $d'$, e ogni argomento ricorsivo nella sua immagine. Entrambe sono ben tipate, poiché ogni argomento di un costruttore di $F'$ ha il tipo dell'argomento corrispondente di $F$, con $T'$ al posto di $\alpha$ e $F'$ al posto di $F\,\alpha$.

Per $\psi\,(\varphi\,x) = x$, usiamo il ricursore della coppia mutua in `Prop`, con motivo $\lambda x.\,\psi\,(\varphi\,x) = x$ su $F'$ e motivo $\mathrm{True}$ su $T'$. Nel caso di $d'\,\vec{a}$, due passi ι danno $\psi\,(\varphi\,(d'\,\vec{a})) \equiv d'\,\vec{b}$, dove $b_i = \psi\,(\varphi\,a_i)$ quando $a_i$ è un argomento ricorsivo e $b_i = a_i$ altrimenti. Le ipotesi induttive danno $b_i = a_i$, e la congruenza dà l'equazione. La dimostrazione di $\varphi\,(\psi\,y) = y$ è la stessa, per induzione su $y$ con il ricursore di $F$ in `Prop`.
:::

::: lean thm:cic-nested-reduction
:::

Il kernel di Lean controlla `Rose` come la coppia mutua, con `List Rose` al posto di $F'$, e traduce indietro i tipi del ricursore e delle sue regole ι. Le applicazioni $\varphi$ e $\psi$ mostrano che la traduzione non perde nulla.

::: check chk:cic-inductives
1. `inductive W (α : Type) : Type 1 | mk : (α → Type) → W α` è ammissibile? Quale condizione lo decide?
2. Quali costruttori ha `RoseList`, e quali sono i loro tipi?
:::
