---
title: Convergenza assoluta e condizionale
source: content/N1-calculus/04-series/06-series-absolute.md
source_hash: "1e311f0a"
translator: agent
reviewed_by: ""
---

I segni di una serie possono anche non alternarsi. Prendi lo schema $+ + - - + + - - \cdots$ sui termini $1/n^2$:
$$ 1 + \frac14 - \frac19 - \frac1{16} + \frac1{25} + \frac1{36} - \cdots . $$
Il criterio delle serie a segni alterni non si applica, e i criteri di confronto richiedono termini non negativi. Ma i valori assoluti dei termini formano la serie $\sum 1/n^2$, che converge. Molto avanti, ogni blocco della serie è in valore assoluto al massimo uguale allo stesso blocco di $\sum 1/n^2$, perché i segni possono solo annullarsi. Quindi il criterio di Cauchy per $\sum 1/n^2$ vale anche per lei, e la serie converge.

::: definition def:absolute-convergence (Convergenza assoluta)
La serie $\sum a_n$ è **assolutamente convergente**, o converge assolutamente, quando la serie $\sum |a_n|$ converge.
:::

::: proposition prop:absolute-implies-convergent (La convergenza assoluta implica la convergenza)
Se $\sum a_n$ converge assolutamente, allora converge, e $\bigl|\sum_{n=1}^\infty a_n\bigr| \le \sum_{n=1}^\infty |a_n|$.
:::

::: proof
Sia $\varepsilon > 0$. Per la @prop:ser-cauchy applicata alla serie $\sum |a_n|$, esiste un $N$ tale che $|a_{n+1}| + \dots + |a_m| < \varepsilon$ per ogni $m > n \ge N$. Per la disuguaglianza triangolare $|x + y| \le |x| + |y|$ del Capitolo 1,
$$ |a_{n+1} + \dots + a_m| \le |a_{n+1}| + \dots + |a_m| < \varepsilon $$
per gli stessi $m$ e $n$. Quindi $\sum a_n$ soddisfa il criterio di Cauchy e converge. La disuguaglianza triangolare dà anche $|s_n| \le \sum_{k=1}^n |a_k| \le \sum_{k=1}^\infty |a_k|$ per ogni $n$, e la @prop:limit-preserves-le porta questa disuguaglianza al limite.
:::

::: lean prop:absolute-implies-convergent
:::

Con questa proposizione ogni criterio delle due sezioni precedenti diventa un criterio per serie con termini di qualsiasi segno: basta applicarlo a $|a_n|$. Il criterio del rapporto in questa forma usa $|a_{n+1}|/|a_n|$.

::: example ex:ser-absolute (Serie assolutamente convergenti)
1. Ogni serie geometrica con $|r| < 1$ converge assolutamente, poiché $\sum |r|^n$ è geometrica di ragione $|r| < 1$.
2. $\sum \frac{(-1)^n}{n^2}$ e la serie con i segni $+ + - - \cdots$ qui sopra convergono assolutamente.
3. $\sum \frac{(-3)^n}{n!}$ converge assolutamente per il criterio del rapporto, poiché $\frac{3^{n+1}/(n+1)!}{3^n/n!} = \frac{3}{n + 1} \to 0$.
4. $\sum \frac{\sin n}{n^2}$ converge assolutamente, poiché $|\sin n| \le 1$ (il Capitolo 16 definisce $\sin$).
:::

::: definition def:conditional-convergence (Convergenza condizionale)
Una serie che converge ma non converge assolutamente è **condizionalmente convergente**.
:::

La serie armonica a segni alterni $1 - \frac12 + \frac13 - \cdots$ è l'esempio standard: converge per il @thm:alternating-series-test, e la serie dei suoi valori assoluti è la serie armonica, che diverge. Lo stesso vale per $\sum (-1)^{n+1}/\sqrt n$. L'esempio opposto è $\sum (-1)^n$: i suoi valori assoluti non tendono a 0, quindi non è né assolutamente né condizionalmente convergente; diverge.

## Cambiare l'ordine dei termini

