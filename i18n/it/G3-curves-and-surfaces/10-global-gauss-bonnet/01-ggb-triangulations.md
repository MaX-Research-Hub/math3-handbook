---
title: Regioni regolari e triangolazioni
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/01-ggb-triangulations.md
source_hash: "9e49c2a7"
translator: agent
reviewed_by: ""
---

Il teorema di Gauss-Bonnet locale vale per una regione semplice: una regione con una sola curva di bordo, contenuta con il suo interno in una carta. Una sfera non è una regione semplice, e nemmeno una fascia attorno a un toro. Per trattarle le tagliamo in pezzi, e ogni pezzo è una regione semplice con tre vertici. In tutto il capitolo $S$ è una superficie orientata, con l'applicazione di Gauss $\mathbf{N}$.

## Regioni regolari

::: definition def:ggb-regular-region (Regione regolare)
Una **regione regolare** di $S$ è un [[compact-set|insieme compatto]] $R \subseteq S$ il cui bordo in $S$ è l'unione di un numero finito di curve chiuse semplici disgiunte, ognuna un poligono curvilineo (@def:lgb-curvilinear-polygon). Il bordo può essere vuoto.
:::

Una superficie compatta è una regione regolare con bordo vuoto. Una regione semplice è una regione regolare con una sola curva di bordo. Una fascia chiusa tra due paralleli di una sfera è una regione regolare con due curve di bordo, e lo è anche un toro senza due piccoli dischi. Un semipiano chiuso non è una regione regolare, poiché non è compatto.

Orientiamo ogni curva di bordo in modo che $R$ stia alla sua sinistra, come nella @def:lgb-simple-region: in ogni punto di un lato, il vettore $\mathbf{N} \times \boldsymbol{\alpha}'$ punta verso l'interno di $R$. Con questa orientazione le curve formano il [bordo orientato positivamente]{.idx} di $R$. Nella fascia tra due paralleli della sfera unitaria, con la normale esterna, il parallelo inferiore è percorso verso est e quello superiore verso ovest.

## Triangoli e triangolazioni

Un triangolo di $S$ è una regione semplice il cui bordo ha tre vertici. I suoi tre lati sono i suoi spigoli. Un vertice in cui il bordo non piega, con angolo esterno $0$, conta comunque come vertice. Quindi i tre spigoli di un triangolo sono curve di classe $C^2$ che si incontrano solo negli estremi.

::: definition def:ggb-triangulation (Triangolazione)
Una **triangolazione** di una regione regolare $R$ è un insieme finito $\mathcal{T}$ di triangoli $T_1, \dots, T_F$ di $S$ tale che:

1. l'unione dei triangoli è $R$;
2. due triangoli diversi sono disgiunti, oppure si incontrano in un vertice comune, oppure si incontrano in uno spigolo comune, con i suoi due estremi;
3. uno spigolo che sta sul bordo di $R$ è uno spigolo di esattamente un triangolo, e ogni altro spigolo è uno spigolo di esattamente due triangoli.

I vertici e gli spigoli della triangolazione sono quelli dei suoi triangoli. Scriviamo $V$, $E$ e $F$ per il numero di vertici, spigoli e triangoli.
:::

La condizione 2 vieta che un vertice di un triangolo stia all'interno di uno spigolo di un altro, e vieta due triangoli con due spigoli in comune.

Due triangoli con uno spigolo comune lo percorrono in versi opposti, se ognuno ha il suo bordo orientato positivamente. Ogni triangolo sta alla sinistra del suo bordo, e i due triangoli stanno sui due lati dello spigolo. Quindi, visti dalla parte verso cui punta $\mathbf{N}$, uno percorre lo spigolo in un verso e l'altro nel verso opposto. Lo mostra la @fig:ggb-proof nella @sec:ggb-theorem.

Le triangolazioni esistono, e si possono rendere fini quanto si vuole. Il teorema fu dimostrato per superfici topologiche da Radó nel 1925 [@rado1925]. Per una regione regolare di una superficie liscia si può anche chiedere che gli spigoli siano curve lisce, come facciamo noi. Enunciamo il teorema senza dimostrarlo.

::: theorem thm:ggb-triangulations-exist (Esistenza delle triangolazioni)
Sia $R$ una regione regolare di $S$, e sia $\{W_j\}$ una famiglia di insiemi aperti di $S$ che coprono $R$. Sia $P$ un insieme finito di punti di $R$ che non stanno sul suo bordo. Allora $R$ ha una triangolazione in cui ogni triangolo sta in uno degli insiemi $W_j$ e ogni vertice di una curva di bordo di $R$ è un vertice della triangolazione. Nella stessa triangolazione, ogni punto di $P$ sta dentro un triangolo, non su uno spigolo.
:::

## Due esempi

