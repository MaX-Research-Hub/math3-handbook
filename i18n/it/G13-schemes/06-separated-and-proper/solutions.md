---
title: Soluzioni
source: content/G13-schemes/06-separated-and-proper/solutions.md
source_hash: "a718f306"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:vlc-opening
1. Il primo ha limite $1$. Il secondo è $1 + 1/t$ e non sta in $k[t]_{(t)}$, quindi non ha limite. Il terzo è $1/(1 + t)$, con limite $1$.
2. Nel piano il primo moto ha limite $(0, 0)$, e questo punto non sta in $X$. Quindi non c'è limite in $X$. Il secondo ha limite $(0, 1)$, che sta in $X$.
3. Questa è la retta proiettiva. Il moto $t$ ha limite $0$ nel primo pezzo. Nel secondo pezzo si ha $u = 1/t$, che non ha limite lì. Per la retta con due origini il moto ha coordinata $t$ in entrambi i pezzi.
4. Per tutti i $p$ tranne $2$ e $3$. Modulo $5$ si ha $7/12 = 2/2 = 1$.
:::

::: answer chk:vlc-separated
1. Per $\operatorname{Spec} A \to \operatorname{Spec} R$ la diagonale è data da $A \otimes_R A \to A$, $a \otimes a' \mapsto aa'$. Questa è suriettiva, quindi la diagonale è un'immersione chiusa.
2. La chiusura contiene tutte le coppie $(o_i, o_j)$ di origini. Sono $9$, e $3$ di esse stanno sulla diagonale. Quindi mancano $6$ punti.
3. Sì. L'immagine della diagonale è chiusa, e questo basta per la @prop:vlc-diagonal.
4. La diagonale dell'identità è un isomorfismo $S \to S \times_S S$. Quindi l'identità è separata. Il secondo morfismo non è separato, per l'@ex:vlc-two-gluings.
:::

::: answer chk:vlc-consequences
1. Sì, per $n \ge 1$. Per induzione è l'intersezione degli aperti affini $U_1 \cap \dots \cap U_{n - 1}$ e $U_n$, e si applica la @prop:vlc-affine-intersection.
2. L'ideale del grafico è $(y - x^2)$. Il sottoschema $E$ della retta ha ideale $(x^2 - x)$. È formato dai punti $0$ e $1$.
3. Lo schema $\operatorname{Spec}\mathbb{Z}$ è integro con campo residuo $\mathbb{Q}$ nel punto generico. Quindi questa è la parte 2 della @prop:vlc-agree.
4. Si usa che $E$ è chiuso. In uno schema non separato l'insieme dove due morfismi coincidono può essere denso e diverso da $T$, come nell'@ex:vlc-agree-fails.
:::

::: answer chk:vlc-specialization
1. Le coppie $(\mathfrak{p}, \mathfrak{p})$ per tutti i $\mathfrak{p}$, e le coppie $((0), (p))$ per tutti i primi $p$.
2. L'immagine è $\{(0), (3)\}$. Il punto $(5)$ è una specializzazione di $(0)$ e non sta nell'immagine. Quindi non è stabile, e non è chiusa.
3. L'immagine è $\{(0)\}$, e la sua chiusura è $\operatorname{Spec}\mathbb{Z}$. Ogni punto è una specializzazione di $(0)$, come afferma il teorema.
4. L'anello $R$ contiene $k[t]_{(t)}$ e lo domina. Se $R$ contenesse un altro elemento, conterrebbe $t^{-m}$ per qualche $m \ge 1$, poiché ogni elemento non nullo di $k(t)$ è un'unità per una potenza di $t$. Ma $t$ appartiene all'ideale massimale di $R$. Quindi $R = k[t]_{(t)}$.
:::

::: answer chk:vlc-valuative-separated
1. Sia $X = \operatorname{Spec} B$. Un sollevamento è un omomorfismo $B \to R$, la cui composizione con $R \to K$ è assegnata. L'applicazione $R \to K$ è iniettiva, quindi ce n'è al più uno.
2. L'anello locale in $z$ è un dominio locale con il campo delle frazioni giusto, ma non è necessariamente un anello di valutazione. L'ipotesi riguarda solo gli anelli di valutazione. Quindi serve un anello più grande che lo domini.
3. Un diagramma per $U \to S$ con due sollevamenti dà un diagramma per $X \to S$ con due sollevamenti. Sono diversi, perché $U \to X$ è un'immersione aperta, quindi è un monomorfismo.
4. Nel prodotto $\operatorname{Spec} A \times_k \operatorname{Spec} A$ la diagonale di $X$ è formata dai punti $(n, n)$. La sua chiusura è tutta la diagonale, con il nuovo punto $(\infty, \infty)$.
:::

