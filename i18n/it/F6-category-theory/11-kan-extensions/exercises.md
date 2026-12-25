---
title: Esercizi
source: content/F6-category-theory/11-kan-extensions/exercises.md
source_hash: "61c47c5a"
translator: agent
reviewed_by: ""
---

::: exercise exr:kan-restriction-functor {level=1}
Sia $K \colon \mathcal{C} \to \mathcal{D}$ un funtore. Dimostra che $K^\ast(S) = S \circ K$ e $K^\ast(\beta) = \beta K$ definiscono un funtore $K^\ast \colon [\mathcal{D}, \mathcal{E}] \to [\mathcal{C}, \mathcal{E}]$, con il whiskering della @def:fnt-horizontal. Deduci che la restrizione di un $G$-insieme a un sottogruppo $H$ è un funtore.
:::

::: exercise exr:kan-colimit-point {level=1}
Sia $\mathcal{C}$ la categoria discreta su tre oggetti e sia $F \colon \mathcal{C} \to \mathsf{Set}$ un funtore i cui valori sono insiemi con $2$, $3$ e $4$ elementi. Calcola $\operatorname{Lan}_{!} F$ e $\operatorname{Ran}_{!} F$ lungo $! \colon \mathcal{C} \to \mathsf{1}$, con le loro cardinalità, e determina l'unità e la counità.
:::

::: exercise exr:kan-trivial-induced {level=1}
Il gruppo $H$ agisca su $X$ con l'azione banale. Dimostra che $G \times_H X \cong G/H \times X$, con $G$ che agisce solo sulle classi laterali. Per $H = \{e, (1\,2)\}$ in $S_3$ e $|X| = 3$, conta gli elementi e le orbite.
:::

::: exercise exr:kan-comma-identity {level=1}
Dimostra che $(d, 1_d)$ è un oggetto terminale di $(1_{\mathcal{D}} \downarrow d)$ e che $(d, 1_d)$ è un oggetto iniziale di $(d \downarrow 1_{\mathcal{D}})$. Deduci che $\operatorname{Lan}_{1} F \cong F \cong \operatorname{Ran}_{1} F$ per ogni $F \colon \mathcal{D} \to \mathcal{E}$, per l'@eq:kan-pointwise.
:::

::: exercise exr:kan-induced-orbits {level=2}
Sia $H \le G$ e sia $X$ un $H$-insieme. Dimostra che $[g, x] \mapsto H x$ induce una biiezione dalle orbite di $G$ in $G \times_H X$ alle orbite di $H$ in $X$. Dimostra che lo stabilizzatore di $[e, x]$ in $G$ è lo stabilizzatore di $x$ in $H$. Deduci che $G \times_H X$ è unione disgiunta dei $G$-insiemi $G/H_x$, uno per ogni orbita $H x$ di $H$, e deduci il primo conteggio della @prop:kan-counts.
:::

::: exercise exr:kan-coinduced {level=2}
Sia $H = \{e, (1\,2)\}$ in $S_3$ e sia $X = \{0, 1\}$ con $(1\,2)$ che agisce come scambio. Elenca gli elementi di $\operatorname{Hom}_H(S_3, X)$ e determina le orbite di $S_3$ con le loro cardinalità.
:::

::: exercise exr:kan-discrete-inclusion {level=2}
Sia $K$ l'inclusione della categoria discreta $\{0, 1\}$ in $\mathsf{2}$ e sia $F(0) = A$ e $F(1) = B$. Calcola $\operatorname{Lan}_K F$ e $\operatorname{Ran}_K F$ con l'@eq:kan-pointwise, con i loro valori sul morfismo $0 \to 1$. Determina le cardinalità per $|A| = 2$ e $|B| = 3$.
:::

::: exercise exr:kan-discrete-presheaf {level=2}
Sia $\mathcal{C}$ una categoria discreta. Dimostra che $\operatorname{el}(P)$ è discreta per ogni prefascio $P$ su $\mathcal{C}$. Deduci dal @thm:kan-density che $P$ è un coprodotto di prefasci rappresentabili, e di' quante copie di $\mathsf{y}(c)$ usa.
:::

::: exercise exr:kan-end-nat-compute {level=2}
Siano $F, G \colon \mathsf{2} \to \mathsf{Set}$ con $F(0) = \{0, 1\}$, $F(1) = \{0\}$, $G(0) = G(1) = \{0, 1\}$ e $G(u)$ l'identità. Calcola l'end dell'@eq:kan-end-nat come sottoinsieme di $\prod_c \operatorname{Hom}(F(c), G(c))$. Quante famiglie ci sono nel prodotto e quante nell'end?
:::

::: exercise exr:kan-adjoint-pointwise {level=3}
Sia $\mathcal{C}$ piccola, $\mathcal{D}$ localmente piccola e $\mathcal{E}$ cocompleta. Usa il @thm:kan-pointwise per costruire un funtore $\operatorname{Lan}_K \colon [\mathcal{C}, \mathcal{E}] \to [\mathcal{D}, \mathcal{E}]$. Dimostra che è aggiunto sinistro di $K^\ast$, e così dimostra direttamente questo caso del @thm:kan-adjoint.
:::

