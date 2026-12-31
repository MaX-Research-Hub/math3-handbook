---
title: "Collegamento: moduli e lemma del serpente"
source: content/G5-algebraic-topology/07-exact-sequences-excision/07-exc-link-a6.md
source_hash: "e2061e18"
translator: agent
reviewed_by: ""
---

A6 dimostra la successione esatta lunga per complessi di moduli a partire da un unico lemma su un diagramma. Questa sezione confronta quella dimostrazione con il diagramma della Sezione 7.2. I capitoli successivi non la usano.

## Il lemma del serpente e la successione esatta lunga {#sec:exc-link-snake link=A6}

Il lemma del serpente (@thm:exsq-snake) prende un morfismo tra due righe esatte di tre moduli e unisce i nuclei e i conuclei dei morfismi verticali in un'unica successione esatta di sei termini. Il nuovo morfismo $\delta \colon \ker c \to \operatorname{coker} a$ è costruito con gli stessi quattro passi del morfismo $\partial$ dell'@eq:exc-connecting: sollevare, scendere, tornare indietro e prendere la classe.

A6 ricava poi la successione esatta lunga da una successione esatta breve $0 \to A \to B \to C \to 0$ di complessi di moduli (@thm:exsq-long-exact). In grado $k$ applica il lemma del serpente alle righe
$$ A_k / \operatorname{im} \partial \to B_k / \operatorname{im} \partial \to C_k / \operatorname{im} \partial \to 0 , \qquad 0 \to Z_{k-1}(A) \to Z_{k-1}(B) \to Z_{k-1}(C) , $$
con i morfismi indotti da $\partial$ come morfismi verticali. I nuclei di questi morfismi sono i gruppi $H_k$, e i conuclei sono i gruppi $H_{k-1}$. Quindi i sei termini del serpente sono due blocchi della successione esatta lunga, e $\delta$ è l'omomorfismo di connessione. Per $R = \mathbb{Z}$ i moduli sono gruppi abeliani, e questo è il @thm:exc-long-exact. Le due dimostrazioni verificano le stesse uguaglianze. A6 racchiude il diagramma in un unico lemma, mentre la Sezione 7.2 lo svolge sui complessi.

La forma di A6 serve qui a due cose. Primo, in questo capitolo abbiamo usato solo la struttura di modulo delle catene. Le catene singolari con coefficienti in un anello $R$, i moduli liberi su $R$ generati dai simplessi singolari, hanno omologia $H_n(X; R)$. Le successioni esatte lunghe, l'escissione e la successione di Mayer-Vietoris valgono anche per loro con le stesse dimostrazioni. Con $R = \mathbb{Q}$ queste sono gli spazi vettoriali dell'@eq:exc-mv-ranks. Secondo, il lemma del serpente dà direttamente il lemma dei cinque breve, per un morfismo tra due successioni esatte brevi. Il lemma dei cinque completo richiede una riduzione a quel caso. Il lemma del serpente è anche la forma usata in Mathlib. Lì il lemma del serpente è `ShortComplex.SnakeInput.snake_lemma`, e la successione esatta lunga è costruita da esso in `HomologicalComplex.HomologySequence`.