::: answer chk:vlc-proper
1. Il primo è finito, quindi è proprio. L'immagine del secondo è $D(2)$, che non è chiuso. Quindi non è proprio.
2. La retta $X$ con due origini è un'unione di due copie di $\mathbb{A}^1_k$, quindi è di tipo finito su $\mathbb{A}^1_k$. Dopo un cambio di base a $T$ essa è un'unione di due copie $T_1$ e $T_2$ di $T$. Un chiuso $Z$ ha parti chiuse $Z \cap T_i$, e la sua immagine è un'unione di due chiusi di $T$. Il morfismo non è separato.
3. Se $X = \operatorname{Spec} A$, allora $A$ è finito su $k$ per l'@exr:vlc-proper-affine. Quindi $X$ è finito e discreto. È connesso, quindi è un solo punto.
4. Si usa che $X$ è quasicompatto, per il ricoprimento affine finito. La prima parte usa solo che $X$ è universalmente chiuso.
:::

::: answer chk:vlc-valuative-proper
1. Prendi $a = \mathrm{id}$ e $b = \mathrm{id}$. Un sollevamento sarebbe un omomorfismo $K \to R$ la cui composizione con $R \to K$ è l'identità di $K$. Quindi $R = K$, il che non è il caso.
2. Scegli elementi diversi $a_n \in k$, e prendi il punto $a_n$ nella copia di $\mathbb{A}^1_k$ con numero $n$. L'insieme di questi punti è chiuso. La sua immagine è un insieme infinito di punti chiusi, e non è chiuso.
3. I valori sono $-1$, $0$ e $-2$. Quindi moltiplichi per $9$ e ottieni $(3 : 18 : 5)$, con limite $(0 : 0 : 1)$.
4. Nell'affermazione $O = R$. Per un dominio locale $R$ un elemento $e \in O \setminus R$ può non avere il suo inverso in $\mathfrak{m}_R$.
:::

::: answer chk:vlc-curves
1. Si ha $(t^2 : t^3 : t) = (t : t^2 : 1)$. Per $t = 0$ questo dà $(0 : 0 : 1)$. Con $s = 1/t$ ottieni $(s : 1 : s^2)$, quindi $\infty$ va in $(0 : 1 : 0)$.
2. Un elemento $f$ del campo delle funzioni è una sezione su un aperto non vuoto $U$, quindi è un morfismo $U \to \mathbb{A}^1_k \subset \mathbb{P}^1_k$. Si estende per il @thm:vlc-extend. Il morfismo costante con valore $\infty$ non proviene da una funzione. Per qualsiasi altro morfismo la controimmagine di $\mathbb{A}^1_k$ non è vuota, quindi proviene da una funzione.
3. Qui $h$ è l'identità di $\operatorname{Spec} k[t]_{(t)}$. Un morfismo $V \to X$ su un intorno $V \supseteq D(g)$ di $0$, con $g(0) \ne 0$, renderebbe ogni polinomio $q$ con $q(0) \ne 0$ un'unità in $k[t]_g$. Lì solo i fattori primi di $g$ diventano unità, e i polinomi irriducibili sono infiniti. L'anello $k[t]_{(t)}$ non è di tipo finito su $k$.
4. No. L'insieme $X(\mathbb{Z})$ è vuoto, e $X(\mathbb{Q})$ ha l'unico punto $1/2$. Lo schema è $\operatorname{Spec}\mathbb{Z}[1/2]$, e non è proprio su $\mathbb{Z}$.
:::

