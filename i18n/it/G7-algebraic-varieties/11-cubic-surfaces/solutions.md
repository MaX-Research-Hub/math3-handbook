---
title: Soluzioni
source: content/G7-algebraic-varieties/11-cubic-surfaces/solutions.md
source_hash: "06fbd4d1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cubs-opening
1. I punti sono $[s : -s : t : -t]$, $[s : t : -s : -t]$ e $[s : t : -t : -s]$.
2. Le rette $x + y = z + \omega'w = 0$ con $\omega'^3 = 1$. Sono tre rette nel piano $x + y = 0$. Una retta di un altro accoppiamento non contiene il punto: per esempio $x + \omega z = 0$ e $y + \omega'w = 0$ lì non sono vere.
3. In caratteristica $3$ si ha $x^3 + y^3 + z^3 + w^3 = (x + y + z + w)^3$. La superficie è un piano e contiene infinite rette.
:::

::: answer chk:cubs-points
1. No. Le derivate parziali $yz$, $xz$, $xy$ e $-3w^2$ sono tutte nulle in $p$. Le rette della superficie per $p$ sono $x = w = 0$ e $y = w = 0$. Infatti sia $[a : b : c : d] \ne p$ un punto di una retta così. Allora $ab(c + s) = d^3$ per ogni $s \in k$, quindi $ab = 0$ e $d = 0$.
2. Nei tre punti comuni a due delle rette. Per la @prop:cubs-plane-sections questi sono i punti singolari della sezione: un punto che appartiene a una sola delle tre rette non è singolare.
3. Se $H$ è il piano tangente in infiniti punti, allora $F_H$ ha infiniti punti singolari. Ma $F_H$ non ha fattori multipli, quindi ha solo un numero finito di punti singolari (@prop:pcrv-finite-singular).
:::

::: answer chk:cubs-planes
1. Per $\lambda = 0$ e $\mu = 0$. Nei punti di $l$, dove $s = 0$, la conica residua ha equazione $\lambda x^2 + \mu z^2 = 0$. Per $\lambda\mu \ne 0$ questi sono due punti, quindi le altre due rette incontrano $l$ in punti distinti. Per $\mu = 0$ tutte e due le rette incontrano $l$ nel punto $x = 0$, e per $\lambda = 0$ nel punto $z = 0$.
2. I piani per la retta sono $x = \lambda s$, $w = \mu s$ con le coordinate $y, z, s$. La sezione è $s(\lambda yz - \mu^3s^2)$. Quindi $b = \lambda$, $f = -\mu^3$ e $\Delta = -fb^2 = \lambda^2\mu^3$. Ci sono solo due zeri, tutti e due multipli, per i piani $x = 0$ e $w = 0$. Quindi il @thm:cubs-five-planes non è valido per questa superficie singolare.
3. No. La sezione avrebbe un fattore multiplo, contro la @prop:cubs-plane-sections.
:::

::: answer chk:cubs-theorem
1. In diversi punti. Esistono cinque piani tritangenti per una retta, perché gli zeri di $\Delta$ sono semplici. Nessuna sezione ha un fattore multiplo, quindi un piano tritangente contiene tre rette distinte. E le rette di $S$ per un punto stanno in un piano.
2. Se una retta appartiene a $S$, allora ci sta anche la sua coniugata complessa. Quindi le rette non reali vengono a coppie e il loro numero è pari. Poiché $27$ è dispari, il numero delle rette reali è dispari.
3. Sia $l_3$ la terza retta nel piano $H$ di $l_1$ e $l_2$. Ogni retta fuori da $H$ incontra esattamente una delle tre rette. Quindi le rette che non incontrano né $l_1$ né $l_2$ sono le $8$ rette fuori da $H$ che incontrano $l_3$.
:::

::: answer chk:cubs-rational
1. Le cinque trasversali $n_1, \dots, n_5$. Se $\varphi$ è costante su una curva, allora i suoi punti fuori da $l$ e $m$ stanno su una retta che incontra $l$ e $m$. Quindi la curva è questa retta. Le curve $l$ e $m$ non sono contratte, poiché una componente di $\varphi$ è la loro coordinata.
2. Per $q = ([x : y], [z : w])$ è il punto $[xR : yR : 0 : 0] = [x : y : 0 : 0]$ di $l$.
3. Dieci rette incontrano $l$, dieci incontrano $m$, e cinque incontrano tutte e due. Quindi $15$ rette ne incontrano almeno una, e $27 - 2 - 15 = 10$ non ne incontrano nessuna.
:::

::: answer chk:cubs-six-points
1. La conica $C$ stessa. Una forma cubica di $W$ che è $0$ in un altro punto di $C$ è $0$ su $C$. Come nella dimostrazione della parte 1 del teorema, tutti i punti di $C$ hanno allora la stessa immagine.
2. Il punto $u$ non appartiene a nessuna delle $15$ rette per due dei punti e a nessuna delle $6$ coniche.
3. La cubica è l'unione della conica per tutti i punti tranne $p_2$ e della retta per $p_1$ e $p_2$. Ha un punto doppio in $p_1$, ed è questo il motivo per cui la retta $a_1$ sta nella sezione.
:::

