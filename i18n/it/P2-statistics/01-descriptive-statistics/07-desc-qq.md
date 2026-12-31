---
title: Grafici quantile-quantile
source: content/P2-statistics/01-descriptive-statistics/07-desc-qq.md
source_hash: "98f42b6c"
translator: agent
reviewed_by: ""
---

Molti metodi di questo libro suppongono che i dati provengano da una legge normale. S22 ha controllato questa ipotesi con il grafico dei percentili normali. Questa sezione spiega perché tale grafico funziona e usa la stessa idea per confrontare dati con una legge qualsiasi e due campioni tra loro.

## L'idea

Siano i dati un campione i.i.d. da una $F$ continua. Per la Sezione 3, $F(X_{(k)})$ ha legge $\operatorname{Beta}(k, n + 1 - k)$, con valore atteso $\frac{k}{n + 1}$ e deviazione standard al più $\frac{1}{2\sqrt{n + 2}}$. Quindi $F(x_{(k)})$ è vicino a $\frac{k}{n+1}$ e $x_{(k)}$ è vicino al quantile $F^{-1}(\frac{k}{n+1})$. Se disegniamo i dati ordinati rispetto a questi quantili, i punti si dispongono vicino alla retta $y = x$.

Raramente conosciamo $F$, ma spesso ne conosciamo la forma. Una famiglia di posizione e scala è l'insieme delle leggi di $\mu + \sigma Z$, dove $Z$ ha una funzione di ripartizione fissata $G$, $\mu$ è reale e $\sigma > 0$. Le leggi normali formano una famiglia, con $G = \Phi$. Se $F(x) = G(\frac{x - \mu}{\sigma})$, allora $F^{-1}(p) = \mu + \sigma G^{-1}(p)$. Quindi i punti $(G^{-1}(p_k), x_{(k)})$ si dispongono vicino alla retta $y = \mu + \sigma x$, qualunque siano $\mu$ e $\sigma$. Il grafico verifica la forma senza stimare prima i parametri.

Le posizioni $p_k$ per il grafico sono numeri vicini a $\frac{k}{n+1}$. I programmi usano $\frac{k}{n+1}$, $\frac{k - 1/2}{n}$ e altri valori, e per $n \ge 20$ la scelta cambia poco. Qui usiamo $p_k = \frac{k - 1/2}{n}$.

Un **grafico quantile-quantile** dei dati rispetto alla legge $G$ è l'insieme dei punti $(G^{-1}(p_k), x_{(k)})$ per $k = 1, \ldots, n$. Con $G = \Phi$ è il grafico dei percentili normali di S22.

La retta di confronto non deve dipendere dai valori che vogliamo giudicare. Una buona scelta passa per i quartili: unisce i punti $(G^{-1}(\frac14), Q_1)$ e $(G^{-1}(\frac34), Q_3)$. Per la legge normale, la sua pendenza è $\frac{Q_3 - Q_1}{1.349}$, una stima resistente di $\sigma$.

## Leggere le forme

La @fig:desc-qq mostra tre grafici quantile-quantile normali. La forma della nuvola di punti indica come $F$ differisce dalla famiglia normale.

::: figure fig:desc-qq (Grafici quantile-quantile normali, con la retta per i quartili) {fig=p2-desc-qq width=1}
Grafici quantile-quantile normali, con la retta per i quartili. (a) 50 valori normali simulati: i punti seguono la retta e le estremità se ne allontanano un po'. (b) 50 tempi di attesa simulati con tasso 1: i punti si curvano verso l'alto, una legge asimmetrica a destra. (c) I dati sul sonno: nove punti vicino alla retta e 4.6 ben al di sopra.
:::

- Punti lungo una retta: la legge appartiene alla famiglia. L'intercetta stima $\mu$ e la pendenza stima $\sigma$.
- Una curva convessa che si piega verso l'alto, con l'estremità superiore sopra la retta: la legge è asimmetrica a destra, come un tempo di attesa. Una curva che si piega verso il basso è asimmetrica a sinistra.
- Una forma a S, con l'estremità sinistra sotto la retta e quella destra sopra: le code sono più pesanti di quelle normali, come per le leggi $t$ del Capitolo 2. La S invertita indica code più leggere, come per una legge uniforme.
- Uno o due punti molto distanti dalla retta a un'estremità: valori anomali, che possono essere errori o un segno di coda pesante.

Le estremità del grafico si allontanano anche per dati normali, poiché le statistiche d'ordine estreme hanno la maggiore variabilità. Per i dati sul sonno con $n = 10$, il punto più basso a 0.0 e quello più alto a 4.6 sono tutti e due fuori dalla retta. Il punto basso rientra nella normale variazione. Il punto alto è di 2.2 ore sopra la retta, quasi quattro volte la stima resistente 0.593 di $\sigma$. Un grafico di dieci punti non può dimostrare che una legge è normale. Può mostrare che un valore merita un controllo più attento.

::: example ex:desc-qq-sleep (Il grafico del sonno)
Per $n = 10$ le posizioni $p_k = \frac{k - 1/2}{10}$ sono $0.05, 0.15, \ldots, 0.95$ e i quantili normali sono $\pm 0.126$, $\pm 0.385$, $\pm 0.674$, $\pm 1.036$ e $\pm 1.645$. I dati ordinati sono rappresentati rispetto a questi valori. Con i quartili scolastici 1.0 e 1.8, la retta per i quartili ha pendenza $\frac{0.8}{1.349} = 0.593$ e passa per $(0, 1.4)$. A $1.645$ la retta dà $1.4 + 0.593 \cdot 1.645 = 2.38$, mentre i dati danno 4.6.
:::

## Due campioni

La stessa idea confronta due campioni. Siano $x_1, \ldots, x_n$ e $y_1, \ldots, y_n$ di uguale dimensione. Disegna i punti $(x_{(k)}, y_{(k)})$. Se le due leggi sono uguali, i punti si dispongono vicino a $y = x$. Se la seconda legge è la prima traslata di $b$, si dispongono vicino a $y = x + b$. Se è la prima dilatata del fattore $c$ attorno a un centro $m$, si dispongono vicino a $y = m + c(x - m)$. Per campioni di dimensioni diverse, il grafico usa i quantili campionari del campione più grande nelle posizioni del campione più piccolo.

Questo grafico usa solo le statistiche d'ordine di ogni campione, non l'accoppiamento. Per i dati sul sonno le due colonne provengono dagli stessi dieci pazienti. Il grafico delle colonne ordinate ignora questo legame, mentre la Sezione 8 usa le coppie.

::: pitfall pit:desc-qq-axes (Quale asse contiene i dati)
S22 mette i dati sull'asse verticale, come qui, ma alcuni libri e programmi li mettono sull'asse orizzontale e i quantili normali sull'asse verticale. Allora un'asimmetria a destra piega la curva verso il basso invece che verso l'alto, e la pendenza della retta stima $\frac{1}{\sigma}$. Leggi le etichette degli assi prima di leggere la forma.
:::

::: check chk:desc-qq
1. Dei dati hanno un grafico quantile-quantile normale lungo la retta $y = 3 + 2x$. Stima il valore atteso e la deviazione standard della legge.
2. I dati sono i quadrati $z^2$ di 100 valori normali. Quale forma ti aspetti nel grafico normale?
3. Trova le posizioni e i quantili normali per $n = 4$, con $p_k = \frac{k - 1/2}{n}$.
:::
