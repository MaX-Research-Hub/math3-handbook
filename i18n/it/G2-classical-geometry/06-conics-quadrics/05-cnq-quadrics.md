---
title: Quadriche nello spazio
source: content/G2-classical-geometry/06-conics-quadrics/05-cnq-quadrics.md
source_hash: "fad9ef13"
translator: agent
reviewed_by: ""
---

Fai ruotare l'ellisse $x^2/4 + z^2 = 1$ attorno all'asse $z$: ottieni la superficie chiusa $(x^2 + y^2)/4 + z^2 = 1$. Fai ruotare l'iperbole $x^2 - z^2 = 1$ attorno allo stesso asse: ottieni una superficie con una strozzatura al centro, $x^2 + y^2 - z^2 = 1$. Entrambe le equazioni hanno grado $2$ in tre variabili. Il metodo della @sec:cnq-affine funziona per tutte queste equazioni con una variabile in più: le matrici diventano $3 \times 3$ e $4 \times 4$, e l'elenco dei tipi passa da nove a diciassette.

::: definition def:cnq-quadric (Quadrica)
Una **quadrica** è un polinomio
$$ q(x) = x^{\mathsf T} A x + 2 b^{\mathsf T} x + c $$
in $x = (x_1, x_2, x_3)$, con una matrice simmetrica $3 \times 3$ $A \ne 0$, un vettore $b \in \mathbb{R}^3$ e un numero $c$, a meno di un fattore non nullo. La sua matrice è la matrice simmetrica $4 \times 4$
$$ \hat A = \begin{pmatrix} A & b \\ b^{\mathsf T} & c \end{pmatrix} , $$
e $q(x) = \hat x^{\mathsf T} \hat A \hat x$ con $\hat x = (x_1, x_2, x_3, 1)$. L'insieme $Z(q)$ degli zeri di $q$ è l'insieme dei suoi punti.
:::

::: lean def:cnq-quadric
:::

Una trasformazione affine $x = M x' + t$ dello spazio trasforma le matrici in $\hat M^{\mathsf T} \hat A \hat M$ e $M^{\mathsf T} A M$, con lo stesso calcolo dell'@eq:cnq-change. Quindi la legge d'inerzia di Sylvester dà lo stesso invariante del piano. Scegliamo il segno di $q$ secondo la regola della @sec:cnq-affine, e le due segnature formano la coppia di segnature di $q$.

::: theorem thm:cnq-quadric-classification (Classificazione affine delle quadriche) {lean="none: the proof is long and is left to a later pass"}
Per ogni quadrica esiste una trasformazione affine che la trasforma, a meno di un fattore non nullo, esattamente in una delle diciassette quadriche della tabella. Due quadriche vengono trasformate nella stessa quadrica esattamente quando hanno la stessa coppia di segnature.

| | Forma normale | Punti | Segnatura di $A$ | Segnatura di $\hat A$ |
| --- | --- | --- | --- | --- |
| 1 | $x^2 + y^2 + z^2 - 1$ | ellissoide | $(3, 0)$ | $(3, 1)$ |
| 2 | $x^2 + y^2 + z^2 + 1$ | nessuno | $(3, 0)$ | $(4, 0)$ |
| 3 | $x^2 + y^2 - z^2 - 1$ | iperboloide a una falda | $(2, 1)$ | $(2, 2)$ |
| 4 | $x^2 + y^2 - z^2 + 1$ | iperboloide a due falde | $(2, 1)$ | $(3, 1)$ |
| 5 | $x^2 + y^2 + z^2$ | un punto | $(3, 0)$ | $(3, 0)$ |
| 6 | $x^2 + y^2 - z^2$ | cono | $(2, 1)$ | $(2, 1)$ |
| 7 | $x^2 + y^2 - z$ | paraboloide ellittico | $(2, 0)$ | $(3, 1)$ |
| 8 | $x^2 - y^2 - z$ | paraboloide iperbolico | $(1, 1)$ | $(2, 2)$ |
| 9 | $x^2 + y^2 - 1$ | cilindro ellittico | $(2, 0)$ | $(2, 1)$ |
| 10 | $x^2 + y^2 + 1$ | nessuno | $(2, 0)$ | $(3, 0)$ |
| 11 | $x^2 - y^2 - 1$ | cilindro iperbolico | $(1, 1)$ | $(2, 1)$ |
| 12 | $x^2 + y^2$ | una retta | $(2, 0)$ | $(2, 0)$ |
| 13 | $x^2 - y^2$ | due piani incidenti | $(1, 1)$ | $(1, 1)$ |
| 14 | $x^2 - y$ | cilindro parabolico | $(1, 0)$ | $(2, 1)$ |
| 15 | $x^2 - 1$ | due piani paralleli | $(1, 0)$ | $(1, 1)$ |
| 16 | $x^2 + 1$ | nessuno | $(1, 0)$ | $(2, 0)$ |
| 17 | $x^2$ | piano doppio | $(1, 0)$ | $(1, 0)$ |
:::

