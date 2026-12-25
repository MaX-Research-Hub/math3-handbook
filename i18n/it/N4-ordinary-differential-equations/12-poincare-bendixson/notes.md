---
title: Note
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/notes.md
source_hash: "6f5c4ae9"
translator: agent
reviewed_by: ""
---

## Storia

Poincaré introdusse i cicli limite nella sua memoria sulle curve definite da un'equazione differenziale, pubblicata in quattro parti dal 1881 al 1886 [@poincare1881a]. Li chiamò cycles limites: curve integrali chiuse a cui le altre curve si avvicinano a spirale. Dimostrò che una curva che resta in un anello compreso tra due curve chiuse senza contatto, che le curve del campo attraversano in un verso, tende a una curva chiusa nell'anello. Questa è la forma ad anello del @thm:pbt-trapping. Lavorò con campi polinomiali, per i quali i punti singolari sono in numero finito.

Ivar Bendixson dimostrò il teorema generale nel 1901 [@bendixson1901]. Studiò i punti limite di una semicurva integrale in una regione limitata. Dimostrò che formano una curva integrale chiusa, a meno che tra loro ci siano punti singolari, e descrisse gli insiemi limite che contengono punti singolari. Il suo ragionamento usa la separazione del piano operata da una curva chiusa, che Jordan aveva enunciato nel 1887 [@jordan1887] e che Veblen dimostrò rigorosamente nel 1905 [@veblen1905]. Lo stesso articolo contiene il criterio di Bendixson del Capitolo 11.

Balthasar van der Pol studiò l'oscillatore a triodo nel 1926 [@vanderpol1926]. Tracciò le curve integrali della sua equazione con le isocline e trovò un'unica curva chiusa per ogni valore del parametro. Seguì il suo mutamento da una quasi circonferenza alle fasi lente e ai salti di ciò che chiamò oscillazioni di rilassamento. Propose inoltre queste oscillazioni come modello del battito cardiaco. Alfred Liénard dimostrò due anni dopo che la curva chiusa esiste ed è unica, per la classe di equazioni che ora porta il suo nome [@lienard1928]. Lavorò nel piano di $x$ e $y = x' + F(x)$ usato nella @sec:pbt-trapping.

E. E. Sel'kov propose il suo modello di glicolisi nel 1968 [@selkov1968], per spiegare le oscillazioni delle concentrazioni dei prodotti intermedi che erano state osservate negli estratti di lievito. Edward Lorenz trovò nel 1963 che le soluzioni delle sue tre equazioni di un modello di convezione non sono né periodiche né convergenti, e che piccole differenze nello stato iniziale crescono [@lorenz1963]. Warwick Tucker dimostrò nel 2002, con l'aiuto di un computer, che l'attrattore di Lorenz esiste.

## Dove porta questo capitolo

L'applicazione di Poincaré è il ponte dai flussi alle applicazioni. N10 la studia in qualsiasi dimensione, dove un'orbita periodica è iperbolica quando nessun moltiplicatore di Floquet diverso da $1$ sta sulla circonferenza goniometrica, e il teorema della varietà stabile descrive le soluzioni vicine. Lo stesso volume tratta la stabilità strutturale dei flussi piani, i flussi sul toro della @sec:pbt-next e la biforcazione di Hopf. In questa biforcazione un ciclo limite nasce da un fuoco quando cambia segno la traccia della matrice jacobiana. Il sedicesimo problema di Hilbert chiede una maggiorazione del numero di cicli limite di un sistema polinomiale di grado dato. La finitezza del numero di cicli di un singolo sistema polinomiale fu dimostrata solo intorno al 1990. Anche per il grado $2$ a dicembre 2026 non si conosce una dimostrazione sottoposta a revisione di una maggiorazione valida per tutti i sistemi. Un preprint di OpenAI, datato 24 settembre 2026, afferma che per ogni grado una maggiorazione di questo tipo esiste [@openai2026ac], e questo capitolo non lo utilizza. Il calcolo delle orbite periodiche con il metodo di tiro e con la collocazione appartiene a C1.

## Altri libri

[@strogatz2018, Capitolo 7] tratta i cicli limite allo stesso livello di questo capitolo. Esclude le orbite chiuse, ne dimostra l'esistenza con regioni intrappolanti per il modello di glicolisi, enuncia il teorema di Liénard e calcola le oscillazioni di rilassamento. Il suo Capitolo 8 contiene le applicazioni di Poincaré. [@hirsch2013, Capitolo 10] dimostra il teorema di Poincaré-Bendixson con sezioni locali e scatola di flusso, e il Capitolo 12 dimostra l'esistenza e l'unicità del ciclo di van der Pol. [@teschl2012, Capitolo 7] dimostra il teorema per flussi piani, e il Capitolo 12 tratta l'applicazione di Poincaré e la stabilità delle soluzioni periodiche.

Mathlib contiene gli insiemi $\omega$-limite per qualsiasi azione di un monoide con un filtro: `omegaLimit`, con `isClosed_omegaLimit`, `Flow.isInvariant_omegaLimit` per i flussi e `nonempty_omegaLimit_of_isCompact_absorbing` [@mathlib2026]. I punti periodici di un'applicazione sono `Function.IsPeriodicPt`. Non contiene né il teorema di Jordan sulle curve né le trasversali, e quindi nemmeno il teorema di Poincaré-Bendixson. L'@exr:pbt-lean usa `mem_omegaLimit_iff_frequently` e `hasDerivAt_const`.
