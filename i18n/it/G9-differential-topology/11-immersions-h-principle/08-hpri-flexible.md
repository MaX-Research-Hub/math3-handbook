---
title: Che cos'altro è flessibile
source: content/G9-differential-topology/11-immersions-h-principle/08-hpri-flexible.md
source_hash: "b5a68963"
translator: agent
reviewed_by: ""
---

L'integrazione convessa richiede una relazione ampia. Questa sezione enuncia altri teoremi dello stesso tipo. I teoremi principali sono solo enunciati, con i riferimenti, ma mostriamo con degli esempi che cosa dicono.

## Varietà aperte

Una varietà è *aperta* se non ha bordo e non ha componenti compatte. Su una varietà aperta c'è spazio per spingere una difficoltà all'infinito, e questo sostituisce l'ipotesi che la relazione sia ampia.

Chiamiamo una relazione $\mathcal{R} \subseteq J^1(M, N)$ *invariante* se non dipende dalle coordinate di $M$: per ogni diffeomorfismo $\varphi$ tra aperti di $M$ e per ogni $(x, y, L) \in \mathcal{R}$ con $x$ nel suo dominio, $(\varphi(x), y, L \circ d\varphi_x^{-1}) \in \mathcal{R}$. Una condizione sul rango di $L$ è invariante.

::: theorem thm:hpri-open-manifolds (Gromov, enunciato) {lean="none: Mathlib has no relations as sets of jets and no spaces of formal solutions"}
Sia $M$ una varietà aperta, $N$ una varietà senza bordo e $\mathcal{R} \subseteq J^1(M, N)$ una relazione aperta invariante. Allora ogni soluzione formale di $\mathcal{R}$ è omotopa, attraverso soluzioni formali, a una olonoma. Inoltre l'applicazione dallo spazio delle soluzioni allo spazio delle soluzioni formali è un'equivalenza omotopica debole.
:::

Non lo dimostriamo [@gromov1986; @eliashberg2002]. Due casi sono precedenti. Hirsch e Poénaru dimostrarono che una varietà aperta di dimensione $n$ con fibrato tangente banale ammette un'immersione in $\mathbb{R}^n$ [@hirsch1961; @poenaru1962]. Per la relazione «$L$ è suriettiva», con $m \geq n$, si tratta del teorema di Phillips: su una varietà aperta ogni omomorfismo di fibrati suriettivo $TM \to TN$ è omotopo al differenziale di una [[submersion|submersione]] [@phillips1967]. Una varietà compatta mostra che serve una varietà aperta. Il toro $T^2$ è parallelizzabile, quindi esiste una submersione formale da $T^2$ a $\mathbb{R}$. Ma una funzione su $T^2$ ha un massimo, e in quel punto non è una submersione.

Il caso $m = n$ non è un caso del @thm:hpri-ample. Se $L$ è invertibile su $\mathbb{R}^n$, i valori di $L'(v)$ che lo mantengono invertibile riempiono due semispazi aperti, e ogni semispazio è convesso. Questo è il terza fetta della @fig:hpri-ample.

::: example ex:hpri-torus-point (Il toro senza un punto nel piano)
Sia $T = \mathbb{R}^2 / \mathbb{Z}^2$ e sia $q$ la classe di $(\frac{1}{2}, \frac{1}{2})$. Il fibrato tangente di $T$ è banale, quindi $T \setminus \{q\}$ ammette un'immersione formale in $\mathbb{R}^2$. Per il @thm:hpri-open-manifolds ammette un'immersione. Possiamo trovarne una a mano.

*Ingrandisci il buco.* Sia $\overline{D}$ il disco chiuso di centro $q$ e raggio $0.4$. Un diffeomorfismo $(0, 0.5) \to (0.4, 0.5)$ che è l'identità vicino a $0.5$, applicato alla distanza da $q$, dà un diffeomorfismo da $T \setminus \{q\}$ a $T \setminus \overline{D}$. Prendi le coordinate $x, y \in [-\frac{1}{2}, \frac{1}{2}]$. I punti con $|x| \geq \frac{1}{4}$ e $|y| \geq \frac{1}{4}$ distano al più $\sqrt{2}/4 < 0.4$ da $q$. Quindi $T \setminus \overline{D}$ è contenuto nell'unione $W$ delle due strisce $|y| < \frac{1}{4}$ e $|x| < \frac{1}{4}$.

