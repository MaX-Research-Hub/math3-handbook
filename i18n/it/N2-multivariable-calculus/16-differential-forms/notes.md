---
title: Note
source: content/N2-multivariable-calculus/16-differential-forms/notes.md
source_hash: "3c756a52"
translator: agent
reviewed_by: ""
---

## Storia

Grassmann introdusse nel 1844 un prodotto di grandezze estensive che cambia segno quando due fattori si scambiano [@grassmann1844]. È l'algebra alla base del prodotto esterno della @def:wedge-product. Poincaré integrò espressioni con più differenziali su superfici nel 1887 [@poincare1887]. Trovò le condizioni per cui un integrale di questo tipo dipende soltanto dalla curva di bordo della superficie. Nel nostro linguaggio queste condizioni dicono $d\omega = 0$.

Volterra scrisse i teoremi di Green, Gauss e Stokes come un'unica formula in qualsiasi dimensione in due note del 1889, e affermò che la dimostrazione non presenta difficoltà [@volterra1889]. In una terza nota dello stesso anno dimostrò che le condizioni di integrabilità sono anche sufficienti perché una forma sia la derivata di una forma di grado inferiore [@volterra1889b]. Questo è l'enunciato che noi chiamiamo lemma di Poincaré. Poincaré lo enunciò dieci anni dopo senza una dimostrazione [@poincare1899]. Samelson racconta questa storia e sostiene che il lemma dovrebbe portare il nome di Volterra [@samelson2001].

Cartan scrisse prodotti di differenziali con la regola $dx \, dy = -dy \, dx$ nel 1899. Nello stesso articolo definì l'espressione derivata $dA_1 \, dx_1 + \dots + dA_n \, dx_n$ di una 1-forma [@cartan1899]. Definì la derivata delle forme di ogni grado nel 1901 [@cartan1901]. La formula generale $\int_{\partial M} \omega = \int_M d\omega$ compare nel libro di Cartan del 1945 [@cartan1945]. Katz descrive il percorso dai teoremi classici a questa formula [@katz1979].

De Rham dimostrò nella sua tesi del 1931 che su una varietà chiusa una forma chiusa i cui integrali su tutti i cicli sono 0 è esatta [@derham1931]. Dimostrò inoltre che gli integrali su cicli indipendenti possono assumere valori arbitrari assegnati. Oggi questo risultato è chiamato teorema di de Rham, ed è enunciato con la coomologia, una parola che de Rham non usò.

## Dove porta

Il volume G4, *Varietà*, definisce le forme su varietà, dimostra il teorema di Stokes per varietà con bordo e costruisce la coomologia di de Rham. In questa teoria le forme chiuse modulo le forme esatte misurano i buchi di uno spazio, come mostrano l'@exr:df-annulus e l'@exr:df-sphere-not-exact per il piano e lo spazio privati dell'origine. In fisica il campo elettromagnetico è una 2-forma $F$ sullo spazio-tempo, e due delle equazioni di Maxwell diventano un'unica equazione $dF = 0$.

## Altri libri

[@spivak1965, Capitolo 4] è la fonte della @sec:df-stokes-cubes: definisce cubi singolari, catene e loro bordi, e dimostra il teorema di Stokes per catene con gli stessi passaggi. Dimostra anche il lemma di Poincaré con l'operatore cono. [@munkres1991] sviluppa le forme su $\mathbb{R}^n$ con tensori alternati prima di passare alle varietà. [@hubbard2015, Capitolo 6] definisce le forme come funzioni di parallelogrammi e le mette in relazione con lavoro, flusso e massa, come nell'@eq:df-grad-curl-div.

In Mathlib una $k$-forma su uno spazio normato $E$ è un'applicazione `E → E [⋀^Fin k]→L[𝕜] F`, e la derivata esterna è `extDeriv`. Il lemma `extDeriv_extDeriv` è il @thm:d-squared-zero, e `extDeriv_pullback` è il @thm:pullback-commutes-d [@mathlib2026]. Per le 1-forme su un insieme convesso, il lemma di Poincaré è `Convex.exists_forall_hasFDerivAt_of_fderiv_symmetric`.
