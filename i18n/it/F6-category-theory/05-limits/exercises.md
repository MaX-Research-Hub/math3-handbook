---
title: Esercizi
source: content/F6-category-theory/05-limits/exercises.md
source_hash: "c0526e68"
translator: agent
reviewed_by: ""
---

::: exercise exr:lim-grp-terminal {level=1}
Dimostra che il gruppo banale è sia un oggetto iniziale sia un oggetto terminale di $\mathsf{Grp}$. Trova gli oggetti iniziale e terminale di $\mathsf{Ring}$ e dimostra che non sono isomorfi.
:::

::: exercise exr:lim-poset-product {level=1}
Siano $P$ e $Q$ due insiemi parzialmente ordinati. Ordina $P \times Q$ ponendo $(p, q) \le (p', q')$ quando $p \le p'$ e $q \le q'$. Dimostra che $P \times Q$ con le due proiezioni è un prodotto di $P$ e $Q$ in $\mathsf{Pos}$. È un ordine totale quando $P$ e $Q$ sono ordini totali?
:::

::: exercise exr:lim-z-equalizer {level=1}
Siano $f, g \colon \mathbb{Z} \to \mathbb{Z}$ gli omomorfismi $f(n) = 4n$ e $g(n) = 10n$. Trova il loro equalizzatore e il loro coequalizzatore in $\mathsf{Ab}$. Dimostra che l'equalizzatore di due omomorfismi $\mathbb{Z} \to \mathbb{Z}$ è sempre $\{0\}$ oppure $\mathbb{Z}$.
:::

::: exercise exr:lim-sets-two-three {level=1}
Sia $X$ un insieme con $2$ elementi e $Y$ un insieme con $3$ elementi. Scrivi un coprodotto e un prodotto di $X$ e $Y$ in $\mathsf{Set}$. Per un insieme $Z$ con $4$ elementi, conta le applicazioni $X \sqcup Y \to Z$ e le coppie di applicazioni $X \to Z$, $Y \to Z$, e spiega perché i due numeri coincidono.
:::

::: exercise exr:lim-mono-kernel-pair {level=2}
Sia $f \colon X \to Y$ un morfismo. Dimostra che $f$ è un monomorfismo esattamente quando il quadrato con $1_X$, $1_X$ su due lati e $f$, $f$ sugli altri due è un quadrato di pullback. In $\mathsf{Set}$, descrivi il pullback di $f$ rispetto a sé stesso quando $f$ non è iniettiva.
:::

::: exercise exr:lim-cring-coproduct {level=2}
Siano $A$ e $B$ anelli commutativi. Dimostra per sommi capi che $A \otimes_{\mathbb{Z}} B$, con moltiplicazione $(a \otimes b)(a' \otimes b') = a a' \otimes b b'$ e con le applicazioni $a \mapsto a \otimes 1$ e $b \mapsto 1 \otimes b$, è un coprodotto di $A$ e $B$ in $\mathsf{CRing}$. Trova il coprodotto di $\mathbb{Z}[x]$ e $\mathbb{Z}[y]$, e il coprodotto di $\mathbb{Z}/2$ e $\mathbb{Z}/3$.
:::

::: exercise exr:lim-divisibility-lattice {level=2}
Ordina $\mathbb{N} = \{0, 1, 2, \dots\}$ per divisibilità. Dimostra che questo insieme parzialmente ordinato è un reticolo completo. Trova il prodotto e il coprodotto della famiglia di tutti i numeri primi, e il prodotto e il coprodotto della famiglia vuota.
:::

::: exercise exr:lim-grp-coproduct {level=2}
Sia $U \colon \mathsf{Grp} \to \mathsf{Set}$ il funtore dimenticante e siano $\iota_1, \iota_2 \colon \mathbb{Z} \to \mathbb{Z} \ast \mathbb{Z}$ le inclusioni in un coprodotto. Dimostra che l'applicazione $U(\mathbb{Z}) \sqcup U(\mathbb{Z}) \to U(\mathbb{Z} \ast \mathbb{Z})$ data da $U(\iota_1)$ e $U(\iota_2)$ non è né iniettiva né suriettiva. Quindi $U$ non conserva i coprodotti binari.
:::

