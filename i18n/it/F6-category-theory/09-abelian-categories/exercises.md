---
title: Esercizi
source: content/F6-category-theory/09-abelian-categories/exercises.md
source_hash: "725f94d8"
translator: agent
reviewed_by: ""
---

::: exercise exr:abc-module-zero {level=1}
Sia $R$ un anello. Dimostra che il modulo nullo è un oggetto nullo di $\mathsf{Mod}_R$, e che il morfismo nullo $M \to N$ della @def:abc-zero è l'applicazione $m \mapsto 0$, lo zero del gruppo $\operatorname{Hom}(M, N)$. Poi mostra che la categoria degli anelli commutativi con unità non ha un oggetto nullo.
:::

::: exercise exr:abc-kernel-equalizer {level=1}
Sia $\mathcal{C}$ una categoria con un oggetto nullo. Dimostra che $k \colon K \to X$ è un nucleo di $f \colon X \to Y$ esattamente quando è un equalizzatore di $f$ e $0$. In $\mathsf{Ab}$, siano $f, g \colon \mathbb{Z}^2 \to \mathbb{Z}$ dati da $f(x, y) = x + y$ e $g(x, y) = 3x - y$. Trova l'equalizzatore di $f$ e $g$ come nucleo di $f - g$.
:::

::: exercise exr:abc-biproduct-z2 {level=1}
In $\mathsf{Ab}$ sia $B = \mathbb{Z}/2 \oplus \mathbb{Z}/2$. Dimostra che in un biprodotto le inclusioni determinano le proiezioni. Poi siano $i_1(x) = (x, 0)$ e $i_2(x) = (x, x)$, e trova le proiezioni $p_1, p_2 \colon B \to \mathbb{Z}/2$ che rendono $(B, i_1, i_2, p_1, p_2)$ un biprodotto di $\mathbb{Z}/2$ e $\mathbb{Z}/2$.
:::

::: exercise exr:abc-three-groups {level=1}
Decidi in quali punti ciascuna successione è esatta. Ogni numero $k$ sopra una freccia è l'applicazione $x \mapsto k x$, e «mod $3$» è la riduzione.

1. $0 \to \mathbb{Z}/2 \xrightarrow{3} \mathbb{Z}/6 \xrightarrow{\text{mod } 3} \mathbb{Z}/3 \to 0$.
2. $0 \to \mathbb{Z}/2 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \to 0$.
3. $\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$.
:::

::: exercise exr:abc-epi-cancel {level=2}
Sia $\mathcal{C}$ una categoria preadditiva con un oggetto nullo e sia $f \colon X \to Y$. Dimostra che $f$ è un epimorfismo esattamente quando ogni $h$ con $h f = 0$ è $0$, ed esattamente quando $Y \to 0$ è un conucleo di $f$. Poi mostra che in $\mathsf{Grp}$ l'inclusione di $\{e, (1\,2)\}$ in $S_3$ ha come conucleo $S_3 \to 0$, ma non è un epimorfismo (@thm:cat-epi-grp).
:::

::: exercise exr:abc-finite-abelian {level=2}
Dimostra che i gruppi abeliani finiti formano una categoria abeliana, e che la loro inclusione in $\mathsf{Ab}$ è esatta. I gruppi abeliani finiti il cui ordine è una potenza di un primo fissato $p$ formano una categoria abeliana? E i gruppi ciclici finiti?
:::

::: exercise exr:abc-grp-not-additive {level=2}
Dimostra che non esiste alcun modo di rendere $\mathsf{Grp}$ una categoria preadditiva. Usa il @thm:abc-biproduct: in una categoria preadditiva, un prodotto di due oggetti è anche il loro coprodotto. Confronta $\mathbb{Z}/2 \times \mathbb{Z}/2$ con il prodotto libero $\mathbb{Z}/2 \ast \mathbb{Z}/2$. Poi mostra direttamente che il prodotto puntuale di due omomorfismi $S_3 \to S_3$ non è necessariamente un omomorfismo.
:::

