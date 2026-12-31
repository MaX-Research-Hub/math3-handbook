---
title: Soluzioni
source: content/G9-differential-topology/11-immersions-h-principle/solutions.md
source_hash: "6415f182"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hpri-opening
1. In $x = (0, 0, 1)$ la base $u = (1, 0, 0)$, $v = (0, 1, 0)$ è positiva. L'applicazione $f$ è lineare e fissa $u$ e $v$. Quindi $\nu_f(x) = u \times v = (0, 0, 1)$. Questo vettore sta in $f(x) = (0, 0, -1)$ e lì punta verso il centro.
2. Vale $c_t'(s) = 2\pi i e^{2\pi i s} (1 + 2t e^{2\pi i s})$. Questo è $0$ esattamente se $2t = 1$ e $e^{2\pi i s} = -1$. Quindi solo $t = 1/2$ è problematico, con $s = 1/2$.
3. Una sfera incorporata ha un lato interno e un lato esterno nello spazio. Durante un movimento attraverso embedding il lato rosso resta il lato esterno, poiché $\nu_{f_t}$ non può passare dall'uno all'altro. L'applicazione $x \mapsto -x$ ha il lato rosso all'interno. Quindi un'eversione deve avere applicazioni non iniettive.
:::

::: answer chk:hpri-regular
1. Vale $c'(s) = 2\pi i \, e^{2\pi i s} \bigl( 1 + \frac{3}{4} e^{4\pi i s} \bigr)$. La parentesi resta nel disco di centro $1$ e raggio $\frac{3}{4}$, che non contiene $0$. Quindi $c$ è regolare e la parentesi ha grado $0$. Il numero di rotazione è $1$.
2. In forma normale una curva parte da $0$ con angolo $0$ e ha velocità $1$. Una circonferenza con un altro punto base ha la stessa forma normale di $c_0$. Quindi $u_0 = u_1$ e $c_r = c_0$ per ogni $r$.
3. I lacci tangenti stanno in $S^1$. Un laccio con grado diverso da $0$ attraversa ogni punto di $S^1$, quindi non esiste nessun punto $q$ fuori dalla sua immagine. Il teorema di Sard non dà un punto così nemmeno in questo caso, poiché un'applicazione $S^1 \to S^1$ può avere punti che non sono critici.
:::

::: answer chk:hpri-relations
1. La relazione è l'insieme di tutti gli $(x, y, L)$ con $L(e_1) > 0$. È aperta. L'h-principio vale. Sia $(f, A)$ una soluzione formale, con $a = A(e_1) > 0$ e $b = A(e_2)$, e poni $g(x_1, x_2) = \int_0^{x_1} a(s, x_2) \, ds$. Le coppie con applicazione base $(1 - t)f + tg$ e derivate $a$ e $(1 - t)b + t \partial_2 g$ collegano $(f, A)$ a $(g, dg)$.
2. Non ce n'è nessuna. Una soluzione formale ha un'applicazione lineare $L_x \neq 0$ su ogni $T_xS^2$. Con la metrica della sfera è $L_x(v) = \langle X(x), v \rangle$ per un campo vettoriale $X$ privo di zeri. Allora $X(x)$ e $x \times X(x)$ formano una base di $T_xS^2$ per ogni $x$, e $TS^2$ è banale. Questo contraddice il @thm:vbd-ts2-nontrivial.
3. La relazione non è aperta. Quindi non esiste $\eta > 0$ tale che tutte le coppie a distanza $\eta$ da $\Psi$ la soddisfino. L'approssimazione esce dalla relazione.
:::

::: answer chk:hpri-loops
1. Il laccio $\gamma(s) = 10 - 9 \cos 2\pi s$ parte da $1$, assume valori tra $1$ e $19$ e ha media $10$.
2. Tutti i punti del piano. L'insieme $\Omega$ è aperto e connesso, e il suo inviluppo convesso è $\mathbb{R}^2$.
3. I lacci $\Gamma_{i,x}^1$ esistono solo per $x \in U_i$. Con essi $\gamma_x$ avrebbe un salto quando $x$ esce da $U_i$. Il numero $\chi_i(x)$ tende a $0$ prima che $x$ esca da $U_i$, quindi il laccio $\Gamma_{i,x}^{\chi_i(x)}$ si riduce a uno costante.
:::

