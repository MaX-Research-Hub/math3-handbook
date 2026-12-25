---
title: Macchine di Turing e macchine a registri
source: content/F5-computability/02-turing-machines/05-turm-equivalence.md
source_hash: "c603c542"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 e questo capitolo danno due definizioni di funzione calcolabile, e sembrano diverse. Una macchina a registri ha poche celle che contengono numeri di qualsiasi dimensione, e una macchina di Turing ha un numero illimitato di celle che contengono simboli di un insieme finito fisso. Questa sezione mostra che ogni macchina simula l'altra, quindi le due definizioni danno le stesse funzioni parziali. Si conclude con un risultato più forte di Minsky: bastano due registri.

## Registri su un nastro

Una macchina di Turing conserva i registri $R_0, \dots, R_m$ di un programma in unario, un blocco dopo l'altro, con un separatore $\#$ dopo ogni blocco e un marcatore $\$$ all'estremo sinistro, come nella @fig:turm-regm-on-tape:
$$ \$\ 1^{r_0}\ \#\ 1^{r_1}\ \#\ \cdots\ \#\ 1^{r_m}\ \# . $$ {#eq:turm-registers}
Il nastro è $\$111\#11\#\#1\#$ per i registri $3, 2, 0, 1$. Un registro che contiene $0$ è un blocco vuoto, due separatori affiancati.

::: figure fig:turm-regm-on-tape {fig=f5-turm-regm-on-tape width=1.0}
I registri $R_0 = 3$, $R_1 = 2$, $R_2 = 0$ e $R_3 = 1$ su un nastro, in unario tra i separatori. Sotto, il nastro dopo $\mathrm{inc}(2)$: un $1$ viene inserito all'inizio del blocco di $R_2$, in ombra, e ogni cella alla sua destra si sposta di una posizione verso destra.
:::

::: algorithm alg:turm-from-regm (Compilare un programma a registri in una macchina di Turing)
1. input: un programma $P = I_1, \dots, I_n$ per funzioni di $k$ argomenti, con i registri denominati $R_0, \dots, R_m$
2. configurazione iniziale: su $1^{x_1} \sqcup \cdots \sqcup 1^{x_k}$, scrivi $\#$ su ogni spazio vuoto tra i blocchi e dopo l'ultimo. Aggiungi $\#$ per i registri $R_{k + 1}, \dots, R_m$. Torna indietro e scrivi $\#\$$ a sinistra, il blocco vuoto di $R_0$; entra nello stato di $I_1$ sulla cella a destra di $\$$
3. $\mathrm{inc}(r)$: passa $r$ separatori; scrivi $1$ sulla prima cella del blocco di $R_r$ e sposta il resto del nastro di una cella verso destra, portando un simbolo nello stato. Torna indietro fino a $\$$ ed entra nello stato dell'istruzione successiva
4. $\mathrm{dec}(r, j)$: passa $r$ separatori. Su un $\#$ il blocco è vuoto, quindi torna indietro ed entra nello stato di $I_j$. Su un $1$, marchialo come $X$ e torna indietro fino a $\$$. Sposta il nastro da $\$$ al marchio di una cella verso destra, il che cancella l'$1$, ed entra nello stato dell'istruzione successiva
5. $\mathrm{halt}$, oppure un numero fuori da $1, \dots, n$: cancella ogni blocco tranne quello di $R_0$, cancella $\$$ e i separatori, e si ferma sul primo $1$ di $R_0$
:::

::: theorem thm:turm-simulates-regm (Una macchina di Turing simula una macchina a registri) {lean="none: the proof builds a simulation of one machine by another, and it is long"}
Per ogni programma $P$ e ogni $k$, la macchina $M_P$ dell'@alg:turm-from-regm calcola la funzione parziale $\varphi^{(k)}_P$ di $k$ argomenti che $P$ calcola. Quindi ogni funzione parziale calcolabile è calcolabile da una macchina di Turing.
:::

::: proof
Chiamiamo *in passo* una configurazione di $M_P$ rispetto alla configurazione $(\ell; r_0, \dots, r_m)$ di $P$ se il nastro contiene l'@eq:turm-registers e nient'altro. Il suo stato deve essere quello che avvia $I_\ell$, con la testa sulla cella a destra di $\$$. Dopo la configurazione iniziale, $M_P$ è in passo con l'avvio $(1; 0, x_1, \dots, x_k, 0, \dots, 0)$ dell'esecuzione di $P$.

Supponiamo che $M_P$ sia in passo con $c$ e che $c$ non sia di arresto. Se $I_\ell = \mathrm{inc}(r)$, gli stati che contano i separatori si fermano sulla prima cella del blocco di $R_r$. Lo spostamento scrive $1$ lì e sposta ogni simbolo successivo di una cella verso destra, quindi il blocco di $R_r$ guadagna un $1$ e gli altri blocchi mantengono le loro lunghezze. Il ritorno indietro si ferma su $\$$ e la macchina entra nello stato di $I_{\ell + 1}$: è in passo con la configurazione successiva $c'$. Se $I_\ell = \mathrm{dec}(r, j)$ e $r_r = 0$, la macchina trova $\#$ dove inizia il blocco di $R_r$, ed entra nello stato di $I_j$ con il nastro invariato. Se $r_r > 0$, marca un $1$ del blocco, e lo spostamento muove $\$$ e ogni cella fino al marchio di una cella verso destra. La cella marcata riceve il simbolo alla sua sinistra, e il blocco perde un $1$. Ogni caso richiede un numero finito di passi, quindi per induzione $M_P$ attraversa configurazioni in passo con $c_0, c_1, c_2, \dots$.

