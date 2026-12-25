---
title: Note
source: content/F5-computability/09-incompleteness-theorems/notes.md
source_hash: "05838161"
translator: agent
reviewed_by: ""
---

## Storia

Gödel dimostrò il primo teorema nel 1931 per le teorie $\omega$-coerenti, usando la funzione $\beta$ e l'enunciato che nega la propria dimostrabilità, e annunciò il secondo [@godel1931]. Rosser sostituì la $\omega$-coerenza con la coerenza nel 1936 [@rosser1936]. Hilbert e Bernays diedero la prima dimostrazione completa del secondo teorema nel 1939 [@hilbertbernays1939], e Löb semplificò le loro condizioni nel 1955 per rispondere alla domanda di Henkin [@lob1955]. Kleene dedusse l'incompletezza dalla teoria delle funzioni calcolabili e dagli insiemi ricorsivamente inseparabili [@kleene1952]. Tarski, Mostowski e Robinson introdussero l'indecidibilità essenziale, la teoria finita $\mathsf{Q}$ e il metodo delle interpretazioni nel 1953 [@tarski1953]. Julia Robinson definì $\mathbb{Z}$ nel campo $\mathbb{Q}$ nel 1949 [@robinson1949], e Tarski dimostrò che la teoria del campo reale è decidibile [@tarski1951]. Tennenbaum annunciò il suo teorema in un breve annuncio del 1959 [@tennenbaum1959].

## Dove porta questo capitolo

Il Capitolo 10 conta i quantificatori davanti a una formula limitata e costruisce la gerarchia aritmetica sugli insiemi $\Sigma_1$ di questo capitolo. Il Capitolo 12 dimostra il teorema di incompletezza di Chaitin, che deduce l'incompletezza dall'informazione invece che dal problema dell'arresto. Il Capitolo 13 rafforza il @thm:ginc-ce-sigma-one: ogni insieme r.e. è definito da un'equazione polinomiale, senza quantificatori limitati. F13 dimostra la coerenza di $\mathsf{PA}$ per induzione lungo un ordinale, una dimostrazione che il secondo teorema esclude da $\mathsf{PA}$.

## Altri libri

[@smith2013] dimostra i teoremi di incompletezza in entrambi i modi, con il lemma diagonale e con la calcolabilità, e dimostra in dettaglio le condizioni di derivabilità. [@kaye1991] tratta i modelli di $\mathsf{PA}$, con il teorema di Tennenbaum per la moltiplicazione. [@mathlib2026] ha la funzione $\beta$ come `Nat.beta`, con `Nat.unbeta` e `Nat.beta_unbeta_coe`.
