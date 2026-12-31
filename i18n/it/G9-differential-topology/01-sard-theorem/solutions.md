---
title: Soluzioni
source: content/G9-differential-topology/01-sard-theorem/solutions.md
source_hash: "b365b6a6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:msrd-opening
1. Vale $df = 2x(y - 1) \, dx + x^2 \, dy$. Questa è $0$ esattamente per $x = 0$. Quindi i punti critici formano la retta $x = 0$ e l'unico valore critico è $0$.
2. La funzione di Cantor è continua ma non di classe $C^1$. Nei punti di $K$ i suoi rapporti incrementali non sono limitati, perché su un intervallo di passo $n$ essa cresce di $2^{-n}$ su una lunghezza $3^{-n}$. Quindi i punti di $K$ non sono punti critici di una funzione di classe $C^1$.
3. Sì. Una funzione costante è un esempio. Una funzione che è costante solo su un certo insieme aperto ne è un altro.
:::

::: answer chk:msrd-small-sets
1. Sì. Siano $x, y \in A$ con $x \neq y$. Allora $|x^2 - y^2| = (x + y)|x - y|$. Se $1/j$ è il più grande dei due numeri, allora $|x - y| \geq \frac1j - \frac{1}{j+1} \geq \frac{1}{2j^2}$. Quindi per $|x - y| < \delta$ si ha $x + y \leq 2/j \leq 2\sqrt{2\delta}$. Questo è al più $\varepsilon$ per $\delta$ piccolo.
2. Per un insieme arbitrario le fette possono avere misura nulla mentre l'insieme no: l'assioma di scelta dà un tale insieme, anche con al più un punto in ogni fetta. La dimostrazione usa il @lem:pou-fubini, che richiede insiemi compatti: un ricoprimento di una fetta compatta con scatole aperte copre anche tutte le fette vicine.
3. Circa $s$ quadrati, a meno di un fattore costante. Se $|f(x) - f(y)| \leq \varepsilon|x - y|$, allora la somma delle lunghezze delle immagini è al più una costante per $s \cdot \varepsilon/s = \varepsilon$. Quindi l'esponente $1$ basta.
:::

::: answer chk:msrd-flat
1. La funzione $xy$ si annulla su $A$, e $d(xy) = y \, dx + x \, dy$ è $0$ solo nell'origine. Sia $f$ una qualsiasi funzione di classe $C^1$ che si annulla su $A$. Tutte e due le derivate parziali sono $0$ nell'origine. Quindi $A''$ è l'origine e $A'$ è il resto.
2. Nessun punto di $K$ è isolato. Quindi $A' = \varnothing$ in tutti e due i passi dell'induzione, e i pezzi sono $K \cap B_i$ con intervalli compatti $B_i$ e inclusioni $\psi_i$. Tutti i punti di $\mathbb{Z}$ sono isolati, quindi $A_0 = \mathbb{Z}$ e non ci sono altri pezzi.
3. Nell'integrazione lungo il segmento da $y$ a $x$. Il segmento deve appartenere a $B_i$, poiché $\psi_i$ è definita solo lì.
:::

::: answer chk:msrd-theorem
1. Per $\det$ abbiamo $m = 9$ e $n = 1$, quindi $k = 9$. Per $\mathbb{R}^9 \to \mathbb{R}^8$ due derivate sono sufficienti.
2. Nell'uso del @lem:msrd-slices. L'immagine $f(S_r \cap V)$ deve essere un'unione numerabile di insiemi compatti.
3. Nell'origine $df = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ ha rango $1$. Negli altri punti critici la seconda colonna è $0$ e la prima no, quindi il rango è ancora $1$.
4. L'esponente è $k - 1 = 1$, e $kn - m = 4 - 3 = 1$.
:::

