---
title: Casi piccoli e tabelle
source: content/D11-olympiad-combinatorics/01-attack/02-atk-small-cases.md
source_hash: "0ff1bf18"
translator: agent
reviewed_by: ""
---

Quando un problema ha un parametro $n$, la cosa più semplice da fare è risolverlo per $n = 1, 2, 3, \dots$ e scrivere le risposte in una tabella. I casi piccoli ti fanno conoscere il problema: che aspetto hanno gli oggetti, quali passi sono obbligati, dove sta la difficoltà. La tabella può mostrare uno schema, e uno schema è un'ipotesi sulla risposta generale. Questa sezione mostra il metodo su due problemi. Nel primo lo schema è corretto. Nel secondo è sbagliato, e il modo in cui fallisce insegna di più.

## Il cerchio di Giuseppe Flavio

::: example ex:atk-josephus (Il cerchio di Giuseppe Flavio)
Le persone $1, 2, \dots, n$ stanno in cerchio in questo ordine. Percorrendo il cerchio, saltiamo la persona 1, eliminiamo la persona 2, saltiamo la persona 3, eliminiamo la persona 4, e così via. Esce una persona ogni due tra quelle rimaste, e il conteggio continua lungo il cerchio finché non rimane una sola persona. Chiama $J(n)$ il numero di questa persona, la sopravvissuta. Trova $J(n)$.
:::

La storia dietro al problema risale allo storico Flavio Giuseppe, nel primo secolo; le note la raccontano. Leggi prima il problema. Il dato: $n$ persone e una regola fissa. La richiesta: un numero per ogni $n$, quindi la risposta è una formula o una regola che calcoli $J(n)$ da $n$ più in fretta che simulando il gioco.

Per $n = 10$, le persone escono nell'ordine $2, 4, 6, 8, 10$ nel primo giro del cerchio. La persona dopo il 10 tra quelle rimaste è 1, che viene saltata, ed esce 3. Poi si salta 5 ed esce 7, si salta 9 ed esce 1, si salta 5 ed esce 9. Resta la persona 5, quindi $J(10) = 5$. La metà sinistra della @fig:atk-josephus mostra l'ordine.

::: figure fig:atk-josephus {fig=d11-atk-josephus}
Primo riquadro: il cerchio di dieci persone, con il turno in cui ciascuna esce scritto dentro il cerchio; la sopravvissuta è 5. Secondo riquadro: la sopravvissuta $J(n)$ per $n$ da 1 a 40. I valori crescono di 2 e tornano a 1 per $n = 1, 2, 4, 8, 16, 32$.
:::

Simulare il gioco per ogni $n$ fino a 16 dà questa tabella.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $J(n)$ | 1 | 1 | 3 | 1 | 3 | 5 | 7 | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 | 1 |

Ora guarda la tabella e scrivi tutto quello che vedi, anche le cose piccole.

- Ogni valore è dispari. Questo ha una ragione: nel primo giro del cerchio escono tutti i pari prima di ogni dispari.
- Il valore 1 riappare per $n = 1, 2, 4, 8, 16$, le potenze di 2.
- Tra due potenze di 2 i valori crescono di 2 a ogni passo: $1, 3, 5, 7$ da $n = 4$ a $n = 7$, e $1, 3, \dots, 15$ da $n = 8$ a $n = 15$.

Le tre osservazioni insieme danno un'ipotesi. Scrivi $n = 2^m + l$, dove $2^m$ è la più grande potenza di 2 che è al più $n$, così che $0 \le l < 2^m$. Il valore parte da 1 quando $l = 0$ e cresce di 2 ogni volta che $l$ cresce di 1. Quindi l'ipotesi è
$$ J(2^m + l) = 2l + 1 \qquad (m \ge 0, \ 0 \le l < 2^m). $$

Verifica l'ipotesi su un valore che non hai usato per formularla. Per $n = 100 = 64 + 36$ l'ipotesi dà $J(100) = 73$. Un programma che simula il gioco dà lo stesso valore, e lo dà per ogni $n$ fino a 2000. Ecco il suo ciclo principale, da `examples/D11/smallcases`.

```go file=examples/D11/smallcases/smallcases.go region=josephus
next := make([]int, n+1) // next[p] is the person to the left of p in the circle
for p := 1; p < n; p++ {
    next[p] = p + 1
}
next[n] = 1
p := 1 // the person who is safe this turn
for k := 1; k < n; k++ {
    gone := next[p]
    next[p] = next[gone] // the person after p leaves the circle
    p = next[p]          // the next safe person
}
return p
```

Il programma tiene, per ogni persona, la persona successiva alla sua sinistra, ed toglie una persona collegando la precedente alla successiva. Il suo tempo cresce come $n$, quindi può verificare l'ipotesi ben oltre la tabella. Non può dimostrarla, dato che gli $n$ sono infiniti. La Sezione 3 la dimostra.

## Come fare una tabella

Una tabella vale quanto le sue voci. Cinque abitudini aiutano.

