---
title: "Che cosa può ancora andare storto"
source: content/F7-type-theory/12-lean-kernel/07-lkern-trust.md
source_hash: "1f3f0a5c"
translator: agent
reviewed_by: ""
---

Il criterio di de Bruijn sposta la fiducia da tutto Lean al kernel e ai tre assiomi, ma non la elimina.

## Errori nel kernel

Due errori trovati nel kernel di Lean 4 nel luglio 2026 mostrano com'è fatto un errore del kernel. Ciascuno è stato corretto entro un giorno dalla segnalazione, e Lean 4.36.0 contiene entrambe le correzioni.

Nella segnalazione 14484 del repository di Lean 4, Hulin ha mostrato che il kernel non controllava il valore di una dichiarazione `opaque` per le variabili libere, come invece faceva per le definizioni e i teoremi. Un metaprogramma poteva prima far registrare al kernel, nella sua memoria cache, un tipo per una variabile libera, e poi aggiungere una costante opaca di tipo `False` il cui valore era quella variabile libera. La correzione, nella pull request 14498, fa in modo che il kernel controlli anche i valori opachi. Nella segnalazione si osserva che il formato di esportazione non può esprimere una variabile libera, quindi i verificatori indipendenti della @sec:lkern-print-axioms non erano toccati dal problema.

Nella segnalazione 14576, una dimostrazione di `False` senza assiomi è stata trovata mentre si verificava una presunta dimostrazione della congettura di Collatz in Lean. Il kernel ha accettato una proiezione la cui struttura non corrispondeva al valore su cui si proiettava, dopo che un tipo induttivo annidato con parametri mal tipati era stato accettato. La correzione, nella pull request 14577, fa in modo che il kernel controlli i parametri di ogni occorrenza annidata, cosa che la traduzione dei tipi annidati (@def:indt-declaration) saltava. Carneiro riporta un terzo errore, trovato mentre scriveva `lean4lean` [@carneiro2024].

## Vie che aggirano il kernel

L'attributo `implemented_by` dice al compilatore di eseguire una funzione al posto di un'altra. Il kernel vede la definizione, ma il codice compilato esegue l'altra funzione, che il kernel non confronta mai con la definizione. Questo conta per una dimostrazione solo quando si esegue codice compilato, come fa `native_decide`.

::: proposition prop:lkern-native-decide (`native_decide` aggiunge un assioma) {lean="none: the statement is about the axioms that a tactic adds, which a statement in Lean cannot express"}
In Lean 4.36.0, sia `c` un teorema il cui enunciato $p$ ha un'istanza di `Decidable` ed è dimostrato con `native_decide`. La tattica compila `decide p`, lo esegue e, se il risultato è `true`, aggiunge l'assioma `c._native.native_decide.ax_1_1 : decide p = true` e dimostra $p$ con `of_decide_eq_true` applicato a esso. Quindi `#print axioms c` elenca questo assioma.
:::

::: proof
L'abbiamo verificato in Lean 4.36.0. Per `theorem nd : (12345 : Nat) * 6789 = 83810205 := by native_decide`, `#print axioms nd` dà `[nd._native.native_decide.ax_1_1]`, l'assioma ha tipo `decide (12345 * 6789 = 83810205) = true`, e il valore di `nd` è `of_decide_eq_true` applicato all'assioma.
:::

Con `implemented_by`, l'assioma può essere falso, e allora Lean 4.36.0 accetta una dimostrazione di `False` (@exr:lkern-native-decide). Il suo `#print axioms` mostra il nuovo assioma, e `checkaxioms` di math3-lean lo rifiuta (@prop:m3l-axioms-check). Il manuale di riferimento dice che questi assiomi tracciano le dimostrazioni che dipendono dall'intero compilatore e non solo dal kernel [@leanreference2026].

