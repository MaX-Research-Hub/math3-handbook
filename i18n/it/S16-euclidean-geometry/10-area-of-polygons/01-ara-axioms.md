---
title: Regioni poligonali e gli assiomi dell'area
source: content/S16-euclidean-geometry/10-area-of-polygons/01-ara-axioms.md
source_hash: "945a444c"
translator: agent
reviewed_by: ""
---

Un triangolo, in questo libro, è formato da tre segmenti. La sua area appartiene alla parte del piano che i segmenti delimitano. Perciò prima diamo un nome a quella parte. Un punto è interno al triangolo $ABC$ quando valgono tre condizioni. Si trova dalla stessa parte della retta $BC$ di $A$, della retta $CA$ di $B$ e della retta $AB$ di $C$ (Assioma 3, @def:prf-axiom-plane). Il triangolo insieme ai punti interni è la *regione triangolare* $ABC$.

::: definition def:ara-polygonal-region (Regione poligonale)
Una **regione poligonale** è una figura che si può suddividere in un numero finito di regioni triangolari, in modo che due qualsiasi di esse si incontrino al massimo in un vertice comune o in un pezzo di un lato comune. Due regioni *non si sovrappongono* quando nessun punto è interno a entrambe. Possono condividere punti dei loro bordi.
:::

La regione di un poligono convesso è una regione poligonale: le diagonali uscite da un vertice la suddividono in triangoli, come nella dimostrazione del @thm:pll-polygon-sum. La @fig:ara-regions mostra una regione con un'incavatura, suddivisa in triangoli in due modi. La L della @fig:ara-opening è una regione poligonale, così come una figura formata da due quadrati che si toccano solo in un vertice. Un disco circolare non lo è, perché nessun insieme finito di triangoli lo riempie esattamente.

::: figure fig:ara-regions {fig=s16-ara-regions width=0.7}
Una regione poligonale suddivisa in triangoli in due modi. (a) Cinque triangoli. (b) Quattro triangoli. Gli assiomi dell'area danno un solo numero per la regione, qualunque suddivisione si usi.
:::

## Gli assiomi

Scriviamo $\operatorname{area}(R)$ per l'area della regione $R$, e $\operatorname{area}(ABC)$ oppure $\operatorname{area}(ABCD)$ per l'area della regione di un triangolo o di un poligono.

::: definition def:ara-axiom-area (Assioma 7: area)
A ogni regione poligonale $R$ corrisponde un numero $\operatorname{area}(R)$, la sua area, con queste proprietà.

(a) $\operatorname{area}(R) \ge 0$.

(b) Se $\triangle ABC \cong \triangle DEF$, allora $\operatorname{area}(ABC) = \operatorname{area}(DEF)$.

(c) Se $R$ è formata da due regioni poligonali $R_1$ e $R_2$ che non si sovrappongono, allora $\operatorname{area}(R) = \operatorname{area}(R_1) + \operatorname{area}(R_2)$.

(d) La regione di un rettangolo con lati $a$ e $b$ ha area $ab$.
:::

La parte (d) con $a = b = 1$ dice che il quadrato unitario ha area 1. Quando il righello dell'Assioma 2 misura in centimetri, il quadrato unitario è un centimetro quadrato, e le aree vengono espresse in cm². La parte (c) si estende subito a un numero qualsiasi di pezzi: si stacca un pezzo alla volta. La parte (b) riguarda solo i triangoli. Due poligoni congruenti hanno anch'essi aree uguali, perché la stessa suddivisione in triangoli funziona per entrambi, e i triangoli corrispondenti sono congruenti.

Leggi l'assioma con attenzione. Non dice come trovare l'area di una regione. Dice che ogni regione ha un'area, un solo numero, e che valgono le quattro regole. Perciò la @fig:ara-regions (a) e (b) devono dare la stessa somma. È un rischio? Due suddivisioni della stessa regione potrebbero dare due somme diverse, così che un tale numero non esiste? Il @rem:ara-safe nella @sec:ara-polygons torna su questa domanda.

