---
title: Esercizi
source: content/S21-counting-and-probability/08-given-information/exercises.md
source_hash: "48711076"
translator: agent
reviewed_by: ""
---

::: exercise exr:cnd-die {level=1}
Si lancia un dado e si scopre che il numero ottenuto è maggiore di 3. Trova la probabilità che sia (a) pari, (b) un sei. Poi trova la probabilità che il numero sia maggiore di 3, sapendo che è pari.
:::

::: exercise exr:cnd-cards {level=1}
Da un mazzo di 52 carte se ne estrae una. Trova (a) $P(\text{cuori} \mid \text{rosso})$, (b) $P(\text{rosso} \mid \text{cuori})$, (c) $P(\text{asso} \mid \text{non una figura})$, (d) $P(\text{figura} \mid \text{non un asso})$.
:::

::: exercise exr:cnd-numbers {level=1}
Per due eventi, $P(A) = 0.6$, $P(B) = 0.5$ e $P(A \cap B) = 0.3$. Trova $P(A \mid B)$, $P(B \mid A)$, $P(A^{c} \mid B)$ e $P(A \mid B^{c})$.
:::

::: exercise exr:cnd-pets {level=1}
Una classe di 30 alunni ha 15 ragazze e 15 ragazzi. Tra le ragazze, 8 hanno un animale domestico, e tra i ragazzi, 4 ne hanno uno. Costruisci una tabella della classe. Si sceglie un alunno a caso. Trova $P(\text{animale} \mid \text{ragazza})$, $P(\text{ragazza} \mid \text{animale})$ e $P(\text{animale} \mid \text{ragazzo})$.
:::

::: exercise exr:cnd-two-cards {level=1}
Si pescano due carte senza reinserimento. Usa la regola del prodotto per trovare la probabilità che (a) entrambe siano rosse, (b) entrambe siano picche, (c) la prima sia rossa e la seconda sia nera.
:::

::: exercise exr:cnd-sum-ten {level=1}
Si lanciano due dadi, uno rosso e uno blu. Trova $P(\text{somma } 10 \mid \text{il dado rosso mostra } 6)$ e $P(\text{il dado rosso mostra } 6 \mid \text{somma } 10)$.
:::

::: exercise exr:cnd-firms {level=1}
Un negozio compra le sue lampadine da due fornitori: il 70% dal fornitore 1 e il 30% dal fornitore 2. Tra le lampadine del fornitore 1 l'1% è difettoso, e tra quelle del fornitore 2, il 4%. Disegna il diagramma ad albero e trova la probabilità che una lampadina del negozio sia difettosa.
:::

::: exercise exr:cnd-boys {level=2}
Una famiglia ha due figli, e le quattro combinazioni MM, MF, FM e FF sono equiprobabili. Trova la probabilità che ci siano due figli maschi, sapendo (a) che almeno un figlio è maschio, (b) che il figlio minore è maschio. Trova anche la probabilità che ci sia un maschio e una femmina, sapendo che almeno un figlio è femmina.
:::

::: exercise exr:cnd-hearts-again {level=2}
Si pescano tre carte. Trova la probabilità di ottenere tre cuori quando ogni carta viene reinserita prima della pesca successiva. Poi trova la probabilità di ottenere almeno un cuore quando le carte non vengono reinserite.
:::

::: exercise exr:cnd-blue {level=2}
Un sacchetto ha 4 gettoni rossi e 6 blu, e se ne estraggono 3 senza reinserimento. Usa la regola del prodotto per trovare la probabilità che tutti e tre siano blu, e verifica la risposta contando, come nel Capitolo 7. Trova anche la probabilità di ottenere esattamente un gettone rosso.
:::

::: exercise exr:cnd-firm-back {level=2}
Nell'@exr:cnd-firms, una lampadina del negozio è difettosa. Trova la probabilità che provenga dal fornitore 2. Confronta la risposta con il 30% delle lampadine vendute dal fornitore 2.
:::

