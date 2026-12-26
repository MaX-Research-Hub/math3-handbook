---
title: Note
source: content/N6-measure/02-sigma-algebras/notes.md
source_hash: "9446e752"
translator: agent
reviewed_by: ""
---

## Storia

Émile Borel fu il primo a chiedere che una misura fosse numerabilmente additiva. Nelle sue lezioni del 1898 misura gli insiemi di $[0, 1]$ che si ottengono dagli intervalli mediante unioni numerabili di insiemi disgiunti e mediante differenze [@borel1898]. A ognuno assegna la somma o la differenza delle misure. Questi sono gli insiemi di Borel della @sec:salg-generated, e l'@exr:salg-borel-1898 mostra che le sue due operazioni li raggiungono già tutti. Borel non dimostrò del tutto che il valore di un insieme non dipende da come fu costruito. Ci riuscì la misura esterna di Lebesgue nel 1902, e il Capitolo 3 segue la sua strada.

Maurice Fréchet compì il passo dalla retta a un insieme qualsiasi nel 1915 [@frechet1915]. Considerò una famiglia di sottoinsiemi di un insieme astratto chiusa per unioni numerabili e differenze, una funzione d'insieme numerabilmente additiva su di essa, e l'integrale rispetto a una funzione di questo tipo. Con questo articolo una misura non è più legata alla lunghezza. Andrey Kolmogorov basò la probabilità sulle stesse nozioni nel 1933: una probabilità è una misura di massa totale $1$ su una σ-algebra di eventi, e una variabile casuale è una funzione misurabile [@kolmogorov1933].

Il teorema π-λ ha due fonti. Wacław Sierpiński dimostrò nel 1928 un teorema generale sulle famiglie di insiemi chiuse per determinate operazioni [@sierpinski1928], che contiene già il ragionamento del @thm:salg-pi-lambda. Eugene Dynkin fece del teorema uno strumento standard della probabilità nel suo libro sui processi di Markov [@dynkin1961], e le famiglie della @def:salg-dynkin portano il suo nome. Il teorema della classe monotona dell'@exr:salg-monotone-class è una forma più antica della stessa idea.

## Dove porta

Il Capitolo 3 costruisce la misura di Lebesgue su $\mathcal{B}(\mathbb{R})$ e sul suo completamento, e con essa le misure delle funzioni crescenti, la cui unicità è il @cor:salg-line. Il Capitolo 4 definisce le funzioni misurabili, e il fatto che $\sigma(\mathcal{C})$ è la più piccola σ-algebra che contiene $\mathcal{C}$ riduce la verifica della misurabilità ai generatori. Il Capitolo 7 costruisce il prodotto di due misure e usa il teorema π-λ per mostrare che è unico. Il Capitolo 12 mostra che una misura di Radon è determinata dagli integrali delle funzioni continue. In probabilità, P3 costruisce i valori attesi condizionati e le σ-algebre indipendenti con gli stessi strumenti.

## Altri libri

Il libro di Billingsley sviluppa il materiale di questo capitolo per la probabilità, con π-sistemi e sistemi di Dynkin fin dal primo capitolo [@billingsley1995, Capitolo 1]. Il libro di Folland dimostra il teorema π-λ nella forma del teorema della classe monotona e dà le misure di Borel sulla retta tramite le funzioni di ripartizione [@folland1999, Capitolo 1]. In Mathlib una σ-algebra su un tipo è la classe `MeasurableSpace`, i suoi elementi soddisfano `MeasurableSet`, la σ-algebra generata è `MeasurableSpace.generateFrom`, e la σ-algebra di Borel è `borel`. Le misure sono `MeasureTheory.Measure`, con `Measure.count` e `Measure.dirac`. Le famiglie della @sec:salg-pi-lambda sono `IsPiSystem` e `MeasurableSpace.DynkinSystem`, il teorema π-λ è `MeasurableSpace.induction_on_inter`, e il @thm:salg-uniqueness è `MeasureTheory.ext_of_generate_finite` [@mathlib2026].
