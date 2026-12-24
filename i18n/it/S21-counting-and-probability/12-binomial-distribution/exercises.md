---
title: Esercizi
source: content/S21-counting-and-probability/12-binomial-distribution/exercises.md
source_hash: "651fb247"
translator: agent
reviewed_by: ""
---

::: exercise exr:bdi-which {level=1}
Quali di questi sono $n$ prove di Bernoulli per un $n$ fissato? Indica $n$ e $p$ quando lo sono. (a) Si lancia un dado 10 volte, e il successo è un numero maggiore di 4. (b) Si danno cinque carte da un mazzo, e il successo è una carta di picche. (c) Un giocatore esegue tiri liberi fino al primo errore. (d) Ognuno dei 50 semi in un grande sacchetto di semi germina con probabilità 0.8, in modo indipendente, e un seme che germina è il successo.
:::

::: exercise exr:bdi-family {level=1}
Una famiglia ha 4 figli. Supponiamo che ogni figlio sia maschio con probabilità $\frac{1}{2}$, in modo indipendente. Trova la probabilità di 2 maschi e 2 femmine. Trova la probabilità che un sesso abbia 3 figli e l'altro 1. Quale dei due è più probabile?
:::

::: exercise exr:bdi-shooter {level=1}
Un giocatore segna a ogni tiro con probabilità 0.4, in modo indipendente, e esegue 8 tiri. Trova la probabilità di esattamente 3 gol e di almeno 1 gol. Trova la media e la deviazione standard del numero di gol.
:::

::: exercise exr:bdi-bulbs {level=1}
Una fabbrica produce lampadine e il 3% è difettoso. Una scatola contiene 20 lampadine. Trova la probabilità che nessuna lampadina nella scatola sia difettosa e che al massimo 1 lampadina sia difettosa. Trova il numero atteso di lampadine difettose in una scatola.
:::

::: exercise exr:bdi-seven {level=1}
Costruisci la tabella di $\operatorname{Bin}(7, \frac{1}{2})$. Trova i suoi valori più probabili con la @prop:bdi-mode e verificali nella tabella.
:::

::: exercise exr:bdi-np {level=1}
Una variabile aleatoria con distribuzione binomiale ha media 12 e deviazione standard 3. Trova $n$ e $p$.
:::

::: exercise exr:bdi-rolls {level=2}
Quante volte devi lanciare un dado affinché la probabilità di almeno un sei sia maggiore di 0.9?
:::

::: exercise exr:bdi-planes {level=2}
Un aereo ha 50 posti. La compagnia aerea vende 52 biglietti, perché ogni passeggero si presenta al volo con probabilità 0.9, in modo indipendente. Trova la probabilità che si presentino più passeggeri dei posti. Trova il numero atteso di passeggeri che si presentano.
:::

::: exercise exr:bdi-series {level=2}
Due squadre giocano una serie, e la prima a vincere 4 partite vince la serie. La squadra A vince ogni partita con probabilità 0.6, in modo indipendente. Spiega perché la probabilità che A vinca la serie è la stessa della probabilità che A vinca almeno 4 partite su 7, se si giocano tutte le 7 partite. Trova questa probabilità.
:::

::: exercise exr:bdi-mirror {level=2}
Siano $X$ e $Y$ variabili con distribuzione $\operatorname{Bin}(n, p)$ e $\operatorname{Bin}(n, 1 - p)$. Dimostra con la formula del @thm:bdi-formula che $P(X = k) = P(Y = n - k)$ per ogni $k$.
:::

::: exercise exr:bdi-guess {level=2}
Un test ha 12 domande e ogni domanda ha 3 scelte. Uno studente risponde a caso a ogni domanda. Trova il numero atteso e la deviazione standard delle risposte esatte. Trova la probabilità di almeno 6 risposte esatte.
:::

