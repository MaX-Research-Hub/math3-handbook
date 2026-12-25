---
title: "Leggere i valori p"
source: content/S22-statistics/11-mistakes/04-mis-pvalue.md
source_hash: "b7362cc4"
translator: agent
reviewed_by: ""
---

Uno studio riporta un risultato [[statistically-significant|significativo]] con valore p 0.03. Qual è la probabilità che la sua ipotesi nulla sia vera? La risposta che viene spontanea, 0.03 o al massimo 0.05, è sbagliata. Questa sezione mostra perché, con il conteggio di S21.

## Il valore p non è la probabilità che l'ipotesi nulla sia vera

Il [[p-value-school|valore p]] è una probabilità calcolata supponendo che $H_0$ sia vera (@def:tst-pvalue). La probabilità che $H_0$ sia vera, dato il nostro risultato, è una probabilità condizionale diversa, e S21 ha mostrato che $P(A \mid B)$ e $P(B \mid A)$ possono essere molto distanti. Un risultato positivo di un test medico può essere molto probabilmente un [[false-positive|falso positivo]] quando la malattia è rara (@ex:bay-table). Lo stesso accade per i test di significatività.

::: example ex:mis-thousand (Mille test)
I numeri di questo esempio sono inventati. In un campo di ricerca si verificano 1000 ipotesi nulle in un anno. In 100 di esse c'è un effetto reale, e nelle altre 900 $H_0$ è vera. Ogni test usa il livello $\alpha = 0.05$. La [[power-of-a-test|potenza]] di ogni test contro il suo effetto reale è 0.8. Allora 80 dei 100 effetti reali danno un risultato significativo. Circa il 5% delle 900 ipotesi nulle vere dà comunque un risultato significativo, cioè 45 test. Ci sono quindi $80 + 45 = 125$ risultati significativi, e 45 di essi provengono da un'$H_0$ vera (@fig:mis-pvalue). Ciò corrisponde a $\frac{45}{125} = 36\%$, non al 5%.
:::

::: figure fig:mis-pvalue {fig=s22-mis-pvalue width=1}
I 1000 test inventati dell'@ex:mis-thousand, un quadrato per ogni test. Dei 125 risultati significativi, 80 provengono da effetti reali e 45 da ipotesi nulle vere.
:::

La quota di effetti reali tra tutte le ipotesi gioca il ruolo della [[base-rate|probabilità di base]] di S21.

::: proposition prop:mis-false-share (Risultati significativi da ipotesi nulle vere)
Tra molte ipotesi verificate, supponiamo che una frazione $f$ con $0 < f < 1$ abbia un effetto reale, cioè che $H_0$ sia falsa. Ogni test usa il livello $\alpha$ e ha potenza $w$ contro gli effetti reali. Allora la frazione dei risultati significativi che provengono da un'$H_0$ vera è
$$ \frac{(1 - f)\,\alpha}{(1 - f)\,\alpha + f\,w} . $$
:::

::: proof
Le ipotesi siano $N$. In media, $(1 - f)N\alpha$ delle $(1 - f)N$ ipotesi nulle vere e $fNw$ dei $fN$ effetti reali danno un risultato significativo. La frazione dei risultati significativi che provengono da un'$H_0$ vera è $\frac{(1 - f)N\alpha}{(1 - f)N\alpha + fNw}$. Semplifica per $N$.
:::

Con $f = 0.1$, $\alpha = 0.05$ e $w = 0.8$ la formula dà $\frac{0.045}{0.045 + 0.08} = 0.36$, come nell'esempio. La @fig:mis-prior mostra la frazione al variare di $f$ da 0.01 a 0.5. Quando gli effetti reali sono rari, la maggior parte dei risultati significativi proviene da ipotesi nulle vere. Studi piccoli, con una potenza ridotta, peggiorano la situazione. Con $w = 0.2$ e $f = 0.1$ la frazione è $\frac{0.045}{0.045 + 0.02} \approx 0.69$.

::: figure fig:mis-prior {fig=s22-mis-prior width=0.8}
La frazione dei risultati significativi che provengono da ipotesi nulle vere, secondo la @prop:mis-false-share, in funzione della frazione $f$ di ipotesi con effetto reale, per $\alpha = 0.05$ e potenza 0.8 o 0.2.
:::