::: answer chk:msrd-sharp
1. Per $C$ gli intervalli hanno lunghezza $\frac14 \cdot \frac13 = \frac1{12}$ e le lacune $\frac14 \cdot \frac1{12} = \frac1{48}$. Per $K$ le lunghezze sono $\frac19$ e $\frac1{27}$.
2. Vale $1 = 0 + 1$. Per $\frac54$ prendi $1$ e $\frac14$. Il numero $\frac14 = 2\sum_{j \geq 1} 9^{-j}$ ha cifre $0, 2, 0, 2, \dots$ in base tre, quindi sta in $K$.
3. Allora $C = K$, tutte le pendenze sono $1$ e il massimo della derivata su ogni lacuna è $2$. La derivata $G$ non è continua nei punti di $C$. Le pendenze devono tendere a $0$.
4. No. Il punto $(x, y)$ è critico esattamente quando $g'(x) = g'(y) = 0$. Questo include tutti gli $x, y$ fuori da $(0, 1)$, dove $g$ è costante.
5. Poni $P = \frac1t + \frac1{1-t} = \frac{1}{t(1-t)}$. Allora $P^2 = w^2 + 4P$, quindi $P = 2 + \sqrt{w^2 + 4}$. Quindi $-w' = \frac1{t^2} + \frac1{(1-t)^2} = P^2 - 2P = w^2 + 4 + 2\sqrt{w^2 + 4}$, e $h' = -w'/\bigl(4\cosh^2(w/2)\bigr)$. Usa $2\cosh^2(w/2) = 1 + \cosh w \geq 2 + w^2/2$ e $\sqrt{w^2 + 4} \leq 2 + w^2/4$. Danno $h' \leq (8 + \frac32 w^2)/(4 + w^2) \leq 2$. Per $t = \frac12$ abbiamo $w = 0$ e $h' = 2$.
:::

::: answer chk:msrd-boundary
1. Siano $q_1, q_2, \dots$ i numeri razionali. Sia $f$ una funzione liscia con $f(x) = q_j$ vicino a $x = j$, e fra questi punti si collega alle costanti con funzioni a gradino. Ogni numero razionale è un valore critico. I valori regolari sono densi e non contengono alcun numero razionale, quindi non formano un insieme aperto.
2. Per $c \neq \pm 1$. I punti critici di $\partial f$ sulla circonferenza sono $(\pm 1, 0)$, con valori $\pm 1$. Per $|c| < 1$ la controimmagine è un segmento con due estremi, e per $|c| > 1$ è vuota. Per $c = \pm 1$ è un singolo punto della circonferenza. Un punto è una varietà senza bordo, ma $f^{-1}(c) \cap \partial X$ è questo punto.
3. $M_c = f^{-1}([0, c])$ è la controimmagine di un insieme compatto (vuoto per $c < 0$).
:::

::: answer chk:msrd-whitney
1. Se $F$ è propria, la sua immagine è chiusa (per il @thm:sie-proper-embedding). Supponi che l'immagine sia chiusa e sia $L \subseteq \mathbb{R}^N$ compatta. Allora $L \cap F(M)$ è compatta e $F$ è un omeomorfismo su $F(M)$. Quindi $F^{-1}(L)$ è compatta.
2. Per esempio $(x, y) \mapsto \bigl( x, y, 1/(1 - x^2 - y^2) \bigr)$, una coppa che sale all'infinito sopra la circonferenza unitaria.
3. I supporti delle funzioni di una famiglia sono disgiunti, quindi vicino a ogni punto la somma è un'unica applicazione. Con una famiglia le applicazioni di due strati vicini si sommerebbero dove si sovrappongono, e una somma di due immersioni iniettive non è per forza un'immersione iniettiva.
4. Nella funzione di esaurimento. Esiste perché $M$ ammette un ricoprimento numerabile di insiemi con chiusura compatta. Anche l'uso della @prop:pou-mini-sard richiede una quantità numerabile di carte.
:::

::: answer chk:msrd-computing
1. Il punto $\frac12$ è il punto medio della lacuna $(\frac14, \frac34)$ del passo $0$. Con $t = \frac12$ ottieni $g(\frac12) = \frac13(1 + \frac12) = \frac12$ e $g'(\frac12) = s_0 h'(\frac12) = \frac23 \cdot 2 = \frac43$.
2. Si integra la derivata seconda lungo il segmento da $p$ a $z$. Poiché $df_p = 0$, si ha $|df_z| \leq B|z - p| \leq Bh$. Per $q$ sul segmento si ottiene nello stesso modo $|df_q| \leq B|q - p|$. Una seconda integrazione dà $|f(z) - f(p)| \leq \frac12 B|z - p|^2$.
3. Un punto critico non degenere è isolato, quindi sul toro ce ne sono solo un numero finito. Vicino a un tale punto $p$ vale $|df_z| \geq a|z - p|$, con un unico $a > 0$ per tutti. Fuori da questi intorni $|df|$ ha un minimo positivo, perché il toro è compatto. Quindi per $s$ grande tutti i punti marcati $z$ stanno negli intorni, e ognuno ha distanza al più $Bh/a$ da un punto critico $p$. Allora $|f(z) - f(p)| \leq \frac12 B(Bh/a)^2$, e l'intervallo attorno a $f(z)$ ha lunghezza $Bh^2$. Tutti e due sono costanti moltiplicate per $h^2$, cioè costanti moltiplicate per $1/s^2$.
:::

