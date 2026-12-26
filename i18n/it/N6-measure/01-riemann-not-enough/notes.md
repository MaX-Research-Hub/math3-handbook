---
title: Note
source: content/N6-measure/01-riemann-not-enough/notes.md
source_hash: "7d2bda30"
translator: agent
reviewed_by: ""
---

## Storia

L'integrale di Riemann apparve nel 1867, nella tesi di Riemann sulle serie trigonometriche [@riemann1867]. I suoi limiti emersero nel giro di pochi anni. Henry Smith costruì nel 1875 un insieme raro di lunghezza positiva [@smith1875], l'insieme di Cantor «grasso» della @fig:riem-volterra. Vito Volterra usò un insieme di questo tipo nel 1881 per una funzione con derivata limitata non integrabile secondo Riemann [@volterra1881]. Thomas Hawkins ricostruisce come questi esempi, la teoria delle serie trigonometriche e lo studio del contenuto portarono alla misura [@hawkins1970].

Henri Lebesgue definì la sua misura e il suo integrale nella tesi del 1902 [@lebesgue1902]. Enunciò il problema della misura nella forma dell'@exr:riem-lebesgue-problem e lo risolse per gli insiemi misurabili, lasciando aperta la questione se ogni insieme sia misurabile. Le sue lezioni del 1904 spiegano l'integrale con le fette dell'immagine, come nella @fig:riem-opening, e danno la soluzione del problema di Volterra [@lebesgue1904]. Giuseppe Vitali rispose alla questione aperta nel 1905 con l'insieme della @sec:riem-vitali [@vitali1905].

Felix Hausdorff scoprì nel 1914 che la sfera privata di un insieme numerabile è paradossale rispetto alle rotazioni [@hausdorff1914]. Stefan Banach dimostrò nel 1923 che la retta e il piano ammettono misure invarianti finitamente additive su tutti i sottoinsiemi [@banach1923], e con Alfred Tarski dimostrò nel 1924 il paradosso del @thm:riem-banach-tarski [@banachtarski1924].

## Altri libri

[@tao2011, Capitolo 1] parte dal contenuto di Jordan, come fanno N2 e N3, e mostra con l'insieme di Vitali perché la misura di Lebesgue non può essere definita su tutti gli insiemi. [@tomkowiczwagon2016] tratta esaurientemente le decomposizioni paradossali. In Mathlib, la misura di Lebesgue su $\mathbb{R}$ è `MeasureTheory.volume`, gli insiemi numerabili sono di misura nulla tramite `Set.Countable.measure_zero`, e l'invarianza per traslazioni è la classe `MeasureTheory.Measure.IsAddLeftInvariant` [@mathlib2026].
