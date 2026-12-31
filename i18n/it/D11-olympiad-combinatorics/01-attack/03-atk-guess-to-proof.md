---
title: Dalla congettura alla dimostrazione
source: content/D11-olympiad-combinatorics/01-attack/03-atk-guess-to-proof.md
source_hash: "fc98a006"
translator: agent
reviewed_by: ""
---

Una congettura letta in una tabella ci dice che cosa è vero; una dimostrazione deve dire perché. In combinatoria il ponte abituale è una ricorrenza: la risposta per $n$ si ricava dalle risposte per valori più piccoli, e l'[[proof-by-induction|induzione]] dimostra la congettura. La ricorrenza nasce dalla struttura del problema, non dalla tabella: cerchiamo una copia più piccola del problema dentro quello più grande.

## Un giro del cerchio

Gioca con $2n$ persone. Al primo giro del cerchio, le persone $2, 4, \dots, 2n$ escono, e il turno torna alla persona 1, che viene saltata. Le persone che restano sono $1, 3, 5, \dots, 2n - 1$, e il gioco prosegue esattamente come un gioco con $n$ persone, ripartendo dalla prima di loro. Cambiano solo i nomi: la persona chiamata $k$ nel gioco piccolo è la persona $2k - 1$ in quello grande.

Con $2n + 1$ persone, il primo giro elimina $2, 4, \dots, 2n$, e la persona dopo $2n + 1$ è la persona 1, che esce subito dopo. Le persone che restano sono $3, 5, \dots, 2n + 1$, e la prossima da saltare è 3. Anche questo è un gioco con $n$ persone, in cui la persona chiamata $k$ è $2k + 1$.

::: lemma lem:atk-josephus-rec (La ricorrenza di dimezzamento)
Per ogni $n \ge 1$,
$$ J(2n) = 2J(n) - 1 \qquad \text{e} \qquad J(2n + 1) = 2J(n) + 1 , $$
con $J(1) = 1$.
:::

::: proof
Per i due paragrafi precedenti, un giro del cerchio trasforma il gioco con $2n$ persone nel gioco con $n$ persone con la rinumerazione $k \mapsto 2k - 1$. Trasforma il gioco con $2n + 1$ persone nel gioco con $n$ persone con la rinumerazione $k \mapsto 2k + 1$. La persona che resta nel gioco piccolo è $J(n)$, quindi quella che resta nel gioco grande è $2J(n) - 1$ oppure $2J(n) + 1$. Con una sola persona, quella persona sopravvive.
:::

::: proposition prop:atk-josephus (Il sopravvissuto)
Se $n = 2^m + l$ con $m \ge 0$ e $0 \le l < 2^m$, allora $J(n) = 2l + 1$.
:::

::: proof
Procediamo per induzione su $m$. Per $m = 0$ si ha $n = 1$, $l = 0$ e $J(1) = 1$. Sia $m \ge 1$ e supponi l'enunciato per $m - 1$. Se $l$ è pari, allora $n = 2k$ con $k = 2^{m-1} + l/2$ e $0 \le l/2 < 2^{m-1}$. Per il @lem:atk-josephus-rec e l'ipotesi induttiva,
$$ J(n) = 2J(k) - 1 = 2\left(2 \cdot \tfrac{l}{2} + 1\right) - 1 = 2l + 1 . $$
Se $l$ è dispari, allora $n = 2k + 1$ con $k = 2^{m-1} + (l - 1)/2$ e $0 \le (l - 1)/2 < 2^{m-1}$, e
$$ J(n) = 2J(k) + 1 = 2\left(2 \cdot \tfrac{l - 1}{2} + 1\right) + 1 = 2l + 1 . $$
:::

::: lean prop:atk-josephus
:::

La dimostrazione segue la forma del problema: un giro del cerchio lo dimezza. La nostra induzione è su $m$, il numero di cifre binarie di $n$ meno uno, poiché dimezzare $n$ elimina una cifra binaria. Gli esercizi mostrano che $J(n)$ ha una descrizione elegante in base 2.

## Il problema della bilancia

Il problema successivo è il Problema 4 delle Olimpiadi Internazionali di Matematica del 2011, tenutasi ad Amsterdam [@imo2011].

::: example ex:atk-balance-problem (IMO 2011, Problema 4)
Sia $n \ge 1$. Abbiamo una bilancia e $n$ pesi di $1, 2, 4, \dots, 2^{n-1}$ unità. Poni i pesi sulla bilancia uno alla volta: a ogni passo scegli uno dei pesi non ancora collocati e mettilo sul piatto sinistro o su quello destro. Il piatto destro non deve mai essere più pesante del sinistro. In quanti modi possiamo collocare tutti i pesi?
:::

