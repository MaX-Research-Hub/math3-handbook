---
title: Una coppia che si cancella
source: content/G9-differential-topology/09-h-cobordism-theorem/03-hcob-first.md
source_hash: "79b03362"
translator: agent
reviewed_by: ""
---

Una conca e un passo accanto possono sparire insieme. Riempi la conca di sabbia fino al passo, e il terreno torna a essere un piano inclinato. Per i manici questo è l'unico modo in cui rimuoviamo qualcosa in questo capitolo.

::: example ex:hcob-birth (Due punti critici che si incontrano)
Per un numero reale $t$ sia $u_t(x) = x^3 - 3tx$. Allora $u_t'(x) = 3(x^2 - t)$.

- Per $t = 1$ c'è un massimo locale in $x = -1$ di valore $2$ e un minimo locale in $x = 1$ di valore $-2$.
- Per $t = 0$ tutti e due si sono incontrati in $x = 0$. Questo punto critico è degenere.
- Per $t = -1$ si ha $u_t' \geq 3$, e non c'è alcun punto critico.

Ora aggiungi un quadrato: $f_t(x, y) = x^3 - 3tx + y^2$ su $\mathbb{R}^2$. Per $t = 1$ il punto $(1, 0)$ ha indice $0$ e $(-1, 0)$ ha indice $1$. La riga inferiore della @fig:hcob-birth mostra gli insiemi $\{ f_1 \leq c \}$. Per $c = -3$ si vede una regione con un bordo a sinistra. A $c = -2$ appare un disco, uno 0-manico. A $c = 2$ una striscia unisce il disco alla regione a sinistra, un 1-manico. Il risultato sembra l'insieme per $c = -3$. Quindi i due manici insieme non cambiano niente, e per $t = -1$ non ci sono.
:::

::: figure fig:hcob-birth {fig=g9-hcob-birth width=1.0}
Riga superiore: il grafico di $x^3 - 3tx$ per $t = 1$, $t = 0$ e $t = -1$. I due punti critici si incontrano e scompaiono. Riga inferiore: gli insiemi $x^3 - 3x + y^2 \leq c$ per $c = -3$, $c = 0$ e $c = 3$. Prima c'è una regione, poi entra un disco, poi una striscia li unisce.
:::

Tra i due punti critici di $f_1$ passa esattamente una linea del gradiente. Questa è la condizione per il caso generale. Nel linguaggio dei manici la linea è un punto in cui la sfera di attaccamento del manico superiore incontra la sfera di cintura del manico inferiore.

## Il teorema

::: theorem thm:hcob-first-cancellation (Primo teorema di cancellazione) {lean="none: Mathlib has no gluing of manifolds along a boundary and no handles"}
Sia $Y$ una varietà di dimensione $n$ con bordo compatto, e sia $N$ unione di componenti di $\partial Y$. Attacca un $\lambda$-manico $h$ a $Y$ lungo $N$, e poi un $(\lambda+1)$-manico $h'$ a $Y \cup h$ lungo il nuovo bordo, con $0 \leq \lambda \leq n - 1$. Supponi che la sfera di attaccamento $S$ di $h'$ incontri la sfera di cintura $B$ di $h$ in esattamente un punto, e che le due sfere siano trasversali in quel punto. Allora
$$ Y \cup h \cup h' \cong Y $$ {#eq:hcob-first}
con un diffeomorfismo che è l'identità fuori da un dato intorno di $N$ in $Y$.
:::

Chiamiamo questo un **cancellazione di manici**. La @fig:hcob-field mostra come appare per un campo di tipo gradiente $\xi$. C'è una linea di flusso dal punto critico inferiore $p$ a quello superiore $p'$. Vicino a questa linea modifichiamo il campo in modo che il flusso passi senza fermarsi. Non esiste una seconda linea da $p$ a $p'$ che potrebbe formare un laccio con la parte modificata. Quindi tutte le linee vanno dal basso verso l'alto, e la varietà in mezzo è un prodotto. La dimostrazione qui sotto fa lo stesso lavoro con le applicazioni di attaccamento. Ha il vantaggio che tutti gli strumenti sono nei Capitoli 5 e 7.

