---
title: Il teorema in generale
source: content/P1-probability/11-central-limit-theorem/06-clt-general.md
source_hash: "ef491c14"
translator: agent
reviewed_by: ""
---

La dimostrazione con la funzione generatrice dei momenti copre i dadi, le monete, le variabili esponenziali e di Poisson, e ogni variabile limitata. Non copre una legge con varianza finita e code pesanti, come la legge di Pareto del @pit:clt-mgf-exists. Il teorema è valido anche per queste leggi. Questa sezione lo enuncia, spiega le modifiche alla dimostrazione e descrive due estensioni: addendi con leggi diverse e addendi con varianza infinita.

## La varianza finita basta

::: theorem thm:clt (Teorema del limite centrale)
Siano $X_1, X_2, \ldots$ variabili aleatorie i.i.d. con media $\mu$ e varianza $\sigma^2$, dove $0 < \sigma^2 < \infty$. Sia $S_n = X_1 + \cdots + X_n$. Allora
$$ \frac{S_n - n\mu}{\sigma\sqrt n} \xrightarrow{d} Z , $$
dove $Z$ è normale standard. La convergenza delle funzioni di ripartizione è uniforme su $\mathbb{R}$.
:::

::: lean thm:clt
:::

La dimostrazione è quella del @thm:clt-mgf con la funzione caratteristica
$$ \psi_Y(t) = \mathbb{E}\big[e^{itY}\big] = \mathbb{E}[\cos tY] + i \, \mathbb{E}[\sin tY] $$
al posto della funzione generatrice dei momenti. I quattro passaggi cambiano come segue.

1. La funzione $\psi_Y$ esiste per ogni legge e ogni reale $t$, perché $|e^{itY}| = 1$. Nessuna condizione sulle code è necessaria.
2. Per $Y_i$ indipendenti, la funzione caratteristica della somma è il prodotto, con lo stesso ragionamento usato per le funzioni generatrici dei momenti.
3. Se $\mathbb{E}[Y] = 0$ e $\mathbb{E}[Y^2] = 1$, allora $\psi_Y(s) = 1 - \frac{s^2}{2} + o(s^2)$. La dimostrazione usa la maggiorazione $|e^{ix} - 1 - ix + \frac{x^2}{2}| \le \min(\frac{|x|^3}{6}, x^2)$ e il teorema della convergenza dominata, e richiede solo il secondo momento.
4. La legge normale standard ha $\psi_Z(t) = e^{-t^2/2}$. Il teorema di continuità di Lévy afferma che $\psi_{Z_n}(t) \to \psi_Z(t)$ per ogni reale $t$ implica $Z_n \xrightarrow{d} Z$.

Il @lem:clt-exp-limit vale per $c_n$ complessi, con la stessa dimostrazione, e il passaggio 3 dà $\psi_{Z_n}(t) = \psi_Y(\frac{t}{\sqrt n})^n \to e^{-t^2/2}$. Lo studio dei valori attesi complessi e la dimostrazione del teorema di Lévy si trovano nel Volume P3. Il libro di Billingsley contiene tutti e due i risultati [@billingsley1995].

La dimostrazione completa si trova nella libreria Mathlib di Lean. Lì il teorema è `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum_sub`, con le stesse condizioni: indipendenza, una sola legge e secondo momento finito. La sua dimostrazione segue i quattro passaggi sopra, con funzioni caratteristiche e il teorema di continuità di Lévy. L'enunciato divide solo per $\sqrt n$, quindi il suo limite è normale con varianza $\sigma^2$; la @prop:clt-affine lo trasforma nel @thm:clt. L'@exr:clt-lean lo usa, e le note riportano i nomi corrispondenti.

## Perché la legge normale

