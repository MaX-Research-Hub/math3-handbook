---
title: Analisi grafica
source: content/N10-dynamical-systems/01-orbits/04-orb-cobweb.md
source_hash: "a2e5f818"
translator: agent
reviewed_by: ""
---

L'orbita di un'applicazione di un intervallo si può disegnare sul grafico dell'applicazione, senza calcolare nessun numero. La figura mostra subito se un'orbita si avvicina a un punto fisso, e la pendenza del grafico nel punto fisso lo decide.

## Ragnatele

Per passare da $x_n$ a $x_{n+1} = f(x_n)$, muoviti verticalmente dal punto $(x_n, x_n)$ sulla diagonale al punto $(x_n, f(x_n))$ sul grafico. Poi muoviti orizzontalmente fino a ritrovare la diagonale, nel punto $(x_{n+1}, x_{n+1})$. Se ripeti i due movimenti, disegni un percorso di segmenti verticali e orizzontali. Il percorso è la **ragnatela** dell'orbita, e i punti in cui incontra la diagonale sono i punti dell'orbita. Un punto fisso è un punto in cui il grafico attraversa la diagonale.

::: algorithm alg:orb-cobweb (Gli angoli di una ragnatela)
1. In ingresso: un'applicazione $f$, un punto $x_0$ e un numero $n$ di passi.
2. Inizia il percorso in $(x_0, 0)$ e poni $x \leftarrow x_0$.
3. Ripeti $n$ volte: poni $y \leftarrow f(x)$; aggiungi al percorso $(x, y)$ e $(y, y)$; poni $x \leftarrow y$.
4. In uscita: il percorso.
:::

Il primo segmento sale dall'asse al grafico, e poi il percorso va avanti e indietro tra il grafico e la diagonale. La funzione `Cobweb` del pacchetto `iterate` restituisce gli angoli, e le figure di questo libro disegnano la spezzata che li unisce.

```go file=examples/N10/iterate/iterate.go region=cobweb
pts := [][2]float64{{x0, 0}}
x := x0
for k := 0; k < n; k++ {
    y := f(x)
    pts = append(pts, [2]float64{x, y}, [2]float64{y, y})
    x = y
}
return pts
```

La @fig:orb-cobweb mostra due ragnatele dell'applicazione logistica vicino al suo punto fisso $p_\mu = 1 - 1/\mu$. Lì $f_\mu'(x) = \mu (1 - 2x)$, quindi $f_\mu'(p_\mu) = 2 - \mu$. Per $\mu = 2.8$ la pendenza è $-0.8$, e il percorso gira attorno a $p_\mu$ in una spirale quadrata che si stringe. Per $\mu = 3.3$ la pendenza è $-1.3$, e la spirale cresce. Se la pendenza nel punto fisso sta tra $0$ e $1$, il percorso è una scala che sale o scende verso il punto fisso, senza girargli attorno.

::: figure fig:orb-cobweb {fig=n10-orb-cobweb panels=2 width=1.0}
Ragnatele dell'applicazione logistica con la diagonale (tratteggiata). (a) $\mu = 2.8$, da $x_0 = 0.2$: il punto fisso $p = \frac{9}{14}$ ha $f'(p) = -0.8$, e il percorso si avvolge verso l'interno. (b) $\mu = 3.3$, da $x_0 = 0.69$: il punto fisso $p = \frac{23}{33}$ ha $f'(p) = -1.3$, e il percorso si allarga verso un $2$-ciclo.
:::

## Punti fissi attrattivi e repulsivi

::: definition def:orb-attracting-point (Punti fissi attrattivi e repulsivi)
Sia $p$ un punto fisso di un'applicazione continua $f \colon X \to X$. Il punto $p$ è un **punto fisso attrattivo** se ha un intorno $U$ con $f(U) \subseteq U$ e $f^n(x) \to p$ per ogni $x \in U$. È un **punto fisso repulsivo** se ha un intorno $U$ tale che per ogni $x \in U$ con $x \ne p$ vale $f^n(x) \notin U$ per qualche $n$. Se $f$ è un'applicazione di classe $C^1$ di un intervallo e $|f'(p)| = 1$, allora $p$ è un **punto fisso neutro**.
:::

Un punto periodico $x$ di periodo $n$ è un punto periodico attrattivo o repulsivo se è un punto fisso attrattivo o repulsivo di $f^n$. Qualunque sia $f$, un limite di un'orbita è fisso: se $f^n(x) \to p$ e $f$ è continua, allora $f(p) = \lim f(f^n(x)) = \lim f^{n+1}(x) = p$.