::: answer chk:cubs-configuration
1. $a_1$ e $a_2$ sono sghembe, quindi ci sono cinque rette: $b_3$, $b_4$, $b_5$, $b_6$ e $c_{12}$.
2. È $c_{56}$, l'unica retta che le incontra tutte e due.
3. Il gruppo permuta tutte le $27$ rette, quindi $51840/27 = 1920$ simmetrie fissano $a_6$.
:::

::: answer chk:cubs-real
1. Le $15$ rette del primo tipo. Per le altre $\rho = (-1 \pm \sqrt{5})/2$. Se una retta così avesse equazioni a coefficienti razionali, allora conterrebbe un punto razionale con $x_i \ne 0$ per qualche $i$, e $\rho = (x_{i - 1} + x_{i + 1})/x_i$ sarebbe razionale.
2. Sei. I punti hanno coordinate $1$ e $-\omega$ in due posizioni e $0$ nelle altre, e $\omega = 1$ è l'unica scelta reale. Quindi ce n'è uno per ogni coppia di coordinate.
3. Nel piano $x + y + z + w = 0$.
:::

::: answer chk:cubs-computing
1. La forma $xy(x + y)$ non è $0$, ma è $0$ in tutti e tre i punti su $\mathbb{F}_2$ della retta $z = w = 0$. Una forma di grado $3$ può avere tre zeri su una retta.
2. La formula dà $13^2 + 7 \cdot 13 + 1 = 261$.
3. Su $\mathbb{F}_7$ la superficie ha solo $15$ rette, e la proposizione richiede tutte le $27$.
:::

## Esercizi

::: solution exr:cubs-triple-plane
Le derivate sono $yz$, $xz$, $xy$ e $-3w^2$. Sono tutte $0$ esattamente quando $w = 0$ e due tra $x, y, z$ sono $0$. Quindi i punti singolari sono $[1 : 0 : 0 : 0]$, $[0 : 1 : 0 : 0]$ e $[0 : 0 : 1 : 0]$.

Nel piano $z = cw$ abbiamo le coordinate $x, y, w$ e la sezione $cxyw - w^3 = w(cxy - w^2)$. Per $c \ne 0$ la conica è irriducibile e non esiste un fattore multiplo. Per $c = 0$ la sezione è $-w^3$.

Nel piano $z = cx$ la sezione è $cx^2y - w^3$. Per $c \ne 0$ è irriducibile, perché ha grado $1$ in $y$ e i suoi due coefficienti $cx^2$ e $-w^3$ non hanno fattori comuni. Per $c = 0$ è di nuovo $-w^3$. Quindi solo il piano $z = 0$ dà un fattore multiplo. Una superficie cubica liscia non ha un piano così, per la @prop:cubs-plane-sections.
:::

::: solution exr:cubs-clebsch-line
Per la @prop:cubs-clebsch la superficie contiene le rette con $x_0 + x_1 = 0$, dove due tra $x_2, x_3, x_4$ hanno somma $0$ e la terza vale $0$. Sono
$$ x_0 + x_1 = x_2 + x_3 = x_4 = 0 , \quad x_0 + x_1 = x_2 + x_4 = x_3 = 0 , \quad x_0 + x_1 = x_3 + x_4 = x_2 = 0 . $$
Tutte e tre contengono il punto $[1 : -1 : 0 : 0 : 0]$. Per la @prop:cubs-three-lines al massimo tre rette di una superficie cubica liscia passano per un punto, quindi non ce ne sono altre.
:::

::: solution exr:cubs-ten
Le rette che incontrano $a_1$ sono $b_2, \dots, b_6$ e $c_{12}, \dots, c_{16}$. Le rette $b_j$ e $c_{1j}$ si incontrano, quindi i cinque piani contengono $a_1, b_j, c_{1j}$ per $j = 2, \dots, 6$.

Le rette che incontrano $c_{12}$ sono $a_1, a_2, b_1, b_2$ e le sei $c_{ij}$ con $i, j \in \{3, 4, 5, 6\}$. I piani contengono $c_{12}$ e una delle coppie
$$ a_1, b_2 \qquad a_2, b_1 \qquad c_{34}, c_{56} \qquad c_{35}, c_{46} \qquad c_{36}, c_{45} . $$
:::

::: solution exr:cubs-fermat-tritangent
*Primo tipo.* Siano $x_i$ e $x_j$ due delle quattro coordinate e $x_m, x_n$ le altre due. Sia $\omega^3 = 1$. Nel piano $x_i + \omega x_j = 0$ si ha $x_i^3 + x_j^3 = 0$, quindi la sezione è $x_m^3 + x_n^3 = \prod_\eta (x_m + \eta x_n)$ con $\eta^3 = 1$. Sono tre rette, e tutte contengono il punto con $x_m = x_n = 0$. Esistono $6 \cdot 3 = 18$ piani di questo tipo.

