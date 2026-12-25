---
title: Soluzioni
source: content/F7-type-theory/13-strength/solutions.md
source_hash: "5dc2667c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tstr-ways
1. La condizione 1 dice che tutti i termini chiusi si normalizzano, e con le condizioni 2 e 3 dà $\mathrm{Con}_T$ con una dimostrazione che l'aritmetica di Peano può verificare. Se $T$ dimostrasse la condizione 1, dimostrerebbe $\mathrm{Con}_T$, contro la @prop:tstr-second-incompleteness. Quindi $S$ deve dimostrare più di $T$.
2. Sì, se $S$ interpreta l'aritmetica di Peano. L'enunciato $\neg\mathrm{Con}_T$ dice che esiste una derivazione. L'aritmetica di Peano dimostra che se questo enunciato è vero, allora $S$ lo dimostra, e dimostra che $S$ dimostra $\mathrm{Con}_T$. Quindi dimostra che $\neg\mathrm{Con}_T$ rende incoerente $S$, cioè dimostra $\mathrm{Con}_S \to \mathrm{Con}_T$.
:::

::: answer chk:tstr-canonicity
1. Nel caso della testa $h$: non è un assioma, poiché non ce ne sono. Con un assioma, $h$ può essere una costante senza nessuna regola, e il termine è normale.
2. Sì. Un passo β dà il numerale $\underline{3}$, e `tstr -canon` stampa `numeral 3`. Un assioma blocca un calcolo solo quando una regola ne richiede il valore, come avviene per la premessa principale di un ricursore.
:::

::: answer chk:tstr-set-model
1. Ogni proposizione ha valore $\emptyset$ oppure $\{\emptyset\}$, un insieme con al massimo un elemento. Due sue dimostrazioni sono elementi di questo insieme, quindi sono lo stesso elemento $\emptyset$.
2. $n = 1$. Con $k = 1$ le condizioni sono $0 \ge 0$ e $1$ divide $n$, quindi ogni $n$ funziona. Su un elemento c'è una sola funzione, l'identità, e $f^0 = f^1$.
:::

::: answer chk:tstr-strength
1. Il costruttore `PSet.mk` prende un tipo `α : Type 0` come argomento. Un tipo `α : Type 0` è un termine di `Type 1`, e un tipo induttivo deve vivere in un universo che contiene i tipi dei suoi argomenti. Quindi `PSet.{0}` e il suo quoziente `ZFSet.{0}` vivono in `Type 1`.
2. La parte 1 con $n = 3$ costruisce il modello di $\mathrm{CIC}_3$ in $\mathsf{ZFC}_2$, quindi usa due inaccessibili $\kappa_0 < \kappa_1$.
:::

::: answer chk:tstr-weak
1. L'indice di $\mathrm{sup}$ deve percorrere un tipo. La collezione di tutti i tipi non è un tipo, poiché $\mathrm{Type} : \mathrm{Type}$ è incoerente, quindi $A$ percorre i tipi piccoli in $U$. Allora $V$ è un tipo, ma non in $U$.
2. La condizione di uguaglianza ha due parti: ogni $f\,a$ è uguale a qualche $g\,b$, e ogni $g\,b$ a qualche $f\,a$. Non esiste $a : \bot$ e non esiste $b : \bot$, quindi entrambe le parti valgono senza nessun caso da verificare.
:::

::: answer chk:tstr-link-f3
1. In F3, $V_\alpha \subseteq V_\beta$ per $\alpha < \beta$, quindi un insieme di uno stadio basso è un elemento di ogni stadio superiore. In Lean ogni termine ha un solo tipo, quindi un tipo `A : Type 0` non è un termine di `Type 1`. `ULift` ne fa una copia in `Type 1`.
2. Sì. Per la @prop:tstr-lean-zfc, che qui è solo enunciata, Lean con tre universi dimostra $\mathrm{Con}_{\mathsf{ZFC}_1}$ mediante una codifica di $\mathsf{ZFC}_1$, e la codifica non richiede nessun assioma oltre ai tre di Lean. Gli universi di Lean prendono il posto degli inaccessibili.
:::

## Soluzioni

