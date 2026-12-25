---
title: Quando esiste un aggiunto sinistro?
source: content/F6-category-theory/07-adjoint-functor-theorems/01-aft-question.md
source_hash: "606042d2"
translator: agent
reviewed_by: ""
---

Un aggiunto destro conserva i limiti (@thm:adj-preserves-limits). Questa sezione mostra due funtori che conservano tutti i limiti e non hanno aggiunto sinistro. In entrambi i casi l'ostacolo è la grandezza. La sezione trasforma poi la domanda in una domanda sugli oggetti iniziali.

## Gli ordinali

Gli ordinali formano una categoria $\mathsf{Ord}$, un preordine con un morfismo $\alpha \to \beta$ quando $\alpha \le \beta$. Questa è la @def:cat-preorder su una classe al posto di un insieme. I suoi oggetti formano una classe propria, ma ogni insieme di omomorfismi ha al massimo un elemento, quindi $\mathsf{Ord}$ è localmente piccola. Nella categoria opposta $\mathsf{Ord}^{\mathrm{op}}$ c'è un morfismo $\alpha \to \beta$ quando $\beta \le \alpha$.

Un cono su un diagramma in un preordine è un oggetto che sta sotto tutti gli oggetti del diagramma, poiché tutti i suoi triangoli commutano. Quindi un limite in un preordine è un estremo inferiore degli oggetti del diagramma. In $\mathsf{Ord}^{\mathrm{op}}$ un estremo inferiore è un estremo superiore in $\mathsf{Ord}$. Ogni insieme $S$ di ordinali ha l'estremo superiore $\bigcup S$, un ordinale. Quindi $\mathsf{Ord}^{\mathrm{op}}$ è completa. Il diagramma vuoto ha come limite $0$, l'oggetto terminale di $\mathsf{Ord}^{\mathrm{op}}$.

Sia $\mathbf{1}$ la categoria con un oggetto $\ast$ e un morfismo, e sia $G \colon \mathsf{Ord}^{\mathrm{op}} \to \mathbf{1}$ l'unico funtore. Ogni cono in $\mathbf{1}$ è un cono limite, poiché c'è un morfismo tra due oggetti qualsiasi. Quindi $G$ conserva tutti i limiti.

Un aggiunto sinistro $F$ di $G$ darebbe una biiezione $\mathsf{Ord}^{\mathrm{op}}(F(\ast), \alpha) \cong \mathbf{1}(\ast, \ast)$ per ogni ordinale $\alpha$. Quindi $F(\ast)$ avrebbe esattamente un morfismo verso ogni oggetto e sarebbe un oggetto iniziale di $\mathsf{Ord}^{\mathrm{op}}$. Questo sarebbe un ordinale $\gamma$ con $\alpha \le \gamma$ per tutti gli ordinali $\alpha$. Un tale $\gamma$ non esiste, poiché $\gamma < \gamma + 1$. Questo è il ragionamento di Burali-Forti (@thm:wo-burali-forti). Quindi $G$ non ha aggiunto sinistro. La @fig:aft-question mostra le troncamenti finite, ciascuna delle quali ha un oggetto iniziale.

Il problema è che $\mathsf{Ord}^{\mathrm{op}}$ ha i limiti di tutti i diagrammi indicizzati da insiemi, ma l'oggetto iniziale sarebbe il limite del diagramma di tutti gli oggetti, una classe propria. I teoremi del funtore aggiunto aggiungono una condizione che riduce un tale limite a un limite su un insieme.

## Algebre di Boole complete

Un'algebra di Boole completa è un'algebra di Boole in cui ogni sottoinsieme ha un estremo superiore e un estremo inferiore. Un omomorfismo completo è un omomorfismo di algebre di Boole che conserva tutti gli estremi superiori e tutti gli estremi inferiori. Questi formano una categoria $\mathsf{CBA}$, con un funtore dimenticante $U \colon \mathsf{CBA} \to \mathsf{Set}$.

La categoria $\mathsf{CBA}$ è completa e $U$ conserva i limiti. Il prodotto di una famiglia di algebre di Boole complete è l'insieme prodotto con le operazioni prese in ogni coordinata. L'equalizzatore di due omomorfismi completi $f, g \colon A \to B$ è l'insieme $\{ a \in A : f(a) = g(a) \}$. È chiuso rispetto ai complementi e rispetto a tutti gli estremi superiori e inferiori, poiché $f$ e $g$ li conservano. Quindi è un'algebra di Boole completa e l'inclusione è l'equalizzatore in $\mathsf{CBA}$. Per il @thm:lim-products-equalizers, tutti i limiti esistono e $U$ li conserva, poiché conserva prodotti ed equalizzatori.