*Secondo tipo.* Considera prima il piano $x + y + z + w = 0$. Poni $w = -(x + y + z)$. Allora
$$ x^3 + y^3 + z^3 - (x + y + z)^3 = -3(x + y)(y + z)(z + x) . $$
Le rette sono $x + y = z + w = 0$, $y + z = x + w = 0$ e $z + x = y + w = 0$. Un punto comune soddisfa $x + y = y + z = z + x = 0$, quindi $x = z = -y$ e $2x = 0$. Poiché $\operatorname{char} k \ne 2$, non esiste un punto comune e le rette formano un triangolo.

Le moltiplicazioni di $y$, $z$, $w$ per radici cubiche di $1$ mandano la superficie in sé. Quindi anche i piani $x + \omega_1y + \omega_2z + \omega_3w = 0$ con $\omega_i^3 = 1$ sono piani tritangenti, e le loro rette formano un triangolo. Esistono $3^3 = 27$ piani di questo tipo.

*Nessun altro.* I piani nei due elenchi sono diversi e $18 + 27 = 45$. Per la @prop:cubs-numbers questi sono tutti. Quindi le tre rette passano per un punto esattamente negli $18$ piani del primo tipo.
:::

::: solution exr:cubs-triple-cover
*Parte 1.* Le derivate di $w^3 - f$ sono $3w^2$ e $-f_x$, $-f_y$, $-f_z$. In uno zero comune di queste e di $w^3 - f$ si ha $w = 0$, quindi $f$ e le sue derivate sono $0$ in $(x, y, z)$. Poiché $f$ è liscia, anche $x = y = z = 0$. Quindi non esiste nessun punto singolare.

*Parte 2.* Scegli le coordinate del piano in modo che $t$ sia $y = 0$ e $p$ sia $x = 0$ su $t$. La forma $f$ su $t$ ha grado $3$ e uno zero di ordine $3$ in $p$, quindi è $cx^3$. Vale $c \ne 0$: altrimenti $y$ dividerebbe $f$, e una forma liscia di grado $3$ è irriducibile, perché i punti comuni di due fattori sono singolari. Il piano per $t$ e $[0 : 0 : 0 : 1]$ è $y = 0$, e la sezione è $w^3 - cx^3$. È un prodotto di tre forme lineari distinte in $x$ e $w$, tutte nulle in $p$. Quindi il piano contiene tre rette per $p$.

*Parte 3.* Sia $L$ una retta sulla superficie. Non contiene il punto $e = [0 : 0 : 0 : 1]$, poiché $e$ non appartiene alla superficie. Quindi la proiezione da $e$ manda $L$ in una retta $t$ del piano, e $w$ è una forma lineare $g$ su $t$ con $g^3 = f$ su $t$. Vale $g \ne 0$, perché $f$ è irriducibile. Quindi $f$ su $t$ ha uno zero di ordine $3$ nello zero di $g$, e $t$ è una tangente di flesso. Viceversa, per la parte 2 ci sono esattamente tre rette della superficie su ogni tangente di flesso, le soluzioni $g$ di $g^3 = f$ su $t$. Per il @thm:cubs-27 ci sono $27/3 = 9$ tangenti di flesso.
:::

::: solution exr:cubs-third-line
Sia $H$ il piano generato da $l$ e $m$. Per la @prop:cubs-plane-sections la sezione $S \cap H$ è formata da tre rette distinte, due delle quali sono $l$ e $m$. La terza è $n$. Un piano tritangente che contiene $l$ e $m$ è $H$, quindi $n$ è unica.

La terza retta incontra tutte e due le altre. Per la @prop:cubs-meeting la retta $c_{12}$ è l'unica retta che incontra $a_1$ e $b_2$. Per $a_1, c_{12}$ è $b_2$, e per $c_{14}, c_{26}$ è $c_{35}$.

Sia $m'$ una retta di $S$ che non incontra né $l$ né $m$. Allora $m'$ non sta in $H$. Incontra $H$ in un punto di $S \cap H = l \cup m \cup n$. Questo punto non sta su $l$ né su $m$, quindi sta su $n$.
:::

::: solution exr:cubs-skew-pairs
Per la @prop:cubs-meeting le coppie sghembe sono le seguenti.

- $a_i, a_j$ e $b_i, b_j$: $15 + 15 = 30$ coppie.
- $a_i, b_i$: $6$ coppie.
- $a_i, c_{jk}$ con $i \notin \{j, k\}$: $6 \cdot 10 = 60$ coppie, e lo stesso numero per $b_i, c_{jk}$. In totale $120$.
- $c_{ij}, c_{ik}$ con tre numeri diversi: un numero $i$ e due altri tra i cinque rimanenti danno $6 \cdot 10 = 60$ coppie.

La somma è $30 + 6 + 120 + 60 = 216$.

La retta $c_{12}$ è una trasversale delle coppie sghembe tra le dieci rette che la incontrano. Queste dieci rette formano cinque coppie, per il @thm:cubs-five-planes, e rette di coppie diverse sono sghembe. Quindi ci sono $\binom{10}{2} - 5 = 40$ coppie sghembe. Questo è coerente con un conteggio di tutte le incidenze: $216 \cdot 5 = 1080 = 27 \cdot 40$.
:::

