---
title: Note
source: content/F1-proofs/02-quantifiers/notes.md
source_hash: "2a9a091d"
translator: agent
reviewed_by: ""
---

## Storia

La logica, da Aristotele fino a metà del XIX secolo, conosceva frasi come «tutti gli uomini sono mortali» e «alcuni uomini sono greci». Non aveva però simboli per un quantificatore davanti a un predicato con lettere. Gottlob Frege diede il primo sistema completo nel 1879 [@frege1879]. La sua notazione poteva esprimere «per ogni $x$» davanti a qualsiasi formula, anche all'interno di un altro quantificatore, e scrisse le regole per ragionare con questa notazione. Ma la scrittura, bidimensionale, era difficile da stampare, e all'epoca pochi la lessero.

Charles S. Peirce giunse alla stessa idea con un'altra notazione nel 1885 [@peirce1885]. Usò la parola «quantificatore» e scrisse «per ogni» come un prodotto $\Pi$ e «esiste» come una somma $\Sigma$ su tutti gli oggetti. Sono la lunga «e» e la lunga «o» della @sec:for-all-there-exists. Nell'algebra di Boole, un prodotto è vero quando ogni fattore è vero, e una somma è vera quando almeno un termine è vero. La E rovesciata per «esiste» entrò in uso nei decenni successivi. Gerhard Gentzen aggiunse la A capovolta per «per ogni» nel 1935, in un articolo che diede le regole di dimostrazione per ogni quantificatore [@gentzen1935]. Le regole della @sec:for-all-there-exists consistono nel prendere un oggetto arbitrario per $\forall$ e nel fornire un testimone per $\exists$. Sono le sue regole di deduzione naturale e sono anche le regole che Lean utilizza.

La definizione di limite con $\varepsilon$ e $N$ nasce dal lavoro degli analisti del XIX secolo. Essi scoprirono che enunciati con «per ogni» e «esiste» nell'ordine sbagliato portavano a teoremi falsi. N1 racconta questa storia con le sue fonti.

## Dove porta questo capitolo

Il Capitolo 3 dimostra enunciati con quantificatori mediante i metodi di questo capitolo: un oggetto arbitrario per «per ogni», un testimone per «esiste» e un controesempio contro «per ogni». Il Capitolo 4 trasforma gli insiemi di verità in insiemi, e le sue leggi per unioni e intersezioni di famiglie derivano dalla regola di scambio. I Capitoli 5 e 6 definiscono funzioni iniettive e suriettive, e relazioni, ciascuno con due quantificatori. Il Capitolo 2 di N1 definisce limiti con tre quantificatori, e le sue dimostrazioni sono regole vincenti nel gioco della @sec:nested-quantifiers. Un corso di logica studia le formule con quantificatori come oggetti a sé stanti, come in [@enderton2001, Capitolo 2].

## Altri libri

[@velleman2019, Capitolo 2] tratta i quantificatori con molti esercizi sulla traduzione di frasi dall'inglese, e il suo Capitolo 3 mostra come una dimostrazione segua i quantificatori del proprio enunciato. [@hammack2018, Capitolo 2] offre una breve trattazione con gli insiemi di verità. [@macbeth2023] scrive dimostrazioni con quantificatori in Lean fin dai suoi primi capitoli.