Una sottoalgebra completa di $A$ è un sottoinsieme chiuso rispetto ai complementi e rispetto a tutti gli estremi superiori e inferiori in $A$. L'intersezione di sottoalgebre complete è una sottoalgebra completa, quindi ogni sottoinsieme $T$ di $A$ è contenuto in almeno una, l'algebra di Boole completa generata da $T$. Il teorema seguente fu dimostrato da Gaifman e da Hales nel 1964 [@gaifman1964; @hales1964]. La sua dimostrazione è lunga e non la riportiamo.

::: theorem thm:aft-gaifman-hales (Gaifman e Hales) {lean="none: Mathlib has no free complete Boolean algebras and no theorem of Gaifman and Hales"}
Per ogni cardinale $\kappa$ esiste un'algebra di Boole completa $B$ con più di $\kappa$ elementi che è generata, come algebra di Boole completa, da un insieme numerabile.
:::

Quindi $U$ non ha aggiunto sinistro. Supponiamo che $F \dashv U$ e sia $\eta \colon \mathbb{N} \to U(F(\mathbb{N}))$ l'unità in $\mathbb{N}$. Sia $\kappa = |F(\mathbb{N})|$ e sia $B$ come nel @thm:aft-gaifman-hales, generata da $b_0, b_1, \dots$. L'applicazione $n \mapsto b_n$ è $U(h) \circ \eta$ per un omomorfismo completo $h \colon F(\mathbb{N}) \to B$. L'immagine di $h$ è una sottoalgebra completa di $B$, poiché $h$ conserva i complementi e tutti gli estremi superiori e inferiori. Contiene ogni $b_n$, quindi è tutta $B$. Allora $|B| \le \kappa$, una contraddizione.

Negli ordinali l'oggetto mancante è un ordinale massimo. Qui il problema è diverso: le algebre generate da un insieme numerabile non hanno un limite alla loro grandezza. Un oggetto libero su $\mathbb{N}$ dovrebbe avere un'applicazione suriettiva su ognuna di esse.

## Gli aggiunti sinistri come oggetti iniziali

Gli esempi suggeriscono dove cercare. Per il @thm:adj-universal-arrows, un funtore $G \colon \mathcal{D} \to \mathcal{C}$ ha un aggiunto sinistro esattamente quando ogni oggetto $X$ di $\mathcal{C}$ ha una freccia universale $(A, \eta)$ verso $G$. Per la @def:adj-universal-arrow, questa è un morfismo $\eta \colon X \to G(A)$ attraverso il quale ogni $f \colon X \to G(Y)$ si fattorizza in un unico modo. Quindi una freccia universale è un oggetto iniziale di una categoria i cui oggetti sono i morfismi $X \to G(Y)$. La @sec:aft-general chiama questa categoria la categoria comma da $X$ a $G$.

Quindi la domanda diventa: quando una categoria ha un oggetto iniziale? Un oggetto iniziale è il limite del funtore identità della categoria (@exr:aft-initial-limit). Quando la categoria è completa e piccola, questo limite esiste. Ma la @sec:aft-initial mostra che una categoria piccola completa è un preordine, quindi questo caso è raro. La condizione utile è un insieme di oggetti che faccia il lavoro di tutti gli oggetti. In $\mathsf{Ord}^{\mathrm{op}}$ e in $\mathsf{CBA}$ un tale insieme non esiste.

::: check chk:aft-question
1. Sia $S = \{2, 5, \omega\}$, come diagramma in $\mathsf{Ord}^{\mathrm{op}}$ senza morfismi diversi dalle identità. Qual è il limite di $S$ e quali sono le sue gambe?
2. Nel troncamento e $\{0, 1, \dots, n\}$ di $\mathsf{Ord}^{\mathrm{op}}$, quale oggetto è iniziale e qual è terminale?
3. Sia $f \colon A \to B$ un omomorfismo completo di algebre di Boole complete. Perché l'immagine di $f$ è chiusa rispetto a tutti gli estremi superiori in $B$?
:::
