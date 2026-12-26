---
title: Note
source: content/A5-galois-theory/11-algebraic-closure/notes.md
source_hash: "fd948b80"
translator: agent
reviewed_by: ""
---

## Storia

Liouville [@liouville1844] fornì i primi numeri trascendenti in due note del 1844. Diede esempi sia come frazioni continue sia come serie. Nel 1851 pubblicò un articolo più lungo con la serie decimale che oggi è chiamata costante di Liouville.

Cantor [@cantor1874] dimostrò nel 1874 che i numeri algebrici reali sono numerabili e che i reali non lo sono. La sua enumerazione per altezza è l'@exr:aclo-cantor-1874. Il procedimento diagonale della @fig:aclo-diagonal venne dopo, nel 1891.

Hermite [@hermite1873] dimostrò nel 1873 che $e$ è trascendente, con approssimazioni razionali di $e^x, e^{2x}, \dots$ che condividono un denominatore. Lindemann [@lindemann1882] estese il metodo nel 1882 per dimostrare che $e^\alpha$ è trascendente per ogni $\alpha \neq 0$ algebrico. Ne segue che $\pi$ è trascendente e che il cerchio non si può quadrare con riga e compasso. Nesterenko dimostrò nel 1996 che $\pi$ ed $e^\pi$ sono algebricamente indipendenti. Che $e$ e $\pi$ siano algebricamente indipendenti è una congettura. È un caso particolare della congettura di Schanuel. Un preprint di OpenAI, datato 9 dicembre 2026, annuncia una dimostrazione della congettura di Schanuel, con una dimostrazione formale in Lean [@openai2026j]. La dimostrazione formale ha superato verifiche indipendenti, e la pagina che le elenca avverte che non stabiliscono se l'enunciato formale dica ciò che il preprint afferma [@sutherland2026schanuel]. Il preprint non è stato sottoposto a revisione paritaria al momento della scrittura, e questo capitolo non lo utilizza.

Steinitz [@steinitz1910] fondò la teoria astratta dei campi nel 1910. Dimostrò che ogni campo ha una chiusura algebrica, unica a meno di isomorfismi, e introdusse le basi e il grado di trascendenza. Classificò i campi algebricamente chiusi per caratteristica e grado di trascendenza (@prop:aclo-closed-isomorphic). Usò il teorema del buon ordinamento. La dimostrazione del @thm:aclo-existence con una variabile per ogni polinomio è dovuta ad Artin e appare in [@lang2002, Sezione V.2].

Lüroth [@luroth1876] dimostrò il suo teorema nel 1876 per sottocampi di $\mathbb{C}(t)$. Steinitz lo estese a un campo qualsiasi $K$. Castelnuovo dimostrò nel 1894 che una superficie unirazionale su $\mathbb{C}$ è razionale. In dimensione tre l'analogo non vale, come hanno mostrato diversi autori all'inizio degli anni Settanta.

## Dove porta questo capitolo

Il Capitolo 12 costruisce la teoria di Galois per estensioni algebriche infinite. I gruppi $\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p)$ e $\operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$ sono gruppi profiniti con la topologia di Krull, e i sottogruppi chiusi corrispondono ai campi intermedi. Il primo è generato topologicamente dall'applicazione di Frobenius della Sezione 2. Il secondo ha una quantità non numerabile di elementi (@exr:aclo-galois-qbar) e non è ancora compreso.

Il grado di trascendenza è la dimensione della geometria algebrica. Una varietà $V$ su $K$ ha dimensione $\operatorname{trdeg}_K K(V)$, il grado di trascendenza del suo campo delle funzioni. Una curva è una varietà di dimensione 1, e il teorema di Lüroth afferma che una curva coperta dalla retta è essa stessa una retta.

I numeri algebrici $\overline{\mathbb{Q}}$ e gli anelli degli interi nei loro sottocampi finiti sono l'oggetto della teoria algebrica dei numeri. L'approssimazione diofantea affina la limitazione di Liouville. Roth dimostrò nel 1955 che per ogni $\alpha$ irrazionale algebrico e ogni $\varepsilon > 0$, la disuguaglianza $|\alpha - p/q| < 1/q^{2 + \varepsilon}$ ha solo un numero finito di soluzioni $p/q$.

In Mathlib [@mathlib2026], `IsAlgClosed` è la @def:aclo-closed, e `AlgebraicClosure K` è la costruzione del @thm:aclo-existence. `IsAlgClosure.equiv` dà l'unicità, e `IsAlgClosed.lift` l'estensione delle immersioni nel @thm:aclo-uniqueness. `Algebraic.countable` è la @prop:aclo-countable. Il predicato `Liouville x` è la @def:aclo-liouville, e `Liouville.transcendental` è il @cor:aclo-liouville-transcendental. `liouvilleNumber m` è $\sum_{i \geq 0} m^{-i!}$, e `liouville_liouvilleNumber` dimostra che è un numero di Liouville. `AlgebraicIndependent` è la @def:aclo-independent, e `IsTranscendenceBasis` con `exists_isTranscendenceBasis` è la @def:aclo-basis con la parte di esistenza del @thm:aclo-degree-invariant. `Algebra.trdeg` è il grado di trascendenza. La classificazione della @prop:aclo-closed-isomorphic è `IsAlgClosed.equivOfTranscendenceBasis`, e `IsAlgClosed.ringEquiv_of_equiv_of_char_eq` è il suo corollario per campi non numerabili di uguale cardinalità e caratteristica.

## Altri libri

[@lang2002, Capitoli V e VIII] dimostra l'esistenza e l'unicità delle chiusure algebriche con la costruzione di Artin, poi tratta basi di trascendenza e grado di trascendenza. [@dummitfoote2004, Sezioni 13.4 e 14.9] tratta la chiusura algebrica, le basi e il grado di trascendenza, con $\mathbb{C}$ come esempio principale. Nessuno dei due dimostra il teorema di Liouville. Per i numeri trascendenti, *An Introduction to the Theory of Numbers* di Hardy e Wright dimostra il teorema di Liouville e che $e$ e $\pi$ sono trascendenti, nel Capitolo XI.