::: exercise exr:bdi-which-p {level=2}
Sia $X$ una variabile con distribuzione $\operatorname{Bin}(20, p)$. Per quali valori di $p$ il 5 è un valore di massima probabilità per $X$?
:::

::: exercise exr:bdi-six-tosses {level=2}
Una moneta dà 5 teste in 6 lanci. Trova la probabilità di un risultato lontano da 3 almeno altrettanto, nei due sensi, per una moneta equilibrata. Dubiti della moneta? Quali numeri di teste in 6 lanci ti farebbero dubitare?
:::

::: exercise exr:bdi-even {level=3}
Sia $X$ una variabile con distribuzione $\operatorname{Bin}(n, p)$ e sia $q = 1 - p$. Dimostra che
$$ P(X \text{ è pari}) = \frac{1 + (q - p)^n}{2}. $$
Verifica la regola per $n = 2$.
:::

::: exercise exr:bdi-mean-direct {level=3}
Usa la regola $k \binom{n}{k} = n \binom{n-1}{k-1}$ della @prop:cmb-chair e il @thm:bnt-binomial per dimostrare $E(X) = np$ per la distribuzione $\operatorname{Bin}(n, p)$ dalla definizione di valore atteso.
:::

::: exercise exr:bdi-sum {level=3}
Sia $X$ il numero di successi nelle prime $m$ di $m + n$ prove di Bernoulli e $Y$ il numero di successi nelle ultime $n$. Spiega perché $X + Y$ ha distribuzione $\operatorname{Bin}(m + n, p)$. Confronta i due modi di trovare $P(X + Y = k)$ e deduci la regola dell'@exr:bnt-vandermonde.
:::

::: exercise exr:bdi-points {level=4}
Due giocatori giocano una serie di partite, e ognuno vince ogni partita con probabilità $\frac{1}{2}$. La posta va al primo giocatore che vince un numero fissato di partite. Il gioco viene interrotto quando al giocatore A mancano 2 vittorie e al giocatore B ne mancano 3. (a) Spiega perché il gioco sarebbe finito in al massimo altre 4 partite. (b) Trova la probabilità che A vinca e dividi una posta di 32 monete in modo equo. (c) Trova una formula per la probabilità che A vinca quando ad A mancano $a$ vittorie e a B ne mancano $b$.
:::

::: exercise exr:bdi-how-many {level=4}
Sia $X$ il numero di teste in $n$ lanci di una moneta con probabilità $p$ di testa. (a) Usa l'@exr:rvr-chebyshev per dimostrare che
$$ P\left(\left|\frac{X}{n} - p\right| \ge 0.1\right) \le \frac{p(1 - p)}{0.01\, n} \le \frac{25}{n}. $$
(b) Quanti lanci rendono questa probabilità al massimo 0.05, per ogni $p$? (c) Spiega perché, per ogni $\varepsilon > 0$, la probabilità che $\frac{X}{n}$ differisca da $p$ di almeno $\varepsilon$ tende a 0 al crescere di $n$.
:::

## Parliamone

1. Una previsione meteorologica dice «70% di probabilità di pioggia» per ciascuno dei prossimi 10 giorni. Il numero di giorni piovosi è una variabile aleatoria binomiale? Discuti le tre condizioni della @sec:bdi-trials.
2. Il numero più probabile di teste in 100 lanci ha una probabilità di appena 0.08. Come può il valore più probabile essere comunque improbabile?
3. Dopo 16 teste su 20 lanci, un amico dice «la probabilità che la moneta sia equilibrata è 0.012». Che cosa c'è di sbagliato in questa frase?
4. Progetto. Ogni alunno lancia una moneta 20 volte e annota il numero di teste. Raccogli i numeri della classe in un istogramma e confrontalo con la @fig:bdi-tail. Calcola la media e la deviazione standard dei numeri e confrontale con 10 e $\sqrt{5} \approx 2.24$. Quale frazione dei numeri è compresa tra 8 e 12? La distribuzione binomiale dà circa 0.74.
