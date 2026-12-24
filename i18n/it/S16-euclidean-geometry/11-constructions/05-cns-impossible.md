---
title: Tre problemi che riga e compasso non possono risolvere
source: content/S16-euclidean-geometry/11-constructions/05-cns-impossible.md
source_hash: "2f717754"
translator: agent
reviewed_by: ""
---

## I tre problemi

I geometri greci del V secolo a.C. posero tre problemi di costruzione [@heath1921v1, Capitolo VII]. In ciascuno gli strumenti sono una riga senza tacche e un compasso, e le regole sono quelle della @sec:cns-rules.

1. Raddoppio del cubo. Dato lo spigolo di un cubo, costruisci lo spigolo di un cubo con volume doppio. Preso lo spigolo dato come unità, si chiede la lunghezza $\sqrt[3]{2}$.
2. Trisezione dell'angolo. Dato un angolo, costruisci un angolo di un terzo della sua misura.
3. Quadratura del cerchio. Dato un cerchio, costruisci un quadrato con la stessa area. Preso il raggio come unità, il cerchio ha area $\pi$, quindi si chiede la lunghezza $\sqrt{\pi}$.

S12, Capitolo 7, raccontava la storia dell'altare di Delo, che appartiene al primo problema. Per più di duemila anni nessuno risolse nessuno dei tre problemi, e nessuno dimostrò che non avevano soluzione. Le risposte arrivarono nel XIX secolo, e arrivarono dall'algebra.

## Le risposte

Per il @thm:cns-field e il @rem:cns-only-these, le lunghezze costruibili sono esattamente i numeri positivi che si ottengono da 1 con le quattro operazioni e le radici quadrate. Ciascuno di questi numeri è radice di un'equazione polinomiale a coefficienti interi. Per esempio $x = \sqrt{2 + \sqrt3}$ dà $x^2 - 2 = \sqrt3$, quindi $(x^2 - 2)^2 = 3$, e $x^4 - 4x^2 + 1 = 0$. Il grado è 4, una potenza di 2, perché ci sono due radici quadrate. Pierre Wantzel dimostrò nel 1837 che questa è la regola generale, e che esclude i primi due problemi [@wantzel1837]. Ferdinand Lindemann dimostrò nel 1882 che $\pi$ non è radice di alcun polinomio di questo tipo [@lindemann1882].

::: theorem thm:cns-impossible (Il cubo e la trisezione)
(a) (Wantzel, 1837) Un'equazione di terzo grado $x^3 + px^2 + qx + s = 0$ a coefficienti interi che non ha radici tra le frazioni non ha radici costruibili. In particolare $\sqrt[3]{2}$, radice di $x^3 - 2 = 0$, non è una lunghezza costruibile, e il cubo non può essere raddoppiato.

(b) (Wantzel, 1837) L'angolo di $60^\circ$ non può essere trisecato: un angolo di $20^\circ$ non è costruibile a partire da un segmento unitario.
:::

::: theorem thm:cns-lindemann (Il cerchio non si può quadrare) {lean="none: Lindemann's theorem is quoted for its consequence, and its proof needs analysis far beyond this volume"}
(Lindemann, 1882) Il numero $\pi$ non è radice di alcun polinomio a coefficienti interi diverso dal polinomio nullo. Quindi $\sqrt\pi$ non è una lunghezza costruibile, e il cerchio non si può quadrare.
:::

Non dimostriamo questi teoremi in questo libro. La dimostrazione del @thm:cns-impossible usa l'algebra dei campi e dei loro gradi, ed è in A5, Capitolo 3. La dimostrazione del @thm:cns-lindemann usa l'analisi ed è molto più difficile. Possiamo comunque vedere perché (b) segue da (a). Se un angolo di $20^\circ$ fosse costruibile, lo sarebbe anche il triangolo rettangolo con questo angolo e ipotenusa 2, tracciando un'altezza. La trigonometria di un volume successivo mostra che il cateto adiacente all'angolo, $x = 2\cos 20^\circ$, è radice di
$$ x^3 - 3x - 1 = 0 . $$
Questo polinomio non ha radici tra le frazioni (@exr:cns-no-fraction), quindi per (a) $x$ non è una lunghezza costruibile.

La parte (b) non dice che nessun angolo sia trisecabile. Un angolo di $90^\circ$ lo è: il suo terzo, $30^\circ$, è la metà dell'angolo di un triangolo equilatero. Anche un angolo di $180^\circ$ e un angolo di $45^\circ$ si possono trisecare. Il teorema dice che non esiste un'unica costruzione che valga per ogni angolo, perché fallisce per $60^\circ$.