1. **Calcola ogni voce due volte,** a mano e con un programma, oppure con due conteggi a mano. Una voce sbagliata può nascondere uno schema o farne apparire uno falso.
2. **Vai abbastanza lontano.** Quattro voci mostrano raramente uno schema; otto o dieci spesso sì.
3. **Guarda la tabella in vari modi:** differenze, rapporti, i punti in cui i valori si azzerano, fattori, resti modulo 2 o 3.
4. **Scrivi le osservazioni,** anche quelle piccole. L'ipotesi di solito combina due o tre di esse.
5. **Verifica l'ipotesi su una voce nuova** che non hai usato per formularla.

## Uno schema che fallisce

Ora torna al cerchio della figura iniziale. Metti $n$ punti su una circonferenza e disegna tutti le corde tra loro. Chiediamo che per nessun punto interno al disco passino tre corde; i punti si dicono allora in posizione generale. Sia $R(n)$ il numero di regioni del disco.

La figura iniziale dà la tabella $R(1), \dots, R(5) = 1, 2, 4, 8, 16$. Ogni valore raddoppia il precedente, e sembra ci sia una ragione: si potrebbe immaginare che ogni nuovo punto divida ogni regione vecchia in due. L'ipotesi è $R(n) = 2^{n-1}$. Verificala su una voce nuova, $n = 6$. La metà sinistra della @fig:atk-circle-six mostra sei punti in posizione generale, e un conteggio accurato dà 31 regioni, non 32.

::: figure fig:atk-circle-six {fig=d11-atk-circle-six}
Primo riquadro: sei punti in posizione generale, con i 15 punti in cui due corde si incrociano, segnati; le corde dividono il disco in 31 regioni. Secondo riquadro: i vertici di un esagono regolare. Le tre diagonali lunghe passano per il centro, quindi l'esagono non è in posizione generale, e ha 30 regioni.
:::

Contando a mano 31 regioni è facile sbagliare, quindi conta con ordine. La Sezione 5 dimostra una regola che lo fa: il numero di regioni è 1 più il numero di corde più il numero di punti d'intersezione. Per sei punti in posizione generale questo dà $1 + 15 + 15 = 31$. L'ipotesi $2^{n-1}$ cade. E lo scarto cresce in fretta: per 10 punti darebbe $512$, ma la regola della Sezione 5 dà $R(10) = 256$.

::: example ex:atk-euler-primes (Primi da un polinomio)
Calcola $p(n) = n^2 + n + 41$ per $n = 0, 1, 2, \dots$: i valori sono $41, 43, 47, 53, 61, 71, 83, \dots$, e ognuno di loro è primo. Eulero notò questo polinomio. I valori restano primi per quaranta volte di fila, fino a $p(39) = 1601$. Ma $p(40) = 40 \cdot 41 + 41 = 41^2$, che non è primo. Qui il fallimento non è una sorpresa, una volta che si guarda la formula: anche $p(41) = 41 \cdot 43$. Un polinomio a coefficienti interi non costante non può dare solo primi, come mostra uno degli esercizi.
:::

Fallimenti di questo tipo sono abbastanza comuni che R. Guy ne ha raccolti molti in un articolo intitolato «The strong law of small numbers» [@guy1988]. Il suo punto: i numeri piccoli sono pochi, e ognuno di loro deve comparire in molti schemi, quindi le coincidenze sono frequenti. Il suo elenco contiene anche schemi che valgono davvero, e al lettore si chiede di distinguerli. Il cerchio è tra i suoi esempi.

::: pitfall pit:atk-trust-table
Una tabella non dimostra mai nulla su tutti gli $n$. Cinque valori vanno d'accordo con molte regole: $1, 2, 4, 8, 16$ va d'accordo con $2^{n-1}$, ma anche con $1 + \binom{n}{2} + \binom{n}{4}$, che è la risposta giusta per il cerchio. L'ipotesi diventa un risultato solo con una dimostrazione. Fino a quel momento, chiamala ipotesi, anche nei tuoi appunti.
:::

## Le condizioni contano

La metà destra della @fig:atk-circle-six mostra un'altra lezione. Ai vertici di un esagono regolare le tre diagonali lunghe si incontrano nel centro, e le corde dividono il disco in 30 regioni, non 31. Quindi il numero di regioni dipende da dove stanno i punti, e la condizione «mai tre corde per un punto interno» è quella che rende la risposta una funzione di $n$ soltanto. Quando un problema dà una condizione, chiediti a che cosa serve.

::: check chk:atk-small-cases
1. Calcola $J(16)$, $J(17)$, $J(31)$ e $J(32)$ dall'ipotesi, e verifica due di essi simulando il gioco.
2. Il cerchio con 3 punti ha 4 regioni. Disegna 4 punti e conta 8 regioni. Disegna 5 punti in posizione generale e conta 16.
3. Conta i divisori di $n!$ per $n = 1, 2, 3, 4, 5$. Indovina il conteggio successivo, poi calcola i divisori di $6! = 720$.
:::