::: answer chk:vlc-computing
1. Per $t = 0$ l'esponente più piccolo è $1$, e il limite è $(1 : 3 : 0)$. Per $t = \infty$ conta l'esponente più grande. È $4$, e il limite è $(0 : 0 : 1)$.
2. I valori in $2$ sono $-1$, $0$ e $-2$, quindi la riduzione è $(0 : 0 : 1)$. In $3$ sono $0$, $-1$ e $0$, quindi è $(0 : 1 : 0)$. Il vettore comune è $(6 : 4 : 3)$, con le stesse riduzioni.
3. Sia $M(t)$ la matrice diagonale con elementi $t$ e $1$, e $f = (1, t)$. Il limite di $f$ è $(1 : 0)$, e $M(0)$ manda $(1, 0)$ nel vettore nullo. Questo non è un punto. Il limite di $M(t)f = (t, t)$ è $(1 : 1)$.
4. Sia $\lambda(2, 1 + \sqrt{-5})$ unimodulare con $\lambda \in K^\times$. Allora $\lambda I = A$ per l'ideale $I = (2, 1 + \sqrt{-5})$, quindi $I = \lambda^{-1}A$ è principale. La norma di un generatore dividerebbe $4$ e $6$, quindi sarebbe $1$ o $2$. L'equazione $a^2 + 5b^2 = 2$ non ha soluzione. La norma $1$ darebbe $I = A$. Ma $A/I = \mathbb{F}_2$, quindi $I \ne A$.
:::

## Esercizi

::: solution exr:vlc-limits
Per $t = 0$ il primo punto ha limite $(0 : 0 : 1)$. Il secondo è $(t : 1 : t^2)$ dopo moltiplicazione per $t^2$, quindi il suo limite è $(0 : 1 : 0)$. Per $t = \infty$ il primo è $(1 : 1/t : 1/t^2)$ con limite $(1 : 0 : 0)$, e il secondo ha limite $(0 : 0 : 1)$.
:::

::: solution exr:vlc-reduction
Le componenti sono interi senza un fattore comune. Quindi le riduciamo e basta: $(0 : 0 : 1)$ modulo $2$, $(0 : 1 : 0)$ modulo $3$ e $(1 : 0 : 0)$ modulo $5$. Per la seconda parte risolvi le congruenze per ogni componente. Il vettore $(3, 1, 4)$ è $(1, 1, 0)$ modulo $2$ e $(0, 1, 1)$ modulo $3$.
:::

::: solution exr:vlc-diagonal-line
1. La diagonale è data da $k[x, y] \to k[x]$ con $x, y \mapsto x$. Il nucleo è $(x - y)$: modulo $x - y$ ogni polinomio è un polinomio in $x$.
2. Per la @prop:fpr-points questi punti sono i punti di $\operatorname{Spec}(\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}) = \operatorname{Spec}(\mathbb{C} \times \mathbb{C})$. Sono due, $(x^2 + 1, y - x)$ e $(x^2 + 1, y + x)$. Solo il primo contiene $x - y$. Quindi un punto sopra la coppia $(P, P)$ può non stare sulla diagonale.
:::

::: solution exr:vlc-closed-immersion
Un'immersione chiusa $f$ è affine, quindi è separata per la @prop:vlc-examples e la @prop:vlc-separated-rules. Su pezzi affini è $\operatorname{Spec} A/I \to \operatorname{Spec} A$, quindi è di tipo finito. È chiusa, perché è un omeomorfismo su un chiuso. Ogni cambio di base è un'immersione chiusa (@prop:fpr-immersions), quindi è chiuso anch'esso.

Un'immersione aperta $U \to X$ è propria esattamente quando $U$ è chiuso in $X$. Se è propria, allora l'immagine è chiusa. Se $U$ è aperto e chiuso, allora $U \to X$ è anche un'immersione chiusa.
:::

