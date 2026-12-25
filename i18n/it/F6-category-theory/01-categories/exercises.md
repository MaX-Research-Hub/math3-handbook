---
title: Esercizi
source: content/F6-category-theory/01-categories/exercises.md
source_hash: "cb038bf6"
translator: agent
reviewed_by: ""
---

::: exercise exr:cat-divisors-of-6 {level=1}
Sia $P = \{1, 2, 3, 6\}$, ordinato per divisibilità. Elenca i morfismi della categoria di $P$ e scrivi la sua tabella di composizione per le coppie che non sono identità. Quale quadrato nel suo disegno commuta, e perché deve commutare?
:::

::: exercise exr:cat-n-plus-isos {level=1}
Trova gli isomorfismi di $\mathsf{B}(\mathbb{N}, +)$, di $\mathsf{B}(\mathbb{Z}, +)$ e di $\mathsf{B}(\mathbb{Z}, \cdot)$. Quali delle tre categorie sono gruppoidi?
:::

::: exercise exr:cat-two-objects {level=1}
Descrivi tutte le categorie con due oggetti $a$ e $b$ e nessun morfismo da $a$ a $b$ o da $b$ ad $a$. Quali di esse sono gruppoidi? Quale di esse ha esattamente due morfismi?
:::

::: exercise exr:cat-opposite-poset {level=1}
Sia $(P, \le)$ un insieme parzialmente ordinato. Dimostra che l'opposta della categoria di $P$ è la categoria dell'ordine inverso $\ge$ su $P$. Qual è l'opposta di $\mathsf{2}$?
:::

::: exercise exr:cat-one-sided-identity {level=1}
Sia $X$ un oggetto di una categoria e sia $e \colon X \to X$ tale che $e \circ f = f$ per ogni morfismo $f$ con destinazione $X$. Dimostra che $e = 1_X$. Ti serve solo una delle due leggi di identità per $e$.
:::

::: exercise exr:cat-left-right-inverse {level=1}
Sia $f \colon X \to Y$ e siano $g, h \colon Y \to X$ tali che $g \circ f = 1_X$ e $f \circ h = 1_Y$. Dimostra che $g = h$ e deduci che $f$ è un isomorfismo.
:::

::: exercise exr:cat-mono-ring {level=2}
Dimostra che un omomorfismo di anelli è un monomorfismo di $\mathsf{Ring}$ esattamente quando è iniettivo. Scrivi il ruolo dell'anello $\mathbb{Z}[t]$ e indica quale proprietà di $\mathbb{Z}[t]$ usa la dimostrazione.
:::

::: exercise exr:cat-epi-set {level=2}
Dimostra che una funzione è un epimorfismo di $\mathsf{Set}$ esattamente quando è suriettiva. Poi mostra che vale lo stesso in $\mathsf{FinSet}$ e spiega perché la dimostrazione funziona ancora lì.
:::

::: exercise exr:cat-gaussian {level=2}
Dimostra che un omomorfismo di anelli suriettivo è un epimorfismo di $\mathsf{Ring}$. Poi mostra che l'inclusione $\mathbb{Z} \to \mathbb{Z}[i]$ non è un epimorfismo di $\mathsf{Ring}$ e confronta con il @thm:cat-epi-ring.
:::

::: exercise exr:cat-split-ab {level=2}
1. Dimostra che ogni epimorfismo di $\mathsf{Vect}_K$ è scisso.
2. Dimostra che l'inclusione $\mathbb{Z} \to \mathbb{Q}$ è un monomorfismo di $\mathsf{Ab}$ che non è scisso.
3. Trova un epimorfismo di $\mathsf{Ab}$ che non è scisso.
:::

::: exercise exr:cat-fields-initial {level=2}
Un oggetto $I$ di una categoria è *iniziale* quando esiste esattamente un morfismo da $I$ a ogni oggetto. Dimostra che $\mathbb{Z}$ è iniziale in $\mathsf{Ring}$. Poi mostra che la categoria dei campi e degli omomorfismi di anelli non ha oggetto iniziale. (Suggerimento: un omomorfismo di campi rispetta la caratteristica.) Trova un oggetto iniziale della categoria dei campi di caratteristica $p$.
:::

::: exercise exr:cat-monoids-three {level=2 compute=true}
Trova a mano tutti i monoidi con tre elementi a meno di isomorfismo, cioè le categorie con un oggetto e tre morfismi. Usa gli elementi $1$, $a$ e $b$ e ordina i casi secondo il sottogruppo degli elementi invertibili. Confronta il tuo elenco con i $7$ monoidi che `fincat.Monoids(3)` trova. Poi esegui `fincat.Monoids(4)` e conta i monoidi di ordine $4$.
:::

::: exercise exr:cat-lean-iso-mono {level=2 lean=true}
In Mathlib il composto di `g : Z ⟶ X` e `f : X ⟶ Y` si scrive `g ≫ f`, prima `g` e poi `f`. Dimostra che un isomorfismo si può cancellare:

```lean
import Mathlib.CategoryTheory.Iso
open CategoryTheory

example {C : Type*} [Category C] {X Y Z : C} (f : X ⟶ Y) [IsIso f] (g h : Z ⟶ X)
    (w : g ≫ f = h ≫ f) : g = h := by
  sorry
```

Quale delle due leggi di cancellazione della @def:cat-mono-epi dà questo enunciato, nella notazione $g \circ f$ del libro?
:::

::: lean exr:cat-lean-iso-mono
:::

