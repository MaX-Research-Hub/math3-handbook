---
title: Foliazioni
source: content/G4-manifolds/11-frobenius/04-frb-foliations.md
source_hash: "0fc29029"
translator: agent
reviewed_by: ""
---

Il teorema di Frobenius fornisce varietà integrali vicino a ogni punto. Le sfere centrate in $0$ mostrano che cosa succede quando le incolliamo. Ogni sfera è una varietà integrale dei piani $p^\perp$, non si può ingrandire, e le sfere riempiono $\mathbb{R}^3 \setminus \{0\}$ senza sovrapposizioni. La @fig:frb-spheres le disegna. Questa sezione studia queste decomposizioni di una varietà.

::: figure fig:frb-spheres {fig=g4-frb-spheres width=1.0}
La foliazione di $\mathbb{R}^3 \setminus \{0\}$ in sfere. (a) Tre sfere centrate in $0$, tagliate per vedere l'interno, con i piani $p^\perp$ nei punti della sfera centrale. (b) Una carta piatta con longitudine $u$, latitudine $v$ e raggio $r$: trasforma un pezzo delle tre sfere in tre piani paralleli.
:::

## Foglie

::: definition def:frb-foliation (Foliazione) {lean="none: this library has no foliations yet"}
Una **foliazione** di dimensione $k$ di $M$ è una famiglia di sottovarietà immerse disgiunte, connesse e non vuote di dimensione $k$, le **foglie della foliazione**, la cui unione è $M$, con la seguente proprietà. Ogni punto di $M$ ha una carta $(U, (x^i))$ nella quale ogni foglia incontra $U$ come unione di fette $x^{k+1} = c^{k+1}, \dots, x^n = c^n$.
:::

I piani tangenti delle foglie di una foliazione formano una distribuzione. Le carte della definizione sono piatte per questa distribuzione, quindi la distribuzione è involutiva per il @thm:frb-frobenius. Per il viceversa servono le varietà integrali massimali.

::: definition def:frb-leaf (Foglia di una distribuzione) {lean="none: this library has no leaves of distributions yet"}
Sia $\mathcal{D}$ una distribuzione su $M$. Una foglia di $\mathcal{D}$ è una varietà integrale connessa di $\mathcal{D}$ che contiene ogni varietà integrale connessa di $\mathcal{D}$ che incontra.
:::

::: theorem thm:frb-global-frobenius (Teorema di Frobenius globale) {lean="none: the proof needs the Frobenius theorem, which Mathlib does not have"}
Sia $\mathcal{D}$ una distribuzione involutiva di rango $k$ su $M$. Per ogni punto di $M$ passa esattamente una foglia di $\mathcal{D}$. Le foglie sono le foglie di una foliazione di dimensione $k$ di $M$, i cui piani tangenti sono $\mathcal{D}$. Ogni foglia incontra ogni carta piatta in una quantità al più numerabile di fette.
:::

Enunciamo questo risultato senza dimostrazione; vedi [@lee2013, Teorema 19.21]. La foglia per $p$ è l'insieme dei punti collegati a $p$ da una curva liscia a tratti tangente a $\mathcal{D}$. Il lavoro consiste nel dotare questo insieme di una topologia e di una struttura liscia, a partire dalle fette delle carte piatte. Una foglia è una sottovarietà immersa, come nella @sec:sie-immersed, e può non essere regolare. La numerabilità viene dal fatto che $M$ è a base numerabile.

::: proposition prop:frb-spheres-foliation (Le sfere) {lean="none: the statement uses foliations, which this library has not defined yet"}
Le foglie della distribuzione $\mathcal{D}_p = p^\perp$ su $\mathbb{R}^3 \setminus \{0\}$ sono le sfere $S_r = \{ \lvert x \rvert = r \}$, $r > 0$. Formano una foliazione di dimensione $2$.
:::

::: proof
La funzione $F(x) = \lvert x \rvert$ ha $dF_p(v) = p \cdot v / \lvert p \rvert$, quindi è una submersione con $\ker dF_p = \mathcal{D}_p$. Per il @thm:sie-regular-level-set ogni $S_r$ è una sottovarietà regolare con $T_pS_r = \mathcal{D}_p$, una varietà integrale, ed è connessa. Sia $L$ una foglia per $p \in S_r$. La derivata di $F$ lungo $L$ è $0$, poiché $dF$ si annulla su $\mathcal{D}$, e $L$ è connessa, quindi $F$ è costante su $L$ e $L \subseteq S_r$. Poiché $S_r$ è una varietà integrale connessa che incontra $L$, anche $S_r \subseteq L$. Per il teorema del rango $F$ è l'ultima coordinata di una carta vicino a ogni punto, e questa carta è piatta.
:::

::: proposition prop:frb-kronecker-leaves (La foliazione di Kronecker) {lean="none: the statement uses the leaves of a distribution, which this library has not defined yet"}
Sia $\alpha \in \mathbb{R}$ e sia $\mathcal{D}$ la distribuzione su $T^2$ generata da $X = \partial/\partial u + \alpha \, \partial/\partial v$, il nucleo di $dv - \alpha \, du$. Le sue foglie sono le immagini delle curve dell'@eq:vff-kronecker.

