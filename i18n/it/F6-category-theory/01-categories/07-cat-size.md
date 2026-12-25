---
title: Quanto è grande una categoria?
source: content/F6-category-theory/01-categories/07-cat-size.md
source_hash: "942f65fe"
translator: agent
reviewed_by: ""
---

La @def:cat-category richiede una classe di oggetti e un insieme di morfismi fra due oggetti qualsiasi. Questa sezione spiega la differenza fra classe e insieme e fissa la convenzione che il resto del libro adotta. Il motivo della cautela è il paradosso di Russell, che F3 ha incontrato nel primo capitolo.

## Gli oggetti di Set non formano un insieme

::: proposition prop:cat-no-set-of-sets (Gli insiemi non formano un insieme)
Gli oggetti di $\mathsf{Set}$ non formano un insieme. Lo stesso vale per $\mathsf{Grp}$, $\mathsf{Ring}$, $\mathsf{Vect}_K$ e $\mathsf{Top}$.
:::

::: proof
Gli oggetti di $\mathsf{Set}$ sono tutti gli insiemi, e nessun insieme contiene ogni insieme (@thm:zfc-no-universal-set). Per $\mathsf{Grp}$, ogni insieme $S$ dà il gruppo banale sull'insieme con un punto $\{S\}$. Se i gruppi formassero un insieme, allora l'unione dei loro insiemi sottostanti sarebbe un insieme. Conterrebbe ogni insieme $S$, poiché $S \in \{S\}$, e anche questo è di nuovo impossibile. Nelle altre categorie la dimostrazione è la stessa, con l'anello banale, lo spazio nullo e lo spazio con un punto su $\{S\}$.
:::

::: lean prop:cat-no-set-of-sets
:::

Quindi $\operatorname{ob} \mathsf{Set}$ è una classe propria (@def:zfc-class). Una classe è data da una formula, e possiamo parlare dei suoi elementi, ma non possiamo raccoglierla in un insieme né prendere il suo insieme delle parti. Una categoria come $\mathsf{Set}$ non è quindi un insieme con una struttura, come lo è un gruppo. È una classe di oggetti con una famiglia di insiemi Hom.

## Piccole e localmente piccole

::: definition def:cat-small (Categorie piccole e localmente piccole)
Una categoria $\mathcal{C}$ è una **categoria piccola** quando i suoi oggetti formano un insieme. È una **categoria localmente piccola** quando ogni insieme Hom $\mathcal{C}(X, Y)$ è un insieme. Una categoria che non è piccola è *grande*.
:::

::: lean def:cat-small
:::

La @def:cat-category richiede già che ogni $\mathcal{C}(X, Y)$ sia un insieme, quindi in questo libro ogni categoria è localmente piccola. I libri che ammettono classi come insiemi Hom chiamano le nostre categorie localmente piccole e aggiungono la parola quando è necessario.

::: example ex:cat-size (Dimensioni)
1. Le categorie della @sec:cat-small sono piccole: $\mathsf{B}M$ ha un solo oggetto, la categoria di un preordine ha come oggetti i suoi elementi e $\mathrm{Mat}_K$ ha come oggetti $0, 1, 2, \dots$.
2. $\mathsf{Set}$, $\mathsf{Grp}$, $\mathsf{Ring}$, $\mathsf{Vect}_K$, $\mathsf{Mod}_R$ e $\mathsf{Top}$ sono grandi e localmente piccole. Per gli insiemi $X$ e $Y$, le funzioni $X \to Y$ formano un sottoinsieme dell'insieme delle parti di $X \times Y$, quindi un insieme. Gli omomorfismi e le applicazioni continue ne formano sottoinsiemi.
3. $\mathsf{FinSet}$ è grande, poiché ogni insieme con un punto $\{S\}$ è un insieme finito. Gli insiemi finiti $\{0, 1, \dots, n - 1\}$ e tutte le applicazioni fra loro formano una sottocategoria piena piccola di $\mathsf{FinSet}$. Il Capitolo 3 mostra che ha la stessa forma di $\mathsf{FinSet}$.
4. Se $\mathcal{C}$ è piccola, allora $\mathcal{C}^{\mathrm{op}}$, $\mathcal{C} \times \mathcal{D}$ con $\mathcal{D}$ piccola, le slice $\mathcal{C}/X$ e ogni sottocategoria di $\mathcal{C}$ sono piccole.
:::