::: solution exr:tstr-two-sets
Scriviamo una funzione $f$ su $X$ come la lista $f(0)\,f(1)$. Allora $[\![o \to o]\!]$ ha i quattro elementi $00$, $10$, $01$ e $11$: la costante $0$, lo scambio, l'identità e la costante $1$. L'insieme $[\![o \times o]\!]$ ha le quattro coppie $(0, 0)$, $(0, 1)$, $(1, 0)$ e $(1, 1)$. Quindi $|[\![(o \to o) \times o]\!]| = 4 \cdot 2 = 8$. L'insieme $[\![o + o]\!]$ ha i quattro elementi $\mathrm{inl}\,0$, $\mathrm{inl}\,1$, $\mathrm{inr}\,0$ e $\mathrm{inr}\,1$, quindi $|[\![o \to o + o]\!]| = 4^2 = 16$.
:::

::: solution exr:tstr-stuck-double
Il comando `tstr -canon 'double (choice Nat (Nonempty.intro Nat 1))'` stampa

```text
1  δ double, β, δ Nat.add, β, β  ⇒  Nat.rec.{1} (λ(_ : Nat). Nat) (choice Nat (Nonempty.intro Nat 1)) (λ(k : Nat). λ(ih : Nat). Nat.succ ih) (choice Nat (Nonempty.intro Nat 1))
stuck after 0 succ: choice blocks the reduction
```

Il giro 1 si ferma e non conta nessun `Nat.succ`. Il termine `double n` si espande in `Nat.add n n`, e `Nat.add` fa ricorsione sul secondo argomento. Qui il secondo argomento è `choice Nat (Nonempty.intro Nat 1)`, la premessa principale di `Nat.rec`, e ha in testa l'assioma `choice`. In `Nat.add (choice Nat p) 1` della @sec:tstr-canonicity la premessa principale era il numerale $1$, che dava un `Nat.succ` prima della fermata.
:::

::: solution exr:tstr-stronger
$\mathsf{PA}_2$ è più forte dell'aritmetica di Peano. Come mostra la @fig:girsn-strength del Capitolo 6, l'aritmetica di Peano dimostra che la normalizzazione di tutti i termini del sistema T implica $\mathrm{Con}_{\mathsf{PA}}$. La dimostrazione di Tait di questa normalizzazione (@exr:stlc-tait1967) usa gli insiemi $\mathrm{Red}_A$ per tutti i tipi $A$ insieme, che la comprensione dà in $\mathsf{PA}_2$ come un unico insieme di coppie. Quindi $\mathsf{PA}_2$ dimostra $\mathrm{Con}_{\mathsf{PA}}$.

$\mathsf{ZFC}_1$ è più forte di ZFC. Per il @thm:cum-inaccessible-model, $V_\kappa$ è un modello di ZFC per un inaccessibile $\kappa$, quindi $\mathsf{ZFC}_1$ dimostra $\mathrm{Con}_{\mathsf{ZFC}}$.

Lean è più forte di ZFC, per la @prop:tstr-lean-zfc, che qui è solo enunciata.

$\mathrm{CIC}_3$, con il terzo escluso e TTDA, codifica $\mathsf{ZFC}_1$ per il Teorema 20 di Werner con $n = 1$, che Werner annuncia, quindi sarebbe forte almeno quanto $\mathsf{ZFC}_1$. Carneiro legge la codifica come una dimostrazione di $\mathrm{Con}_{\mathsf{ZFC}_1}$ in $\mathrm{CIC}_3$, e questa affermazione rende $\mathrm{CIC}_3$ più forte [@carneiro2019]. La parte 1 con $n = 3$ la limita dall'alto: è coerente se lo è $\mathsf{ZFC}_2$.
:::

::: solution exr:tstr-count-functionals
$|[\![(o \to o) \to o]\!]| = 2^4 = 16$ e $|[\![(o \to o) \to o \to o]\!]| = 4^4 = 256$, che `tstr -card '(o->o)->o'` e `tstr -card '(o->o)->o->o'` stampano. Un termine chiuso di tipo $N$ ha lo stesso valore della sua forma normale per il @thm:tstr-set-model. Per il @lem:stlc-closed-normal la sua forma normale è un numerale $\overline{n}$ oppure $\lambda f{:}o \to o.f$, e quest'ultimo ha valore $f \mapsto f$ come $\overline{1}$. Il valore di $\overline{n}$ è $f \mapsto f^n$, che è la riga $n$ della tabella della @sec:tstr-set-model. La tabella ha tre righe diverse: la riga di $0$, le righe dei numeri dispari e le righe dei numeri pari da $2$. Quindi tre dei 256 elementi sono valori di termini chiusi.
:::