1. Se $\alpha$ è razionale, ogni foglia è una circonferenza ed è una sottovarietà regolare.
2. Se $\alpha$ è irrazionale, ogni foglia è densa in $T^2$. È l'immagine di un'immersione iniettiva di $\mathbb{R}$ e non è una sottovarietà regolare.
:::

::: proof
L'immagine $L$ di una curva integrale massimale $\gamma$ di $X$ è una varietà integrale connessa. Sia $S$ una varietà integrale connessa che incontra $L$. Il campo $X$ è tangente a $S$, quindi è un campo su $S$ senza zeri, e le sue curve integrali in $S$ sono curve integrali di $X$ su $T^2$. Allora l'insieme dei punti di $S$ che stanno su $L$ è aperto in $S$, e lo è anche il suo complementare. Poiché $S$ è connessa, $S \subseteq L$. Quindi $L$ è una foglia. Se $\alpha = a/b$ ridotta ai minimi termini, $\gamma$ ha periodo $2\pi b$ e dà un'immersione iniettiva della circonferenza $\mathbb{R}/2\pi b\mathbb{Z}$. Il suo dominio è compatto, quindi è un embedding. Il resto segue dalla @prop:vff-kronecker, insieme alla @prop:sie-dense-line dopo il cambio di scala $t \mapsto 2\pi t$.
:::

Per una pendenza irrazionale la foglia per $p$ ritorna vicino a $p$ infinite volte. Una carta piatta in $p$ la incontra in infinite fette, un insieme numerabile, come permette il @thm:frb-global-frobenius.

## La foliazione di Reeb

Sul cilindro pieno $\{ x^2 + y^2 \le 1 \} \times \mathbb{R}$, con $r^2 = x^2 + y^2$, prendi la $1$-forma
$$ \theta = (1 - r^2)^2 \, dz - 2 (x \, dx + y \, dy) . $$ {#eq:frb-reeb-form}
Non si annulla: per $r = 1$ il secondo termine è $-2r \, dr \ne 0$. Con $d\theta = -4(1 - r^2)(x \, dx + y \, dy) \wedge dz$, ogni termine di $\theta \wedge d\theta$ ripete $dz$ oppure $x \, dx + y \, dy$, quindi $\theta \wedge d\theta = 0$ e $\ker\theta$ è involutiva. All'interno del cilindro $\theta$ è un multiplo di $dz - d\big( 1/(1 - r^2) \big)$. Quindi le foglie interne sono i grafici
$$ z = \frac{1}{1 - r^2} + c , \qquad r < 1 , $$ {#eq:frb-reeb-leaves}
tazze che crescono senza limite vicino alla parete. Sulla parete, $\ker\theta$ è il piano tangente al cilindro, che è una foglia.

La forma non cambia con $z \mapsto z + 1$, quindi passa al toro pieno $D^2 \times S^1$, con $z$ modulo $1$. Questa è la **foliazione di Reeb** del toro pieno. Il toro di bordo è una foglia. Ogni altra foglia è una copia del disco aperto, un piano, che si avvolge attorno al toro infinite volte e si avvicina alla foglia di bordo. La @fig:frb-reeb disegna le foglie.

::: figure fig:frb-reeb {fig=g4-frb-reeb width=1.0}
La foliazione di Reeb. (a) La sezione $y = 0$ del cilindro pieno: le curve $z = 1/(1 - x^2) + c$ per diversi valori di $c$, e le due rette della parete, che è una foglia. (b) Due foglie dell'@eq:frb-reeb-leaves come superfici nel cilindro pieno, tagliato a metà, con la parete disegnata come una griglia. Le altezze sono disegnate in scala ridotta. Nel toro pieno le tazze si avvolgono e si avvicinano al toro di bordo.
:::

La sfera $S^3$ è l'unione dei due tori pieni $\lvert z_1 \rvert \le \lvert z_2 \rvert$ e $\lvert z_1 \rvert \ge \lvert z_2 \rvert$ in $\mathbb{C}^2$, incollati lungo il toro $\lvert z_1 \rvert = \lvert z_2 \rvert$. Una foliazione di Reeb su ognuno, con una scelta opportuna della funzione $1/(1 - r^2)$, si incolla in una foliazione liscia di $S^3$ in superfici. Reeb la trovò nella sua tesi di dottorato [@reeb1952]. Le sue foglie sono un toro e tanti piani.

::: check chk:frb-foliations
1. Quali sono le foglie di $\ker dz$ su $\mathbb{R}^3 \setminus \{0\}$?
2. Per $\alpha = 1/2$, quante volte una foglia della @prop:frb-kronecker-leaves gira nella direzione di $u$ prima di chiudersi?
3. Verifica che $\theta$ dell'@eq:frb-reeb-form annulla i campi $-y \, \partial/\partial x + x \, \partial/\partial y$ e $\partial/\partial z$ sulla parete $r = 1$.
:::
