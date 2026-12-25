---
title: Esercizi
source: content/F6-category-theory/06-adjunctions/exercises.md
source_hash: "7649b019"
translator: agent
reviewed_by: ""
---

::: exercise exr:adj-free-abelian-counit {level=1}
Sia $F \colon \mathsf{Set} \to \mathsf{Ab}$ che manda $S$ in $\mathbb{Z}^{(S)}$, aggiunto sinistro del funtore dimenticante $U$. Descrivi l'unità in $S = \{a, b\}$. Per $A = \mathbb{Z}/3$, descrivi la counità $\varepsilon_A \colon \mathbb{Z}^{(U(A))} \to A$, calcolala su $2 e_1 + e_2$ e dimostra che è suriettiva ma non iniettiva.
:::

::: exercise exr:adj-coproduct-count {level=1}
Siano $X$, $Y$ e $Z$ insiemi rispettivamente con $2$, $1$ e $3$ elementi. Conta le applicazioni $X \sqcup Y \to Z$ e le coppie di applicazioni $X \to Z$ e $Y \to Z$. Conta le applicazioni $Z \to X \times Y$ e le coppie di applicazioni $Z \to X$ e $Z \to Y$. Quali aggiunzioni della @sec:adj-gallery spiegano le due uguaglianze?
:::

::: exercise exr:adj-floor {level=1}
Usa la connessione di Galois $i \dashv \lfloor - \rfloor$ tra $\mathbb{Z}$ e $\mathbb{R}$ per dimostrare che $\lfloor r + n \rfloor = \lfloor r \rfloor + n$ per $n \in \mathbb{Z}$, e che $\lfloor \lfloor r \rfloor / m \rfloor = \lfloor r/m \rfloor$ per ogni intero $m \ge 1$. Suggerimento: dimostra che un intero $k$ è minore o uguale al membro di sinistra esattamente quando lo è al membro di destra.
:::

::: exercise exr:adj-dihedral {level=1}
Sia $D_4$ il gruppo diedrale di ordine $8$, con la rotazione $r$ di ordine $4$ e una riflessione $s$. Calcola $D_4^{\mathrm{ab}}$ e usa la @prop:adj-abelianization per contare gli omomorfismi da $D_4$ al gruppo moltiplicativo $\mathbb{C}^{\times}$.
:::

::: exercise exr:adj-group-ring {level=2}
Sia $G$ un gruppo e $R$ un anello. Dimostra che un omomorfismo di anelli $h \colon \mathbb{Z}[G] \to R$ si restringe a un omomorfismo di gruppi $g \mapsto h(e_g)$ da $G$ a $R^{\times}$, e che ogni omomorfismo di gruppi $G \to R^{\times}$ deriva da un unico $h$. Dimostra che questa biiezione è naturale, quindi $\mathbb{Z}[-] \dashv (-)^{\times}$. Descrivi l'unità e la counità.
:::

::: exercise exr:adj-pi0 {level=2}
Sia $X$ uno spazio localmente connesso per cammini e sia $\pi_0(X)$ l'insieme delle sue componenti connesse per cammini.

1. Dimostra che ogni componente connessa per cammini di $X$ è aperta e che un'applicazione da $X$ a uno spazio discreto è continua esattamente quando è costante su ogni componente connessa per cammini.
2. Deduci che $\mathsf{Top}(X, D(S)) \cong \mathsf{Set}(\pi_0(X), S)$, naturalmente in $X$ e $S$, quindi $\pi_0$ è aggiunto sinistro di $D$ sugli spazi localmente connessi per cammini.
3. Dimostra che ciò non vale per $X = \mathbb{Q}$: le sue componenti connesse per cammini sono punti, ma non tutte le applicazioni $\mathbb{Q} \to \{0, 1\}$ sono continue.
:::

::: exercise exr:adj-fractions {level=2}
Sia $\mathsf{Dom}_1$ la categoria dei domini d'integrità con gli omomorfismi di anelli iniettivi, e sia $\mathsf{Field}$ la categoria dei campi, sottocategoria piena di $\mathsf{Dom}_1$. Usa il @thm:idom-universal per dimostrare che l'[[field-of-fractions|campo delle frazioni]] è aggiunto sinistro dell'inclusione, con unità $a \mapsto a/1$. $\mathsf{Field}$ è riflessiva in $\mathsf{Dom}_1$? Descrivi $\operatorname{Frac}$ su un morfismo $\mathbb{Z} \to \mathbb{Z}[i]$.
:::

::: exercise exr:adj-ring-forgetful {level=2}
Dimostra che il funtore dimenticante $\mathsf{Ring} \to \mathsf{Set}$ non ha aggiunto destro e che il funtore dimenticante $\mathsf{Ab} \to \mathsf{Set}$ non ha aggiunto destro. Dimostra in due modi che l'inclusione $\mathsf{Ab} \to \mathsf{Grp}$ conserva prodotti ed equalizzatori: per il @thm:adj-preserves-limits e con un calcolo diretto.
:::