Una somma finita non dipende dall'ordine dei suoi termini. Per le serie questo non vale. Scrivi la serie armonica a segni alterni con un termine positivo seguito da due termini negativi:
$$ 1 - \frac12 - \frac14 + \frac13 - \frac16 - \frac18 + \frac15 - \frac1{10} - \frac1{12} + \cdots . $$
Ogni termine di $1 - \frac12 + \frac13 - \cdots$ compare esattamente una volta. Raggruppa ogni termine positivo con il termine negativo che lo segue:
$$ \Bigl(1 - \frac12\Bigr) - \frac14 + \Bigl(\frac13 - \frac16\Bigr) - \frac18 + \Bigl(\frac15 - \frac1{10}\Bigr) - \frac1{12} + \cdots = \frac12 - \frac14 + \frac16 - \frac18 + \frac1{10} - \frac1{12} + \cdots . $$
Questa è la metà della serie armonica a segni alterni. Precisamente, la somma parziale dopo $3k$ termini della nuova serie è uguale a $\tfrac12 s_{2k}$, dove $s_{2k}$ è una somma parziale della serie originale, perché il $k$-esimo gruppo di tre termini è $\frac{1}{2k - 1} - \frac{1}{2(2k - 1)} - \frac{1}{4k} = \frac12\bigl(\frac{1}{2k - 1} - \frac{1}{2k}\bigr)$. Le somme parziali dopo $3k + 1$ e $3k + 2$ termini differiscono da questa per termini che tendono a 0. Quindi la nuova serie converge a $\tfrac12 \ln 2 \approx 0.347$, la metà della somma della serie originale.

::: definition def:rearrangement (Riordinamento)
Sia $\sigma : \{1, 2, 3, \dots\} \to \{1, 2, 3, \dots\}$ una bigezione. La serie $\sum_{n=1}^\infty a_{\sigma(n)}$ è un **riordinamento** della serie $\sum_{n=1}^\infty a_n$.
:::

La bigezione garantisce che ogni termine $a_k$ compaia esattamente una volta nella nuova serie, in posizione $n = \sigma^{-1}(k)$. Per la serie qui sopra, $\sigma$ elenca gli indici $1, 2, 4, 3, 6, 8, 5, 10, 12, \dots$.

Per le serie assolutamente convergenti l'ordine non conta.

::: proposition prop:ser-rearrange-absolute (Riordinamento di una serie assolutamente convergente)
Se $\sum a_n$ converge assolutamente con somma $L$, allora ogni riordinamento $\sum a_{\sigma(n)}$ converge assolutamente, con la stessa somma $L$.
:::

::: proof
Sia $\varepsilon > 0$, e siano $s_n$ e $t_m$ le somme parziali della serie e del suo riordinamento. Per la @prop:ser-tail applicata a $\sum |a_n|$, esiste un $N$ tale che $\sum_{k > N} |a_k| < \varepsilon$. Allora anche $|L - s_N| = \bigl|\sum_{k > N} a_k\bigr| < \varepsilon$ per la @prop:absolute-implies-convergent. Gli indici $1, \dots, N$ compaiono tra $\sigma(1), \sigma(2), \dots$; sia $M$ una posizione dopo la quale tutti sono comparsi. Per $m \ge M$, la somma $t_m$ contiene $a_1, \dots, a_N$ e alcuni altri termini $a_k$ con indici distinti $k > N$. Quindi
$$ |t_m - s_N| \le \sum_{k > N} |a_k| < \varepsilon , \qquad |t_m - L| \le |t_m - s_N| + |s_N - L| < 2\varepsilon . $$
Quindi $t_m \to L$. Lo stesso ragionamento applicato ai termini $|a_{\sigma(n)}|$ mostra che $\sum |a_{\sigma(n)}|$ converge.
:::

## Il teorema di Riemann

Per le serie condizionalmente convergenti vale il contrario, nella forma più forte. La @fig:ser-rearrangement mostra un riordinamento di $1 - \frac12 + \frac13 - \cdots$ la cui somma è 2. La regola è golosa: prendi i termini positivi nel loro ordine finché la somma non supera 2, poi i termini negativi finché non scende a 2 o sotto, e ripeti.

::: figure fig:ser-rearrangement {fig=n1-rearrangement width=1}
Un riordinamento di $1 - \tfrac12 + \tfrac13 - \cdots$ con somma 2, per 240 termini. Si prendono i termini positivi $1, \tfrac13, \tfrac15, \dots$ finché la somma non supera 2 (dopo otto termini, con $\tfrac1{15}$), poi i termini negativi $-\tfrac12, -\tfrac14, \dots$ finché non torna a 2 o sotto, e così via. La curva grigia è la serie nel suo ordine naturale, che tende a $\ln 2$ (Capitolo 16).
:::

::: theorem thm:riemann-rearrangement (Teorema di Riemann sul riordinamento)
Sia $\sum a_n$ una serie condizionalmente convergente, e sia $c$ un numero reale. Esiste un riordinamento di $\sum a_n$ che converge a $c$.
:::

La dimostrazione è più lunga delle altre di questo capitolo. In una prima lettura ti basta guardare la figura e la regola golosa.

::: proof
Siano $P_1, P_2, \dots$ i termini $a_n > 0$ nel loro ordine, e $-Q_1, -Q_2, \dots$ i termini $a_n \le 0$ nel loro ordine, con $Q_j \ge 0$. Ogni termine della serie compare in esattamente una delle due liste.