Nel 2005 John Ioannidis usò questo calcolo, e con altri fattori, come la distorsione di uno studio, in un articolo intitolato «Why most published research findings are false» [@ioannidis2005].

## Molti test e la correzione di Bonferroni

Il Capitolo 10 ha mostrato un secondo pericolo. Con $k$ test indipendenti al livello $\alpha$, tutti con $H_0$ vera, la probabilità di almeno un risultato significativo è $1 - (1 - \alpha)^k$ (@prop:tst-many). Per 20 test al livello 0.05 è circa 0.64. Uno studio che cerca un legame tra 20 alimenti e una malattia, e riporta solo quello significativo, ha scoperto poco.

La correzione più semplice usa un livello più piccolo per ogni test.

::: definition def:mis-bonferroni (Correzione di Bonferroni)
Per eseguire $k$ test con un livello complessivo $\alpha$, la **correzione di Bonferroni** usa il livello $\frac{\alpha}{k}$ per ogni test. Un risultato è chiamato significativo solo se il suo valore p è minore di $\frac{\alpha}{k}$.
:::

La correzione funziona anche quando i test non sono indipendenti. Si basa su una limitazione della probabilità di un'unione.

::: proposition prop:mis-union (Limitazione della probabilità di un'unione)
Per eventi qualsiasi $A_1, \ldots, A_k$,
$$ P(A_1 \cup \cdots \cup A_k) \leq P(A_1) + \cdots + P(A_k) . $$
:::

::: proof
Procediamo per induzione su $k$. Per $k = 1$ i due membri sono uguali. Supponiamo che l'enunciato valga per $k - 1$ eventi, e sia $B = A_1 \cup \cdots \cup A_{k-1}$. Per la @prop:eql-at-most, applicata a due eventi,
$$ P(B \cup A_k) \leq P(B) + P(A_k) \leq P(A_1) + \cdots + P(A_{k-1}) + P(A_k) , $$
dove il secondo passo usa l'enunciato per $k - 1$ eventi. Quindi l'enunciato vale per $k$ eventi.
:::

::: proposition prop:mis-bonferroni (La correzione di Bonferroni mantiene il livello)
Esegui $k$ test, ciascuno con probabilità al massimo $\frac{\alpha}{k}$ di un risultato significativo quando la sua $H_0$ è vera. Se tutte le $k$ ipotesi nulle sono vere, la probabilità di almeno un risultato significativo è al massimo $\alpha$.
:::

::: proof
Sia $A_i$ l'evento che il test $i$ dia un risultato significativo. Allora $P(A_i) \leq \frac{\alpha}{k}$ per ogni $i$. «Almeno un risultato significativo» è l'unione degli $A_i$. Per la @prop:mis-union la sua probabilità è al massimo $k \cdot \frac{\alpha}{k} = \alpha$.
:::

La dimostrazione non usa l'indipendenza. Il prezzo è una perdita di potenza: ogni test richiede prove più forti. Con 20 test e $\alpha = 0.05$, ogni test usa il livello 0.0025. Il nome deriva da Carlo Emilio Bonferroni, che dimostrò disuguaglianze per la probabilità di un'unione di eventi nel 1936 [@bonferroni1936].

::: pitfall pit:mis-hidden-tests (Test che nessuno riporta)
La correzione richiede il numero vero di test. Un gruppo di ricerca che prova 20 modi di misurare un risultato e riporta solo quello che ha funzionato ha eseguito 20 test, anche se il suo articolo ne mostra uno. Una rivista che pubblica solo risultati significativi nasconde nello stesso modo gli studi che non hanno trovato nulla.
:::

Nel 2016 l'American Statistical Association pubblicò una dichiarazione sui valori p [@wasserstein2016]. La dichiarazione afferma che un valore p non misura né la probabilità che l'ipotesi sia vera, come spiega questa sezione, né l'entità di un effetto (@sec:tst-important).

::: check chk:mis-pvalue
1. Nell'@ex:mis-thousand, porta il numero di effetti reali a 500 su 1000. Trova la frazione dei risultati significativi che provengono da un'$H_0$ vera.
2. Uno studio esegue 50 test con la correzione di Bonferroni e il livello complessivo 0.05. Quale livello usa ogni test?
3. Un giornale scrive: «Il valore p era 0.01, quindi c'è il 99% di probabilità che il farmaco funzioni.» Spiega l'errore.
:::
