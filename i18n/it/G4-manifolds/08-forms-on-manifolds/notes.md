---
title: Note
source: content/G4-manifolds/08-forms-on-manifolds/notes.md
source_hash: "132c531c"
translator: agent
reviewed_by: ""
---

## Storia

Grassmann costruì l'algebra delle quantità estensive nel 1844, con un prodotto tra rette e piani che cambia segno quando si scambiano i fattori [@grassmann1844]. I tensori alternati e il prodotto esterno della @sec:dfm-alternating sono i suoi prodotti nella forma moderna.

Gli integrali multipli portarono alle forme per un'altra via. In un cambio di variabili, l'elemento $dx \, dy$ si moltiplica per il determinante jacobiano, con il suo segno, come nell'@eq:dfm-top-change. Poincaré studiò gli integrali doppi di funzioni di due variabili complesse nel 1887, e le condizioni in cui un integrale di questo tipo dipende solo dal suo bordo [@poincare1887]. Queste condizioni sono i primi casi del teorema per cui le forme chiuse sono esatte su una palla.

Cartan diede la prima definizione di forme differenziali e di derivata esterna nel suo articolo del 1899 sul problema di Pfaff [@cartan1899] (@exr:dfm-cartan1899). Scrisse $\omega'$ per l'espressione derivata di $\omega$, che è il nostro $d\omega$. Nel suo libro del 1945 fece del calcolo esterno uno strumento per i sistemi di equazioni differenziali e per la geometria [@cartan1945]. La formula $\mathcal{L}_X = d \, i_X + i_X \, d$ porta il suo nome, anche se raggiunse la forma attuale solo dopo che la derivata di Lie fu definita negli anni trenta del Novecento.

Maxwell pubblicò le sue equazioni del campo elettromagnetico nel 1865 [@maxwell1865] (@exr:dfm-maxwell1865). Le scrisse come venti equazioni per le componenti e scoprì che i campi possono propagarsi come onde alla velocità della luce. La forma della @sec:dfm-maxwell arrivò molto dopo, con la relatività di Minkowski ed Einstein, che unirono spazio e tempo in un unico spazio, dove il campo elettrico e quello magnetico sono un solo tensore.

Hamilton scrisse la meccanica con l'energia come funzione delle posizioni e degli impulsi negli anni trenta dell'Ottocento. Poincaré vide intorno al 1890 che l'integrale di $\sum_i p_i \, dq^i$ lungo una curva chiusa è conservato dal flusso. Cartan scrisse questi invarianti integrali con le forme nel 1922, e $\sum_i dq^i \wedge dp_i$ divenne il centro della meccanica. Il breve libro di Spivak del 1965 portò le forme e il teorema di Stokes nei corsi universitari dei primi anni [@spivak1965].

## Dove porta

Il Capitolo 9 orienta le varietà e integra le forme di grado massimo. Il suo teorema di Stokes, $\int_M d\omega = \int_{\partial M} \omega$, contiene gli integrali della @prop:dfm-angle-form e dà l'area $4\pi$ di $S^2$, e questo mostra che la forma d'area non è esatta. Il Capitolo 10 costruisce la coomologia di de Rham, il quoziente delle forme chiuse per quelle esatte, e la calcola per la circonferenza, il toro e le sfere. Il Capitolo 12 trova su un gruppo di Lie le forme invarianti per le traslazioni a sinistra, come le forme su $SO(3)$ della @sec:dfm-forms. C8, *Meccanica classica*, costruisce la meccanica lagrangiana e hamiltoniana sulle forme della @sec:dfm-symplectic. G16, *Geometria simplettica*, dimostra il teorema di Darboux e studia le varietà simplettiche per se stesse.

## Altri libri

[@lee2013, Capitoli 14 e 22] è la fonte più vicina a questo capitolo. Tratta tensori alternati, forme, derivata esterna, formula di Cartan, forme chiuse ed esatte e varietà simplettiche. [@spivak1965, Capitolo 4] dà un trattamento breve delle forme su $\mathbb{R}^n$ e dei loro integrali.

Mathlib ha le applicazioni alternate come `AlternatingMap`, la loro versione continua `ContinuousAlternatingMap` e l'algebra esterna `ExteriorAlgebra` di un modulo [@mathlib2026]. Una forma differenziale su uno spazio normato $E$ è un'applicazione `E → E [⋀^Fin k]→L[ℝ] ℝ`, con derivata esterna `extDeriv`. I teoremi `extDeriv_extDeriv` e `extDeriv_extDeriv_apply` danno $d \circ d = 0$ (@exr:dfm-lean), e `extDeriv_pullback` dà la commutazione con il pullback sugli spazi normati. Mathlib non ha ancora le forme differenziali sulle varietà, la formula di Cartan o le forme simplettiche.