::: exercise exr:lim-wedge-pushout {level=2}
Siano $X$ e $Y$ due spazi con punti $x_0$ e $y_0$. Dimostra che la somma wedge $X \vee Y$, con la topologia quoziente da $X \sqcup Y$, è un pushout in $\mathsf{Top}$ delle applicazioni $\{\ast\} \to X$ e $\{\ast\} \to Y$ con immagini $x_0$ e $y_0$. Usa le proprietà universali dell'unione disgiunta e dello spazio quoziente.
:::

::: exercise exr:lim-colimits-construction {level=3}
Dimostra il duale del @thm:lim-products-equalizers: una categoria con tutti i coprodotti di famiglie indicizzate da insiemi e tutti i coequalizzatori è cocompleta. Scrivi i due morfismi $\coprod_{u \colon i \to j} D(i) \to \coprod_i D(i)$ e verifica la proprietà universale del loro coequalizzatore. Per $\mathsf{Set}$, confronta il risultato con la @prop:lim-set.
:::

::: exercise exr:lim-hom-colimits {level=3}
Sia $\mathcal{C}$ localmente piccola, sia $X$ un oggetto e sia $(S, s)$ un colimite di un diagramma $D \colon J \to \mathcal{C}$. Dimostra che l'applicazione $h \mapsto (h \circ s_i)_i$ è una biiezione da $\operatorname{Hom}(S, X)$ a $\lim_i \operatorname{Hom}(D(i), X)$. Deduci che $\operatorname{Hom}(-, X) \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ manda i colimiti in $\mathcal{C}$ nei limiti in $\mathsf{Set}$. Che cosa dice questo per un coequalizzatore di gruppi?
:::

::: exercise exr:lim-pushout-pasting {level=3}
Enuncia e dimostra il lemma di incollamento per i pushout, il duale della @prop:lim-pasting. Siano $A \to B$, $A \to C$ e $C \to E$ applicazioni tra spazi. Usa il lemma per dimostrare che incollare $B$ a $C$ lungo $A$, e poi incollare il risultato a $E$ lungo $C$, dà lo stesso spazio di incollare $B$ a $E$ lungo $A$.
:::

::: exercise exr:lim-filtered-groups {level=3}
Sia $J$ un insieme parzialmente ordinato piccolo e filtrante e sia $D \colon J \to \mathsf{Grp}$ un diagramma. Sia $S$ il colimite degli insiemi sottostanti, come nella @prop:lim-filtered-set.

1. Dimostra che $[i, x] \cdot [j, y] = [k, D(u)(x) \, D(v)(y)]$, per ogni $u \colon i \to k$ e $v \colon j \to k$, è una legge di gruppo ben definita su $S$.
2. Dimostra che $S$ con questa legge è un colimite di $D$ in $\mathsf{Grp}$ e che il funtore dimenticante crea i colimiti filtranti.
3. Usa il punto 2 per dimostrare che l'unione di una catena di gruppi abeliani è abeliana. Mostra con un esempio che l'unione di una catena di gruppi finiti non è necessariamente finita.
:::

::: exercise exr:lim-fields-square {level=3}
Sia $\mathbb{F}_4$ il campo con $4$ elementi. Dimostra che nella categoria dei campi non esiste un prodotto di $\mathbb{F}_4$ con sé stesso. Conta gli omomorfismi $\mathbb{F}_4 \to \mathbb{F}_4$ e confronta gli omomorfismi da $\mathbb{F}_4$ a un prodotto con le coppie di omomorfismi nei due fattori. Perché il ragionamento della @prop:lim-fields non funziona qui?
:::

::: exercise exr:lim-kan {level=4 source=kan1958}
Kan descrisse i limiti attraverso il funtore diagonale $\Delta \colon \mathcal{C} \to [J, \mathcal{C}]$, che manda $T$ nel funtore costante $\Delta T$.

1. Dimostra che $\Delta$ è un funtore e che i coni su $D$ con vertice $T$ sono le trasformazioni naturali $\Delta T \Rightarrow D$.
2. Supponiamo che ogni diagramma $D$ di forma $J$ ammetta un limite. Dimostra che $D \mapsto \lim D$ si estende a un funtore $[J, \mathcal{C}] \to \mathcal{C}$ e che la biiezione $\operatorname{Hom}(T, \lim D) \cong \operatorname{Hom}(\Delta T, D)$ è naturale in $T$ e in $D$.
3. Descrivi il funtore del punto 2 per $J$ la categoria discreta con due oggetti e per $J$ la coppia parallela, con $\mathcal{C} = \mathsf{Set}$.