Se l'esecuzione di $P$ si ferma con $r_0$ in $R_0$, allora $M_P$ raggiunge la pulizia e si ferma con $1^{r_0}$ sotto la testina e ogni altra cella vuota. Se l'esecuzione di $P$ è infinita, lo è anche quella di $M_P$. Questa è la @def:turm-computable.
:::

La funzione Go `FromRegm` realizza l'@alg:turm-from-regm. Su Add costruisce una macchina con $56$ stati e $140$ righe, che si ferma su $111 \sqcup 11$ dopo $328$ passi con $11111$. Il test `TestFromRegm` compila dodici programmi del Capitolo 1, tra cui Mult, Div, Rem e le due parti dello sdoppiamento. Controlla ogni input fino a un limite. Due dei dodici, Loop e HaltsIfEven, hanno esecuzioni che non sempre si fermano. Ogni istruzione costa passi dell'ordine della lunghezza del nastro, quindi la simulazione è lenta, ma la sua velocità non conta qui.

## Un nastro in due numeri

Viceversa, una macchina a registri può contenere il nastro di una macchina di Turing. Numera l'alfabeto del nastro come $\Gamma = \{ \gamma_0, \gamma_1, \dots, \gamma_{d - 1} \}$ con $\gamma_0 = \sqcup$ e $d \ge 2$, e leggi ogni simbolo come la cifra del suo indice. Taglia il nastro alla testa. Le celle dalla testa verso destra, lette dall'interno verso l'esterno, sono le cifre in base $d$ di un numero $R$, la cifra meno significativa sotto la testina. Le celle a sinistra della testa, lette dall'esterno verso l'interno, sono le cifre di un numero $L$. Poiché tutte le celle tranne un numero finito sono vuote, $L$ e $R$ sono numeri naturali.

