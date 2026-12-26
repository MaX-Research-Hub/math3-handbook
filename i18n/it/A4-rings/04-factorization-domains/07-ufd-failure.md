---
title: Dove la fattorizzazione unica non vale
source: content/A4-rings/04-factorization-domains/07-ufd-failure.md
source_hash: "4fcdc035"
translator: agent
reviewed_by: ""
---

In $\mathbb{Z}[\sqrt{-5}]$ ogni elemento non nullo e non invertibile è un prodotto di irriducibili (@exr:ufd-factor-length), ma il prodotto non è unico (@prop:ufd-sqrt-minus-five). Questa sezione esamina tre anelli di questo tipo e il rimedio trovato da Kummer e Dedekind.

## Ideali al posto di elementi

In $\mathbb{Z}[\sqrt{-5}]$ siano
$$ P = (2, 1 + \sqrt{-5}), \qquad Q = (3, 1 + \sqrt{-5}), \qquad Q' = (3, 1 - \sqrt{-5}) . $$
Nessuno di questi ideali è principale. Un generatore di $P$ dividerebbe $2$ e $1 + \sqrt{-5}$, quindi la sua norma dividerebbe $4$ e $6$. La sua norma non può essere $2$, e una norma $1$ renderebbe $P$ uguale a tutto l'anello, mentre $P$ ha indice 2 (@exr:ufd-3-sqrt-minus-five). Lo stesso ragionamento con $9$ e $6$ funziona per $Q$ e $Q'$.

::: example ex:ufd-ideal-factorization (I fattori ideali di 6)
I prodotti di questi ideali sono principali:
$$ P^2 = (2), \qquad QQ' = (3), \qquad PQ = (1 + \sqrt{-5}), \qquad PQ' = (1 - \sqrt{-5}) . $$
Per il primo, $P^2$ è generato dai prodotti di coppie di generatori:
$$ P^2 = \bigl( 4, \; 2 + 2\sqrt{-5}, \; (1 + \sqrt{-5})^2 \bigr) = \bigl( 4, \; 2 + 2\sqrt{-5}, \; -4 + 2\sqrt{-5} \bigr) . $$
Ogni generatore è un multiplo di $2$, quindi $P^2 \subseteq (2)$. Inoltre $(2 + 2\sqrt{-5}) - (-4 + 2\sqrt{-5}) - 4 = 2$, quindi $2 \in P^2$. Gli altri tre prodotti si trattano in modo analogo (@exr:ufd-3-sqrt-minus-five).
:::

Quindi le due scomposizioni di $6$ sono due raggruppamenti degli stessi quattro fattori ideali:
$$ (6) = (2)(3) = P^2 \cdot QQ' = (PQ)(PQ') = (1 + \sqrt{-5})(1 - \sqrt{-5}) . $$
Gli ideali $P$, $Q$ e $Q'$ sono massimali, con quozienti $\mathbb{F}_2$, $\mathbb{F}_3$ e $\mathbb{F}_3$. Gli elementi $2$, $3$ e $1 \pm \sqrt{-5}$ sono irriducibili, ma non sono primi, perché sono prodotti di due ideali che non hanno generatore. Dedekind dimostrò che in ogni anello di interi algebrici ogni ideale non nullo è un prodotto di ideali primi in un unico modo. T2 dimostra questo teorema.

## Un anello troppo piccolo

L'anello $\mathbb{Z}[\sqrt{-3}]$ fallisce in un altro modo. Qui
$$ 4 = 2 \cdot 2 = (1 + \sqrt{-3})(1 - \sqrt{-3}) . $$
La norma è $N(a + b\sqrt{-3}) = a^2 + 3b^2$, e nessun elemento ha norma 2. Quindi $2$ e $1 \pm \sqrt{-3}$, di norma 4, sono irriducibili. Gli elementi invertibili sono $\pm 1$, quindi $1 + \sqrt{-3}$ non è un associato di $2$, e $4$ ha due scomposizioni.

