---
title: "Collegamento: flussi sul toro e frazioni continue"
source: content/N10-dynamical-systems/06-circle-homeomorphisms/07-rotn-link-t1.md
source_hash: "b493d9ab"
translator: agent
reviewed_by: ""
---

Questa sezione ritorna alla domanda di Poincaré sui flussi sul toro e trova i ritorni più vicini di una rotazione irrazionale con la frazione continua del numero di rotazione, come in T1. I capitoli successivi non la usano.

## Flussi sul toro {#sec:rotn-torus-flows link=T1}

Sia $v(x, y)$ una funzione di classe $C^1$ di periodo $1$ sia in $x$ sia in $y$ e considera il sistema $x' = 1$, $y' = v(x, y)$ sul toro $\mathbb{R}^2/\mathbb{Z}^2$. Una soluzione con $x(0) = 0$ ha $x(t) = t$, e $y(t)$ risolve $y' = v(t, y)$. Sia $F(s)$ il valore in $t = 1$ della soluzione con $y(0) = s$. Allora $F$ è il sollevamento dell'applicazione di ritorno alla circonferenza $\{ x = 0 \}$. È continua e crescente, poiché le soluzioni non possono incrociarsi, e $F(s + 1) = F(s) + 1$, poiché $y + 1$ è una soluzione ogni volta che lo è $y$. Quindi $F$ è il sollevamento di un omeomorfismo della circonferenza, come nell'applicazione di Prüfer della @sec:rotn-homeomorphisms, anzi, di un diffeomorfismo di classe $C^1$. Il suo numero di rotazione è la pendenza media delle orbite,
$$ \rho(F) = \lim_{t \to \infty} \frac{y(t)}{t} . $$
Per il @thm:rotn-rational il toro ha un'orbita chiusa quando $\rho$ è razionale, e per il teorema di Denjoy ogni orbita è densa quando $\rho$ è irrazionale e $v$ è di classe $C^2$. Questo risponde alla domanda di Poincaré da cui è nato l'argomento [@poincare1885; @denjoy1932].

Il caso più semplice è il flusso lineare con $v = \alpha$ costante. La sua applicazione di ritorno è la rotazione $R_\alpha$, come nella @sec:orb-flows-maps. La @fig:rotn-torus-flow mostra un'orbita e i suoi incroci con la sezione.

::: figure fig:rotn-torus-flow {fig=n10-rotn-torus-flow panels=2 width=1.0}
Il flusso lineare $x' = 1$, $y' = \alpha$ sul toro, disegnato sul quadrato unitario con i lati opposti incollati, per il rapporto aureo $\alpha = (\sqrt5 - 1)/2$. (a) L'orbita di $(0, 0)$ per $0 \le t \le 8$; l'orbita incontra il lato sinistro nei punti $y_n = n\alpha \bmod 1$. (b) I punti $y_0, \ldots, y_8$ della sezione, i primi passi di un'orbita di $R_\alpha$; i ritorni più vicini a $y_0 = 0$ avvengono per $n = 1, 2, 3, 5, 8$.
:::

## Ritorni più vicini e convergenti

Sia $\rho$ irrazionale, con la frazione continua $\rho = [a_0; a_1, a_2, \ldots]$ della @def:cfr-continued-fraction e con le convergenti $p_k/q_k$ della @def:cfr-convergent. I tempi di ritorno più vicini di $\rho$ sono definiti nella @sec:rotn-denjoy: sono i $q \ge 1$ tale che $\| q\rho \| < \| j\rho \|$ per $1 \le j < q$. La frazione continua li elenca tutti.

::: proposition prop:rotn-closest-returns (I ritorni più vicini sono i denominatori delle convergenti)
Sia $\rho$ irrazionale, con le convergenti $p_k/q_k$.

1. Ogni denominatore $q_k$ con $k \ge 1$ è un tempo di ritorno più vicino di $\rho$, e $\| q_k \rho \| = |q_k \rho - p_k|$.
2. Ogni tempo di ritorno più vicino $q \ge 2$ è uno dei $q_k$.
3. Le differenze $q_k \rho - p_k$ alternano il segno, quindi i ritorni più vicini dell'orbita di $0$ rispetto a $R_\rho$ si avvicinano a $0$ a turno dai due lati.
:::