::: exercise exr:cnd-raise {level=2}
Sia $P(A) > 0$ e $P(B) > 0$. Dimostra che se $P(A \mid B) > P(A)$, allora $P(B \mid A) > P(B)$. Enuncia il risultato a parole.
:::

::: exercise exr:cnd-subset {level=2}
Sia $A \subseteq B$ e $P(B) > 0$. Dimostra che $P(A \mid B) = \frac{P(A)}{P(B)}$ e, se $P(A) > 0$, che $P(B \mid A) = 1$. Usa la prima regola per trovare la probabilità di ottenere un sei con un dado, sapendo che il numero è almeno 5.
:::

::: exercise exr:cnd-product-even {level=2}
Si lanciano due dadi e il prodotto dei due numeri è pari. Trova la probabilità che entrambi i numeri siano pari.
:::

::: exercise exr:cnd-simpson {level=3}
Due scuole insegnano un corso base e un corso avanzato. Ecco i dati degli alunni promossi. Nella scuola A, 80 su 100 hanno superato il corso base e 10 su 20 hanno superato il corso avanzato. Nella scuola B, 17 su 20 hanno superato il corso base e 60 su 100 hanno superato il corso avanzato. Dimostra che la scuola B ha un tasso di promozione più alto in ciascun corso, ma la scuola A ha un tasso di promozione più alto nel complesso. Spiega questo fenomeno con la formula della probabilità totale.
:::

::: exercise exr:cnd-three-cards {level=3}
In un cappello ci sono tre carte. Una è rossa su tutti e due i lati, una è bianca su tutti e due i lati, e una è rossa da un lato e bianca dall'altro. Si pesca una carta a caso e la si mette sul tavolo con un lato verso l'alto. Il lato visibile è rosso. Trova la probabilità che anche l'altro lato sia rosso.
:::

::: exercise exr:cnd-urn {level=3}
Un sacchetto ha $r$ gettoni rossi e $b$ gettoni blu. Si estrae un gettone, che viene rimesso nel sacchetto insieme ad altri $c$ gettoni del suo colore. Poi si estrae un secondo gettone. Dimostra che il secondo gettone è rosso con probabilità $\frac{r}{r + b}$, la stessa del primo.
:::

::: exercise exr:cnd-chain {level=4}
Dimostra per induzione su $n$ che per eventi $A_1, \dots, A_n$ con $P(A_1 \cap \dots \cap A_{n-1}) > 0$,
$$ P(A_1 \cap \dots \cap A_n) = P(A_1) \cdot P(A_2 \mid A_1) \cdot P(A_3 \mid A_1 \cap A_2) \cdots P(A_n \mid A_1 \cap \dots \cap A_{n-1}). $$
Usa la regola per trovare la probabilità che le prime cinque carte di un mazzo mescolato non contengano alcun asso, e verifica la risposta con i coefficienti binomiali.
:::

## Parliamone

1. La maggior parte delle persone che vincono una lotteria compra un biglietto ogni settimana. Comprare ogni settimana rende probabile la vincita? Scrivi le due probabilità condizionate che la frase confonde.
2. Una madre di due figli dice: «Almeno uno dei miei figli è una ragazza.» Un'altra madre di due figli passa accompagnata da una ragazza, sua figlia, e tu non sai se sia la maggiore o la minore. Le due notizie sono la stessa cosa? La probabilità che le figlie siano due è diversa?
3. Le compagnie di assicurazione fanno pagare di più i guidatori giovani, perché la probabilità di un incidente, data l'età del guidatore, è più alta. È giusto usare una condizione che il guidatore non può cambiare? Quali condizioni accetteresti?
4. Progetto. Con la tua classe, scegli due domande a risposta sì o no, come «Hai un fratello o una sorella?» e «Vai a scuola a piedi?». Raccogli le risposte in una tabella. Trova le due probabilità condizionate di una risposta data l'altra e spiega a parole che cosa dice ciascuna.
