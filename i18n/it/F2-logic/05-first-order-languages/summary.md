---
title: Riepilogo
source: content/F2-logic/05-first-order-languages/summary.md
source_hash: "e1c82347"
translator: agent
reviewed_by: ""
---

- Un linguaggio del primo ordine è un insieme di simboli di costante, di funzione e di relazione, dove ogni simbolo di funzione e di relazione ha un'arità (@def:fol-language). Variabili, connettivi, $\forall$, $\exists$ e $=$ sono gli stessi in ogni linguaggio.
- I termini si costruiscono a partire da variabili e simboli di costante mediante simboli di funzione, in forma polacca (@def:fol-term). Un conteggio dei pesi mostra che un termine ha un'unica lettura (@thm:fol-unique-readability).
- Le formule si costruiscono a partire dalle formule atomiche mediante i connettivi e i quantificatori (@def:fol-formula), e anch'esse hanno un'unica lettura (@prop:fol-formula-readability). Un'occorrenza di $x$ dentro una sottoformula $\forall x \, \psi$ o $\exists x \, \psi$ è legata, mentre le altre sono libere (@def:fol-free-occurrence). Un enunciato non ha occorrenze libere (@def:fol-sentence).
- Una struttura ha un universo non vuoto e un'interpretazione di ogni simbolo (@def:fol-structure). Le tavole descrivono le strutture finite, e una struttura con un solo simbolo di relazione binario è un grafo orientato.
- La ricorsione di Tarski definisce $\mathfrak{A} \models \varphi[s]$, con $s(x \mid a)$ per ogni $a$ quando incontra un quantificatore (@def:fol-satisfaction). Solo le variabili libere contano (@thm:fol-coincidence), quindi un enunciato è vero o falso in una struttura. Su una struttura finita, l'@alg:fol-eval decide la soddisfazione.
- Un modello di un insieme di enunciati soddisfa ciascuno di essi (@def:fol-model). $\Gamma \models \varphi$ quando ogni struttura e ogni assegnazione che soddisfano $\Gamma$ soddisfano $\varphi$, e una formula valida vale in ogni struttura rispetto a ogni assegnazione (@def:fol-consequence). Gli enunciati possono dire «almeno $n$ elementi» e «esattamente $n$ elementi» (@prop:fol-at-least-n).
- La sostituzione $\varphi[t/x]$ sostituisce le occorrenze libere di $x$ (@def:fol-term-substitution). Quando nessuna variabile di $t$ viene catturata (@def:fol-substitutable), $\varphi[t/x]$ dice del valore di $t$ ciò che $\varphi$ dice di $x$ (@thm:fol-substitution). Rinominare prima le variabili legate (@prop:fol-renaming) rende sicura ogni sostituzione.
- Le sottostrutture conservano le formule senza quantificatori (@prop:fol-substructure-qf), e gli isomorfismi conservano tutte le formule (@thm:fol-isomorphism-invariance). Quindi un enunciato può mostrare che due strutture non sono isomorfe, come fa la densità per $(\mathbb{Z}, <)$ e $(\mathbb{Q}, <)$.
- Ogni formula è logicamente equivalente a una formula con tutti i suoi quantificatori in testa (@thm:fol-prenex).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $c^{\mathfrak{A}}$ | l'interpretazione di un simbolo nella struttura $\mathfrak{A}$, vale anche per $f^{\mathfrak{A}}$ e $R^{\mathfrak{A}}$ | @sec:fol-structures |
| $\operatorname{FV}(\varphi)$ | l'insieme delle variabili che hanno un'occorrenza libera in una formula | @sec:fol-formulas |
| $t^{\mathfrak{A}}[s]$ | il valore di un termine in una struttura rispetto a un'assegnazione di variabili | @sec:fol-satisfaction |
| $\mathfrak{A} \models \varphi[s]$ | la struttura soddisfa la formula rispetto all'assegnazione di variabili | @sec:fol-satisfaction |
| $\Gamma \models \varphi$ | $\varphi$ è una conseguenza di $\Gamma$ nella logica del primo ordine | @sec:fol-models |
| $\varphi[t/x]$ | la formula $\varphi$ con ogni occorrenza libera di $x$ sostituita dal termine $t$ | @sec:fol-substitution |
| $\mathfrak{A} \cong \mathfrak{B}$ | le strutture sono isomorfe | @sec:fol-isomorphism |
