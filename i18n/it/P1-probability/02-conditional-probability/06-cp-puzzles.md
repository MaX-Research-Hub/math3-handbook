---
title: Rompicapi e modelli
source: content/P1-probability/02-conditional-probability/06-cp-puzzles.md
source_hash: "4cafbbc3"
translator: agent
reviewed_by: ""
---

Alcuni rompicapi di probabilità fanno nascere lunghe discussioni, e tutti sono convinti di avere ragione. Nella maggior parte dei casi le due parti usano modelli diversi, spesso senza dirlo. Ogni modello dà una risposta chiara, e le discussioni finiscono quando si scrive il modello. Questa sezione esamina tre rompicapi di questo tipo. Il metodo è lo stesso ogni volta: elencare gli esiti, dare a ognuno la probabilità che si ricava dalla storia, individuare l'evento che veniamo a sapere e condizionare a quell'evento.

## Le tre porte {#sec:cp-three-doors}

Un gioco televisivo ha tre porte chiuse. Dietro una c'è un'automobile, dietro le altre due ci sono capre. Scegli la porta 1. Il conduttore, che sa dove si trova l'automobile, apre una delle altre due porte e mostra una capra, diciamo la porta 3. Poi il conduttore chiede: vuoi cambiare e passare alla porta 2? Il rompicapo fu proposto in una lettera a una rivista di statistica nel 1975 [@selvin1975]. Quando una rivista di grande diffusione lo pubblicò nel 1990, migliaia di lettori scrissero per dire che cambiare non serve, perché restano due porte e ognuna ha probabilità $1/2$.

La risposta dipende dalle regole del conduttore, quindi le scriviamo. L'automobile è dietro ogni porta con probabilità $1/3$. Il conduttore apre sempre una porta che non è la tua e che nasconde una capra. Quando tutte e due le altre porte nascondono capre (l'automobile è dietro la porta 1), il conduttore sceglie una delle due con una moneta equilibrata. Un esito è una coppia: la porta $C$ dell'automobile e la porta $O$ che il conduttore apre. La @fig:cp-monty-hall-tree disegna l'albero.

::: figure fig:cp-monty-hall-tree (Le tre porte come albero) {fig=p1-monty-hall-tree width=0.9}
Le tre porte come albero, quando scegli la porta 1. Il primo livello è la porta dell'automobile, il secondo è la porta che il conduttore apre. Le foglie con «il conduttore apre la porta 3» (in colore) hanno probabilità $1/6$ (automobile dietro la porta 1) e $1/3$ (automobile dietro la porta 2). Sapendo che il conduttore apre la porta 3, l'automobile si trova dietro la porta 2 con probabilità $2/3$.
:::

::: example ex:cp-monty-hall (Le tre porte, il calcolo)
Gli esiti con $O = 3$ sono $(C, O) = (1, 3)$, con probabilità $\frac{1}{3} \cdot \frac{1}{2} = \frac{1}{6}$, e $(2, 3)$, con probabilità $\frac{1}{3} \cdot 1 = \frac{1}{3}$, perché il conduttore deve aprire la porta 3 quando l'automobile è dietro la porta 2. L'esito $(3, 3)$ è impossibile. Quindi $\mathbb{P}(O = 3) = 1/6 + 1/3 = 1/2$ e
$$\mathbb{P}(C = 2 \mid O = 3) = \frac{1/3}{1/2} = \frac{2}{3}, \qquad \mathbb{P}(C = 1 \mid O = 3) = \frac{1/6}{1/2} = \frac{1}{3}.$$
Cambiando si vince con probabilità $2/3$. Un ragionamento più breve dà la stessa risposta: la tua scelta iniziale è corretta con probabilità $1/3$, e il conduttore non può cambiare questo fatto, perché il conduttore può sempre aprire una porta con una capra. Cambiando si vince esattamente quando la scelta iniziale era sbagliata.
:::

Ora cambiamo le regole. Supponi che il conduttore non sappia dove si trova l'automobile e apra la porta 2 o la porta 3 a caso, ognuna con probabilità $1/2$. Questa volta il conduttore potrebbe mostrare l'automobile. Supponi che il conduttore apra la porta 3 e che appaia una capra. Gli esiti $(1, 3)$ e $(2, 3)$ hanno ora ognuno probabilità $\frac{1}{3} \cdot \frac{1}{2} = \frac{1}{6}$, e $(3, 3)$ ha probabilità $1/6$ ma mostra l'automobile, quindi l'evento «la porta 3 mostra una capra» lo esclude. Dato ciò che abbiamo visto, le porte 1 e 2 nascondono ognuna l'automobile con probabilità $1/2$. La stessa scena ha una risposta diversa, perché le regole che l'hanno prodotta sono diverse. I lettori che scrissero avevano in mente questo secondo modello.

## I due figli {#sec:cp-two-children}

Una famiglia ha due figli. Scrivi B per un maschio e G per una femmina. Descrivi i figli con le quattro sequenze $\mathrm{BB}, \mathrm{BG}, \mathrm{GB}, \mathrm{GG}$ (figlio maggiore per primo), ognuna con probabilità $1/4$. È un modello vicino ai dati reali, che trascura i gemelli.