::: figure fig:hcob-field {fig=g9-hcob-field width=1.0}
Un campo di tipo gradiente vicino all'unica linea di flusso tra due punti critici di indici $0$ e $1$. (a) Prima. I punti $p'$ e $p$ sono zeri del campo, e una linea conduce da $p$ a $p'$. (b) Dopo una modifica all'interno della curva tratteggiata. Il campo non ha zeri, e ogni linea esce dal disegno.
:::

::: proof
*Piano.* Per $\lambda = 0$ questo è l'@ex:hndl-ball-pair, poiché un 1-manico la cui sfera di attaccamento ha un punto sulla sfera $\partial h$ ne ha l'altro su $N$. Sia $\lambda \geq 1$, quindi $n \geq 2$, e sia $k = n - 1 - \lambda$. Mostriamo che isotopie portano ogni coppia di questo tipo a una forma normale che dipende solo da una palla incorporata in $N$. Il teorema del disco porta tutte queste palle l'una nell'altra. La coppia standard della @prop:hndl-standard-pair è una di queste, e non cambia niente. Alla prima lettura prendi i Passi 1, 3 e 6 e fidati che le parametrizzazioni e i riferimenti si adattino.

*Coordinate.* Scrivi i punti di $D^{n-\lambda}$ come $(a, v)$ con $a \in \mathbb{R}$ e $v \in \mathbb{R}^k$. Sia $\varphi$ l'applicazione di attaccamento di $h$, prolungata a un embedding di $S^{\lambda-1} \times \{ |y| < 1 + 2\beta \}$ come nell'@eq:hndl-edge-tube, e sia $N'$ il nuovo bordo. Dopo una rotazione di $D^{n-\lambda}$ il punto comune di $S$ e $B$ è $(0, w_0)$ con $w_0 = (1, 0)$. Sia
$$ c \colon \{ |x| < 1 + 2\beta \} \times S^k \to N' , \qquad c(x, w) = \begin{cases} (x, w) \in h & \text{per } |x| \leq 1 , \\ \varphi( x/|x| , |x| w ) & \text{per } |x| \geq 1 . \end{cases} $$ {#eq:hcob-new-boundary}
Questo è un embedding liscio. Infatti nella carta di $N'$ al bordo $|x| = 1$ tutte e due le formule hanno la coordinata $|x|^2 - 1$.

