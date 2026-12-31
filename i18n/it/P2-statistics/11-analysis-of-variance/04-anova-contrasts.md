---
title: Contrasti e confronti multipli
source: content/P2-statistics/11-analysis-of-variance/04-anova-contrasts.md
source_hash: "0dcb89aa"
translator: agent
reviewed_by: ""
---

Il test $F$ dice che i fertilizzanti differiscono, non quali. I quattro fertilizzanti di Lan sono formati da due ingredienti: A non ne ha nessuno, B ha l'azoto, C ha il potassio e D li ha tutti e due. Lan vuole l'effetto dell'azoto, l'effetto del potassio e le sei differenze tra coppie. Ognuno è una combinazione lineare delle medie dei gruppi.

## Contrasti

::: definition def:anova-contrast (Contrasto)
Un **contrasto** delle medie dei gruppi è $\psi = \sum_i c_i\mu_i$ con $\sum_i c_i = 0$. La sua stima è $\hat\psi = \sum_i c_i\overline{Y}_{i\cdot}$.
:::

::: lean def:anova-contrast
:::

Poiché $\sum_i c_i = 0$, un contrasto non dipende da $\mu$: $\psi = \sum_i c_i\alpha_i$. La differenza $\mu_2 - \mu_1$ è un contrasto con $c = (-1, 1, 0, 0)$, così come l'effetto dell'azoto, $\frac12(\mu_B + \mu_D) - \frac12(\mu_A + \mu_C)$. Le medie dei gruppi sono indipendenti con varianze $\frac{\sigma^2}{n_i}$, quindi $\hat\psi$ è non distorto con varianza $\sigma^2\sum_i \frac{c_i^2}{n_i}$.

::: proposition prop:anova-contrast-interval (Un intervallo per un contrasto)
Sotto il modello della @def:anova-one-way-model, con $s^2 = \operatorname{MSW}$,
$$ T = \frac{\hat\psi - \psi}{s\sqrt{\sum_i c_i^2/n_i}} \sim t(N - k) , $$
e $\hat\psi \pm t_{N-k,\alpha/2}\, s\sqrt{\sum_i c_i^2/n_i}$ è un intervallo di confidenza per $\psi$ di livello $1 - \alpha$.
:::

::: proof
$\hat\psi$ è una funzione lineare delle medie dei gruppi normali, quindi $U = \frac{\hat\psi - \psi}{\sigma\sqrt{\sum_i c_i^2/n_i}} \sim \mathcal{N}(0, 1)$. Per il @thm:anova-f-null, $V = \frac{(N - k)s^2}{\sigma^2} \sim \chi^2(N - k)$ e $V$ è indipendente dalle medie dei gruppi, quindi da $U$. Allora $T = \frac{U}{\sqrt{V/(N - k)}}$ ha la legge $t(N - k)$ della @def:sdist-t.
:::

::: lean prop:anova-contrast-interval
:::

## Contrasti ortogonali

Due contrasti $c$ e $d$ sono ortogonali quando $\sum_i \frac{c_id_i}{n_i} = 0$. Con gruppi di dimensioni uguali questa è l'ortogonalità usuale tra $c$ e $d$.

::: proposition prop:anova-orthogonal-contrasts (I contrasti ortogonali scompongono la somma dei quadrati)
Sotto il modello normale:

1. le stime di due contrasti ortogonali sono indipendenti;
2. se $c^{(1)}, \ldots, c^{(k-1)}$ sono contrasti a due a due ortogonali, allora $\operatorname{SSB} = \sum_{l=1}^{k-1} \operatorname{SS}_l$, con $\operatorname{SS}_l = \frac{\hat\psi_l^2}{\sum_i (c^{(l)}_i)^2/n_i}$.
:::

