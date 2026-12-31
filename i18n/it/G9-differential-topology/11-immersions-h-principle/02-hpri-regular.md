---
title: Omotopia regolare
source: content/G9-differential-topology/11-immersions-h-principle/02-hpri-regular.md
source_hash: "6c2d32d1"
translator: agent
reviewed_by: ""
---

Quali immersioni si possono deformare l'una nell'altra? Per le curve chiuse nel piano un intero dà la risposta, e per le curve chiuse nello spazio non c'è nessuna ostruzione.

## Due definizioni

In questo capitolo $M$ è una varietà di dimensione $m$ e $N$ è una varietà di dimensione $n$, tutte e due senza bordo.

::: definition def:hpri-regular-homotopy (Omotopia regolare) {lean="none: Mathlib has immersions of manifolds, but no homotopies through immersions"}
Siano $f_0, f_1 \colon M \to N$ immersioni. Un'**omotopia regolare** da $f_0$ a $f_1$ è un'[[smooth-homotopy|omotopia liscia]] $H \colon M \times \mathbb{R} \to N$ da $f_0$ a $f_1$ tale che $H_t$ sia un'immersione per ogni $t \in [0, 1]$. Le immersioni $f_0$ e $f_1$ sono allora *regolarmente omotope*.
:::

Come per le omotopie lisce, contano solo gli istanti in $[0, 1]$. Con il passo $h$ dell'@eq:pou-step sostituiamo $H_t$ con $H_{h(3t - 1)}$. La nuova omotopia è costante per $t \leq 1/3$ e per $t \geq 2/3$. Così due omotopie regolari si possono incollare in una sola, ed essere regolarmente omotope è una relazione di equivalenza.

Il differenziale di un'immersione è un [[bundle-homomorphism|omomorfismo di fibrati]] $TM \to TN$ iniettivo su ogni fibra. Ora dimentichiamo che si tratta di un differenziale.

::: definition def:hpri-formal-immersion (Immersione formale) {lean="none: Mathlib has no type of the injective bundle maps between two tangent bundles"}
Un'**immersione formale** di $M$ in $N$ è una coppia $(f, A)$ data da un'applicazione liscia $f \colon M \to N$ e da un omomorfismo liscio di fibrati $A \colon TM \to TN$ su $f$ le cui applicazioni $A_x \colon T_xM \to T_{f(x)}N$ sono tutte iniettive. È *olonoma* se $A = df$.

Un'**omotopia** di immersioni formali è una famiglia $(f_t, A_t)$, $0 \leq t \leq 1$, di immersioni formali che dipende in modo liscio da $(x, t)$.
:::

Le immersioni formali olonome sono le immersioni. Un'omotopia regolare $H$ dà l'omotopia $(H_t, dH_t)$ di immersioni formali. Il viceversa è l'oggetto di questo capitolo: un'omotopia di immersioni formali da $df_0$ a $df_1$ dà un'omotopia regolare? La domanda ha senso solo per $m \leq n$, poiché per $m > n$ non esiste un'applicazione lineare iniettiva $T_xM \to T_yN$. La @fig:hpri-formal mostra un'immersione formale che non è olonoma. Il @lem:hpri-smoothing mostrerà che non fa differenza se le omotopie sono solo continue.

::: figure fig:hpri-formal {fig=g9-hpri-formal width=1.0}
Un'immersione formale di una superficie nello spazio. (a) I piani $A_x(T_xM)$ sono i piani tangenti alla superficie: la coppia è olonoma. (b) La stessa applicazione con un altro campo di piani. Ogni piano è ruotato fuori dal piano tangente, ma l'applicazione $T_xM \to \mathbb{R}^3$ è ancora iniettiva.
:::

## Il numero di rotazione

Scrivi un punto del piano come numero complesso e prendi $S^1 = \mathbb{R}/\mathbb{Z}$. Così una curva chiusa regolare è un'immersione $S^1 \to \mathbb{C}$, oppure una funzione liscia $c \colon \mathbb{R} \to \mathbb{C}$ con $c(s + 1) = c(s)$ e $c'(s) \neq 0$. Il suo *laccio tangente* è $c'/|c'| \colon S^1 \to S^1$.

