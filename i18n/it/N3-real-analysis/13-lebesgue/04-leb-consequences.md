---
title: Conseguenze del criterio
source: content/N3-real-analysis/13-lebesgue/04-leb-consequences.md
source_hash: "5e4671b2"
translator: agent
reviewed_by: ""
---

Il criterio di Lebesgue trasforma le domande sulle somme superiore e inferiore in domande sugli insiemi di discontinuità. Molti fatti di N1 seguono allora in poche righe. Il criterio dà anche un insieme chiuso che non è piccolo e, a partire da questo, una funzione limitata che è limite di funzioni integrabili ma non è integrabile.

## Algebra delle funzioni integrabili

::: proposition prop:leb-compositions (Operazioni che conservano l'integrabilità)
Siano $f$ e $g$ integrabili su $[a, b]$.

1. Le funzioni $f + g$, $f g$ e $|f|$ sono integrabili.
2. Se $\varphi$ è continua su un intervallo chiuso e limitato che contiene $f([a, b])$, allora $\varphi \circ f$ è integrabile.
3. Se $|g(x)| \ge c$ per ogni $x$ e per un $c > 0$, allora $1/g$ è integrabile.
:::

::: proof
Siano $D_f$ e $D_g$ gli insiemi di discontinuità di $f$ e $g$. Hanno misura nulla per il @thm:leb-criterion, e quindi anche $D_f \cup D_g$ per la @prop:leb-countable-union. Ciascuna funzione dell'elenco è limitata ed è continua in ogni punto esterno a $D_f \cup D_g$. Per esempio, $\varphi \circ f$ è limitata perché $\varphi$ è continua su un intervallo compatto, ed è continua ovunque $f$ lo è. Quindi l'insieme di discontinuità di ciascuna funzione è un sottoinsieme di un insieme di misura nulla. Un sottoinsieme di un insieme di misura nulla ha misura nulla, e il @thm:leb-criterion dà il risultato.
:::

N1 ha dimostrato i casi di $f + g$ e $|f|$ con le somme, e il caso di $f g$ con una stima separata (@exr:ri-product). Con il criterio, tutti i casi hanno la stessa dimostrazione. Una composizione $f \circ g$ di due funzioni integrabili non è sempre integrabile, anche quando $f$ ha una sola discontinuità (@exr:leb-composition-fails). La continuità di $\varphi$ nel punto 2 non può essere indebolita alla sola integrabilità.

## Funzioni monotone e funzione di Thomae

Una funzione monotona ha al più una quantità numerabile di discontinuità (@prop:monotone-discontinuities-countable). Un insieme numerabile ha misura nulla. Quindi il @thm:leb-criterion dà di nuovo il @thm:monotone-integrable.

La funzione di Thomae $T$ ha $T(p/q) = 1/q$ per una frazione $p/q$ ridotta ai minimi termini con $q \ge 1$, e $T(x) = 0$ per $x$ irrazionale. È continua in ogni punto irrazionale e discontinua in ogni punto razionale (@prop:cont-thomae). I razionali hanno misura nulla, quindi $T$ è integrabile su $[0, 1]$. Ciascun pezzo di una partizione contiene un punto irrazionale, quindi $L(T, P) = 0$ per ogni $P$, e l'integrale è $0$.

La @fig:leb-thomae mostra la somma superiore per dieci pezzi uguali. Le somme superiori $U(T, P_n)$ per $n$ pezzi uguali valgono $0.4567$, $0.1308$, $0.0374$ e $0.0111$ per $n = 10$, $100$, $1000$ e $10\,000$. Tendono a $0$, ma lentamente. Quando $n$ cresce di un fattore $10$, la somma superiore cala di un fattore circa $3.4$, vicino a $\sqrt{10} \approx 3.16$.

::: figure fig:leb-thomae {fig=n3-leb-thomae width=0.85}
La funzione di Thomae su $[0, 1]$, disegnata nelle frazioni con denominatore al più $20$, e la somma superiore per dieci pezzi uguali. Su ogni pezzo l'estremo superiore è $1/q$, dove $q$ è il più piccolo denominatore di una frazione nel pezzo. La somma superiore è $0.4567$, e la somma inferiore è $0$.
:::

## Un insieme di Cantor grasso

L'insieme di Cantor ha misura nulla (@ex:leb-cantor-null), perché gli intervalli rimossi hanno lunghezza totale $1$. Se ne rimuoviamo meno, l'insieme che resta è comunque chiuso e non contiene intervalli, ma non è piccolo.

Sia $S_0 = [0, 1]$. Se $S_{k-1}$ è un'unione di $2^{k-1}$ intervalli chiusi disgiunti di uguale lunghezza, togliamo da ciascuno l'intervallo aperto centrale di lunghezza $4^{-k}$. Il risultato $S_k$ è un'unione di $2^k$ intervalli chiusi disgiunti di uguale lunghezza. La lunghezza totale rimossa al passo $k$ è $2^{k-1} 4^{-k} = 2^{-k-1}$, quindi
$$ |S_k| = 1 - \sum_{j=1}^{k} 2^{-j-1} = \frac12 + 2^{-k-1} , $$ {#eq:leb-fat-length}
dove $|S_k|$ è la lunghezza totale degli intervalli di $S_k$. Ciascun intervallo di $S_k$ ha allora lunghezza $(\frac12 + 2^{-k-1}) 2^{-k}$, che è maggiore di $4^{-k-1}$, quindi il passo successivo è possibile. L'insieme $S = \bigcap_k S_k$ è un **insieme di Cantor grasso**.

::: proposition prop:leb-fat-cantor (L'insieme di Cantor grasso)
L'insieme di Cantor grasso $S$ è chiuso, non contiene intervalli di lunghezza positiva e non ha misura nulla. La sua funzione indicatrice $\mathbf 1_S$ è discontinua in ogni punto di $S$ e continua in ogni punto di $[0, 1] \setminus S$. Quindi $\mathbf 1_S$ non è integrabile secondo Riemann.
:::

::: proof
Ciascun $S_k$ è chiuso, quindi $S$ è chiuso. Ciascun intervallo di $S_k$ ha lunghezza al più $2^{-k}$, e un intervallo contenuto in $S$ è contenuto in un intervallo di $S_k$ per ogni $k$. Quindi ha lunghezza $0$.

Supponiamo che intervalli aperti $I_1, I_2, \dots$ coprano $S$ con lunghezza totale minore di $\frac12$. Gli intervalli aperti rimossi hanno lunghezza totale $\frac12$, e insieme agli $I_j$ formano una famiglia numerabile di intervalli aperti che copre $[0, 1]$. La sua lunghezza totale è minore di $1$, il che contraddice il @thm:leb-interval-not-null. Quindi $S$ non ha misura nulla.

Sia $x \in S$. Ciascun intorno di $x$ non è contenuto in $S$, quindi contiene punti in cui $\mathbf 1_S = 0$, e $\omega_{\mathbf 1_S}(x) = 1$. Il complementare di $S$ in $[0, 1]$ è aperto in $[0, 1]$, e $\mathbf 1_S = 0$ su di esso, quindi $\mathbf 1_S$ è continua lì. L'insieme di discontinuità è $S$, e il @thm:leb-criterion mostra che $\mathbf 1_S$ non è integrabile.
:::

La @fig:leb-fat-cantor mostra i primi passi e le celle cattive di $\mathbf 1_S$. Le funzioni $\mathbf 1_{S_k}$ sono funzioni a gradini, quindi sono integrabili, con integrali $\frac12 + 2^{-k-1}$. In ogni punto decrescono verso $\mathbf 1_S$. Il limite non è integrabile, quindi un limite puntuale di una successione decrescente di funzioni integrabili, tutte limitate da $1$, può non essere integrabile. Nel linguaggio dell'@alg:leb-bad-intervals, il programma `oscillation` dà $\beta_n = 0.5605$ per $n = 1024$ e $\beta_n = 0.5078$ per $n = 65\,536$ con $\varepsilon = \frac12$. La lunghezza cattiva tende a $|S| = \frac12$ e non a $0$.

::: figure fig:leb-fat-cantor {fig=n3-leb-fat-cantor width=0.85}
(a) Gli stadi $S_0, \dots, S_4$ dell'insieme di Cantor grasso. Al passo $k$ l'intervallo centrale di lunghezza $4^{-k}$ viene rimosso da ciascuno dei $2^{k-1}$ intervalli, e la lunghezza totale tende a $\frac12$. (b) La lunghezza totale $\beta_n$ delle celle cattive di $\mathbf 1_S$ per $n = 2^4, \dots, 2^{16}$ celle, con $\varepsilon = \frac12$. Tende a $\frac12$, quindi $\mathbf 1_S$ non è integrabile.
:::

L'integrale superiore di $\mathbf 1_S$ è $\frac12$, poiché $\mathbf 1_{S_k} \ge \mathbf 1_S$ e poiché $U(\mathbf 1_S, P) \ge \frac12$ per ogni partizione $P$. Per la seconda disuguaglianza, i pezzi di $P$ che incontrano $S$ coprono $S$, e il ragionamento della dimostrazione precedente si applica a essi. L'integrale inferiore è $0$, poiché ogni pezzo di una partizione incontra un intervallo rimosso. Una teoria dell'integrale che voglia assegnare a $\mathbf 1_S$ l'integrale $\frac12$, cioè il limite degli integrali di $\mathbf 1_{S_k}$, richiede più delle somme di Riemann.

::: remark rem:leb-volterra (La funzione di Volterra)
Un insieme di Cantor grasso dà anche una derivata non integrabile. Volterra costruì una funzione $V$ su $[0, 1]$ derivabile in ogni punto, con derivata limitata $V'$, tale che $V'$ è discontinua in ogni punto di un insieme di Cantor grasso. Per il @thm:leb-criterion, $V'$ non è integrabile secondo Riemann. Quindi il teorema fondamentale del calcolo nella forma $\int_a^b V' = V(b) - V(a)$ non può nemmeno essere enunciato per $V$ con l'integrale di Riemann. L'@exr:leb-volterra abbozza la costruzione.
:::

::: check chk:leb-consequences
1. La funzione $\sqrt{T}$, dove $T$ è la funzione di Thomae, è integrabile su $[0, 1]$? Quanto vale il suo integrale?
2. Perché un sottoinsieme di un insieme di misura nulla ha misura nulla?
3. La funzione indicatrice del complementare dell'insieme di Cantor grasso è integrabile su $[0, 1]$?
:::
