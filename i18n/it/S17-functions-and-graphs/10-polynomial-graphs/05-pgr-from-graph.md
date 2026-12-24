---
title: "Dal grafico alla formula"
source: content/S17-functions-and-graphs/10-polynomial-graphs/05-pgr-from-graph.md
source_hash: "2860c403"
translator: agent
reviewed_by: ""
---

Finora siamo andati da una formula a un grafico. Ora facciamo il percorso inverso. Le radici e le loro molteplicità determinano un polinomio a meno di un fattore numerico, e un altro punto determina quel fattore. Alla fine torniamo alla scatola dell'apertura del capitolo.

## Le radici determinano il polinomio a meno di un fattore

::: proposition prop:pgr-from-roots (Un polinomio dalle sue radici)
Sia $p$ di grado $n$ e coefficiente direttore $c$. Supponiamo che le radici reali distinte $r_1, \dots, r_m$ di $p$ abbiano le molteplicità $k_1, \dots, k_m$ con $k_1 + \dots + k_m = n$. Allora
$$ p(x) = c\,(x - r_1)^{k_1} \cdots (x - r_m)^{k_m}. $$
:::

::: proof
Per il @thm:pgr-count, $p(x) = (x - r_1)^{k_1} \cdots (x - r_m)^{k_m} \, s(x)$. Il prodotto delle potenze ha grado $n$, lo stesso di $p$. Quindi $s$ ha grado 0: è una costante non nulla. Per la @prop:pgr-leading-product, il coefficiente direttore di $p$ è questa costante, quindi $s = c$.
:::

Quando leggiamo un grafico, vediamo le radici e se il grafico attraversa o tocca l'asse. Se il grado è noto e le molteplicità lo raggiungono, il polinomio è $c$ moltiplicato per un prodotto noto. Un altro punto del grafico dà $c$.

::: example ex:pgr-read-cubic (Una cubica dal suo grafico)
Una cubica interseca l'asse $x$ in $-2$, 1 e 3, e il suo grafico passa per $(0, 6)$. Trovala.

Tre radici semplici esauriscono il grado 3. Quindi $p(x) = c(x + 2)(x - 1)(x - 3)$. Allora $p(0) = c \cdot 2 \cdot (-1) \cdot (-3) = 6c$. Da $6c = 6$ si ha $c = 1$, e $p(x) = (x + 2)(x - 1)(x - 3) = x^3 - 2x^2 - 5x + 6$.
:::