**Leggi il problema.** Un modo di collocare i pesi è un ordine degli $n$ pesi insieme a un piatto per ciascun peso, e due modi differiscono se differisce l'ordine o un piatto. La condizione deve valere dopo ogni passo, non solo alla fine. La risposta è un numero $f(n)$ per ogni $n$, quindi cerchiamo una formula.

**Casi piccoli.** Per $n = 1$ l'unico peso deve andare a sinistra: $f(1) = 1$. Per $n = 2$, disegna tutte le scelte come un albero, come nella @fig:atk-balance-tree. Se il peso 2 viene prima, deve andare a sinistra, e poi il peso 1 può andare su qualsiasi piatto, poiché $2 > 1$. Se il peso 1 viene prima, deve andare a sinistra, e poi anche il peso 2 deve andare a sinistra, poiché $2 > 1$. Quindi $f(2) = 3$.

::: figure fig:atk-balance-tree {fig=d11-atk-balance-tree}
Tutte le collocazioni dei pesi 1 e 2. Ogni livello dell'albero è un passo. Un passo che rende il piatto destro più pesante chiude il ramo con una croce. Tre rami arrivano alla fine, quindi $f(2) = 3$.
:::

Per $n = 3$ l'albero è troppo grande per essere disegnato comodamente, e qui un programma aiuta. Il programma `Balance` in `examples/D11/smallcases` prova ogni ordine e ogni piatto, e interrompe un ramo appena il piatto destro diventa più pesante.

```go file=examples/D11/smallcases/smallcases.go region=balance
used := make([]bool, n)
var count func(placed, left, right int) int
count = func(placed, left, right int) int {
    if placed == n {
        return 1 // every weight is on the balance: one more way
    }
    ways := 0
    for i := 0; i < n; i++ {
        if used[i] {
            continue
        }
        used[i] = true
        w := 1 << i
        ways += count(placed+1, left+w, right) // weight i on the left pan
        if right+w <= left {
            ways += count(placed+1, left, right+w) // weight i on the right pan, if it may go there
        }
        used[i] = false
    }
    return ways
}
return count(0, 0, 0)
```

dà la tabella della @fig:atk-table.

::: figure fig:atk-table {fig=d11-atk-table}
Il numero $f(n)$ di modi per collocare i pesi $1, 2, \dots, 2^{n-1}$, trovato dal programma per $n \le 6$. Ogni voce è la precedente moltiplicata per un dispari, e i dispari seguono l'ordine: 3, 5, 7, 9, 11.
:::

**La congettura.** I numeri $1, 3, 15, 105, 945$ crescono in fretta, quindi guardiamo i rapporti: $3, 5, 7, 9$. La congettura è
$$ f(n) = 1 \cdot 3 \cdot 5 \cdots (2n - 1) , $$
il prodotto dei primi $n$ dispari. Il rapporto $f(n)/f(n-1) = 2n - 1$ suggerisce come potrebbe procedere una dimostrazione: da una collocazione di $n - 1$ pesi dovremmo ottenere esattamente $2n - 1$ collocazioni di $n$ pesi. Cerchiamo quindi un peso da aggiungere e $2n - 1$ modi per aggiungerlo.

**La struttura.** Prima di aggiungere un peso dobbiamo capire meglio la condizione. I pesi sono potenze di 2, e una potenza di 2 è maggiore della somma di tutte le potenze di 2 più piccole: $2^k > 2^{k-1} + \dots + 2 + 1 = 2^k - 1$. Quindi il peso più grande sulla bilancia decide quale piatto è più pesante.

::: lemma lem:atk-heaviest (Il peso più pesante decide)
In qualsiasi momento dopo il primo passo, il piatto destro non è più pesante del sinistro se e solo se il peso più pesante sulla bilancia si trova sul piatto sinistro.
:::

::: proof
Sia $2^k$ il peso più pesante sulla bilancia. Gli altri pesi sulla bilancia sono potenze di 2 distinte minori di $2^k$, quindi insieme pesano al massimo $2^{k-1} + \dots + 1 = 2^k - 1 < 2^k$. Se $2^k$ è a sinistra, il piatto sinistro pesa almeno $2^k$ e il piatto destro meno di $2^k$, quindi il piatto destro è più leggero. Se $2^k$ è a destra, lo stesso ragionamento mostra che il piatto sinistro è più leggero.
:::

Quindi la regola del problema è: a ogni momento, il peso più pesante collocato finora è a sinistra.

