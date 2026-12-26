---
title: Note
source: content/A3-groups/10-solvable-nilpotent/notes.md
source_hash: "1b362b0b"
translator: agent
reviewed_by: ""
---

## Storia

La parola risolubile viene dalla teoria delle equazioni. Galois collegò la soluzione di un'equazione per radicali con una proprietà di un gruppo di permutazioni delle sue radici, e i gruppi con questa proprietà furono poi chiamati risolubili. A5 racconta questa storia.

[William Burnside]{.idx} dimostrò nel 1904 che ogni gruppo di ordine $p^a q^b$ è risolubile [@burnside1904]. La sua dimostrazione usa le rappresentazioni di gruppi e i loro caratteri. Casi speciali erano stati dimostrati prima, da Burnside stesso nel 1897, da Camille Jordan nel 1898 e da [Ferdinand Georg Frobenius]{.idx} nel 1902.

[Philip Hall]{.idx} dimostrò nel 1928 che un gruppo risolubile finito di ordine $mn$ con $\gcd(m, n) = 1$ ha un sottogruppo di ordine $m$, e che due sottogruppi così sono coniugati [@hall1928]. Questi sottogruppi sono ora chiamati sottogruppi di Hall. L'@exr:solv-hall verifica la prima affermazione su un piccolo esempio e mostra che $A_5$ non la soddisfa.

Burnside congetturò che ogni gruppo semplice finito non abeliano avesse ordine pari. [Walter Feit]{.idx} e [John G. Thompson]{.idx} lo dimostrarono nel 1963, in un articolo di 255 pagine [@feitthompson1963]. È un primo passo verso la classificazione dei gruppi semplici finiti della @sec:jh-simple.

## Dove porta questo capitolo

A5 dimostra il teorema di Galois della @sec:solv-galois, e con esso il fatto che l'equazione generale di grado 5 non è risolubile per radicali. A8 sviluppa i caratteri dei gruppi finiti e dimostra il teorema di Burnside con essi. I gruppi nilpotenti tornano nello studio dei gruppi di Lie e delle algebre di Lie, dove il gruppo di Heisenberg della @sec:solv-nilpotent è un esempio centrale, con coefficienti reali al posto dei coefficienti mod $p$. Il Capitolo 12 usa i teoremi di Sylow e i risultati di questo capitolo per elencare i gruppi di ordine piccolo.

## Altri libri

[@dummitfoote2004, Sezione 6.1] tratta i gruppi nilpotenti e risolubili, con la caratterizzazione dei gruppi nilpotenti finiti tramite i loro sottogruppi di Sylow. [@rotman1995, Capitolo 5] tratta i gruppi risolubili e nilpotenti insieme alle serie normali.
