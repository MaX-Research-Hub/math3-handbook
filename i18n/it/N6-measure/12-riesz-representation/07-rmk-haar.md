---
title: La misura di Haar
source: content/N6-measure/12-riesz-representation/07-rmk-haar.md
source_hash: "8cd92394"
translator: agent
reviewed_by: ""
---

La misura di Lebesgue è la misura invariante per traslazioni su $\mathbb{R}^n$ (@thm:omeas-translation-unique). Molti gruppi hanno una misura di questo tipo. Un [[topological-group|gruppo topologico]] è un gruppo $G$ dotato di una topologia in cui le applicazioni $(x, y) \mapsto xy$ e $x \mapsto x^{-1}$ sono continue. Per $g \in G$ e $E \subseteq G$ poniamo $gE = \{gx : x \in E\}$. L'applicazione $x \mapsto gx$ è un omeomorfismo con inversa $x \mapsto g^{-1} x$, quindi $gE$ è un insieme di Borel quando lo è $E$.

::: definition def:rmk-haar (Misura di Haar)
Sia $G$ un gruppo topologico che è uno spazio di Hausdorff localmente compatto. Una **misura di Haar** a sinistra su $G$ è una misura di Radon $\mu \ne 0$ su $G$ tale che $\mu(gE) = \mu(E)$ per ogni $g \in G$ e ogni insieme di Borel $E$. Una misura di Haar a destra soddisfa invece $\mu(Eg) = \mu(E)$.
:::

::: theorem thm:rmk-haar (Esistenza e unicità della misura di Haar)
Ogni gruppo topologico che è uno spazio di Hausdorff localmente compatto ammette una misura di Haar a sinistra. Due misure di Haar a sinistra differiscono per un fattore costante $c > 0$.
:::

Non dimostriamo questo teorema. Alfred Haar costruì la misura nel 1933 per i gruppi con base numerabile [@haar1933], e André Weil dimostrò il teorema per tutti i gruppi di questo tipo [@weil1940]. L'idea è contare. Per un compatto $K$ e un aperto $V \ne \varnothing$, sia $(K : V)$ il minor numero di insiemi $gV$ che ricoprono $K$. Fissiamo un compatto $K_0$ con interno non vuoto. Quando $V$ si restringe, con una scelta adatta degli insiemi $V$, i rapporti $(K : V)/(K_0 : V)$ tendono a un contenuto invariante a sinistra. È una funzione dei compatti $K$, additiva sugli insiemi disgiunti, con valore $1$ in $K_0$. La misura di Haar è costruita a partire da questo contenuto, e l'@exr:rmk-haar1933 la calcola su $\mathbb{R}$.

::: proposition prop:rmk-haar-examples (Misure di Haar)
1. La misura di Lebesgue $m_n$ è una misura di Haar sul gruppo $\mathbb{R}^n$ con l'addizione.
2. Sul gruppo della circonferenza $\mathbb{T} = \{z \in \mathbb{C} : |z| = 1\}$ con la moltiplicazione, la lunghezza d'arco $\mu(E) = m(\{t \in [0, 2\pi) : e^{it} \in E\})$ è una misura di Haar.
3. Sul gruppo $(0, \infty)$ con la moltiplicazione, $\mu(E) = \int_E dx/x$ è una misura di Haar.
4. Sul gruppo $\mathrm{GL}_n(\mathbb{R})$ delle matrici reali invertibili $n \times n$, $\mu(E) = \int_E |\det X|^{-n} \, dX$ è una misura di Haar sia a sinistra sia a destra. Qui $dX$ è la misura di Lebesgue sullo spazio $\mathbb{R}^{n^2}$ di tutte le matrici $n \times n$.
:::

::: proof
In ogni caso il gruppo è un sottoinsieme aperto o chiuso di qualche $\mathbb{R}^k$, e la misura è finita sugli insiemi compatti. Quindi è una misura di Radon per il @thm:rmk-regular e per l'osservazione che lo segue. Verifichiamo l'invarianza.