::: exercise exr:adj-mono {level=2}
Sia $F \dashv G$ con $G \colon \mathcal{D} \to \mathcal{C}$. Dimostra direttamente dall'@eq:adj-natural che $G$ manda monomorfismi in monomorfismi. Deduci che ogni monomorfismo di $\mathsf{Grp}$ è un'applicazione iniettiva. Dai un esempio di aggiunto sinistro che non conserva i monomorfismi.
:::

::: exercise exr:adj-two-origins {level=2}
Calcola il riflesso di Hausdorff (@prop:adj-hausdorff) della retta con due origini (@prop:spq-two-origins). Calcola il riflesso di Hausdorff di $\mathbb{R}$ con la topologia cofinita.
:::

::: exercise exr:adj-representable {level=3}
Sia $G \colon \mathcal{D} \to \mathcal{C}$ un funtore tra categorie localmente piccole. Dimostra che $G$ ha un aggiunto sinistro esattamente quando, per ogni oggetto $X$ di $\mathcal{C}$, il funtore $\mathcal{C}(X, G(-)) \colon \mathcal{D} \to \mathsf{Set}$ è rappresentabile. Dimostra che un elemento universale di questo funtore (@def:yon-universal-element) è una freccia universale da $X$ a $G$.
:::

::: exercise exr:adj-polarity {level=3}
Sia $R \subseteq X \times Y$ una relazione. Per $A \subseteq X$ e $B \subseteq Y$ poni
$$ A' = \{ y : (a, y) \in R \text{ per ogni } a \in A \} , \qquad B' = \{ x : (x, b) \in R \text{ per ogni } b \in B \} . $$

1. Dimostra che $A \subseteq B'$ esattamente quando $B \subseteq A'$, quindi le due applicazioni formano una connessione di Galois tra $\mathcal{P}(X)$ e $\mathcal{P}(Y)^{\mathrm{op}}$.
2. Dimostra che gli insiemi chiusi $A = A''$ formano un reticolo completo e che è anti-isomorfo al reticolo degli insiemi chiusi $B = B''$.
3. Prendi $X = Y = \{1, 2, 3, 4, 6, 12\}$ e $(x, y) \in R$ quando $x$ divide $y$. Calcola $A'$ e $A''$ per $A = \{2, 3\}$ e per $A = \{4\}$, e descrivi tutti gli insiemi chiusi.
:::

::: exercise exr:adj-faithful {level=3}
Sia $F \dashv G$ con counità $\varepsilon$. Dimostra che $G$ è fedele esattamente quando ogni $\varepsilon_Y$ è un epimorfismo. Scrivi l'enunciato duale per $F$ e l'unità. Verifica l'enunciato sull'aggiunzione $D \dashv U$ tra insiemi e spazi.
:::

::: exercise exr:adj-reflective-limits {level=3}
Sia $\mathcal{A}$ una sottocategoria riflessiva di $\mathcal{C}$, con riflessione $R$ e inclusione $I$.

1. Sia $D$ un diagramma in $\mathcal{A}$ tale che $I \circ D$ abbia un limite $(L, p)$ in $\mathcal{C}$. Dimostra che $\eta_L$ è un isomorfismo, quindi $L$ è isomorfo a un oggetto di $\mathcal{A}$, e che $\mathcal{A}$ ha un limite di $D$.
2. Dimostra che se $I \circ D$ ha un colimite $S$ in $\mathcal{C}$, allora $R(S)$ è un colimite di $D$ in $\mathcal{A}$.
3. Deduci che $\mathsf{CHaus}$ è completa e cocompleta. Descrivi il coprodotto di due spazi compatti di Hausdorff e il coprodotto di una quantità numerabile di spazi di un punto.
:::

::: exercise exr:adj-kan {level=4 source=kan1958}
L'articolo di Kan usava il prodotto tensoriale e Hom di gruppi abeliani come esempio principale. Per gruppi abeliani $A$, $B$ e $C$, sia $\operatorname{Hom}(B, C)$ il gruppo degli omomorfismi $B \to C$.

1. Dimostra che $\operatorname{Hom}(A \otimes B, C) \cong \operatorname{Hom}(A, \operatorname{Hom}(B, C))$, naturalmente in $A$ e $C$, quindi $- \otimes B \dashv \operatorname{Hom}(B, -)$ su $\mathsf{Ab}$.
2. Deduci che $- \otimes B$ conserva le somme dirette e i conuclei, e che $\operatorname{Hom}(B, -)$ conserva i prodotti e i nuclei.
3. Usa il punto 2 e il conucleo della moltiplicazione per $m$ su $\mathbb{Z}$ per calcolare $\mathbb{Z}/m \otimes \mathbb{Z}/n$.
:::