::: solution exr:tstr-canonicity-bool
Sia $t : \mathrm{Bool}$ chiuso. Per il @thm:cic-sn e il @thm:cic-subject-reduction, $t$ si riduce a un termine chiuso in forma normale $t' : \mathrm{Bool}$. Per il lemma sulla forma nella dimostrazione del @thm:tstr-canonicity, $t'$ è un costruttore di `Bool` applicato ad argomenti. I costruttori $\mathrm{Bool.true}$ e $\mathrm{Bool.false}$ non prendono argomenti, quindi $t'$ è uno di essi, e $t \equiv t'$. I due costruttori sono forme normali diverse, quindi per il @thm:cic-confluence non sono uguali per definizione, e $t$ è uguale esattamente a uno di essi.
:::

::: solution exr:tstr-propext-model
Il tipo è un tipo Π in una proposizione, quindi per la lettura della @sec:tstr-set-model il suo valore è $\{\emptyset\}$ esattamente quando $[\![(a \leftrightarrow b) \to a = b]\!]$ non è vuoto per tutti $a, b \in \{\emptyset, \{\emptyset\}\}$. Questo tipo interno è a sua volta un tipo Π in una proposizione, con valore $\{\emptyset\}$ se $[\![a \leftrightarrow b]\!]$ è vuoto oppure $[\![a = b]\!]$ non è vuoto. Se $[\![a \leftrightarrow b]\!]$ non è vuoto, allora $a$ e $b$ sono entrambi vuoti o entrambi non vuoti, quindi $a = b$ e $[\![a = b]\!] = \{\emptyset\}$. Quindi ogni tipo interno ha valore $\{\emptyset\}$, e così anche il tipo di `propext`.

Per il secondo tipo, prendiamo $a \in \{\emptyset, \{\emptyset\}\}$. Qui $[\![\mathrm{True}]\!] = \{\emptyset\}$ e $[\![\mathrm{False}]\!] = \emptyset$. Se $a = \{\emptyset\}$, allora $[\![a = \mathrm{True}]\!] = \{\emptyset\}$, e la parte sinistra della disgiunzione ha un elemento. Se $a = \emptyset$, ce l'ha la parte destra. Quindi la disgiunzione non è vuota per ogni $a$, e il tipo Π ha valore $\{\emptyset\}$. La dimostrazione nel modello fa una distinzione per casi, che la logica classica di ZFC consente.
:::

::: solution exr:tstr-uip-model
UIP dice che per ogni $A$, ogni $a, b : A$ e ogni $p, q : \mathrm{Id}_A(a, b)$, il tipo $\mathrm{Id}(p, q)$ ha un elemento. Nel modello, $p$ e $q$ sono elementi di $[\![\mathrm{Id}_A(a, b)]\!] \subseteq \{\emptyset\}$, quindi $p = q = \emptyset$, e $[\![\mathrm{Id}(p, q)]\!] = \{\emptyset\}$. Ogni fattore del prodotto ha un elemento, quindi il prodotto ne ha uno. Le regole dei tipi identità valgono: $\mathrm{refl}_a$ ha valore $\emptyset$, e J richiede un valore solo per un elemento di $\mathrm{Id}_A(a, b)$, dove $a = b$ e la dimostrazione è $\emptyset$, il valore di $\mathrm{refl}_a$. Quindi J prende il valore del suo argomento in $\mathrm{refl}$.

La negazione di UIP è il tipo Π da UIP a $\bot$. Il valore di UIP non è vuoto e $[\![\bot]\!] = \emptyset$, quindi la negazione ha valore $\emptyset$, e nessun termine chiuso ha questo tipo. Per il @thm:idty-hofmann-streicher, UIP non ha nemmeno una dimostrazione. Quindi UIP è indipendente dalle regole: né UIP né la sua negazione sono dimostrabili. Una teoria può aggiungere UIP, come fa Lean, oppure un principio che la contraddice, come l'univalenza del Capitolo 11.
:::