In N1 l'iterazione $x_{n+1} = g(x_n)$ converge vicino a un punto fisso $p$ con $|g'(p)| < 1$ (@cor:num-local-fixed-point). Nel linguaggio di questo capitolo il punto fisso è attrattivo, e la distanza da $p$ si riduce geometricamente.

::: theorem thm:orb-attracting (Punti fissi attrattivi)
Sia $f$ un'applicazione di classe $C^1$ di un intervallo aperto $I$ in se stesso, e sia $p \in I$ un punto fisso con $|f'(p)| < 1$. Allora $p$ è attrattivo. Più precisamente, per ogni $k$ con $|f'(p)| < k < 1$ esiste $r > 0$ tale che
$$ |f^n(x) - p| \le k^n |x - p| \qquad (|x - p| \le r , \ n \ge 0) . $$ {#eq:orb-attracting-rate}
:::

::: proof
Poiché $f'$ è continua, esiste $r > 0$ con $J = [p - r, p + r] \subseteq I$ e $|f'(y)| \le k$ per ogni $y \in J$. Per $x \in J$ il teorema di Lagrange dà un punto $y$ compreso tra $x$ e $p$ tale che
$$ |f(x) - p| = |f(x) - f(p)| = |f'(y)| \, |x - p| \le k |x - p| . $$
Quindi $f(x) \in J$, e per induzione $|f^n(x) - p| \le k^n |x - p|$. Poiché $k^n \to 0$, l'orbita di ogni punto di $J$ tende a $p$, e $U$ può essere l'interno di $J$.
:::

Anche il viceversa dell'enunciato di N1 vale, in una forma forte: un'orbita non può convergere a un punto fisso con $|f'(p)| > 1$, a meno che non ci cada sopra.

::: proposition prop:orb-repelling (Punti fissi repulsivi)
Sia $f$ un'applicazione di classe $C^1$ di un intervallo aperto $I$ in se stesso, e sia $p \in I$ un punto fisso con $|f'(p)| > 1$. Allora $p$ è repulsivo. Se $f^n(x) \to p$ per qualche $x \in I$, allora $f^N(x) = p$ per qualche $N$.
:::

::: proof
Scegli $k$ con $1 < k < |f'(p)|$ e $r > 0$ con $J = [p - r, p + r] \subseteq I$ e $|f'(y)| \ge k$ su $J$. Per $x \in J$ il teorema di Lagrange dà $|f(x) - p| \ge k |x - p|$. Sia $x \in J$, $x \ne p$. Se $f^j(x) \in J$ per $0 \le j < m$, allora $|f^m(x) - p| \ge k^m |x - p|$. Poiché $k^m |x - p| \to \infty$, qualche iterata è fuori da $J$, e $p$ è repulsivo con $U$ l'interno di $J$.

Sia $f^n(x) \to p$. Allora esiste $N$ tale che $f^n(x)$ sta nell'interno di $J$ per ogni $n \ge N$. Se $f^N(x) \ne p$, la prima parte applicata a $f^N(x)$ dà un'iterata fuori da $J$, e questo è impossibile. Quindi $f^N(x) = p$.
:::

Quindi un punto fisso con $|f'(p)| \ne 1$ attira o respinge secondo la derivata, e la ragnatela mostra quale dei due casi si verifica. Se $0 < f'(p) < 1$ oppure $f'(p) > 1$, le orbite vicine a $p$ si avvicinano o si allontanano da un solo lato, e se $f'(p) < 0$ passano ogni volta da un lato all'altro. Il Capitolo 2 chiama iperbolico un punto fisso di questo tipo. Un punto fisso con $f'(p) = 0$ è *superattrattivo*: allora $|f(x) - p| \le C |x - p|^2$ vicino a $p$ se $f$ è di classe $C^2$, e il numero di cifre esatte più o meno raddoppia a ogni passo.

::: example ex:orb-cosine
L'applicazione $\cos$ manda $[0, 1]$ in $[\cos 1, 1] \subseteq [0, 1]$, e lì ha un solo punto fisso, $p = 0.7390851332\ldots$. La sua derivata è $-\sin p = -0.6736$, quindi $p$ attira, e le orbite passano da un lato all'altro di $p$. I test del pacchetto `iterate` seguono l'orbita di $1$ finché coincide con $p$ in $15$ cifre.
:::

Il metodo di Newton (@eq:orb-newton) è un'applicazione con punti fissi superattrattivi. La sua derivata è $N'(x) = g(x) g''(x)/g'(x)^2$, che si annulla in una radice semplice $r$ di $g$. Per $g(x) = x^2 - 2$ l'applicazione è $N(x) = \frac12 (x + 2/x)$, e l'orbita di $3$ è $3, \frac{11}{6}, 1.4621, 1.414998, 1.4142138$, con $0, 1, 2, 4$ e $7$ cifre esatte di $\sqrt2$. Il riquadro (a) della @fig:orb-newton mostra la ragnatela.

::: figure fig:orb-newton {fig=n10-orb-newton panels=2 width=1.0}
Il metodo di Newton come applicazione, con la diagonale (tratteggiata). (a) $N(x) = \frac12 (x + 2/x)$ per $x^2 - 2$: la ragnatela da $x_0 = 3$ scende a $\sqrt2$ in pochi passi, poiché $N'(\sqrt2) = 0$. (b) $N(x) = \frac12 (x - 1/x)$ per $x^2 + 1$, che non ha radici reali: i primi $10$ passi da $x_0 = 1.3$ vagano da una parte e dall'altra di $0$ e non si assestano mai.
:::

## Punti fissi neutri

Quando $|f'(p)| = 1$ la derivata non decide niente, e contano i termini successivi dello sviluppo di Taylor. La @fig:orb-neutral mostra due punti fissi neutri in $0$, dove il grafico tocca la diagonale.

::: example ex:orb-neutral
1. Per $f(x) = x + x^2$ vale $f(0) = 0$ e $f'(0) = 1$. Per $x < 0$ vicino a $0$ vale $f(x) - x = x^2 > 0$ e $f(x) < 0$ quando $x > -1$, quindi l'orbita di $x \in (-1, 0)$ cresce verso un punto fisso in $[x, 0]$, che può essere solo $0$. Per $x > 0$ l'orbita cresce e lascia ogni intorno di $0$. Quindi $0$ non è né attrattivo né repulsivo: attira da sinistra e respinge da destra.
2. Per $g(x) = \sin x$ vale $g(0) = 0$ e $g'(0) = 1$, e $0 < \sin x < x$ per $0 < x \le \pi/2$. Quindi l'orbita di $x \in (0, \pi/2]$ decresce verso un punto fisso, che è $0$. Lo stesso vale per $x < 0$ per simmetria, quindi $0$ è attrattivo, benché $g'(0) = 1$.
:::

La convergenza in un punto neutro è lenta. Per $g(x) = \sin x$ lo sviluppo $\sin x = x - x^3/6 + O(x^5)$ dà
$$ \frac{1}{\sin^2 x} = \frac{1}{x^2} + \frac13 + O(x^2) , $$
quindi $1/x_{n+1}^2 - 1/x_n^2 \to \frac13$ lungo un'orbita che tende a $0$. La media di queste differenze dà $1/x_n^2 \sim n/3$, cioè $x_n \sim \sqrt{3/n}$. Allo stesso modo, per $f(x) = x + x^2$ vale $1/f(x) = 1/x - 1 + O(x)$, e $x_n \sim -1/n$. Il programma della @fig:orb-neutral verifica i due tassi: $n x_n^2$ dista meno del $10\%$ da $3$ a $n = 20000$, e $n x_n$ dista meno del $10\%$ da $-1$ a $n = 2000$. Confronta $k^n$ in un punto fisso attrattivo con $f'(p) \ne 0$: dopo $20000$ passi di $\sin$ l'orbita è ancora a circa $0.012$ da $0$.

::: figure fig:orb-neutral {fig=n10-orb-neutral panels=2 width=1.0}
Punti fissi neutri in $0$, con la diagonale (tratteggiata). (a) $f(x) = x + x^2$: l'orbita di $-0.5$ sale lentamente verso $0$, più o meno come $-1/n$, e l'orbita di $0.06$ si allontana. (b) $g(x) = \sin x$: l'orbita di $1.3$ decresce verso $0$, più o meno come $\sqrt{3/n}$.
:::

## Orbite periodiche e regola della catena

Un punto periodico di periodo $n$ è un punto fisso di $f^n$, quindi il teorema e la proposizione qui sopra si applicano a $f^n$. La derivata di $f^n$ si può calcolare lungo il ciclo.

::: proposition prop:orb-cycle-derivative (Derivata lungo un ciclo)
Sia $f$ un'applicazione di classe $C^1$ di un intervallo e sia $x_0$ un punto periodico di periodo $n$, con orbita $x_j = f^j(x_0)$. Allora
$$ (f^n)'(x_0) = \prod_{j=0}^{n-1} f'(x_j) , $$ {#eq:orb-cycle-derivative}
e $(f^n)'(x_j) = (f^n)'(x_0)$ per ogni $j$.
:::

::: proof
La regola della catena applicata a $f^n = f \circ f^{n-1}$ dà $(f^n)'(x_0) = f'(f^{n-1}(x_0)) \, (f^{n-1})'(x_0)$, e per induzione vale l'@eq:orb-cycle-derivative. L'orbita di $x_j$ è lo stesso ciclo, percorso a partire da un altro punto, quindi il prodotto per $x_j$ ha gli stessi fattori in un ordine diverso.
:::

Il numero dell'@eq:orb-cycle-derivative è il *moltiplicatore* del ciclo. Per il @thm:orb-attracting e la @prop:orb-repelling un ciclo attira se il suo moltiplicatore ha modulo minore di $1$ e respinge se ha modulo maggiore di $1$, e questo vale in tutti i suoi punti insieme.

::: example ex:orb-logistic-two-cycle
I $2$-cicli dell'applicazione logistica sono punti fissi di $f_\mu^2$ che $f_\mu$ non fissa. Sviluppa e scomponi:
$$ f_\mu^2(x) - x = -x \big( \mu x - (\mu - 1) \big) \big( \mu^2 x^2 - \mu (\mu + 1) x + (\mu + 1) \big) . $$
I primi due fattori danno i punti fissi $0$ e $p_\mu$. Il fattore di secondo grado ha radici reali quando $(\mu + 1)(\mu - 3) > 0$, quindi per $\mu > 3$ esiste il $2$-ciclo
$$ q_{1,2} = \frac{(\mu + 1) \mp \sqrt{(\mu + 1)(\mu - 3)}}{2\mu} , $$
con $q_1 + q_2 = (\mu + 1)/\mu$ e $q_1 q_2 = (\mu + 1)/\mu^2$. Per l'@eq:orb-cycle-derivative il suo moltiplicatore è
$$ \mu^2 (1 - 2q_1)(1 - 2q_2) = \mu^2 \big( 1 - 2(q_1 + q_2) + 4 q_1 q_2 \big) = 4 + 2\mu - \mu^2 . $$
Il moltiplicatore sta in $(-1, 1)$ per $3 < \mu < 1 + \sqrt6 = 3.449$, e lì il ciclo attira. Per $\mu = 3.3$ il ciclo è $\{ 0.4794, 0.8236 \}$ con moltiplicatore $-0.29$ (@fig:orb-two-cycle). Per $\mu = 3$ il ciclo nasce dal punto fisso $p_\mu$, la cui derivata $2 - \mu$ passa per $-1$ proprio in quel momento. Il Capitolo 5 studia questa biforcazione di raddoppio del periodo, e il Capitolo 7 segue la cascata delle biforcazioni di questo tipo.
:::

::: figure fig:orb-two-cycle {fig=n10-orb-two-cycle panels=2 width=1.0}
Il $2$-ciclo dell'applicazione logistica con $\mu = 3.3$. (a) Nella ragnatela il ciclo $\{ q_1, q_2 \}$ è un quadrato con due angoli sul grafico e due sulla diagonale. (b) Il grafico di $f^2$ incontra la diagonale quattro volte: nei punti fissi $0$ e $p$ di $f$, e in $q_1$ e $q_2$. La pendenza di $f^2$ in $q_1$ e in $q_2$ è $4 + 2\mu - \mu^2 = -0.29$.
:::

::: check chk:orb-cobweb
1. Classifica i punti fissi di $f_\mu$ per $\mu = 0.5$, $\mu = 2$ e $\mu = 3.5$ come attrattivi, repulsivi o neutri.
2. Trova i punti fissi di $x \mapsto 2x - x^2$ e di' se attirano.
3. I punti $0$ e $-1$ formano un $2$-ciclo di $x \mapsto x^2 - 1$. Calcola il suo moltiplicatore.
:::