La sfera. Sia $\Delta$ un tetraedro regolare con centro nell'origine, e proiettiamo la sua superficie dall'origine sulla sfera unitaria $S^2$, con $\mathbf{p} \mapsto \mathbf{p}/\lVert \mathbf{p} \rVert$. Uno spigolo di $\Delta$ sta in un piano per l'origine, quindi va in un arco di una circonferenza massima. Le quattro facce vanno in quattro triangoli, ognuno di area $\pi$, un quarto della sfera. Ogni triangolo sta in un emisfero aperto, quello centrato nell'immagine del centro della sua faccia. La proiezione dall'origine al piano tangente in quel centro è una carta che lo contiene. Due triangoli si incontrano lungo uno spigolo, quindi i quattro triangoli formano una triangolazione di $S^2$ con
$$ V = 4 , \qquad E = 6 , \qquad F = 4 . $$
La stessa proiezione funziona per ogni poliedro convesso con facce triangolari, e per ogni poliedro convesso dopo aver diviso le sue facce in triangoli. L'ottaedro dà una triangolazione di $S^2$ con $6$, $12$ e $8$, e l'icosaedro una con $12$, $30$ e $20$.

Il toro. Sia $\mathbf{x}(u, v) = \big( (a + r\cos v)\cos u, \ (a + r\cos v)\sin u, \ r\sin v \big)$ il toro di rotazione con $0 < r < a$. L'applicazione $\mathbf{x}$ ha periodo $2\pi$ sia in $u$ sia in $v$. Dividiamo il quadrato $[0, 2\pi]^2$ in $m \times n$ piccoli rettangoli, con $m, n \ge 3$, e ogni rettangolo in due triangoli con una diagonale. Le immagini formano una triangolazione del toro, mostrata nella @fig:ggb-triangulation. Ogni punto della griglia del quadrato dà un vertice, ma i punti sul lato destro sono i punti sul lato sinistro, e quelli in alto sono quelli in basso. Quindi
$$ V = mn , \qquad E = 3mn , \qquad F = 2mn , $$
poiché ogni rettangolo dà lo spigolo inferiore, lo spigolo sinistro, la diagonale e due triangoli. L'ipotesi $m, n \ge 3$ serve per la condizione 2: con $m = 2$, i due spigoli inferiori dei rettangoli di una riga uniscono gli stessi due vertici, e l'@exr:ggb-torus-grid mostra che la condizione 2 non lo consente.

::: figure fig:ggb-triangulation {fig=g3-ggb-triangulation width=0.9}
A sinistra: il quadrato $[0, 2\pi]^2$ diviso in $6 \times 4$ rettangoli e $48$ triangoli. Il lato sinistro e quello destro sono segnati come uguali, e lo stesso vale per quello inferiore e quello superiore. A destra: l'immagine dei triangoli sul toro di rotazione. Il triangolo segnato e i suoi tre vicini sono gli stessi in tutti e due i riquadri.
:::

La griglia con $m = n = 3$ ha $9$ vertici. Una triangolazione più furba del toro ne ha solo $7$, e ogni coppia di vertici è unita da uno spigolo. Numeriamo i vertici $0, 1, \dots, 6$ e prendiamo i $14$ triangoli
$$ \{i, \ i + 1, \ i + 3\} \quad\text{e}\quad \{i, \ i + 2, \ i + 3\} , \qquad i = 0, 1, \dots, 6 , $$
con i numeri presi modulo $7$. Ognuna delle $21$ coppie di vertici è uno spigolo di esattamente due triangoli. La @fig:ggb-seven-vertex disegna i $14$ triangoli su una striscia. Le estremità della striscia sono incollate, e i lati lunghi sono incollati con uno spostamento di tre posizioni: il risultato è un toro. Questa triangolazione ha $V = 7$, $E = 21$ e $F = 14$. L'@exr:ggb-rado1925 mostra che nessuna triangolazione del toro ha meno vertici.

::: figure fig:ggb-seven-vertex {fig=g3-ggb-seven-vertex width=1.0}
Il toro a sette vertici. I $14$ triangoli stanno su una striscia del reticolo triangolare. Il vertice $(a, b)$ del reticolo ha numero $a + 3b$ modulo $7$. Le due estremità della striscia portano gli stessi numeri e sono incollate, e il lato superiore è incollato al lato inferiore dove i numeri coincidono, tre posizioni più a destra. I triangoli segnati sono i $6$ triangoli attorno al vertice $0$.
:::

::: check chk:ggb-triangulations
1. Il disco chiuso $x^2 + y^2 \le 1$ nel piano $z = 0$ è una regione regolare? Il quadrato chiuso $[0, 1]^2$?
2. L'ottaedro con vertici $\pm\mathbf{e}_1$, $\pm\mathbf{e}_2$, $\pm\mathbf{e}_3$ viene proiettato su $S^2$. Descrivi gli otto triangoli.
3. Perché la griglia sul toro con $m = n = 2$ non soddisfa la condizione 2?
:::