## Esercizi

::: solution exr:msrd-cubic
Vale $df = (3x^2 - 3) \, dx + 2y \, dy$. I punti critici sono $(1, 0)$ e $(-1, 0)$, con valori $-2$ e $2$. Quindi $f \leq c$ è una varietà con bordo per ogni $c \neq \pm 2$ per la @prop:msrd-sublevel.
:::

::: solution exr:msrd-constant
Sia $\dim N \geq 1$. Allora $df_p = 0$ non è suriettiva, quindi ogni punto di $M$ è critico. C'è un solo valore critico. Se $\dim N = 0$, allora $df_p$ è suriettiva sullo spazio $\{0\}$ e non ci sono punti critici. Il teorema richiede $k \geq \max(m - n + 1, 1)$, ed $f$ è liscia, quindi è di ogni classe.
:::

::: solution exr:msrd-saddle
L'unico punto critico è l'origine, con valore $0$. Quindi tutti i $c \neq 0$ sono regolari. Per $c > 0$ il livello è un'iperbole con un ramo in $x > 0$ e uno in $x < 0$. Per $c < 0$ i rami stanno in $y > 0$ e in $y < 0$. Il livello $0$ è formato dalle due rette $y = \pm x$. Non è una varietà. Un piccolo intorno connesso dell'origine al suo interno si spezza in quattro parti se si toglie l'origine, e un intervallo si spezza in due.
:::

::: solution exr:msrd-determinant
Per $\det = x_{11}x_{22} - x_{12}x_{21}$ le derivate parziali sono $x_{22}, -x_{21}, -x_{12}, x_{11}$. Sono tutte $0$ solo nella matrice $0$. Quindi $0$ è l'unico valore critico, e $\det^{-1}(c)$ è una sottovarietà di dimensione $3$ per ogni $c \neq 0$. Per $c = 0$ solo le matrici di rango $1$ formano una sottovarietà di dimensione $3$.
:::

::: hint exr:msrd-line
Siano $R, \varepsilon > 0$ e sia $E_j$ l'insieme dei punti $x \in [-R, R]$ tali che $|f(y) - f(x)| \leq \varepsilon|y - x|$ ogni volta che $|y - x| < 1/j$. Dimostra che $E_j$ è chiuso. Quanto può essere grande l'immagine di $E_j$?
:::

::: solution exr:msrd-line
Prendi $R$, $\varepsilon$ e $E_j$ dal suggerimento. La funzione $f$ è continua. Sia $x_i \in E_j$ con $x_i \to x$, e sia $|y - x| < 1/j$. Allora $|y - x_i| < 1/j$ per $i$ abbastanza grande, e il limite di $|f(y) - f(x_i)| \leq \varepsilon|y - x_i|$ mostra che $x \in E_j$. Quindi $E_j$ è compatto, e lo è anche $f(E_j)$.

Taglia $[-R, R]$ in intervalli $I$ di lunghezza minore di $1/j$. Per $x, y \in E_j \cap I$ si ha $|f(x) - f(y)| \leq \varepsilon|x - y|$. Quindi $f(E_j \cap I)$ è contenuto in un intervallo di lunghezza $\varepsilon|I|$, e $f(E_j)$ ha lunghezza al più $2R\varepsilon$.

Se $|x| \leq R$ e $f'(x) = 0$, allora $x \in E_j$ per un certo $j$. Gli insiemi soddisfano $E_1 \subseteq E_2 \subseteq \cdots$. Quindi i valori in questione stanno nell'unione crescente degli insiemi compatti $f(E_j)$. Per l'additività numerabile della misura di Lebesgue questa unione ha misura al più $2R\varepsilon$. Qui $\varepsilon$ è arbitrario, quindi i valori nei punti di $[-R, R]$ hanno misura nulla. Prendi l'unione per $R = 1, 2, \dots$
:::