Le categorie piccole formano a loro volta una categoria, con i funtori del Capitolo 2 come morfismi. Quella categoria è grande. Una categoria di tutte le categorie conterrebbe sé stessa come oggetto, e si scontrerebbe con lo stesso paradosso dell'insieme di tutti gli insiemi. Quindi il libro adotta la seguente convenzione.

1. Ogni categoria è localmente piccola.
2. Ogni diagramma è piccolo: quando il Capitolo 5 prende il limite di un diagramma, il diagramma ha un insieme di oggetti e un insieme di morfismi.
3. Una categoria i cui oggetti sono categorie ha come oggetti le categorie piccole.

## Universi

La convenzione funziona, ma in un punto risulta scomoda. Il Capitolo 4 studia la categoria di funtori da $\mathcal{C}^{\mathrm{op}}$ a $\mathsf{Set}$, e il Capitolo 2 forma categorie di funtori in generale. Quando $\mathcal{C}$ è grande, una simile categoria può avere insiemi Hom che sono classi proprie. Una via d'uscita è lavorare dentro un grande insieme che si comporta come l'universo di tutti gli insiemi.

Un *universo di Grothendieck* è un insieme $U$ che contiene $\mathbb{N}$ ed è chiuso rispetto alle operazioni della teoria degli insiemi. Cioè, gli elementi dei membri di $U$, le coppie, gli insiemi delle parti e le unioni di famiglie indicizzate da un membro di $U$ stanno di nuovo in $U$. F3 ha dato la sorgente di tali insiemi. Se $\kappa$ è un cardinale inaccessibile (@def:cum-inaccessible), allora $V_\kappa$ è un modello di ZFC (@thm:cum-inaccessible-model), ed è un universo. Fissa un universo $U$ e chiama un insieme *piccolo* quando è un membro di $U$. Allora $\mathsf{Set}$ può significare la categoria degli insiemi piccoli, i cui oggetti formano l'insieme $U$. Ogni costruzione del libro resta negli insiemi, e le categorie di tutte le cose piccole diventano insiemi un livello più in alto.

Il prezzo è un assioma oltre ZFC: ZFC non dimostra che esista un cardinale inaccessibile. Grothendieck ha accettato l'assioma secondo cui ogni insieme è membro di qualche universo. La maggior parte dei teoremi di questo libro non ne ha bisogno, e la convenzione qui sopra basta. Nomiamo gli universi solo dove una costruzione altrimenti uscirebbe dalle classi.

## Universi in Lean

Lean ha lo stesso problema e lo risolve con i livelli di universo (@def:stl-universe-level). Ogni tipo vive in un universo `Type u`, e `Type u : Type (u + 1)`. La definizione di categoria di Mathlib ha due livelli di universo:

1. gli oggetti di `C` formano un tipo `C : Type u`;
2. ogni insieme Hom `X ⟶ Y` è un tipo in `Type v`.

`Category.{v} C` è la classe delle strutture di categoria su `C` con insiemi Hom in `Type v`. `SmallCategory C` è il caso $v = u$ per `C : Type u`: gli insiemi Hom vivono nello stesso universo degli oggetti, come in una categoria piccola. `LargeCategory C` è il caso `C : Type (u + 1)` con insiemi Hom in `Type u`, come per la categoria di tutti i tipi in `Type u`, la forma Lean di $\mathsf{Set}$. Quindi i livelli di universo di Lean svolgono il ruolo dell'universo $U$, con un livello per ogni dimensione. Il Capitolo 13 torna sui livelli di universo della teoria delle categorie di Mathlib.

::: pitfall pit:cat-size-paradox (Non ogni raccolta è una categoria del libro)
«La categoria di tutte le categorie» e «l'insieme degli oggetti di $\mathsf{Set}$» non esistono. Quando una costruzione ha bisogno degli oggetti di una categoria come insieme, controlla che la categoria sia piccola, oppure fissa un universo. Quando una dimostrazione in Lean fallisce con un errore sui livelli di universo, lo stesso problema è comparso nella forma Lean.
:::

::: check chk:cat-size
1. La categoria degli insiemi aperti di $\mathbb{R}$ è piccola?
2. $\mathsf{B}M$ è piccola per il monoide $M$ di tutte le applicazioni $\mathbb{R} \to \mathbb{R}$?
3. Perché $\mathsf{Vect}_{\mathbb{R}}$ è localmente piccola?
:::
