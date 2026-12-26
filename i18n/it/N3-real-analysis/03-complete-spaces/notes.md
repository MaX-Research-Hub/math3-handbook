---
title: Note
source: content/N3-real-analysis/03-complete-spaces/notes.md
source_hash: "96a6a1cd"
translator: agent
reviewed_by: ""
---

## Storia

La condizione sui termini di una successione è più antica degli spazi metrici. Augustin-Louis Cauchy la enunciò nel suo corso del 1821 [@cauchy1821], per le somme parziali di una serie: la serie converge quando le somme dei suoi blocchi di termini diventano piccole quanto si vuole. Egli la prese come evidente. Senza una definizione dei numeri reali non poteva dimostrare che una successione di questo tipo ha un limite, e fu proprio questa lacuna che le costruzioni dei cinquant'anni successivi colmarono.

Charles Méray la colmò per primo, in un articolo del 1869 [@meray1869]. Prese le successioni di numeri razionali che soddisfano la condizione di Cauchy come nuovi numeri, e chiamò uguali due di essi quando la loro differenza tende a $0$. Georg Cantor diede la stessa costruzione nel 1872, nell'articolo sulle serie trigonometriche che introdusse anche il nome «punti limite» [@cantor1872]. Cantor chiamò queste successioni successioni fondamentali. Formò anche successioni fondamentali dei nuovi numeri e osservò che non producono nulla di nuovo, così che il processo si arresta dopo un solo passo, come nella @sec:cmpl-reals-padics. Nello stesso anno Richard Dedekind costruì i numeri reali a partire dai tagli [@dedekind1872], e N1 segue il suo metodo.

Felix Hausdorff trasferì la costruzione dai numeri agli spazi nel suo libro del 1914 [@hausdorff1914]. Chiamò uno spazio metrico completo quando ciascuna delle sue successioni fondamentali converge, e costruì il completamento di uno spazio metrico a partire da classi di queste successioni, con il metodo della @sec:cmpl-completion. Stefan Banach fece degli spazi normati completi l'ambiente della sua tesi del 1922 [@banach1922], dove dimostrò anche il teorema delle contrazioni del Capitolo 8. Kazimierz Kuratowski nel 1935 immerse in modo isometrico ogni spazio metrico nello spazio delle sue funzioni limitate [@kuratowski1935]. Ciò dà il completamento senza classi di successioni, come nell'@exr:cmpl-kuratowski-embedding.

I numeri $p$-adici provengono dalla teoria dei numeri e non dall'analisi. Kurt Hensel li introdusse nel 1897 [@hensel1897], come sviluppi di numeri in potenze di un primo, per analogia con le serie di potenze di una funzione attorno a un punto. Trovò le radici dei polinomi in essi cifra per cifra, con il metodo dell'@alg:cmpl-hensel. La visione di $\mathbb{Q}_p$ come completamento di $\mathbb{Q}$ rispetto alla distanza $p$-adica venne dopo, ed è ormai la definizione iniziale abituale [@gouvea1997].

## Dove porta

Il Capitolo 4 mostra che uno spazio metrico è compatto esattamente quando è completo e per ogni $\varepsilon$ ha un ricoprimento finito con palle di raggio $\varepsilon$, quindi la completezza è metà della compattezza. Il Capitolo 7 chiama spazio di Banach uno spazio normato completo, e ritrova tra questi gli spazi $\ell^1$, $\ell^2$, $\ell^\infty$ e $C[a, b]$ di questo capitolo. Il Capitolo 8 dimostra che una contrazione di uno spazio metrico completo ha esattamente un punto fisso, e lo usa per equazioni ed equazioni differenziali. Il Capitolo 9 dimostra il teorema di Baire per gli spazi metrici completi, con le palle incapsulate del @thm:cmpl-cantor-intersection. Il Capitolo 13 ritorna alla @prop:cmpl-l1-incomplete con le funzioni a gradini, e afferma che lo spazio $L^1$ dell'integrale di Lebesgue è il loro completamento. I numeri $p$-adici ritornano sullo scaffale T, nei volumi sui campi numerici e sui campi locali, dove il metodo di Hensel è uno strumento iniziale.

## Altri libri

[@rudin1976, Capitolo 3] definisce gli spazi metrici completi con le successioni di Cauchy, e rimanda il completamento a un esercizio. [@pugh2015, Capitolo 2] costruisce il completamento con le classi di successioni di Cauchy, e anche con l'immersione nelle funzioni limitate. [@tao2016b, Capitolo 1] dimostra i risultati sui sottospazi completi con cura e tratta il completamento nei suoi esercizi. [@searcoid2006] dedica un intero capitolo alla completezza, con molti esempi di spazi completi e incompleti. [@gouvea1997] costruisce $\mathbb{Q}_p$ come completamento e dimostra il lemma di Hensel, a un livello vicino a questo capitolo. [@koblitz1984, Capitolo 1] tratta gli stessi argomenti più in fretta e prosegue con l'analisi $p$-adica. Mathlib enuncia la completezza con `CauchySeq`, `CompleteSpace` e `IsComplete`, costruisce il completamento come `UniformSpace.Completion`, e definisce `Padic` come il completamento dei razionali rispetto alla norma $p$-adica, con `PadicInt` per gli interi $p$-adici [@mathlib2026].
