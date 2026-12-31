---
title: Convergenza in distribuzione
source: content/P1-probability/11-central-limit-theorem/02-clt-distribution.md
source_hash: "d527be63"
translator: agent
reviewed_by: ""
---

Il teorema del limite centrale è un enunciato sulla convergenza in distribuzione (@def:convergence-in-distribution). Ricorda la definizione: $X_n \xrightarrow{d} X$ quando $F_{X_n}(x) \to F_X(x)$ in ogni punto $x$ in cui $F_X$ è continua. Le variabili possono essere definite su spazi di probabilità diversi, perché entrano in gioco solo le loro funzioni di ripartizione. Questa sezione raccoglie i fatti su questo tipo di convergenza che il resto del capitolo usa.

## Perché solo i punti di continuità

Le costanti $X_n = \frac1n$ convergono a 0, ma $F_{X_n}(0) = 0$ per ogni $n$, mentre il limite ha $F(0) = 1$. Una successione di funzioni di ripartizione può convergere in ogni punto tranne nei punti di salto del limite, e la definizione deve consentire questo. Per il teorema del limite centrale, il limite $\Phi$ è continuo, quindi la condizione vale in ogni $x$. Ma le leggi dei $Z_n$ possono avere salti propri, come per le somme di lanci di moneta. Nell'esempio che segue la successione è discreta e il limite è continuo.

::: example ex:clt-geometric-exponential (Tempi di attesa geometrici diventano esponenziali)
Sia $\lambda > 0$. Per $n > \lambda$, sia $G_n$ geometrica con probabilità di successo $p_n = \frac{\lambda}{n}$ (@def:geometric), quindi $\mathbb{P}(G_n > k) = (1 - p_n)^k$ per $k = 0, 1, 2, \ldots$. Pensa a una prova ogni $\frac1n$ di secondo. Il tempo di attesa in secondi è $T_n = \frac{G_n}{n}$. Per $x \ge 0$,
$$ \mathbb{P}(T_n > x) = \mathbb{P}(G_n > nx) = \Big(1 - \frac{\lambda}{n}\Big)^{\lfloor nx \rfloor} . $$
L'esponente è $nx - \theta$ con $0 \le \theta < 1$. Il fattore $(1 - \frac{\lambda}{n})^{-\theta}$ tende a 1, e $(1 - \frac{\lambda}{n})^{nx} \to e^{-\lambda x}$ per la @prop:elem-exp-limit. Quindi $\mathbb{P}(T_n \le x) \to 1 - e^{-\lambda x}$ per ogni $x$, e $T_n$ converge in distribuzione a una variabile esponenziale di parametro $\lambda$ (@prop:exponential-geometric-limit). Ogni $T_n$ è discreta, ma il limite ha una densità.
:::

::: example ex:clt-maximum (Il massimo di molti tempi di attesa)
Siano $X_1, X_2, \ldots$ esponenziali i.i.d. con parametro 1, e sia $M_n = \max(X_1, \ldots, X_n)$. Il massimo è al più $x$ quando ogni $X_i$ lo è, quindi $\mathbb{P}(M_n \le x) = (1 - e^{-x})^n$ per $x \ge 0$. Il massimo cresce come $\ln n$. Traslalo: per ogni reale $x$ e ogni $n > e^{-x}$,
$$ \mathbb{P}(M_n - \ln n \le x) = \Big(1 - \frac{e^{-x}}{n}\Big)^n \to \exp(-e^{-x}) . $$
Il limite $G(x) = \exp(-e^{-x})$ è continuo e cresce da 0 a 1, quindi è una funzione di ripartizione. È la **legge di Gumbel**. Qui il centraggio corretto è $\ln n$, e non serve nessuna scala. La somma degli $X_i$ richiede il centraggio $n$ e la scala $\sqrt n$. Ogni problema ha la propria normalizzazione, e la legge limite dipende da questa scelta.
:::

## Convergenza uniforme