::: exercise exr:cat-mono-divisible {level=3}
1. Scrivi per esteso la dimostrazione del @thm:cat-mono-concrete per $\mathsf{Grp}$ e per $\mathsf{Top}$.
2. Un gruppo abeliano $D$ è *divisibile* quando per ogni $d \in D$ e ogni intero $n \ge 1$ esiste $x \in D$ tale che $nx = d$. Dimostra che $\mathbb{Q}$ e $\mathbb{Q}/\mathbb{Z}$ sono divisibili, e che l'immagine di un gruppo divisibile tramite un omomorfismo è divisibile.
3. Nella sottocategoria piena di $\mathsf{Ab}$ dei gruppi divisibili, mostra che l'applicazione quoziente $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ è un monomorfismo. Quindi un monomorfismo non è necessariamente iniettivo, e il punto 1 non vale in questa categoria.
:::

::: exercise exr:cat-epi-dense {level=3}
Dimostra il viceversa della @prop:cat-epi-hausdorff: un epimorfismo $e \colon X \to Y$ di $\mathsf{Haus}$ ha immagine densa. (Suggerimento: sia $C$ la chiusura di $e(X)$. Incolla due copie di $Y$ lungo $C$, mostra che il risultato $Z$ è di Hausdorff e confronta le due inclusioni $Y \to Z$.)
:::

::: exercise exr:cat-localization {level=3}
Sia $R$ un dominio d'integrità e $S$ un insieme moltiplicativo con $0 \notin S$ (@def:idom-ring-of-fractions). Dimostra che l'applicazione $R \to S^{-1}R$, $a \mapsto a/1$, è un monomorfismo e un epimorfismo di $\mathsf{CRing}$. Quando è un isomorfismo?
:::

::: exercise exr:cat-slice-iso {level=3}
Sia $X$ un insieme.

1. Dimostra che un morfismo $f$ di $\mathsf{Set}/X$ da $p \colon A \to X$ a $q \colon B \to X$ è un isomorfismo di $\mathsf{Set}/X$ esattamente quando $f$ è una biiezione.
2. Deduci che $p$ e $q$ sono oggetti isomorfi di $\mathsf{Set}/X$ esattamente quando le fibre $p^{-1}(x)$ e $q^{-1}(x)$ hanno la stessa cardinalità per ogni $x \in X$.
3. Quante classi di oggetti isomorfi ha la sottocategoria piena di $\mathsf{Set}/\{0, 1\}$ i cui oggetti sono le applicazioni da insiemi con al massimo $3$ elementi?
:::

::: exercise exr:cat-linderholm {level=4 source=linderholm1970}
Questo esercizio illustra il @thm:cat-epi-grp.

1. Sia $H = S_3$ e $K = A_3$. Elenca l'insieme $X$ della dimostrazione e scrivi $g_1(h)$ e $g_2(h)$ come permutazioni di $X$ per $h = (1\,2)$. Verifica che $g_1$ e $g_2$ coincidono su $A_3$.
2. Dimostra che in $\mathsf{Ab}$ un epimorfismo è suriettivo con una dimostrazione più breve: confronta l'applicazione quoziente $H \to H/K$ con l'applicazione nulla. Perché questa dimostrazione non funziona in $\mathsf{Grp}$?
3. Dimostra che la dimostrazione del @thm:cat-epi-grp funziona anche nella sottocategoria piena dei gruppi finiti.
:::

::: exercise exr:cat-freyd-outline {level=4 source=freyd1970}
Sia $\mathsf{hTop}_*$ la categoria i cui oggetti sono spazi puntati e i cui morfismi sono classi di applicazioni puntate a meno di omotopia (@def:fsp-homotopy). Chiama una categoria *concreta* quando esiste un modo di assegnare a ogni oggetto un insieme e a ogni morfismo una funzione. Questa assegnazione deve rispettare la composizione e le identità, e deve mandare morfismi diversi con gli stessi estremi in funzioni diverse. Il Capitolo 2 lo rende preciso. Freyd dimostrò che $\mathsf{hTop}_*$ non è concreta [@freyd1970].

1. Spiega perché $\mathsf{Set}$, $\mathsf{Grp}$ e ogni categoria dell'@ex:cat-concrete sono concrete.
2. Dimostra che ogni categoria piccola è concreta, mandando $X$ all'insieme di tutti i morfismi con destinazione $X$.
3. Scorri l'articolo di Freyd. Enuncia la proprietà dei morfismi che una categoria concreta ha e $\mathsf{hTop}_*$ non ha.
:::

## Parliamone

- In $\mathsf{B}(\mathbb{Z}/3)$ gli elementi del gruppo sono diventati frecce e l'oggetto non porta informazione. Discuti con un amico se $\mathsf{B}(\mathbb{Z}/3)$ e il gruppo $\mathbb{Z}/3$ sono la stessa cosa, e che cosa conterebbe come risposta.
- L'inclusione $\mathbb{Z} \to \mathbb{Q}$ è un epimorfismo di anelli. «Epimorfismo» è un nome sbagliato per questa nozione, o l'esempio dice qualcosa di vero sugli anelli? Usa la formula $f(m/n) = f(m) f(n)^{-1}$ nella discussione.
- La dualità dimostra due teoremi al prezzo di uno. Trova un teorema di A3 o G1 il cui duale è vero, e uno il cui duale è falso, e spiega la differenza.
- Insegna la categoria dei divisori di $12$ a qualcuno che conosce la divisibilità ma non le categorie. Fagli disegnare il diagramma di Hasse, poi chiedigli di contare tutte le frecce, le identità e i composti, prima di mostrargli la @fig:cat-divisors.
- Un piccolo progetto: con il pacchetto `fincat`, costruisci la categoria dei divisori di $n$ per ogni $n \le 200$ e confronta il suo numero di morfismi con $\sum_{e \mid n} d(e)$, dove $d(e)$ è il numero di divisori di $e$. Poi trova una formula per questo numero in termini degli esponenti nella fattorizzazione prima di $n$.