::: exercise exr:adj-lawvere {level=4 source=lawvere1969}
Lawvere lesse i quantificatori della logica come aggiunzioni. Sia $p \colon X \times Y \to Y$ la proiezione e sia $p^\ast \colon \mathcal{P}(Y) \to \mathcal{P}(X \times Y)$ la controimmagine.

1. Dimostra che $\exists_p \dashv p^\ast \dashv \forall_p$, dove $\exists_p(A) = \{ y : (x, y) \in A \text{ per qualche } x \}$ e $\forall_p(A) = \{ y : (x, y) \in A \text{ per ogni } x \}$.
2. Deduci che $\exists_p$ conserva le unioni e $\forall_p$ conserva le intersezioni. Dai un esempio con $X = Y = \{0, 1\}$ in cui $\forall_p$ non conserva un'unione.
3. Sia $g \colon Y' \to Y$ un'applicazione e sia $p' \colon X \times Y' \to Y'$ la proiezione. Dimostra che $g^\ast \circ \exists_p = \exists_{p'} \circ (1_X \times g)^\ast$. In logica, ciò afferma che la sostituzione commuta con il quantificatore.
:::

::: exercise exr:adj-galois-compute {level=2 compute=true}
Sia $f \colon \{0, 1, 2, 3\} \to \{0, 1, 2\}$ l'applicazione con la tabella $(0, 0, 1, 2)$.

1. Costruisci i reticoli dei sottoinsiemi con `subsets(4)` e `subsets(3)`, come fa il test `TestImages`, e la tabella della controimmagine $f^\ast$ sulle maschere di bit. Calcola a mano $f_\ast(\{0, 3\})$ e $\forall_f(\{0, 1, 2\})$ e confronta con `LeftAdjoint` e `RightAdjoint`.
2. Usa `Closure` per elencare i sottoinsiemi chiusi di $\{0, 1, 2, 3\}$ e `Closure` con le due applicazioni invertite, come nel test `TestFixedPoints`, per elencare quelli di $\{0, 1, 2\}$. Verifica che entrambe le liste abbiano la stessa lunghezza.
3. Sia $G$ l'applicazione costante dai sottoinsiemi di $\{0, 1, 2\}$ all'insieme completo $\{0, 1, 2, 3\}$. Prevedi se `LeftAdjoint` trova un aggiunto sinistro e quale sia. Verifica con il programma.
:::

::: exercise exr:adj-lean-triangle {level=2 lean=true}
In Mathlib, un'aggiunzione `adj : F ⊣ G` è una struttura con i campi `unit` e `counit`, e il campo `right_triangle_components` enuncia la seconda identità triangolare in ogni oggetto. La biiezione tra insiemi Hom è `adj.homEquiv X Y`, e `Adjunction.homEquiv_unit` enuncia l'@eq:adj-transpose. Dimostra la seconda identità triangolare, e poi dimostra che la trasposta della counità $\varepsilon_Y$ è l'identità di $G(Y)$:

```lean
import Mathlib.CategoryTheory.Adjunction.Basic
open CategoryTheory

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (Y : D) :
    adj.unit.app (G.obj Y) ≫ G.map (adj.counit.app Y) = 𝟙 (G.obj Y) :=
  sorry

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (Y : D) :
    adj.homEquiv (G.obj Y) Y (adj.counit.app Y) = 𝟙 (G.obj Y) := by
  sorry
```

Nota che Mathlib scrive la composizione nell'ordine delle frecce: `f ≫ g` è $g \circ f$.
:::

::: lean exr:adj-lean-triangle
:::

## Parliamone

- Il gruppo libero, il gruppo abeliano libero, il modulo libero e l'anello dei polinomi sono quattro costruzioni dei volumi precedenti. Spiega a un amico cosa dice la @def:adj-adjunction su tutte e quattro contemporaneamente, e perché la naturalità fa parte della definizione.
- Un'aggiunzione può essere data tramite insiemi Hom, tramite un'unità e una counità, o tramite frecce universali. Quale definizione è più facile da verificare negli esempi della @sec:adj-gallery, e qual è più facile da usare nelle dimostrazioni?
- Un aggiunto destro conserva i limiti. Discuti perché i funtori dimenticanti dell'algebra hanno aggiunti sinistri, mentre il funtore dimenticante dai campi agli insiemi non ne ha.
- Le connessioni di Galois compaiono in topologia, algebra, teoria dell'ordine e logica. Trova un'altra connessione in una materia che conosci e descrivi i suoi elementi chiusi.
- Un piccolo progetto: con il pacchetto `galois`, trova tutte le coppie di applicazioni monotone tra la catena $0 < 1 < 2$ e il reticolo dei sottoinsiemi di $\{0, 1\}$ che formano connessioni di Galois, e contale.