::: pitfall pit:cns-impossible-meaning (Che cosa significa «impossibile»)
«Nessuno può trisecare un angolo» non significa «nessuno ha ancora trovato un modo». È un teorema dimostrato, con regole esatte: una riga senza tacche, un compasso, e un numero finito di passi. Ogni anno qualcuno invia delle «trisezioni» ai dipartimenti di matematica. Ciascuna viola una regola: usa una tacca sulla riga, oppure un numero infinito di passi, oppure dà un angolo solo approssimativamente uguale al terzo. Una costruzione giusta a meno di una parte su un milione non è comunque esatta, e una dimostrazione che sia esatta non può esistere, perché l'affermazione è falsa. Prima di controllare una costruzione di questo genere, misura: l'errore è spesso visibile.
:::

Una falsa trisezione molto diffusa divide il lato opposto in tre parti uguali. La @fig:cns-wrong-trisection mostra perché non funziona.

::: figure fig:cns-wrong-trisection {fig=s16-cns-wrong-trisection width=0.55}
Nel triangolo isoscele con angolo al vertice di $120^\circ$, i punti $D$ ed $E$ dividono $BC$ in tre parti uguali. Gli angoli in $A$ sono $30^\circ$, $60^\circ$ e $30^\circ$, non tre angoli di $40^\circ$.
:::

L'@exr:cns-wrong-trisection dimostra che l'angolo di mezzo è sempre il più grande dei tre.

## Altri strumenti, e poligoni regolari

Con altri strumenti i problemi si possono risolvere. Una riga con due tacche basta per trisecare ogni angolo. La costruzione seguente si trova in una raccolta di lemmi che ci è arrivata sotto il nome di Archimede. I Greci chiamavano *neusis* una costruzione in cui si fa scorrere una riga con le tacche.

::: remark rem:cns-neusis (Trisezione con una riga con le tacche)
Sia $\angle AOB = 3x$ un angolo con $A$ e $B$ su una circonferenza di centro $O$ e raggio $r$ (@fig:cns-neusis). Segna due punti a distanza $r$ su una riga. Appoggia la riga per $B$, e falla scorrere e ruotare finché una tacca $D$ cade sulla retta $AO$, oltre $O$, e l'altra tacca $C$ cade sulla circonferenza. Allora $\angle ODC = x$, un terzo di $\angle AOB$. Il motivo: i triangoli $DCO$ e $COB$ sono isosceli, e si applica due volte il teorema dell'angolo esterno (@cor:pll-exterior-angle) (@exr:cns-neusis-proof). Il passo «falla scorrere finché» non è consentito dalle regole della @sec:cns-rules: non è il punto d'incontro di rette e circonferenze già disegnate.
:::

::: figure fig:cns-neusis {fig=s16-cns-neusis width=0.6}
La trisezione di Archimede. La riga per $B$ porta le tacche $C$ e $D$ con $CD = r$. Allora $CD = CO = OB$, e l'angolo in $D$ è un terzo di $\angle AOB$.
:::

I poligoni regolari pongono un'ultima domanda dello stesso tipo. Riga e compasso costruiscono i poligoni regolari di 3, 4, 5, 6, 8 e 10 lati. Dal triangolo e dal pentagono si ottiene anche il poligono di 15 lati, perché $\frac{2}{5} - \frac{1}{3} = \frac{1}{15}$ di un giro completo. I Greci li conoscevano tutti [@joyce1996iv16]. Nel 1796 il giovane Carl Friedrich Gauss scoprì che anche il poligono regolare di 17 lati è costruibile. Nel suo libro del 1801 descrisse tutti i poligoni regolari di $n$ lati costruibili. Il numero $n$ deve essere una potenza di 2 moltiplicata per un prodotto di primi distinti della forma $2^{2^k} + 1$, i primi di Fermat, come 3, 5, 17, 257 e 65537 [@gauss1801, Sezione VII]. Gauss affermò che nessun altro $n$ funziona, e Wantzel lo dimostrò nel 1837. Quindi il poligono regolare di 7 lati e quello di 9 lati non sono costruibili. Il poligono di 9 lati è di nuovo la trisezione: il suo angolo al centro, $40^\circ$, è un terzo di $120^\circ$.

::: check chk:cns-impossible
1. Quale lunghezza raddoppierebbe un cubo di spigolo 3?
2. L'angolo di $45^\circ$ si può trisecare con riga e compasso?
3. Quali tra i poligoni regolari di 12, 14, 20 e 51 lati sono costruibili? (Nota che $51 = 3 \cdot 17$.)
:::