::: solution exr:msrd-square-curve
1. Sia $|\gamma'| \leq L$ con $L > 0$. Dividi $[0, 1]$ in $s$ parti uguali. L'immagine di ogni parte sta in un quadrato di lato $2L/s$. L'area totale è al più $s \cdot 4L^2/s^2 = 4L^2/s$, e questa tende a $0$.
2. Se due punti di $K$ hanno distanza minore di $3^{-2n}$, allora le loro prime $2n$ cifre coincidono. Allora le prime $n$ cifre di tutte e due le coordinate delle immagini coincidono e ogni coordinata varia al più di $2^{-n}$. Quindi l'applicazione è continua su $K$. È suriettiva su $[0, 1]^2$, poiché ogni numero in $[0, 1]$ ha uno sviluppo binario. Su ogni intervallo complementare $(a, b)$ di $K$ prendi l'applicazione lineare con i valori dati in $a$ e $b$. I suoi valori stanno nel quadrato, che è convesso. Il prolungamento è continua in ogni punto di $K$. Vicino a un tale punto, tutti i valori nei punti di $K$ sono vicini al valore in quel punto. Su un intervallo complementare breve vicino al punto, i valori stanno sul segmento tra due di essi. In un estremo di un intervallo complementare l'applicazione lineare ha il limite corretto.
:::

::: solution exr:msrd-middle-parts
Considera due intervalli di passo $n$ con lunghezza $\ell = r^n$ e primi punti $a$ e $b$. La loro somma è l'intervallo $[a + b, a + b + 2\ell]$. Le somme delle loro parti di passo $n + 1$ iniziano in $a + b$, in $a + b + (1 - r)\ell$ (due volte) e in $a + b + 2(1 - r)\ell$. Hanno lunghezza $2r\ell$.

Sia $r \geq \frac13$. Allora $2r \geq 1 - r$, quindi questi tre intervalli coprono $[a + b, a + b + 2\ell]$. Sia $c \in [0, 2]$. Passo dopo passo troviamo intervalli $I_n$ e $J_n$ di passo $n$ tali che $c \in I_n + J_n$, $I_{n+1} \subseteq I_n$ e $J_{n+1} \subseteq J_n$. I punti comuni $x$ degli $I_n$ e $y$ dei $J_n$ stanno in $K_r$. Vale $|x + y - c| \leq 2r^n$ per ogni $n$, quindi $x + y = c$.

Sia $r < \frac13$. A ogni passo un intervallo di somme viene sostituito da tre. Quindi $K_r + K_r$ è contenuto in $3^n$ intervalli di lunghezza $2r^n$. La lunghezza totale $2(3r)^n$ tende a $0$.
:::

::: solution exr:msrd-onto
L'immagine ha misura nulla (@sec:msrd-small-sets). La varietà $N$ non è vuota, quindi contiene un dominio di carta, la cui immagine è un aperto di $\mathbb{R}^n$ e non ha misura nulla. Quindi l'immagine non è $N$. La dimostrazione ricopre $M$ con una quantità numerabile di carte, e qui si usa che $M$ è a base numerabile. Sia $M$ l'insieme $\mathbb{R}$ con la topologia discreta. Soddisfa le altre condizioni per essere una varietà di dimensione $0$. L'identità $M \to \mathbb{R}$ è localmente costante, quindi è liscia, ed è suriettiva.
:::

::: solution exr:msrd-polynomial
La derivata ha grado $d - 1$ e non è $0$, quindi ha al più $d - 1$ radici. Per $d$ pari la derivata ha grado dispari e una radice, quindi esiste un valore critico. Per $d$ dispari il polinomio $x^d + x$ ha derivata $dx^{d-1} + 1 > 0$ e nessun valore critico. Quindi la risposta è: per $d$ pari. Per il grado $4$ prendi la derivata $12x(x - 1)(x + 2) = 12x^3 + 12x^2 - 24x$. Il polinomio $3x^4 + 4x^3 - 12x^2$ ha i valori critici $0$ in $0$, $-5$ in $1$ e $-32$ in $-2$.
:::

::: solution exr:msrd-shifts
Sia $C_j \subseteq \mathbb{R}^n$ l'insieme dei valori critici di $f_j$. Ha misura nulla, e così anche ogni insieme $C_j - q$ con $q \in \mathbb{Q}^n$. Le coppie $(j, q)$ sono numerabili. Quindi l'unione degli insiemi $C_j - q$ ha misura nulla e esiste un punto $a$ esterno ad essa. Allora $a + q \notin C_j$ per ogni $j$ e $q$. Per una funzione $f \colon M \to \mathbb{R}$ tutti i livelli $a + j$ con $j \in \mathbb{Z}$ sono regolari. Dividono $M$ nei pezzi $a + j \leq f \leq a + j + 1$. Per la @prop:msrd-sublevel, per $f$ e per $-f$ ogni pezzo è una varietà con bordo, poiché i suoi due livelli sono disgiunti.
:::

::: hint exr:msrd-sum-of-m
Nella parte 1 considera tutti gli esponenti $i - mn$. Nella parte 2 confronta la lunghezza di un intervallo di passo $n$ di $K_i$ con $2^{-mn}$ e parti dalla derivata di ordine più alto.
:::