La testa legge la cifra $a = R \bmod d$. Scrivere la cifra $b$ cambia $R$ in $R - a + b$. Un movimento a destra porta la cifra sotto la testina nella metà sinistra, e un movimento a sinistra porta la prima cifra della metà sinistra sotto la testina:
$$ \text{destra:}\quad L' = dL + b,\quad R' = \Bigl\lfloor \frac{R - a + b}{d} \Bigr\rfloor ; \qquad \text{sinistra:}\quad L' = \Bigl\lfloor \frac{L}{d} \Bigr\rfloor,\quad R' = d\,(R - a + b) + (L \bmod d) . $$ {#eq:turm-move-numbers}
La @fig:turm-tape-as-numbers esegue un movimento a destra in base $3$.

::: figure fig:turm-tape-as-numbers {fig=f5-turm-tape-as-numbers width=1.0}
Il nastro come due numeri in base $3$, con il vuoto come cifra $0$. Sopra, le celle $1, 2$ a sinistra della testina danno $L = 2 + 1 \cdot 3 = 5$, e le celle $1, 0, 2$ dalla testina in poi danno $R = 1 + 0 \cdot 3 + 2 \cdot 9 = 19$, e la testina legge $19 \bmod 3 = 1$. La macchina scrive $2$ e si muove a destra. Sotto, $L' = 3 \cdot 5 + 2 = 17$ e $R' = (19 - 1 + 2) \operatorname{div} 3 = 6$.
:::

::: theorem thm:turm-regm-simulates (Una macchina a registri simula una macchina di Turing) {lean="none: the proof builds a simulation of one machine by another, and it is long"}
Per ogni macchina di Turing $M$ che calcola una funzione parziale $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$, esiste un programma a registri che calcola $f$. Quindi ogni funzione parziale calcolabile da una macchina di Turing è calcolabile.
:::

::: proof
Scriviamo un programma con macro, che la @prop:rgm-macro trasforma in un programma. Il programma conserva $L$ e $R$ in due registri, e lo stato di $M$ nel numero della riga in cui si trova. La moltiplicazione e la divisione per la costante $d$ sono calcolabili per la @prop:rgm-mult e la @prop:rgm-div, e lo è anche il resto $x - d \lfloor x / d \rfloor$, quindi le formule dell'@eq:turm-move-numbers sono righe di un programma con macro.

1. *Ingresso.* Da $x_1, \dots, x_k$ il programma calcola $R$, il numero le cui cifre sono quelle di $1^{x_1} \sqcup \cdots \sqcup 1^{x_k}$, con $1$ la cifra del simbolo $1$. Scorrendo da $x_k$ a $x_1$, moltiplica $R$ per $d$ e aggiunge $1$, $x_i$ volte, e moltiplica per $d$ una volta tra due blocchi, per il simbolo vuoto. Pone $L = 0$.
2. *Un passo.* Per ogni stato $q$ c'è un blocco di righe. Il blocco calcola $a = R \bmod d$ e va, tramite un test di $a$ rispetto a $0, 1, \dots, d - 1$, a un blocco per la coppia $(q, a)$. Se $\delta(q, a) = (b, D, p)$, quel blocco calcola l'@eq:turm-move-numbers per $b$ e $D$ e va al blocco di $p$. Se $\delta(q, a)$ è indefinito, va alla fase di uscita.
3. *Uscita.* Quando $M$ si ferma con $1^y$ dalla testina in poi e ogni altra cella vuota, le cifre di $R$ sono $y$ uni e poi zeri. Il programma conta le cifre $1$ in basso in $R$, dividendo per $d$ ogni volta, e si ferma con $y$ in $R_0$.

Consideriamo il momento in cui il programma entra nel blocco di uno stato per la $(t+1)$-esima volta complessiva. Per induzione su $t$, $L$ e $R$ sono allora le due metà del nastro di $M$ dopo $t$ passi, e quello stato è lo stato di $M$. Quindi il programma si ferma esattamente quando $M$ si ferma, con $f(x_1, \dots, x_k)$ in $R_0$.
:::

::: theorem thm:turm-equivalence (Le macchine di Turing e le macchine a registri sono equivalenti) {lean="none: the proof needs the two simulations, which this library has not stated yet"}
Una funzione parziale $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ è calcolabile da una macchina di Turing se e solo se è calcolabile nel senso della @def:rgm-computable.
:::

::: proof
Il @thm:turm-simulates-regm dà una direzione e il @thm:turm-regm-simulates l'altra.
:::

Lo stesso vale per funzioni su parole. Una parola su $\Sigma$ è un numero mediante la base $b$ biiettiva della @prop:rgm-strings, ed entrambe le macchine convertono tra le due forme. D'ora in poi «calcolabile» significa una delle due, e il volume usa di volta in volta la macchina che rende più breve la dimostrazione.

## Bastano due registri

Il programma del @thm:turm-regm-simulates usa un numero fisso di registri, qualunque sia l'ingresso. Minsky ha dimostrato che due bastano, se l'ingresso e l'uscita sono codificati [@minsky1961].

::: proposition prop:turm-two-counters (Bastano due registri) {lean="none: the proof codes the registers in one number and simulates the machine, and it is long"}
Per ogni funzione parziale calcolabile $f \colon \mathbb{N} \rightharpoonup \mathbb{N}$ esiste un programma con la seguente proprietà. Il programma nomina solo $R_0$, $R_1$ e un registro $z$ per il goto che non aumenta mai, e la sua esecuzione sull'ingresso $2^x$ si ferma esattamente quando $f(x) \downarrow$, e in quel caso con $2^{f(x)}$ in $R_0$.
:::

Tracciamo la dimostrazione. Sia $P$ un programma che calcola $f$ con i registri $R_0, \dots, R_m$, e siano $p_0 = 2$, $p_1 = 3$, $p_2 = 5$, ... i primi. Il programma a due registri conserva il numero $N = p_0^{r_0} p_1^{r_1} \cdots p_m^{r_m}$ in un registro, e usa l'altro come area di lavoro. $\mathrm{inc}(i)$ moltiplica $N$ per $p_i$: sposta $N$ nel registro di lavoro, aggiungendoci $p_i$ per ogni unità che rimuove. $\mathrm{dec}(i, j)$ verifica se $p_i$ divide $N$: sposta $N$ nel registro di lavoro dividendolo per $p_i$, e conserva il resto nella riga in cui si trova, il che richiede solo $p_i$ righe. Se il resto è $0$, il quoziente è $N / p_i$; altrimenti moltiplica di nuovo, aggiunge il resto e salta. All'inizio il programma trasforma $2^x$ in $3^x$, il codice di $r_1 = x$, e alla fine trasforma il codice degli ultimi registri in $2^{r_0}$. L'@exr:turm-minsky chiede i dettagli. La codifica è importante: un programma con due registri che parte da $x$ stesso è molto più debole. Il volume non usa più la forma a due registri, ma mostra quanto poco serve a una macchina.

::: check chk:turm-equivalence
1. Scrivi il nastro dell'@eq:turm-registers per i registri $R_0 = 0$, $R_1 = 2$, $R_2 = 1$. Com'è dopo $\mathrm{dec}(1, j)$?
2. In base $3$, con $L = 5$ e $R = 19$ come nella @fig:turm-tape-as-numbers, la macchina scrive $0$ e si muove a sinistra. Calcola $L'$ e $R'$ con l'@eq:turm-move-numbers, e verificali sul nastro.
3. Quale codice $N$ conserva il programma a due registri per i registri $r_0 = 1$, $r_1 = 0$, $r_2 = 2$? Quanto vale $N$ dopo $\mathrm{inc}(1)$?
:::