::: solution exr:cubs-forty-five
*Parte 1.* Le tre rette di un piano tritangente si incontrano a due a due. Le rette $a_i$ sono a due a due sghembe, e allo stesso modo le $b_j$. Quindi un piano contiene al più una retta di ogni famiglia. Se contiene $a_i$, le altre due sono $b_j$ e $c_{ij}$, per l'@exr:cubs-ten. Si ottengono $6 \cdot 5 = 30$ piani con $i \ne j$, e questi contengono tutti i piani che hanno una retta $b_j$. Gli altri piani contengono tre rette $c_{ij}, c_{kl}, c_{mn}$ che si incontrano a due a due. Quindi $i, j, k, l, m, n$ sono i sei numeri in qualche ordine, e ci sono $5 \cdot 3 = 15$ modi di dividerli in tre coppie. La somma è $45$.

*Parte 2.* Sia $l$ una retta di $S$ in $H$. Non appartiene a $H'$: le rette di $S$ in $H'$ sono tre rette e nessuna di queste sta in $H$. Nella dimostrazione del @thm:cubs-27 abbiamo visto che una retta di $S$ fuori da $H'$ incontra esattamente una delle tre rette di $S$ in $H'$.
:::

::: solution exr:cubs-cayley-lines
L'equazione $xyz + xyw + xzw + yzw = 0$ è $xy(z + w) = -zw(x + y)$. Le nove rette dell'@ex:cubs-cayley sono contenute nella superficie: su un lato come $x = y = 0$ ogni termine è $0$, e su $x + y = z + w = 0$ tutti e due i membri sono $0$. Le altre rette si ottengono permutando le coordinate.

Sia $L$ una retta qualsiasi sulla superficie. Le coordinate sono forme lineari $x, y, z, w$ in due variabili su $L$ che generano lo spazio delle forme lineari.

*Primo caso: una coordinata è $0$ su $L$.* Diciamo $x = 0$. Allora $yzw = 0$ su $L$, quindi un'altra coordinata è $0$ e $L$ è uno spigolo.

*Secondo caso: nessuna coordinata è $0$ su $L$, ma $x + y = 0$.* Allora $xy(z + w) = 0$, quindi $z + w = 0$, e $L$ è una delle nove rette. Lo stesso vale per le altre coppie.

*Terzo caso: nessuna coordinata e nessuna somma di due coordinate è $0$ su $L$.* Allora tutti e due i membri di $xy(z + w) = -zw(x + y)$ non sono $0$, e confrontiamo i fattori lineari a meno di costanti. Supponi prima che $x$ non sia proporzionale a $z$ né a $w$. Allora $x$ è proporzionale a $x + y$, quindi $y = cx$ con una costante $c$. L'equazione diventa $cx^2(z + w) = -(1 + c)zwx$, e quindi $cx(z + w) = -(1 + c)zw$. Allora $x$ divide $zw$, una contraddizione. Così ogni coordinata è proporzionale a un'altra coordinata dell'altro membro: $x$ è proporzionale a $z$ oppure a $w$. Lo stesso ragionamento con le coppie $x, z$ e $y, w$ nei due membri mostra che $x$ è proporzionale a $y$ oppure a $w$. Con le coppie $x, w$ e $y, z$ è proporzionale a $y$ oppure a $z$. Quindi $x$ è proporzionale ad almeno due delle altre tre coordinate. Lo stesso vale per ogni coordinata. Quindi almeno tre coordinate, incluso $x$, sono proporzionali tra loro. La quarta è proporzionale a due delle altre, e quindi a tutte. Questo contraddice il fatto che generano uno spazio di dimensione $2$.

Quindi ci sono esattamente nove rette.
:::

::: solution exr:cubs-three-lines
Sia $H = \mathbb{T}_pS$. Tutte le rette di $S$ per $p$ stanno in $H$, per la parte 1 della proposizione.

Supponi che tre rette di $S$ passino per $p$. Allora le loro equazioni sono tre fattori lineari distinti di $F_H$. Poiché $F_H \ne 0$ ha grado $3$, è il prodotto di questi tre fattori a meno di una costante. Tutte e tre si annullano in $p$, quindi la molteplicità di $F_H$ in $p$ è $3$. L'insieme $S \cap H$ è l'unione delle tre rette.

Viceversa supponi che $F_H$ abbia molteplicità $3$ in $p$. Scegli le coordinate di $H$ in modo che $p = [0 : 0 : 1]$. Allora $F_H(x, y, 1)$ non ha termini di grado inferiore a $3$. Quindi $F_H$ è una forma di grado $3$ solo in $x$ e $y$. Per la @prop:pvar-line-hypersurface è prodotto di tre forme lineari in $x$ e $y$. Per la @prop:cubs-plane-sections queste non sono proporzionali tra loro. Danno tre rette diverse di $S$ per $p$.
:::

