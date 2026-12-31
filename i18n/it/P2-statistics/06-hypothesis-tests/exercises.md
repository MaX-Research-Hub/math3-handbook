---
title: Esercizi
source: content/P2-statistics/06-hypothesis-tests/exercises.md
source_hash: "b7437bb7"
translator: agent
reviewed_by: ""
---

::: exercise exr:hyt-t-data {level=1}
Le dieci batterie della marca B dell'@ex:cint-batteries hanno media 17.58 ore e $s^2 = 1.753$. Esegui il test t bilaterale di $\mu = 18$ al livello 0.05, con $t_{9, 0.025} = 2.262$, e trova dalla tavola un intervallo per il valore p di $t(9)$. Il test mostra che la media è 18?
:::

::: exercise exr:hyt-binomial-p {level=1}
Un sondaggio rileva che 8 su 20 studenti vanno a scuola a piedi. Testa $H_0 : p = \frac12$ contro $H_1 : p < \frac12$, dove $p$ è la proporzione di chi va a piedi. Dai il valore p esatto e il valore p bilaterale.
:::

::: exercise exr:hyt-size-region {level=1}
Si lancia una moneta cinque volte e sia $X$ il numero di teste. Testa $H_0 : p = \frac12$ contro $H_1 : p > \frac12$.

1. Determina l'ampiezza del test che rifiuta quando $X = 5$, e quella del test che rifiuta quando $X \ge 4$.
2. Determina la potenza di tutti e due i test per $p = 0.8$.
3. Quali ampiezze può avere un test non randomizzato di questa forma?
:::

::: exercise exr:hyt-exponential-np {level=2}
Siano $X_1, \ldots, X_5$ tempi di attesa esponenziali indipendenti con tasso $\lambda$.

1. Usa il @thm:hyt-neyman-pearson per trovare il test migliore di ampiezza 0.05 di $\lambda = 1$ contro $\lambda = 2$. Usa il fatto che $2 \lambda \sum_i X_i$ ha legge $\chi^2(10)$, e $\chi^2_{10, 0.95} = 3.940$.
2. Calcola la sua potenza.
3. Spiega perché lo stesso test è il test UMP di $\lambda \le 1$ contro $\lambda > 1$.
:::

::: exercise exr:hyt-z-power {level=2}
Per il test z unilaterale della @prop:hyt-power-normal al livello 0.05:

1. Trova la dimensione del campione che dà potenza 0.8 all'effetto $d = 0.3$, con $z_{0.2} = 0.842$.
2. Trova la dimensione del campione per il test bilaterale con la stessa potenza e lo stesso effetto, trascurando la piccola coda lontana.
3. Dimostra che $\beta$ è una funzione di ripartizione in $d$ per $n$ fisso, e trova la sua mediana.
:::

::: exercise exr:hyt-die {level=2}
Si lancia un dado 60 volte, con le frequenze 5, 8, 9, 8, 10 e 20 per le facce da 1 a 6. Verifica se il dado è equilibrato con il test di Pearson al livello 0.05, con $\chi^2_{5, 0.05} = 11.070$. Quale faccia contribuisce di più a $X^2$?
:::

::: exercise exr:hyt-two-by-two {level=2}
Una tabella 2 per 2 ha le frequenze $a$, $b$ nella prima riga e $c$, $d$ nella seconda, con $n = a + b + c + d$.

1. Dimostra che
$$ X^2 = \frac{n\,(ad - bc)^2}{(a + b)(c + d)(a + c)(b + d)} . $$
2. Su 50 pazienti con una nuova terapia, 30 guariscono; su 50 con quella vecchia, 15 guariscono. Testa l'indipendenza al livello 0.01, con $\chi^2_{1, 0.01} = 6.635$.
:::

::: exercise exr:hyt-sleep-paired {level=2}
Usa le differenze del sonno dell'@ex:hyt-sleep-t.

1. Testa $H_0 : \mu \le 1$ contro $H_1 : \mu > 1$, dove $\mu$ è l'aumento medio in ore, con $t_{9, 0.05} = 1.833$.
2. Dimentica l'accoppiamento ed esegui il test di Welch sulle due colonne, che hanno medie 0.75 e 2.33 e varianze 3.201 e 4.009. Confronta il valore p con quello del test per dati accoppiati, e spiega la differenza.
:::

::: exercise exr:hyt-t-power-compute {level=2 compute=true}
Usa il pacchetto `examples/P2/hypothesis`.

1. Con `TPower`, trova il più piccolo $n$ per cui il test t bilaterale di livello 0.05 ha potenza 0.8 con $d = 0.5$. Confronta con la formula z della @sec:hyt-logic per il test bilaterale.
2. Verifica il tuo $n$ con `TPowerSim` e 20 000 prove. Di quanto differiscono i due valori, e di quanto dovrebbero differire?
3. Ripeti per $d = 0.2$ e $d = 0.8$, e disegna $n$ in funzione di $d$ su scala logaritmica.
:::

::: exercise exr:hyt-prove-np {level=3}
1. Sia $\phi^*$ un test migliore di ampiezza $\alpha \in (0, 1)$ di $f_0$ contro $f_1$. Dimostra che la sua potenza è almeno $\alpha$. Suggerimento: confrontalo con il test $\phi \equiv \alpha$.
2. Dimostra che la potenza è uguale ad $\alpha$ solo se $f_0 = f_1$ quasi ovunque.
3. Dimostra il lemma per leggi discrete direttamente, scrivendo $E_1 \phi^* - E_1 \phi$ come somma sui punti dello spazio campionario.
:::

