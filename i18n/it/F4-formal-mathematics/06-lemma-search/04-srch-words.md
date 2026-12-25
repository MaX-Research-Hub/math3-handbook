---
title: Ricerca a parole
source: content/F4-formal-mathematics/06-lemma-search/04-srch-words.md
source_hash: "da5ac1a2"
translator: agent
reviewed_by: ""
---

Una ricerca per nome o per pattern richiede i simboli dell'enunciato. A volte conosci un teorema solo dal nome che ha in un libro, come «il teorema del valore medio di Cauchy», e non sai come Mathlib lo scrive. Allora usa la ricerca a parole.

## LeanSearch

LeanSearch è un motore di ricerca per Mathlib a parole, costruito presso l'Università di Pechino [@gao2024leansearch]. I suoi autori hanno tradotto ogni enunciato formale di Mathlib in un enunciato informale in inglese con un modello linguistico, e hanno memorizzato le coppie in un database. Una query viene prima allungata e resa più precisa, sempre con un modello linguistico, e poi confrontata con gli enunciati informali per somiglianza di significato, non di parole. Così la query «Cauchy mean value theorem» trova il lemma `exists_ratio_deriv_eq_ratio_slope`, il cui nome non contiene nessuna di queste parole. Al pin, il suo enunciato è questo:

```text
exists_ratio_deriv_eq_ratio_slope (f : ℝ → ℝ) {a b : ℝ} (hab : a < b) (hfc : ContinuousOn f (Set.Icc a b))
  (hfd : DifferentiableOn ℝ f (Set.Ioo a b)) (g : ℝ → ℝ) (hgc : ContinuousOn g (Set.Icc a b))
  (hgd : DifferentiableOn ℝ g (Set.Ioo a b)) : ∃ c ∈ Set.Ioo a b, (g b - g a) * deriv f c = (f b - f a) * deriv g c
```

A parole: se $f$ e $g$ sono continue su $[a, b]$ e derivabili su $(a, b)$, esiste un $c$ in $(a, b)$ tale che $(g(b) - g(a))\, f'(c) = (f(b) - f(a))\, g'(c)$. Questo è il teorema dei libri, in una forma senza divisione, quindi non richiede l'ipotesi $g'(c) \ne 0$.

La libreria `LeanSearchClient` della Sezione 6.3 invia una query a parole dal file:

```text
#leansearch "Cauchy mean value theorem."
```

Le risposte arrivano come righe `#check` con i nomi, in ordine di punteggio. Una ricerca a parole dà un elenco di candidati probabilmente giusti, non una dimostrazione. Controlla ogni risposta con `#check` e leggi il suo enunciato. Un modello può classificare in alto un lemma il cui enunciato è vicino alla query a parole ma che differisce in un'ipotesi.

## I servizi vengono e vanno

Un servizio web dipende da un server che qualcuno paga e mantiene. Alla data di scrittura, la pagina web di LeanSearch si apriva, ma ogni ricerca falliva con `Internal Server Error`, e il comando `#leansearch` falliva con `Could not parse response from LeanSearch server`. Un precedente motore a parole, Moogle, ha chiuso. `LeanSearchClient` ha rimosso il supporto in ottobre 2025. Un terzo servizio, LeanStateSearch, prende l'obiettivo stesso: la tattica `#search` senza parole lo invia.

Impara quindi i metodi delle Sezioni da 6.1 a 6.3, che funzionano sul tuo computer, e usa i servizi come aiuto. La documentazione e il codice sorgente, di cui parliamo tra poco, sono sempre disponibili.

## La documentazione

La documentazione di Mathlib è un sito web generato dal codice sorgente, con una pagina per ogni modulo [@mathlib2026]. La pagina elenca ogni dichiarazione con il suo enunciato e il suo docstring, nell'ordine del file. Ha una casella di ricerca per nomi, che trova un nome da qualsiasi parte di esso.

Ogni modulo inizia con una docstring che descrive il file. Ecco l'inizio del modulo del logaritmo:

```text
# Real logarithm

In this file we define `Real.log` to be the logarithm of a real number. As usual, we extend it from
its domain `(0, +∞)` to a globally defined function. We choose to do it so that `log 0 = 0` and
`log (-x) = log x`.
```

Questa è la convenzione della Sezione 6.1, nelle parole degli autori: `Real.log` ha un valore per ogni numero reale. Molti docstring di moduli hanno le intestazioni «Main definitions» e «Main statements», che elencano i nomi importanti del file. Leggili per primi.

## Il codice sorgente

Il codice sorgente di Mathlib è nel tuo progetto, in `.lake/packages/mathlib`. Una ricerca con `grep` lì trova una parola in ogni enunciato e ogni dimostrazione, con il file e la riga. Questa ricerca elenca i teoremi il cui nome contiene `log` e poi `sub_one`:

```text
$ cd .lake/packages/mathlib
$ grep -rnE "^theorem [a-z_]*log[a-z_]*sub_one" Mathlib | cut -d" " -f1-2
Mathlib/Analysis/SpecialFunctions/Log/Basic.lean:259:theorem log_lt_sub_one_of_pos
Mathlib/Analysis/SpecialFunctions/Log/Basic.lean:306:theorem log_le_sub_one_of_pos
Mathlib/RingTheory/PowerSeries/Log.lean:147:theorem subst_log_exp_sub_one
```

Il codice sorgente mostra ciò che la documentazione non mostra: la dimostrazione di ogni lemma, i commenti degli autori e i lemmi vicini. Nota che il sorgente scrive `log x`, non `Real.log x`, poiché il file è nel namespace `Real`. Una ricerca del nome completo nel sorgente non lo trova.

## Chiedere alle persone

Quando tutte le ricerche falliscono, chiedi. La comunità Lean ha un server di chat, Zulip, con un canale per la domanda «c'è codice per X?». Dai un file breve che compili, con l'enunciato e `sorry`, così che chi legge possa incollarlo nell'editor. La risposta è spesso un nome, o un motivo per cui Mathlib enuncia il fatto in un'altra forma.

::: check chk:srch-words
1. Perché una ricerca a parole può trovare un lemma il cui nome non contiene nessuna delle parole della query?
2. Il codice sorgente di Mathlib scrive `log_le_sub_one_of_pos`, e la documentazione scrive `Real.log_le_sub_one_of_pos`. Perché?
3. Indica due luoghi che aiutano quando nessun servizio web risponde.
:::