::: example ex:ara-l-shape (La L dell'introduzione)
La L della @fig:ara-opening (a) è formata da un rettangolo con lati 2 e 1 e da un quadrato unitario, che non si sovrappongono. Per (d) e (c), la sua area è $2 \cdot 1 + 1 = 3$. Il quadrato in (b) ha area $\sqrt3 \cdot \sqrt3 = 3$ per (d). L'assioma risponde alla prima domanda dell'introduzione: un quadrato di lato $\sqrt3$ ha area 3 perché lo dice proprio l'Assioma 7 (d).
:::

::: proposition prop:ara-parts (Una parte non ha più area del tutto)
Se una regione poligonale $S$ è formata dalle regioni poligonali $R$ e $T$, che non si sovrappongono, allora $\operatorname{area}(R) \le \operatorname{area}(S)$ e $\operatorname{area}(T) = \operatorname{area}(S) - \operatorname{area}(R)$.
:::

::: proof
Per (c), $\operatorname{area}(S) = \operatorname{area}(R) + \operatorname{area}(T)$, e per (a), $\operatorname{area}(T) \ge 0$.
:::

## Perché il rettangolo è un assioma

::: remark rem:ara-rectangle-axiom (Potremmo dimostrare la parte (d)?)
Supponiamo di mantenere (a), (b) e (c), e di sostituire (d) con la regola più debole che il quadrato unitario ha area 1. Fin dove arriviamo? I quadrati di lato 1 sono congruenti, quindi hanno aree uguali (dividi ciascuno in due triangoli congruenti). Un rettangolo con lati 3 e 2 è formato da 6 quadrati unitari, come nella @fig:ara-rectangle (a), quindi la sua area è 6. Lo stesso vale per tutti i numeri interi. Poi il quadrato unitario è formato da $q^2$ quadratini di lato $\tfrac1q$, quindi ciascuno di essi ha area $\tfrac1{q^2}$. Un rettangolo con lati $\tfrac pq$ e $\tfrac rq$ è formato da $pr$ quadratini, quindi la sua area è $\tfrac{pr}{q^2} = \tfrac pq \cdot \tfrac rq$ (@fig:ara-rectangle (b)). Due qualsiasi frazioni si possono scrivere con uno denominatore comune, quindi (d) vale quando entrambi i lati sono frazioni.

Per un lato come $\sqrt2$ la conta non funziona. Prendi il rettangolo $R$ con i lati $\sqrt2$ e $1$. Contiene un rettangolo con i lati $1.41$ e $1$, ed è parte di un rettangolo con i lati $1.42$ e $1$. Per la @prop:ara-parts, $1.41 \le \operatorname{area}(R) \le 1.42$. Con più decimali di $\sqrt2$ i limiti si avvicinano, e l'unico numero compreso tra tutti loro è $\sqrt2$. Quindi qui vale pure (d), ma la dimostrazione richiede questo serraggio, un limite, e i numeri reali che lo sostengono. Euclide incontrò lo stesso problema con i rapporti, come ci ha detto il @rem:smr-not-fractions. Noi prendiamo (d) come assioma e spendiamo l'impegno sulla geometria invece. L'@exr:ara-fractions ti chiede di scrivere i passi per le frazioni.
:::

::: figure fig:ara-rectangle {fig=s16-ara-rectangle width=0.62}
(a) Un rettangolo con lati 3 e 2 è formato da 6 quadrati unitari. (b) Il quadrato unitario è formato da 9 quadrati di lato $\tfrac13$. Il rettangolo colorato con lati $\tfrac23$ e $\tfrac13$ è formato da 2 di essi, quindi la sua area è $\tfrac29$.
:::

::: pitfall pit:ara-perimeter (Perimetri uguali, aree diverse)
Un errore comune è pensare che figure con perimetri uguali abbiano aree uguali. Un rettangolo con lati 9 cm e 1 cm e un quadrato di lato 5 cm hanno entrambi perimetro 20 cm. Le loro aree sono 9 cm² e 25 cm². Tagliare e spostare pezzi conserva l'area, ma può cambiare il perimetro di qualsiasi quantità.
:::

::: check chk:ara-axioms
1. Una regione è formata da un quadrato di lato 4 cm e da un rettangolo con lati 4 cm e 3 cm, che condividono un lato. Quali parti dell'Assioma 7 danno la sua area, e quanto vale?
2. Una figura formata da due triangoli che condividono solo un vertice è una regione poligonale?
3. Perché l'Assioma 7 (b) riguarda solo i triangoli, e non tutti i poligoni?
:::
