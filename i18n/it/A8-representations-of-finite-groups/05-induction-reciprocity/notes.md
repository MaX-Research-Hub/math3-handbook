---
title: Note
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/notes.md
source_hash: "1900a6e2"
translator: agent
reviewed_by: ""
---

## Storia

Frobenius definì i caratteri indotti nel 1898 mediante la formula della @def:indr-induced-character, e dimostrò la legge di reciprocità, il @thm:indr-frobenius-reciprocity, nello stesso articolo [@frobenius1898]. Il libro di Burnside del 1911 usò i caratteri di permutazione per studiare i gruppi doppiamente transitivi [@burnside1911]. Artin dimostrò il @thm:indr-artin nel 1931 e lo usò per scrivere una potenza di ciascuna delle sue serie L come prodotto di potenze intere di serie L di caratteri lineari [@artin1931b]. Brauer dimostrò il @thm:indr-brauer nel 1947 e dedusse che queste serie L sono meromorfe in tutto il piano [@brauer1947].

## Dove porta questo capitolo

Il Capitolo 6 calcola $\operatorname{Res}\operatorname{Ind}\psi$ con le classi laterali doppie, che è la teoria di Mackey, e dà un criterio per decidere se $\operatorname{Ind}\psi$ è irriducibile. Il Capitolo 7 usa i caratteri indotti per dimostrare il teorema di Frobenius sui gruppi che possiedono un sottogruppo che interseca ciascuno dei suoi altri coniugati solo nell'identità. Il Capitolo 8 costruisce i caratteri dei gruppi simmetrici a partire dai caratteri di permutazione, indotti da prodotti di gruppi simmetrici più piccoli.

In Mathlib [@mathlib2026], la rappresentazione indotta è `Representation.ind`, con il funtore `Rep.indFunctor` e la restrizione `Rep.resFunctor`. La forma del @thm:indr-frobenius-reciprocity con i moduli è `Rep.indResHomEquiv` e `Rep.indResAdjunction`. Il modello funzionale della Sezione 5.7 è la coinduzione, e `Rep.indCoindIso` e `Rep.coindResAdjunction` danno la seconda aggiunzione. La multi-transitività è `MulAction.IsMultiplyPretransitive`, e il carattere di un prodotto tensoriale è `Representation.char_tensor`. Il @thm:indr-induced-character, il @thm:indr-doubly-transitive, il @thm:indr-artin e il @thm:indr-brauer non sono ancora in Mathlib.

## Altri libri

[@serre1977, Capitoli 7, 9 e 10] dimostra la formula per i caratteri indotti, la legge di reciprocità ed entrambi i teoremi di induzione in forma completa. [@fultonharris1991, Lezione 3] induce rappresentazioni con molti piccoli esempi. [@jamesliebeck2001, Capitoli 20, 21 e 29] calcola con calma i caratteri indotti e costruisce tabelle con essi. [@isaacs1976, Capitoli 5 e 8] tratta l'induzione, i caratteri di permutazione e il teorema di Brauer con coefficienti più generali.
