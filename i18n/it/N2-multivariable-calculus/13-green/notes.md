---
title: Note
source: content/N2-multivariable-calculus/13-green/notes.md
source_hash: "5466531d"
translator: agent
reviewed_by: ""
---

## Storia

Il teorema di questo capitolo porta il nome di George Green, ma il suo saggio del 1828 non lo contiene [@green1828]. Green dimostrò un'identità nello spazio per due funzioni $u$ e $v$ e i loro laplaciani, la forma spaziale dell'@exr:green-identities, e la usò per studiare i potenziali elettrici e magnetici. Il saggio fu stampato privatamente a Nottingham e rimase quasi sconosciuto fino al 1845, quando William Thomson lo trovò. Il teorema nel piano compare per la prima volta in una breve nota di Cauchy del 1846, senza dimostrazione, come strumento per il suo teorema sugli integrali di funzioni complesse attorno a curve chiuse [@cauchy1846]. Riemann lo dimostrò nella sua tesi di dottorato del 1851, con il metodo di questo capitolo: integrò lungo rette parallele a un asse usando il teorema fondamentale del calcolo [@riemann1851]. Katz racconta questa storia e la storia dei teoremi di Gauss e Stokes del Capitolo 15 [@katz1979].

Jordan enunciò e dimostrò il suo teorema sulle curve nel suo corso di analisi del 1887 [@jordan1887]. Per lungo tempo si ritenne che la sua dimostrazione avesse lacune, e la dimostrazione di Veblen del 1905 fu considerata la prima completa [@veblen1905]. Nel 2005 Hales verificò una dimostrazione completa al calcolatore, nell'assistente di dimostrazioni HOL Light [@hales2007]. Pick trovò la formula dell'@exr:green-pick nel 1899 [@pick1899].

## Dove porta

Il Capitolo 14 definisce le superfici e gli integrali su di esse. Il Capitolo 15 dimostra le due forme del teorema di Green nello spazio: la forma di circolazione diventa il teorema di Stokes e la forma di flusso diventa il teorema di Gauss. Il Capitolo 16 le unisce tutte in un unico enunciato, $\int_{\partial M} \omega = \int_M d\omega$, per le forme differenziali. In analisi complessa il teorema di Green dà il teorema di Cauchy: l'integrale di una funzione olomorfa attorno a una curva chiusa è 0. Le identità di Green dell'@exr:green-identities sono il punto di partenza della teoria dell'equazione di Laplace.

## Altri libri

[@spivak1965, Capitolo 4] dimostra il teorema di Stokes per catene di cubi, un enunciato che contiene il teorema di Green per un rettangolo e per regioni che sono immagini di rettangoli. [@hubbard2015, Capitolo 6] dimostra un teorema di Stokes generale per pezzi con bordo di varietà, che comprendono le regioni del @thm:green-general. In Mathlib, il teorema della divergenza su un rettangolo del piano è `MeasureTheory.integral2_divergence_prod_of_hasFDerivAt` [@mathlib2026]; è la forma del flusso del @thm:green-rectangle. Mathlib non ha ancora il teorema della curva di Jordan.