::: proof
Per un contrasto $c$, sia $\mathbf{v}_c$ il vettore di $\mathbb{R}^N$ con l'elemento $\frac{c_i}{n_i}$ in ogni posizione del gruppo $i$. Allora $\hat\psi_c = \mathbf{v}_c^{\mathsf T}\mathbf{Y}$. Il vettore $\mathbf{v}_c$ è costante sui gruppi, quindi appartiene a $V_T$, e $\mathbf{v}_c^{\mathsf T}\mathbf{1} = \sum_i c_i = 0$, quindi appartiene allo spazio $L$ della dimostrazione del @thm:anova-f-null. Inoltre $\mathbf{v}_c^{\mathsf T}\mathbf{v}_d = \sum_i \frac{c_id_i}{n_i}$.

1. $\operatorname{Cov}(\hat\psi_c, \hat\psi_d) = \sigma^2\mathbf{v}_c^{\mathsf T}\mathbf{v}_d = 0$. La coppia è normale, quindi le stime sono indipendenti (@thm:sdist-mvn-independence).
2. $\operatorname{SS}_l = \frac{(\mathbf{v}_l^{\mathsf T}\mathbf{Y})^2}{\lVert\mathbf{v}_l\rVert^2}$ è il quadrato della lunghezza della proiezione di $\mathbf{Y}$ sulla retta di $\mathbf{v}_l$. I $k - 1$ vettori ortogonali $\mathbf{v}_l$ generano $L$, di dimensione $k - 1$. Quindi la somma dei $\operatorname{SS}_l$ è il quadrato della lunghezza della proiezione su $L$, che è $\operatorname{SSB}$.
:::

::: lean prop:anova-orthogonal-contrasts
:::

::: example ex:anova-factorial-contrasts (Azoto e potassio)
Con $n_i = 5$ e $s^2 = 3$, prendi i tre contrasti ortogonali
$$ \text{azoto: } \tfrac12(-1, 1, -1, 1), \qquad \text{potassio: } \tfrac12(-1, -1, 1, 1), \qquad \text{tutti e due: } \tfrac12(1, -1, -1, 1) . $$
Le stime sono $\hat\psi = 4$, 1 e 0 kg, ognuna con errore standard $\sqrt{3 \cdot 1/5} = 0.775$. Le somme dei quadrati sono $\frac{16}{0.2} = 80$, 5 e 0, e danno $\operatorname{SSB} = 85$. L'azoto ha $t = 5.16$ con 16 gradi di libertà. Il potassio ha $t = 1.29$ e i due ingredienti non interagiscono. Ogni somma dei quadrati ha un grado di libertà e dà il proprio test $F$.
:::

## Molti contrasti contemporaneamente

Ogni intervallo della @prop:anova-contrast-interval ha livello $1 - \alpha$, ma una famiglia di intervalli no. Tre metodi danno intervalli che valgono tutti insieme.

*Bonferroni.* Per $m$ contrasti fissati in anticipo, usa $t_{N-k,\alpha/(2m)}$ al posto di $t_{N-k,\alpha/2}$. Per la @prop:cint-bonferroni la famiglia ha livello almeno $1 - \alpha$.

*Tukey.* Per tutte le $\binom{k}{2}$ differenze tra medie con gruppi di dimensioni uguali $n$, usa la legge del campo di variazione studentizzato. Siano $Z_1, \ldots, Z_k$ variabili $\mathcal{N}(0, 1)$ indipendenti e $V \sim \chi^2(\nu)$ indipendente da loro. La legge di $Q = \frac{\max_i Z_i - \min_i Z_i}{\sqrt{V/\nu}}$ è la **legge del campo di variazione studentizzato** con parametri $k$ e $\nu$, e $q_{k,\nu,\alpha}$ è il suo quantile superiore di ordine $\alpha$.

