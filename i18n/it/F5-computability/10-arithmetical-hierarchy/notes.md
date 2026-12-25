---
title: Note
source: content/F5-computability/10-arithmetical-hierarchy/notes.md
source_hash: "126cd949"
translator: agent
reviewed_by: ""
---

## Storia

Kleene nel 1943 classificò i predicati mediante il prefisso di quantificatori davanti a un predicato ricorsivo, e dimostrò che ogni livello è più grande di quello inferiore [@kleene1943]. Mostowski lo trovò in modo indipendente [@mostowski1947]. Turing introdusse le macchine con oracolo nel 1939 [@turing1939]. Post definì i gradi e il salto nel 1948 ed enunciò il loro legame con le classi di Kleene [@post1948]. Shoenfield dimostrò il lemma del limite relativo a un oracolo nel 1959 [@shoenfield1959]. Putnam e Gold nel 1965 studiarono le congetture che cambiano idea un numero finito di volte, sotto i nomi di predicati per tentativi ed errori e ricorsione limite [@putnam1965; @gold1965]. Le notazioni ordinali di Kleene risalgono al 1938 [@kleene1938]; nel 1955 egli mostrò che gli insiemi iperaritmetici sono gli insiemi $\Delta^1_1$ [@kleene1955].

## Dove porta questo capitolo

Il Capitolo 11 studia i gradi di Turing dentro $\Sigma_1$ e il problema di Post. Il Capitolo 12 incontra un insieme $\Pi_1$ di stringhe incomprimibili. Il Capitolo 13 trasforma una definizione $\Sigma_1$ in una singola equazione polinomiale. F13 misura la forza delle teorie mediante ordinali calcolabili.

## Altri libri

[@rogers1967] tratta la gerarchia e gli insiemi iperaritmetici in modo informale. [@soare2016] dimostra la completezza di $\mathrm{Cof}$ e sviluppa i gradi di Turing. [@mathlib2026] ha la calcolabilità relativa a un oracolo come `TuringReducible`, scritto `≤ᵀ`, con `TuringReducible.refl` e `TuringReducible.trans`, e il problema dell'arresto come `ComputablePred.halting_problem`.