::: example ex:pgr-read-quartic (Un polinomio di quarto grado che tocca l'asse)
Il grafico di un polinomio di grado 4 tocca l'asse $x$ in $-1$, lo attraversa in 2 e in 4, e passa per $(0, 4)$. Trova il polinomio.

Dove il grafico tocca l'asse la molteplicità è pari, almeno 2. Dove lo attraversa è dispari, almeno 1. Poiché $2 + 1 + 1 = 4$ è il grado, queste sono esattamente le molteplicità. Quindi $p(x) = c(x + 1)^2 (x - 2)(x - 4)$, e $p(0) = c \cdot 1 \cdot (-2) \cdot (-4) = 8c = 4$. Quindi $c = \frac12$ e
$$ p(x) = \tfrac12 (x + 1)^2 (x - 2)(x - 4). $$
La @fig:pgr-read mostra entrambi i grafici.
:::

::: figure fig:pgr-read {fig=s17-pgr-read width=1}
(a) Il grafico di $y = (x + 2)(x - 1)(x - 3)$ che passa per $(0, 6)$. (b) Il grafico di $y = \frac12 (x + 1)^2 (x - 2)(x - 4)$ che passa per $(0, 4)$ e tocca l'asse in $-1$.
:::

::: pitfall pit:pgr-degree-unknown (Un grafico non mostra il grado)
Senza il grado, le radici non determinano il polinomio. I grafici di $(x + 2)(x - 1)(x - 3)$ e $(x + 2)(x - 1)(x - 3)(x^2 + 1)$ hanno le stesse radici, gli stessi segni e gli stessi estremi, poiché $x^2 + 1 > 0$. Un fattore senza radici reali non lascia alcuna traccia sull'asse $x$. Un disegno che mostra solo una finestra del grafico non permette di distinguerli con certezza. Per il @thm:rft-interpolation, $n + 1$ punti determinano un polinomio di grado al massimo $n$, ma solo quando conosciamo il limite $n$.
:::

## Di nuovo la scatola

Torniamo al cartone di 30 cm per 20 cm. Il volume è
$$ V(x) = x(30 - 2x)(20 - 2x) = 4x(15 - x)(10 - x), \qquad 0 < x < 10. $$
Come polinomio su tutto $\mathbb{R}$, $V$ ha le radici semplici 0, 10 e 15, e il termine di grado massimo $4x^3$. Su $(0, 10)$ i fattori $x$, $15 - x$ e $10 - x$ sono positivi, quindi $V(x) > 0$, come deve essere per un volume. I valori di $V$ fuori da $(0, 10)$ non hanno significato per la scatola, ma ci aiutano a disegnare il grafico: interseca l'asse in 0, 10 e 15.

::: example ex:pgr-box (Una scatola da un litro)
Per quali tagli $x$ la scatola contiene 1000 cm³, un litro?

Risolviamo $4x(15 - x)(10 - x) = 1000$, cioè $x(15 - x)(10 - x) = 250$. Sviluppando: $x^3 - 25x^2 + 150x - 250 = 0$. Le radici razionali candidate dividono 250. Proviamo $x = 5$: $125 - 625 + 750 - 250 = 0$. La regola di Ruffini dà
$$ x^3 - 25x^2 + 150x - 250 = (x - 5)(x^2 - 20x + 50). $$
L'equazione di secondo grado ha per radici $10 \pm \sqrt{50} = 10 \pm 5\sqrt2$. Solo $10 - 5\sqrt2 \approx 2.93$ appartiene a $(0, 10)$. Quindi ci sono due tagli: $x = 5$ cm, con la scatola $20 \times 10 \times 5$, e $x = 10 - 5\sqrt2 \approx 2.93$ cm. La @fig:pgr-box mostra il grafico di $V$ e la retta $V = 1000$.
:::

::: figure fig:pgr-box {fig=s17-pgr-box width=0.7}
Il grafico di $V(x) = 4x(15 - x)(10 - x)$ per $0 \le x \le 10$ e la retta tratteggiata $V = 1000$. Si incontrano in $x = 10 - 5\sqrt2 \approx 2.93$ e in $x = 5$. Tra questi due tagli la scatola contiene più di un litro.
:::

Lo schema dei segni di $V(x) - 1000 = 4(x - 5)(x^2 - 20x + 50)$ ci dice di più. Le radici sono $10 - 5\sqrt2$, 5 e $10 + 5\sqrt2$, tutte semplici, e il coefficiente direttore è positivo. Da destra, i segni sono $+$, $-$, $+$, $-$. Quindi su $(0, 10)$ la scatola contiene più di un litro esattamente quando $10 - 5\sqrt2 < x < 5$. Il volume massimo si trova da qualche parte in questo intervallo. Il grafico mostra un massimo vicino a $x = 3.9$ con $V \approx 1056$. N1 ne trova la posizione esatta con la derivata.

::: check chk:pgr-from-graph
1. Una cubica tocca l'asse $x$ in 3, lo attraversa in $-1$ e passa per $(0, -9)$. Trovala.
2. Il grafico di un polinomio di grado 4 è simmetrico rispetto all'asse $y$, tocca l'asse $x$ in 2 e passa per $(0, 8)$. Trovalo.
3. Da un cartone di 16 cm per 10 cm si ritagliano quadrati di lato $x$ cm agli angoli. Per quale $x$ il volume è 144 cm³?
:::
