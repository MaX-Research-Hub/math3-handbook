---
title: Note
source: content/P2-statistics/06-hypothesis-tests/notes.md
source_hash: "53d2c58a"
translator: agent
reviewed_by: ""
---

## Storia

I test di significatività sono più antichi della loro teoria. Nel 1710 John Arbuthnot confrontò i battesimi di maschi e femmine a Londra negli 82 anni dal 1629 al 1710. I maschi superarono le femmine in ogni anno, e Arbuthnot sostenne che il caso non potesse spiegarlo [@arbuthnot1710].

Karl Pearson pubblicò il test chi-quadrato di adattamento nel 1900, e con esso la probabilità di una deviazione almeno così grande, che chiamò «valore di P» [@pearson1900; @miller2026p]. R. A. Fisher introdusse i gradi di libertà in statistica nel 1922, in un articolo sul test chi-quadrato per le tabelle di contingenza [@fisher1922b; @miller2026d]. Il suo libro del 1925 fece del valore p uno strumento operativo. Il libro osserva che il valore per cui P = .05, cioè 1 su 20, è 1.96 o quasi 2, e che è comodo prendere questo punto come soglia [@fisher1925]. Il suo libro del 1935 apre il secondo capitolo con la signora che assaggia il tè dell'@ex:hyt-tea, e usa il termine ipotesi nulla, un'ipotesi che non viene mai dimostrata né stabilita, ma che può essere smentita [@fisher1935; @miller2026h].

Jerzy Neyman ed Egon Pearson posero una domanda diversa: tra i test con una data probabilità di rifiuto errato, quale è il migliore? I termini ipotesi alternativa e test di ipotesi provengono dal loro articolo su Biometrika del 1928 [@miller2026h]. Il loro articolo del 1933 sulle Philosophical Transactions battezzò gli errori di primo e di secondo tipo, e trovò il test migliore per un'ipotesi semplice contro un'alternativa semplice [@neyman1933]. Nello stesso anno diedero il nome alla potenza di un test, e nel 1936 alla funzione di potenza [@miller2026p]. Il risultato del @thm:hyt-neyman-pearson fu chiamato un lemma da Neyman a partire dal 1938 [@miller2026n]. Fisher leggeva un test come una misura di evidenza, mentre Neyman e Pearson lo leggevano come una regola di comportamento con tassi di errore noti. La disputa tra loro durò decenni. Erich Lehmann sostenne nel 1993 che le due visioni possono essere unite in un'unica teoria [@lehmann1993].

Samuel Karlin e Herman Rubin studiarono le famiglie con rapporto di verosimiglianza monotono nel 1956 [@karlin1956]. S. S. Wilks trovò la legge limite del rapporto di verosimiglianza per ipotesi composte nel 1938 [@wilks1938]. Sture Holm pubblicò la sua procedura sequenziale di rifiuto nel 1979, come una forma più potente della correzione di Bonferroni che ne conserva la garanzia [@holm1979]. Nel 2016 l'American Statistical Association pubblicò una dichiarazione sui valori p, con sei principi sul loro uso e sul loro abuso [@wasserstein2016].

## Dove porta questo capitolo

Il Capitolo 7 calcola la probabilità di un'ipotesi dati i dati, cosa che un valore p non è (@pit:hyt-p-not-probability). Il Capitolo 8 presenta i test dei ranghi e di permutazione, e il Capitolo 9 il bootstrap. I Capitoli 10-12 verificano i coefficienti dei modelli lineari con statistiche $t$ e $F$, che sono test del rapporto di verosimiglianza come quelli della @sec:hyt-likelihood-ratio. P7 dimostra il teorema di Wilks per più parametri, mostra che il test t bilaterale è il migliore tra i test non distorti, e controlla il tasso di scoperte false, un obiettivo più debole del tasso di errore complessivo della @sec:hyt-duality.

## Letture consigliate

La dichiarazione dell'American Statistical Association è breve, e chiunque usi i valori p dovrebbe leggerla [@wasserstein2016].

## Lean

Mathlib non contiene test statistici nella versione indicata. La funzione di ripartizione di una legge su $\mathbb R$ è `ProbabilityTheory.cdf`, che il @thm:hyt-p-uniform userebbe insieme alla trasformazione dei quantili di P1. La legge binomiale è `PMF.binomial`, la legge normale `ProbabilityTheory.gaussianReal`, e la maggiorazione dell'unione della @prop:hyt-holm è `MeasureTheory.measure_biUnion_finset_le`. Un modulo `Math3/P2/Ch06HypothesisTests.lean` definirebbe un test come una funzione misurabile a valori in $[0, 1]$ e dimostrerebbe il @thm:hyt-neyman-pearson, il @thm:hyt-karlin-rubin, il @thm:hyt-duality e la @prop:hyt-holm, e la parte 1 del @thm:hyt-wilks una volta che la legge chi-quadrato sia definita.
