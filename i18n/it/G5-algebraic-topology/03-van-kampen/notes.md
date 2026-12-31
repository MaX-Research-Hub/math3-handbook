---
title: Note
source: content/G5-algebraic-topology/03-van-kampen/notes.md
source_hash: "1b30de92"
translator: agent
reviewed_by: ""
---

## Storia

Poincaré definì il gruppo fondamentale nel 1895 [@poincare1895] e lo calcolò per alcuni spazi incollati a partire da poliedri, con generatori dati dagli spigoli e relazioni dalle facce, come nella @sec:svk-cells. Dehn usò gruppi presentati da generatori e relazioni per studiare superfici e nodi e nel 1911 enunciò per essi il problema delle parole [@dehn1911]. Nielsen dimostrò nel 1921 che i sottogruppi finitamente generati di un gruppo libero sono liberi [@nielsen1921]. Schreier estese questo risultato a tutti i sottogruppi nel 1927 e costruì i prodotti liberi con un sottogruppo amalgamato [@schreier1927]. La dimostrazione topologica del teorema di Nielsen-Schreier, con grafi che sono rivestimenti, si trova nel Capitolo 4.

Seifert dimostrò il teorema della @sec:svk-theorem per i complessi simpliciali nel 1931 [@seifert1931]. Lo usò per calcolare i gruppi degli spazi di dimensione $3$ che costruì per incollaggio, il genere di spazio dell'@exr:svk-seifert. Van Kampen lo dimostrò in modo indipendente nel 1933 [@vankampen1933], per un'unione di due complessi la cui intersezione non deve essere connessa. La versione per insiemi aperti, con la dimostrazione con una griglia sul quadrato, è quella presente nella maggior parte dei libri di oggi. Brown dimostrò nel 1967 la versione per gruppoidi dell'ultima sezione [@brown1967]. Il libro di Stillwell [@stillwell1993] racconta questa storia e dà molti degli esempi originali, tra cui i gruppi dei nodi di Dehn.

## Dove porta

Il Capitolo 4 costruisce i rivestimenti della figura a otto e delle superfici e ne legge i sottogruppi dei gruppi. L'albero di Cayley della @fig:svk-cayley-tree è il rivestimento universale di $S^1 \vee S^1$. La Sezione 4.6 dà una dimostrazione topologica del teorema di Nielsen-Schreier di A3 (@thm:pres-nielsen-schreier), con i grafi che rivestono un bouquet e il @thm:svk-graph-free. Il Capitolo 5 costruisce i complessi CW a partire dalle celle, come nella @sec:svk-cells, e la Sezione 5.6 mostra che ogni superficie chiusa è una tra $S^2$, $M_g$ e $N_h$, con le parole della @prop:svk-surfaces. La Sezione 6.6 dimostra che il primo gruppo di omologia è l'abelianizzazione del gruppo fondamentale, quindi il @cor:svk-abelianization-distinguishes è anche un calcolo di omologia. Il Capitolo 8 calcola l'omologia delle superfici a partire dalle parole della @sec:svk-surfaces. In A3, i Capitoli 3, 8 e 11 danno l'abelianizzazione, la forma di Smith e i gruppi liberi che questo capitolo utilizza. Il libro di Serre sugli alberi [@serre1980] studia i prodotti amalgamati e i gruppi dei grafi di gruppi attraverso le loro azioni sugli alberi, e dimostra le affermazioni su $\mathrm{SL}(2, \mathbb{Z})$ e $\mathrm{PSL}(2, \mathbb{Z})$ dell'@ex:svk-modular.

In Mathlib [@mathlib2026], il gruppo libero è `FreeGroup α`, con `FreeGroup.of` per una lettera e `FreeGroup.lift` per il @thm:pres-universal. `FreeGroup.reduce` è la riduzione libera di un elenco di lettere e `FreeGroup.toWord` dà la parola ridotta di un elemento, con `FreeGroup.toWord_injective`. Questi danno l'uguaglianza decidibile che l'@exr:svk-lean-commutator utilizza. Il prodotto libero di due monoidi o gruppi è `Monoid.Coprod`, con la proprietà universale `Monoid.Coprod.lift`, e il prodotto libero di una famiglia è `Monoid.CoprodI`, con `Monoid.CoprodI.lift`. Il prodotto amalgamato di una famiglia su un gruppo è `Monoid.PushoutI`. Un gruppo presentato è `PresentedGroup`, che dà il @thm:svk-every-group sul lato algebrico, e l'abelianizzazione è `Abelianization`. Mathlib non contiene il @thm:svk-van-kampen, il @thm:svk-graph-free né il @thm:svk-attach-cell. Il file `CategoryTheory/Limits/VanKampen.lean` riguarda i colimiti di van Kampen in una categoria, che è una nozione diversa con lo stesso nome.

## Altri libri

Hatcher [@hatcher2002, Sezione 1.2] dimostra il teorema per insiemi aperti con lo stesso argomento della griglia e calcola i gruppi dei grafi, dei complessi di celle, delle superfici e dei nodi torici. La sua Sezione 1.A tratta i grafi e dimostra che ogni albero è contraibile, come nell'@exr:svk-tree-contractible. Stillwell [@stillwell1993] mette i gruppi al primo posto e tratta i prodotti liberi, gli amalgami e il problema delle parole insieme alla loro storia. Serre [@serre1980] è il libro dove leggere degli amalgami e degli alberi.