L'assioma `sorryAx : (α : Sort u) → Bool → α` dà un elemento di ogni tipo. L'elaboratore lo inserisce dove manca una dimostrazione, dopo la parola `sorry` o dopo un errore. Lean avvisa che la dichiarazione usa `sorry`, e `#print axioms` elenca `sorryAx`. È un assioma che dimostra tutto, e una dimostrazione finita non deve usarlo.

Alcune vie non lasciano nessun assioma: l'opzione `debug.skipKernelTC` della @sec:lkern-role, la funzione `addDeclWithoutChecking`, che aggiunge una dichiarazione senza controllo, e un metaprogramma che modifica l'ambiente in memoria. Sono il motivo di `leanchecker` e dei verificatori esterni della @sec:lkern-print-axioms, che ricontrollano il risultato in un nuovo processo o a partire dall'esportazione.

## Il compilatore e la macchina

Il kernel di Lean è codice C++, compilato da un compilatore C++, con l'aritmetica della @prop:lkern-nat-literals affidata alla libreria GMP. Un errore nel compilatore, in GMP o nell'hardware potrebbe far accettare al kernel un termine sbagliato. I verificatori indipendenti riducono questa fiducia così come riducono la fiducia nel codice: `nanoda` e `con-ron` sono scritti in Rust, quindi passano per un compilatore diverso. `con-leche` e `lean4lean` sono scritti in Lean e condividono il compilatore di Lean. La @fig:lkern-trust mostra i livelli.

::: figure fig:lkern-trust {fig=f7-lkern-trust width=1.0}
I livelli di fiducia in una dimostrazione verificata da Lean, dall'hardware in basso all'enunciato in alto. Il kernel e i tre assiomi, in ombra, sono la parte di cui il criterio di de Bruijn ci chiede di fidarci; sotto stanno il compilatore C++, GMP, il sistema operativo e l'hardware. I verificatori indipendenti formano una seconda colonna accanto al kernel, con i loro compilatori. Le due colonne realizzano la teoria dei tipi di Lean, il livello che sta sopra di loro.
:::

## La teoria dei tipi

Infine, le regole potrebbero essere sbagliate: un kernel senza errori potrebbe comunque accettare una dimostrazione di `False` se la teoria dei tipi la dimostra. Carneiro ha scritto per esteso la teoria dei tipi di Lean 3 e ha dimostrato quanto segue [@carneiro2019].

::: theorem thm:lkern-carneiro (La teoria dei tipi di Lean, secondo Carneiro) {lean="none: the statement needs the set model of Lean and the undecidability of its definitional equality, which are long"}
Per la teoria dei tipi di Lean 3, con i tre assiomi:

1. Lean è coerente se ZFC con $n$ cardinali inaccessibili è coerente per ogni $n$ (Corollario 6.8);
2. un termine ha un solo tipo a meno dell'uguaglianza definizionale (Teorema 4.1);
3. l'uguaglianza definizionale, e quindi il controllo dei tipi, è indecidibile;
4. il controllo che il kernel esegue è un test decidibile che implica l'uguaglianza definizionale, ma la relazione che decide non è transitiva e per questa relazione la riduzione non conserva i tipi.
:::

Il punto 1 si dimostra con un modello insiemistico, il modello del @thm:lkern-quot-sound, in cui ogni universo è un insieme $V_\kappa$ per un cardinale inaccessibile $\kappa$ (@sec:univ-sizes).

Il teorema riguarda Lean 3. Lean 4 ha aggiunto al kernel η per strutture, i letterali con la loro aritmetica e i tipi induttivi annidati. Per Lean 4, `lean4lean` dimostra in Lean parti della correttezza del kernel [@carneiro2024], e `con-leche` enuncia un teorema secondo cui nessun ambiente che accetta dimostra `False` (@sec:lkern-print-axioms).

::: check chk:lkern-trust
1. Perché `#print axioms` mostra una dimostrazione con `native_decide` ma non una dimostrazione aggiunta con `debug.skipKernelTC`?
2. Quale parte del @thm:lkern-carneiro dice che il kernel può rifiutare un termine ben tipato?
:::