*Stendi le strisce nel piano.* Sia $c_1 \colon \mathbb{R}/\mathbb{Z} \to \mathbb{R}^2$ una curva chiusa regolare con $c_1(x) = (x, 0)$ per $|x| \leq \frac{1}{4}$ la cui curvatura ha valore assoluto minore di $4$: un rettangolo arrotondato e grande. Sia $c_2$ una curva dello stesso tipo con $c_2(y) = (0, y)$ per $|y| \leq \frac{1}{4}$. Con i versori normali $n_1$ e $n_2$ sul lato sinistro poni
$$ g(x, y) = c_1(x) + y \, n_1(x) \ \text{sulla striscia } |y| < \tfrac{1}{4}, \qquad g(x, y) = c_2(y) - x \, n_2(y) \ \text{sulla striscia } |x| < \tfrac{1}{4} . $$
Sul quadrato dove le strisce si incontrano, tutte e due le formule danno $g(x, y) = (x, y)$. La derivata di $c_1(x) + y n_1(x)$ rispetto a $x$ è $(1 - y \kappa_1(x)) c_1'(x)$, dove $\kappa_1$ è la curvatura. È un multiplo positivo di $c_1'(x)$, e la derivata rispetto a $y$ le è ortogonale. Quindi $g$ è un'immersione di $W$, e quindi anche di $T \setminus \overline{D}$.

Le due strisce si incontrano anche in un altro punto del piano. Lì $g$ non è iniettiva, ma è un'immersione. Il toro compatto non ha immersioni nel piano, poiché la sua immagine sarebbe aperta e compatta.
:::

## Applicazioni che conservano le lunghezze

Sia $M$ una varietà con una [[riemannian-metric|metrica riemanniana]]. Un'applicazione di classe $C^1$ $f \colon M \to \mathbb{R}^q$ è *isometrica* se $|df_x(v)| = |v|$ per ogni vettore tangente $v$. È *strettamente corta* se $|df_x(v)| < |v|$ per ogni $v \neq 0$.

::: theorem thm:hpri-nash-kuiper (Nash e Kuiper, enunciato) {lean="none: Mathlib does not have the theorem of Nash and Kuiper"}
Sia $M$ una varietà riemanniana compatta senza bordo e sia $f \colon M \to \mathbb{R}^q$ un embedding liscio strettamente corta con $q \geq m + 1$. Allora per ogni $\varepsilon > 0$ esiste un embedding isometrico $g \colon M \to \mathbb{R}^q$ di classe $C^1$ con $|g(x) - f(x)| < \varepsilon$ per ogni $x$.
:::

Nash lo dimostrò per $q \geq m + 2$ [@nash1954] e Kuiper per $q = m + 1$ [@kuiper1955]. Quindi una sfera rotonda di raggio $1$ ammette un embedding isometrico di classe $C^1$ in una palla piccola quanto si vuole: si parte da $f(x) = \varepsilon x$. Per le applicazioni di classe $C^2$ questo è falso. Una superficie compatta di $\mathbb{R}^3$ di classe $C^2$ tocca dall'interno la più piccola sfera che la contiene, di raggio $r$. In quel punto la sua curvatura è almeno $1/r^2$, e un'applicazione isometrica di classe $C^2$ conserva la curvatura. Per le applicazioni lisce questo è un teorema di Gauss, e resta valido per la classe $C^2$.

La relazione delle applicazioni isometriche non è aperta. Le fette sono sfere o circonferenze, e i loro inviluppi convessi sono palle e non tutto lo spazio. Quindi il @thm:hpri-ample non si applica, ma funzionano le corrugazioni. Se $f$ è corta, il vettore $\partial_jf$ sta *dentro* la sfera dei valori ammissibili, quindi è una media di un laccio su questa sfera. Una corrugazione rende le lunghezze in una direzione quasi giuste. L'errore non è $0$, quindi si parte da lunghezze un po' troppo piccole e si ripete il processo. Le applicazioni convergono in $C^1$, e le derivate seconde non restano limitate.