*Passo 1. La sfera $S$ attraversa $h$ dritta.* Poiché $S$ è trasversale a $B = \{ x = 0 \}$ in $(0, w_0)$, la proiezione su $x$ è un diffeomorfismo locale di $S$ in quel punto. E $S$ è compatta e non incontra $B$ altrove. Quindi per un piccolo $\delta > 0$ la parte di $S$ con $|x| < \delta$ è un grafico $\{ c(x, g(x)) \}$ con $g(0) = w_0$. In una carta di $S^k$ che manda $w_0$ in $0$ moltiplichiamo $g(x)$ per $1 - r\chi(|x|)$, dove $\chi$ vale $1$ per $|x| \leq \delta/3$ e $0$ per $|x| \geq \delta/2$. Per $0 \leq r \leq 1$ questa è un'isotopia di $S$, poiché un grafico resta un grafico. Alla fine $S$ è $\{ w = w_0 \}$ per $|x| \leq \delta/3$. Poi seguiamo il flusso di un campo $\chi_1(|x|) \, x \, \partial/\partial x$ su $N'$, come nella dimostrazione del @thm:hndl-rearrangement. Mantiene $w$ e porta i punti con $|x| = \delta/3$ in punti con $|x| = 1 + \beta$. Per il @thm:tubn-isotopy-extension tutte e due le isotopie muovono l'applicazione di attaccamento $\psi$ di $h'$, e per la @prop:hndl-isotopy il risultato resta invariato. Ora
$$ S \cap c\bigl( \{ |x| \leq 1 + \beta \} \times S^k \bigr) = c\bigl( \{ |x| \leq 1 + \beta \} \times w_0 \bigr) . $$ {#eq:hcob-straight}

*Passo 2. La parametrizzazione.* Sia $\sigma \colon \mathbb{R}^\lambda \to S^\lambda$, $\sigma(x) = \frac{1}{1 + |x|^2} (2x, |x|^2 - 1)$, l'inversa della proiezione stereografica. Manda $D^\lambda$ sulla semisfera inferiore. Per l'@eq:hcob-straight esiste un embedding $j$ di $\{ |x| \leq 1 + \beta \}$ in $S^\lambda$ con $\psi(j(x), 0) = c(x, w_0)$. Per il @thm:tubn-disc in $S^\lambda$ esiste un diffeomorfismo $\Theta$ di $S^\lambda$ con $\Theta \circ \sigma = j$ su questo disco, e $\Theta$ è isotopo all'identità o a una riflessione. Sostituisci $\psi$ con $\psi \circ (\Theta \times \mathrm{id})$. Un'isotopia di $S^\lambda$ dà un'isotopia di applicazioni di attaccamento, e una riflessione si prolunga al mattone $h'$. Quindi il risultato resta invariato, e ora
$$ \psi(\sigma(x), 0) = c(x, w_0) \qquad \text{per } |x| \leq 1 + \beta . $$ {#eq:hcob-core-parameter}

*Passo 3. Un disco in $N$.* Il resto di $S$ sta in $N$ ed è un disco il cui bordo è $\varphi(S^{\lambda-1} \times w_0)$. Il pezzo radiale tra questa sfera e la sfera di attaccamento $\varphi(S^{\lambda-1} \times 0)$ lo ingrandisce. Sia $r(s)$ una funzione liscia con $r' < 0$, con $r(s) = 1/s$ per $\frac{1}{1+\beta} \leq s \leq 1$ e $r(s) = 2 - s$ per $\frac32 \leq s < 3$. Poni
$$ d(z) = \psi\bigl( \sigma( z/|z|^2 ), 0 \bigr) \ \text{ per } |z| \leq 1 , \qquad d(z) = \varphi\bigl( z/|z| , \, r(|z|) \, w_0 \bigr) \ \text{ per } \tfrac{1}{1 + \beta} \leq |z| < 3 . $$ {#eq:hcob-disc-map}
Per $z = 0$ la prima formula significa il polo nord. È liscia lì, poiché $\sigma(z/|z|^2) = \frac{1}{1 + |z|^2} (2z, 1 - |z|^2)$. Tutte e due le formule coincidono dove sono tutte e due definite, per l'@eq:hcob-core-parameter. Quindi $d$ è un embedding del disco aperto $|z| < 3$ in $N$, e $d(2u) = \varphi(u, 0)$ per $u \in S^{\lambda-1}$. La sfera di attaccamento di $h$ è il bordo del disco $d(\{ |z| \leq 2 \})$, come nella @fig:hcob-normal-form.

*Passo 4. I riferimenti.* Sia $k \geq 1$. Lungo la sfera $w = w_0$ in $c$ le derivate di $c$ nelle direzioni $v_1, \dots, v_k$ di $T_{w_0}S^k$ formano un riferimento $e$ del fibrato normale di $S$. L'applicazione di attaccamento $\psi$ dà un altro riferimento $f$ di questo fibrato su tutta $S$. Per $|x| \leq 1 + \beta$ si ha $f = e M(x)$ con $M(x) \in \mathrm{GL}_k(\mathbb{R})$. Una riflessione del secondo fattore di $h'$ rende $\det M(0) > 0$. Il cammino $M(rx)$, $0 \leq r \leq 1$, e un cammino da $M(0)$ a $I$ in $\mathrm{GL}_k(\mathbb{R})$ deformano $M$ alla costante $I$. Con un taglio in $|x|$ si ottiene un'omotopia del riferimento $f$ che è costante per $|x| \geq 1 + \beta$. Termina con un riferimento uguale a $e$ per $|x| \leq 1 + \beta/2$. Per la parte 2 della @prop:hndl-isotopy possiamo supporre che $\psi$ definisca questo riferimento. Sul disco $d$ abbiamo ora un riferimento $F_1, \dots, F_k$ del fibrato normale: per $|z| \leq 1$ è il riferimento di $\psi$, e per $|z| \geq 1$ è $\partial\varphi/\partial v_i$ moltiplicato per una funzione positiva di $|z|$. I due si adattano in modo liscio.

*Passo 5. La palla.* Sia $K = \{ (z, v) \in \mathbb{R}^\lambda \times \mathbb{R}^k : \frac{4}{25}|z|^2 + |v|^2 \leq 1 \}$, un ellissoide di dimensione $n - 1$. Cerchiamo $\theta > 0$ e un embedding $e \colon K \to N$ con
$$ e(z, 0) = d(z) , \qquad e(su, v) = \varphi\bigl( u, (2 - s, \theta v) \bigr) \ \text{ per } u \in S^{\lambda-1} , \ s \geq \tfrac32 , $$ {#eq:hcob-ball}
tale che $\partial e/\partial v_i$ in $(z, 0)$ sia un multiplo positivo di $F_i(z)$ modulo lo spazio tangente di $d$. Sia $N \subseteq \mathbb{R}^m$, con una retrazione liscia $\rho$ di un intorno su $N$ (@lem:trnv-retraction). Poni $E_1(z, v) = \varphi(z/|z|, (r(|z|), v))$ per $|z| \geq 1$ e $E_2(z, v) = \rho( d(z) + \sum v_i F_i(z) )$. Prendi $\chi_2(|z|)$ con valori $0$ per $|z| \leq 1$ e $1$ per $|z| \geq \frac32$. L'applicazione $E = \rho( \chi_2 E_1 + (1 - \chi_2) E_2 )$ soddisfa $E(z, 0) = d(z)$, e le sue derivate nelle direzioni $v_i$ sono come desiderato. Quindi $E$ è un embedding su $\{ |z| \leq \frac52, |v| \leq \theta \}$ per un piccolo $\theta$, e $e(z, v) = E(z, \theta v)$ è l'applicazione che cerchiamo.

*La forma normale.* L'applicazione lineare $\Lambda(a, v) = (\frac14 a, \frac\theta4 v)$ rende $\varphi$ sottile:
$$ \varphi\bigl( u, \Lambda(a, v) \bigr) = e\bigl( (2 - \tfrac14 a) u , \tfrac14 v \bigr) =: \varphi_e(u, (a, v)) . $$ {#eq:hcob-thin}
Esiste un diffeomorfismo $\alpha$ di $N$ della forma $\alpha(\varphi(u, y)) = \varphi(u, m(y))$, con $m = \Lambda$ vicino a $|y| \leq 1$ e $m = \mathrm{id}$ per $|y| \geq 1 + \beta$. Prendi per $m$ il flusso, dopo il tempo $1$, del campo $-\chi_3(|y|)( a \log 4, \, v \log \frac{4}{\theta} )$ con una funzione di taglio $\chi_3$. Manda l'asse $v = 0$ in sé, con una funzione che dipende solo da $\chi_3$. Prolunga $\alpha$ a $Y$ con un collare di $N$, e a $h$ con l'identità. Allora $Y \cup_\varphi h$ diventa $Y \cup_{\varphi_e} h$. La nuova sfera di attaccamento di $h'$ è fatta di $D^\lambda \times w_0$ e di punti del disco $e(\{ v = 0 \})$. Ha la parametrizzazione
$$ \sigma(x) \mapsto (x, w_0) , \qquad \sigma\bigl( z/|z|^2 \bigr) \mapsto e\bigl( \mu(|z|) \, z/|z| , 0 \bigr) \qquad (|x| \leq 1 , \ |z| \leq 1) , $$ {#eq:hcob-normal-core}
con una funzione $\mu$ da $[0, 1]$ su $[0, \frac74]$ che dipende solo da $\beta$, $r$ e $\chi_3$. Il suo riferimento è $\partial/\partial v_i$ sul manico e $\partial e/\partial v_i$ sul disco, a meno di fattori positivi. Possiamo scegliere $\beta$ piccolo quanto vogliamo, quindi prendiamo lo stesso $\beta$, $r$ e $\chi_3$ per due coppie qualsiasi che confrontiamo. Allora per la @prop:hndl-isotopy il risultato dipende solo da $e$, a meno di diffeomorfismo. Lo chiamiamo $Y_e$.

*Passo 6. Tutte le palle danno lo stesso risultato.* Abbiamo due regole.

1. Sia $\Psi$ un diffeomorfismo di $N$ isotopo all'identità, e sia $e' = \Psi \circ e$. Prolunga $\Psi$ a $Y$ con un collare e a $h$ con l'identità. Questo porta l'@eq:hcob-thin e l'@eq:hcob-normal-core per $e$ nelle stesse formule per $e'$. Quindi $Y_e \cong Y_{e'}$.
2. Sia $R$ la riflessione $z_1 \mapsto -z_1$ di $K$. L'identità di $Y$ e l'applicazione $x \mapsto Rx$ su $h$ portano le formule per $e \circ R$ in quelle per $e$, con una riflessione di $S^\lambda$. Quest'ultima si prolunga a $h'$. Quindi $Y_{e \circ R} \cong Y_e$.

Sia $N_1$ la componente di $N$ che contiene $e(K)$. Scegli un piccolo intorno $U$ in $Y$ di un punto di $N_1$. Per la @prop:hndl-standard-pair esiste una coppia $h_0$, $h_0'$ degli stessi indici, attaccata dentro $U$, con $Y \cup h_0 \cup h_0' \cong Y$. Soddisfa le ipotesi del teorema. Quindi i Passi da 1 a 5 danno un embedding $e_0 \colon K \to N$ con $Y \cup h_0 \cup h_0' \cong Y_{e_0}$. L'insieme $e_0(K)$ è connesso e contiene la sfera di attaccamento di $h_0$, quindi sta in $N_1$. L'ellissoide $K$ è un'immagine lineare della palla $D^{n-1}$. Per il @thm:tubn-disc esiste un diffeomorfismo $\Psi$ di $N_1$, isotopo all'identità, con $\Psi \circ e = e_0$ oppure $\Psi \circ e \circ R = e_0$. Quindi
$$ Y \cup h \cup h' \cong Y_e \cong Y_{e_0} \cong Y \cup h_0 \cup h_0' \cong Y . $$ {#eq:hcob-first-chain}
Ognuna di queste applicazioni è l'identità su $Y$ fuori da un intorno di $N$ che possiamo scegliere piccolo quanto vogliamo, per la parte 4 del @lem:hndl-side.
:::

::: figure fig:hcob-normal-form {fig=g9-hcob-normal-form width=1.0}
La forma normale per $\lambda = 1$ in dimensione $3$, vista nella superficie $N$. (a) I due piedi dell'1-manico $h$ e l'arco lungo cui la circonferenza di attaccamento di $h'$ attraversa $N$. (b) I pezzi radiali allungano l'arco fino ai due punti di attaccamento $d(\pm 2)$. La palla $K$ attorno ad esso contiene tutto ciò che conta.
:::

Nell'ultimo passo confrontiamo con una coppia che conosciamo. Quindi il teorema dice che esiste una sola coppia di questo tipo in ogni componente, a meno di diffeomorfismo. Il punto di $S \cap B$ decide tutto, e il framing di $h'$ non conta.

::: example ex:hcob-solid-torus (Una curva sul toro solido)
Attacca un 1-manico a $D^3$. Il risultato è il toro solido $D^2 \times S^1$, e la sfera di cintura del manico è la circonferenza $B = \partial D^2 \times 1$. Per un intero $m$ sia $S_m$ la curva $z \mapsto (z^m, z)$ sul toro. Interseca $B$ esattamente per $z = 1$, e lì la sua ultima coordinata ha velocità $1$, quindi l'intersezione è trasversale. Per il @thm:hcob-first-cancellation un 2-manico lungo $S_m$ dà la palla $D^3$, per ogni $m$. La curva $z \mapsto (z^m, z^p)$ con $p \geq 2$ e $m$ primo rispetto a $p$ incontra $B$ in $p$ punti, tutti con lo stesso segno. Allora il 2-manico dà uno spazio lenticolare privato di una palla, con $H_1 = \mathbb{Z}/p$, e niente si cancella.
:::

## I manici successivi

In una decomposizione di $W$ ci sono altri manici. Che cosa succede a questi?

::: corollary cor:hcob-remove-pair (Una coppia in meno) {lean="none: Mathlib has no handle decompositions"}
Sia $W$ dotata di una decomposizione ordinata relativa a $V$ con $c_\mu$ manici di indice $\mu$. Supponi che la sfera di attaccamento di un $(\lambda+1)$-manico $h_\beta$ incontri la sfera di cintura di un $\lambda$-manico $h_\alpha$ in esattamente un punto, trasversalmente. Allora $W$ ammette una decomposizione ordinata relativa a $V$ con $c_\lambda - 1$ manici di indice $\lambda$, con $c_{\lambda+1} - 1$ manici di indice $\lambda + 1$, e con $c_\mu$ manici per ogni altro indice.
:::

::: proof
Sia $Y$ uguale a $W_{(\lambda-1)}$ con tutti i $\lambda$-manici tranne $h_\alpha$. Tutti i $\lambda$-manici sono attaccati nello stesso momento, quindi $W_{(\lambda)} = Y \cup h_\alpha$. Tutti i $(\lambda+1)$-manici sono attaccati nello stesso momento, quindi possiamo attaccare $h_\beta$ per primo. Per il @thm:hcob-first-cancellation esiste un diffeomorfismo $\Omega \colon Y \cup h_\alpha \cup h_\beta \to Y$ che è l'identità vicino a $V$. Se $\psi$ è l'applicazione di attaccamento del manico successivo, allora attacca un manico a $Y$ con $\Omega \circ \psi$, e così via. La parte 3 del @lem:hndl-side prolunga $\Omega$ a tutti i manici successivi. Quindi $W$ è $Y$ con gli altri manici di indice $\lambda + 1$ e superiori.
:::

La sfera $S_\beta$ può incontrare le sfere di cintura di altri $\lambda$-manici in qualsiasi modo. Questi manici stanno in $Y$, e il teorema non chiede niente su di loro. Ma gli altri manici di indice $\lambda + 1$ possono passare sopra $h_\alpha$. Dopo la cancellazione si trovano in un'altra posizione, e i loro numeri di intersezione possono cambiare.

::: pitfall pit:hcob-number-and-point (Un punto è più del numero 1)
Il teorema richiede un punto di intersezione. La matrice $D_{\lambda+1}$ dà solo la somma dei segni. Tre punti con i segni $+$, $+$, $-$ hanno anch'essi somma $1$, e il teorema non si applica. In dimensione $3$ questo fa una differenza. Prendi una 3-varietà chiusa con l'omologia di $S^3$ che non è semplicemente connessa, e rimuovi una palla. La matrice $D_2$ dei suoi 1-manici e 2-manici ha determinante $\pm 1$. Ma i manici non possono cancellarsi tutti, poiché il risultato sarebbe una palla. La sezione successiva rimuove i punti in più, e per farlo ha bisogno di spazio.
:::

::: check chk:hcob-first
1. Nella @fig:hcob-birth, dove si trova la sfera di cintura dello 0-manico, e in quale punto la sfera di attaccamento dell'1-manico la incontra?
2. Uno 0-manico e un 1-manico hanno la matrice $D_1 = (1)$ oppure $D_1 = (-1)$. Perché il primo teorema di cancellazione si applica sempre quando l'altro estremo dell'1-manico sta su $V$?
3. Dove il Passo 1 della dimostrazione usa che $S$ e $B$ sono trasversali?
4. Nel @cor:hcob-remove-pair, perché attacchiamo $h_\beta$ prima degli altri $(\lambda+1)$-manici?
:::