La convergenza puntuale di funzioni è spesso debole. Per le funzioni di ripartizione con limite continuo, è automaticamente uniforme. Pólya lo dimostrò nel 1920, nell'articolo che diede al teorema del limite centrale il suo nome [@polya1920].

::: proposition prop:clt-polya (Teorema di Pólya)
Siano $F_1, F_2, \ldots$ e $F$ funzioni di ripartizione. Supponi che $F$ sia continua e che $F_n(x) \to F(x)$ per ogni reale $x$. Allora
$$ \sup_{x \in \mathbb{R}} |F_n(x) - F(x)| \to 0 . $$
:::

::: proof
Sia $k \ge 1$ un intero. Poiché $F$ è continua e cresce da 0 a 1, il teorema dei valori intermedi (@thm:intermediate-value) dà punti $x_1 \le x_2 \le \cdots \le x_{k-1}$ con $F(x_j) = \frac{j}{k}$. Poni $x_0 = -\infty$ e $x_k = +\infty$, con le convenzioni $F_n(-\infty) = F(-\infty) = 0$ e $F_n(+\infty) = F(+\infty) = 1$.

Ogni reale $x$ appartiene a un intervallo $[x_j, x_{j+1}]$. Tutte e due le funzioni $F_n$ e $F$ sono crescenti, quindi
$$ F_n(x) - F(x) \le F_n(x_{j+1}) - F(x_j) = F_n(x_{j+1}) - F(x_{j+1}) + \frac1k , $$
$$ F_n(x) - F(x) \ge F_n(x_j) - F(x_{j+1}) = F_n(x_j) - F(x_j) - \frac1k . $$
Sia $m_n = \max_{0 \le j \le k} |F_n(x_j) - F(x_j)|$. Le due disuguaglianze danno $|F_n(x) - F(x)| \le m_n + \frac1k$ per ogni $x$. Il massimo $m_n$ è su un insieme finito di punti, e ogni termine tende a 0, quindi $m_n \to 0$. Quindi $\sup_x |F_n(x) - F(x)| \le \frac2k$ per ogni $n$ sufficientemente grande. Poiché $k$ è arbitrario, l'estremo superiore tende a 0.
:::

::: lean prop:clt-polya
:::

Per il teorema del limite centrale, questo significa che $|\mathbb{P}(Z_n \le x) - \Phi(x)|$ diventa piccolo per tutti gli $x$ insieme. Quindi $\mathbb{P}(a < Z_n \le b) \to \Phi(b) - \Phi(a)$ anche quando $a$ e $b$ variano con $n$. L'approssimazione normale @eq:clt-approx usa questo fatto. La @sec:clt-berry-esseen dà una stima della velocità con cui l'estremo superiore tende a 0.

La @fig:clt-cdf mostra l'estremo superiore per somme di lanci di moneta. Il grafico a gradini è più lontano da $\Phi$ nei salti. Il salto maggiore è in 0, dove $\mathbb{P}(S_n = 0) \approx \sqrt{\frac{2}{\pi n}}$ per $n$ pari. Quindi la distanza è almeno circa $\frac{0.4}{\sqrt n}$, e non può diminuire più in fretta di $\frac{1}{\sqrt n}$.

::: figure fig:clt-cdf {fig=p1-clt-cdf width=1}
La funzione di ripartizione di $Z_n = \frac{S_n}{\sqrt n}$, dove $S_n$ è una somma di $n$ segni indipendenti $\pm 1$ con probabilità $\frac12$, per $n = 4, 16, 64$, con $\Phi$ (tratteggiata). Le distanze maggiori da $\Phi$ sono $0.1875$, $0.098$ e $0.050$. Ognuna si trova nel salto in 0, ed è metà di quel salto, $\frac12 \mathbb{P}(S_n = 0)$.
:::

## Trasformazioni affini