Il limite non dipende dalla legge di $X_1$. Un breve ragionamento mostra che, se esiste un limite, deve essere normale. Sia $Z_n$ la somma standardizzata di $X_1, \ldots, X_n$ e sia $Z_n'$ la somma standardizzata di $X_{n+1}, \ldots, X_{2n}$. Queste due sono indipendenti e hanno la stessa legge, e
$$ Z_{2n} = \frac{Z_n + Z_n'}{\sqrt 2} . $$
Se $Z_n$ converge in distribuzione a $W$, i due membri tendono a $W$ e a $\frac{W + W'}{\sqrt2}$, con $W'$ una copia indipendente di $W$. Quindi il limite ha la proprietà che $W$ e $\frac{W + W'}{\sqrt 2}$ hanno la stessa legge. La legge normale standard ha questa proprietà: per il @thm:mgf-sum-independent e la @prop:mgf-normal, la funzione generatrice dei momenti di $\frac{W + W'}{\sqrt2}$ è $(e^{t^2/4})^2 = e^{t^2/2}$. Tra le leggi con media 0 e varianza 1, è l'unica, e l'@exr:clt-fixed-point dimostra questo per le leggi con una funzione generatrice dei momenti. Quindi la legge normale è l'unico punto fisso dell'operazione «somma due copie e riscalala», e il teorema del limite centrale afferma che questa operazione porta verso la legge normale ogni legge con varianza finita.

## Addendi con leggi diverse

Le somme di errori di misura, di redditi e di altezze di piante raramente hanno una sola legge per ogni termine. Il teorema resta valido quando nessun singolo termine rappresenta una parte grande della somma. Siano $X_1, X_2, \ldots$ indipendenti con medie $\mu_k$ e varianze finite $\sigma_k^2$, e sia
$$ s_n^2 = \sigma_1^2 + \cdots + \sigma_n^2 = \operatorname{Var}(S_n) . $$
Nel 1922 Lindeberg dimostrò il teorema seguente [@lindeberg1922]. Supponi che per ogni $\varepsilon > 0$,
$$ \frac{1}{s_n^2} \sum_{k=1}^n \mathbb{E}\big[(X_k - \mu_k)^2 \, \mathbf{1}\{|X_k - \mu_k| > \varepsilon s_n\}\big] \to 0 . $$ {#eq:clt-lindeberg}
Allora $\frac{S_n - \mathbb{E}[S_n]}{s_n} \xrightarrow{d} Z$. La condizione afferma che i termini grandi rispetto a $s_n$ contribuiscono solo per una piccola parte della varianza. Per variabili i.i.d. è soddisfatta, perché la somma è $\frac{1}{\sigma^2}\mathbb{E}[(X_1 - \mu)^2; |X_1 - \mu| > \varepsilon\sigma\sqrt n]$, che tende a 0. Se tutti i $|X_k - \mu_k|$ sono al più una costante $C$ e $s_n \to \infty$, allora ogni indicatrice è 0 appena $\varepsilon s_n > C$, e la condizione è soddisfatta. La condizione di Lyapunov del 1901 è più facile da verificare e implica quella di Lindeberg: per un certo $\delta > 0$,
$$ \frac{1}{s_n^{2+\delta}} \sum_{k=1}^n \mathbb{E}\big[|X_k - \mu_k|^{2+\delta}\big] \to 0 . $$
L'@exr:clt-lindeberg dimostra questa implicazione.

::: example ex:clt-records (Record in un ordine casuale)
Disponi i numeri $1, \ldots, n$ in un ordine casuale uniforme. La posizione $k$ è un record quando il suo numero è maggiore di tutti i numeri che la precedono. Sia $I_k$ l'indicatrice di questo evento. Il più grande dei primi $k$ numeri ha la stessa probabilità di trovarsi in ognuna delle $k$ posizioni, quindi $\mathbb{P}(I_k = 1) = \frac1k$. Gli $I_k$ sono indipendenti. Il numero di record $R_n = I_1 + \cdots + I_n$ ha
$$ \mathbb{E}[R_n] = \sum_{k=1}^n \frac1k \approx \ln n + 0.58 , \qquad s_n^2 = \sum_{k=1}^n \frac1k\Big(1 - \frac1k\Big) \approx \ln n - 1.07 . $$
Gli $I_k$ hanno leggi diverse, ma sono limitati e $s_n \to \infty$. Per il teorema di Lindeberg, $\frac{R_n - \ln n}{\sqrt{\ln n}}$ è approssimativamente normale standard. Il passaggio da $\mathbb{E}[R_n]$ e $s_n$ a $\ln n$ e $\sqrt{\ln n}$ è giustificato dalla @prop:clt-affine, poiché le differenze sono limitate. Per $n = 10^6$, la media è $14.4$ e la deviazione standard è $3.6$: un milione di numeri casuali produce pochi record.
:::

## Varianza infinita

Le condizioni del @thm:clt sono quasi necessarie. Se la varianza è infinita, la standardizzazione non esiste e le somme si comportano in modo diverso.

::: pitfall pit:clt-infinite-variance (Con le code pesanti il teorema non vale)
Siano $X_1, X_2, \ldots$ i.i.d. con la legge di Cauchy standard (@def:cauchy-law), con densità $\frac{1}{\pi(1 + x^2)}$. Non ha media. La sua funzione caratteristica è $e^{-|t|}$, quindi la media $\overline{X}_n$ ha funzione caratteristica $(e^{-|t|/n})^n = e^{-|t|}$. Così $\overline{X}_n$ ha la legge di Cauchy standard per ogni $n$. La media di un milione di variabili di Cauchy è dispersa quanto una sola. Nessuna traslazione e nessuna divisione per $\sqrt n$ rende $S_n$ normale. Per una legge di Pareto con densità $\alpha x^{-\alpha-1}$ su $[1, \infty)$ e $1 < \alpha < 2$, la media è finita ma la varianza è infinita. Allora $S_n - n\mu$ cresce come $n^{1/\alpha}$, più velocemente di $\sqrt n$, e il limite è una legge asimmetrica con code pesanti. Nei dati con code pesanti, come le dimensioni delle città o dei sinistri assicurativi, l'approssimazione normale può essere gravemente errata.
:::

I limiti possibili di $\frac{S_n - b_n}{a_n}$ per addendi i.i.d. sono le leggi stabili. La legge normale è quella stabile di indice 2; la legge di Cauchy ha indice 1. Paul Lévy e Aleksandr Khinchin le descrissero tutte negli anni '30, e il Volume P3 ne parla ancora.

::: check chk:clt-general
1. Il @thm:clt si applica alla legge di Pareto con densità $3x^{-4}$ su $[1, \infty)$? Si applica il @thm:clt-mgf?
2. Siano $X_k$ indipendenti, con $X_k = \pm k$ con probabilità $\frac12$. Calcola $s_n^2$ e verifica la condizione di Lyapunov con $\delta = 1$.
3. Sia $X_1$ normale con varianza 1 e $X_k = 0$ per $k \ge 2$. È soddisfatta la condizione di Lindeberg? È $\frac{S_n}{s_n}$ normale?
:::
