---
title: "Contare ciò che non vuoi: complementare e inclusione-esclusione"
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/index.md
source_hash: "f1cd9f5d"
translator: agent
reviewed_by: ""
---

Cinque amici, Ana, Ben, Chi, Dan ed Eva, giocano a Babbo Natale segreto. Ogni amico scrive un nome su un biglietto, i cinque biglietti vanno in un cappello e ogni amico ne pesca uno. Poi ogni amico compra un piccolo regalo per la persona indicata sul biglietto. Il sorteggio fallisce quando un amico pesca il biglietto con il proprio nome. Ci sono $5! = 120$ modi di pescare i biglietti. In quanti il sorteggio non fallisce?

::: figure fig:inx-opening {fig=s21-inx-opening width=0.9}
Un sorteggio di Babbo Natale segreto. Una freccia va da ogni amico al nome sul biglietto. In questo sorteggio nessun amico ha il proprio nome, quindi il sorteggio non fallisce.
:::

Un conteggio diretto è difficile. Vogliamo i sorteggi in cui Ana non ha Ana, Ben non ha Ben, e così via per tutti e cinque gli amici. Ogni «non» elimina alcuni sorteggi, ma questi gruppi si sovrappongono. Un sorteggio può fallire per Ana e per Ben allo stesso tempo. Questo capitolo dà due strumenti per conteggi di questo tipo. Il primo conta i casi che non vogliamo e li sottrae da tutti i casi. Il secondo, il principio di inclusione-esclusione, conta un'unione di insiemi che si sovrappongono, senza che nessun caso venga contato due volte. Alla fine del capitolo, i due strumenti insieme danno la risposta: 44 dei 120 sorteggi non falliscono.

::: note {for=teachers}
La @sec:inx-complement conta il complementare di un insieme e lo sottrae dal tutto. Mostra anche l'errore abituale di contare due volte, con le mani di carte, e due rimedi per evitarlo. La @sec:inx-two usa i diagrammi di Venn e dimostra la regola per l'unione di due insiemi. La @sec:inx-three dimostra la regola per tre insiemi contando quante volte ogni elemento viene contato, poi enuncia e dimostra il principio di inclusione-esclusione per un numero qualsiasi di insiemi. La @sec:inx-derange usa il principio per contare le dismutazioni, i sorteggi di Babbo Natale segreto che non falliscono. L'errore abituale del capitolo è contare un caso due volte. Chiedi agli studenti di indicare un oggetto che il loro metodo produce in due modi. Se ne trovano uno, il metodo conta troppo.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. contare gli oggetti che vuoi come tutti gli oggetti meno gli oggetti che non vuoi;
2. trovare un oggetto che un metodo conta due volte e correggere il metodo;
3. disegnare un diagramma di Venn di due o tre insiemi e indicare il numero di elementi di ogni regione;
4. contare un'unione di due o tre insiemi con il principio di inclusione-esclusione;
5. contare le dismutazioni di $n$ oggetti, e le permutazioni con un dato numero di oggetti nella propria posizione.

## Che cosa ti serve

Dal Capitolo 1 ti servono il [[multiplication-principle|principio di moltiplicazione]] e l'[[addition-principle|principio di addizione]], e i [[school-subset|sottoinsiemi]] di un insieme. Dal Capitolo 2 ti serve il [[n-factorial|fattoriale]] $n!$, e dal Capitolo 3 i [[binomial-coefficient-school|coefficienti binomiali]] $\binom{n}{k}$. Una dimostrazione nella @sec:inx-three usa il [[binomial-theorem-school|teorema binomiale]] del Capitolo 5. Da S13, Capitolo 7, ti serve il [[complementary-event|complementare]] di un evento, «non A», con probabilità $1 - P(A)$. Questo capitolo usa la stessa idea per i conteggi.