1. È l'invarianza per traslazioni di $m_n$, dimostrata nel Capitolo 3.
2. La moltiplicazione per $g = e^{is}$ trasla l'insieme degli angoli $t$ di $s$, modulo $2\pi$. Tagliamo $[0, 2\pi)$ nel punto $2\pi - s$ in due intervalli e trasliamo ciascun pezzo. La misura di Lebesgue non cambia. La @fig:rmk-haar-circle mostra un arco $A$ e la sua immagine $gA$.
3. Per $c > 0$, le misure $E \mapsto \mu(cE)$ e $\mu$ coincidono sugli intervalli $[a, b)$ con $0 < a < b$, poiché $\int_{ca}^{cb} dx/x = \log(b/a) = \int_a^b dx/x$. Questi intervalli, insieme all'insieme vuoto, formano un $\pi$-sistema che genera gli insiemi di Borel di $(0, \infty)$, e $(0, \infty)$ è unione degli intervalli $[1/k, k)$ di misura finita. Per la @prop:salg-sigma-finite-uniqueness le due misure coincidono. La @fig:rmk-haar-multiplicative mostra aree uguali.
4. La moltiplicazione tra matrici e l'inversa data dalla regola di Cramer sono continue, e $\mathrm{GL}_n(\mathbb{R})$ è l'insieme aperto $\{\det X \ne 0\}$. Sia $A \in \mathrm{GL}_n(\mathbb{R})$. L'applicazione lineare $T(X) = AX$ di $\mathbb{R}^{n^2}$ manda ogni colonna $x_j$ di $X$ in $A x_j$. Ordinando gli elementi di $X$ colonna per colonna, la sua matrice ha $n$ blocchi $A$ sulla diagonale, quindi $\det T = (\det A)^n$. Il Capitolo 11 dimostra $m(T(E)) = |\det T| \, m(E)$ per le applicazioni lineari $T$. Con funzioni semplici e convergenza monotona si ottiene $\int_{T(E)} h(X) \, dX = |\det T| \int_E h(AY) \, dY$ per ogni $h$ di Borel con $h \ge 0$. Con $h(X) = |\det X|^{-n}$,
$$ \mu(AE) = |\det A|^n \int_E |\det A|^{-n} |\det Y|^{-n} \, dY = \mu(E) . $$
L'applicazione $X \mapsto XA$ manda ogni riga $r$ di $X$ in $rA$, che è l'azione della matrice $A^{\mathsf T}$ su $r$ vista come colonna. Il suo determinante è $(\det A^{\mathsf T})^n = (\det A)^n$, e lo stesso calcolo dà $\mu(EA) = \mu(E)$.
:::

::: figure fig:rmk-haar-circle {fig=n6-rmk-haar-circle width=0.45}
Il gruppo della circonferenza $\mathbb{T}$ con l'arco $A$ dall'angolo $20^\circ$ a $70^\circ$ e la sua immagine $gA$ mediante $g = e^{i \cdot 110^\circ}$. Entrambi gli archi hanno lunghezza $5\pi/18 \approx 0.873$.
:::

::: figure fig:rmk-haar-multiplicative {fig=n6-rmk-haar-multiplicative width=0.95}
Il grafico di $1/x$ e le regioni sottostanti su $[a, 2a]$ per $a = \frac14, \frac12, 1, 2$. Ogni regione ha area $\int_a^{2a} dx/x = \log 2 \approx 0.693$, quindi gli intervalli $[a, 2a]$ hanno tutti la stessa misura di Haar.
:::

Le misure di Haar a sinistra e a destra possono non coincidere. Sul gruppo delle applicazioni $x \mapsto ax + b$ con $a > 0$, lo stesso calcolo con il determinante jacobiano dà la misura di Haar a sinistra $da \, db/a^2$ e quella a destra $da \, db/a$. L'analisi armonica sui gruppi parte dalla misura di Haar.

::: check chk:rmk-haar
1. Calcola la misura di Haar $\int_E dx/x$ di $E = [1, e]$ e di $3E$.
2. La misura di conteggio è una misura di Haar sul gruppo $\mathbb{Z}$ con l'addizione?
3. Scrivi la misura di Haar della parte 4 della @prop:rmk-haar-examples per $n = 1$.
:::