::: example ex:hpri-flat-torus (Un toro piatto nello spazio)
Il toro $T = \mathbb{R}^2 / \mathbb{Z}^2$ ha la metrica $dx^2 + dy^2$ con curvatura $0$. Per il ragionamento di sopra, non ha embedding isometrici di classe $C^2$ in $\mathbb{R}^3$. Il toro di rivoluzione
$$ f(x, y) = \bigl( (R + r \cos 2\pi y) \cos 2\pi x, \ (R + r \cos 2\pi y) \sin 2\pi x, \ r \sin 2\pi y \bigr) $$
con $R = 0.1$ e $r = 0.045$ è strettamente corta: $|\partial_yf| = 2\pi r \approx 0.283$ e $|\partial_xf| \leq 2\pi (R + r) \approx 0.911$, e i due vettori sono ortogonali.

Il primo passo corruga $f$ nella direzione $y$ con i lacci dell'@eq:hpri-bessel-loop, dove $\ell = 1$, $T$ è la direzione di $\partial_yf$ e $n$ è il versore normale della superficie. Il risultato $f_1$ è una superficie di rivoluzione i cui meridiani sono ondulati. Con $20$ increspature si ha $|\partial_xf_1| < 0.98$, quindi $f_1$ è ancora corta nella direzione $x$. Il secondo passo corruga $f_1$ in questa direzione e dà $f_2$. La @fig:hpri-torus mostra tutte e due le superfici. Un programma calcola le derivate di $f_2$ con $2000$ increspature nel secondo passo. Trova $|\partial_xf_2|$ tra $0.999$ e $1.001$ e $|\partial_yf_2|$ tra $0.91$ e $1.09$. Il coseno dell'angolo tra i due vettori è minore di $0.0003$. Quindi $f_2$ è quasi isometrica.

Nel 2012 Borrelli, Jabrane, Lazarus e Thibert calcolarono un toro piatto in questo modo, con una successione di corrugazioni in tre direzioni [@borrelli2012]. Il limite è una superficie di classe $C^1$ che sembra un frattale, ma ha un piano tangente in ogni punto.
:::

::: figure fig:hpri-torus {fig=g9-hpri-torus width=1.0}
(a) Il toro di rivoluzione dopo un passo: increspature nella direzione del meridiano. (b) Una parte del toro dopo due passi: increspature più piccole nell'altra direzione si sovrappongono alle prime. Per renderle visibili, qui il secondo passo ha solo $120$ increspature.
:::

## Sfere di altre dimensioni

Per quali $n$ la sfera $S^n \subset \mathbb{R}^{n+1}$ si può girare al rovescio? Per il @pit:hpri-antipodal la domanda è se $\iota$ e $r \circ \iota$ sono regolarmente omotope, dove $r$ è la riflessione rispetto a un iperpiano.

::: theorem thm:hpri-which-spheres (Quali sfere si possono girare al rovescio) {lean="none: Mathlib has no regular homotopies and no theorem on parallelizable spheres"}
L'inclusione $\iota \colon S^n \to \mathbb{R}^{n + 1}$ è regolarmente omotopa a $r \circ \iota$ se e solo se $n = 0$, $n = 2$ oppure $n = 6$.
:::

::: proof
*Idea.* Dimostriamo che per $n \geq 1$ la sfera $S^n$ si può girare al rovescio esattamente quando $S^{n+1}$ è parallelizzabile. Poi usiamo un teorema che non dimostriamo: Bott e Milnor [@bottmilnor1958] e Kervaire [@kervaire1958] dimostrarono che $S^1$, $S^3$ e $S^7$ sono le uniche sfere parallelizzabili di dimensione positiva.

