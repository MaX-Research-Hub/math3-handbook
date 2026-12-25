---
title: Categorie da gruppi, anelli, spazi e ordini
source: content/F6-category-theory/01-categories/index.md
source_hash: "af910c91"
translator: agent
reviewed_by: ""
---

Quattro teoremi di quattro libri precedenti hanno la stessa figura (@fig:cat-opening). Una funzione da un insieme $S$ a un gruppo si estende a un unico omomorfismo dal gruppo libero $F(S)$. Un omomorfismo di anelli da $R$ e una scelta di un elemento si estendono a un unico omomorfismo di anelli da $R[x]$. Due applicazioni continue in $X$ e $Y$ si combinano in un'unica applicazione continua in $X \times Y$. Due relazioni $a \le c$ e $b \le c$ danno $a \vee b \le c$. In ogni figura alcune frecce sono date, e una freccia tratteggiata esiste ed è unica.

::: figure fig:cat-opening {fig=f6-cat-opening width=1}
Quattro proprietà universali disegnate come frecce. (a) Il gruppo libero di A3. (b) L'anello dei polinomi di A4. (c) Il prodotto degli spazi di G1. (d) L'estremo superiore in un insieme parzialmente ordinato di F1. In ogni pannello le frecce piene sono date e la freccia tratteggiata è quella che esiste ed è unica. Il programma verifica ogni proprietà su un caso piccolo, per esempio la valutazione in $3$ da $\mathbb{Z}[x]$ a $\mathbb{Z}/7$.
:::

Le quattro dimostrazioni nei libri precedenti erano indipendenti, e ciascuna usava gli elementi dei suoi oggetti: parole nei generatori, coefficienti, punti, numeri. Le figure non usano elementi. Usano solo frecce e la composizione delle frecce. Questo capitolo introduce il linguaggio in cui una simile figura è un enunciato: una categoria è una raccolta di oggetti e frecce con una composizione associativa e identità. I gruppi e gli omomorfismi formano una categoria, così come gli anelli, gli spazi vettoriali, gli spazi topologici e gli insiemi parzialmente ordinati. Un singolo gruppo, un singolo insieme parzialmente ordinato e le matrici su un campo sono anch'esse categorie, e queste categorie piccole sono i primi esempi che puoi verificare a mano.

Poi il capitolo prende le prime nozioni che una categoria definisce con le sole frecce. Un isomorfismo è una freccia con un'inversa, e restituisce le biiezioni, gli isomorfismi di gruppi, gli isomorfismi lineari e gli omeomorfismi. Un monomorfismo e un epimorfismo sono frecce cancellabili, a sinistra o a destra. Sono le applicazioni iniettive e suriettive in molte categorie, ma non in tutte: l'inclusione di $\mathbb{Z}$ in $\mathbb{Q}$ si cancella a destra nella categoria degli anelli, benché non sia suriettiva. Le categorie opposta, prodotto e slice creano nuove categorie da quelle vecchie, e la categoria opposta dimezza il lavoro di ogni capitolo successivo. Il capitolo si chiude con la questione della grandezza: gli insiemi non formano un insieme, quindi una categoria richiede un po' di attenzione con le classi.

Un pacchetto Go `fincat` memorizza una categoria finita come una tabella di composizione. Verifica gli assiomi, costruisce la categoria di un insieme parzialmente ordinato e di un monoide, e decide quali frecce sono monomorfismi, epimorfismi o isomorfismi. I capitoli successivi lo importano.

## Obiettivi

Dopo questo capitolo saprai:

- verificare gli assiomi di una categoria per una data raccolta di oggetti, frecce e composizione, e disegnare i suoi assiomi come diagrammi commutativi;
- descrivere un monoide, un gruppo, un preordine e le matrici su un campo come categorie, e scrivere la tabella di composizione di una categoria piccola;
- trovare gli isomorfismi di una categoria, e decidere se una categoria è un gruppoide;
- decidere se un morfismo è un monomorfismo, un epimorfismo, scisso o un isomorfismo, nelle categorie di insiemi, gruppi, anelli e spazi;
- formare le categorie opposta, prodotto e sezione, e usare la dualità per trasformare un teorema nel suo duale;
- distinguere categorie piccole, localmente piccole e grandi.

## Prerequisiti

Da F1 servono le [[function|funzioni]], la loro [[composition|composizione]] e la [[identity-function|funzione identità]], le applicazioni [[injective|iniettive]], [[surjective|suriettive]] e [[bijective|biiettive]], gli [[partial-order|ordinamenti parziali]] con i loro [[hasse-diagram|diagrammi di Hasse]] (Capitolo 6), e l'[[least-upper-bound|estremo superiore]]. Da A3 servono i [[group|gruppi]] e i loro [[group-homomorphism|omomorfismi]] (A3, Capitoli 1 e 3) e il [[free-group|gruppo libero]] (A3, Capitolo 11). Da A4 servono gli [[ring|anelli]] e gli [[ring-homomorphism|omomorfismi di anelli]] (A4, Capitolo 1), l'[[polynomial-ring|anello dei polinomi]] (A4, Capitolo 5), gli [[ring-of-fractions|anelli delle frazioni]] (A4, Capitolo 3) e i [[module|moduli]] (A4, Capitolo 8). Da A1 servono gli [[vector-space|spazi vettoriali]], le [[linear-map|applicazioni lineari]] e le [[matrix|matrici]] (A1, Capitoli 3, 4 e 6). Da G1 servono gli [[topological-space|spazi topologici]], le [[continuous-map|applicazioni continue]] e gli [[homeomorphism|omeomorfismi]] (G1, Capitoli 1 e 2), la [[product-topology|topologia prodotto]] (G1, Capitolo 3) e gli [[hausdorff-space|spazi di Hausdorff]] (G1, Capitolo 5). Da F3 servono le [[class-of-sets|classi]], l'[[axiom-of-choice|assioma della scelta]], i [[inaccessible-cardinal|cardinali inaccessibili]] e i [[universe-level|livelli di universo]].