::: proof
Per il teorema spettrale una rotazione porta $A$ nella forma diagonale $\operatorname{diag}(\lambda_1, \lambda_2, \lambda_3)$, con gli autovalori non nulli per primi. Poi completiamo il quadrato in ogni variabile $x_k$ con $\lambda_k \ne 0$. Una dilatazione di ciascun asse rende ogni $\lambda_k$ non nullo uguale a $\pm 1$.

Se $A$ ha rango $3$, otteniamo $\pm x^2 \pm y^2 \pm z^2 + k$. Dopo un cambio di segno di $q$ e un riordinamento degli assi, i segni sono $+ + +$ oppure $+ + -$. Dilatando per $1/|k|$ quando $k \ne 0$ si ottengono le righe da 1 a 6. Se $A$ ha rango $2$, otteniamo $\pm x^2 \pm y^2 + 2 \beta z + k$. Se $\beta \ne 0$, una traslazione in $z$ elimina $k$, e una dilatazione di $z$ dà la riga 7 o la riga 8. Se $\beta = 0$, otteniamo le righe da 9 a 13. Se $A$ ha rango $1$, otteniamo $x^2 + 2 \beta_2 y + 2 \beta_3 z + k$. Una rotazione nel piano $(y, z)$ trasforma $(\beta_2, \beta_3)$ in $(\beta, 0)$ con $\beta = (\beta_2^2 + \beta_3^2)^{1/2}$. Se $\beta \ne 0$, una traslazione e una dilatazione in $y$ danno la riga 14. Se $\beta = 0$, otteniamo le righe da 15 a 17.

Le segnature nella tabella si leggono come nella dimostrazione del @thm:cnq-affine-classification. Le diciassette coppie sono diverse, quindi nessuna trasformazione affine trasforma una riga in un'altra. Come nel piano, una quadrica con una data coppia di segnature viene trasformata nella riga con quella coppia.
:::

Una quadrica che una trasformazione affine porta nella riga 1 è un **ellissoide**, nella riga 3 un **iperboloide a una falda** e nella riga 4 un **iperboloide a due falde**. Quella portata nella riga 7 è un **paraboloide ellittico**, e nella riga 8 un **paraboloide iperbolico**. Queste sono le cinque righe con punti reali e $\det \hat A \ne 0$, e la @fig:cnq-quadrics le mostra. Le altre righe sono coni, cilindri sulle coniche del @thm:cnq-affine-classification e coppie di piani. Le righe 9, 11 e 14 sono il **cilindro ellittico**, il **cilindro iperbolico** e il **cilindro parabolico**.

::: figure fig:cnq-quadrics {fig=g2-cnq-quadrics width=1.0}
Le cinque quadriche non degeneri con punti reali, con una rete di curve su ciascuna superficie. In alto: un ellissoide, un iperboloide a una falda e un iperboloide a due falde. In basso: un paraboloide ellittico e un paraboloide iperbolico.
:::

Un piano taglia una quadrica secondo una conica, oppure vi è contenuto: sostituisci $x = p + s u + t v$ in $q$ per ottenere un polinomio di grado al massimo $2$ in $s$ e $t$. Per esempio, i piani $z = h$ tagliano l'iperboloide $x^2 + y^2 - z^2 = 1$ secondo circonferenze, e il piano $y = 0$ lo taglia secondo l'iperbole $x^2 - z^2 = 1$. Il paraboloide iperbolico $z = x^2 - y^2$ è detto anche sella. La rotazione $x = (u - v)/\sqrt2$, $y = (u + v)/\sqrt2$ trasforma $x^2 - y^2$ in $-2uv$, quindi anche la sella $z = xy$ sta nella riga 8.

::: example ex:cnq-quadric-type (Il tipo di una quadrica)
Sia $q = x^2 + 2y^2 + 2yz + 2z^2 - 4x + 3$. Il blocco di $A$ in $y$ e $z$ ha le righe $(2, 1)$ e $(1, 2)$, con autovalori $3$ e $1$, quindi $A$ ha segnatura $(3, 0)$. Il centro risolve $A t = -b = (2, 0, 0)$, quindi $t = (2, 0, 0)$, e $q(t) = 4 - 8 + 3 = -1$. Quindi $q = x'^{\mathsf T} A x' - 1$ rispetto al centro, e $q$ è un ellissoide.
:::

## Rette sulle quadriche

Un cilindro e un cono sono unioni di rette. Due delle cinque superfici della @fig:cnq-quadrics contengono anch'esse delle rette, anche se sono curve in due direzioni.

::: definition def:cnq-ruling (Schiera di rette)
Una **schiera di rette** di una superficie $S$ in $\mathbb{R}^3$ è una famiglia di rette contenute in $S$ tale che ogni punto di $S$ sta su esattamente una retta della famiglia.
:::

::: lean def:cnq-ruling
:::

::: theorem thm:cnq-rulings (Due schiere di rette) {lean="none: this library has not stated it yet"}
L'iperboloide a una falda $x^2 + y^2 - z^2 = 1$ e la sella $z = xy$ hanno ciascuno due schiere di rette. Per ogni punto di ciascuna delle due superfici passano esattamente due rette della superficie, una per ogni schiera.
:::