::: solution exr:msrd-sum-of-m
1. Per $0 \leq i \leq m - 1$ e $n \geq 1$ il numero $mn - i$ assume ogni valore $1, 2, 3, \dots$ esattamente una volta. Quindi gli elementi di $K_0 + \dots + K_{m-1}$ sono le somme $\sum_{j \geq 1} \varepsilon_j 2^{-j}$ con $\varepsilon_j \in \{0, 1\}$. Per lo sviluppo binario questi sono i numeri in $[0, 1]$.
2. Se $\varepsilon_1, \dots, \varepsilon_n$ sono fissi, gli altri termini hanno somme comprese tra $0$ e $\kappa_n = \sum_{j > n} 2^{i - mj} = 2^{i - mn}/(2^m - 1)$. Quindi $K_i$ è un insieme di Cantor in $[0, \kappa_0]$ con $2^n$ intervalli di lunghezza $\kappa_n$ al passo $n$. La lacuna del passo $n$ sta tra le somme con $\varepsilon_{n+1} = 0$ e con $\varepsilon_{n+1} = 1$. Ha lunghezza
$$ d_n = 2^{i - m(n+1)} - \kappa_{n+1} = 2^{i - m(n+1)} \, \frac{2^m - 2}{2^m - 1} , \qquad 0 < d_n \leq 2^{-mn} . $$
   Sia $b_n = 2^{-n}/((n+1)(n+2))$ la lunghezza delle lacune del passo $n$ di $C$, e sia $h$ il gradino liscio del @lem:msrd-cantor-function. Per $1 \leq j \leq m - 1$ sia $G_j$ uguale a $0$ su $C$ e fuori da $[0, 1]$. Su una lacuna $(a, b)$ del passo $n$ sia
$$ G_j(x) = d_n b_n^{-j} \, h^{(j)}\Bigl( \frac{x - a}{b_n} \Bigr) . $$
   Con $c_j = \max |h^{(j)}|$ si ha
$$ |G_j| \leq c_j 2^{-mn} \bigl( 2^n(n+1)(n+2) \bigr)^j \leq c_j 2^{-n} \bigl( (n+1)(n+2) \bigr)^{m-1} $$
   su questa lacuna, e questa quantità tende a $0$ per $n \to \infty$. Le derivate di $h$ tendono a $0$ agli estremi $0$ e $1$. Quindi $G_j$ è continua, con lo stesso argomento della dimostrazione del @lem:msrd-cantor-function.

Sia $g_i(x) = \int_0^x G_1$. Allora $g_i$ è di classe $C^1$ con $g_i' = G_1$. Per $1 \leq j \leq m - 2$ si ha $G_j(x) = \int_0^x G_{j+1}$. In ogni lacuna $G_{j+1}$ è la derivata di $G_j$, e il suo integrale su una lacuna è $0$, poiché $G_j$ tende a $0$ a tutte e due le estremità. Poiché $C$ ha misura nulla, solo la lacuna che contiene $x$ dà un contributo, ed è $G_j(x)$. Quindi $G_j$ è di classe $C^1$ con derivata $G_{j+1}$. Quindi $g_i$ è di classe $C^{m-1}$, e le sue derivate degli ordini $1, \dots, m - 1$ sono $0$ su $C$. L'integrale di $G_1 \geq 0$ su una lacuna di passo $n$ è $d_n$. Gli intervalli di passo $n$ di $K_i$ hanno lunghezza totale $2^n\kappa_n \to 0$. Quindi, come nella dimostrazione del lemma, $g_i$ manda ogni punto di $C$ nel punto di $K_i$ con lo stesso indirizzo, e $g_i(C) = K_i$.
3. Sia $f(x) = g_0(x_1) + g_1(x_2) + \dots + g_{m-1}(x_m)$. È di classe $C^{m-1}$. Tutte le sue derivate parziali di ordine $1$ sono $0$ su $C^m = C \times \dots \times C$, e $f(C^m) = K_0 + \dots + K_{m-1} = [0, 1]$.
:::

::: hint exr:msrd-planes
Un piano con versore normale $a$ è tangente a $S$ in $p$ esattamente quando $a$ è normale a $S$ in $p$ e $c = p \cdot a$. Quante sono queste coppie?
:::