**Quale peso aggiungere?** Il peso più pesante è una cattiva scelta. Una volta collocato, è il peso più pesante sulla bilancia per il resto del processo, quindi cambia la regola per ogni peso successivo. Il peso più leggero, 1, è l'opposto. Non è mai il peso più pesante sulla bilancia, tranne quando viene collocato per primo, quindi non cambia niente per gli altri pesi. Questo è il peso da aggiungere.

::: proposition prop:atk-balance (Il problema della bilancia)
Il numero di modi per collocare i pesi $1, 2, 4, \dots, 2^{n-1}$ è
$$ f(n) = 1 \cdot 3 \cdot 5 \cdots (2n - 1) . $$
:::

::: proof
Confrontiamo prima due problemi. Collocare i pesi $2, 4, \dots, 2^{n-1}$ equivale a collocare $1, 2, \dots, 2^{n-2}$: dimezza ogni peso, e i confronti non cambiano. Quindi ci sono $f(n - 1)$ modi per collocare gli $n - 1$ pesi più pesanti.

Prendi una collocazione valida di tutti gli $n$ pesi ed elimina il passo che colloca il peso 1. Ciò che resta è una collocazione dei pesi $2, 4, \dots, 2^{n-1}$. È valida: a ogni momento il peso più pesante sulla bilancia, escluso il peso 1, è lo stesso di prima, e per il @lem:atk-heaviest era a sinistra. (Nel momento in cui il peso 1 era l'unico peso sulla bilancia, la collocazione più breve non ha nulla sulla bilancia, e non c'è nulla da verificare.)

Viceversa, prendi una collocazione valida degli $n - 1$ pesi più pesanti. I suoi passi sono un elenco di $n - 1$ collocazioni, e possiamo inserire il peso 1 in $n$ posizioni: prima del primo passo, tra due passi, o dopo l'ultimo. Se lo inseriamo per primo, è il peso più pesante sulla bilancia, quindi per il @lem:atk-heaviest deve andare a sinistra: 1 modo. Se lo inseriamo in una delle altre $n - 1$ posizioni, un peso più pesante è già sulla bilancia. Il peso più pesante è allora lo stesso che senza il peso 1, e il peso 1 può andare su qualsiasi piatto: 2 modi. Gli altri passi restano validi, poiché il peso 1 non è mai il peso più pesante dopo che un peso più pesante è già stato collocato.

Queste due applicazioni sono inverse l'una dell'altra. Quindi ogni collocazione valida dei pesi più pesanti dà esattamente $1 + 2(n - 1) = 2n - 1$ collocazioni valide di tutti i pesi, e ogni collocazione valida di tutti i pesi nasce una volta sola. Quindi $f(n) = (2n - 1) f(n - 1)$ per $n \ge 2$, e con $f(1) = 1$ l'induzione dà la formula.
:::

La dimostrazione spiega la tabella: il fattore $2n - 1$ è il numero di posti per il peso più leggero, contato con i suoi piatti. La tabella ha dato il rapporto, il rapporto ha chiesto un peso da aggiungere in $2n - 1$ modi, e il lemma ha detto quale peso.

## Lo stesso schema altrove

Il Capitolo 6 di D1 conta le regioni formate da $n$ rette in posizione generale nello stesso modo (@prop:lines-regions): una tabella, un'ipotesi e una dimostrazione che aggiunge l'ultima retta. La Sezione 5 fa lo stesso per la circonferenza, dove l'oggetto da aggiungere è una corda.

::: pitfall pit:atk-induction-wrong-object
Un'induzione deve aggiungere l'oggetto giusto, nel modo giusto. Una dimostrazione che parte da una configurazione di grandezza $n - 1$, aggiunge un oggetto e ottiene «ogni» configurazione di grandezza $n$ deve verificare che ogni configurazione di grandezza $n$ nasca così. Nel problema della bilancia questo è il passo «elimina il peso 1»: mostra che ogni collocazione di $n$ pesi deriva da una collocazione di $n - 1$ pesi. Una dimostrazione che costruisce soltanto collocazioni nuove da quelle vecchie ne conta alcune, e potrebbe dimenticarne altre.
:::

::: check chk:atk-guess-to-proof
1. Usa il @lem:atk-josephus-rec per calcolare $J(20)$ da $J(10) = 5$, e $J(21)$.
2. La collocazione «4 a sinistra, poi 2 a destra» dei pesi 2 e 4 è valida. Elenca le 5 collocazioni dei pesi 1, 2 e 4 che la dimostrazione della @prop:atk-balance costruisce a partire da essa, e verifica che ciascuna sia valida.
3. In quante collocazioni valide di $1, 2, 4$ il peso 1 è collocato per primo?
:::