::: proposition prop:anova-tukey (Intervalli di Tukey) {lean="none: the quantile of the studentized range is defined by this law; the module has no law of the studentized range"}
Per $k$ gruppi di $n$ unità nel modello normale, con $s^2 = \operatorname{MSW}$ e $\nu = k(n - 1)$,
$$ \mathbb{P}\Big(|(\overline{Y}_{i\cdot} - \overline{Y}_{j\cdot}) - (\mu_i - \mu_j)| \le q_{k,\nu,\alpha}\frac{s}{\sqrt n} \text{ per ogni } i < j\Big) = 1 - \alpha . $$
:::

::: proof
Sia $Z_i = \frac{\sqrt n(\overline{Y}_{i\cdot} - \mu_i)}{\sigma}$, $\mathcal{N}(0, 1)$ indipendente, e $V = \frac{\nu s^2}{\sigma^2} \sim \chi^2(\nu)$, indipendente dagli $Z_i$ per il @thm:anova-f-null. Il massimo degli $|Z_i - Z_j|$ è $\max_i Z_i - \min_i Z_i$. Quindi tutte le disuguaglianze valgono esattamente quando $Q \le q_{k,\nu,\alpha}$.
:::

La legge di $Q$ non ha una forma chiusa. La sua funzione di ripartizione è un integrale doppio, che tavole e programmi calcolano numericamente. Questi intervalli sono il **metodo di Tukey**. Per $k = 4$ e $\nu = 16$, $q_{4,16,0.05} = 4.046$.

*Scheffé.* Per tutti i contrasti contemporaneamente, anche quelli scelti dopo aver guardato i dati, si usa il **metodo di Scheffé**.

::: theorem thm:anova-scheffe (Intervalli di Scheffé)
Sotto il modello normale, con $s^2 = \operatorname{MSW}$ e $S^2 = (k - 1)F_{k-1,N-k,\alpha}$,
$$ \mathbb{P}\Big(|\hat\psi_c - \psi_c| \le S\, s\sqrt{\textstyle\sum_i c_i^2/n_i} \text{ per ogni contrasto } c\Big) = 1 - \alpha . $$
:::

::: proof
Sia $D_i = \overline{Y}_{i\cdot} - \mu_i$ e $\overline{D} = \frac1N\sum_i n_iD_i$. Poiché $\sum_i c_i = 0$, $\hat\psi_c - \psi_c = \sum_i c_iD_i = \sum_i \frac{c_i}{\sqrt{n_i}} \cdot \sqrt{n_i}(D_i - \overline{D})$. Per la disuguaglianza di Cauchy-Schwarz (@thm:cauchy-schwarz),
$$ (\hat\psi_c - \psi_c)^2 \le \Big(\sum_i \frac{c_i^2}{n_i}\Big) \sum_i n_i(D_i - \overline{D})^2 , $$
con uguaglianza per $c_i = n_i(D_i - \overline{D})$, che è un contrasto. Quindi
$$ \max_c \frac{(\hat\psi_c - \psi_c)^2}{s^2\sum_i c_i^2/n_i} = \frac{\sum_i n_i(D_i - \overline{D})^2}{s^2} = (k - 1)F^* , $$
dove $F^*$ è la statistica $F$ dei dati $Y_{ij} - \mu_i$. Questi dati seguono il modello con tutti gli effetti nulli e hanno la stessa $\operatorname{SSW}$. Per il @thm:anova-f-null, $F^* \sim F(k - 1, N - k)$. Ogni intervallo vale esattamente quando $F^* \le F_{k-1,N-k,\alpha}$.
:::

::: lean thm:anova-scheffe
:::

La @fig:anova-scheffe illustra la dimostrazione per tre gruppi. La dimostrazione mostra anche che il test $F$ rifiuta $H_0$ esattamente quando qualche contrasto ha un intervallo di Scheffé che non contiene 0.

