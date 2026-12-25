---
title: "Il tipo identità"
source: content/F7-type-theory/11-identity-types/02-idty-rules.md
source_hash: "be4faca2"
translator: agent
reviewed_by: ""
---

Martin-Löf diede al tipo identità quattro regole: formazione, introduzione, eliminazione e computazione [@martinlof1984]. Sono le regole di una famiglia induttiva con un costruttore, scritte a mano.

::: definition def:idty-identity (Tipo identità)
Sia $\Gamma \vdash A : \mathrm{Type}$. Il **tipo identità** $\mathrm{Id}_A(a, b)$ è il tipo con le regole
$$ \dfrac{\Gamma \vdash a : A \quad \Gamma \vdash b : A}{\Gamma \vdash \mathrm{Id}_A(a, b) : \mathrm{Type}}\ \mathrm{IdF} \qquad \dfrac{\Gamma \vdash a : A}{\Gamma \vdash \mathrm{refl}_a : \mathrm{Id}_A(a, a)}\ \mathrm{IdI} $$
Un termine $p : \mathrm{Id}_A(a, b)$ è una dimostrazione dell'equazione, oppure un cammino da $a$ a $b$, e $\mathrm{refl}_a$ è il cammino di riflessività.
:::

::: lean def:idty-identity
:::

La regola di eliminazione dice come usare un cammino. Il suo motivo è una famiglia $C$ che può dipendere da entrambi gli estremi e dal cammino.

::: definition def:idty-j (L'eliminatore J)
Sia $\Gamma, x : A, y : A, p : \mathrm{Id}_A(x, y) \vdash C : \mathrm{Type}$, e sia $\Gamma, x : A \vdash c : C[x, y, p := x, x, \mathrm{refl}_x]$. Allora
$$ \dfrac{\Gamma \vdash a : A \quad \Gamma \vdash b : A \quad \Gamma \vdash q : \mathrm{Id}_A(a, b)}{\Gamma \vdash \mathrm{J}_C(c, a, b, q) : C[x, y, p := a, b, q]}\ \mathrm{IdE} $$
con la regola di computazione $\mathrm{J}_C(c, a, a, \mathrm{refl}_a) \to c[x := a]$. Come costante unica,
$$ \begin{aligned} \mathrm{J} : {} & \Pi A{:}\mathrm{Type}.\,\Pi C{:}(\Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Type}). \\ &(\Pi x{:}A.\,C\,x\,x\,\mathrm{refl}_x) \to \Pi x\,y{:}A.\,\Pi p{:}\mathrm{Id}_A(x, y).\,C\,x\,y\,p. \end{aligned} $$
:::

::: lean def:idty-j
:::

Letto come regola di dimostrazione, J dice: per dimostrare $C\,x\,y\,p$ per tutti gli $x$, $y$ e tutti i cammini $p$ da $x$ a $y$, basta dimostrare $C\,x\,x\,\mathrm{refl}_x$ per ogni $x$. Questa regola è l'**induzione sui cammini**. Sembra il principio di induzione dei numeri naturali con un solo caso, e la regola di computazione è il suo passo ι. La @fig:idty-j disegna l'idea: un cammino con un estremo libero si può ritirare lungo sé stesso finché diventa il cammino costante, e la proprietà si muove con lui.

::: figure fig:idty-j {fig=f7-idty-j width=1.0}
Induzione sui cammini. A sinistra, un punto $x$ e un cammino $p$ verso un estremo libero $y$, con la proprietà $C\,x\,y\,p$ da dimostrare. Al centro, l'estremo scorre indietro lungo $p$, e il cammino si riduce con esso. A destra, $y$ ha raggiunto $x$ e $p$ è diventato $\mathrm{refl}_x$, dove la proprietà è il caso $c\,x$ che J richiede. Un cammino con tutti e due gli estremi fissi non si può ritirare in questo modo.
:::

La figura dice anche ciò che l'induzione sui cammini non dà. Entrambi gli estremi del cammino si muovono nel motivo $C\,x\,y\,p$, o almeno $y$ si muove. Un cappio $p : \mathrm{Id}_A(a, a)$ con entrambi gli estremi fissi in $a$ non si può ritirare, poiché il motivo dovrebbe fissare $y$ in $a$. Quindi J non dimostra che ogni cappio è uguale a $\mathrm{refl}_a$. La Sezione 11.4 lo dice in modo preciso.

Esiste una seconda forma della regola, con un estremo fisso. Fissa $a : A$, e sia il motivo $C : \Pi y{:}A.\,\mathrm{Id}_A(a, y) \to \mathrm{Type}$. L'induzione sui cammini con base dà, da $c : C\,a\,\mathrm{refl}_a$, un termine di $C\,y\,p$ per tutti gli $y$ e $p : \mathrm{Id}_A(a, y)$, con la stessa regola di computazione. È il ricursore della famiglia induttiva `inductive Id (α : Type) (x : α) : α → Type | refl : Id α x x`, nel senso della @def:indt-recursor, con $a$ come parametro e $y$ come indice. Il J senza base segue subito dalla forma con base: basta porre $C\,x$ come motivo nel punto $x$. Vale anche il viceversa, e l'@rem:idty-based dà una breve dimostrazione che usa un universo più grande.