::: answer chk:hpri-corrugation
1. La media di $\gamma$ è $0 = f'$. Quindi $\Gamma(u) = \int_0^u \cos 2\pi s \, ds = \frac{1}{2\pi} \sin 2\pi u$, $f_N(x) = \frac{1}{2\pi N} \sin 2\pi N x$ e $c_0 = \frac{1}{2\pi}$.
2. Si ha $\partial_jf(q) > 0$ per ogni $q$. Quindi la formula può essere usata solo se $f$ è già crescente nella direzione $x_j$.
3. Il laccio è $\gamma_q(s) = 1$ per $0 \leq s < \frac{1}{2}(1 + f'(q))$ e $-1$ per il resto del periodo. La sua media è $f'(q)$. Quindi $\Gamma(q, u) = (1 - f'(q)) u$ fino a $u = \frac{1}{2}(1 + f'(q))$, e poi $\Gamma(q, u) = (1 + f'(q))(1 - u)$. Il grafico è una tenda. L'esempio prende la pendenza media $\sigma$ dell'intervallo al posto di $f'(q)$, così che i pezzi siano segmenti rettilinei.
:::

::: answer chk:hpri-ample
1. Sì. Se $e_1 \in H$, allora $L'(e_1) = L(e_1)$ non dipende da $w$ e la fetta è $\mathbb{R}^2$ o vuota. Se $e_1 \notin H$, prendiamo $v = e_1$. La fetta è $\mathbb{R}^2 \setminus \{\mathbf{0}\}$, che è connessa con inviluppo convesso $\mathbb{R}^2$.
2. No. La fetta è il disco $|w| < 1$ e coincide con il proprio inviluppo convesso.
3. L'omotopia non deve cambiare niente fuori da $K_{j-1}$. Lì $\chi_1 = 0$, quindi $\gamma_q(t\chi_1 N x_j) = \gamma_q(0) = A_j$. Con $\gamma_q(tNx_j)$ la colonna si svilupperebbe lungo il laccio ovunque, e a $t = 1$ si fermerebbe in $\gamma_q(Nx_j)$ e non in $A_j$.
:::

::: answer chk:hpri-immersions
1. Una classe. Un'immersione formale è una coppia costituita da un'applicazione $S^1 \to \mathbb{R}^3$ e un'applicazione $S^1 \to \mathbb{R}^3 \setminus \{\mathbf{0}\}$. Tutti e due gli spazi sono semplicemente connessi e connessi, quindi tutte le coppie sono omotope.
2. Il teorema richiede una famiglia che sia olonoma in un *intorno* di $C$. La famiglia è olonoma per $t < 1/3$ e per $t > 2/3$. Un intorno dei punti con $t = 1/3$ contiene tempi successivi, in cui non lo è.
3. Con $x = (0, 0, 1)$ e $t = \frac{1}{2}$ ottieni $A(v) = x \times v$. Questa manda $(1, 0, 0)$ in $(0, 1, 0)$ e $(0, 1, 0)$ in $(-1, 0, 0)$. La matrice è $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$.
:::

::: answer chk:hpri-flexible
1. Una submersione è un'applicazione aperta, quindi $f(M)$ è aperto. È compatto, quindi è chiuso. Poiché $N$ è connesso e $M$ non è vuoto, $f(M) = N$, e $N$ è compatta. Quindi una varietà chiusa non ha submersioni in $\mathbb{R}^k$ con $k \geq 1$. Ma se $M$ è parallelizzabile di dimensione almeno $k$, le prime $k$ coordinate di una banalizzazione danno una submersione formale $M \to \mathbb{R}^k$.
2. Per $f(x) = \varepsilon x$ si ha $|df_x(v)| = \varepsilon|v| < |v|$. Per $f(x) = -x$ le due lunghezze sono uguali, quindi $f$ è isometrica.
3. Nella formula $(1 - y\kappa_1(x)) c_1'(x)$. Per $|y| < \frac{1}{4}$ e $|\kappa_1| < 4$ il fattore è positivo. Se $\kappa_1(x) = 4$ fosse ammesso su una striscia più ampia, la derivata della curva parallela in $y = \frac{1}{4}$ sarebbe $\mathbf{0}$ in un tale punto.
:::

::: answer chk:hpri-computing
1. Per $u$ vicino a $1$ l'onda $I_1 - u \, \partial_jf(q)$ è vicina a $I_2 - \partial_jf(q)$, con valore assoluto $10^{-3}$. Per $u = 0$ vale $0$. Quindi la curva salta di $10^{-3}/N$ a ogni multiplo di $1/N$.
2. Per $\zeta = 1$ si ha $A = i$, $Z = 0$, $S = 2$ e $D = 1 + \sqrt{2}/16 \approx 1.0884$. Quindi $F_{0,1} = (2^{1/4} i / D, \ \sqrt{2}/4D) \approx (1.0926 \, i, \ 0.3248)$. Per $\zeta = i$ si ha $A = -i$ e $A\zeta = 1$, con gli stessi $Z$, $S$, $D$. Quindi $F_{0,1} \approx (1.0926, \ 0.3248)$. Il quarto di giro $R$ manda il secondo punto nel primo, come afferma la simmetria.
3. Il lemma è vero per ogni $d$. Ma per un vettore $d$ ortogonale a $n(c)$ il primo membro dell'@eq:hpri-clear vale $0$ e il test non riesce mai. Fra tutti i $d$ di lunghezza fissata, $d \cdot n(c)$ è massimo quando $d$ ha la direzione di $n(c)$.
:::

## Esercizi

::: solution exr:hpri-limacon
Come numero complesso $c(t) = e^{it} + 2e^{2it}$ e $c'(t) = ie^{it}(1 + 4e^{it})$. Poiché $|1 + 4e^{it}| \geq 3$, la curva è regolare. Il laccio $1 + 4e^{it}$ si può deformare in $4e^{it}$ attraverso $\mu + 4e^{it}$ con $0 \leq \mu \leq 1$, quindi ha grado $1$ rispetto a $0$. Il grado di un prodotto è la somma dei gradi. Quindi $\operatorname{tn}(c) = 1 + 1 = 2$.

Se $c(t) = c(t')$, allora $|c(t)|^2 = 5 + 4\cos t$ dà $\cos t = \cos t'$. Quindi $t' = -t$ per un punto doppio, e $c(-t) = \overline{c(t)}$ dice che $c(t)$ è reale: $\sin t + 2 \sin 2t = \sin t \, (1 + 4\cos t) = 0$. Per $\sin t = 0$ i parametri $t$ e $-t$ coincidono. Quindi $\cos t = -\frac{1}{4}$, e allora $c(t) = \cos t + 2(2\cos^2 t - 1) = -\frac{1}{4} - \frac{7}{4} = -2$. Il punto doppio è $(-2, 0)$.
:::

::: solution exr:hpri-one-double-point
Siano $a$ e $b$ i due vettori velocità nel punto doppio. La curva lascia il punto con velocità $a$, torna indietro con velocità $b$, prosegue con $b$ e torna indietro con $a$. Quindi è composta da due curve chiuse semplici, e ognuna ha un angolo al vertice nel punto doppio. All'angolo della prima la direzione passa da $b$ ad $a$, con un angolo esterno $\alpha \in (-\pi, \pi)$. Questo angolo non è $\pi$ né $0$, poiché le rette tangenti sono diverse. All'angolo della seconda la direzione passa da $a$ a $b$, con $-\alpha$.

Per il teorema sulle curve chiuse semplici, la tangente della prima curva ruota di $\pm 2\pi - \alpha$ lungo la sua parte liscia, e quella della seconda di $\pm 2\pi + \alpha$. La somma è $4\pi$, $0$ oppure $-4\pi$. Quindi il numero di rotazione è $2$, $0$ oppure $-2$.

La figura a otto dell'@ex:hpri-turning ha numero di rotazione $0$. La curva dell'@exr:hpri-limacon ne ha $2$ e con il verso opposto ha $-2$. Tutte e due hanno un punto doppio.
:::

::: solution exr:hpri-det-ample
1. Sia $H$ generato da $h$ e sia $L(h) = z$. Se $z = \mathbf{0}$, la fetta è vuota. Altrimenti è l'insieme dei $w$ con $\det(z, w) \neq 0$. Sono i due semipiani aperti ai lati della retta $\mathbb{R}z$. Ognuno è una componente e coincide con il proprio inviluppo convesso. Quindi la relazione non è ampia.
2. Sì. Se $L(h) \neq \mathbf{0}$, la fetta è $\mathbb{R}^2$. Se $L(h) = \mathbf{0}$, è $\mathbb{R}^2 \setminus \{\mathbf{0}\}$, che è connesso e ha inviluppo convesso $\mathbb{R}^2$.
3. Se esiste una soluzione formale su un'applicazione $f$, esiste un'applicazione vicina a $f$ il cui differenziale è ovunque diverso da $0$. Per la sfera la proiezione $(x, y, z) \mapsto (x, y)$ è una soluzione: il nucleo della proiezione è la direzione verticale, quindi il differenziale ha rango almeno $1$ su ogni piano tangente.
:::

::: solution exr:hpri-half-circle
1. Il laccio impiega tempi uguali su angoli uguali. Perciò la sua media è $\frac{1}{\pi} \int_{-\pi/2}^{\pi/2} e^{i\theta} \, d\theta = \frac{2}{\pi}$.
2. Sono i punti del semidisco aperto $\{|g| < 1, \operatorname{Re} g > 0\}$ e i punti di $B$.

*Nessun altro punto.* La media sta nell'inviluppo convesso di $B$, che è chiuso. Si tratta del semidisco chiuso. Sia $g$ la media con $|g| = 1$. Allora $\int_0^1 (1 - \operatorname{Re}(\overline{g}\gamma)) \, ds = 0$ con un integrando almeno $0$. Quindi $\gamma = g$ ovunque e $g \in B$. Se $\operatorname{Re} g = 0$, allora $\operatorname{Re} \gamma = 0$ ovunque. Quindi $\gamma$ assume solo i valori $i$ e $-i$, ed è costante per continuità.

*Tutti questi punti.* Un punto di $B$ è la media del laccio costante. Un punto $g$ del semidisco aperto sta nell'interno dell'inviluppo convesso di $B$. Quindi il laccio della parte 1 avvolge $g$. Il Passo 3 della dimostrazione del @lem:hpri-loop cambia la velocità in modo che la media sia $g$. Usa solo il fatto che il laccio avvolge $g$, non che l'insieme sia aperto.
:::

::: solution exr:hpri-eight-disc
1. Poiché $c'(s) = df_{e^{2\pi i s}}(2\pi i e^{2\pi i s})$ e $df$ è iniettiva, $c$ è regolare. Per $0 \leq r \leq 1$ considera i lacci $s \mapsto df_{re^{2\pi i s}}(i e^{2\pi i s})$. Non hanno zeri e dipendono in modo continuo da $r$. Quindi il grado di $c'/|c'|$ è il grado di $s \mapsto df_{\mathbf{0}}(i e^{2\pi i s})$. Il gruppo delle matrici con determinante positivo è connesso. Perciò questo laccio può essere deformato in $ie^{2\pi i s}$ se $\det df_{\mathbf{0}} > 0$, e nella sua immagine speculare se $\det df_{\mathbf{0}} < 0$. Il grado è $1$ oppure $-1$. La figura a otto ha $0$.

2. L'insieme $f^{-1}(p)$ è un sottoinsieme chiuso del disco compatto e i suoi punti sono isolati, poiché $f$ è un diffeomorfismo locale. Quindi è finito e non incontra il bordo. Siano $\overline{D_1}, \dots, \overline{D_r}$ dischi chiusi piccoli e disgiunti attorno ai suoi punti. Sia $\eta$ la forma angolare attorno a $p$, in modo che il numero di avvolgimento di un laccio sia $\frac{1}{2\pi}$ volte l'integrale di $\eta$. È chiusa. Per il teorema di Stokes (@thm:stk-stokes) applicato a $f^*\eta$ su $\overline{D} \setminus \bigcup D_i$, il numero di avvolgimento di $c$ è la somma dei numeri di avvolgimento dei lacci $f(x_i + \varrho e^{2\pi i s})$, dove $x_i$ è il centro e $\varrho$ il raggio di $D_i$. Per $\varrho$ piccolo il vettore $\bigl( f(x_i + \varrho e^{2\pi i s}) - p \bigr)/\varrho$ è vicino a $df_{x_i}(e^{2\pi i s})$. Quindi questo numero di avvolgimento è il segno di $\det df_{x_i}$. Il disco è connesso, quindi il segno è lo stesso per tutti i punti di $\overline{D}$.

3. Vale $c'(\theta) = (-\sin\theta, 3\cos 3\theta)$. Se $\sin\theta = 0$, allora $\cos 3\theta = \pm 1$, quindi $c$ è regolare. La curva ha punti con tangente nella direzione $(0, 1)$ solo per $\theta = 0$, e lì $-\sin\theta$ passa da positivo a negativo. Quindi la direzione attraversa $(0, 1)$ da destra a sinistra, in senso positivo, una volta nel periodo. Quindi il grado è $1$.

Per il numero di avvolgimento attorno a $p = (p_1, 0)$ contiamo come $c$ attraversa il raggio a destra di $p$, verso l'alto con $+1$ e verso il basso con $-1$. La curva incontra il primo asse in $\theta = 0$, verso l'alto, in $x = 1$, e in $\theta = \pm\pi/3$, verso il basso, in $x = \frac{1}{2}$. Gli altri attraversamenti hanno $x < 0$. Quindi il numero di avvolgimento è $1$ per $p_1 = \frac{3}{4}$ e $1 - 2 = -1$ per $p_1 = 0$. I segni sono diversi. Per la parte 2 nessun disco immerso ha questo bordo.
:::

::: solution exr:hpri-rank-ample
1. Sia $S = W_1 \cup \dots \cup W_l$ e siano $w_0, w_1 \notin S$. Se il segmento da $w_0$ a $z$ incontra $W_i$, allora $z$ sta nel sottospazio affine generato da $w_0$ e $W_i$. La sua codimensione è almeno $1$. Lo stesso vale per $w_1$. Un numero finito di sottospazi affini propri non ricopre $\mathbb{R}^n$. Quindi esiste un $z$ per cui tutti e due i segmenti evitano $S$ e $\mathbb{R}^n \setminus S$ è connesso.

Sia $w \in S$. Scegli un versore $e$ parallelo a nessuno dei $W_i$ che contengono $w$. Per $\mu > 0$ abbastanza piccolo i punti $w \pm \mu e$ non stanno in questi $W_i$. Non appartengono nemmeno agli altri $W_i$, poiché questi sono chiusi e non contengono $w$. Quindi $w$ è il punto medio di due punti fuori da $S$.

2. Vale $\operatorname{rank} L \geq r$ esattamente quando qualche minore $r \times r$ non è $0$. Quindi la relazione è aperta. Sia $\varrho$ il rango di $L|_H$. Il rango di $L'$ è $\varrho$ se $w \in L(H)$, e $\varrho + 1$ altrimenti. Quindi la fetta è tutto $T_yN$ per $\varrho \geq r$, è vuoto per $\varrho < r - 1$, e per $\varrho = r - 1$ è $T_yN \setminus L(H)$. Quest'ultimo caso si verifica, poiché $r - 1 \leq m - 1$. Qui $L(H)$ ha codimensione $n - r + 1$. Per $r < n$ questa è almeno $2$, e la parte 1 mostra che la relazione è ampia. Per $r = n$ vale $1$, la fetta è fatta di due semispazi aperti, e la relazione non è ampia.

Per $r = m < n$ questa è di nuovo la @prop:hpri-immersions-ample. Per $r = n$ è la relazione delle submersioni.
:::

::: solution exr:hpri-genus-two
1. La superficie $\Sigma$ è la somma connessa di due tori $T_1$ e $T_2$ (@def:cw-connected-sum). È quindi formata da $T_1 \setminus D_1$, $T_2 \setminus D_2$ e di un tubo $S^1 \times [-1, 1]$ che unisce le due circonferenze di bordo. Per $D_i$ prendiamo il disco aperto di raggio $0.45$ centrato nel punto $(\frac{1}{2}, \frac{1}{2})$.

*Ingrandisci il buco.* Come nell'@ex:hpri-torus-point, $\Sigma \setminus \{q\}$ è diffeomorfa a $\Sigma \setminus \overline{E}$ per un disco chiuso $\overline{E}$ attorno a $q$. Possiamo spostare $q$ dentro il tubo. Sia $J \subset S^1$ un arco aperto, corto, e sia $\overline{E}$ un disco che contiene $(S^1 \setminus J) \times [-1, 1]$ e che penetra un poco in tutti e due i tori. Allora $\Sigma \setminus \overline{E}$ è contenuto nell'unione di $T_1 \setminus D_1$, $T_2 \setminus D_2$ e la striscia $J \times [-1, 1]$.

*L'immersione.* L'insieme compatto $T \setminus D_i$ sta nell'insieme aperto $W$ dell'esempio. Quindi $g$ è un'immersione in un suo intorno. Usa $g$ per il primo toro, e $g$ seguita da una lunga traslazione verso destra per il secondo. Se $J$ è breve, $g$ è iniettiva vicino all'arco $J$ della circonferenza $\partial D_i$. Scegli un cammino nel piano che lascia l'immagine del primo arco dalla parte di $D_1$, ad angolo retto, e arriva all'immagine del secondo arco dalla parte di $D_2$, ad angolo retto. Una striscia sottile attorno a questo cammino è un'immersione della striscia. Può incontrare le altre parti della figura. La superficie è orientata e tutti i pezzi conservano l'orientazione, quindi la striscia si unisce a tutte e due le estremità senza torsione. Dopo aver lisciato vicino ai due archi si ottiene un'immersione di $\Sigma \setminus \overline{E}$.

2. Sia $f$ un'immersione di una superficie $B$ nel piano. Chiama una base $(u, v)$ di $T_xB$ positiva se $\det(df_x(u), df_x(v)) > 0$. Questa è un'orientazione di $B$. Il nastro di Möbius non è orientabile (@prop:stk-mobius). Quindi non ha immersioni nel piano.

Lo stesso ragionamento funziona per un'immersione formale $(f, A)$, con $A_x$ al posto di $df_x$. Quindi il @thm:hpri-open-manifolds non è contraddetto: il nastro di Möbius è aperto, ma non esiste un'immersione formale.
:::

::: solution exr:hpri-loop-plane
1. L'insieme $\operatorname{conv} \Omega$ è aperto, poiché $\Omega$ è aperto. Quindi contiene un piccolo quadrato con centro $g$. Ogni vertice è una combinazione convessa di un numero finito di punti di $\Omega$. Siano $q_1, \dots, q_r$ tutti questi punti. Allora $g$ è nell'interno del loro inviluppo convesso. Poiché $\Omega$ è aperto e connesso, esiste una poligonale chiusa $\kappa \colon [0, 1] \to \Omega$ da $b$ per $q_1, \dots, q_r$ fino a $b$. Sia $z = \int_0^1 \kappa$ la sua media. Il laccio percorre $\kappa$ con il tempo moltiplicato per $\varepsilon$, e si ferma in $q_i$ per il tempo $\tau_i$. Il tempo totale è $\varepsilon + \sum \tau_i = 1$, e la media è
$$ \varepsilon z + \sum_{i=1}^r \tau_i q_i . $$

2. Poni $g_\varepsilon = (g - \varepsilon z)/(1 - \varepsilon)$. Per $\varepsilon \to 0$ questa tende a $g$. Quindi per $\varepsilon > 0$ piccolo sta nell'inviluppo convesso dei $q_i$, e $g_\varepsilon = \sum \lambda_i q_i$ con $\lambda_i \geq 0$ e $\sum \lambda_i = 1$. Poni $\tau_i = (1 - \varepsilon)\lambda_i$. Allora $\varepsilon + \sum \tau_i = 1$, e la media è $\varepsilon z + (1 - \varepsilon) g_\varepsilon = g$.

3. Rendi $\kappa$ liscia prima di scegliere gli istanti: percorri ogni lato con il passo $h$ dell'@eq:pou-step. Allora $\kappa$ è costante vicino a ogni vertice, vicino ai $q_i$ e vicino agli estremi. Una fermata in $q_i$ e il prolungamento periodico mantengono il laccio liscio. I punti restano gli stessi. La media $z$ può essere un'altra, e le parti 1 e 2 valgono anche per essa.

4. Che $\Omega$ sia connesso e aperto serve per la poligonale: un aperto connesso è connesso per poligonali. Che $g$ stia nell'*interno* dell'inviluppo convesso di un numero finito di punti richiede che $\Omega$ sia aperto. Nell'@exr:hpri-half-circle l'insieme non è aperto, e i punti $si$ con $|s| < 1$ del suo inviluppo non sono medie.
:::

::: solution exr:hpri-torus-curves
1. Un'immersione formale è una coppia $(f, \alpha)$ di applicazioni $f \colon S^1 \to T$ e $\alpha \colon S^1 \to \mathbb{R}^2 \setminus \{\mathbf{0}\}$, e le due si possono muovere in modo indipendente. Solleva $f$ a $\tilde{f} \colon \mathbb{R} \to \mathbb{R}^2$ con $\tilde{f}(s + 1) = \tilde{f}(s) + (a, b)$, dove $(a, b) \in \mathbb{Z}^2$. Questo vettore non dipende dal sollevamento, ed è costante durante un'omotopia, poiché è un vettore intero che dipende continuamente dal tempo. Se due applicazioni hanno lo stesso vettore, i segmenti tra i loro sollevamenti danno un'omotopia. Per $\alpha$ il grado $k$ di $\alpha/|\alpha|$ è l'unico invariante (@prop:fgrp-circle-classes). Quindi le classi corrispondono alle terne $(a, b, k)$.

2. Poiché $1 < 2$, si applica il @thm:hpri-smale-hirsch. Anche in questo caso le classi di immersioni corrispondono alle terne $(a, b, k)$ e ogni terna si realizza.

3. Per $k \neq 0$ e $R > |(a, b)|$ la curva
$$ c(s) = s \, (a, b) + \frac{R}{2\pi i k} \, e^{2\pi i k s} \quad \text{ha derivata} \quad c'(s) = (a, b) + R e^{2\pi i k s} . $$
La derivata non si annulla e il suo grado è $k$. Quindi $c$ sta in $(a, b, k)$, anche per $(a, b) = (0, 0)$. Per $k = 0$ e $(a, b) \neq (0, 0)$ prendi $c(s) = s(a, b)$ con derivata costante. La terna $(0, 0, 0)$ sta in una piccola figura a otto.

La retta $c(s) = (s, 0)$ e la curva di classe $(1, 0, 1)$ sono omotope come lacci, ma non omotope regolari. La seconda assomiglia alla retta con un piccolo laccio.
:::

::: solution exr:hpri-diffeo-turning
Vale $\psi(tx) - \psi(\mathbf{0}) = \int_0^1 \frac{d}{d\tau} \psi(\tau t x) \, d\tau = t \int_0^1 d\psi_{\tau t x}(x) \, d\tau$. Quindi $\psi_t(x) = \int_0^1 d\psi_{\tau t x}(x) \, d\tau$ per $t \neq 0$. Il secondo membro è liscio in $(t, x)$ per ogni $t$, e $\psi_0 = d\psi_{\mathbf{0}}$. Per $t \neq 0$ l'applicazione $\psi_t$ è un diffeomorfismo, e $\psi_0$ è un'applicazione lineare invertibile. Quindi $\psi_t \circ c$, $0 \leq t \leq 1$, è un'omotopia regolare da $d\psi_{\mathbf{0}} \circ c$ a $\psi \circ c - \psi(\mathbf{0})$. Una traslazione non cambia la derivata. Quindi $\operatorname{tn}(\psi \circ c) = \operatorname{tn}(d\psi_{\mathbf{0}} \circ c)$ per la @prop:hpri-turning.

Se $\det d\psi_{\mathbf{0}} > 0$, esiste un cammino liscio di matrici invertibili da $d\psi_{\mathbf{0}}$ a $I$, e questo dà un'omotopia regolare da $d\psi_{\mathbf{0}} \circ c$ a $c$. Se il determinante è negativo, esiste un cammino di questo tipo verso la riflessione $(x, y) \mapsto (x, -y)$. L'immagine speculare di $c$ ha numero di rotazione $-\operatorname{tn}(c)$. Il segno di $\det d\psi$ è lo stesso in tutti i punti, poiché il piano è connesso.
:::

::: solution exr:hpri-frames
1. Nella dimostrazione della @prop:hpri-explicit l'applicazione $C$ è iniettiva per $p = 1$ ed $E$ è iniettiva su un insieme che contiene i valori di $C \circ G_{t,1}$. Quindi per i punti che non sono poli, $F_{t,1}$ assume lo stesso valore in alcuni punti esattamente quando lo fa $G_{t,1}$. I due poli vanno tutti e due in $\mathbf{0}$. Nessun altro punto vi va: $E(w, z) = \mathbf{0}$ richiede $w = 0$ e $z = -1/a$, il che contraddice $1 + 2az > 0$. Quindi $\mathbf{0}$ è immagine solo di due punti. Le applicazioni $F_{-t,1}$ e $F_{t,1}$ differiscono per un diffeomorfismo della sfera e una rotazione dello spazio, quindi hanno lo stesso numero di punti tripli.

2. Per $t = 0$ si ha $w = i(hu + \overline{u})$, e questo è $0$ esattamente se $h = -\overline{u}^2$. Il secondo membro deve essere reale, quindi $\overline{u}^2 = 1$ e $h = -1$, oppure $\overline{u}^2 = -1$ e $h = 1$. Questo dà i quattro punti $(h, \varphi) = (-1, 0), (-1, \pi), (1, \frac{\pi}{2}), (1, -\frac{\pi}{2})$. In ogni caso $\sin 2\varphi = 0$, quindi $z = 0$. Quattro fogli si incontrano nell'origine.

3. Il programma è `TriplePoints` in `examples/G9/immersions/triple.go`. Le incognite sono tre punti del cilindro, quindi sei numeri, e le equazioni $G(h_1, \varphi_1) = G(h_2, \varphi_2) = G(h_3, \varphi_3)$ sono sei anche loro. Il metodo parte da una griglia di terne e scarta le soluzioni in cui due dei punti coincidono. Trova

- un punto per $t = 0$, il punto quadruplo della parte 2;
- quattro punti tripli per ogni $t = 0.015 \, i$ con $i \leq 37$, quindi per $t \leq 0.555$;
- nessun punto triplo per $i \geq 38$, quindi per $t \geq 0.570$.

Bednorz e Bednorz calcolano il tempo in cui i punti tripli si incontrano a coppie e scompaiono: $t = (\sqrt{17} - 3)/2 \approx 0.5616$ [@bednorz2019]. È compreso tra $0.555$ e $0.570$.

Per $t$ piccolo il punto quadruplo si spezza in quattro punti tripli: ognuno di essi sta su tre dei quattro fogli.

Il programma non dimostra che i conteggi sono giusti. Una soluzione può essere persa se nessun punto di partenza vi conduce. Inoltre un piccolo resto in virgola mobile non dimostra che una soluzione esatta sia vicina. Una versione a intervalli del metodo di Newton dimostrerebbe le soluzioni che si trovano. Per l'affermazione che non ce ne sono altre serve un test di tutte le scatole, come nell'@alg:hpri-crease-test.

Il fatto che ci sia un punto quadruplo non è un caso. Un teorema di Banchoff e Max afferma che ogni eversione della sfera ha un punto quadruplo. Hughes ha dato un'altra dimostrazione [@hughes1985].
:::

::: solution exr:hpri-lean-loop
Prendi una circonferenza attorno al punto $(g_1, g_2)$ con raggio $R = 1 + |g_1| + |g_2|$, alla quota costante $g_3$. La sua media è $g$, poiché le medie del coseno e del seno su un periodo sono $0$. L'asse è un punto interno alla circonferenza, perché $g_1^2 + g_2^2 < R^2$.

```lean
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv

open Real

example (g : ℝ × ℝ × ℝ) : ∃ γ : ℝ → ℝ × ℝ × ℝ,
    ContDiff ℝ ⊤ γ ∧ (∀ s, γ (s + 1) = γ s) ∧
    (∀ s, (γ s).1 ≠ 0 ∨ (γ s).2.1 ≠ 0) ∧
    ∫ s in (0 : ℝ)..1, (γ s).1 = g.1 ∧
    ∫ s in (0 : ℝ)..1, (γ s).2.1 = g.2.1 ∧
    ∫ s in (0 : ℝ)..1, (γ s).2.2 = g.2.2 := by
  obtain ⟨a, b, c⟩ := g
  set R := 1 + |a| + |b| with hR
  have hcos : ∫ s in (0 : ℝ)..1, cos (2 * π * s) = 0 := by
    rw [intervalIntegral.integral_comp_mul_left cos (by positivity : 2 * π ≠ 0)]
    simp [sin_two_pi]
  have hsin : ∫ s in (0 : ℝ)..1, sin (2 * π * s) = 0 := by
    rw [intervalIntegral.integral_comp_mul_left sin (by positivity : 2 * π ≠ 0)]
    simp [cos_two_pi]
  refine ⟨fun s => (a + R * cos (2 * π * s), b + R * sin (2 * π * s), c),
    by fun_prop, fun s => ?_, fun s => ?_, ?_, ?_, by simp⟩
  · have h : 2 * π * (s + 1) = 2 * π * s + 2 * π := by ring
    simp only [h, cos_add_two_pi, sin_add_two_pi]
  · by_contra! h
    have h1 : R * cos (2 * π * s) = -a := by linarith [h.1]
    have h2 : R * sin (2 * π * s) = -b := by linarith [h.2]
    have h3 : R ^ 2 = a ^ 2 + b ^ 2 := by
      calc R ^ 2 = (R * cos (2 * π * s)) ^ 2 + (R * sin (2 * π * s)) ^ 2 := by
            linear_combination -R ^ 2 * sin_sq_add_cos_sq (2 * π * s)
        _ = a ^ 2 + b ^ 2 := by rw [h1, h2]; ring
    nlinarith [abs_nonneg a, abs_nonneg b, sq_abs a, sq_abs b,
      mul_nonneg (abs_nonneg a) (abs_nonneg b)]
  · rw [intervalIntegral.integral_add (by simp) (by
      apply Continuous.intervalIntegrable; fun_prop)]
    simp [hcos]
  · rw [intervalIntegral.integral_add (by simp) (by
      apply Continuous.intervalIntegrable; fun_prop)]
    simp [hsin]
```
:::

::: solution exr:hpri-space-classes
1. Questo è il caso $N = \mathbb{R}^n$ della parte 2: due qualsiasi lacci in $\mathbb{R}^n$ sono omotopi.

2. Con una banalizzazione di $TN$ un'immersione formale di $S^1$ in $N$ è una coppia di applicazioni $f \colon S^1 \to N$ e $\alpha \colon S^1 \to \mathbb{R}^n \setminus \{\mathbf{0}\}$. Il secondo spazio è omotopicamente equivalente a $S^{n-1}$, e $n - 1 \geq 2$. Quindi è connesso e semplicemente connesso (@prop:fgrp-sphere), e tutte le applicazioni $\alpha$ sono omotope. Quindi due immersioni formali sono omotope esattamente quando lo sono le loro applicazioni $f$, dove il punto base può muoversi. Per il @thm:hpri-smale-hirsch, che si applica poiché $1 < n$, lo stesso vale per l'omotopia regolare di immersioni.

Un laccio in $N$ è omotopo a un laccio liscio $f$ (per il @cor:trnv-smooth-homotopy). Con una costante $\alpha \neq \mathbf{0}$ è un'immersione formale. La parte 1 del teorema lo collega a un'immersione, e le applicazioni base formano un'omotopia di lacci.

3. I gruppi $S^3$ e $SO(3)$ sono parallelizzabili (@prop:lgp-orientable), così come $S^1 \times \mathbb{R}^2$.

- In $S^3$ tutti i lacci sono omotopi, quindi c'è una sola classe.
- Il gruppo $\pi_1(SO(3))$ ha due elementi. È abeliano, quindi la scelta del punto base non conta, e ci sono due classi.
- In $S^1 \times \mathbb{R}^2$ i lacci sono classificati dal grado della loro prima componente. Quindi c'è una classe per ogni numero intero.
:::

::: solution exr:hpri-sphere-two-classes
Per l'@ex:hpri-sphere-curves due curve regolarmente omotope hanno lo stesso segno. Mostriamo il viceversa.

1. Poiché $1/z = \overline{z}/|z|^2$, si ottiene
$$ \psi(1/z) = \frac{\bigl( 2\overline{z}/|z|^2, \ 1/|z|^2 - 1 \bigr)}{1/|z|^2 + 1} = \frac{\bigl( 2\overline{z}, \ 1 - |z|^2 \bigr)}{1 + |z|^2} . $$
Quindi $\psi(1/z)$ si ottiene da $\psi(z) = (x, y, z')$ con l'applicazione $(x, y, z') \mapsto (x, -y, -z')$. Questa è la rotazione di angolo $\pi$ attorno al primo asse. Le rotazioni di angolo $\pi t$ con $0 \leq t \leq 1$ portano $\psi \circ c$ in $\psi \circ (1/c)$ attraverso curve regolari sulla sfera.

2. La derivata di $1/c$ è $-c'/c^2$. Non ha quindi uno zero, e il grado della sua direzione è il grado di $c'$ meno due volte il grado di $c$. Il fattore $-1$ ha grado $0$.

3. Scegli $\mu$ con $1/|k| < \mu < 1$ e poni $c(s) = e^{2\pi i s} + \mu e^{2\pi i k s}$. Il primo termine ha valore assoluto maggiore, quindi il numero di avvolgimento attorno a $0$ è $1$. Nella derivata $2\pi i (e^{2\pi i s} + \mu k e^{2\pi i k s})$ il secondo termine è maggiore, quindi il numero di rotazione è $k$. Per il numero di avvolgimento $-1$ si prende $e^{-2\pi i s} + \mu e^{2\pi i k s}$ nello stesso modo.

4. Sia $c$ una curva chiusa regolare su $S^2$. Tutti i punti di $S^1$ sono critici, quindi per il @thm:pou-sard esiste un punto fuori dall'immagine. Una rotazione della sfera lo porta al polo nord, e le rotazioni lungo il percorso danno un'omotopia regolare. Così una curva che passa per il polo nord viene dapprima allontanata da esso, e ogni curva è regolarmente omotopa a $\psi \circ c$ con una curva $c$ nel piano. Per il @thm:hpri-whitney-graustein la sua classe sulla sfera dipende solo da $k = \operatorname{tn}(c)$. Scrivi $[k]$ per questa classe.

Le parti da 1 a 3 danno $[k] = [k - 2]$ e $[k] = [k + 2]$ per $|k| \geq 2$. La circonferenza $e^{2\pi i s}$ ha $k = 1$ e $w = 1$, quindi $[1] = [-1]$. Così per $k$ pari si arriva a $[0]$ a passi di $2$, e per $k$ dispari a $[1]$. Il segno è $\varepsilon = (-1)^k$. Quindi due curve con lo stesso segno stanno nella stessa classe, e le classi sono esattamente due.
:::

::: solution exr:hpri-twice-dimension
1. Per il @cor:trnv-generic, poiché $2m \geq 2m$. Le immersioni sono vicine a $f$ in ogni distanza $d_q$, quindi con tutte le derivate fino all'ordine $q$. La dimostrazione lì usa la trasversalità agli insiemi dei getti di rango piccolo.

2. Per il @thm:msrd-whitney possiamo supporre che $M \subseteq \mathbb{R}^K$. Sia $UM$ l'insieme dei versori tangenti di $M$. Si tratta di una varietà di dimensione $2m - 1$, insieme di livello della funzione $|v|^2$ su $TM$. Sia $\mathcal{L}$ lo spazio delle applicazioni lineari $B \colon \mathbb{R}^K \to \mathbb{R}^{2m}$ e sia $\Phi(v, B) = Bv$ su $UM \times \mathcal{L}$. Poiché $v \neq \mathbf{0}$, ogni vettore di $\mathbb{R}^{2m}$ ha la forma $B'v$. Quindi $\Phi$ è una submersione. Per il @thm:trnv-parametric l'applicazione $v \mapsto Bv$ è trasversale a $\{\mathbf{0}\}$ per quasi tutti i $B$. Poiché $\dim UM < 2m$, questa applicazione non ha zeri. Quindi la restrizione $g_0$ di $B$ a $M$ è un'immersione.

3. Il codominio è $\mathbb{R}^{2m}$, quindi tutti i suoi spazi tangenti coincidono. Quindi $(f, dg_0)$ è un'immersione formale con applicazione base $f$. Poiché $m < 2m$, la relazione di immersioni è aperta e ampia. Il @thm:hpri-ample con un punto per $P$ e $C = \varnothing$ dà un'omotopia da $(f, dg_0)$ a una coppia olonoma $(g, dg)$ con $|g - f| < \delta$.

4. La coppia $(f, e^{2\pi i k s})$ è un'immersione formale di $S^1$ in $\mathbb{C}$. Come nella parte 3 esiste una curva chiusa regolare $c$ con $|c - f| < \varepsilon$, e $(c, c')$ è omotopa a $(f, e^{2\pi i k s})$. Quindi il grado di $c'/|c'|$ è $k$.

Nella parte 1 le derivate sono vicine. Se $f$ è regolare e $d_1(f, g)$ è piccolo, allora $g$ ha lo stesso numero di rotazione. In questa parte solo i valori sono vicini. La curva $c$ segue $f$ con molte piccole onde o lacci, e $c'$ è lontano da $f'$.
:::

::: solution exr:hpri-corrugation-constant
1. Sia $\beta(s) = \gamma_q(s) - \partial_jf(q)$. Il suo integrale su $[0, 1]$ è $\mathbf{0}$. Quindi per $0 \leq u \leq 1$ si ha $\Gamma(q, u) = \int_0^u \beta = -\int_u^1 \beta$, e
$$ 2 |\Gamma(q, u)| \leq \int_0^u |\beta| + \int_u^1 |\beta| = \int_0^1 |\beta| . $$
Poiché $\Gamma$ ha periodo $1$ in $u$, questo vale per ogni $u$.

2. Per la disuguaglianza di Cauchy e Schwarz e poiché $\partial_jf$ è la media di $\gamma_q$,
$$ \Bigl( \int_0^1 |\beta| \Bigr)^2 \leq \int_0^1 |\beta|^2 = \int_0^1 |\gamma_q|^2 - |\partial_jf(q)|^2 \leq \ell^2 - |\partial_jf(q)|^2 . $$
Ora $|f_N - f| = |\Gamma(q, Nx_j)|/N$ e la parte 1 dà la tesi.

3. Sia $f = 0$ su $\mathbb{R}$. Per $\mu > 0$ piccolo sia $\gamma$ un laccio liscio a valori in $[-1, 1]$, dispari, almeno $0$ su $[0, \frac{1}{2}]$ e uguale a $1$ su $[\mu, \frac{1}{2} - \mu]$. La sua media è $0$ e $\ell = 1$. Quindi il limite è $1/2N$. In $x = 1/2N$ si ha $f_N(x) = \frac{1}{N} \int_0^{1/2} \gamma \geq \frac{1}{N}(\frac{1}{2} - 2\mu)$. Per $\mu \to 0$ ci si avvicina al limite quanto si vuole.

4. Qui $|c'| = 2\pi$ e $\ell = 6\pi$. Quindi $\frac{1}{2}\sqrt{36\pi^2 - 4\pi^2} = 2\sqrt{2}\,\pi \approx 8.886$ e $|c_N - c| \leq 8.886/N$. La tabella ha circa $3.7/N$. La limitazione è valida per tutti i lacci con questi valori, e i lacci speciali dell'esempio sono migliori: attraversano due volte la loro direzione media in ogni periodo. La distanza è certamente al più $0.01$ per $N \geq 889$.
:::

::: solution exr:hpri-stable-range
Sia $\mathcal{L}$ lo spazio delle applicazioni lineari $B \colon \mathbb{R}^K \to \mathbb{R}^n$ e sia $UM$ la varietà dei versori tangenti, di dimensione $2m - 1$. Su $UM \times (0, 1) \times \mathcal{L}$ sia
$$ \Phi(v, t, B) = d(f_t)(v) = (1 - t) \, df_0(v) + t \, df_1(v) + t(1 - t) \, Bv . $$
La derivata nella direzione $B' \in \mathcal{L}$ è $t(1 - t)B'v$. Poiché $v \neq \mathbf{0}$ e $t(1 - t) \neq 0$, questi vettori riempiono $\mathbb{R}^n$. Quindi $\Phi$ è una submersione. Per il @thm:trnv-parametric l'applicazione $\Phi(\cdot, \cdot, B)$ è trasversale a $\{\mathbf{0}\}$ per quasi tutti i $B$. Il suo dominio ha dimensione $2m < n$. Quindi non ha zeri. Per un $B$ di questo tipo tutte le $f_t$ con $0 < t < 1$ sono immersioni, e $f_0$, $f_1$ sono immersioni per ipotesi. La famiglia è liscia in $(x, t)$. Quindi è un'omotopia regolare.

Per $m = 1$ e $2m = 2$ l'enunciato è falso: due curve chiuse nel piano con numeri di rotazione diversi non sono regolarmente omotope. La dimostrazione non funziona poiché un'applicazione da una varietà di dimensione $2$ a $\mathbb{R}^2$ può avere zeri che sopravvivono a ogni piccola perturbazione.
:::

::: solution exr:hpri-boy
1. Un vettore tangente a $\mathbb{RP}^2$ nel punto $\{x, -x\}$ è una coppia $\{(x, v), (-x, -v)\}$, poiché l'applicazione $x \mapsto -x$ ha differenziale $v \mapsto -v$. Vale $A_{-x}(-v) = (-x) \times (-v) = A_x(v)$. Quindi $A$ è ben definita sul fibrato tangente di $\mathbb{RP}^2$. È liscia ed è iniettiva, poiché $|x \times v| = |v|$ per $v$ ortogonale a $x$. Insieme all'applicazione costante $\mathbf{0}$ costituisce un'immersione formale di $\mathbb{RP}^2$ in $\mathbb{R}^3$. Poiché $2 < 3$, la parte 1 del @thm:hpri-smale-hirsch dà un'immersione $b$. Boy la trovò a mano, molto prima di questo teorema, e la superficie porta il suo nome.

2. Sia $\alpha(x) = -x$. Questo è un diffeomorfismo di $S^2$, quindi $H_t \circ \alpha$ è un'immersione per ogni $t$. Vale $g \circ \alpha = g$. Passa da $\iota$ a $g$ lungo $H_t$, e poi da $g = g \circ \alpha$ a $\iota \circ \alpha = -\iota$ lungo $H_{1-t} \circ \alpha$. Con il passo $h$ le due parti si uniscono in modo liscio. Quindi la seconda metà mostra la prima metà a ritroso, con gli antipodi della sfera scambiati. L'omotopia $H$ esiste per il @cor:hpri-smale-sphere. Francis e Morin ne descrivono una che si può disegnare, trovata da Shapiro [@francismorin1980].

3. Sia $(u, v)$ una base positiva di $T_xS^2$. Allora $\det(-x, -v, -u) = \det(x, u, v) > 0$, quindi $(-v, -u)$ è una base positiva di $T_{-x}S^2$. Da $g \circ \alpha = g$ si ricava $dg_{-x}(-v) = dg_x(v)$ e $dg_{-x}(-u) = dg_x(u)$. Perciò $\nu(-x)$ ha la direzione di $dg_x(v) \times dg_x(u)$, e $\nu(-x) = -\nu(x)$. Quindi $g_\varepsilon(-x) = g(x) - \varepsilon\nu(x) = g_{-\varepsilon}(x)$. Per $\varepsilon = 0$ l'applicazione $g_\varepsilon$ è un'immersione, $S^2$ è compatta e la condizione di rango è aperta. Quindi $g_\varepsilon$ è un'immersione per $|\varepsilon|$ abbastanza piccolo.

Per $\varepsilon > 0$ piccolo la superficie $g_\varepsilon(S^2)$ ricopre la superficie di Boy con due fogli, uno su ogni lato a distanza $\varepsilon$. Quando $\varepsilon$ passa per $0$, i fogli si avvicinano, si attraversano e scambiano i loro posti. L'insieme $g_{-\varepsilon}(S^2)$ è uguale a $g_\varepsilon(S^2)$, ma il lato rosso e il lato blu hanno cambiato ruolo.

4. La fase centrale della @prop:hpri-explicit soddisfa $F_{0,1}(\zeta, s) = R \bigl( F_{0,1}(i\zeta, -s) \bigr)$. In tutti e due i casi un diffeomorfismo della sfera che inverte l'orientazione sta in un movimento dello spazio: qui $(\zeta, s) \mapsto (i\zeta, -s)$ e il quarto di giro $R$, là $\alpha$ e l'identità. In tutti e due i casi la seconda metà dell'eversione è la prima metà a ritroso, composta con queste due applicazioni. Nella parte 2 ogni punto della superficie intermedia è coperto due volte. Nella @prop:hpri-explicit non è così: l'applicazione $F_{0,1}$ è iniettiva fuori da un insieme di curve.
:::