::: solution exr:tstr-separate-k3
Con $k = 3$, le condizioni sono $m \ge 2$ e che $1$, $2$ e $3$ dividano $n - m$, cioè che $6$ divida $n - m$. Con $m < n \le 10$ le coppie sono $(2, 8)$, $(3, 9)$ e $(4, 10)$. Per il ciclo $f : 0 \mapsto 1 \mapsto 2 \mapsto 0$, $f^3$ è l'identità, quindi $f^8 = f^2$. Per $g(x) = \min(x + 1, 2)$, $g^2$ manda ogni punto a $2$, e lo fa anche $g^8$. In entrambi i casi $f^2 = f^8$, come dice la proposizione.
:::

::: solution exr:tstr-existence
Per il @thm:cic-sn, $p$ si riduce a un termine chiuso in forma normale dello stesso tipo. Per il lemma sulla forma nella dimostrazione del @thm:tstr-canonicity, è $\mathrm{Exists.intro}\,m\,q$ con $m : \mathrm{Nat}$ e $q : \mathrm{Nat.add}\,m\,m = \underline{6}$. Il termine $m$ è chiuso e normale, quindi è un numerale $\underline{j}$. La dimostrazione $q$ è un termine chiuso in forma normale di tipo `Eq`, quindi è $\mathrm{Eq.refl}$, e il suo tipo impone $\mathrm{Nat.add}\,\underline{j}\,\underline{j} \equiv \underline{6}$. Per la canonicità questo vale solo per $j = 3$. Quindi il programma normalizza $p$ e legge il primo argomento di `Exists.intro`, che è $\underline{3}$.

Il programma gira fuori dal calcolo: il ricursore di `Exists` si elimina solo in `Prop`, quindi nessun termine del calcolo ricava $m$. Con `Classical.choice`, la forma normale di $p$ può bloccarsi su un assioma, come nella @prop:tstr-choice-breaks-canonicity: un ricursore la cui premessa principale ha l'assioma in testa. Allora non è $\mathrm{Exists.intro}\,m\,q$, e il programma non ha un testimone da leggere.
:::

::: solution exr:tstr-sound-compute
Il test `TestSound` esegue `Sound` su ogni termine di `tstr.Terms` con $k = 1, 2, 3$, e verifica che ogni termine e la sua forma normale abbiano valori uguali in ogni ambiente. Il comando `tstr -k 2 -sound` stampa la tabella della @sec:tstr-set-model, e `go test ./F7/tstr/` passa.

Con $k = 2$, i termini `2` e `mult 2 2` hanno forme normali $\overline{2}$ e $\overline{4}$, che sono diverse, ma ottengono lo stesso valore. La proposizione lo prevede: $m = 2 \ge k - 1 = 1$, e $1$ e $2$ dividono $n - m = 2$. La funzione `Predicted(2, 2, 4)` restituisce vero, e le righe di $2$ e $4$ nella tabella di `tstr -k 2 -table 5` sono uguali. Le coppie $(2, 16)$ e $(4, 16)$, dal termine `2 2 2`, ottengono anch'esse valori uguali, come prevede la regola. Il test `TestPredicted` verifica la regola rispetto ai valori calcolati per $k \le 3$, $m \le 14$ e $n \le 16$.
:::

::: solution exr:tstr-lean-zfset
I due comandi stampano

```text
ZFSet.{u} : Type (u + 1)
Cardinal.IsInaccessible.univ : Cardinal.univ.{u_1, u_2}.IsInaccessible
```

Quindi `ZFSet.{u}` vive in `Type (u + 1)`, un universo sopra i tipi `α : Type u` che `PSet.mk` prende come rami. Il teorema dice che `Cardinal.univ.{u_1, u_2}` è inaccessibile. È il cardinale di `Cardinal.{u_1}`, sollevato a un universo superiore. La dimostrazione usa il teorema ai livelli 0 e 1, e `Cardinal.mk_cardinal`:

```lean
import Mathlib

example : Type 1 := ZFSet.{0}

example : Cardinal.IsInaccessible Cardinal.univ.{0, 1} :=
  Cardinal.IsInaccessible.univ

example : Cardinal.mk Cardinal.{0} = Cardinal.univ.{0, 1} :=
  Cardinal.mk_cardinal
```

Lean 4.36.0 con Mathlib accetta i tre esempi. Nel modello insiemistico, `Type 0` è $V_{\kappa_0}$, e i cardinali di `Type 0` sono i cardinali minori di $\kappa_0$. Quindi `Cardinal.univ.{0, 1}` si legge come $\kappa_0$ della @fig:tstr-universes, un elemento di `Type 1`, e Lean dimostra che è inaccessibile.
:::