Il Capitolo 6 chiama questa biiezione un'aggiunzione: il funtore limite è aggiunto destro di $\Delta$.
:::

::: exercise exr:lim-compactly-generated {level=4 source=riehl2016}
Chiama uno spazio $X$ compattamente generato quando un sottoinsieme $A \subseteq X$ è chiuso esattamente quando $u^{-1}(A)$ è chiuso per ogni applicazione continua $u \colon K \to X$ da uno spazio compatto di Hausdorff $K$. Sia $\mathsf{CG}$ la sottocategoria piena di $\mathsf{Top}$ formata da questi spazi. Per sommi capi:

1. Dimostra che un colimite in $\mathsf{Top}$ di un diagramma di spazi compattamente generati è compattamente generato, quindi $\mathsf{CG}$ è cocompleta, con i colimiti di $\mathsf{Top}$.
2. Per uno spazio $X$, sia $kX$ l'insieme $X$ con gli insiemi chiusi $A$ tali che ogni $u^{-1}(A)$ è chiuso. Dimostra che $kX$ è compattamente generato, che l'identità $kX \to X$ è continua e che ogni applicazione continua da uno spazio compattamente generato a $X$ è continua verso $kX$.
3. Deduci che $\mathsf{CG}$ è completa, con il limite di $D$ uguale a $k$ applicato al limite di $D$ in $\mathsf{Top}$.
:::

::: exercise exr:lim-coeq-compute {level=2 compute=true}
Siano $f, g \colon \{0, \dots, 4\} \to \{0, \dots, 7\}$ date dalle tabelle $f = (0, 1, 2, 3, 4)$ e $g = (1, 2, 0, 5, 6)$.

1. Trova a mano il coequalizzatore di $f$ e $g$: elenca le classi. Esegui `Coequalizer(8, f, g)` e confronta, come fa il test `TestCoequalizerFiveToEight`.
2. Siano $A = \{0, 1\}$, $B = \{0\}$ e $C = \{0, 1, 2\}$, con $f = (0, 0)$ e $g = (0, 2)$. Trova a mano il pushout di $f$ e $g$ e confronta con `Pushout(1, 3, f, g)`.
3. Modifica $g$ nel punto 1 in modo che il coequalizzatore abbia esattamente $3$ classi e verificalo con il programma.
:::

::: exercise exr:lim-lean-terminal {level=2 lean=true}
In Mathlib, `IsTerminal T` afferma che `T` è un oggetto terminale. Per `hT : IsTerminal T`, il morfismo `hT.from X : X ⟶ T` è il morfismo verso `T`, e `hT.hom_ext f g` dimostra che due morfismi `f g : X ⟶ T` sono uguali. Dimostra la @prop:lim-terminal-unique per gli oggetti terminali, usando questi due nomi:

```lean
import Mathlib.CategoryTheory.Limits.Shapes.IsTerminal
open CategoryTheory Limits

example {C : Type*} [Category C] {T T' : C} (hT : IsTerminal T) (hT' : IsTerminal T') : T ≅ T' where
  hom := sorry
  inv := sorry
  hom_inv_id := sorry
  inv_hom_id := sorry
```

Poi trova la dimostrazione in una riga con `IsTerminal.uniqueUpToIso`.
:::

::: lean exr:lim-lean-terminal
:::

## Parliamone

- Il prodotto è stato definito tre volte nei volumi precedenti: per i gruppi, per gli anelli e per gli spazi. Spiega a un amico cosa aggiunge la @def:lim-product e cosa non ci dice: non afferma che un prodotto esista, né quali siano i suoi elementi.
- Il nucleo di un omomorfismo è un equalizzatore e un gruppo quoziente è un coequalizzatore. Quali altre costruzioni di A3 e G1 sono limiti o colimiti, e di quale forma?
- Perché la categoria dei campi ha così pochi limiti, mentre la categoria degli anelli commutativi li ha tutti? Discuti cosa un campo non può fare che un anello può.
- Il funtore dimenticante $\mathsf{Top} \to \mathsf{Set}$ conserva tutti i limiti e tutti i colimiti ma non ne crea nessuno. Discuti che cosa dice questo sul fatto che uno spazio sia o no determinato dal suo insieme di punti.
- Un piccolo progetto: con il pacchetto `finlim`, trova un diagramma di insiemi finiti sulla coppia parallela il cui limite e colimite abbiano entrambi un elemento. Poi trova uno il cui limite sia vuoto e il cui colimite abbia un elemento.