::: solution exr:cubs-multiple-root
*Parte 1.* Scegli le coordinate in modo che $l$ sia $z = w = 0$ e $p = [0 : 0 : 1 : 0]$. Questo è possibile, poiché $p \notin l$. Nella notazione dell'@eq:cubs-sorted il piano per $l$ e $p$ è $w = 0$, con $[\lambda : \mu] = [1 : 0]$. Una forma di grado $3$ è singolare in $p$ esattamente quando non ha termini con $z^3$ o $z^2$. Quindi $d$ ed $e$ non hanno termine $z^2$, e $f$ non ha termine $z^3$ né termine $z^2w$. Cioè,
$$ w \mid d , \qquad w \mid e , \qquad w^2 \mid f . $$
Quindi $\mu^2$ divide ognuno dei cinque termini $4acf$, $bde$, $-ae^2$, $-cd^2$ e $-fb^2$ di $\Delta$. Così $\Delta = 0$, oppure $[1 : 0]$ è uno zero di molteplicità almeno $2$.

*Parte 2.* Scriviamo l'equazione come $xy(z + w) + zw(x + y) = 0$ e usiamo $u = x + y$ e $v = z + w$ al posto di $y$ e $w$. Allora $xy = xu - x^2$ e $zw = zv - z^2$. Per $u = \lambda s$ e $v = \mu s$ l'equazione diventa
$$ s \, \big( \mu(\lambda xs - x^2) + \lambda(\mu zs - z^2) \big) = 0 . $$
Quindi la conica residua ha $a = -\mu$, $b = 0$, $c = -\lambda$, $d = \lambda\mu$, $e = \lambda\mu$ e $f = 0$. Questo dà
$$ \Delta = -ae^2 - cd^2 = \lambda^2\mu^3 + \lambda^3\mu^2 = \lambda^2\mu^2(\lambda + \mu) . $$
Gli zeri doppi sono i piani $\lambda = 0$, cioè $x + y = 0$, e $z + w = 0$. Ognuno di questi contiene due dei quattro punti singolari. Lo zero semplice è il piano $x + y + z + w = 0$, che non contiene nessun punto singolare.

*Parte 3.* Sia $F = x^2z + w^3$. La superficie è un cono su una curva cubica con vertice $[0 : 1 : 0 : 0]$ e contiene la retta $z = w = 0$. Il punto $[0 : 0 : 1 : 0]$ è singolare e non appartiene alla retta. Nell'@eq:cubs-sorted abbiamo $a = z$, $f = w^3$ e $b = c = d = e = 0$. Così ogni termine di $\Delta$ è $0$. Infatti ogni forma $\lambda x^2 + \mu^3s^2$ è prodotto di due forme lineari in $x$ e $s$, quindi la conica residua è formata da rette per il vertice.
:::

::: solution exr:cubs-seventy-two
Per la @prop:cubs-meeting questi insiemi sono sestuple.

- $\{a_1, \dots, a_6\}$, con sei rette $a_i$.
- $\{b_1, \dots, b_6\}$, senza nessuna retta $a_i$.
- $\{a_i, b_i, c_{jm} : m \ne i, j\}$ per due numeri $i \ne j$, per esempio $\{a_1, b_1, c_{23}, c_{24}, c_{25}, c_{26}\}$. Sono $30$ sestuple con una retta $a_i$. Infatti $a_i$ e $b_i$ sono sghembe rispetto a $c_{jm}$, perché $i \notin \{j, m\}$. Le rette $c_{jm}$ condividono il numero $j$.
- $\{a_i, a_j, a_m, c_{np}, c_{nq}, c_{pq}\}$, dove $\{i, j, m\}$ e $\{n, p, q\}$ sono le due parti di $\{1, \dots, 6\}$. Sono $20$ sestuple con tre rette $a_i$.
- $\{b_i, b_j, b_m, c_{np}, c_{nq}, c_{pq}\}$ allo stesso modo. Sono $20$ sestuple senza nessuna retta $a_i$.

La somma è $1 + 1 + 30 + 20 + 20 = 72$. Per il @thm:cubs-group queste sono tutte. Quindi una sestupla ha sei rette $a_i$, $20$ ne hanno tre, $30$ ne hanno una e $21$ non ne hanno nessuna.

Ognuna di queste determina la sua bisestupla. Le troviamo con la @prop:cubs-meeting.

- Le righe $a_1, \dots, a_6$ e $b_1, \dots, b_6$ danno $1$ bisestupla.
- Per $i \ne j$ siano $m, n, p, q$ gli altri numeri. Le righe
$$ \begin{array}{cccccc} a_i & b_i & c_{jm} & c_{jn} & c_{jp} & c_{jq} \\ a_j & b_j & c_{im} & c_{in} & c_{ip} & c_{iq} \end{array} $$
formano una bisestupla. Lo scambio tra $i$ e $j$ scambia le righe, quindi queste sono $30/2 = 15$.
- Per ognuna delle $20$ parti $\{i, j, m\}$ le righe
$$ \begin{array}{cccccc} a_i & a_j & a_m & c_{np} & c_{nq} & c_{pq} \\ c_{jm} & c_{im} & c_{ij} & b_q & b_p & b_n \end{array} $$
formano una bisestupla.

La somma è $1 + 15 + 20 = 36$.
:::

::: solution exr:cubs-four-parameters
*Parte 1.* Un'applicazione proiettiva $T$ con $T(S) = S$ permuta le $27$ rette. Esiste solo un numero finito di permutazioni. Quindi basta mostrare che $T$ è l'identità se $T$ manda ognuna delle $27$ rette in se stessa.