::: solution exr:tstr-system-t
Sia $u$ un termine chiuso in forma normale di tipo $\mathbb{N}$, e scriviamo $u = h\,a_1 \cdots a_k$ con $h$ non un'applicazione. La testa $h$ non è una variabile, poiché $u$ è chiuso. Se $h$ è una λ, allora $k = 0$ darebbe un tipo freccia, e $k > 0$ darebbe un redex β. Se $h = R_A$, allora tutti i suoi argomenti sono presenti, e l'ultimo, $a_3$, è un termine chiuso in forma normale di tipo $\mathbb{N}$, più piccolo di $u$. Per induzione sulla dimensione è $0$ o $S\,n$, quindi un passo di $R_A$ si applica a $u$, contro la normalità. Quindi $h$ è $0$, con $k = 0$, oppure $S$, con $k = 1$ e $a_1$ termine chiuso in forma normale di tipo $\mathbb{N}$. Per induzione, $u$ è un numerale.

Ogni termine tipato del sistema T è fortemente normalizzante per l'@exr:stlc-tait1967, e la riduzione conserva tipi e chiusura. Quindi ogni termine chiuso di tipo $\mathbb{N}$ si riduce a un numerale. La confluenza del sistema T rende il numerale unico.

Per un termine chiuso $t$, l'aritmetica di Peano dimostra la riducibilità di ogni sottotermine di $t$, poiché $t$ ha un numero finito di tipi e gli insiemi $\mathrm{Red}_A$ per questi tipi sono dati da formule fisse. Quindi dimostra che $t$ si riduce a un numerale. Supponiamo che lo dimostri per tutti i termini chiusi insieme. Allora la funzione $d$ che manda $i$ nel numerale di $t_i\,\underline{i}$ aumentato di uno, dove $t_i$ è il termine chiuso di tipo $\mathbb{N} \to \mathbb{N}$ con codice $i$, sarebbe dimostrabilmente totale. Per il @thm:indt-system-t-pa, qualche $t_j$ definisce $d$, e allora $d(j)$ è sia il numerale di $t_j\,\underline{j}$ sia quel numerale più uno.
:::

::: solution exr:tstr-set-model-sums
Leggiamo $[\![A \times B]\!] = [\![A]\!] \times [\![B]\!]$ e $[\![A + B]\!] = (\{0\} \times [\![A]\!]) \cup (\{1\} \times [\![B]\!])$. I valori sono $[\![\langle M, N \rangle]\!]\rho = ([\![M]\!]\rho, [\![N]\!]\rho)$, con $[\![\mathrm{fst}\,M]\!]\rho$ e $[\![\mathrm{snd}\,M]\!]\rho$ la prima e la seconda componente di $[\![M]\!]\rho$, $[\![\mathrm{inl}\,M]\!]\rho = (0, [\![M]\!]\rho)$ e $[\![\mathrm{inr}\,M]\!]\rho = (1, [\![M]\!]\rho)$. Per $\mathrm{case}\,M\,\mathrm{of}\,\mathrm{inl}\,x \Rightarrow N_1 \mid \mathrm{inr}\,y \Rightarrow N_2$, il valore è $[\![N_1]\!]\rho[x \mapsto a]$ se $[\![M]\!]\rho = (0, a)$, e $[\![N_2]\!]\rho[y \mapsto b]$ se $[\![M]\!]\rho = (1, b)$.

La parte 1 si estende con la stessa induzione: ogni nuovo termine ha il suo valore nell'insieme del suo tipo. Anche il lemma di sostituzione si estende per induzione. Per le nuove forme, entrambi i lati applicano la stessa operazione ai valori delle parti, e in un $\mathrm{case}$ le variabili legate $x$ e $y$ si trattano come per λ. Le regole β valgono allora: $[\![\mathrm{fst}\,\langle M, N \rangle]\!]\rho$ è la prima componente di $([\![M]\!]\rho, [\![N]\!]\rho)$, che è $[\![M]\!]\rho$, e analogamente per $\mathrm{snd}$. Per un $\mathrm{case}$ su $\mathrm{inl}\,M$, il valore è $[\![N_1]\!]\rho[x \mapsto [\![M]\!]\rho]$, che per il lemma di sostituzione è $[\![N_1[x := M]]\!]\rho$. Quello su $\mathrm{inr}\,M$ è analogo. Un passo dentro un termine conserva il valore, come nella dimostrazione del teorema.
:::

