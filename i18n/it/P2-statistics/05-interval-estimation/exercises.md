---
title: Esercizi
source: content/P2-statistics/05-interval-estimation/exercises.md
source_hash: "b1820e8f"
translator: agent
reviewed_by: ""
---

::: exercise exr:cint-t-data {level=1}
Dai l'intervallo $t$ al 95% per la durata media della marca B a partire dalle dieci batterie di Ana nell'@ex:cint-batteries. Confrontalo con l'intervallo $t$ per la marca A. Se due intervalli di questo tipo si sovrappongono, ne segue che le medie possono essere uguali?
:::

::: exercise exr:cint-variance {level=1}
Dai l'intervallo al 90% per $\sigma^2$ e per $\sigma$ a partire dalle otto batterie della marca A ($s_1^2 = 3.945$), con $\chi^2_{7, 0.05} = 14.067$ e $\chi^2_{7, 0.95} = 2.167$.
:::

::: exercise exr:cint-wilson-eight {level=1}
Un sondaggio rileva che 8 su 20 studenti vanno a scuola a piedi. Dai gli intervalli di Wald e di Wilson al 95% per la proporzione, e confronta i loro centri.
:::

::: exercise exr:cint-sleep-99 {level=2}
Per le differenze sul sonno, dai l'intervallo per dati accoppiati al 99% per il guadagno medio, con $t_{9, 0.005} = 3.250$, e il limite inferiore di confidenza al 99%, con $t_{9, 0.01} = 2.821$. La conclusione che il secondo farmaco aumenta il sonno resiste a questo livello?
:::

::: exercise exr:cint-pooled {level=2}
Due metodi di insegnamento vengono sperimentati su gruppi indipendenti di studenti. Il gruppo 1 ha $m = 12$ studenti, con un guadagno medio di 5.2 punti e $s_1 = 0.8$. Il gruppo 2 ha $n = 15$, con un guadagno medio di 4.6 e $s_2 = 0.9$. Supponi distribuzioni normali con varianza comune.

1. Dai l'intervallo combinato al 95% per $\mu_1 - \mu_2$.
2. Dai l'intervallo di Welch, e confronta.
:::

::: exercise exr:cint-welch-df {level=2}
Dimostra che il $\nu$ di Welch della @prop:cint-welch soddisfa $\min(m, n) - 1 \le \nu \le m + n - 2$. Quando si ha $\nu = m + n - 2$?
:::

::: exercise exr:cint-plan {level=2}
1. Un sondaggio deve dare un intervallo al 95% per una proporzione con semiampiezza di 2 punti. Di quante persone ha bisogno? E per il 99%?
2. Una fabbrica vuole conoscere la massa media dei suoi sacchi entro 2 g, con livello 95%, e i dati storici danno $\sigma \approx 15$ g. Quanti sacchi deve pesare?
:::

::: exercise exr:cint-zero {level=2}
Un nuovo processo produce 10 pezzi e nessuno è difettoso. Dai gli intervalli di Wald, di Wilson e di Clopper-Pearson al 95% per la frazione $p$ di pezzi difettosi. Quale riporteresti?
:::

::: exercise exr:cint-exponential-mean {level=2}
Per i cinque tempi di attesa di Lan con somma 6.5 minuti (@ex:cint-exponential-rate), trova l'intervallo al 95% per il tempo di attesa medio $\frac1\lambda$, e il limite inferiore di confidenza al 95% per esso, con $\chi^2_{10, 0.05} = 18.307$.
:::

::: exercise exr:cint-coverage-curves {level=2 compute=true}
Usa il pacchetto `examples/P2/interval`.

1. Calcola la copertura esatta degli intervalli al 95% di Wald, Wilson e Clopper-Pearson con `Coverage` per $n = 30$ con $p = 0.01, 0.02, \ldots, 0.99$, e disegna le tre curve.
2. Ripeti per $n = 100$ e $n = 1000$. La curva di Wald tende a 0.95 ovunque?
3. Aggiungi l'intervallo di Agresti e Coull come nuovo `Method`, e confronta la sua curva con quella di Wilson.
:::