::: figure fig:anova-scheffe {fig=p2-anova-scheffe width=0.6}
La maggiorazione di Scheffé per $k = 3$ gruppi. I contrasti formano un piano, e ogni statistica $\frac{\hat\psi_c - \psi_c}{\sigma\sqrt{\sum_i c_i^2/n_i}}$ è la proiezione di un vettore $\mathbf{w}$ sulla direzione $c$. Tutte le proiezioni sono al più $\lVert\mathbf{w}\rVert$, e $\lVert\mathbf{w}\rVert^2$ è $\chi^2(2)$. La circonferenza di raggio $\sqrt{\chi^2_{2,0.05}} = 2.45$ limita tutte le direzioni contemporaneamente.
:::

::: example ex:anova-lan-pairs (Le sei differenze di Lan)
L'errore standard di una differenza è $s\sqrt{2/5} = 1.095$ kg. Le semiampiezze degli intervalli al 95% sono $t_{16,0.025} \cdot 1.095 = 2.32$ per un intervallo senza correzione, $3.30$ per Bonferroni con $m = 6$, $\frac{4.046}{\sqrt2} \cdot 1.095 = 3.13$ per Tukey e $\sqrt{3 \cdot 3.239} \cdot 1.095 = 3.41$ per Scheffé. Le differenze $B - A = 4$, $D - A = 5$ e $D - C = 4$ superano tutti questi valori. $B - C = 3$ è significativo solo senza correzione (@fig:anova-contrasts).
:::

::: figure fig:anova-contrasts {fig=p2-anova-contrasts width=1}
Le sei differenze tra le medie di Lan con intervalli al 95%: $t$ non corretto, Bonferroni, Tukey e Scheffé, nell'ordine in ogni gruppo. La linea verticale è 0. Per le coppie di medie, gli intervalli di Tukey sono i più brevi tra i tre metodi simultanei.
:::

Per le coppie di medie il metodo di Tukey è il migliore dei tre. Bonferroni vince per un numero limitato di contrasti fissati in anticipo. Scheffé paga la sua generalità, ma è l'unico dei tre che permette contrasti scelti dopo aver guardato i dati.

::: example ex:anova-lan-holm (Procedura di Holm sulle sei coppie)
Se Lan vuole test e non intervalli, la [[holm-procedure|procedura di Holm]] dell'@alg:hyt-holm rifiuta più di Bonferroni e mantiene il livello complessivo. Le sei statistiche $t$ con 16 gradi di libertà hanno valori p bilaterali 0.0003 per $D - A$, 0.0022 per $B - A$ e $D - C$, 0.015 per $B - C$, e 0.37 per $C - A$ e $D - B$. Holm le confronta in ordine con $\frac{0.05}{6}$, $\frac{0.05}{5}$, $\frac{0.05}{4}$, $\frac{0.05}{3}$ e $\frac{0.05}{2}$. I primi quattro sono sotto i rispettivi limiti, e $0.37 > 0.025$ ferma la procedura. Quindi Holm trova anche $B - C$, che gli intervalli dell'@ex:anova-lan-pairs non individuano. Il prezzo è che Holm non dà un intervallo per ogni differenza.
:::

::: pitfall pit:anova-data-snooping (Contrasti scelti dopo aver guardato i dati)
Lan vede che $B$ e $D$ sono alti e testa $\frac12(\mu_B + \mu_D) - \frac12(\mu_A + \mu_C)$ con un semplice intervallo $t$. Il contrasto è stato scelto perché è grande, quindi il suo intervallo ha una copertura minore di quella dichiarata. Per un contrasto trovato nei dati, usa l'intervallo di Scheffé.
:::

::: check chk:anova-contrasts
1. È $c = (1, 1, -2)$ un contrasto? È ortogonale a $(1, -1, 0)$ quando $n_1 = n_2 = n_3$?
2. Con $k = 3$, $n_i = 4$ e $s^2 = 2$, trova l'errore standard di $\hat\mu_1 - \hat\mu_2$.
3. Con $k = 4$ e $N - k = 16$, quale moltiplicatore è più grande: $t_{16,0.05/12} = 3.008$ oppure $\sqrt{3F_{3,16,0.05}} = 3.117$? Quale metodo lo usa?
:::
