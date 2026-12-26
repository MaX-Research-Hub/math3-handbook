---
title: Note
source: content/N9-partial-differential-equations/02-transport-characteristics/notes.md
source_hash: "1cf18fa2"
translator: agent
reviewed_by: ""
---

## Storia

Eulero scrisse il bilancio di massa di un fluido in moto come equazione differenziale alle derivate parziali in una memoria stampata nel 1757. È l'equazione di continuità della @sec:pfo-continuity, in tre variabili spaziali [@euler1757]. I metodi generali per le equazioni del primo ordine arrivarono dopo. Lagrange diede la riduzione di un'equazione del primo ordine, lineare nelle derivate, a un sistema di equazioni ordinarie in una memoria per l'anno 1779, stampata nel 1781 [@lagrange1779]. Il suo metodo è l'@exr:pfo-lagrange1779. Monge diede la forma geometrica: una soluzione è una superficie fatta di curve, e lui chiamò queste curve caratteristiche. Demidov segue questa storia attraverso il XVIII e il XIX secolo [@demidov1982].

L'equazione integrale alla base dell'@eq:pfo-lotka si trova in un articolo di Sharpe e Lotka del 1911 sulla distribuzione per età di una popolazione [@sharpe1911]. McKendrick scrisse l'equazione differenziale alle derivate parziali dell'@eq:pfo-age nel 1926, in un articolo su problemi medici [@mckendrick1926].

Courant, Friedrichs e Lewy pubblicarono il loro articolo sulle equazioni alle differenze nel 1928, prima che esistessero computer elettronici [@courant1928]. Il loro obiettivo era dimostrare che le soluzioni esistono, come limiti di soluzioni su griglie. Scoprirono che per l'equazione delle onde il rapporto tra i due passi non può essere libero. La loro condizione divenne una regola fondamentale del calcolo numerico.

## Dove porta

Il Capitolo 6 risolve l'equazione delle onde, e l'@exr:pfo-two-transports mostra il suo primo passo: in una dimensione spaziale l'operatore d'onda è un prodotto di due operatori di trasporto. Il Capitolo 9 tratta le equazioni completamente non lineari $F(x, u, \nabla u) = 0$. Lì la pendenza $\nabla u$ deve essere trasportata lungo le caratteristiche, e il sistema ha $2n + 1$ equazioni. Il Capitolo 10 inizia dove finisce il @thm:pfo-breaking, e segue la soluzione dopo il tempo $T$, quando presenta salti.

Lo schema upwind è il più semplice dei metodi in cui una griglia segue il flusso di informazione. I suoi errori assomigliano a diffusione: un gradino diventa liscio su un'ampiezza dell'ordine di $\sqrt{h}$ (@exr:pfo-spread). Gli schemi con maggiore precisione nei punti di salto sono l'argomento di libri sui volumi finiti [@leveque2002].

## Altri libri

[@evans2010, Sezione 2.1] risolve l'equazione di trasporto con velocità costante e una sorgente, e [@evans2010, Sezione 3.2] tratta le caratteristiche delle equazioni completamente non lineari, con il teorema di esistenza locale. [@john1982, Capitolo 1] è una breve trattazione delle equazioni quasilineari in due variabili, con la geometria della superficie soluzione. [@strauss2008, Capitolo 14] parte dalle equazioni non lineari del primo ordine e prosegue verso le onde d'urto. Per il lato numerico vedi [@leveque2002].

Mathlib non ha una teoria delle equazioni alle derivate parziali del primo ordine [@mathlib2026]. Le parti di questo capitolo che contiene riguardano le equazioni differenziali ordinarie e l'analisi. Una funzione con derivata $0$ è costante (`is_const_of_deriv_eq_zero`), e questa è la @prop:pfo-constant lungo una retta. L'esistenza locale delle soluzioni di $x' = b(x)$ si fonda sulla struttura `IsPicardLindelof`. Il cambio di variabili è `MeasureTheory.integral_image_eq_integral_abs_det_fderiv_smul`.