::: solution exr:tstr-em-model
Prendiamo $p \in \{\emptyset, \{\emptyset\}\}$. Se $p = \{\emptyset\}$, la parte sinistra di $p \vee \neg p$ ha l'elemento $\emptyset$. Se $p = \emptyset$, allora $\neg p$ è il tipo Π $p \to \bot$ in una proposizione sull'insieme vuoto $[\![p]\!]$, quindi il suo valore è $\{\emptyset\}$, e ha un elemento la parte destra. Quindi $p \vee \neg p$ non è vuoto per ogni $p$, e il tipo Π ha valore $\{\emptyset\}$.

Questo va d'accordo con il teorema di Diaconescu. Per il @thm:lkern-diaconescu, `propext`, `Classical.choice` e l'estensionalità funzionale dimostrano il terzo escluso. I primi due valgono nel modello per la @prop:tstr-axioms-sound, e l'estensionalità funzionale vale poiché le funzioni si leggono come funzioni tra insiemi. Un modello corretto degli assiomi deve quindi rendere vero anche il terzo escluso. La dimostrazione diretta usa la distinzione per casi su $p$, che è logica classica in ZFC.
:::

::: solution exr:tstr-quot-stuck
Il termine ha tipo `Nat`, poiché il motivo `fun _ _ => Nat` è costante, ed è chiuso. Un passo ι su `Eq.rec` richiede che la premessa principale `h` si riduca a `Eq.refl`. La testa di `h` è `Quot.sound`, un assioma senza nessuna regola di riduzione, quindi `h` non si riduce a `Eq.refl`. Lean accetta anche il passo ι quando i due indici sono uguali per definizione, cioè quando `Quot.mk r true ≡ Quot.mk r false`. `Quot.mk` non ha regole di riduzione, quindi questi due termini sono uguali solo se `true ≡ false`. Sono costruttori diversi di `Bool`, quindi non sono uguali per la parte 1 del @thm:cic-confluence. Quindi il termine è bloccato con `Eq.rec` in testa, e come nella dimostrazione della @prop:tstr-choice-breaks-canonicity non ha un ridotto comune con un numerale.

In Lean 4.36.0, con il termine chiamato `q`, `#reduce q` stampa `h ▸ 5`, e `#print axioms q` elenca `[Quot.sound]`. La dimostrazione `rfl` di `q = 5` fallisce con un errore di tipo, e `decide` si blocca su `q.beq 5`. Come nella @sec:tstr-canonicity, la proposizione è comunque vera:

```lean
def r : Bool → Bool → Prop := fun _ _ => True

theorem h : Quot.mk r true = Quot.mk r false := Quot.sound trivial

def q : Nat := @Eq.rec (Quot r) (Quot.mk r true) (fun _ _ => Nat) 5 (Quot.mk r false) h

example : q = 5 := by simp [q]
```
:::

::: solution exr:tstr-infinite-faithful
Siano $x_0, x_1, x_2, \ldots$ elementi distinti di $X$, che esistono poiché $X$ è infinito. Sia $f(x_i) = x_{i+1}$ per ogni $i$, e $f(x) = x$ per gli altri elementi. Allora $f^m(x_0) = x_m$ e $f^n(x_0) = x_n$, e $x_m \ne x_n$ per $m \ne n$. Quindi i valori $f \mapsto f^m$ e $f \mapsto f^n$ differiscono in $f$.

Se due termini chiusi di tipo $N$ sono βη-uguali, hanno lo stesso valore su ogni $X$ per il @thm:tstr-set-model. Per il viceversa, per il @lem:stlc-closed-normal ogni termine chiuso di tipo $N$ è β-uguale a un numerale $\overline{n}$ oppure a $\lambda f{:}o \to o.f$, e quest'ultimo è il redex η di $\overline{1}$. Quindi ogni termine è βη-uguale a un numerale. Siano i due termini βη-uguali a $\overline{m}$ e $\overline{n}$ con $m < n$. Su un insieme di $k = m + 2$ elementi, $m < k - 1$, quindi per la @prop:tstr-finite-model i due valori differiscono. Quindi termini con lo stesso valore su ogni $X$ finito sono βη-uguali.
:::

