---
title: Soluzioni
source: content/P2-statistics/11-analysis-of-variance/solutions.md
source_hash: "a8b8c340"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:anova-one-way
1. $N = 20$ e il modello ha i quattro parametri $\mu_1$, $\mu_2$, $\mu_3$ e $\sigma^2$.
2. $\hat\mu = \frac{40 + 72 + 150}{20} = 13.1$ e $\hat\alpha = (-3.1, -1.1, 1.9)$. Verifica: $4(-3.1) + 6(-1.1) + 10(1.9) = 0$.
3. Senza questa condizione, $\mu + c$ e $\alpha_i - c$ danno le stesse medie di gruppo per ogni $c$, quindi i parametri non sono determinati dalla legge dei dati.
:::

::: answer chk:anova-sums-of-squares
1. La media generale è 7, $\operatorname{SSB} = 4(4 + 0 + 4) = 32$ e $\operatorname{SSW} = 3(2 + 3 + 1) = 18$. Allora $F = \frac{32/2}{18/9} = 8$.
2. Tra i gruppi 3, entro i gruppi 26, totale 29.
3. Sotto l'alternativa, $\operatorname{MSB}$ tende a essere maggiore di $\sigma^2$, quindi un $F$ grande è un'evidenza contro $H_0$. Un $F$ piccolo è compatibile con $H_0$.
:::

::: answer chk:anova-expected
1. $\mathbb{E}[\operatorname{MSW}] = 9$ e $\mathbb{E}[\operatorname{MSB}] = 9 + \frac{6 \cdot 8}{2} = 33$.
2. $f = \frac{\sqrt{8/3}}{3} = 0.54$.
3. Il teorema sui quadrati medi attesi richiede solo errori non correlati con media 0 e varianza $\sigma^2$. La legge di $F$ sotto $H_0$ richiede errori normali.
:::

::: answer chk:anova-contrasts
1. Sì, poiché $1 + 1 - 2 = 0$. Sì, poiché $1 \cdot 1 + 1 \cdot (-1) + (-2) \cdot 0 = 0$.
2. $s\sqrt{\frac14 + \frac14} = \sqrt{2 \cdot \frac12} = 1$.
3. Il valore $3.117$ di Scheffé è maggiore di $3.008$ di Bonferroni per sei coppie.
:::

::: answer chk:anova-two-way
1. $A$: 2, $B$: 3, $AB$: 6, errore: $12(2 - 1) = 12$, totale: 23.
2. La media generale è 6.5, le medie di riga sono 6 e 7, e le medie di colonna sono 5.5 e 7.5. Quindi $\gamma_{11} = 5 - 6 - 5.5 + 6.5 = 0$: nessuna interazione.
3. Con $n = 1$ l'errore ha $ab(n - 1) = 0$ gradi di libertà, quindi niente stima $\sigma^2$ a parte l'interazione stessa.
:::

::: answer chk:anova-blocks
1. Trattamenti 2, blocchi 5, errore 10.
2. $\frac{10 \cdot 1.58^2}{1.513} = 16.50$.
3. Quando i blocchi non differiscono. Allora il disegno perde $b - 1$ gradi di libertà dell'errore senza guadagnare niente.
:::

::: answer chk:anova-assumptions
1. Troppo liberale: il gruppo piccolo ha la varianza grande, quindi $\operatorname{MSW}$ è troppo piccolo.
2. Sotto $H_0$ le unità sono scambiabili, quindi, fissati i dati, tutte le riassegnazioni hanno la stessa probabilità. Il test usa questa legge, non un modello degli errori.
3. Dipendenza tra unità, come appezzamenti di uno stesso gruppo che condividono una causa.
:::

::: answer chk:anova-regression
1. $p_0 = 1$, $p_1 = 5$, e $F$ ha $4$ e $25$ gradi di libertà.
2. $\mu_2 - \mu_1$, la differenza rispetto al gruppo di riferimento 1.
3. $F = \frac{10/2}{40/20} = 2.5$.
:::