::: remark rem:idty-based (La forma con base da J)
Sia $D\,x\,y\,p$ il tipo $\Pi C{:}(\Pi z{:}A.\,\mathrm{Id}_A(x, z) \to \mathrm{Type}).\,C\,x\,\mathrm{refl}_x \to C\,y\,p$, e $d\,x = \lambda C\,c.\,c$, un termine di $D\,x\,x\,\mathrm{refl}_x$. Allora $\mathrm{J}_D(d, a, b, q)$ applicato a $C$ e $c$ è il termine che chiede l'induzione sui cammini con base, e la regola di computazione di J dà la sua regola di computazione. La famiglia $D$ quantifica su tutte le famiglie $C$ in $\mathrm{Type}$, quindi $D$ vive in $\mathrm{Type}\,1$, e J deve eliminare in $\mathrm{Type}\,1$. Il libro HoTT dà questa dimostrazione nella sua Sezione 1.12 [@hottbook2013].
:::

In Lean `Eq.rec` è la forma con base, con il motivo in un sort qualsiasi $\mathrm{Sort}\,u$. Poiché `Eq` vive in `Prop`, un motivo in `Type` è un'eliminazione grande da `Prop`. Lean lo consente per `Eq`, poiché `Eq` ha un costruttore senza argomenti oltre ai suoi parametri, una regola che il Capitolo 10 studia. Quindi Lean ha J nella sua forma con base, con la regola di computazione `Eq.rec c (Eq.refl a) ≡ c` come passo ι.

## J nel kernel

Il kernel del Capitolo 9 accetta già la dichiarazione di `Id` appena vista. Il suo ricursore `Id.rec.{1}` è l'induzione sui cammini con base con motivo in `Type`, e tutte le operazioni sui cammini di questo capitolo sono definizioni costruite su questo ricursore.

::: algorithm alg:idty-j (Il tipo identità e J nel kernel) {lean="none: the kernel of Chapter 9 has no inductive declarations, so Id and its recursor cannot be checked by it"}
Ingressi: l'ambiente dell'@alg:cic-kernel con `Nat` e `Bool`. Uscita: l'ambiente con `Id`, il suo ricursore, e la definizione `J`, tutti verificati.

1. Aggiungi la dichiarazione di `Id`. Il kernel verifica le cinque condizioni della @def:cic-inductive e forma il costruttore di tipi, il costruttore `Id.refl` e il ricursore `Id.rec.{u}`.
2. Definisci $\mathrm{J}\,\alpha\,C\,c\,x\,y\,p$ come $\mathrm{Id.rec}.\{1\}\,\alpha\,x\,(\lambda z\,q.\,C\,x\,z\,q)\,(c\,x)\,y\,p$, e verifica questo corpo rispetto al tipo della @def:idty-j.
3. Per ogni definizione successiva per induzione sui cammini, verifica il suo corpo rispetto al suo tipo nello stesso modo.
:::

Il comando `idty -env` esegue l'algoritmo. Il suo risultato elenca `Nat` e `Bool`, poi queste righe nella notazione del kernel, poi le definizioni successive `sym`, `trans`, `ap` e `transport`:

```text
inductive Id : Π(α : Type). α → α → Type
  constructor Id.refl : Π(α : Type). Π(x : α). Id α x x
  recursor Id.rec.{1} : Π(α : Type). Π(x : α). Π(motive : Π(a : α). Id α x a → Type). motive x (Id.refl α x) → Π(a : α). Π(t : Id α x a). motive a t
def J : Π(α : Type). Π(C : Π(x : α). Π(y : α). Id α x y → Type). (Π(x : α). C x x (Id.refl α x)) → Π(x : α). Π(y : α). Π(p : Id α x y). C x y p
```

Il ricursore è la forma con base, con `x` come parametro e l'estremo `a` come indice del motivo. La verifica di `J` nel passo 2 richiede una conversione: il tipo di `c x` è `C x x (Id.refl α x)`, e la premessa secondaria deve avere tipo `(λz q. C x z q) x (Id.refl α x)`, che due passi β trasformano nello stesso termine. La regola di computazione è un passo ι del kernel. Il comando `idty -whnf` lo mostra sul termine chiuso `transport Nat (λ(_ : Nat). Bool) 2 2 (Id.refl Nat 2) Bool.true`, e stampa la sua forma normale debole e i passi:

```text
Bool.true
δ transport, β, β, β, β, β, β, ι Id.rec
```

Qui `transport` è la definizione della @def:idty-transport nella sezione successiva. Un passo δ la espande, sei passi β danno al corpo i suoi sei argomenti, e un passo ι di `Id.rec` incontra il costruttore `Id.refl`.

::: check chk:idty-rules
1. Scrivi il motivo $C$ di J che dimostra $\Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Id}_A(y, x)$.
2. Perché la dichiarazione di `Id` vive in `Type` nel kernel, e non in `Prop` come `Eq`?
:::
