---
title: Ferri di cavallo nei flussi
source: content/N10-dynamical-systems/09-horseshoe/07-hors-flows.md
source_hash: "41b9c738"
translator: agent
reviewed_by: ""
---

Il ferro di cavallo è un'applicazione, ma la sua origine è un'equazione differenziale. Questa sezione riporta i ferri di cavallo nei flussi, con la sospensione e con le applicazioni di Poincaré, ed enuncia due teoremi che li trovano vicino a orbite speciali di flussi in $\mathbb{R}^3$.

## Sospensione

La Sezione 1.7 ha costruito la sospensione di un omeomorfismo $f$ di $X$: il flusso che sposta i punti di $X \times [0, 1]$ verso l'alto con velocità unitaria e incolla $(x, 1)$ a $(f(x), 0)$. La sua applicazione di ritorno a $X \times \{ 0 \}$ è $f$, con tempo di ritorno $1$. Quindi un'orbita chiusa della sospensione di periodo $n$ è la stessa cosa di un'orbita di $f$ di periodo minimo $n$.

Per il ferro di cavallo su $\Lambda$, i punti di periodo minimo $n$ si contano dai $2^n$ punti con $f^n(p) = p$ eliminando quelli di periodo minore, come per l'applicazione di raddoppio nella Sezione 1.3. Dividi per $n$: questo è il numero di orbite chiuse della sospensione:

| periodo $n$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
|---|---|---|---|---|---|---|
| punti con $f^n(p) = p$ | $2$ | $4$ | $8$ | $16$ | $32$ | $64$ |
| punti di periodo minimo $n$ | $2$ | $2$ | $6$ | $12$ | $30$ | $54$ |
| orbite chiuse di periodo $n$ | $2$ | $1$ | $2$ | $3$ | $6$ | $9$ |

Il ferro di cavallo si prolunga a un diffeomorfismo del piano che conserva l'orientamento. La sua sospensione è allora un flusso su un toro solido aperto, che sta in $\mathbb{R}^3$, quindi il ferro di cavallo vive in un flusso in tre dimensioni.

## Perché tre dimensioni

Prendi un flusso autonomo nel piano con un numero finito di equilibri. Un'orbita limitata del flusso ha un insieme limite che è un equilibrio, un'orbita periodica o un'unione di equilibri e orbite che li collegano (@cor:pbt-general). Nessun flusso di questo tipo ha un insieme di Cantor invariante su cui agisce come uno shift. Con una forza periodica le cose cambiano. L'equazione $x'' = g(x, x', t)$ con $g$ di periodo $T$ in $t$ è un sistema autonomo in tre variabili $(x, x', t)$, con $t$ preso modulo $T$. La sua applicazione di Poincaré nei tempi $0, T, 2T, \ldots$ è un diffeomorfismo del piano, dove la Sezione 9.6 ha trovato ferri di cavallo. Per l'equazione di Duffing i ferri di cavallo appaiono appena la forza supera lo smorzamento come nell'@eq:stm-duffing-threshold.

Un flusso autonomo in $\mathbb{R}^3$ non ha bisogno di forze esterne. Una sezione trasversale al flusso porta un'applicazione di Poincaré di una superficie, e un punto omoclinico trasversale di questa applicazione dà un ferro di cavallo per il @thm:hors-smale-birkhoff. Due risultati trovano punti di questo tipo vicino a orbite che tornano a un equilibrio.

## Il teorema di Šilnikov

::: proposition prop:hors-shilnikov (Teorema di Šilnikov)
Sia $p$ un equilibrio di un flusso di classe $C^2$ in $\mathbb{R}^3$ la cui parte lineare ha gli autovalori $\lambda > 0$ e $-\rho \pm i \omega$ con $\omega \ne 0$ e
$$ 0 < \rho < \lambda , $$ {#eq:hors-shilnikov}
e supponi che un'orbita $\Gamma$ tenda a $p$ per $t \to \infty$ e per $t \to -\infty$. Allora ogni intorno di $\Gamma \cup \{ p \}$ contiene infiniti ferri di cavallo di applicazioni di Poincaré su sezioni trasversali a $\Gamma$, e quindi infinite orbite periodiche.
:::

Non lo dimostriamo; vedi [@guckenheimer1983]. L'idea è questa. Un'orbita che lascia $p$ lungo $\Gamma$ torna verso $p$ a spirale, nel piano degli autovalori complessi. Riparte poi lungo la direzione di $\lambda$ dopo un tempo che dipende da quanto era vicina a $W^s(p)$ quando è arrivata. Una striscia sottile di una sezione trasversale all'orbita in arrivo ritorna quindi come una spirale con molti giri. La condizione dell'@eq:hors-shilnikov dice che la dilatazione di tasso $\lambda$ vince sulla contrazione di tasso $\rho$, così ogni giro della spirale attraversa di nuovo la striscia e forma un ferro di cavallo.

## Il sistema di Lorenz

Per il sistema di Lorenz (@eq:dep-lorenz) con $\sigma = 10$ e $\beta = \frac83$, l'origine è un punto di sella con una varietà stabile bidimensionale per $\rho > 1$. I due rami della sua varietà instabile girano attorno agli altri due equilibri. Per $\rho \approx 13.926$ i due rami tornano all'origine e formano una coppia di orbite omocliniche. Per $\rho$ un po' maggiore le orbite che erano omocliniche si aprono, e il flusso ha un insieme invariante vicino a esse su cui un'applicazione di Poincaré è coniugata a uno shift [@guckenheimer1983]. Questo insieme non è attrattivo: le orbite che partono lì vicino vagano in modo irregolare per un po' e poi si stabilizzano su uno dei due altri equilibri.

Al crescere di $\rho$, questo insieme cambia, e per $\rho \approx 24.06$ diventa un attrattore, l'attrattore di Lorenz della @sec:dep-sensitive [@guckenheimer1983]. Il Capitolo 10 descrive l'attrattore di Lorenz attraverso la sua applicazione dei massimi successivi, e parla della dimostrazione, fatta con l'aiuto del calcolatore, che l'attrattore esiste per $\rho = 28$.

::: check chk:hors-flows
1. Trova il numero di punti di periodo minimo $7$ e $8$ del ferro di cavallo, e il numero di orbite chiuse della sospensione con questi periodi.
2. Quali orbite periodiche del ferro di cavallo danno le due orbite chiuse di periodo $3$ della sospensione? Scrivine i codici.
3. Un equilibrio in $\mathbb{R}^3$ ha gli autovalori $1$ e $-2 \pm i$. La @prop:hors-shilnikov vale per una sua orbita omoclinica? E per gli autovalori $2$ e $-1 \pm i$?
:::