## Esercizi

::: solution exr:anova-table-from-summaries
La media generale è $\frac{496 + 700 + 792}{30} = 66.27$. Allora $\operatorname{SSB} = 8(4.27)^2 + 10(3.73)^2 + 12(0.27)^2 = 285.9$ con 2 gradi di libertà e $\operatorname{SSW} = 7 \cdot 50 + 9 \cdot 40 + 11 \cdot 45 = 1205$ con 27. I quadrati medi sono $142.9$ e $44.63$, quindi $F = 3.20$. Il totale è $1490.9$ con 29.
:::

::: solution exr:anova-f-point
$F_{3,16,0.05} = 3.239$ e $F_{2,27,0.01} = 5.488$. Poiché $F_{2,27,0.05} = 3.354 > 3.20$, il test non rifiuta al livello 0.05 ($p = 0.056$).
:::

::: solution exr:anova-two-way-df
$A$: 3, $B$: 2, $AB$: 6, errore: $12 \cdot 2 = 24$, totale: 35. Infatti $3 + 2 + 6 + 24 = 35 = 36 - 1$.
:::

::: solution exr:anova-decomposition-hand
La media generale è 4.4 e le medie di gruppo sono 2 e 6. $\operatorname{SST} = 3.4^2 + 1.4^2 + 0.4^2 + 1.6^2 + 3.6^2 = 29.2$, $\operatorname{SSB} = 2 \cdot 2.4^2 + 3 \cdot 1.6^2 = 19.2$ e $\operatorname{SSW} = 2 + 8 = 10$. Infatti $19.2 + 10 = 29.2$.
:::

::: solution exr:anova-f-equals-t2
$s_p^2 = \frac{10}{3}$ e l'errore standard della differenza è $\sqrt{\frac{10}{3}(\frac12 + \frac13)} = \frac53$. Quindi $t = \frac{4}{5/3} = 2.4$. Inoltre $F = \frac{19.2/1}{10/3} = 5.76 = 2.4^2$.
:::

::: solution exr:anova-ems
$\mathbb{E}[\operatorname{MSW}] = 9$ e $\mathbb{E}[\operatorname{MSB}] = 9 + \frac{6 \cdot 8}{3} = 25$. Il rapporto è 2.78.
:::

::: solution exr:anova-contrast-interval
$\hat\psi = 26 - \frac{68}{3} = 3.33$ e $\sum_i \frac{c_i^2}{n_i} = \frac{3 \cdot \frac19 + 1}{5} = \frac{4}{15}$, quindi l'errore standard è $\sqrt{3 \cdot \frac{4}{15}} = 0.894$. L'intervallo $t$ è $3.33 \pm 2.120 \cdot 0.894 = (1.44, 5.23)$. L'intervallo di Scheffé è $3.33 \pm 3.117 \cdot 0.894 = (0.54, 6.12)$.
:::

::: solution exr:anova-paired-block
Le differenze sono $3, 4, 1, 4, 1$, con $\overline{d} = 2.6$ e $s_d^2 = 2.3$. Quindi $t = \frac{2.6}{\sqrt{2.3/5}} = 3.83$ e $t^2 = 14.70$. La tabella a blocchi ha $\operatorname{SS}_{\text{tr}} = 16.9$, $\operatorname{SS}_{\text{bl}} = 17.0$, $\operatorname{SSE} = 4.6$ con 4 gradi di libertà e $\operatorname{SST} = 38.5$. Allora $F = \frac{16.9}{4.6/4} = 14.70$.
:::