*Il caso $n = 0$.* La sfera $S^0$ è formata dai punti $1$ e $-1$ della retta. In dimensione $0$ ogni applicazione è un'immersione, quindi i punti possono passare l'uno attraverso l'altro.

*Dalle immersioni alle matrici.* Sia $n \geq 1$. Per $x \in S^n$ sia $r_x$ la riflessione di $\mathbb{R}^{n+1}$ con $r_x(x) = -x$ e $r_x(v) = v$ per $v$ ortogonale a $x$. Come nella dimostrazione del @cor:hpri-smale-sphere prolunga ogni immersione formale $A$ con un vettore normale a un'applicazione $B \colon S^n \to GL_{n+1}^+$, e le omotopie corrispondono a omotopie. Per $d\iota$ otteniamo $B_x = I$. Per $d(r \circ \iota)$ il vettore normale deve essere $-r(x)$, poiché $r$ ha determinante $-1$. Quindi $B'_x = r \circ r_x$. Per il @thm:hpri-smale-hirsch la sfera si può girare al rovescio se e solo se l'applicazione $x \mapsto r \circ r_x$ è omotopa all'applicazione costante $I$ in $GL_{n+1}^+$. Questo vale se e solo se l'applicazione $x \mapsto r_x$ è omotopa a un'applicazione costante in $GL_{n+1}(\mathbb{R})$.

*Dalle matrici al fibrato tangente.* Scrivi $\mathbb{R}^{n+2} = \mathbb{R} e_0 \oplus \mathbb{R}^{n+1}$. Per un punto $y \neq -e_0$ di $S^{n+1}$ sia $P_y$ la rotazione lungo la circonferenza massima da $e_0$ a $y$, che è l'identità sui vettori ortogonali a $e_0$ e $y$. Manda $\mathbb{R}^{n+1} = T_{e_0}S^{n+1}$ in $T_yS^{n+1}$. Definisci $Q_y$ per $y \neq e_0$ allo stesso modo con punto di partenza $-e_0$. In un punto $x \in S^n$ dell'equatore $P_x(x) = -e_0$ e $Q_x(x) = e_0$, e tutti e due sono l'identità sui vettori di $\mathbb{R}^{n+1}$ ortogonali a $x$. Quindi $Q_x^{-1} P_x = r_x$.

Una banalizzazione di $TS^{n+1}$ è fatta di applicazioni continue $a, b$ dai due emisferi chiusi a $GL_{n+1}(\mathbb{R})$ con $P_x a(x) = Q_x b(x)$ sull'equatore, cioè $r_x = b(x) a(x)^{-1}$. Gli emisferi si possono contrarre, quindi in questo caso $x \mapsto r_x$ è omotopa a un'applicazione costante. Viceversa, un'omotopia da un'applicazione costante a $x \mapsto r_x$ è un prolungamento $b$ sull'emisfero inferiore, e con $a = I$ si ottiene una banalizzazione. È continua. I campi vettoriali lisci vicini ai suoi $n + 1$ campi restano linearmente indipendenti in ogni punto, quindi esiste anche una banalizzazione liscia.

Quindi per $n \geq 1$ la sfera $S^n$ si può girare al rovescio se e solo se $n + 1$ è $3$ oppure $7$, oppure $n + 1 = 1$, il che è escluso qui.
:::

Per $n = 1$ questo dà ancora una volta che la circonferenza non si può girare al rovescio, e la ragione è ora che $S^2$ non è parallelizzabile (@thm:vbd-ts2-nontrivial).

::: check chk:hpri-flexible
1. Sia $f \colon M \to N$ una submersione con $M$ compatta, non vuota e senza bordo, e sia $N$ connessa. Dimostra che $f$ è suriettiva e che $N$ è compatta. Perché questo dà molte submersioni formali non omotope a una olonoma?
2. Perché $f(x) = \varepsilon x$ su $S^2$ con $\varepsilon < 1$ è strettamente corta, mentre $f(x) = -x$ non lo è?
3. Nell'@ex:hpri-torus-point, dove usiamo che la curvatura di $c_1$ è minore di $4$?
:::
