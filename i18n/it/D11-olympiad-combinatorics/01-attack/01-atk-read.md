---
title: Leggi il problema
source: content/D11-olympiad-combinatorics/01-attack/01-atk-read.md
source_hash: "e850f3a7"
translator: agent
reviewed_by: ""
---

Molti tentativi falliti falliscono nei primi cinque minuti. Si legge il problema una volta, si comincia a calcolare e un'ora dopo si scopre che il lavoro risponde a un'altra domanda. Il rimedio è leggere con calma. G. Pólya suddivide il lavoro su un problema in quattro fasi: comprendere il problema, elaborare un piano, eseguire il piano, guardare indietro [@polya2014]. La @fig:atk-polya-loop le disegna come un ciclo, dato che un piano che fallisce ti rimanda al problema.

::: figure fig:atk-polya-loop {fig=d11-atk-polya-loop}
Le quattro fasi del lavoro su un problema, secondo Pólya. Il lavoro gira in tondo e la freccia tratteggiata è il piano che fallisce e va rifatto. Gran parte di questo capitolo riguarda i primi due riquadri.
:::

Per comprendere un problema, poni tre domande e scrivi le risposte.

1. Che cosa è dato? Elenca gli oggetti, i numeri e le condizioni. Assegna a ogni oggetto una lettera.
2. Che cosa si chiede? Un numero, una dimostrazione che qualcosa è vero, tutti gli oggetti con una data proprietà, una strategia in un gioco?
3. Quale forma ha la risposta? Un numero, una formula in $n$, un insieme di valori di $n$, un sì o un no con una motivazione?

Scrivere le risposte richiede un minuto, e quel minuto è speso bene. In questa sezione leggiamo lentamente un problema e lo risolviamo, lasciando visibili anche le false partenze.

## Una festa di cinque coppie

::: example ex:atk-handshake (Il problema della stretta di mano)
Il signore e la signora Smith invitano quattro coppie a una festa, così sono presenti dieci persone. Alcune di esse si stringono la mano. Nessuno stringe la propria mano o quella del proprio compagno, e nessuna coppia di persone si stringe la mano due volte. Alla fine il signor Smith chiede a ciascuna delle altre nove persone quante mani ha stretto, e riceve nove risposte diverse. Quante mani ha stretto la signora Smith?
:::

È un vecchio rompicapo, raccontato in molti libri. La prima reazione è che i dati sono troppo pochi: non sappiamo chi ha stretto la mano a chi. Questa reazione è un invito a rileggere.

**Che cosa è dato.** Ci sono dieci persone: cinque coppie, tra cui gli Smith. Una stretta di mano unisce due persone che non sono partner. Nove persone, tutte tranne il signor Smith, hanno dato nove numeri diversi. Il signore Smith stesso non ha dato risposta, quindi il suo conteggio è sconosciuto.

**Che cosa si chiede.** Un numero: quante mani ha stretto la signora Smith. La domanda dà per scontato che questo numero sia lo stesso in ogni festa che soddisfa le condizioni. Quindi la risposta è un singolo numero, e la dimostrazione deve mostrare che ogni festa possibile dà quel numero.

**Quale forma ha la risposta.** Il numero di strette di mano di una persona. Ognuno può stringere al massimo 8 mani: le 10 persone, meno la persona stessa e il partner. Quindi la risposta appartiene a $\{0, 1, \dots, 8\}$.

L'ultima osservazione è il primo passo concreto. Nove risposte diverse, ciascuna in un insieme di nove numeri, devono essere i numeri $0, 1, 2, \dots, 8$, ognuno detto una volta. Questo è il principio dei cassetti del Capitolo 4 di D1 usato al contrario: nove oggetti in nove cassetti, nessun cassetto usato due volte: allora ogni cassetto è pieno.

## False partenze

**Un'intuizione.** Le risposte vanno da $0$ a $8$ e $4$ sta in mezzo, così forse la signora Smith ha stretto 4 mani. Può essere giusto, ma non è una ragione. Un valore intermedio è la risposta a molte domande e la risposta sbagliata a molte altre.