::: solution exr:anova-unbalanced
La media generale è 4, le medie di riga e le medie di colonna sono 2.5 e 5.5, e le medie delle celle sono 2, 4, 4, 6. $\operatorname{SST} = 6 \cdot 4 = 24$. $\operatorname{SSA} = \operatorname{SSB} = 8 \cdot 1.5^2 = 18$. Le interazioni sono 1, 0, 0, $-1$, quindi $\operatorname{SSAB} = 3 + 3 = 6$, e $\operatorname{SSE} = 0$. La somma delle parti è $42 \ne 24$. La riga 1 contiene soprattutto unità della colonna 1, quindi la parte di riga e la parte di colonna non sono ortogonali.
:::

::: solution exr:anova-f-null-direct
Sotto $H_0$ tutti i $\mu_i = \mu$. Le medie di gruppo sono indipendenti, quindi le $W_i = \frac{\sqrt{n_i}(\overline{Y}_{i\cdot} - \mu)}{\sigma}$ sono indipendenti e $\mathcal{N}(0, 1)$. Sia $\mathbf{u} = (\sqrt{n_i/N})_i$, un versore. Poiché $\overline{Y} - \mu = \frac1N\sum_j n_j(\overline{Y}_{j\cdot} - \mu)$, si ha $\frac{\sqrt{n_i}(\overline{Y} - \mu)}{\sigma} = u_i(\mathbf{u}^{\mathsf T}\mathbf{W})$. Quindi $\frac{\operatorname{SSB}}{\sigma^2} = \lVert\mathbf{W} - (\mathbf{u}^{\mathsf T}\mathbf{W})\mathbf{u}\rVert^2$, il quadrato della distanza di $\mathbf{W}$ dalla retta di $\mathbf{u}$, che è $\chi^2(k - 1)$ per il @thm:sdist-projection-chi-squared. Nel gruppo $i$, il @thm:sdist-normal-sample rende $\frac{(n_i - 1)S_i^2}{\sigma^2}$ una $\chi^2(n_i - 1)$ indipendente da $\overline{Y}_{i\cdot}$. I gruppi sono indipendenti, quindi $\frac{\operatorname{SSW}}{\sigma^2}$ è una $\chi^2(N - k)$ indipendente da tutte le medie di gruppo, quindi da $\operatorname{SSB}$. Il rapporto è $F(k - 1, N - k)$.
:::

::: solution exr:anova-scheffe-f
Applica il passaggio di Cauchy-Schwarz della dimostrazione con $D_i = \overline{Y}_{i\cdot}$ al posto di $\overline{Y}_{i\cdot} - \mu_i$. Si ottiene
$$ \max_c \frac{\hat\psi_c^2}{s^2\sum_i c_i^2/n_i} = \frac{\operatorname{SSB}}{\operatorname{MSW}} = (k - 1)F . $$
L'intervallo di Scheffé per $c$ non contiene 0 esattamente quando $\hat\psi_c^2 > S^2 s^2\sum_i c_i^2/n_i$. Quindi qualche intervallo non contiene 0 esattamente quando $(k - 1)F > (k - 1)F_{k-1,N-k,\alpha}$, che è il rifiuto del test $F$. Il contrasto è quello che dà il massimo, $c_i = n_i(\overline{Y}_{i\cdot} - \overline{Y})$.
:::

::: solution exr:anova-two-way-proof
I vettori $r$, $c$ e $g$ sono costanti sulle celle, e $e$ ha somma 0 in ogni cella, quindi $e$ è ortogonale agli altri tre. Inoltre $r \cdot c = n(\sum_i r_i)(\sum_j c_j) = 0$, $r \cdot g = n\sum_i r_i\sum_j g_{ij} = 0$ e $c \cdot g = n\sum_j c_j\sum_i g_{ij} = 0$, poiché le righe e le colonne di $g$ hanno somma 0. Lo spazio delle righe contiene i vettori costanti sulle righe con somma 0: dimensione $a - 1$. Lo spazio delle colonne ha dimensione $b - 1$. Lo spazio delle interazioni contiene le matrici $a \times b$ con somma di riga e di colonna nulla: dimensione $(a - 1)(b - 1)$. Lo spazio dell'errore contiene i vettori con somma 0 in ogni cella: dimensione $ab(n - 1)$. I quattro spazi sono ortogonali tra loro e a $\mathbf{1}$, e la somma delle loro dimensioni è $abn - 1$. Quindi generano $\mathbf{1}^{\perp}$, e ogni parte di $\mathbf{Y} - \overline{Y}\mathbf{1}$ è la sua proiezione sullo spazio corrispondente.
:::

