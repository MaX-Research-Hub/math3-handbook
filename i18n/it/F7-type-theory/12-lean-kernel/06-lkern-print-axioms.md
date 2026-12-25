---
title: "Che cosa usa una dichiarazione"
source: content/F7-type-theory/12-lean-kernel/06-lkern-print-axioms.md
source_hash: "30a2dac3"
translator: agent
reviewed_by: ""
---

F4 legge l'uscita di `#print axioms` come un fatto su una dimostrazione (@fig:tac-axioms). Qui definiamo che cosa calcola, dimostriamo che la risposta significa quello che sembra e la ricalcoliamo fuori da Lean, a partire da un file che Lean scrive.

## Gli assiomi di una dichiarazione

Il comando `#print axioms` è la funzione `CollectAxioms.collect` del file `Lean/Util/CollectAxioms.lean`. La funzione percorre le costanti nominate da una dichiarazione, con questi archi.

::: definition def:lkern-axiom-dependency (Gli assiomi di una dichiarazione)
In un ambiente, una dichiarazione $d$ *usa* una costante $c$ se $c$ compare nel tipo di $d$. Usa anche $c$ se $d$ è una definizione, un teorema o una costante opaca e $c$ compare nel suo valore, oppure se $d$ è un tipo induttivo e $c$ è uno dei suoi costruttori. Un ricursore usa solo le costanti del suo tipo, e le quattro costanti dei quozienti non usano nulla. Gli **assiomi di una dichiarazione** $d$, scritti $D(d)$, sono gli assiomi raggiunti da $d$ con una catena di zero o più usi.
:::

::: lean def:lkern-axiom-dependency
:::

