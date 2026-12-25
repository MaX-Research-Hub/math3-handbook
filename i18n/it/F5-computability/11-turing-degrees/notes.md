---
title: Note
source: content/F5-computability/11-turing-degrees/notes.md
source_hash: "56049294"
translator: agent
reviewed_by: ""
---

## Storia

Post chiese nella sua conferenza del 1944 se esiste un insieme r.e. indecidibile minore di $K$, e introdusse gli insiemi creativi, semplici e ipersemplici mentre cercava di rispondere [@post1944]. Kleene e Post definirono i gradi di Turing come struttura e costruirono gradi incomparabili minori di $\mathbf{0}'$ mediante estensioni finite nel 1954 [@kleenepost1954]. Myhill dimostrò nel 1955 che gli insiemi creativi sono $1$-completi e che gli insiemi $1$-equivalenti sono isomorfi in modo calcolabile [@myhill1955]. Muchnik nel 1956 e Friedberg nel 1957 risolsero indipendentemente il problema di Post con il metodo delle priorità [@muchnik1956; @friedberg1957]. Sacks dimostrò il teorema di spezzamento nel 1963 e il teorema di densità nel 1964 [@sacks1963; @sacks1964]. Lachlan e Yates trovarono indipendentemente le coppie minime nel 1966 [@lachlan1966; @yates1966].

## Dove porta questo capitolo

Il Capitolo 12 incontra le stringhe incomprimibili, il cui insieme è co-r.e. ma non decidibile. Il Capitolo 13 mostra che ogni insieme r.e. è l'insieme dei parametri $a$ per i quali $p(a, x_1, \dots, x_k) = 0$ ha una soluzione in numeri naturali, per un opportuno polinomio $p$. Quindi i gradi di questo capitolo compaiono nella teoria dei numeri. Il metodo del danneggiamento infinito e la struttura dei gradi r.e. appartengono al volume avanzato sulla calcolabilità.

## Altri libri

[@rogers1967] tratta in dettaglio gli m-gradi, gli insiemi creativi e i teoremi di Myhill. [@odifreddi1989] copre le riducibilità tra m e $T$. [@soare1987] e [@soare2016] sviluppano il metodo delle priorità dal danneggiamento finito fino al teorema di densità. [@mathlib2026] contiene `TuringDegree` con il suo ordine parziale `TuringDegree.instPartialOrder`, `TuringEquivalent` e `partrec_iff_forall_turingReducible`. Contiene anche `ManyOneEquiv` e `ManyOneDegree`, con il join come addizione e `ManyOneDegree.add_le`.