::: exercise exr:hyt-prove-p-uniform {level=3}
1. Sia $T$ una variabile con funzione di ripartizione continua, e sia $p = P_0(T \ge t)$ il valore p di un'ipotesi nulla semplice. Dimostra di nuovo la seconda parte del @thm:hyt-p-uniform, a partire dal @thm:quantile-transform.
2. Siano $p_1, \ldots, p_k$ valori p indipendenti di ipotesi nulle semplici e vere con statistiche continue. Dimostra che $-2 \sum_i \ln p_i$ ha legge $\chi^2(2k)$.
3. Usa la parte 2 per combinare i valori p 0.08, 0.11 e 0.06 di tre studi indipendenti in un unico test al livello 0.05, con $\chi^2_{6, 0.05} = 12.592$.
:::

::: exercise exr:hyt-t-lrt {level=3}
Per due campioni normali indipendenti di dimensioni $m$ e $n$, con medie sconosciute e varianza comune sconosciuta, dimostra che la statistica del rapporto di verosimiglianza per $H_0 : \mu_1 = \mu_2$ soddisfa
$$ \Lambda^{2/(m+n)} = \Bigl(1 + \frac{T^2}{m + n - 2}\Bigr)^{-1} , $$
dove $T$ è la statistica del test t a due campioni.
:::

::: exercise exr:hyt-prove-holm {level=3}
Per valori p ordinati $p_{(1)} \le \cdots \le p_{(m)}$, definisci i valori p corretti
$$ \tilde p_{(j)} = \max_{i \le j} \min\bigl(1, (m - i + 1)\, p_{(i)}\bigr) . $$
1. Dimostra che la procedura di Holm al livello $\alpha$ rifiuta $H_{(j)}$ esattamente quando $\tilde p_{(j)} \le \alpha$.
2. Calcola i valori p corretti dell'@ex:hyt-ten-p-values, e verifica i tre rifiuti.
3. Dimostra di nuovo la @prop:hyt-holm in questa forma: mostra che $\tilde p_{(j)} \le \alpha$ per qualche ipotesi nulla vera implica $\min_{i \in I_0} p_i \le \frac{\alpha}{m_0}$.
:::

::: exercise exr:hyt-uniform-ump {level=3}
Siano $X_1, \ldots, X_n$ un campione dalla legge uniforme su $(0, \theta)$, e testa $H_0 : \theta \le 1$ contro $H_1 : \theta > 1$.

1. Dimostra che il test che rifiuta quando $\max_i X_i > (1 - \alpha)^{1/n}$ ha ampiezza $\alpha$, e trova la sua funzione di potenza.
2. Dimostra che è un test UMP di livello $\alpha$, senza il @thm:hyt-karlin-rubin. Suggerimento: per $\theta_1 > 1$, limita la potenza di ogni test di livello $\alpha$ sui due insiemi $\{\max_i x_i \le 1\}$ e $\{\max_i x_i > 1\}$.
3. Trova la potenza per $\theta = 1.2$ con $n = 10$ e $\alpha = 0.05$.
:::

::: exercise exr:hyt-neyman-pearson-1933 {level=4 source=neyman1933}
Leggi le prime sezioni dell'articolo di Neyman e Pearson del 1933. Trova i loro due tipi di errore e il loro modo di scegliere una regione critica, ed enuncia il loro risultato principale nella notazione del @thm:hyt-neyman-pearson. Che posto ha un test randomizzato nel loro ragionamento?
:::

::: exercise exr:hyt-pearson-1900 {level=4 source=pearson1900}
L'articolo di Pearson del 1900 applica il suo criterio a dati. Scegli uno dei suoi esempi e rifai il calcolo di $X^2$. Come contò i gradi di libertà, e la @prop:hyt-pearson-df cambierebbe il suo verdetto? Confronta il suo «valore di P» con il valore p della @def:hyt-p-value.
:::

::: exercise exr:hyt-holm-1979 {level=4 source=holm1979}
Segui la dimostrazione del livello nell'articolo di Holm del 1979, e confrontala con la dimostrazione della @prop:hyt-holm. Poi assegna a ogni ipotesi un peso $w_i > 0$ con $\sum_i w_i = 1$, ordina le ipotesi per $\frac{p_i}{w_i}$, sostituisci le soglie con $\alpha w_{(j)} / \sum_{i \ge j} w_{(i)}$ per le ipotesi rimanenti, e dimostra che la nuova procedura controlla il tasso di errore complessivo.
:::

## Approfondimento

- Uno studio clinico su un farmaco riporta $p = 0.049$ per il suo risultato principale, e un altro riporta $p = 0.051$. Un giornale chiama il primo farmaco un successo e il secondo un fallimento. Cosa diresti al lettore?
- Un laboratorio testa un'ipotesi, non rifiuta, raccoglie altri venti valori, testa di nuovo, e si ferma quando rifiuta. Perché questo aumenta la probabilità di un rifiuto falso sopra il livello?
- Un grande studio che rifiuta $\mu = 0$ con stima 0.03 dovrebbe essere riportato nello stesso modo di un piccolo studio con stima 0.5 e lo stesso valore p?