::: solution exr:vlc-composition
La diagonale di $X$ su $Z$ è la composizione
$$ X \xrightarrow{\ \Delta_{X/Y}\ } X \times_Y X \xrightarrow{\ i\ } X \times_Z X . $$
Sui punti a valori in $T$ l'insieme $(X \times_Y X)(T)$ è formato dalle coppie $(a, a')$ in $(X \times_Z X)(T)$ con $f(a) = f(a')$. Quindi $i$ è il cambio di base di $\Delta_{Y/Z} : Y \to Y \times_Z Y$ lungo $X \times_Z X \to Y \times_Z Y$. È un'immersione chiusa, perché $g$ è separato. Il primo morfismo è un'immersione chiusa, perché $f$ è separato. Le immersioni chiuse sono stabili per composizione (@prop:fpr-immersions).
:::

::: solution exr:vlc-two-planes
1. L'intersezione è il piano senza l'origine. Le sue funzioni sono $k[x, y]$, come per il piano. Se fosse affine, allora l'inclusione nel piano sarebbe un isomorfismo, ma l'origine manca. In uno schema separato su $k$ l'intersezione di due aperti affini è affine (@prop:vlc-affine-intersection). Quindi $X$ non è separato.
2. Sia $R = k[t]_{(t)}$, e sia $a$ il punto $(t, t)$ di $U_1 \cap U_2$ a valori in $k(t)$. Ha un sollevamento in $U_1$ e uno in $U_2$. Mandano il punto chiuso in origini diverse.
3. Sì. Lo schema $X$ è noetheriano, quindi ogni morfismo da $X$ è quasiseparato.
:::

::: solution exr:vlc-open-point
Sia $\pi$ un uniformizzante. Allora $K = R[1/\pi]$ è generato da un elemento. Le fibre hanno un punto e nessun punto, quindi il morfismo è quasifinito. L'immagine è il punto generico, e la sua chiusura è $\operatorname{Spec} R$. Quindi il morfismo non è chiuso.

Per un $R$ generale la risposta è no. Sia $K$ generato su $R$ da un numero finito di elementi. Hanno un denominatore comune $g \in R$, quindi $K = R_g$. Allora ogni primo non nullo di $R$ contiene $g$. Quindi basta trovare un anello di valutazione in cui i primi non nulli abbiano intersezione $(0)$.

Sia $K = k(x_1, x_2, x_3, \dots)$ con infinite variabili. Gli esponenti di un monomio sono una successione di interi con un numero finito di elementi non nulli. Confronta due successioni di questo tipo nell'ultima posizione in cui differiscono. Per un polinomio $f \ne 0$ sia $v(f)$ l'esponente più piccolo che compare in $f$, e sia $v(f/g) = v(f) - v(g)$. Questa è una valutazione, come nell'@ex:dede-lex, perché il prodotto dei termini minimi di $f$ e $g$ è il termine minimo di $fg$. Sia $R$ il suo anello di valutazione.

Sia $\mathfrak{p}_n$ formato da $0$ e da tutti gli $f$ con $v(f) > m\,v(x_n)$ per ogni intero $m$. Questo è un ideale primo di $R$, e contiene $x_{n + 1}$, quindi non è $0$. Sia $f \in R$ con $f \ne 0$, e siano tutte le componenti di $v(f)$ dopo la posizione $n$ uguali a $0$. Allora $v(f) \le m\,v(x_n)$ per qualche $m$, quindi $f \notin \mathfrak{p}_n$. Quindi l'intersezione di tutti gli $\mathfrak{p}_n$ è $(0)$.
:::

::: solution exr:vlc-proper-affine
Lo schema $\operatorname{Spec} A$ è di tipo finito su $k$, quindi $A = k[a_1, \dots, a_m]$. Sia $a$ uno degli $a_i$. L'omomorfismo $k[x] \to A$ con $x \mapsto a$ dà $\operatorname{Spec} A \to \mathbb{A}^1_k \subset \mathbb{P}^1_k$. Per la @prop:vlc-image l'immagine è chiusa in $\mathbb{P}^1_k$. Non contiene $\infty$, quindi è un insieme finito di punti chiusi di $\mathbb{A}^1_k$. Sia $g \in k[x]$ il prodotto dei loro polinomi monici. Allora $g(a)$ appartiene a ogni primo di $A$, quindi $g(a)^N = 0$ per qualche $N$. Quindi $a$ è intero su $k$. Un'algebra generata da un numero finito di elementi interi è un modulo finito.
:::

::: solution exr:vlc-image
1. Per l'@eq:vlc-graph $u$ è la composizione di un'immersione chiusa e di un cambio di base di $X \to S$, quindi è quasicompatto. Per il @thm:vlc-closed-image basta che $u(X)$ sia stabile per specializzazione. Sia $x \in X$ e sia $y'$ una specializzazione di $u(x)$. Per la @prop:vlc-valuation esiste un anello di valutazione $R$ di $\kappa(x)$ e $h : \operatorname{Spec} R \to Y$ tali che $h \circ j = u \circ i_x$ e $h$ manda il punto chiuso in $y'$. Sia $b$ la composizione di $h$ con $Y \to S$. Allora $(i_x, b)$ è un diagramma per $X \to S$, e ammette un sollevamento $c$, poiché $X \to S$ è proprio. I morfismi $u \circ c$ e $h$ coincidono nel punto generico, e $Y$ è separato. Quindi $u \circ c = h$ per la @prop:vlc-agree. Allora $y'$ è l'immagine con $u$ di un punto di $X$.
2. Per la @prop:vlc-image $u(X)$ con la sua struttura ridotta è proprio su $k$. È chiuso in $Y$, quindi è affine. Per l'@exr:vlc-proper-affine è lo spettro di un'algebra di dimensione finita, e questa ha un numero finito di punti.
:::

::: solution exr:vlc-cancel
Come nell'@eq:vlc-graph, $f$ è la composizione del grafico $X \to X \times_Z Y$ e della proiezione $X \times_Z Y \to Y$. Il grafico è un'immersione chiusa, perché $g$ è separato. La proiezione è un cambio di base di $g \circ f$, quindi è propria. Quindi $f$ è proprio per la @prop:vlc-proper-rules.

Per l'esempio sia $Y$ la retta con due origini, $g : Y \to \mathbb{A}^1_k$ il morfismo $t$, e $f$ l'inclusione di una delle due rette. Allora $g \circ f$ è l'identità. L'immagine di $f$ è aperta e densa, e non è $Y$. Quindi non è chiusa, e $f$ non è proprio.
:::

::: solution exr:vlc-g7
1. Ricopri $Y$ con aperti affini $V_i = \operatorname{Spec} A_i$. Allora $Y \times_k Y$ è ricoperto dai $\operatorname{Spec}(A_i \otimes_k A_j)$. L'anello $A_j$ si immerge in un prodotto finito di campi $K_l$. Quindi $A_i \otimes_k A_j$ si immerge nel prodotto degli anelli $A_i \otimes_k K_l$. Questi sono ridotti per la @prop:fpr-perfect, perché $k$ è perfetto. I punti chiusi sono le coppie di punti chiusi, poiché $\kappa = k$ in ciascuno di essi. In G7 il prodotto $Y_0 \times Y_0$ è ricoperto dalle varietà affini $(V_i)_0 \times (V_j)_0$, con anelli delle coordinate $A_i \otimes_k A_j$. Quindi i pezzi e il loro incollamento sono gli stessi, e $(Y \times_k Y)_0 = Y_0 \times Y_0$ come prevarietà per il @thm:schm-varieties. I chiusi di $Y_0 \times Y_0$ sono gli insiemi dei punti chiusi dei chiusi di $Y \times_k Y$ (@lem:schm-closed-points). Lo stesso ragionamento vale per $Y \times_k T$, dove $T$ è un secondo schema ridotto di tipo finito su $k$.

L'insieme $\Delta(Y)$ è localmente chiuso in $Y \times_k Y$ per la @prop:vlc-diagonal, e i suoi punti chiusi sono la diagonale di $Y_0 \times Y_0$. Se $\Delta(Y)$ è chiuso, allora la diagonale di $Y_0$ è chiusa. Viceversa sia la diagonale di $Y_0$ chiusa. Sia $W$ la chiusura di $\Delta(Y)$, e sia $F$ il chiuso di $Y \times_k Y$ i cui punti chiusi sono la diagonale di $Y_0$. I punti chiusi di $\Delta(Y)$ vi sono densi, quindi $W \subseteq F$. L'insieme $W \setminus \Delta(Y)$ è chiuso, perché $\Delta(Y)$ è aperto nella sua chiusura. Tutti i punti chiusi di $W$ stanno in $F$, quindi sono coppie diagonali, e appartengono a $\Delta(Y)$. Quindi il chiuso $W \setminus \Delta(Y)$ non ha punti chiusi, ed è vuoto.

2. Per la parte 1 $Y_0$ è una varietà. Si usa la definizione di varietà completa nella @sec:vspc-complete. Sia $T_0$ una varietà con schema $T$, e sia $C_0$ un chiuso di $Y_0 \times T_0$. È formato dai punti chiusi di un chiuso $C$ di $Y \times_k T$. L'immagine $D$ di $C$ in $T$ è chiusa. Un punto chiuso di $C$ va in un punto chiuso di $T$. Sia $t$ un punto chiuso di $D$. I punti di $C$ sopra $t$ formano un chiuso non vuoto di $Y \times_k T$, quindi contengono un punto chiuso. Quindi l'immagine di $C_0$ è l'insieme dei punti chiusi di $D$, ed è chiuso in $T_0$.
:::

::: solution exr:vlc-dvr-not-enough
1. Gli anelli $V_n = k[x^{1/n}]_{(x^{1/n})}$ sono anelli di valutazione discreta con uniformizzante $x^{1/n}$. Se $n$ divide $m$, allora $V_n \subseteq V_m$, e $V_m$ domina $V_n$. Ogni $f \in K^\times$ appartiene a qualche $k(x^{1/n})$, e $f$ o $f^{-1}$ appartiene a $V_n$. Quindi $V$ è un anello di valutazione di $K$. Sia $v(f) = \operatorname{ord}(f)/n$, con l'ordine in $V_n$. Questo non dipende da $n$, e i suoi valori sono tutti numeri razionali. Per $f \in V$ con $f \ne 0$ esiste un $N$ con $v(x^N) = N \ge v(f)$. Quindi $f$ divide $x^N$ in $V$, e ogni primo non nullo di $V$ contiene $x$. Inoltre $1/f = (x^N/f)\,x^{-N}$ appartiene a $V[1/x]$, quindi $K = V[1/x]$. Quindi $j$ è l'immersione aperta di $D(x)$, ed è di tipo finito.
2. Sia $D$ un anello di valutazione discreta con valutazione $w$ e campo delle frazioni $L$. Un diagramma è un omomorfismo $\varphi : K \to L$ con $\varphi(V) \subseteq D$. Per ogni $n$ si ha $w(\varphi(x)) = n \cdot w(\varphi(x^{1/n}))$. Quindi l'intero $w(\varphi(x))$ è divisibile per tutti gli $n$, ed è $0$. Allora $\varphi(x)$ è un'unità di $D$, e $\varphi(K) = \varphi(V[1/x]) \subseteq D$. Questo è un sollevamento, ed è l'unico, perché $D \to L$ è iniettivo.
3. L'immagine di $j$ è il punto generico, e non è chiusa. Oppure prendi il diagramma con l'anello $V$ e due identità: non ha sollevamento. L'anello $V$ non è noetheriano, poiché l'ideale degli elementi con $v > 0$ non è finitamente generato. Quindi la base non è localmente noetheriana. Tutte le altre ipotesi sono soddisfatte.
:::

::: solution exr:vlc-plane
Sia $w$ un'estensione. Sulla retta $\mathbb{A}^1_k \to \mathbb{A}^2_k$, $s \mapsto (s, 0)$, il morfismo è costante con valore $(1 : 0)$ per $s \ne 0$. Per la @prop:vlc-agree è costante su tutta la retta, quindi $w(0) = (1 : 0)$. Sulla retta $s \mapsto (0, s)$ ottieni $w(0) = (0 : 1)$. Questa è una contraddizione.

La dimostrazione del teorema si blocca in «un sollevamento in ogni punto mancante». L'anello locale nell'origine ha dimensione $2$. Non è un anello di valutazione, poiché né $x/y$ né $y/x$ vi appartengono.
:::

::: solution exr:vlc-valuations
Sia $K = k(t)$. L'anello locale nel punto generico è $K$. In un punto chiuso l'anello locale è una localizzazione di $k[t]$ o $k[1/t]$ in un primo non nullo, quindi è un anello di valutazione discreta con campo delle frazioni $K$.

Sia $V$ un anello di valutazione di $K$ con $k \subseteq V$. Il punto generico dà $a : \operatorname{Spec} K \to \mathbb{P}^1_k$. Poiché $\mathbb{P}^1_k$ è proprio su $k$, esiste esattamente un sollevamento $c : \operatorname{Spec} V \to \mathbb{P}^1_k$. Sia $x$ l'immagine del punto chiuso. Allora $V$ domina $O = \mathcal{O}_{\mathbb{P}^1_k, x}$. L'anello $O$ è un anello di valutazione, quindi $V = O$ per il ragionamento dopo l'@eq:vlc-domination. Se $\mathcal{O}_{\mathbb{P}^1_k, x} = \mathcal{O}_{\mathbb{P}^1_k, y} = V$, allora i morfismi canonici di $x$ e $y$ sono due sollevamenti per $V$. Sono uguali, quindi $x = y$.
:::

::: solution exr:vlc-curves-isomorphic
Sia $K$ il campo delle funzioni comune. Il punto generico di $C'$ dà un morfismo $\operatorname{Spec} K \to C'$ su $k$. L'anello locale di $C$ nel suo punto generico è $K$. Per il @lem:vlc-spread il morfismo si estende a un aperto non vuoto $U$ di $C$, e per il @thm:vlc-extend a un morfismo $u : C \to C'$. Allo stesso modo ottieni $u' : C' \to C$. La composizione $u' \circ u$ coincide con l'identità di $C$ nel punto generico, quindi è l'identità per la @prop:vlc-agree. Lo stesso vale per $u \circ u'$.
:::

::: solution exr:vlc-quasi-finite
Un morfismo proprio è separato, quindi il @thm:mph-zariski dà $f = g \circ j$ con un'immersione aperta $j : X \to \overline{X}$ e un morfismo finito $g$. Poiché $g$ è separato e $f$ è proprio, $j$ è proprio per l'@exr:vlc-cancel. Quindi $j(X)$ è aperto e chiuso in $\overline{X}$, e $j$ è un'immersione chiusa (@exr:vlc-closed-immersion). Le immersioni chiuse sono finite, e una composizione di morfismi finiti è finita.

Per l'esempio prendi l'unione disgiunta di $\mathbb{A}^1_k \setminus \{0\}$ e $\mathbb{A}^1_k$ con il suo morfismo in $\mathbb{A}^1_k$. Le fibre hanno uno o due punti. La parte $\mathbb{A}^1_k \setminus \{0\}$ è chiusa, e la sua immagine non è chiusa. Quindi il morfismo non è finito.
:::

::: solution exr:vlc-random
Moltiplica per un denominatore comune e dividi per il massimo comun divisore.

```go file=examples/G13/limits/limits.go region=primitive
// Primitive returns integers without a common factor that give the same point of projective space over Q as a.
func Primitive(a []*big.Rat) []*big.Int {
    d, g := big.NewInt(1), new(big.Int)
    for _, x := range a { // d becomes a common denominator
        d.Mul(d, new(big.Int).Div(x.Denom(), new(big.Int).GCD(nil, nil, d, x.Denom())))
    }
    z := make([]*big.Int, len(a))
    for i, x := range a {
        z[i] = new(big.Int).Mul(x.Num(), new(big.Int).Div(d, x.Denom()))
        g.GCD(nil, nil, g, new(big.Int).Abs(z[i]))
    }
    for i := range z {
        z[i].Quo(z[i], g)
    }
    return z
}
```

La riduzione di questo vettore non è $0$ modulo alcun primo. Il test `TestReduceCommonDenominator` esegue $1000$ confronti e non trova differenze. In generale i due vettori differiscono per un fattore in $\mathbb{F}_p^\times$. Il primo è un multiplo del secondo per un numero razionale che è un'unità in $\mathbb{Z}_{(p)}$. Quindi il test confronta i prodotti $a_ib_j$ e $a_jb_i$ modulo $p$, e verifica che entrambi i vettori non siano $0$.
:::

::: solution exr:vlc-lean
In Mathlib `IsProper` estende le tre classi `IsSeparated`, `UniversallyClosed` e `LocallyOfFiniteType`. La condizione mancante «quasicompatto» è una conseguenza della seconda. Per la prima parte la diagonale di un monomorfismo è un isomorfismo, come nella @prop:vlc-examples. Per la seconda parte ogni cambio di base `f'` è un'immersione chiusa, quindi è un'applicazione chiusa.

```lean
import Mathlib.AlgebraicGeometry.Morphisms.Proper

open AlgebraicGeometry CategoryTheory Limits

theorem isProper_of_isClosedImmersion' {X Y : Scheme} (f : X ⟶ Y) [IsClosedImmersion f] :
    IsProper f := by
  have separated : IsSeparated f :=
    ⟨by
      -- a closed immersion is a monomorphism, so its diagonal is an isomorphism
      have : IsIso (pullback.diagonal f) := inferInstance
      infer_instance⟩
  have closed : UniversallyClosed f :=
    ⟨fun _ _ _ _ f' h ↦
      have : IsClosedImmersion f' := MorphismProperty.of_isPullback h.flip inferInstance
      f'.isClosedEmbedding.isClosedMap⟩
  have finiteType : LocallyOfFiniteType f := inferInstance
  exact { separated, closed, finiteType with }
```
:::
