---
title: Note
source: content/N5-complex-analysis/11-entire/notes.md
source_hash: "7f5964ca"
translator: agent
reviewed_by: ""
---

## Storia

Eulero scrisse il prodotto $\sin \pi z = \pi z \prod (1 - z^2/n^2)$ nella sua Introductio del 1748 [@euler1748]. Sosteneva che una funzione con questi zeri sia un polinomio di grado infinito. Dal prodotto dedusse $\sum 1/n^2 = \pi^2/6$ e le altre somme di potenze pari. Il suo ragionamento non escludeva un fattore privo di zeri, come $e^{z}$, e la dimostrazione che questo fattore è $1$ arrivò solo in seguito.

Weierstrass la diede in forma generale nella sua memoria del 1876 [@weierstrass1876]. Costruì una funzione intera con zeri prefissati a partire dai fattori $E_p$, e dimostrò che ogni funzione intera è un prodotto di questo tipo moltiplicato per $e^{g}$. Nel 1884 Gösta Mittag-Leffler, allievo di Weierstrass, fece lo stesso per i poli e le parti principali di una funzione meromorfa [@mittagleffler1884].

Jacques Hadamard studiò nel 1893 la relazione tra la crescita di una funzione intera e i suoi zeri [@hadamard1893]. Il suo obiettivo era la funzione zeta di Riemann, e il suo teorema sul fattore $e^{g}$ fu un passo verso il teorema dei numeri primi del 1896. Johan Jensen pubblicò la sua formula nel 1899 [@jensen1899]. Wilhelm Blaschke trovò la condizione $\sum (1 - |a_n|) < \infty$ nel 1915, in un articolo sulle successioni di funzioni olomorfe limitate [@blaschke1915].

## Dove porta

Il Capitolo 12 scrive $1/\Gamma$ come prodotto di Weierstrass di genere $1$, cioè $e^{\gamma z}$ moltiplicato per la funzione $G$ dell'@exr:ent-gamma-preview, con la costante di Eulero $\gamma$. Dal prodotto del seno si ricava allora la formula di riflessione. In N1, nel Capitolo 12, il prodotto di Wallis portò alla formula di Stirling, e la @sec:ent-sine dà al prodotto una seconda dimostrazione. In D2 il prodotto triplo di Jacobi scrive una serie theta come prodotto infinito e, letto con i coefficienti, conta partizioni con un prodotto dello stesso tipo. I prodotti di Blaschke sono il punto di partenza della teoria degli spazi di Hardy in N7, dove ogni funzione olomorfa limitata sul disco è un prodotto di Blaschke moltiplicato per una funzione priva di zeri. In T3 la funzione zeta è un prodotto sui numeri primi, e il teorema di Hadamard scrive $\zeta$ come prodotto sui suoi zeri. Il Capitolo 13 usa la serie dell'@exr:ent-mittag-leffler-proof per costruire la funzione di Weierstrass $\wp$.

## Altri libri

[@ahlfors1979, Capitolo 5] tratta i prodotti infiniti, i teoremi di Weierstrass e Mittag-Leffler, la formula di Jensen e il teorema di Hadamard nello stesso ordine seguito qui. [@steinshakarchi2003, Capitolo 5] dimostra prima la formula di Jensen e la usa per dimostrare il teorema di Hadamard. [@titchmarsh1939, Capitolo 8] offre un'esposizione completa dell'ordine delle funzioni intere, con il lemma di Borel e Carathéodory.