Siano $l = b_2$ e $m = b_1$ le rette sghembe, con equazioni $z = w = 0$ e $x = y = 0$. Le cinque trasversali di $l$ e $m$ stanno su piani tritangenti diversi per $l$, come si vede nella dimostrazione della @prop:cubs-transversals. Quindi incontrano $l$ in cinque punti distinti per la parte 3 del @thm:cubs-five-planes. L'applicazione $T$ fissa questi punti e quindi fissa tutti i punti di $l$. Lo stesso vale per $m$. Quindi $T$ è rappresentata da una matrice diagonale con elementi $\alpha, \alpha, \beta, \beta$.

La retta $c_{12}$ è una delle trasversali e incontra anche $c_{34}$. La retta $c_{34}$ non incontra né $b_1$ né $b_2$. Quindi il punto comune di $c_{12}$ e $c_{34}$ è un punto $[v + v']$ con $v \ne 0$ su $l$ e $v' \ne 0$ su $m$. L'applicazione $T$ lo fissa, quindi $\alpha = \beta$. Quindi $T$ è l'identità.

*Parte 2.* Le applicazioni proiettive sono i punti $[A]$ dell'insieme aperto $\det A \ne 0$ in $\mathbb{P}^{15}$. Questa è una varietà irriducibile di dimensione $15$. La superficie $S = V(F)$ viene mandata nella superficie di equazione $F(A^*v) = 0$, dove $A^*$ è la matrice aggiunta, un multiplo di $A^{-1}$ a coefficienti polinomiali. Abbiamo quindi un morfismo da questa varietà a $\mathbb{P}^{19}$. Sia $Y$ la chiusura della sua immagine. È irriducibile. Due applicazioni hanno la stessa immagine esattamente quando differiscono per un'applicazione che manda $S$ in sé. Per la parte 1 ogni fibra è finita. Quindi il @thm:vdim-fibres dà $\dim Y = 15$.

*Parte 3.* Sei punti del piano dipendono da $6 \cdot 2 = 12$ parametri. Un'applicazione proiettiva del piano dipende da $8$ parametri. Non cambia la superficie a meno di applicazioni proiettive di $\mathbb{P}^3$, perché cambia solo le coordinate delle cubiche. Per la @prop:pvar-frames possiamo portare i primi quattro punti in $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[0 : 0 : 1]$ e $[1 : 1 : 1]$. Allora solo le $4 = 12 - 8$ coordinate di $p_5$ e $p_6$ sono libere. A meno di applicazioni proiettive di $\mathbb{P}^3$, una superficie viene solo da un numero finito di queste coppie $p_5, p_6$. Infatti esistono $51840$ sestuple ordinate, e ognuna determina i punti a meno di un'applicazione proiettiva del piano. Quindi i parametri non sono superflui e il numero è di nuovo $4$.
:::

::: solution exr:cubs-fermat-group
Una moltiplicazione delle quattro coordinate per radici cubiche di $1$ non cambia $x^3 + y^3 + z^3 + w^3$, e una permutazione non lo cambia nemmeno. Ci sono $3^4$ moltiplicazioni, e due di queste sono la stessa applicazione proiettiva esattamente quando differiscono per un fattore comune. Quindi si ottengono $27$ applicazioni proiettive, e queste formano un gruppo $D$. Le permutazioni danno $24$ applicazioni. Ogni permutazione $\sigma$ soddisfa $\sigma D\sigma^{-1} = D$, e solo l'identità è una permutazione che sta in $D$. Quindi i prodotti formano un gruppo con $27 \cdot 24 = 648$ elementi.

La retta $x + \omega y = z + \omega'w = 0$ si ottiene da $x + y = z + w = 0$ moltiplicando $y$ e $w$ per radici cubiche di $1$. Le permutazioni portano ogni accoppiamento delle coordinate in ogni altro. Così il gruppo porta ogni retta in ogni altra delle $27$ rette.

Il gruppo agisce sull'insieme delle rette e tutte le rette formano un'unica orbita. Quindi gli elementi che fissano una retta data formano un sottogruppo con $648/27 = 24$ elementi.
:::

::: solution exr:cubs-real-lines
*Parte 1.* Le rette che non sono reali formano coppie, quindi il loro numero è pari. Poiché $27$ è dispari, esiste una retta reale. Una retta che coincide con la sua retta coniugata ha equazioni reali.

*Parte 2.* Un piano reale le cui altre due rette non sono scambiate contiene due rette reali, e ci sono $5 - 2t - n$ di questi piani. Le due rette diverse da $l$ negli altri piani non sono reali. Quindi $2(5 - 2t - n)$ rette reali incontrano $l$.

*Parte 3.* Per il @thm:cubs-group le simmetrie portano ogni retta in ogni altra, quindi possiamo prendere $l = a_6$. I cinque piani $H_j$ per $a_6$ contengono le rette $b_j$ e $c_{j6}$ per $j \le 5$. Per una retta $m$ che non incontra $a_6$ sia $J(m)$ l'insieme dei numeri $j \le 5$ tali che $m$ incontra $c_{j6}$. Incontra $b_j$ per gli altri $j$. Per la @prop:cubs-meeting abbiamo
$$ J(a_i) = \{i\} , \qquad J(c_{ij}) = \{1, \dots, 5\} \setminus \{i, j\} , \qquad J(b_6) = \{1, \dots, 5\} . $$
Quindi gli insiemi $J(m)$ sono i $5 + 10 + 1 = 16$ sottoinsiemi di $\{1, \dots, 5\}$ con un numero dispari di elementi, ognuno una sola volta. Due sottoinsiemi dispari differiscono in un numero pari di posti. Tutti i sottoinsiemi che differiscono da un dato sottoinsieme dispari in un numero pari di posti sono dispari, quindi compaiono tutti.

*Parte 4.* Chiamiamo le altre rette $l_i, l_i'$ nei piani $H_i$ in modo che $\tau$ mandi $l_i$ in $l_j$ e $l_i'$ in $l_j'$ quando scambia $H_i$ e $H_j$. Questo è possibile, poiché $\tau^2 = 1$. Una retta $m$ che non incontra $l$ determina l'insieme degli $i$ tali che $m$ incontra $l_i'$. Per la parte 3 i $16$ insiemi hanno tutti un numero pari di elementi, oppure tutti un numero dispari. L'applicazione $\tau$ cambia la scelta negli $n$ piani le cui rette sono scambiate, e inoltre permuta solo i piani. Manda i $16$ insiemi gli uni negli altri, quindi $n$ è pari.

Una retta $m$ è reale esattamente quando il suo insieme non cambia. Questo non accade mai se $n > 0$. Sia $n = 0$. Allora l'insieme di una retta reale contiene tutti e due o nessuno di due piani scambiati tra loro, ed è libero sui $5 - 2t \ge 1$ piani reali. Questi sono $2^t \cdot 2^{5 - 2t} = 2^{5 - t}$ insiemi. Poiché almeno un piano è libero, metà di questi ha la parità giusta. Quindi il numero delle rette reali è
$$ 1 + 2(5 - 2t) + 2^{4 - t} \quad \text{per } n = 0 , \qquad 1 + 2(5 - 2t - n) \quad \text{per } n > 0 . $$
Per $n = 0$ e $t = 0, 1, 2$ ottieni $27$, $15$, $7$. Per $n = 2$ e $t = 0, 1$ ottieni $7$ e $3$. Per $n = 4$ e $t = 0$ ottieni $3$. Nessun altro valore è possibile, poiché $2t + n \le 5$ e $n$ è pari.
:::

::: solution exr:cubs-monodromy
*Parte 1.* La dimostrazione del @thm:cubs-six-points dà per ogni scelta di due rette sghembe, di una loro trasversale e di un ordine delle altre quattro un'applicazione $S \to \mathbb{P}^2$ e una sestupla ordinata $(a_1, \dots, a_6)$. La scelta si può ricostruire a partire dalla sestupla: le due rette sghembe sono $b_2$ e $b_1$, la trasversale è $c_{12}$, e le altre quattro sono $a_3, \dots, a_6$. Quindi le $27 \cdot 16 \cdot 5 \cdot 24 = 51840$ scelte danno sestuple ordinate diverse. Per il @thm:cubs-group esistono solo $51840$ sestuple ordinate, quindi si ottengono tutte.

*Parte 2.* Le cubiche per i sei punti sono le soluzioni di sei equazioni lineari in dieci coefficienti. Per punti in $V$ queste equazioni hanno rango $6$ per il @lem:cubs-dimension. Sia $V'$ il sottoinsieme aperto di $V$ in cui un minore dato di ordine $6$ e una data coordinata di ogni punto non sono $0$. Poni queste sei coordinate uguali a $1$. A questo punto la regola di Cramer dà una base delle soluzioni. Dopo la moltiplicazione per il minore, i suoi coefficienti sono polinomi nelle coordinate dei punti. Le matrici in $\mathrm{GL}_4(k)$ trasformano questa base in tutte le basi dello spazio. Così le coppie in $V' \times \mathrm{GL}_4(k)$ danno tutte le superfici che vengono da punti di $V'$, in tutte le coordinate, con le loro sestuple ordinate. Per la parte 1 le immagini degli insiemi $V' \times \mathrm{GL}_4(k)$ ricoprono $M$. Ogni $V'$ è un sottoinsieme aperto di $(\mathbb{P}^2)^6$, quindi è irriducibile, e il prodotto con l'insieme aperto $\mathrm{GL}_4(k)$ di $\mathbb{A}^{16}$ è irriducibile anche lui. Due insiemi non vuoti $V'$ qualsiasi hanno un punto comune, perché $V$ è irriducibile.

*Parte 3.* Sia $U$ l'insieme delle superfici cubiche complesse lisce. Mostriamo prima che le $27$ rette si muovono in modo continuo con la superficie.

Supponi che superfici lisce $S_n$ convergano a una superficie liscia $S$. Le rette di $\mathbb{P}^3$ formano la varietà proiettiva $\mathrm{Gr}(2, 4)$, che è compatta. Quindi esiste una sottosuccessione per cui le $27$ rette di $S_n$ convergono, e i limiti sono rette di $S$. Mostriamo che i limiti sono distinti. Supponi che due rette $l_n \ne l_n'$ di $S_n$ abbiano lo stesso limite $l$. Passiamo a una sottosuccessione per cui $l_n$ e $l_n'$ si incontrano sempre oppure sono sempre sghembe.

- *Si incontrano.* Allora un limite dei loro piani taglia $S$ in una cubica che contiene $l$ due volte, contro la @prop:cubs-plane-sections.
- *Sono sghembe.* Per la @prop:cubs-transversals esiste una retta $m_n$ di $S_n$ che le incontra tutte e due. Lungo una sottosuccessione ha un limite $m$, e $m \ne l$ per il primo caso. Il piano per $m_n$ e $l_n$ e il piano per $m_n$ e $l_n'$ sono diversi, e tutti e due convergono al piano per $m$ e $l$. Quindi la forma $\Delta$ per la retta $m$ di $S$ è $0$ oppure ha uno zero multiplo, contro il @thm:cubs-five-planes.

Quindi i limiti sono tutte le $27$ rette di $S$. Così le rette si muovono in modo continuo con la superficie e, vicino a una superficie data, si possono chiamare per nome senza conflitti.

Quindi $M \to U$ è un rivestimento le cui fibre sono gli insiemi delle $51840$ sestuple ordinate. Le rette $b_j$ e $c_{ij}$ sono generate dalle immagini di due punti delle coniche e delle rette del @thm:cubs-six-points. Quindi dipendono continuamente dai punti e dalla base, e lo stesso vale per le rette $a_i$, poiché $a_i$ è la terza retta nel piano di $b_j$ e $c_{ij}$. Quindi le applicazioni $V' \times \mathrm{GL}_4(\mathbb{C}) \to M$ della parte 2 sono continue. Per il fatto nell'esercizio, gli insiemi $V' \times \mathrm{GL}_4(\mathbb{C})$ sono connessi, e lo sono anche le loro immagini. Due immagini qualsiasi hanno un punto in comune, quindi $M$ è connesso. Un rivestimento connesso di un insieme aperto di uno spazio proiettivo è connesso per archi.

Sia $\sigma$ una simmetria delle rette di $S$. Un cammino in $M$ unisce $(S; a_1, \dots, a_6)$ a $(S; \sigma(a_1), \dots, \sigma(a_6))$. La sua immagine in $U$ è un cammino chiuso. Le rette che si incontrano restano rette che si incontrano lungo il cammino, quindi il cammino determina una simmetria. Questa simmetria e $\sigma$ coincidono su $a_1, \dots, a_6$. Per la parte 2 del @thm:cubs-group sono uguali.
:::

::: solution exr:cubs-random
Supponi che $F$ non sia liscia. Allora esiste un punto $p$ sulla chiusura algebrica dove le quattro derivate sono $0$. Tutti i prodotti con le derivate sono $0$ in $p$. Ma qualche potenza $x_i^5$ non è $0$ in $p$, quindi i prodotti non generano le forme di grado $5$. Questo spazio ha dimensione $\binom{8}{3} = 56$. Le quattro derivate e i $20$ monomi di grado $3$ danno $80$ prodotti, e calcoliamo il rango di una matrice con $80$ righe e $56$ colonne su $\mathbb{F}_7$. Il rango è lo stesso sulla chiusura algebrica. Vale anche il viceversa, per un teorema di Macaulay, ma qui non ci serve.

Il programma sceglie casualmente i $20$ coefficienti. In un'esecuzione con un seme fisso $221$ forme non hanno superato il test prima che $1000$ forme lo superassero. Il numero delle rette di queste $1000$ superfici era il seguente.

| Rette | $0$ | $1$ | $2$ | $3$ | $5$ | $7$ | $9$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Superfici | $447$ | $318$ | $109$ | $87$ | $35$ | $1$ | $3$ |

La media vale $1006/1000 \approx 1$. È quello che ci si aspetta. L'applicazione $c \mapsto c^7$ dà una simmetria delle $27$ rette, e le rette che fissa sono le rette su $\mathbb{F}_7$. Se tutte le simmetrie compaiono con la stessa frequenza, il numero medio di rette fisse è $1$, perché il gruppo è transitivo sulle rette (lemma di Burnside). I numeri $15$ e $27$ compaiono anche, ma solo per poche delle $51840$ simmetrie: l'identità fissa $27$ rette e le $36$ simmetrie come $s$ ne fissano $15$.
:::

::: solution exr:cubs-lean
```lean
import Mathlib.Tactic.LinearCombination
import Mathlib.Algebra.Field.Basic

example {K : Type*} [Field K] (ζ η y w : K) (h : ζ ^ 3 = 1) (h' : η ^ 3 = 1) :
    (-(ζ * y)) ^ 3 + y ^ 3 + (-(η * w)) ^ 3 + w ^ 3 = 0 := by
  linear_combination (-y ^ 3) * h + (-w ^ 3) * h'
```

Il primo membro è $-y^3(\zeta^3 - 1) - w^3(\eta^3 - 1)$, ed è proprio quello che dice l'ultima riga. La dimostrazione non richiede nessuna ipotesi sulla caratteristica.
:::
