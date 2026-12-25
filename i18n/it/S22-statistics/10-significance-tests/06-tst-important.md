---
title: "Significativo non vuol dire importante"
source: content/S22-statistics/10-significance-tests/06-tst-important.md
source_hash: "ef388e2c"
translator: agent
reviewed_by: ""
---

La parola «significativo» nel linguaggio quotidiano significa «grande» o «che merita attenzione». In statistica significa solo «difficile da spiegare con il caso». Questa sezione mostra tre modi in cui i due significati si separano.

## Campioni grandi trovano effetti piccoli

::: example ex:tst-million (Un milione di lanci)
Una moneta viene lanciata $n = 1\,000\,000$ volte e dà 501 000 teste. Quindi $\hat{p} = 0.501$. Sotto $H_0\colon p = 0.5$ l'errore standard è $\sqrt{0.25/1\,000\,000} = 0.0005$, e
$$ z = \frac{0.501 - 0.5}{0.0005} = 2 . $$
Il valore p bilaterale è $2\bigl(1 - \Phi(2)\bigr) \approx 0.046$, significativo al 5%. Ma l'intervallo al 95% per $p$ è $0.501 \pm 1.96 \cdot 0.0005$, da 0.50002 a 0.50198. La moneta è sbilanciata al massimo di 0.2 punti percentuali, e questo non interessa a nessuno che lanci una moneta.
:::

La statistica $z$ è la differenza divisa per l'errore standard, e l'errore standard si riduce come $\frac{1}{\sqrt{n}}$ per la @prop:sdi-square-root. Quindi per una differenza fissa $\hat{p} - p_0 \neq 0$, il valore $|z|$ cresce come $\sqrt{n}$. Con dati sufficienti, ogni differenza diventa significativa, per piccola che sia. Un valore p misura la forza dell'evidenza, non l'entità dell'effetto.

Perciò riporta l'entità dell'effetto con un intervallo di confidenza, come nel Capitolo 9, e non solo il valore p. Così chi legge può decidere se l'effetto è rilevante.

::: pitfall
Il contrario accade altrettanto spesso. Un piccolo studio può trovare un effetto grande che non è significativo, perché l'errore standard è grande. «Non significativo» in un piccolo studio non significa «nessun effetto». Può significare che lo studio aveva una bassa potenza, come nella Sezione 5.
:::

## Molti test

Supponiamo che uno studio cerchi un legame tra 20 alimenti e il mal di testa, e che nessuno di questi alimenti abbia un legame. Ogni test ha livello 0.05. Qual è la probabilità che almeno un test sia significativo?

::: proposition prop:tst-many (Molti test)
Esegui $k$ test indipendenti, ciascuno con probabilità $\alpha$ di un errore di tipo I, e supponi che ogni ipotesi nulla sia vera. Allora la probabilità che almeno un test dia un risultato significativo è $1 - (1 - \alpha)^k$.
:::

::: proof
Ogni test non è significativo con probabilità $1 - \alpha$. Per test al livello $\alpha$ ciò vale approssimativamente, per la @prop:tst-type-one. I test sono indipendenti, quindi la probabilità che tutti e $k$ non siano significativi è il prodotto $(1 - \alpha)^k$. L'evento «almeno uno è significativo» è il complementare di «nessuno è significativo», quindi la sua probabilità è $1 - (1 - \alpha)^k$.
:::

Per 20 test al livello 0.05 la probabilità è $1 - 0.95^{20} \approx 0.64$. Quindi è più probabile trovare un alimento «significativo» che non trovarne, anche quando nessun alimento ha alcun effetto. La @fig:tst-many mostra la probabilità per 1 a 30 test.

::: figure fig:tst-many {fig=s22-tst-many width=1}
La probabilità di almeno un risultato significativo tra $k$ test indipendenti al livello 0.05, quando ogni ipotesi nulla è vera. È 0.05 per un test, 0.23 per 5 test e 0.64 per 20 test.
:::

::: pitfall
Uno studio che riporta un risultato significativo su molti test, senza dire quanti test ha eseguito, può trarre in inganno. Chiedi quanti confronti sono stati fatti. Un risultato trovato in questo modo richiede un nuovo studio, con nuovi dati, per verificarlo.
:::

## Ciò che un test non può vedere

Un test misura solo l'errore casuale. Suppone che i dati siano un campione casuale, oppure che i gruppi siano stati formati a caso. Se il campione ha una [[selection-bias|distorsione da selezione]] o una [[nonresponse-bias|distorsione da mancata risposta]], un valore p piccolo non la corregge. Se i dati provengono da uno [[observational-study|studio osservazionale]], una differenza significativa può derivare da una [[confounding-variable|variabile confondente]], non dalla causa che abbiamo in mente. Un test dice «probabilmente non è il caso». Non dice perché.

::: check chk:tst-important
1. Uno studio su 50 000 alunni rileva che gli alunni che fanno colazione ottengono 0.3 punti in più in una prova da 100 punti, con $p = 0.001$. L'effetto è significativo? È importante?
2. Vengono eseguiti dieci test indipendenti al livello 0.05, e tutte e dieci le ipotesi nulle sono vere. Qual è la probabilità di almeno un risultato significativo?
3. Perché un intervallo di confidenza è spesso più utile di un valore p?
:::