::: solution exr:msrd-planes
1. Sia $f_a \colon S \to \mathbb{R}$, $f_a(p) = p \cdot a$. Per il teorema di Sard quasi ogni $c$ è un valore regolare. Allora $f_a^{-1}(c)$ è vuoto oppure una curva liscia (@thm:sie-regular-level-set), ed è l'intersezione di $S$ con il piano.
2. Il piano di $(a, c)$ è tangente a $S$ in $p$ esattamente quando $p \cdot a = c$ e $a \perp T_pS$. Copri $S$ con una quantità numerabile di insiemi aperti $V_i$, ognuno dotato di un campo normale unitario liscio $\nu_i$. Allora le coppie in questione sono i punti delle immagini delle applicazioni
$$ V_i \to S^2 \times \mathbb{R} , \qquad p \mapsto \bigl( \pm\nu_i(p), \, \pm p \cdot \nu_i(p) \bigr) . $$
Questa è una quantità numerabile di applicazioni lisce da superfici a una varietà di dimensione $3$. Per la @prop:pou-mini-sard le immagini hanno misura nulla.
:::

::: solution exr:msrd-one-more
1. Se $M = \varnothing$, non c'è nulla da dimostrare. Sia $\rho$ una funzione di esaurimento liscia (@prop:pou-exhaustion). L'applicazione $(F, \rho) \colon M \to \mathbb{R}^{N+1}$ è iniettiva e il suo differenziale è iniettivo, perché $F$ ha queste proprietà. La controimmagine di un insieme compatto è un sottoinsieme chiuso di un insieme compatto del tipo $\rho \leq R$, quindi è compatta. Un'immersione propria iniettiva è un embedding con immagine chiusa (@thm:sie-proper-embedding).
2. L'inclusione è un embedding. Supponi che $F \colon \mathbb{R}^2 \setminus \{0\} \to \mathbb{R}^2$ sia un embedding con immagine chiusa. Le dimensioni coincidono, quindi $F$ è un diffeomorfismo locale e l'immagine è aperta. È anche chiusa e non vuota, quindi coincide con $\mathbb{R}^2$. Allora $\mathbb{R}^2 \setminus \{0\}$ sarebbe omeomorfo a $\mathbb{R}^2$. Questo è falso, poiché solo uno dei due è semplicemente connesso.
:::