Ora poni $\omega = (-1 + \sqrt{-3})/2$, una radice di $x^2 + x + 1$. L'anello $\mathbb{Z}[\omega]$ degli *interi di Eisenstein* contiene $\mathbb{Z}[\sqrt{-3}]$ come sottoanello di indice 2. Ha sei elementi invertibili $\pm 1, \pm \omega, \pm \omega^2$, e
$$ 1 + \sqrt{-3} = -2\omega^2, \qquad 1 - \sqrt{-3} = -2\omega . $$
In $\mathbb{Z}[\omega]$ le due scomposizioni di $4$ sono la stessa, a meno di elementi invertibili. Infatti $\mathbb{Z}[\omega]$ è euclideo rispetto alla norma (@exr:ufd-eisenstein-integers), quindi è un dominio a fattorizzazione unica. L'anello $\mathbb{Z}[\sqrt{-3}]$ omette metà dei punti del reticolo e con essi gli elementi invertibili che uniscono le due scomposizioni. La @fig:ufd-sqrt-minus-three mostra entrambi i reticoli.

::: figure fig:ufd-sqrt-minus-three {fig=a4-ufd-sqrt-minus-three width=0.9}
A sinistra: il reticolo $\mathbb{Z}[\sqrt{-3}]$ come punti pieni, dentro il reticolo triangolare $\mathbb{Z}[\omega]$, i cui altri punti sono disegnati vuoti. La circonferenza di raggio 2 passa per $\pm 2$ e $\pm 1 \pm \sqrt{-3}$. A destra: le sei elementi invertibili di $\mathbb{Z}[\omega]$ sulla circonferenza di raggio 1, con $2$ e i suoi associati $-2\omega = 1 - \sqrt{-3}$ e $-2\omega^2 = 1 + \sqrt{-3}$.
:::

Eulero usò i numeri $a + b\sqrt{-3}$ nella sua dimostrazione che $x^3 + y^3 = z^3$ non ha soluzione in interi positivi, e li usò come se si scomponessero in modo unico [@euler1770]. Questo passo è la lacuna nella sua dimostrazione. Si può colmare con gli interi di Eisenstein.

## Un anello di polinomi

Sia $R = \mathbb{Z}[x^2, x^3]$, l'anello dei polinomi a coefficienti in $\mathbb{Z}$ il cui coefficiente di $x$ è nullo. È un sottoanello di $\mathbb{Z}[x]$, quindi è un dominio. Qui
$$ x^6 = x^2 \cdot x^2 \cdot x^2 = x^3 \cdot x^3 , $$
e $x^2$ e $x^3$ sono irriducibili in $R$ (@exr:ufd-semigroup-ring). Le due scomposizioni non hanno nemmeno lo stesso numero di fattori. L'elemento $x^2$ non è primo: divide $x^3 \cdot x^3$, ma non divide $x^3$ in $R$, poiché $x \notin R$. Anelli come questo provengono da curve con una cuspide. L'anello $R$ è generato da $u = x^2$ e $v = x^3$, e questi soddisfano $v^2 = u^3$, l'equazione di una curva con una cuspide nell'origine.

## Kummer e Dedekind

Nel 1847 Lamé dichiarò all'Accademia di Parigi di avere una dimostrazione dell'ultimo teorema di Fermat. Scompose $x^p + y^p$ in $p$ fattori di primo grado con radici dell'unità complesse e suppose la fattorizzazione unica per questi numeri. Liouville chiese subito se ciò fosse vero [@kleiner1998]. Kummer aveva già scoperto che non lo è per $p = 23$. Nello stesso anno pubblicò la sua teoria dei numeri ideali [@kummer1847]. Si tratta di fattori che possono non esistere come elementi, ma che dividono gli elementi in un senso preciso. Con essi Kummer dimostrò l'ultimo teorema di Fermat per tutti i primi regolari, una classe che contiene ogni primo dispari inferiore a 37.

Dedekind sostituì ogni numero ideale con l'insieme di tutti gli elementi che esso divide. Chiamò questo insieme un ideale, e gli ideali di un anello di interi si scompongono in modo unico in ideali primi [@dedekind1996]. La parola «ideale» nella teoria degli anelli deriva dai numeri ideali di Kummer.

::: check chk:ufd-failure
1. Trova un omomorfismo di anelli da $\mathbb{Z}[\sqrt{-5}]$ su $\mathbb{F}_3$ che manda $3$ e $1 + \sqrt{-5}$ in $0$. Perché ciò dimostra che $Q \neq \mathbb{Z}[\sqrt{-5}]$?
2. Verifica che $-2\omega = 1 - \sqrt{-3}$.
3. Trova gli elementi invertibili di $\mathbb{Z}[\sqrt{-3}]$.
4. In $R = \mathbb{Z}[x^2, x^3]$, scrivi $x^8$ come prodotto di elementi irriducibili in due modi. I due prodotti hanno lo stesso numero di fattori?
:::