**La domanda a cui possiamo rispondere.** Chi ha detto 8 ha stretto la mano a tutti tranne che a se stesso e al partner. Questa è un'informazione forte. Chi ha detto 0 non ha stretto nessuna mano. Questi due fatti possono entrare in conflitto: se l'8 e lo 0 non fossero partner, l'8 avrebbe stretto la mano allo 0, e questo è impossibile. Quindi **chi ha detto 8 e chi ha detto 0 sono partner.**

Questo è il punto di svolta. Le risposte estreme, 8 e 0, ci dicono di più, e abbiamo scoperto come si incastrano. Il Capitolo 4 ne fa un metodo, il principio dell'estremo: guarda prima l'oggetto massimo o quello minimo.

## Risolvi prima una festa più piccola

Prima di continuare con dieci persone, risolviamo lo stesso problema per una festa più piccola. Il signore e la signora Smith invitano una coppia, Anna e Bob, e le tre persone diverse dal signore Smith danno tre risposte diverse. Ciascuno può stringere al massimo $4 - 2 = 2$ mani, quindi le risposte sono $0$, $1$ e $2$.

Per il ragionamento di prima, la persona che ha detto 2 e la persona che ha detto 0 sono partner. Il partner della signora Smith è il signor Smith, che non ha dato nessuna risposta, quindi la signora Smith non è né il 2 né lo 0. Quindi Anna e Bob hanno detto 2 e 0, in un ordine o nell'altro, e la signora Smith ha detto 1. Verifica che una festa così esiste: Anna stringe la mano alla signora e al signor Smith. Allora Anna ha 2, Bob ha 0, la signora Smith ha 1 e il signor Smith ha 1.

Con due coppie invitate le risposte sono $0, 1, 2, 3, 4$. Il 4 e lo 0 sono partner, e non sono la signora Smith. Ora arriva la seconda idea. Chi ha detto 4 ha stretto la mano a tutti tranne che al partner, lo 0. Quindi se mandiamo a casa questa coppia, ogni persona che resta perde esattamente una stretta di mano: quella con il 4. Nessuno di chi resta aveva stretto la mano allo 0. Le risposte delle tre persone interrogate che restano erano $1, 2, 3$, e diventano $0, 1, 2$. Questa è la festa con una coppia invitata, che abbiamo risolto: la signora Smith ha stretto 1 mano nella festa più piccola, quindi 2 mani nella festa con due coppie.

## La soluzione

I due casi piccoli contengono tutta la dimostrazione. Enunciamola per un numero qualsiasi di coppie invitate.

::: proposition prop:atk-handshake (Coppie a una festa)
Il signore e la signora Smith invitano $n \ge 0$ coppie. Nessuno stringe la mano del proprio partner o la propria mano, e nessuna coppia di persone si stringe la mano due volte. Se le $2n + 1$ persone diverse dal signore Smith danno $2n + 1$ numeri diversi quando si chiede loro quante mani hanno stretto, allora la signora Smith ha stretto esattamente $n$ mani.
:::

::: proof
Usiamo [[proof-by-induction|induzione]] su $n$. Per $n = 0$ sono presenti solo gli Smith, e la signora Smith non può stringere la mano al partner, quindi ha stretto $0 = n$ mani.

Sia $n \ge 1$ e supponi l'enunciato per $n - 1$ coppie invitate. Ci sono $2n + 2$ persone, e ciascuna può stringere al massimo $2n$ mani, dato che una persona non stringe né la propria mano né quella del partner. Quindi le $2n + 1$ risposte diverse sono $0, 1, \dots, 2n$, ciascuna data una volta. Sia $P$ la persona che ha detto $2n$ e $Q$ la persona che ha detto $0$.

