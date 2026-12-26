---
title: Note
source: content/G1-topology/11-complete-baire/notes.md
source_hash: "78fc0e8d"
translator: agent
reviewed_by: ""
---

## Storia

René Baire dimostrò il suo teorema in $\mathbb{R}^n$ nella sua tesi del 1899 e lo usò per mostrare che un limite puntuale di funzioni continue è continuo nei punti di un insieme denso [@baire1899]. Nel 1924 Pavel Aleksandrov dimostrò che un sottoinsieme $G_\delta$ di uno spazio metrico completo separabile è omeomorfo a uno spazio metrico completo [@alexandroff1924cr]. Felix Hausdorff dimostrò lo stesso risultato nello stesso anno senza l'ipotesi di separabilità, con una metrica del tipo usato nel @thm:cplt-open-subset [@hausdorff1924].

André Weil definì gli spazi uniformi in un opuscolo del 1937 [@weil1937]. Prima, le successioni di Cauchy, la continuità uniforme e la completezza avevano senso solo con una metrica. Il nome «spazio polacco» rende onore ai topologi polacchi degli anni Venti e Trenta, tra cui Wacław Sierpiński e Kazimierz Kuratowski. Lech Maligranda e Małgorzata Terepeta fanno risalire il termine a Roger Godement del gruppo Bourbaki nel 1949 e il primo uso a stampa alla *Topologie générale* di Bourbaki del 1958 [@maligranda2024].

## Dove porta questo capitolo

La teoria descrittiva degli insiemi studia gli insiemi di Borel e gli insiemi analitici degli spazi polacchi, e il @thm:cplt-polish-image è il suo primo strumento: una domanda su tutti gli spazi polacchi si riduce spesso a una domanda su $\mathcal{N}$ e il suo albero [@kechris1995]. La teoria della probabilità lavora con misure su spazi polacchi, dove le distribuzioni condizionate si comportano bene. Nell'analisi funzionale dal teorema di Baire vengono il teorema dell'applicazione aperta e il teorema del grafico chiuso per gli spazi di Banach, che sono spazi metrici completi. La struttura uniforme di un gruppo topologico ne dà il completamento: così i numeri $p$-adici completano $\mathbb{Q}$ rispetto a una struttura uniforme che non è quella usuale. Il Capitolo 12 usa la convergenza uniforme sui compatti, che è la convergenza di una struttura uniforme su uno spazio di funzioni.

## Altri libri

Munkres tratta gli spazi metrici completi e il teorema di Baire nei Capitoli 7 e 8 [@munkres2000]. Engelking tratta gli spazi completamente metrizzabili nella Sezione 4.3 e gli spazi uniformi nel Capitolo 8 [@engelking1989]. Kechris apre il suo libro sulla teoria descrittiva degli insiemi con gli spazi polacchi, lo spazio $\mathcal{N}$ e i teoremi della Sezione 3 [@kechris1995]. In Mathlib la struttura uniforme è la classe `UniformSpace`, il suo filtro è `uniformity`, un filtro di Cauchy è `Cauchy` e la completezza è `CompleteSpace`. Quindi uno spazio metrico completo in Mathlib è completo rispetto alla sua struttura uniforme. Gli spazi polacchi sono `PolishSpace`, gli spazi di Baire sono `BaireSpace`, il teorema della Sezione 4 è `BaireSpace.of_t2Space_locallyCompactSpace` e il @thm:cplt-polish-image è `PolishSpace.exists_nat_nat_continuous_surjective` [@mathlib2026].