::: solution exr:anova-contrast-f
Nella dimostrazione della @prop:anova-orthogonal-contrasts, $\operatorname{SS}_l$ è il quadrato della lunghezza della proiezione di $\mathbf{Y}$ sulla retta di $\mathbf{v}_l$, e queste rette sono ortogonali e contenute in $L \subset V_T$. Sotto $H_0$ il vettore delle medie è un multiplo di $\mathbf{1}$, ortogonale a queste rette e a $V_T^{\perp}$. Con $\mathbf{Z} = \frac{\mathbf{Y} - \boldsymbol\mu}{\sigma}$, il @thm:sdist-projection-chi-squared rende le $\frac{\operatorname{SS}_l}{\sigma^2}$ indipendenti e $\chi^2(1)$, indipendenti da $\frac{\operatorname{SSW}}{\sigma^2} \sim \chi^2(N - k)$. Quindi $\frac{\operatorname{SS}_l}{\operatorname{MSW}} \sim F(1, N - k)$. Per $k = 3$: $(1, -1, 0)$ e $(1, 1, -2)$.
:::

::: solution exr:anova-fisher-z
L'applicazione $F \mapsto \frac12\ln F$ è crescente, quindi $\mathbb{P}(z > \frac12\ln F_{m,n,\alpha}) = \mathbb{P}(F > F_{m,n,\alpha}) = \alpha$. Per Lan, $z = \frac12\ln 9.44 = 1.12$, e il punto è $\frac12\ln 3.239 = 0.59$. La legge di $z$ è più vicina a quella normale di quella di $F$, e i suoi punti variano lentamente con i gradi di libertà, quindi una breve tabella con interpolazione è sufficiente per molti casi [@fisher1925].
:::

::: solution exr:anova-scheffe-tukey
Per $k = 2$, $\max - \min = |Z_1 - Z_2| = \sqrt2|Z|$ con $Z \sim \mathcal{N}(0, 1)$, quindi $\frac{q_{2,\nu,\alpha}}{\sqrt2} = t_{\nu,\alpha/2}$. Inoltre $\sqrt{F_{1,\nu,\alpha}} = t_{\nu,\alpha/2}$, poiché $F(1, \nu)$ è la legge di $T^2$. Per $k = 4$: $\frac{4.046}{\sqrt2} = 2.861$ contro $\sqrt{3 \cdot 3.239} = 3.117$, quindi gli intervalli di Tukey sono più corti dell'8% [@scheffe1953].
:::

::: solution exr:anova-tukey-gaps
Le medie ordinate sono A 21, C 22, B 25, D 26, con distanze 1, 3 e 1. Nessuna distanza supera 3.13. Le coppie A e B, A e D, e C e D differiscono per più di 3.13. Quindi A e C non mostrano differenza, C e B nessuna, e B e D nessuna: gli insiemi si sovrappongono e le distanze non separano le medie in gruppi distinti [@tukey1949].
:::

::: hint exr:anova-compute
Scegli effetti con $\sqrt{\frac1k\sum_i \alpha_i^2} = 0.25\sigma$, per esempio $\sigma = 1$ e $0.25\frac{(-1.5, -0.5, 0.5, 1.5)}{\sqrt{1.25}}$. Aspettati potenze vicine a 0.21, 0.42, 0.61 e 0.84, quindi $n = 50$ è il primo. I primi due si trovano tra i punti della @fig:anova-power a $f = 0.2$ e $f = 0.3$.
:::