::: exercise exr:abc-hom-not-right-exact {level=2}
Applica $\operatorname{Hom}(\mathbb{Z}/2, -)$ alla successione esatta breve $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$, e mostra che il risultato è esatto tranne che all'estremità destra, come nella @fig:abc-left-exact. Poi applica $\operatorname{Hom}(-, \mathbb{Z})$ alla stessa successione, e mostra che $\operatorname{Hom}(-, \mathbb{Z})$ non è esatto a destra.
:::

::: exercise exr:abc-split-additive {level=2}
Sia $F \colon \mathcal{A} \to \mathcal{B}$ un funtore additivo tra categorie abeliane. Dimostra che $F$ manda la successione scissa $0 \to A \xrightarrow{i_1} A \oplus C \xrightarrow{p_2} C \to 0$ in una successione esatta scissa. Deduci che $F$ manda ogni successione esatta scissa in una successione esatta scissa. Dai una successione esatta breve di gruppi abeliani che $- \otimes \mathbb{Z}/2$ non manda in una successione esatta breve.
:::

::: exercise exr:abc-prove-biproduct {level=3}
Completa la dimostrazione del @thm:abc-biproduct senza il principio di dualità. Mostra direttamente che un biprodotto $(A \oplus B, i_1, i_2, p_1, p_2)$ è un coprodotto con le inclusioni $i_1$ e $i_2$. Poi mostra che un biprodotto di $n$ oggetti nel senso della @sec:abc-additive è un prodotto e un coprodotto degli $n$ oggetti.
:::

::: exercise exr:abc-prove-five {level=3}
Dimostra il punto 2 del @thm:abc-five: se $a_2$ e $a_4$ sono epimorfismi e $a_5$ è un monomorfismo, allora $a_3$ è un epimorfismo. Parti da $u \in B_3$ e segui l'elemento attraverso $B_4$, $A_4$, $A_5$ e ritorno.
:::

::: exercise exr:abc-prove-snake {level=3}
Completa la dimostrazione del @thm:abc-snake. Dimostra l'esattezza in $\ker b$ e in $\operatorname{coker} b$. Poi dimostra che $\ker a \to \ker b$ è un monomorfismo quando $i$ è un monomorfismo, e che $\operatorname{coker} b \to \operatorname{coker} c$ è un epimorfismo quando $p'$ è un epimorfismo.
:::

::: exercise exr:abc-prove-adjoint {level=3}
Completa la dimostrazione della @prop:abc-adjoint-exact: mostra che l'aggiunto sinistro $F$ è esatto a destra. Usa il fatto che un aggiunto sinistro conserva i colimiti, e che $A \to B \to C \to 0$ è esatta esattamente quando $B \to C$ è un conucleo di $A \to B$.
:::

::: exercise exr:abc-prove-coimage {level=3}
Sia $f \colon M \to N$ un omomorfismo di $R$-moduli. Dimostra che l'coimmagine di $f$ nel senso della @sec:abc-abelian è l'applicazione quoziente $M \to M / \ker f$, e che la sua immagine è l'inclusione del sottomodulo $f(M)$, il nucleo di $N \to N / f(M)$. Dimostra che $\bar f$ è l'isomorfismo del primo teorema di isomorfismo (@thm:modh-isomorphism-theorems). Deduci dal @thm:abc-coimage-image che $\mathsf{Mod}_R$ è abeliana.
:::

::: exercise exr:abc-grothendieck {level=4 source=grothendieck1957}
Grothendieck ha classificato le categorie abeliane mediante assiomi sulle somme infinite. Una categoria abeliana soddisfa AB3 se ogni famiglia di oggetti ha un coprodotto. Soddisfa AB4 se inoltre un coprodotto di monomorfismi è un monomorfismo. Soddisfa AB5 se soddisfa AB3 e il colimite su un insieme diretto di successioni esatte brevi è esatto. Gli assiomi AB3\*, AB4\* e AB5\* sono i duali.