Per il sollevamento di cammini (@prop:fgrp-path-lifting) esiste una funzione continua $u \colon \mathbb{R} \to \mathbb{R}$ tale che
$$ c'(s) = |c'(s)| \, e^{i u(s)} . $$ {#eq:hpri-angle}
La funzione $u$ è liscia, poiché $u \mapsto e^{iu}$ è un diffeomorfismo locale sulla circonferenza. È unica a meno di una costante in $2\pi\mathbb{Z}$. La chiamiamo un *angolo* di $c$.

::: definition def:hpri-turning (Numero di rotazione) {lean="none: Mathlib has no degree of a loop in the circle and no turning number"}
Il *numero di rotazione* di una curva chiusa regolare $c$ è il [[loop-degree|grado]] del suo laccio tangente. È l'intero
$$ \operatorname{tn}(c) = \frac{u(1) - u(0)}{2\pi} $$ {#eq:hpri-turning}
per un angolo $u$ di $c$.
:::

::: proposition prop:hpri-turning (Proprietà del numero di rotazione) {lean="none: Mathlib has no turning number"}
Sia $c$ una curva chiusa regolare con un angolo $u$.

1. $u(s + 1) - u(s) = 2\pi \operatorname{tn}(c)$ per ogni $s$. Quindi $\operatorname{tn}(c)$ non dipende dal punto base.
2. Per la curva $\bar{c}(s) = c(-s)$ e per l'immagine speculare $c^*$ di $c$ rispetto a una retta, $\operatorname{tn}(\bar{c}) = \operatorname{tn}(c^*) = -\operatorname{tn}(c)$.
3. Curve regolarmente omotope hanno lo stesso numero di rotazione.
:::

::: proof
1. Poiché $c'$ ha periodo $1$, la funzione continua $u(s + 1) - u(s)$ assume valori in $2\pi\mathbb{Z}$. Quindi è costante, e in $s = 0$ vale $2\pi \operatorname{tn}(c)$. Un altro angolo differisce da $u$ per una costante, che si annulla.

2. Si ha $\bar{c}'(s) = -c'(-s)$, quindi $u(-s) + \pi$ è un angolo di $\bar{c}$. Varia di $u(-1) - u(0) = -2\pi \operatorname{tn}(c)$. La riflessione rispetto a una retta ha la forma $z \mapsto a \bar{z} + b$ con $a = e^{i\alpha}$. Quindi $\alpha - u$ è un angolo di $c^*$.

3. Per un'omotopia regolare $c_t$ l'applicazione $(s, t) \mapsto c_t'(s) / |c_t'(s)|$ è un'omotopia di lacci nella circonferenza. Quindi il grado è costante (@lem:fgrp-degree-homotopy).
:::

::: example ex:hpri-turning (Numeri di rotazione)
Per $k \neq 0$ la curva $e^{2\pi i k s}$ percorre la circonferenza $|k|$ volte, in verso negativo se $k < 0$. La sua derivata è $2\pi i k \, e^{2\pi i k s}$, quindi il suo numero di rotazione è $k$. In particolare, la circonferenza e la circonferenza con il verso opposto hanno numeri di rotazione $1$ e $-1$. Per la @prop:hpri-turning nessuna omotopia regolare nel piano trasforma la circonferenza nel suo opposto.

La figura a otto $c(s) = \bigl( \sin 2\pi s, \sin 4\pi s \bigr)$ ha $c'(s) = 2\pi (\cos 2\pi s, 2\cos 4\pi s)$. Se $\cos 2\pi s = 0$, allora $\cos 4\pi s = -1$, quindi $c$ è regolare. Inoltre $c'(-s) = c'(s)$. Quindi $u(-s) - u(s)$ è costante, e vale $0$ in $s = 0$. Questo dà $u(1/2) = u(-1/2)$, e il numero di rotazione è $0$. La @fig:hpri-turning mostra curve con quattro numeri di rotazione diversi.
:::

::: figure fig:hpri-turning {fig=g9-hpri-turning width=1.0}
Quattro curve chiuse regolari con alcune delle loro direzioni tangenti, e sotto ogni curva il suo laccio tangente come angolo $u / 2\pi$. (a) La figura a otto ha numero di rotazione $0$. (b) Un ovale ha numero di rotazione $1$. (c) Una curva con un piccolo laccio interno ha numero di rotazione $2$. (d) Una circonferenza con verso negativo ha numero di rotazione $-1$.
:::

## Curve nel piano

::: theorem thm:hpri-whitney-graustein (Teorema di Whitney-Graustein) {lean="none: Mathlib has no turning number and no regular homotopy"}
Due curve chiuse regolari nel piano sono regolarmente omotope se e solo se hanno lo stesso numero di rotazione.
:::

Per ogni intero $k$ esiste una curva con numero di rotazione $k$, per l'@ex:hpri-turning. Quindi il *teorema di Whitney-Graustein* afferma che le classi di curve chiuse regolari corrispondono agli interi.

::: proof
*Piano.* Un verso è la @prop:hpri-turning. Per l'altro, portiamo tutte e due le curve a una forma normale. Poi uniamo i due *angoli* con un segmento e troviamo le curve per integrazione. L'integrale di una funzione periodica non è periodico a meno che la media non sia $0$, quindi sottraiamo la media. Dobbiamo dimostrare che questo non rende la derivata $0$.

*Forma normale.* Sia $c$ regolare con lunghezza $L$ e numero di rotazione $k$. Le omotopie seguenti sono regolari.

- Moltiplica $c$ per i numeri da $1$ a $1/L$. Ora la lunghezza è $1$.
- Sia $\sigma(s) = \int_0^s |c'|$. Questo è un diffeomorfismo di $\mathbb{R}$ con $\sigma(s + 1) = \sigma(s) + 1$. Le funzioni $\varphi_r(s) = (1 - r) s + r \sigma^{-1}(s)$ hanno derivate positive e $\varphi_r(s + 1) = \varphi_r(s) + 1$. Quindi $c \circ \varphi_r$, $0 \leq r \leq 1$, è un'omotopia regolare da $c$ a una curva con $|c'| = 1$.
- Cambia il punto base: $c(s + rb)$ per $0 \leq r \leq 1$ e un numero fisso $b$. Poi ruota $c$ e traslala.

Con le ultime due mosse possiamo supporre che $c(0) = 0$ e $c'(s) = e^{iu(s)}$ con $u(0) = 0$. Se $k = 0$, l'angolo $u$ ha periodo $1$. In questo caso scegli il nuovo punto base come un punto dove $u$ raggiunge il massimo. Dopo la rotazione $u(0) = 0$ e $u \leq 0$.

*L'omotopia.* Siano $c_0$ e $c_1$ in forma normale con lo stesso numero di rotazione $k$ e gli angoli $u_0$ e $u_1$. Per $0 \leq r \leq 1$ poni
$$ u_r = (1 - r) u_0 + r u_1, \qquad m_r = \int_0^1 e^{i u_r(s)} \, ds, \qquad c_r(s) = \int_0^s \bigl( e^{i u_r(\sigma)} - m_r \bigr) \, d\sigma . $$ {#eq:hpri-wg}
Poiché $u_r(s + 1) = u_r(s) + 2\pi k$, la funzione $e^{iu_r}$ ha periodo $1$. La funzione integranda ha periodo $1$ e media $0$, quindi $c_r$ ha periodo $1$. È liscia in $(r, s)$. Per $r = 0$ si ha $m_0 = \int_0^1 c_0' = 0$, quindi l'@eq:hpri-wg restituisce $c_0$, e nello stesso modo $c_1$.

*La funzione $u_r$ non è costante.* Per $k \neq 0$ questo segue da $u_r(1) - u_r(0) = 2\pi k$. Sia $k = 0$ e supponi che $u_r$ sia costante. Allora $u_r = u_r(0) = 0$. Sia $(1 - r) u_0$ sia $r u_1$ sono $\leq 0$, quindi tutti e due sono $0$. Almeno uno tra i numeri $1 - r$ e $r$ non è $0$, quindi $u_0 = 0$ oppure $u_1 = 0$ ovunque. La curva con questo angolo è $c_i(s) = s$, che non è chiusa. Questa è una contraddizione.

*La curva $c_r$ è regolare.* Mostriamo $|m_r| < 1$. Allora $c_r'(s) = e^{iu_r(s)} - m_r \neq 0$. Scrivi $m_r = |m_r| e^{i\alpha}$. Allora
$$ |m_r| = \int_0^1 \operatorname{Re} \bigl( e^{i(u_r(s) - \alpha)} \bigr) \, ds = \int_0^1 \cos \bigl( u_r(s) - \alpha \bigr) \, ds . $$
La funzione integranda è continua ed è al più $1$. Non è $1$ ovunque, altrimenti $u_r$ avrebbe tutti i suoi valori in $\alpha + 2\pi\mathbb{Z}$ e sarebbe costante. Quindi l'integrale è minore di $1$.
:::

Per $k = 0$ la scelta del punto base conta. Senza di essa, $u_1 = -u_0$ è possibile, e allora $u_{1/2} = 0$ e $c_{1/2}' = 0$.

## Curve nello spazio

Per una curva chiusa regolare $c$ in $\mathbb{R}^3$ il laccio tangente sta nella sfera $S^2$. Un laccio in $S^2$ non ha grado, quindi non ci aspettiamo ostruzioni.

::: proposition prop:hpri-space-curves (Curve chiuse nello spazio) {lean="none: Mathlib has no regular homotopy"}
Due qualsiasi curve chiuse regolari in $\mathbb{R}^3$ sono regolarmente omotope.
:::

::: proof
Come nella dimostrazione precedente possiamo supporre $|c_i'| = 1$ e $c_i(0) = \mathbf{0}$ per $i = 0, 1$. I lacci tangenti $T_i = c_i' \colon S^1 \to S^2$ hanno media $\int_0^1 T_i = \mathbf{0}$. Quindi non sono costanti.

*Un cammino di lacci non costanti.* Ogni punto di $S^1$ è un punto critico di $T_i$. Quindi tutte e due le immagini hanno misura nulla in $S^2$ per il teorema di Sard (@thm:pou-sard), ed esiste un punto $q$ fuori da tutte e due. La proiezione stereografica da $q$ è un diffeomorfismo $\psi \colon S^2 \setminus \{q\} \to \mathbb{R}^2$. Siano $a_i = \psi \circ T_i$. Per $j = 1, 2, 3$ poni $e_j(s) = (\cos 2\pi j s, 0)$. Supponi che uno dei lacci $(1 - r) a_i + r e_j$ sia costante. Allora $r \neq 0$, e $e_j' = \mu a_i'$ con un numero $\mu \neq 0$. Due delle funzioni $e_1', e_2', e_3'$ non sono mai proporzionali, quindi per ogni $i$ questo accade per al più un $j$. Esiste quindi un $j$ per cui questo non accade né per $a_0$ né per $a_1$. Percorriamo i segmenti da $a_0$ a $e_j$ e da $e_j$ a $a_1$, e incolliamo i due pezzi in modo liscio in $e_j$ con il passo $h$. Con $\psi^{-1}$ questo dà una famiglia liscia $T_r$, $0 \leq r \leq 1$, di lacci in $S^2$ che parte da $T_0$, arriva a $T_1$ e non contiene nessun laccio costante.

*Integrazione.* Sia $m_r = \int_0^1 T_r$ e $c_r(s) = \int_0^s (T_r - m_r)$. Come prima $c_r$ ha periodo $1$. Se $m_r \neq \mathbf{0}$, allora $|m_r|$ è la media della funzione $\langle T_r(s), m_r / |m_r| \rangle$. È al più $1$, e non è $1$ ovunque, poiché $T_r$ non è costante. Quindi $|m_r| < 1$ e $c_r' = T_r - m_r \neq \mathbf{0}$. Poiché $m_0 = m_1 = \mathbf{0}$, la famiglia unisce le due curve date.
:::

## Curve sulla sfera

Sulla sfera il disegno piano inganna. C'è più spazio, poiché una curva può girare dietro. Ma c'è anche qualcosa di nuovo da contare.

::: example ex:hpri-sphere-curves (Le due orientazioni di una circonferenza sulla sfera)
I paralleli
$$ c_h(s) = \bigl( \sqrt{1 - h^2} \cos 2\pi s, \ \sqrt{1 - h^2} \sin 2\pi s, \ h \bigr), \qquad -1 < h < 1, $$
sono curve regolari su $S^2$. Fai variare $h$ da $1/2$ a $-1/2$, passando per l'equatore. Poi ruota la sfera di un angolo $\pi$ attorno al primo asse. Questa applicazione manda $(x, y, z)$ in $(x, -y, -z)$. Il risultato finale è $c_{1/2}(-s)$. Quindi sulla sfera la circonferenza e la circonferenza con il verso opposto sono regolarmente omotope. Nel piano non lo sono.

*Un invariante.* Per una curva chiusa regolare $c$ su $S^2$ poni $v = c'/|c'|$, e sia $\Phi_c(s) \in SO(3)$ la matrice con colonne $c(s)$, $v(s)$ e $c(s) \times v(s)$. Questo è un laccio in $SO(3)$. Il rivestimento $\rho \colon S^3 \to SO(3)$ del @thm:lgp-su2-so3 manda $q$ e $-q$ nella stessa rotazione. Solleva $\Phi_c$ a un cammino $\tilde{\Phi}$ in $S^3$ (@lem:lgp-lifting). Allora $\tilde{\Phi}(1) = \varepsilon(c) \tilde{\Phi}(0)$ con un segno $\varepsilon(c) = \pm 1$. L'altro sollevamento è $-\tilde{\Phi}$, e ha lo stesso segno. Per un'omotopia regolare $c_t$ le matrici $\Phi_{c_t}(s)$ dipendono continuamente da $(s, t)$. Si sollevano a un'applicazione continua sul quadrato, quindi il segno non può cambiare.

*Il valore per una curva che viene dal piano.* Sia $\psi \colon \mathbb{R}^2 \to S^2 \setminus \{q\}$ l'inversa di una proiezione stereografica. Sia $c$ una curva chiusa regolare nel piano con un angolo $u$ e numero di rotazione $k$. Mostriamo $\varepsilon(\psi \circ c) = (-1)^k$. Le curve $\psi(tc)$ con $0 < t \leq 1$ sono regolari. Il loro versore tangente è $v_t = d\psi_{tc}(c') / |d\psi_{tc}(c')|$, e questa formula ha senso anche per $t = 0$. Quindi i lacci $\Phi_{\psi(tc)}$ si prolungano continuamente a $t = 0$. Il limite ha prima colonna $x_0 = \psi(\mathbf{0})$. La seconda colonna è $d\psi_{\mathbf{0}}(e^{iu(s)})$ diviso per la sua lunghezza. Poiché $\psi$ conserva gli angoli, questo vettore è un versore fisso ruotato attorno a $x_0$ dell'angolo $u(s)$ o $-u(s)$. Quindi il laccio limite è $R(x_0, \pm u(s)) \, \Phi$ con una matrice fissa $\Phi$. Per la parte 2 del @thm:lgp-su2-so3 si solleva a
$$ \bigl( \cos \tfrac{u(s)}{2} \pm \sin \tfrac{u(s)}{2} \, x_0 \bigr) \, q_0 . $$
Da $s = 0$ a $s = 1$ il numero $u/2$ cresce di $k\pi$, quindi il fattore cambia segno $k$ volte. Questo dà $(-1)^k$.

*La figura a otto.* Sulla sfera la circonferenza ha segno $-1$, e la figura a otto ha segno $+1$. Quindi non sono regolarmente omotope, nemmeno sulla sfera. L'@exr:hpri-sphere-two-classes mostra che questo segno è l'unico invariante.
:::

::: check chk:hpri-regular
1. Qual è il numero di rotazione della curva $c(s) = e^{2\pi i s} + \frac{1}{4} e^{6 \pi i s}$? Mostra prima che $c$ è regolare.
2. Nella dimostrazione del @thm:hpri-whitney-graustein sia $c_0$ la circonferenza e $c_1$ la stessa circonferenza con un altro punto base. Qual è $c_r$ in forma normale?
3. Dove la dimostrazione della @prop:hpri-space-curves non funziona per le curve nel piano?
:::