Entrambe le liste sono infinite, e $\sum P_i = \sum Q_j = \infty$. Per vederlo, consideriamo le somme parziali $s_n$ di $\sum a_n$ e $S_n$ di $\sum |a_n|$. Sia $p_n$ la somma dei termini positivi e $q_n$ la somma dei valori assoluti degli altri termini tra $a_1, \dots, a_n$. Allora $s_n = p_n - q_n$ e $S_n = p_n + q_n$, da cui $p_n = (S_n + s_n)/2$ e $q_n = (S_n - s_n)/2$. Qui $S_n \to \infty$ poiché la serie non converge assolutamente, e $s_n$ converge. Quindi $p_n \to \infty$ e $q_n \to \infty$.

Costruiamo il riordinamento un termine alla volta. Sia $t_0 = 0$. Se la somma parziale $t_{m-1}$ ottenuta finora è al massimo $c$, il termine successivo è il primo $P_i$ non ancora usato; se $t_{m-1} > c$, è il primo $-Q_j$ non ancora usato. Ogni termine è usato al massimo una volta.

Ogni lista è usata infinite volte. Se da un certo punto in poi si prendessero solo termini $P$, le somme resterebbero al massimo $c$ pur crescendo di $P_i, P_{i+1}, \dots$, la cui somma è $\infty$: è impossibile. Allo stesso modo i termini $Q$ non possono esaurirsi. Poiché ogni lista viene presa nel suo ordine e usata infinite volte, ogni termine della serie compare, quindi si tratta davvero di un riordinamento. Inoltre le somme passano infinite volte da un lato all'altro di $c$.

Chiamiamo $m$ un attraversamento se $t_{m-1} \le c < t_m$ oppure $t_{m-1} > c \ge t_m$. In un attraversamento, $|t_m - c|$ è al massimo uguale al valore assoluto $u_m$ del termine aggiunto per ultimo. Tra due attraversamenti le somme si avvicinano a $c$ senza superarlo, quindi $|t_m - c|$ non cresce. Quindi $|t_m - c| \le u_k$, dove $k \le m$ è l'ultimo attraversamento prima di $m$.

Infine $u_k \to 0$. I termini $a_n$ tendono a 0 per la @prop:ser-terms-to-zero, quindi per ogni $\varepsilon > 0$ solo un numero finito di essi soddisfa $|a_n| \ge \varepsilon$, e tutti compaiono nel riordinamento prima di una certa posizione $K$. Per $m$ abbastanza grande che l'ultimo attraversamento $k$ prima di $m$ sia oltre $K$, si ha $|t_m - c| \le u_k < \varepsilon$. Quindi $t_m \to c$.
:::

La stessa regola con gli obiettivi $1, 2, 3, \dots$ al posto dell'obiettivo unico $c$ dà un riordinamento che tende a $\infty$ (@exr:ser-rearrange-infinity). Quindi una serie condizionalmente convergente non ha una somma indipendente dall'ordine. La sua somma appartiene alla serie presa in quell'ordine. Una serie assolutamente convergente si comporta come una somma finita.

::: remark rem:ser-why-order
I due tipi di convergenza hanno origini diverse. In una serie assolutamente convergente i termini sono abbastanza piccoli che i loro valori assoluti danno una somma finita. In una serie condizionalmente convergente i termini positivi da soli danno $\infty$, e lo stesso vale per quelli negativi; la somma è finita solo perché l'ordine li fa compensare a vicenda. Un nuovo ordine li compensa in un altro modo.
:::

::: pitfall pit:ser-regroup
Raggruppare termini e spostare termini sono operazioni diverse. Inserire parentesi in una serie convergente non ne cambia la somma, perché le nuove somme parziali sono alcune delle vecchie (@exr:ser-brackets). Spostare termini in altre posizioni può cambiare la somma, a meno che la serie non converga assolutamente. Rimuovere le parentesi può trasformare una serie convergente in una divergente: $(1 - 1) + (1 - 1) + \cdots = 0$, ma $1 - 1 + 1 - \cdots$ diverge.
:::

::: check chk:ser-absolute
1. Quali di queste serie convergono assolutamente, quali condizionalmente e quali divergono: $\sum \frac{(-1)^n}{n^{3/2}}$, $\sum \frac{(-1)^n}{2n + 1}$, $\sum \frac{(-1)^n n}{n + 1}$?
2. Nel riordinamento $1 - \frac12 - \frac14 + \frac13 - \cdots$, quale termine occupa la posizione 10?
3. Un riordinamento di $\sum \frac{(-1)^n}{n^2}$ può avere somma 5?
:::