::: hint exr:msrd-dense-embeddings
Parti da $(f, e) \colon M \to \mathbb{R}^{N+q}$, dove $e \colon M \to \mathbb{R}^q$ è un embedding, e rimuovi le ultime coordinate una dopo l'altra. Per un passo, sia $(g, s) \colon M \to \mathbb{R}^{N'} \times \mathbb{R}$ un'immersione iniettiva con $N' \geq 2n + 1$. Per quali $a \in \mathbb{R}^{N'}$ l'applicazione $g + sa$ non è un'immersione iniettiva?
:::

::: solution exr:msrd-dense-embeddings
Sia $(g, s) \colon M \to \mathbb{R}^{N'} \times \mathbb{R}$ un'immersione iniettiva con $N' \geq 2n + 1$. Mostriamo che $g + sa$ è un'immersione iniettiva per quasi tutti gli $a \in \mathbb{R}^{N'}$.

*Iniettiva.* Sia $g(p) + s(p)a = g(q) + s(q)a$ con $p \neq q$. Se $s(p) = s(q)$, allora $g(p) = g(q)$, il che è impossibile. Quindi $a = -(g(p) - g(q))/(s(p) - s(q))$. Questi vettori formano l'immagine di un'applicazione liscia sull'insieme aperto $s(p) \neq s(q)$ di $M \times M$, che ha dimensione $2n < N'$. L'immagine ha misura nulla.

*Immersione.* Sia $dg(v) + ds(v)a = 0$ con $v \neq 0$. Se $ds(v) = 0$, allora $dg(v) = 0$, il che è impossibile. Quindi possiamo scalare $v$ in modo che $ds(v) = 1$, e allora $a = -dg(v)$. La funzione $ds$ su $TM$ ha $1$ come valore regolare, perché la sua derivata lungo la semiretta per $v$ lì è $1$. Quindi i vettori con $ds(v) = 1$ formano una varietà di dimensione $2n - 1 < N'$ (per $n = 0$ non ce ne sono). La sua immagine con $v \mapsto -dg(v)$ ha misura nulla.

Cominciamo ora con $(f, e) \colon M \to \mathbb{R}^{N+q}$. È un'immersione iniettiva, perché $e$ lo è (@prop:pou-compact-embedding). Rimuoviamo l'ultima coordinata $q$ volte. A ogni passo il nuovo codominio ha dimensione almeno $N \geq 2n + 1$, quindi esiste un buon $a$ piccolo quanto vogliamo. Le funzioni sono limitate sulla varietà compatta $M$. Quindi a ogni passo le prime $N$ coordinate variano di un vettore di lunghezza minore di $\varepsilon/q$. Alla fine otteniamo un'immersione iniettiva $F \colon M \to \mathbb{R}^N$ con $|F - f| < \varepsilon$. Poiché $M$ è compatta, $F$ è propria e quindi è un embedding (@thm:sie-proper-embedding).
:::

::: solution exr:msrd-connected
1. La funzione $f$ è continua, quindi $f(A)$ è connesso, cioè un intervallo, un punto o vuoto. Per il @thm:msrd-morse-sard con $n = 1$ e $k = m$ ha misura nulla. Quindi contiene al più un punto.
2. Sia $\gamma \colon [0, 1] \to U$ una curva continua con immagine $A$ e lunghezza $L$. Esiste un $r > 0$ tale che l'insieme $B$ dei punti a distanza al più $r$ da $A$ sia un sottoinsieme compatto di $U$. Su $B$ la derivata $df$ è uniformemente continua. Sia $\varepsilon > 0$ e sia $0 < \delta < r$ tale che $|df_z| \leq \varepsilon$ se $z$ ha distanza minore di $\delta$ da un punto di $A$. Per $x, y \in A$ con $|x - y| < \delta$ il segmento da $x$ a $y$ sta in questa regione, quindi $|f(x) - f(y)| \leq \varepsilon|x - y|$. Prendi $0 \leq t < t' \leq 1$ e i punti $t = t_0 < \dots < t_l = t'$ con $|\gamma(t_j) - \gamma(t_{j-1})| < \delta$. Allora
$$ |f(\gamma(t')) - f(\gamma(t))| \leq \varepsilon \sum_{j=1}^{l} |\gamma(t_j) - \gamma(t_{j-1})| \leq \varepsilon L . $$
   Qui $\varepsilon$ è arbitrario, quindi $f$ è costante su $A$.
:::

::: hint exr:msrd-hoelder
Ripeti la dimostrazione del @lem:msrd-flat. Dimostra che le funzioni di classe $C^{k,\beta}$ che si annullano su $A$ soddisfano $|f(\psi_i(x))| \leq c|x - y|^{k+\beta}$ sui pezzi. A quale classe appartiene la funzione $h$ del teorema della funzione implicita?
:::

::: solution exr:msrd-hoelder
Per $k = 0$ sia $C^{0,\beta}$ l'insieme delle funzioni che soddisfano una condizione di Hölder con esponente $\beta$ vicino a ogni punto. Su un insieme compatto $L$ una funzione di questo tipo soddisfa $|f(x) - f(y)| \leq c|x - y|^\beta$ per una costante. Per punti vicini la disuguaglianza segue da un ricoprimento finito, mentre per gli altri punti segue dalla limitatezza di $f$ su $L$.

*Una forma del lemma.* Affermazione: per tutti $m, k \geq 0$ e ogni $A \subseteq U \subseteq \mathbb{R}^m$ esistono pezzi $A_i$ ed embedding $\psi_i$ come nel @lem:msrd-flat con questa proprietà. Ogni $f$ di classe $C^{k,\beta}$ su $U$ con $f = 0$ su $A$ ha costanti $c_i$ tali che
$$ |f(\psi_i(x))| \leq c_i|x - y|^{k+\beta} \qquad \text{per tutti gli } x, y \in B_i \text{ con } \psi_i(y) \in A_i . $$
Ripercorriamo la dimostrazione del @lem:msrd-flat con questa classe $\mathcal{F}$ di funzioni. Il caso $m = 0$ è identico. Per $k = 0$ l'affermazione è la condizione di Hölder su $B_i$. Nel passo i punti di $A''$ non richiedono modifiche: le derivate parziali sono di classe $C^{k-1,\beta}$ e si annullano su $A''$, quindi sono al più $c|z - y|^{k-1+\beta}$ lungo $\psi_i$. L'integrale sul segmento dà $c'|x - y|^{k+\beta}$.

Per i punti di $A'$ abbiamo bisogno che $f \circ \varphi$ sia di classe $C^{k,\beta}$, dove $\varphi(w) = (w, h(w))$. La somma e il prodotto di funzioni di classe $C^{j,\beta}$ sono di questa classe, e lo è anche $1/u$ per $u \neq 0$. Se $u$ è di classe $C^{0,\beta}$ e $\varphi$ è di classe $C^1$, allora $u \circ \varphi$ è di classe $C^{0,\beta}$. Per la regola della catena e per induzione su $j$, la funzione $u \circ \varphi$ è di classe $C^{j,\beta}$ se $u$ e $\varphi$ lo sono, per $j \geq 1$. Per la funzione $h$ abbiamo
$$ \partial_i h(w) = -\frac{\partial_i g(w, h(w))}{\partial_m g(w, h(w))} , \qquad 1 \leq i \leq m - 1 . $$
Le derivate parziali di $g$ sono di classe $C^{k-1,\beta}$, e $h$ è di classe $C^1$. Se $h$ è di classe $C^{j,\beta}$ per un certo $1 \leq j \leq k - 1$, oppure se $j = 0$, allora il secondo membro è di classe $C^{j,\beta}$. Quindi $h$ è di classe $C^{j+1,\beta}$. Dopo $k$ passi, $h$ è di classe $C^{k,\beta}$. Questo dimostra l'enunciato.

*I valori.* Ora siano $f$ e $A$ come nell'esercizio. Le funzioni $\partial_j f$ sono di classe $C^{k-1,\beta}$ e si annullano su $A$. Applica l'affermazione con $k - 1$. L'insieme numerabile $A_0$ ha un'immagine numerabile. Sia $A_i$ un altro pezzo con $\psi = \psi_i$ e $B = B_i$. L'integrazione come nell'@eq:msrd-rank-zero dà
$$ |f(\psi(x)) - f(\psi(y))| \leq c|x - y|^{k+\beta} \qquad \text{per } x, y \in B , \ \psi(x), \psi(y) \in A_i . $$
Esiste un $\mu > 0$ tale che $|\psi(x) - \psi(y)| \geq \mu|x - y|$ per ogni $x, y \in B$. Altrimenti esistono $x_l \neq y_l$ in $B$ con $|\psi(x_l) - \psi(y_l)|/|x_l - y_l| \to 0$. Passando a sottosuccessioni, $x_l \to x$ e $y_l \to y$. Allora $\psi(x) = \psi(y)$, quindi $x = y$. Ma per il teorema della funzione inversa su una funzione che prolunga $\psi$, il rapporto ha un limite inferiore positivo vicino a $(x, x)$. Questa è una contraddizione. Quindi
$$ |f(p) - f(q)| \leq c\mu^{-k-\beta}|p - q|^{k+\beta} \qquad \text{per tutti gli } p, q \in A_i . $$
Sia $\varepsilon > 0$ e siano $D_j$ gli insiemi dell'ipotesi. Allora $f(A_i \cap D_j)$ è contenuto in un intervallo di lunghezza $c\mu^{-k-\beta}(\operatorname{diam} D_j)^{k+\beta}$. Se il diametro è $0$, è un punto. La somma di queste lunghezze è minore di $c\mu^{-k-\beta}\varepsilon$. Quindi $f(A_i)$ ha misura nulla, e così pure $f(A)$.

Il lavoro di Norton tratta questo caso e altri con la stessa induzione [@norton1986].
:::

::: solution exr:msrd-random
Il programma `examples/G9/sard` fa partire il metodo di Newton da $24 \times 24$ punti per ogni funzione.

1. Le funzioni avevano tra $10$ e $34$ punti critici, con una media di $21.8$. Il numero più frequente era $20$. Per ogni funzione la somma nel passo 3 dell'@alg:msrd-critical-values era $0$.
2. La differenza minima era circa $5.5 \cdot 10^{-5}$. Quindi tutti i valori critici di ogni funzione erano distinti. Con altri numeri casuali si ottengono altri conteggi dello stesso tipo.
3. Il numero dei punti di estremo meno il numero dei punti di sella è $0$. Quindi i due numeri sono uguali, e la somma di due interi uguali è pari.
:::

::: solution exr:msrd-lean
Il lemma chiede una derivata entro $s$ in ogni punto e il suo determinante. La derivata è l'applicazione lineare $t \mapsto t \cdot 0$ di $\mathbb{R}$ e il suo determinante è $0$.

```lean
open MeasureTheory in
example {f : ℝ → ℝ} {s : Set ℝ} (h : ∀ x ∈ s, HasDerivWithinAt f 0 s x) :
    volume (f '' s) = 0 := by
  refine addHaar_image_eq_zero_of_det_fderivWithin_eq_zero volume
    (fun x hx => (h x hx).hasFDerivWithinAt) fun x _ => ?_
  simp
```

L'enunciato non chiede una derivata continua, quindi risolve anche l'@exr:msrd-line.
:::