::: example ex:cp-two-children (Tre risposte a una domanda)
1. Vieni a sapere che almeno un figlio è un maschio. L'evento è $\{\mathrm{BB}, \mathrm{BG}, \mathrm{GB}\}$, e $\mathbb{P}(\mathrm{BB} \mid \text{almeno un maschio}) = (1/4)/(3/4) = 1/3$.
2. Vieni a sapere che il figlio maggiore è un maschio. L'evento è $\{\mathrm{BB}, \mathrm{BG}\}$, e la risposta è $(1/4)/(1/2) = 1/2$.
3. Incontri uno dei due figli, scelto a caso, ed è un maschio. Ora un esito è un ordine insieme al figlio che incontri: otto esiti, ognuno di probabilità $1/8$. Incontri un maschio in quattro di questi: i due esiti di $\mathrm{BB}$, uno di $\mathrm{BG}$ e uno di $\mathrm{GB}$. Due dei quattro sono in $\mathrm{BB}$, quindi la risposta è $(2/8)/(4/8) = 1/2$.
:::

Il primo e il terzo racconto sembrano dire tutti e due «in famiglia c'è un maschio», ma sono eventi diversi in modelli diversi. Nel primo, qualcuno ha controllato tutti e due i figli e ha riferito un fatto sulla coppia. Nel terzo, hai visto un solo figlio. Il modo in cui vieni a sapere un fatto fa parte del modello.

## L'errore del pubblico ministero {#sec:cp-prosecutor}

Un crimine è stato commesso in una città con $1000001$ adulti, e uno di loro è colpevole. Una traccia trovata sulla scena del crimine corrisponde a un sospettato. Un perito dichiara che una persona che non è la fonte della traccia corrisponde comunque con probabilità $1/100000$. Il pubblico ministero dice alla giuria: «La probabilità che una persona innocente corrisponda è 1 su 100000, quindi la probabilità che il sospettato sia innocente è 1 su 100000». È l'errore del pubblico ministero [@thompson1987]. Confonde $\mathbb{P}(\text{coincide} \mid \text{innocente})$ e $\mathbb{P}(\text{innocente} \mid \text{coincide})$, come nel riquadro «Attenzione» della @sec:cp-conditioning.

::: example ex:cp-prosecutor (Le due probabilità condizionate)
Supponi, come modello, che il sospettato sia stato trovato controllando tutta la città e che non esistano altre prove. Allora, prima del confronto con la traccia, ogni adulto tra i $1000001$ è colpevole con la stessa probabilità. Il colpevole corrisponde alla traccia. Tra le $1000000$ persone innocenti, circa $1000000/100000 = 10$ corrispondono per caso. Quindi corrispondono circa 11 persone, e solo una è colpevole. La formula di Bayes rende esatto questo ragionamento: con $N = 1000000$ persone innocenti e $q = 1/100000$,
$$\mathbb{P}(\text{colpevole} \mid \text{coincide}) = \frac{1 \cdot \frac{1}{N+1}}{1 \cdot \frac{1}{N+1} + q \cdot \frac{N}{N+1}} = \frac{1}{1 + Nq} = \frac{1}{11}.$$
Quindi $\mathbb{P}(\text{innocente} \mid \text{coincide}) = 10/11$, non $1/100000$. La @fig:cp-prosecutor mostra i due numeri affiancati.
:::

::: figure fig:cp-prosecutor {fig=p1-prosecutor width=1}
Le due probabilità condizionate di una traccia. (a) Tra un milione di persone innocenti, solo circa 10 corrispondono: $\mathbb{P}(\text{coincide} \mid \text{innocente}) = 1/100000$. (b) Tra le 11 persone che corrispondono, 10 sono innocenti: $\mathbb{P}(\text{innocente} \mid \text{coincide}) = 10/11$.
:::

Anche qui il modello è importante. Se il sospettato è stato individuato con altre prove, per esempio un testimone, la probabilità a priori non è uniforme su tutta la città e la risposta cambia. Una corrispondenza è un indizio forte, ma il suo peso dipende da quante altre persone avrebbero potuto corrispondere. Un tribunale ha bisogno di tutti e due i numeri e deve sapere quale dei due gli stanno dicendo.

::: pitfall
Un rompicapo senza modello non ha risposta. Prima di calcolare, scrivi gli esiti e le loro probabilità, e indica come è stata ottenuta l'informazione. Se due persone ottengono risposte diverse, confronta i modelli prima di confrontare i calcoli.
:::

::: check chk:cp-puzzles
1. Nel gioco delle tre porte con il conduttore che sa dove si trova l'automobile, scegli la porta 2 e il conduttore apre la porta 1. Trova la probabilità che l'auto sia dietro la porta 3.
2. Una famiglia ha due figli. Sai che almeno uno è una femmina. Trova la probabilità che siano tutte e due femmine.
3. Nell'@ex:cp-prosecutor la città ha invece $100001$ adulti. Trova $\mathbb{P}(\text{colpevole} \mid \text{coincide})$.
:::