::: exercise exr:kan-ran-pointwise {level=3}
Enuncia in dettaglio la formula puntuale per $\operatorname{Ran}_K F$, con il cono $\rho^d$ su $(d \downarrow K)$ e la counità. Dimostrala dualizzando passo per passo la dimostrazione del @thm:kan-pointwise, e verifica ogni composto.
:::

::: exercise exr:kan-density-covariant {level=3}
Sia $\mathcal{C}$ piccola e sia $F \colon \mathcal{C} \to \mathsf{Set}$ un funtore. Dimostra che $F$ è un colimite dei funtori $\operatorname{Hom}(c, -)$ su $\operatorname{el}(F)^{\mathrm{op}}$, con il cocono dato dal lemma di Yoneda covariante (@cor:yon-covariant).
:::

::: exercise exr:kan-yoneda-unique {level=3}
Sia $\mathcal{C}$ piccola e $\mathcal{E}$ localmente piccola e cocompleta. Dimostra il punto 2 del @thm:kan-yoneda-extension mediante la descrizione dei coconi dall'@eq:kan-realization verso $e$. Poi dimostra che $F \mapsto \operatorname{Lan}_{\mathsf{y}} F$ e $L \mapsto L \circ \mathsf{y}$ inducono un'equivalenza tra $[\mathcal{C}, \mathcal{E}]$ e la categoria dei funtori $[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}] \to \mathcal{E}$ che conservano i colimiti.
:::

::: exercise exr:kan-prove-adjoints {level=3}
Completa la dimostrazione del @thm:kan-adjoints. Dimostra che $\beta_Y = S(\varepsilon_Y) \circ \alpha_{G(Y)}$ è naturale in $Y$, che $\beta F \circ A \eta = \alpha$, e che ogni $\beta'$ con $\beta' F \circ A \eta = \alpha$ coincide con $\beta$.
:::

::: exercise exr:kan-realization {level=4 source=kan1958}
L'articolo di Kan ha introdotto le estensioni che ora portano il suo nome. Usando il @thm:kan-yoneda-extension, descrivi la realizzazione di un insieme simpliciale come colimite di simplessi standard sulla sua categoria degli elementi. Dimostra che la realizzazione dell'insieme simpliciale $\mathsf{y}([n])$ è l'$n$-simplesso standard, e che la realizzazione è aggiunto sinistro del complesso singolare.
:::

::: exercise exr:kan-nerve {level=4 source=riehl2016}
Sia $F$ il funtore che manda $[n]$ nella catena $\{0 < 1 < \dots < n\}$ come categoria. Dimostra che il funtore $R$ del @thm:kan-yoneda-extension è il nervo, e che è pienamente fedele. A grandi linee, descrivi $\operatorname{Lan}_{\mathsf{y}} F$ di un insieme simpliciale: la categoria generata dai suoi $1$-simplessi, con una relazione per ogni $2$-simplesso.
:::

::: exercise exr:kan-compute {level=2 compute=true}
Con il pacchetto `kan`, sia $\mathcal{C}$ la coppia parallela $u, v \colon 0 \to 1$ e sia $\mathcal{D}$ la categoria con il vertice aggiunto $2$ della @sec:kan-compute. Per applicazioni casuali $F(u), F(v) \colon F(0) \to F(1)$, calcola $\operatorname{Lan}_K F$ e $\operatorname{Ran}_K F$. Verifica che Lan in $2$ coincide con `finlim.Coequalizer`, e spiega perché Ran in $2$ ha un solo elemento.
:::

::: exercise exr:kan-lean {level=2 lean=true}
In Mathlib, `L.lan` è l'estensione di Kan sinistra lungo `L` come funtore, e `(Functor.whiskeringLeft C D H).obj L` è la restrizione $L^\ast$. L'aggiunzione del @thm:kan-adjoint è `Functor.lanAdjunction`. Dimostra che esiste in questa forma.

```lean
import Mathlib.CategoryTheory.Functor.KanExtension.Adjunction
open CategoryTheory

example {C D H : Type*} [Category C] [Category D] [Category H] (L : C ⥤ D)
    [∀ F : C ⥤ H, L.HasLeftKanExtension F] :
    Nonempty (L.lan ⊣ (Functor.whiskeringLeft C D H).obj L) := by
  sorry
```
:::

::: lean exr:kan-lean
:::

## Parliamone

- Il termine «estensione» suggerisce che $\operatorname{Lan}_K F$ coincida con $F$ lungo $K$. Discuti quando ciò accade, e trova un piccolo esempio in cui $\eta$ non è un isomorfismo.
- Scegli una nozione da un altro volume, come il gruppo libero su un insieme, e prova a scriverla come estensione di Kan.
- Un piccolo progetto: con il pacchetto `kan`, calcola i $G$-insiemi indotti e coindotti per i sottogruppi di $S_4$, e confronta le cardinalità con la @prop:kan-counts.