La persona $P$ ha stretto la mano a tutte le persone tranne $P$ e il partner di $P$. Se $Q$ non fosse il partner di $P$, allora $P$ avrebbe stretto la mano a $Q$, e $Q$ non avrebbe detto 0. Quindi $P$ e $Q$ sono partner. Nessuno dei due è la signora Smith, perché il suo partner è il signor Smith, che non è stato interrogato. Quindi $P$ e $Q$ formano una delle coppie invitate.

Manda a casa $P$ e $Q$ e guarda le $2n$ persone che restano. Ciascuna di loro ha stretto la mano a $P$, dato che solo $Q$ non l'ha fatto, e nessuna di loro ha stretto la mano a $Q$. Quindi ogni conteggio cala di esattamente 1. Le $2n - 1$ persone che restano, diverse dal signore Smith, hanno detto prima $1, 2, \dots, 2n - 1$, ora dicono $0, 1, \dots, 2n - 2$, che sono diverse. La festa più piccola ha $n - 1$ coppie invitate e soddisfa le condizioni, quindi per l'ipotesi induttiva la signora Smith ha stretto $n - 1$ mani in essa. Nella festa completa ne ha stretta una in più, quella di $P$. Quindi ha stretto $n$ mani.
:::

Per la festa del rompicapo, $n = 4$, e la signora Smith ha stretto 4 mani. L'intuizione era giusta, ma solo la dimostrazione ci dice perché. La dimostrazione dice anche di più: l'induzione manda a casa le coppie $8$ e $0$, poi $7$ e $1$, poi $6$ e $2$, poi $5$ e $3$. Fissa anche chi ha stretto la mano a chi, come mostra la @fig:atk-handshake.

::: figure fig:atk-handshake {fig=d11-atk-handshake}
L'unica festa che soddisfa il rompicapo. Ogni persona è contrassegnata con il numero di mani che quella persona ha stretto, e il signor Smith con S. I partner sono seduti uno accanto all'altro, uniti da una linea tratteggiata. Le coppie sono $8$ e $0$, $7$ e $1$, $6$ e $2$, $5$ e $3$, e la signora Smith, contrassegnata 4, con il signor Smith. Due persone si sono strette la mano esattamente quando non sono partner e la somma dei loro numeri è almeno 9, con S contato come 4.
:::

Riguarda i passaggi. Ognuno è nato da una domanda sul testo. La forma della risposta ha dato l'elenco $0, 1, \dots, 8$, e le risposte estreme hanno dato la coppia $8$ e $0$. La risposta mancante del signore Smith ha tenuto la signora Smith fuori da quella coppia, e il caso più piccolo ha fornito l'induzione.

::: pitfall pit:atk-wrong-question
Un errore comune in questo rompicapo è contare il signor Smith tra le persone interrogate. Allora ci sarebbero dieci risposte diverse in $\{0, \dots, 8\}$, e questo è impossibile, e si conclude che il problema è sbagliato. Il problema è giusto; è la lettura che è sbagliata. Prima di decidere che un problema non ha soluzione, rileggilo una volta, parola per parola.
:::

::: remark rem:atk-answer-exists
Il rompicapo promette che il numero non dipende dalla festa. Una soluzione completa dovrebbe anche mostrare che almeno una festa soddisfa le condizioni; altrimenti l'enunciato «la signora Smith ha stretto 4 mani» potrebbe non riguardare nessuna festa. La @fig:atk-handshake mostra una festa così. Un problema che dice «trova» o «quanti» si aspetta entrambe le parti, e la Sezione 6 torna su questo punto.
:::

::: check chk:atk-read
1. Nel rompicapo, perché nessuno può aver stretto 9 mani?
2. Supponi che gli Smith invitino tre coppie e che le sette persone interrogate diano sette risposte diverse. Quante mani ha stretto la signora Smith, e chi sono i partner di chi ha detto 6 e 5?
3. Supponi che il rompicapo dica che il signor Smith ha interrogato tutte le altre nove persone e ha ricevuto le risposte $0, 1, \dots, 8$, ma non dica che nessuno stringe la mano al partner. La risposta è ancora determinata? Prova il caso di una coppia invitata.
:::