::: exercise exr:cint-one-sided-exact {level=3}
Sia $X$ binomiale con parametri $n$ e $p$. Per $x < n$ sia $p_U^1(x)$ la soluzione di $P_p(X \le x) = \alpha$, e sia $p_U^1(n) = 1$.

1. Dimostra che $P_p(p \le p_U^1(X)) \ge 1 - \alpha$ per ogni $p$.
2. Dimostra che $p_U^1(0) = 1 - \alpha^{1/n}$, e che $p_U^1(0) \approx \frac3n$ per $\alpha = 0.05$ e $n$ grande. Questa è la regola del tre.
:::

::: exercise exr:cint-arcsine {level=3}
1. Sia $\hat p$ la proporzione di successi in $n$ prove. Dimostra che $\sqrt n\,(\arcsin\sqrt{\hat p} - \arcsin\sqrt p) \to \mathcal N(0, \frac14)$ in legge per $0 < p < 1$.
2. Dai l'intervallo arcoseno per 8 su 20, e confrontalo con gli intervalli dell'@exr:cint-wilson-eight.
:::

::: exercise exr:cint-wald-low {level=3}
Dimostra che per ogni $n$ esiste un $p \in (0, 1)$ per cui la copertura dell'intervallo di Wald al 95% per una proporzione è inferiore a 0.95. Suggerimento: considera l'evento $X = 0$.
:::

::: exercise exr:cint-predict-exponential {level=3}
Siano $X_1, \ldots, X_{n+1}$ indipendenti con legge esponenziale di tasso $\lambda$.

1. Dimostra che $\frac{X_{n+1}}{\bar X_n}$ ha legge $F(2, 2n)$, quindi è un pivot.
2. Ricava un intervallo di previsione per $X_{n+1}$ con livello $1 - \alpha$.
3. Calcolalo per i cinque tempi di Lan, $\bar x = 1.3$, con $F_{2,10,0.025} = 5.456$ e $F_{2,10,0.975} = 0.0254$.
:::

::: exercise exr:cint-neyman {level=4 source=neyman1937}
Leggi la parte dell'articolo di Neyman del 1937 che definisce gli intervalli di confidenza. Riporta la sua definizione nella notazione della @def:cint-confidence-set, e spiega in che modo la sua interpretazione del coefficiente di confidenza è coerente con il @pit:cint-probability-of-mu.
:::

::: exercise exr:cint-brown {level=4 source=brown2001}
Brown, Cai e DasGupta dicono che la copertura dell'intervallo di Wald per una proporzione è irregolare, e che lo resta anche per $n$ grande. Usa l'@alg:cint-coverage per calcolarla in $p = 0.2$ per ogni $n$ da 10 a 100. Trova i valori di $n$ con la copertura più bassa e spiega perché la curva oscilla.
:::

::: exercise exr:cint-wilson-1927 {level=4 source=wilson1927}
La nota di Wilson del 1927 risolve una disequazione in $p$ invece di sostituire $\hat p$ nell'errore standard. Segui il suo ragionamento, ricava la @prop:cint-wilson-solves nella sua notazione, e spiega che legame c'è tra il centro del suo intervallo e la legge di successione citata nel titolo.
:::

## Approfondimento

- Un giornale scrive: «il sondaggio ha un margine di errore di 3 punti, quindi il consenso vero è tra il 47 e il 53%.» Che cosa c'è di giusto e che cosa manca in questa frase?
- L'intervallo di Clopper-Pearson non copre mai meno del 95%, mentre l'intervallo di Wilson a volte sì. Quale useresti per un dispositivo medico, e quale per un sondaggio sulle opinioni?
- Uno studio riporta 20 intervalli al livello del 95%, e uno di essi esclude lo zero. Come lo leggeresti?