::: proof
1. Sia $k \ge 1$ e $1 \le j < q_k$. Per ogni intero $p$ la frazione $p/j$ differisce da $p_k/q_k$, poiché $p_k/q_k$ è ridotta ai minimi termini e $j < q_k$. Il @thm:cfr-best-approximation, applicato con $n = k$, dà $|j\rho - p| > |q_k\rho - p_k|$ per ogni $p$, quindi $\| j\rho \| > |q_k \rho - p_k|$. Per il @thm:cfr-error vale $|q_k\rho - p_k| < 1/q_{k+1} \le \frac12$ per $k \ge 1$, quindi questo numero è $\| q_k\rho \|$.
2. È l'enunciato «ogni migliore approssimazione è una convergente», cioè l'@exr:cfr-best-converse, nel linguaggio della circonferenza.
3. Per il @thm:cfr-error, $\rho - p_k/q_k$ ha il segno di $(-1)^k$.
:::

Per il rapporto aureo tutti i quozienti parziali sono $1$, e i $q_k$ sono i numeri di Fibonacci. Per $\sqrt2 = [1; 2, 2, 2, \ldots]$ i $q_k$ sono $1, 2, 5, 12, 29, 70, \ldots$. La funzione `ClosestReturns` del pacchetto `rotation` trova direttamente i ritorni più vicini di un'orbita e verifica entrambi gli elenchi. Un quoziente parziale grande $a_{k+1}$ significa una lunga attesa da $q_k$ a $q_{k+1} = a_{k+1} q_k + q_{k-1}$, e un ritorno ravvicinato in $q_k$, poiché $\| q_k \rho \| < 1/q_{k+1}$. Quindi i numeri $\rho$ con quozienti parziali limitati, come il rapporto aureo, sono quelli che i numeri razionali approssimano peggio, e le orbite di $R_\rho$ si distribuiscono in modo più uniforme. Sono i numeri dei teoremi di Arnold e Herman sulla coniugazione liscia.

## Il teorema delle tre distanze

I punti $0, \rho, 2\rho, \ldots, (N - 1)\rho$ dividono la circonferenza in $N$ archi. I ritorni più vicini ne controllano le lunghezze, e il risultato fu congetturato da Steinhaus e dimostrato da Vera Sós, Stanisław Świerczkowski e altri alla fine degli anni cinquanta [@swierczkowski1958].

::: proposition prop:rotn-three-distance (Il teorema delle tre distanze)
Per ogni reale $\rho$ e ogni $N \ge 1$, i punti $j\rho \bmod 1$, $0 \le j < N$, dividono la circonferenza in archi di al più tre lunghezze diverse. Quando ce ne sono tre, la più grande è la somma delle altre due.
:::

Non ne diamo qui la dimostrazione. La lunghezza minima è facile da trovare: due dei punti differiscono di $d\rho$ con $1 \le d < N$. Quindi l'arco più corto ha lunghezza $\| q\rho \|$, dove $q < N$ è il più grande dei tempi di ritorno più vicini, ed è un $q_k$ per la @prop:rotn-closest-returns. L'@exr:rotn-three-gaps calcola le altre lunghezze per $\rho = \sqrt2 - 1$ e per $N$ piccolo. La @fig:rotn-three-distance mostra le lunghezze per il rapporto aureo. La funzione `Gaps` del pacchetto `rotation` le calcola e il suo test verifica il teorema per $N \le 400$.

::: figure fig:rotn-three-distance {fig=n10-rotn-three-distance panels=1 width=0.8}
Le lunghezze degli archi determinati dai punti $j\alpha \bmod 1$, $0 \le j < N$, per il rapporto aureo $\alpha = (\sqrt5 - 1)/2$ e $2 \le N \le 40$, su scala logaritmica. Per ogni $N$ ci sono al più tre lunghezze, e ce ne sono due se e solo se $N$ è un numero di Fibonacci $2, 3, 5, 8, 13, 21, 34$. Tutte le lunghezze sono potenze $\alpha^j$ di $\alpha$.
:::

::: check chk:rotn-link-t1
1. Trova i primi cinque tempi di ritorno più vicino di $\rho = \sqrt3 - 1 = [0; 1, 2, 1, 2, \ldots]$.
2. Il flusso $x' = 1$, $y' = \frac25$ sul toro ha orbite chiuse. Quanti giri fa ciascuna nella direzione $x$ prima di chiudersi?
3. Quante lunghezze diverse hanno gli archi determinati dai punti $0, \frac13, \frac23$ sulla circonferenza?
:::
