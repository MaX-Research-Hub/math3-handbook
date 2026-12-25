---
title: Note
source: content/N1-calculus/15-power-series/notes.md
source_hash: "9c5a7dcd"
translator: agent
reviewed_by: ""
---

## Storia

Madhava di Sangamagrama, nel Kerala, intorno al 1400 trovò le serie per $\sin$, $\cos$ e $\arctan$, e con quest'ultima calcolò $\pi$ [@oconnor2000m]. In Europa James Gregory trovò di nuovo la serie dell'arcotangente e inviò la serie di Taylor generale a John Collins in una lettera del 15 febbraio 1671, molto prima che Brook Taylor la pubblicasse nel 1715 [@oconnor2000g]. Isaac Newton trovò la serie binomiale per esponenti frazionari nel 1665 e la descrisse in lettere del 1676 [@hairer2008, Capitolo I].

John Machin trovò la formula dell'@eq:ps-machin e William Jones la pubblicò nel 1706 nella sua *Synopsis palmariorum matheseos*, con $\pi$ calcolato a più di 100 cifre decimali [@oconnor2003m].

Le questioni di questo capitolo arrivarono con il rigore del XIX secolo. Augustin-Louis Cauchy, nel suo *Cours d'analyse* del 1821, usò il criterio della radice per trovare dove converge una serie di potenze [@cauchy1821; @bradley2009]. La formula dell'@eq:ps-cauchy-hadamard era stata dimenticata e Jacques Hadamard la trovò di nuovo nella sua tesi del 1892 [@hadamard1892]. Niels Henrik Abel dimostrò la serie binomiale per tutti gli esponenti reali nel 1826, e nello stesso articolo il @thm:abel [@abel1826]. Alfred Tauber dimostrò l'inverso parziale dell'@exr:ps-tauber nel 1897 [@tauber1897].

## Dove porta questo capitolo

Il Capitolo 16 definisce $\exp$, $\sin$ e $\cos$ tramite le serie dell'@ex:ps-exp-sin-cos, dimostra le loro proprietà con il @thm:power-series-differentiable e il @thm:cauchy-product, definisce $\ln$ e $\arctan$ e dimostra la formula dell'@eq:ps-machin. Il Capitolo 17 risolve equazioni differenziali con serie di potenze, come nell'@exr:ps-ode. La domanda iniziale, perché la serie per $1/(1 + x^2)$ si ferma in $|x| = 1$, trova risposta nell'analisi complessa (N5). Il raggio è la distanza dal centro al punto più vicino in cui la funzione non si può estendere, e $1/(1 + z^2)$ ha i suoi poli in $z = \pm i$, alla distanza 1 da 0. La funzione piatta dell'@ex:ps-flat non ha estensione analitica ai numeri complessi.

## Altri libri

[@abbott2015, Sezioni 6.5 e 6.6] tratta le serie di potenze e le serie di Taylor con la convergenza uniforme, e dimostra il teorema di Abel. [@rudin1976, Capitoli 3 e 8] presenta il criterio della radice con il limite superiore e costruisce la funzione esponenziale dalla sua serie. [@spivak2008] contiene capitoli sulla convergenza uniforme e le serie di potenze. [@knopp1990] contiene serie doppie e i metodi di sommazione a cui il teorema di Abel fa da introduzione. [@hairer2008, Capitolo I] mostra come Newton ed Eulero calcolavano con le serie.
