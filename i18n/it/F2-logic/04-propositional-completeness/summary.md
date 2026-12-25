---
title: Riepilogo
source: content/F2-logic/04-propositional-completeness/summary.md
source_hash: "790f43e7"
translator: agent
reviewed_by: ""
---

- Correttezza: se $\Gamma \vdash \varphi$, allora $\Gamma \models \varphi$ (@thm:psc-soundness). La dimostrazione è un'induzione sulle derivazioni con un'affermazione sulle ipotesi aperte. Un contromodello, cioè un'assegnazione che soddisfa $\Gamma$ ma non $\varphi$, dimostra che $\Gamma \nvdash \varphi$, e l'@alg:psc-countermodel ne cerca uno con DPLL.
- Una tavola di tre valori, con $a \to b = 1$ per $a \leq b$, mantiene il valore $1$ attraverso ogni regola tranne RAA. Quindi $p \vee \neg p$, $\neg \neg p \to p$ e la legge di Peirce non sono derivabili nella logica intuizionistica (@prop:psc-peirce-not-intuitionistic).
- $\Gamma$ è coerente quando $\Gamma \nvdash \bot$ (@def:psc-consistent). $\Gamma \nvdash \varphi$ se e solo se $\Gamma \cup \{\neg \varphi\}$ è coerente, e un insieme è coerente quando ogni suo sottoinsieme finito lo è (@prop:psc-consistent-iff). La completezza è equivalente a: ogni insieme coerente è soddisfacibile (@prop:psc-completeness-form).
- Un insieme coerente massimale contiene $\varphi$ o $\neg \varphi$ per ogni $\varphi$, e segue le tavole di verità di $\neg$, $\wedge$, $\vee$ e $\to$ (@prop:psc-maximal-properties). Il lemma di Lindenbaum ingrandisce ogni insieme coerente in uno coerente massimale, attraverso un elenco di tutte le formule (@thm:psc-lindenbaum).
- L'assegnazione $v(p) = 1$ per $p \in \Gamma^*$ rende vere esattamente le formule di $\Gamma^*$ (@lem:psc-truth-lemma). Quindi ogni insieme coerente è soddisfacibile, e $\Gamma \models \varphi$ implica $\Gamma \vdash \varphi$ (@thm:psc-completeness, @cor:psc-strong-completeness).
- Per un $\Gamma$ finito, una tavola di verità decide se $\Gamma \vdash \varphi$ (@cor:psc-decidable).
- Compattezza: un insieme di formule è soddisfacibile quando ogni suo sottoinsieme finito lo è (@thm:psc-compactness). Ciò segue dalla completezza e dalla finitezza delle derivazioni. Un problema con infinite condizioni, come l'estensione di un ordine, diventa un insieme di formule le cui parti finite si sanno risolvere.
- Lemma di König: un albero infinito di stringhe binarie ha un cammino infinito (@thm:psc-konig). L'albero delle assegnazioni parziali fornisce una seconda dimostrazione della compattezza (@thm:psc-compactness-konig). Con esso, una carta infinita ammette una colorazione con quattro colori, e un insieme di tessere tassella il piano quando tassella ogni quadrato finito (@prop:psc-tiling).
- Con il lemma di Zorn, il lemma di Lindenbaum e la completezza valgono per un qualsiasi insieme di variabili (@sec:psc-zorn).