1. Dimostra che $\mathsf{Ab}$ soddisfa AB5, e quindi AB4 e AB3.
2. Dimostra che $\mathsf{Ab}$ soddisfa AB4\* ma non AB5\*. Per l'ultima parte, prendi il limite su $n$ delle successioni esatte brevi $0 \to p^n \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/p^n \to 0$.
3. Dimostra che la categoria dei gruppi abeliani finiti non soddisfa AB3.
:::

::: exercise exr:abc-mitchell {level=4 source=mitchell1964}
Sia $\mathcal{A}$ una categoria abeliana e $S$ un insieme di oggetti. Costruisci una sottocategoria piena piccola $\mathcal{A}_0$ che contenga $S$, sia abeliana e abbia l'oggetto nullo, i biprodotti, i nuclei e i conuclei di $\mathcal{A}$. Scegli un nucleo, un conucleo e un biprodotto per ogni morfismo e ogni coppia di oggetti, aggiungili in una quantità numerabile di giri, e prendi l'unione. Poi usa il @thm:abc-freyd-mitchell per dimostrare il @thm:abc-five in $\mathcal{A}$.
:::

::: exercise exr:abc-compute {level=2 compute=true}
Usa il tipo `Snake` del pacchetto `abelian` con entrambe le righe $0 \to \mathbb{Z}/3 \xrightarrow{3} \mathbb{Z}/9 \xrightarrow{\text{mod } 3} \mathbb{Z}/3 \to 0$. Sia ogni applicazione verticale la moltiplicazione per $k$, per $k = 1, \dots, 8$. Per ogni $k$, chiama `Sequence` per trovare gli ordini dei sei gruppi del @thm:abc-snake, e chiama `Delta` sugli elementi di $\ker c$. Spiega la tabella a mano, e trova $\delta$ per $k = 3$.
:::

::: exercise exr:abc-lean {level=2 lean=true}
In Mathlib, una categoria preadditiva è la classe `Preadditive`, e `Preadditive.sub_comp` dice `(g - h) ≫ f = g ≫ f - h ≫ f`. Mathlib scrive `g ≫ f` per $f \circ g$. Dimostra una direzione del punto 2 della @prop:abc-mono-kernel: se `g ≫ f = 0` implica `g = 0`, allora $f$ è un monomorfismo.

```lean
import Mathlib.CategoryTheory.Preadditive.Basic
open CategoryTheory

example {C : Type*} [Category C] [Preadditive C] {X Y : C} (f : X ⟶ Y)
    (h : ∀ {Z : C} (g : Z ⟶ X), g ≫ f = 0 → g = 0) : Mono f := by
  sorry
```
:::

::: lean exr:abc-lean
:::

## Parliamone

- In $\mathsf{Ab}$ il prodotto e il coprodotto di due gruppi coincidono, mentre in $\mathsf{Grp}$ sono diversi. Spiega a un amico quale parte della struttura di $\mathsf{Ab}$ li fa coincidere.
- Una categoria abeliana non ha elementi, eppure gli inseguimenti della @sec:abc-chase usano elementi. Discuti come il teorema di immersione risolva questo, e se una dimostrazione per elementi sia meno rigorosa di una dimostrazione per frecce.
- I gruppi abeliani liberi di rango finito formano una categoria additiva con nuclei e conuclei, ma non è abeliana. Che cosa non va, e che cosa ci dice questo sulla torsione?
- Il funtore $\operatorname{Hom}(\mathbb{Z}/2, -)$ perde l'esattezza all'estremità destra. Descrivi a parole quale informazione perde, e come un funtore derivato potrebbe conservarla.
- Un piccolo progetto: con il pacchetto `abelian`, elenca tutte le successioni esatte brevi $0 \to \mathbb{Z}/2 \to B \to \mathbb{Z}/4 \to 0$ con $B$ un gruppo di ordine $8$ della forma $\mathbb{Z}/n_1 \oplus \mathbb{Z}/n_2$, e decidi quali di esse si scindono.
