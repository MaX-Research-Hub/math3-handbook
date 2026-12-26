---
title: Note
source: content/N2-multivariable-calculus/14-surfaces/notes.md
source_hash: "ada923e0"
translator: agent
reviewed_by: ""
---

## Storia

Archimede trovò l'area della sfera nel *Trattato sulla sfera e il cilindro*, nel III secolo a.C. [@heath1897]. È quattro volte l'area di un cerchio massimo e coincide con l'area della superficie laterale del cilindro circoscritto alla sfera. L'@exr:surf-hat-box fornisce una dimostrazione con gli integrali di questo capitolo.

La definizione di area tramite poliedri inscritti compare nel corso di analisi di Serret del 1868 [@serret1868]. Intorno al 1880 Hermann Amandus Schwarz scoprì che la definizione non funziona, con le lanterne della @sec:surf-area, e le descrisse in una lettera ad Angelo Genocchi. Giuseppe Peano, allora studente di Genocchi, trovò lo stesso esempio in modo indipendente nel 1882 [@kennedy1980]. Charles Hermite, che aveva insegnato la definizione di Serret, inserì l'esempio nella seconda edizione delle sue lezioni nel 1883. Schwarz pubblicò il proprio resoconto nelle sue opere raccolte nel 1890 [@schwarz1890]. L'esempio portò a cercare una definizione di area per le superfici soltanto continue, che non fu completata prima del XX secolo.

Il nastro con una sola faccia porta il nome di August Ferdinand Möbius, che lo descrisse in una memoria sul volume dei poliedri, pubblicata nel 1865 [@mobius1865]. Johann Benedict Listing lo trovò circa nello stesso periodo, nel 1858, e lo pubblicò per primo, nel 1862 [@listing1862].

## Dove porta

Il Capitolo 15 usa l'integrale di flusso nei due grandi teoremi del calcolo vettoriale. Il teorema di Stokes afferma che il flusso del rotore di un campo attraverso una superficie è uguale all'integrale di linea del campo lungo il bordo della superficie. Il teorema di Gauss afferma che il flusso uscente da una superficie chiusa è uguale all'integrale triplo della divergenza sul solido contenuto in essa. Questo teorema spiega i numeri 3 e $4\pi$ dell'@ex:surf-cube-flux e dell'@ex:surf-inverse-square. Il Capitolo 16 scrive l'integrando $\mathbf{F}(\mathbf{r}) \cdot (\mathbf{r}_u \times \mathbf{r}_v) \, du \, dv$ come pullback di una 2-forma differenziale, e la regola dei segni del @thm:flux-reparametrization diventa una proprietà delle forme. Le superfici orientabili e il nastro di Möbius ritornano in topologia, e l'area di una superficie ritorna nella teoria della misura come misura di Hausdorff bidimensionale.

## Altri libri

[@spivak1965, Capitolo 5] definisce le varietà in $\mathbb{R}^n$, le loro orientazioni e l'elemento di volume, che comprende l'area di una superficie di questo capitolo. [@hubbard2015, Capitolo 5] definisce il volume di una varietà tramite parametrizzazioni e dimostra che non dipende dalla parametrizzazione. In Mathlib il prodotto vettoriale è `crossProduct` con notazione `⨯₃`, e i fatti della @prop:cross-orthogonal sono `dot_self_cross` e `cross_dot_cross` [@mathlib2026]. Mathlib ha la misura di Hausdorff, ma non ha ancora l'integrale di superficie su una superficie parametrizzata.