::: proposition prop:lkern-print-axioms (Che cosa stampa #print axioms) {lean="none: the statement is about the output of a command, which a statement in Lean cannot express"}
Per una dichiarazione $d$ dell'ambiente, `#print axioms d` stampa i nomi di $D(d)$, ordinati secondo `Name.lt`, nella forma `'d' depends on axioms: [a, b, c]`, oppure `'d' does not depend on any axioms` se $D(d)$ è vuoto.
:::

::: proof
La funzione `collect` visita una costante al massimo una volta. Per ogni costante legge la specie della sua dichiarazione e visita le costanti del tipo, del valore per `defnInfo`, `thmInfo` e `opaqueInfo`, e i costruttori per `inductInfo`. Per `ctorInfo` e `recInfo` visita solo il tipo, e per `quotInfo` niente. Sono gli usi della @def:lkern-axiom-dependency. Un assioma aggiunge il proprio nome a un insieme. Quando la visita di una costante termina, il suo insieme viene aggiunto all'insieme della costante che l'ha chiamata. Quindi l'insieme di $d$ alla fine contiene ogni assioma raggiunto da $d$, e nessun altro nome. Prima di visitare gli usi di una costante, `collect` la segna con una lista vuota, così un ciclo, come un tipo induttivo e i suoi costruttori, si ferma invece di girare per sempre. L'insieme si ordina con `Name.lt` e si stampa. Le costanti dei file precedenti vengono cercate in una tabella calcolata nello stesso modo quando quei file sono stati compilati.
:::

L'ordine `Name.lt` mette prima un nome con meno parti e confronta i nomi con lo stesso numero di parti da sinistra. Perciò la riga di F4 è `[propext, Classical.choice, Quot.sound]`.

::: theorem thm:lkern-axiom-closure (Gli assiomi di una dichiarazione bastano)
Sia $E$ un ambiente che il kernel accetta, e $d$ una dichiarazione di $E$. Togli da $E$ ogni dichiarazione $e$ con $D(e) \not\subseteq D(d)$, e chiama il risultato $E'$. Allora $d$ sta in $E'$, e il kernel accetta $E'$, con le sue dichiarazioni nell'ordine di $E$. Perciò $d$ è un teorema di Lean con gli assiomi $D(d)$ e nessun altro.
:::

::: proof
Poiché $D(d) \subseteq D(d)$, la dichiarazione $d$ sta in $E'$. Se $e$ usa $c$, allora $D(c) \subseteq D(e)$, poiché una catena da $c$ è una catena da $e$; quindi se $e$ sta in $E'$, allora $c$ sta in $E'$. Un ricursore $R$ di un tipo induttivo $I$ sta in $E'$ se $I$ ci sta. Il suo tipo nomina $I$ e, nelle sue premesse secondarie, i costruttori di $I$ e le costanti dei loro tipi, e tutte queste sono usate da $I$ o dai suoi costruttori. Sia $K$ l'insieme delle costanti che il kernel introduce col suo codice: `Nat`, `Nat.zero`, `Nat.succ`, `String`, `String.ofList`, `Char`, `Char.ofNat`, `List`, `List.nil`, `List.cons`, `Bool`, `Bool.true`, `Bool.false` ed `Eq`. In Lean 4.36.0, `#print axioms` non dà assiomi per nessuna di loro, quindi $D(k) = \emptyset$ e $K$ sta in $E'$. Le operazioni della @prop:lkern-nat-literals non stanno in $K$, poiché il kernel le calcola solo dove il termine le nomina: `Nat.land`, `Nat.lor` e `Nat.xor` dipendono da `propext`.

Ora controlliamo $E'$ in ordine, e sia $e$ la sua prossima dichiarazione. Il controllo di $e$ in $E$ ha consultato solo dichiarazioni precedenti a $e$, e mostriamo che ha consultato solo dichiarazioni di $E'$. Il controllo inferisce tipi, porta i termini in forma normale debole di testa e li confronta (@def:lkern-defeq), a partire dal tipo e dal valore di $e$. Ogni passo introduce solo costanti di tre specie. Le prime sono le costanti del tipo o del valore di una costante già presente (per l'inferenza o un passo δ). Le seconde sono le costanti della regola di un ricursore già presente e del costruttore che incontra (per un passo ι). Le terze sono costanti di $K$ (per un letterale, l'aritmetica della @prop:lkern-nat-literals, il passo 2 della @def:lkern-defeq, o la regola del quoziente). Per induzione sui passi, ogni costante sta in $E'$. Una dichiarazione di $E'$ ha lo stesso tipo e lo stesso valore che in $E$, quindi ogni passo dà la stessa risposta, e il controllo di $e$ riesce in $E'$ come era riuscito in $E$.
:::

::: lean thm:lkern-axiom-closure
:::

Il teorema è il motivo per cui ci si può fidare di `#print axioms` come di un elenco: un assioma fuori dall'elenco si potrebbe cancellare, e la dimostrazione resterebbe accettata. Non dice che ogni assioma dell'elenco è necessario: `Classical.em` elenca `Quot.sound` solo perché `funext` si dimostra con quell'assioma. La @fig:lkern-axioms mostra la chiusura per tre teoremi di Mathlib.

::: figure fig:lkern-axioms {fig=f7-lkern-axioms width=1.0}
Gli assiomi di tre teoremi di Mathlib, calcolati da `#print axioms` in math3-lean, con una catena di usi per ciascun assioma. `Nat.Prime.two_le` usa `propext` attraverso un lemma di `simp`. `Nat.gcd_comm` usa anche `Quot.sound`, attraverso il lemma di equazione di `Nat.gcd` e `funext`. `Nat.exists_infinite_primes` li usa tutti e tre, e `Classical.choice` arriva attraverso `Classical.propDecidable`.
:::

Questa collana lo verifica per ciascuno dei suoi legami: il passo `checkaxioms` di math3-lean legge l'uscita di `#print axioms` e fallisce su un nome diverso dai tre (@prop:m3l-axioms-check).

## Il formato di esportazione

Lo strumento `lean4export` scrive l'ambiente di un file Lean in un file di testo, un oggetto JSON per riga. Ogni nome, livello di universo ed espressione riceve un numero, e una riga successiva lo richiama con quel numero, così un termine che compare molte volte è scritto una sola volta. Una riga `"in"` aggiunge un nome, `"il"` un livello e `"ie"` un'espressione, una delle costruzioni della @def:lkern-expression con numeri al posto delle sue parti. Altre righe aggiungono dichiarazioni: `axiom`, `def`, `thm`, `opaque`, `quot` o `inductive` con i suoi costruttori e ricursori. La @fig:lkern-export mette le righe accanto al termine che codificano.

::: figure fig:lkern-export {fig=f7-lkern-export width=1.0}
Le ultime righe dell'esportazione della definizione `twice`, accanto all'albero del suo valore $\lambda f.\,\lambda x.\,f\,(f\,x)$. Le righe da 9 a 14 della tabella delle espressioni costruiscono l'albero dal basso: due indici di de Bruijn, due applicazioni e due λ-termini, ciascuno dei quali rimanda a numeri precedenti. La riga `def` nomina il tipo 8 e il valore 14, con altezza 1.
:::

Abbiamo scritto il file Lean `Tiny.lean` con il prelude disattivato: gli assiomi `N`, `z`, `s`, `P` e `p0`, le definizioni `twice` e `two` della @fig:lkern-lazy, e due teoremi. Il programma `leanexport` di Lean 4.36.0, che è `lean4export` 3.1.0, ne scrive l'esportazione in 60 righe.

::: algorithm alg:lkern-export (Leggere un'esportazione) {lean="none: the algorithm parses export files in JSON, and no such parser is written in Lean"}
Ingressi: un file di esportazione. Uscita: l'ambiente che descrive, oppure la prima riga errata.

1. Inizia tre tabelle, con il numero 0 per il nome vuoto e per il livello zero.
2. Per ogni riga, analizza l'oggetto JSON.
3. Se ha il campo `in`, `il` o `ie`, costruisci il nome, il livello o l'espressione a partire dai numeri nella riga, e conservalo sotto il numero di quel campo. Ciascuno di questi numeri deve già stare nella sua tabella.
4. Altrimenti è una dichiarazione: costruiscila dalle tabelle, controlla che il suo nome sia nuovo e aggiungila all'ambiente, nell'ordine del file.
:::

```go file=examples/F7/lkern/export.go region=lkern-read
// Read reads an export in the format of lean4export 3.1, one JSON object
// a line, in which each line refers only to numbers of earlier lines.
func Read(r io.Reader) (*Env, error) {
    rd := &reader{
        names:  map[int]Name{0: {}},
        levels: map[int]*Level{0: {Op: "zero"}},
        exprs:  map[int]Expr{},
        env:    &Env{ByName: map[string]*Decl{}},
    }
    sc := bufio.NewScanner(r)
    sc.Buffer(make([]byte, 1<<20), 1<<26)
    for sc.Scan() {
        rd.env.Lines++
        line := strings.TrimSpace(sc.Text())
        if line == "" {
            continue
        }
        var o rec
        if err := json.Unmarshal([]byte(line), &o); err != nil {
            return nil, fmt.Errorf("line %d: %v", rd.env.Lines, err)
        }
        if err := rd.line(o); err != nil {
            return nil, fmt.Errorf("line %d: %v", rd.env.Lines, err)
        }
    }
    return rd.env, sc.Err()
}
```

I passi 3 e 4 sono la funzione `line`. Una riga che rimanda a un numero non ancora definito ferma il lettore, così il file non può contenere un ciclo. Su `Tiny.lean` il lettore trova le nove dichiarazioni nell'ordine delle dipendenze, con `P` e `p0` prima di `s`.

::: algorithm alg:lkern-axioms (Gli assiomi di ogni dichiarazione) {lean="none: the algorithm uses the method of Tarjan on the graph of uses, which is long to write in Lean"}
Ingressi: un ambiente. Uscita: $D(d)$ per ogni dichiarazione $d$, nella forma di `#print axioms`.

1. Costruisci il grafo degli usi della @def:lkern-axiom-dependency, con la funzione `Deps` che segue.
2. Trova le sue componenti fortemente connesse con il metodo di Tarjan, così che ogni componente si chiuda dopo le componenti che usa.
3. Per ogni componente, in quell'ordine, prendi l'unione degli assiomi che contiene e degli insiemi delle componenti che usa, e dai questo insieme a ciascun membro.
4. Ordina ogni insieme con `Name.lt` e stampalo come fa `#print axioms`.
:::

```go file=examples/F7/lkern/axioms.go region=lkern-deps
// Deps gives the constants that the declaration d uses, as #print axioms
// follows them.
func Deps(d *Decl) []Name {
    var out []Name
    add := func(n Name) { out = append(out, n) }
    if d.Kind != Quot {
        Consts(d.Type, add)
    }
    switch d.Kind {
    case Def, Thm, Opaque:
        Consts(d.Value, add)
    case Inductive:
        out = append(out, d.Ctors...)
    }
    return out
}
```

Sull'esportazione di `Tiny.lean`, il comando `lkern -axioms tiny.ndjson` stampa

```text
read 60 lines, 9 declarations
'N' depends on axioms: [N]
'z' depends on axioms: [N, z]
'P' depends on axioms: [N, P]
'p0' depends on axioms: [N, P, p0, z]
's' depends on axioms: [N, s]
'twice' depends on axioms: [N]
'two' depends on axioms: [N, s, z]
'two_eq' depends on axioms: [N, P, s, z]
'lets' depends on axioms: [N, P, s, z]
```

e `#print axioms` in Lean stampa le stesse nove righe. Abbiamo anche esportato un file che usa `Classical.em`, `Nat.add_comm`, `funext` e `native_decide`, in 13 637 righe. Su quel file il programma concorda con `#print axioms` per ciascuna delle 397 dichiarazioni il cui nome un comando può scrivere.

## Verificatori indipendenti

Un **verificatore indipendente** è un programma che legge un'esportazione e ricontrolla ogni dichiarazione che contiene, con codice proprio per le regole della @sec:lkern-checking. Non condivide codice con il kernel di Lean, quindi un difetto nel kernel passa solo se il verificatore ha lo stesso difetto. Il manuale di riferimento di Lean elenca questi verificatori [@leanreference2026]:

- `con-leche`, scritto in Lean, e `con-ron`, scritto in Rust, che il manuale chiama kernel verificati. Il testo di aiuto di `con-leche` enuncia il suo teorema `ConLeche.no_proof_of_False`: un ambiente che il programma accetta non ha una costante di tipo `False`;
- `nanoda`, di Chris Bailey, scritto in Rust;
- `lean4lean`, il kernel di Lean riscritto in Lean da Carneiro, con parti verificate rispetto a una specifica della teoria dei tipi [@carneiro2024].

La cartella `bin` della toolchain di Lean 4.36.0 contiene tutti e quattro, e anche `leanchecker`, che ripassa i file di un progetto nel kernel stesso di Lean.

Abbiamo eseguito `con-leche`, `con-ron` e `nanoda` sull'esportazione di `Classical.em`, `Nat.add_comm`, `funext`, `propext` e `Quot.sound` con tutte le loro dipendenze, 3981 righe. `con-leche` e `con-ron` hanno accettato ciascuno 126 dichiarazioni: 69 definizioni, 37 teoremi, 3 assiomi e 17 tipi induttivi. `nanoda` ne ha controllate 166 senza errori di tipo, poiché conta anche i 19 costruttori, i 17 ricursori e le 4 costanti dei quozienti. `lean4lean` ha rifiutato i file di Lean 4.36.0 con un'intestazione non compatibile. Su `Tiny.lean`, `con-leche` e `con-ron` hanno rifiutato l'assioma `N` perché non è standard.

::: algorithm alg:lkern-check (Controllare un'esportazione nel kernel del Capitolo 9) {lean="none: the algorithm needs the reader of export files, alg:lkern-export, which is not written in Lean"}
Ingressi: un ambiente letto dall'@alg:lkern-export. Uscita: una traccia del controllo di ogni dichiarazione, oppure la prima dichiarazione che non è accettata o non sta nel frammento.

1. Per ogni dichiarazione $d$, in ordine, fermati se $d$ ha parametri di universo oppure non è un assioma, una definizione, un teorema o una costante opaca.
2. Traduci il tipo di $d$ in un termine del Capitolo 9: gli indici diventano nomi, `forallE` e `lam` diventano Π e λ, e `letE x A v b` diventa il redex β $(\lambda x{:}A.\,b)\,v$. Un letterale o una proiezione ferma la riesecuzione.
3. Se $d$ è un assioma, controlla che il suo tipo sia un tipo e aggiungilo.
4. Altrimenti traduci il valore, controllalo rispetto al tipo con il kernel del Capitolo 9, registra la traccia, e aggiungi $d$ come definizione, o come assioma se è opaca.
:::

```go file=examples/F7/lkern/check.go region=lkern-check
val, err := Translate(d.Value, used)
if err != nil {
    return log, fmt.Errorf("%s: %v", name, err)
}
k := cic.NewKernel(env)
if err := k.Run(cic.Show(val), cic.Show(ty)); err != nil {
    return log, fmt.Errorf("%s %s rejected: %v", d.Kind, name, err)
}
log = append(log, fmt.Sprintf("%s %s : %s", d.Kind, name, cic.Show(ty)))
for _, l := range k.Log {
    log = append(log, "  "+l)
}
```

Su `Tiny.lean`, il comando `lkern -check tiny.ndjson` stampa, dopo gli assiomi e le due definizioni,

```text
theorem two_eq : P (s (s z)) → P two
  λ(h : P (s (s z))). h : P (s (s z)) → P (s (s z))
  P (s (s z)) → P (s (s z)) ≡ P (s (s z)) → P two by δ two, δ twice, β, β
  ⊢ λ(h : P (s (s z))). h : P (s (s z)) → P two
theorem lets : P ((λ(y : N). s y) (s z)) → P two
  λ(h : P ((λ(y : N). s y) (s z))). h : P ((λ(y : N). s y) (s z)) → P ((λ(y : N). s y) (s z))
  P ((λ(y : N). s y) (s z)) → P ((λ(y : N). s y) (s z)) ≡ P ((λ(y : N). s y) (s z)) → P two by β, δ two, δ twice, β, β
  ⊢ λ(h : P ((λ(y : N). s y) (s z))). h : P ((λ(y : N). s y) (s z)) → P two
all declarations checked
```

I teoremi sono controllati per conversione, con i passi del pannello sinistro della @fig:lkern-lazy. Il passo 2 è più severo di Lean: legge un `let` come un redex β. Perciò rifiuta un valore che richiede la definizione della sua variabile per essere ben tipato, come nell'esempio della @sec:lkern-checking. Il teorema `lets` non ha un `let` di questo tipo, e passa con un passo β in più.

::: check chk:lkern-print-axioms
1. Perché `twice` dipende dall'assioma `N`, benché il suo valore non usi nessun assioma?
2. Che cosa dice il @thm:lkern-axiom-closure su un teorema per cui `#print axioms` non stampa nessun assioma?
:::