::: proof
Cominciamo dalla sella. La retta $x = \lambda$, $z = \lambda y$ è contenuta nella superficie per ogni $\lambda \in \mathbb{R}$, e il punto $(x_0, y_0, x_0 y_0)$ sta sulla retta con $\lambda = x_0$ e su nessun'altra. Le rette $y = \mu$, $z = \mu x$ si comportano allo stesso modo. Ora sia $p + t v$ una qualsiasi retta contenuta nella superficie. Allora $p_3 + t v_3 = (p_1 + t v_1)(p_2 + t v_2)$ per ogni $t$, e il coefficiente di $t^2$ dà $v_1 v_2 = 0$. Se $v_1 = 0$, la retta sta in un piano $x = \lambda$, ed è la retta $z = \lambda y$ di quel piano. Se $v_2 = 0$, è una retta della seconda famiglia.

Passiamo all'iperboloide. Scriviamo un punto dello spazio come $(w, z)$ con $w \in \mathbb{R}^2$, e sia $J$ la rotazione di $\mathbb{R}^2$ di $\pi/2$. Una retta orizzontale $(w + t u, z)$ non è contenuta nella superficie, poiché $|w + t u|^2 - z^2$ ha coefficiente $|u|^2 \ne 0$ in $t^2$. Quindi possiamo scrivere ogni retta per il punto $(w, z)$ come $(w + t u, z + t)$, e su di essa
$$ |w + t u|^2 - (z + t)^2 - 1 = \bigl( |w|^2 - z^2 - 1 \bigr) + 2t (w \cdot u - z) + t^2 \bigl( |u|^2 - 1 \bigr) . $$
Sia $(w, z)$ un punto della superficie. Allora la retta è contenuta nella superficie esattamente quando $|u| = 1$ e $w \cdot u = z$. Poiché $|w|^2 = 1 + z^2 > z^2$, la retta $w \cdot u = z$ del piano degli $u$ ha distanza $|z| / |w| < 1$ da $0$, quindi incontra la circonferenza goniometrica in due punti:
$$ u_{\pm} = \frac{z w \pm J w}{1 + z^2} . $$
Infatti $w \cdot u_{\pm} = z |w|^2 / (1 + z^2) = z$, e $|u_{\pm}|^2 = (z^2 + 1) |w|^2 / (1 + z^2)^2 = 1$. Quindi esattamente due rette della superficie passano per ciascuno dei suoi punti.

Ora le schiere. Sia $R_\varphi$ la rotazione di $\mathbb{R}^2$ di angolo $\varphi$. Per il punto $(\cos\varphi, \sin\varphi, 0)$ della circonferenza di gola, sia $L_\varphi$ la retta di direzione $(-\sin\varphi, \cos\varphi, 1)$, e $M_\varphi$ la retta di direzione $(\sin\varphi, -\cos\varphi, 1)$. Il punto di $L_\varphi$ all'altezza $z$ è $(R_\varphi(1, z), z)$, e il punto di $M_\varphi$ all'altezza $z$ è $(R_\varphi(1, -z), z)$. Entrambi stanno nella superficie, poiché $|(1, \pm z)|^2 = 1 + z^2$. Un punto $(w, z)$ della superficie ha $|w|^2 = 1 + z^2$, quindi esattamente una rotazione $R_\varphi$ porta $(1, z)$ in $w$, e il punto sta su esattamente una retta $L_\varphi$. Quindi le rette $L_\varphi$ formano una schiera, e allo stesso modo le rette $M_\varphi$ formano una seconda schiera. Nessuna retta $L_\varphi$ è una retta $M_\psi$: entrambe incontrano il piano $z = 0$ in un punto, quindi $\psi = \varphi$, e le loro direzioni sono diverse. Poiché esattamente due rette della superficie passano per ogni punto, queste sono le sue rette $L_\varphi$ e $M_\psi$.
:::

La @fig:cnq-rulings mostra entrambe le schiere. Due rette della stessa schiera dell'iperboloide non si incontrano mai, e due rette di schiere diverse si incontrano oppure sono parallele (@exr:cnq-ruling-meet).

::: figure fig:cnq-rulings {fig=g2-cnq-rulings width=1.0}
Rette sulle quadriche. (a) Sedici rette di ciascuna schiera dell'iperboloide $x^2 + y^2 - z^2 = 1$, per punti equidistanti della circonferenza di gola. (b) Le rette $x = \lambda$, $z = \lambda y$ e $y = \mu$, $z = \mu x$ sulla sella $z = xy$.
:::

Un ellissoide non contiene rette, poiché è limitato. Anche l'iperboloide a due falde e il paraboloide ellittico non contengono rette (@exr:cnq-no-lines).

::: check chk:cnq-quadrics
1. Trova il tipo affine della quadrica $x^2 + y^2 - z^2 - 2z$.
2. Trova le due rette della sella $z = xy$ per il punto $(1, 1, 1)$.
3. Quali righe del @thm:cnq-quadric-classification hanno $\det \hat A > 0$?
:::
