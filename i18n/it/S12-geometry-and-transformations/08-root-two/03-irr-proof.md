---
title: La dimostrazione
source: content/S12-geometry-and-transformations/08-root-two/03-irr-proof.md
source_hash: "8f875a11"
translator: agent
reviewed_by: ""
---

La dimostrazione usa i numeri pari e dispari. Un numero intero è pari quando è $2k$ per un numero intero $k$, e dispari quando è $2k + 1$. Ogni numero intero è pari o dispari, non entrambi.

::: proposition prop:irr-odd-square (Il quadrato di un numero dispari)
Il quadrato di un numero dispari è dispari. Quindi se $p^2$ è pari, allora $p$ è pari.
:::

::: proof
Sia $p = 2k + 1$ dispari. Allora
$$
p^2 = (2k + 1)^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1,
$$
e questo è dispari. Ora sia $p^2$ pari. Se $p$ fosse dispari, allora $p^2$ sarebbe dispari, come mostra la prima parte. Quindi $p$ non è dispari, e $p$ è pari.
:::

La @fig:irr-odd-square mostra la prima parte con dei punti. Un quadrato di $2k + 1$ righe di $2k + 1$ punti è formato da quattro blocchi di $k$ per $k$ punti, quattro strisce di $k$ punti e un punto al centro. Senza il punto centrale, i punti formano coppie.

::: figure fig:irr-odd-square {fig=s12-irr-odd-square width=0.4}
Un quadrato di 7 per 7 punti, con $k = 3$. Quattro blocchi di 3 per 3 punti, quattro strisce di 3 punti e un punto centrale. Quindi $7^2 = 4 \cdot 9 + 4 \cdot 3 + 1$ è dispari.
:::

## Dimostrazione per assurdo

La dimostrazione del prossimo teorema ha una forma che non hai incontrato spesso. Per dimostrare che una frase è vera, supponi che sia falsa. Poi ragiona passo per passo fino a ottenere una frase impossibile, come «questo numero è pari e dispari». Un ragionamento corretto non può partire da una frase vera e arrivare a una frase impossibile. Quindi la supposizione iniziale era falsa, e la frase è vera. Questa forma è una dimostrazione per assurdo.

::: theorem thm:irr-root-two ($\sqrt{2}$ non è una frazione)
Non esistono numeri interi $p$ e $q \ge 1$ tali che $\left(\frac{p}{q}\right)^2 = 2$. Quindi $\sqrt{2}$ non è una frazione.
:::

::: proof
Supponiamo che esistano numeri così. Ogni frazione ha una forma irriducibile, quindi possiamo scegliere $\frac{p}{q}$ in forma irriducibile: $p$ e $q$ non hanno un fattore comune maggiore di 1. Come nella @sec:irr-search, $p^2 = 2q^2$. Quindi $p^2$ è pari, e per la @prop:irr-odd-square, $p$ è pari. Scriviamo $p = 2m$. Allora $4m^2 = 2q^2$, quindi $q^2 = 2m^2$. Ora $q^2$ è pari, quindi anche $q$ è pari. Allora $p$ e $q$ hanno il fattore comune 2. Questo è impossibile per una frazione in forma irriducibile. Quindi la supposizione è falsa, e una frazione così non esiste.
:::

La @fig:irr-proof-chain mostra i passi della dimostrazione in fila. La prima casella è la supposizione, e l'ultima casella la contraddice.

::: figure fig:irr-proof-chain {fig=s12-irr-proof-chain width=0.95}
I passi della dimostrazione del @thm:irr-root-two. La supposizione è nella prima casella. Ogni freccia è un passo. L'ultima casella dice che la frazione non è in forma irriducibile, il che contraddice la prima casella.
:::

Perché chiediamo la forma irriducibile? Senza, la dimostrazione mostra solo che $p$ e $q$ sono pari. Allora $\frac{p}{q} = \frac{p/2}{q/2}$, e questa frazione ha un denominatore più piccolo, quindi possiamo ripetere gli stessi passi. I denominatori diventano sempre più piccoli, ma un numero intero $q \ge 1$ non può diventare più piccolo per sempre. La forma irriducibile racchiude tutti questi passi in uno solo.

::: definition def:irr-irrational (Numero irrazionale)
Un numero sulla retta dei numeri che non è razionale è **irrazionale**.
:::

Il numero $\sqrt{2}$ è positivo, quindi se fosse razionale, sarebbe una frazione $\frac{p}{q}$. Per il @thm:irr-root-two, non lo è. Quindi $\sqrt{2}$ è irrazionale. È il primo numero irrazionale della serie.

## Una dimostrazione con i quadrati

Esiste anche una dimostrazione con i disegni. Supponiamo che $p^2 = 2q^2$ per numeri interi $p > q \ge 1$, e prendi il più piccolo $p$ così. Disegna un quadrato di lato $p$, e metti due quadrati di lato $q$ in due angoli opposti, come nella @fig:irr-squares-proof.

::: figure fig:irr-squares-proof {fig=s12-irr-squares-proof width=0.45}
Un quadrato di lato $p$ con due quadrati di lato $q$ in angoli opposti. Si sovrappongono in un quadrato di lato $2q - p$, e lasciano scoperti due quadrati d'angolo di lato $p - q$.
:::

I due quadrati di lato $q$ hanno area totale $2q^2 = p^2$, l'area del quadrato grande. Quindi l'area che coprono due volte, il quadrato centrale, è uguale all'area che non coprono, i due quadrati d'angolo:
$$
(2q - p)^2 = 2(p - q)^2 .
$$
I numeri $2q - p$ e $p - q$ sono numeri interi. Non sono 0, perché $q < p < 2q$, da $q^2 < p^2 < 4q^2$. E $2q - p < p$. Quindi abbiamo una soluzione più piccola, e questo contraddice la scelta di $p$.

::: check chk:irr-proof
1. $15^2$ è pari o dispari? Rispondi senza calcolare.
2. Nella dimostrazione del @thm:irr-root-two, perché possiamo supporre che la frazione sia in forma irriducibile?
3. Prendi $p = 17$ e $q = 12$ nella @fig:irr-squares-proof. Calcola $2q - p$ e $p - q$, e confronta $(2q - p)^2$ con $2(p - q)^2$.
:::
