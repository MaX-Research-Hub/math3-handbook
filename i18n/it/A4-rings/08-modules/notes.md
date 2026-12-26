---
title: Note
source: content/A4-rings/08-modules/notes.md
source_hash: "64888b8e"
translator: agent
reviewed_by: ""
---

## Storia

La memoria di Dedekind del 1877 sugli interi algebrici tratta i moduli oltre che gli ideali [@dedekind1996]. Per lui un modulo era un insieme di numeri complessi chiuso rispetto a somme e differenze, cioè un modulo su $\mathbb{Z}$ nel linguaggio di questo capitolo. Il suo primo capitolo raccoglie teoremi ausiliari su questi moduli, e i capitoli successivi li usano per studiare gli ideali di un anello di interi algebrici.

Noether fece dei moduli la base della teoria degli ideali [@noether1927]. Prese un modulo con un insieme di operatori che vi agiscono sopra, e dimostrò una volta per tutte i teoremi di isomorfismo in quel contesto. Gli ideali di un anello sono allora i sottomoduli dell'anello con l'anello stesso come operatori. Questo è il punto di vista del @thm:modh-isomorphism-theorems, dove i teoremi per i gruppi e per gli anelli sono casi particolari.

## Anelli non commutativi

Su un anello $R$ non commutativo ci sono due tipi di modulo. Un modulo sinistro ha un prodotto $rm$ con $(rs)m = r(sm)$, e un modulo destro ha un prodotto $mr$ con $m(rs) = (mr)s$. Le definizioni di sottomodulo, quoziente, somma diretta e modulo libero si estendono a ciascun tipo, così come i teoremi di isomorfismo e il lemma di spezzamento, con le stesse dimostrazioni.

Cambiano tre cose. La prima: $\operatorname{Hom}_R(M, N)$ è solo un gruppo abeliano: l'applicazione $r\varphi$ non è necessariamente un omomorfismo (@pit:modh-noncommutative). La seconda: il rango di un modulo libero non è necessariamente unico: esistono anelli con $R \cong R^2$ come moduli sinistri, e la dimostrazione del @thm:modh-rank non funziona poiché $R/\mathfrak{m}$ non è necessariamente un campo. La terza: il determinante richiede un anello commutativo, quindi il criterio della @prop:modh-free-matrices per le matrici invertibili non ha un analogo diretto.

## Dove porta questo capitolo

Il Capitolo 9 dimostra che un sottomodulo di $R^n$ è libero quando $R$ è un dominio a ideali principali, e porta ogni matrice di presentazione su un tale anello in forma di Smith. Questo dà il teorema di struttura per i moduli finitamente generati su un dominio a ideali principali. Su $\mathbb{Z}$ è il teorema di struttura per i gruppi abeliani di A3. Il Capitolo 10 lo applica su $F[x]$ a $V_T$, con la presentazione $xI - A$ della @prop:modh-operator-presentation, e recupera le forme razionale e di Jordan di A2. Il Capitolo 11 studia gli anelli noetheriani, su cui ogni sottomodulo di un modulo finitamente generato è finitamente generato. L'@exr:modh-not-finitely-generated mostra che non tutti gli anelli sono noetheriani. A6 studia i moduli su anelli non commutativi, e A7 continua con la localizzazione e i prodotti tensoriali.

## Altri libri

[@dummitfoote2004, Capitolo 10] tratta gli stessi argomenti. La Sezione 10.1 definisce i moduli, la Sezione 10.2 gli omomorfismi e i quozienti, la Sezione 10.3 generazione, somme dirette e moduli liberi, e la Sezione 10.4 i prodotti tensoriali. La Sezione 10.5 tratta le successioni esatte e i moduli proiettivi, iniettivi e piatti, ed è la lettura per l'@exr:modh-projective.