Spesso si conosce il limite di una successione e si vuole il limite di una successione riscalata. Per esempio, il teorema per $Z_n$ dà la legge di $\overline{X}_n$ per $n$ grande, e la @sec:clt-general usa un riscalamento con un fattore che varia con $n$. La regola è quella che ci si aspetta, e la dimostrazione usa un fatto sulle funzioni di ripartizione.

Una funzione di ripartizione $F$ ha al più una quantità numerabile di salti. Infatti i salti sono parti disgiunte di $[0, 1]$, quindi per ogni $k$ al più $k$ di essi hanno grandezza maggiore di $\frac1k$. Quindi i punti di continuità di $F$ sono densi: ogni intervallo ne contiene almeno uno.

::: proposition prop:clt-affine (Le trasformazioni affini preservano la convergenza in distribuzione)
Sia $Z_n \xrightarrow{d} Z$. Siano $a_n \to a$ e $b_n \to b$ numeri reali con $a_n > 0$ e $a > 0$. Allora $a_n Z_n + b_n \xrightarrow{d} aZ + b$.
:::

::: proof
Siano $F_n$ e $F$ le funzioni di ripartizione di $Z_n$ e $Z$. Allora $\mathbb{P}(a_n Z_n + b_n \le y) = F_n(y_n)$ con $y_n = \frac{y - b_n}{a_n}$, e $\mathbb{P}(aZ + b \le y) = F(x)$ con $x = \frac{y - b}{a}$. Sia $y$ un punto di continuità della seconda funzione, quindi $F$ è continua in $x$. Sia $\varepsilon > 0$.

Poiché $F$ è continua in $x$ e i punti di continuità di $F$ sono densi, esistono punti $x' < x < x''$ di continuità di $F$ tali che $F(x'') - F(x') < \varepsilon$. Vale $y_n \to x$, quindi $x' < y_n < x''$ per ogni $n$ sufficientemente grande. Poiché $F_n$ è crescente,
$$ F_n(x') \le F_n(y_n) \le F_n(x'') . $$
Il primo membro tende a $F(x') > F(x) - \varepsilon$ e l'ultimo tende a $F(x'') < F(x) + \varepsilon$. Quindi $|F_n(y_n) - F(x)| < 2\varepsilon$ per ogni $n$ sufficientemente grande.
:::

::: lean prop:clt-affine
:::

Con $a_n = \frac{\sigma}{\sqrt n}$ il fattore tende a 0, e la proposizione non si applica. Questo è corretto: $\overline{X}_n = \mu + \frac{\sigma}{\sqrt n} Z_n$ converge alla costante $\mu$, che è la legge debole dei grandi numeri (@thm:weak-law). Il teorema del limite centrale osserva lo stesso errore con una lente che ingrandisce $\sqrt n$ volte.

::: pitfall pit:clt-no-density (La convergenza delle funzioni di ripartizione non è la convergenza delle densità)
La convergenza in distribuzione non dice niente sulle densità o sulle probabilità puntuali. La somma di lanci di moneta non ha densità, e $\mathbb{P}(Z_n = 0) \approx \sqrt{\frac{2}{\pi n}}$ mentre $\mathbb{P}(Z = 0) = 0$ per il limite normale. Un enunciato sulle probabilità di singoli valori richiede un teorema limite locale, come la forma locale del @thm:de-moivre-laplace. Anche quando ogni $Z_n$ ha una densità, le densità possono non convergere a $\varphi$.
:::

::: check chk:clt-distribution
1. Sia $X_n$ uniforme su $\{\frac1n, \frac2n, \ldots, \frac nn\}$. Dimostra che $X_n \xrightarrow{d} U$, con $U$ uniforme su $[0, 1]$.
2. La convergenza nella parte 1 è uniforme in $x$? Rispondi usando la @prop:clt-polya e una maggiorazione diretta.
3. Se $Z_n \xrightarrow{d} Z$ con $Z$ normale standard, qual è il limite in distribuzione di $3 - 2Z_n$?
:::