::: solution exr:tstr-werner1997
Definiamo $x \approx y$ per ricorsione su $x$, e dentro questa per ricorsione su $y$: per $x = \mathrm{sup}\,A\,f$ e $y = \mathrm{sup}\,B\,g$,
$$ x \approx y \;:=\; (\forall a{:}A.\ \exists b{:}B.\ f\,a \approx g\,b) \wedge (\forall b{:}B.\ \exists a{:}A.\ f\,a \approx g\,b) , \qquad z \in \mathrm{sup}\,B\,g \;:=\; \exists b{:}B.\ z \approx g\,b . $$
Riflessività, per induzione su $x$: per ogni $a$, prendiamo $b = a$, e $f\,a \approx f\,a$ per l'ipotesi induttiva. Simmetria, per induzione su $x$ per ogni $y$: la definizione con $x$ e $y$ scambiati scambia le sue due parti, e l'ipotesi induttiva trasforma $f\,a \approx g\,b$ in $g\,b \approx f\,a$. Transitività, per induzione su $x$ per ogni $y$ e $z$: siano $x \approx y$, $y \approx z$ e $z = \mathrm{sup}\,C\,h$. Per $a : A$ esiste $b$ con $f\,a \approx g\,b$ e poi $c$ con $g\,b \approx h\,c$, quindi $f\,a \approx h\,c$ per l'ipotesi induttiva su $f\,a$. L'altra parte è analoga. Con transitività e simmetria, $z \approx z'$ e $z \in y$ danno $z' \in y$.

Estensionalità: sia $z \in x \leftrightarrow z \in y$ per ogni $z$, con $x = \mathrm{sup}\,A\,f$ e $y = \mathrm{sup}\,B\,g$. Per $a : A$, $f\,a \in x$ per riflessività, quindi $f\,a \in y$, e questo dà $b$ con $f\,a \approx g\,b$. L'altra parte è analoga, quindi $x \approx y$. L'insieme vuoto è $\mathrm{sup}\,\bot\,e$, con $e$ la funzione dal tipo vuoto, e $z \in \mathrm{sup}\,\bot\,e$ richiede un elemento di $\bot$, quindi non vale mai. Per l'assioma della coppia, dati $x$ e $y$, sia $p = \mathrm{sup}\,\mathrm{Bool}\,g$ con $g\,\mathrm{true} = x$ e $g\,\mathrm{false} = y$. Allora $z \in p$ vale esattamente quando $z \approx x$ oppure $z \approx y$.
:::

::: solution exr:tstr-aczel1978
Definiamo il successore $s(x)$ di $x = \mathrm{sup}\,A\,f$ come $\mathrm{sup}\,(A + 1)\,f'$, con $f'\,(\mathrm{inl}\,a) = f\,a$ e $f'\,(\mathrm{inr}\,\ast) = x$. I suoi elementi sono gli elementi di $x$ e $x$ stesso, quindi $s(x) = x \cup \{x\}$. Insiemi uguali hanno successori uguali: se $x \approx y$ con $y = \mathrm{sup}\,B\,g$, allora ogni ramo $\mathrm{inl}\,a$ di $s(x)$ corrisponde a un ramo $\mathrm{inl}\,b$ di $s(y)$ per $x \approx y$, e il ramo $\mathrm{inr}\,\ast$ corrisponde a $\mathrm{inr}\,\ast$, poiché $x \approx y$. L'altra direzione è analoga. Quindi $\mathrm{en}\,0 = \mathrm{sup}\,\bot\,e$ e $\mathrm{en}\,(n + 1) = s(\mathrm{en}\,n)$, per il ricursore di `Nat` in $V$.

Per $\emptyset \in \omega$, prendiamo il ramo $0$: $\emptyset \approx \mathrm{en}\,0$ per riflessività. Sia $x \in \omega$, quindi $x \approx \mathrm{en}\,n$ per un certo $n$. Allora $s(x) \approx s(\mathrm{en}\,n) = \mathrm{en}\,(n + 1)$, quindi $s(x) \in \omega$ per il ramo $n + 1$.

La dimostrazione usa $\mathrm{Nat} : U$ nella definizione di $\omega$, poiché $\mathrm{sup}$ prende un tipo di $U$ come tipo dei suoi rami. Usa anche $\bot : U$ per l'insieme vuoto e, per il successore, il fatto che $U$ è chiuso rispetto ad $A + 1$.
:::
