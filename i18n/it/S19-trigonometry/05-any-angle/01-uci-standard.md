---
title: "Angoli che ruotano"
source: content/S19-trigonometry/05-any-angle/01-uci-standard.md
source_hash: "c5a46aa9"
translator: agent
reviewed_by: ""
---

La lancetta dei minuti di un orologio compie un giro di $360^\circ$ in un'ora e di $720^\circ$ in due ore. Una vite che sviti di un quarto di giro ruota di $90^\circ$ nella direzione opposta. In questi esempi un angolo è una quantità di rotazione, con una direzione. L'angolo di un triangolo non è mai maggiore di $180^\circ$, ma una quantità di rotazione può essere qualsiasi numero di gradi. In questa sezione collochiamo questi angoli su un piano cartesiano.

## Posizione normale

Misuriamo ogni angolo a partire da una semiretta fissa, l'asse $x$ positivo. Una semiretta che ruota attorno all'origine parte da questa semiretta e si ferma su un'altra semiretta.

::: definition def:uci-standard (Angolo in posizione normale)
Un angolo è in **posizione normale** quando ha il vertice nell'origine $O$ e parte dall'asse $x$ positivo. L'asse $x$ positivo è il suo lato iniziale. La semiretta su cui la rotazione si ferma è il suo lato finale. Un angolo positivo ruota in senso antiorario, e un angolo negativo ruota in senso orario.
:::

La regola dei segni è quella di S12, dove una rotazione di un angolo positivo è antioraria (@def:mov-turn). La @fig:uci-standard mostra tre angoli in posizione normale. L'angolo $120^\circ$ ruota in senso antiorario oltre l'asse $y$ positivo e si ferma nel secondo quadrante. L'angolo $-45^\circ$ ruota in senso orario e si ferma nel quarto quadrante. L'angolo $405^\circ$ compie un giro completo e poi altri $45^\circ$.

::: figure fig:uci-standard {fig=s19-uci-standard width=1}
Tre angoli in posizione normale: (a) $120^\circ$, (b) $-45^\circ$, (c) $405^\circ = 360^\circ + 45^\circ$. Il lato iniziale è l'asse $x$ positivo e la freccia indica la rotazione fino al lato finale.
:::

Un angolo in posizione normale «si trova in» un quadrante quando il suo lato finale si trova in quel quadrante. Quindi $120^\circ$ si trova nel secondo quadrante e $-45^\circ$ nel quarto. Quando il lato finale sta su un asse, come per $0^\circ$, $90^\circ$, $180^\circ$ e $270^\circ$, l'angolo non si trova in nessun quadrante. Chiamiamo questi angoli angoli quadrantali.

## Angoli con lo stesso lato finale

Gli angoli $45^\circ$ e $405^\circ$ si fermano sulla stessa semiretta. Lo stesso vale per $-45^\circ$ e $315^\circ$: una rotazione oraria di $45^\circ$ finisce dove finisce una rotazione antioraria di $315^\circ$, perché $45 + 315 = 360$.

::: definition def:uci-coterminal (Angoli coterminali)
Due angoli in posizione normale sono **angoli coterminali** quando hanno lo stesso lato finale.
:::

::: proposition prop:uci-coterminal (Angoli coterminali differiscono di giri interi)
Gli angoli $\alpha$ e $\beta$ sono coterminali esattamente quando $\beta = \alpha + k \cdot 360^\circ$ per un numero intero $k$.
:::

::: proof
Un giro completo, di $360^\circ$ o di $-360^\circ$, riporta ogni semiretta su se stessa. Quindi se $\beta = \alpha + k \cdot 360^\circ$, l'angolo $\beta$ è l'angolo $\alpha$ seguito da $|k|$ giri completi, e si ferma sulla stessa semiretta.

Viceversa, siano $\alpha$ e $\beta$ coterminali e sia $\gamma = \beta - \alpha$. Una rotazione di $\alpha$ seguita da una rotazione di $\gamma$ è una rotazione di $\beta$. Quindi la rotazione di $\gamma$ riporta il lato finale di $\alpha$ su se stesso. Dividi $\gamma$ per 360 con resto: $\gamma = k \cdot 360^\circ + \rho$ con $k$ intero e $0 \le \rho < 360^\circ$. I giri completi non spostano la semiretta, quindi anche la rotazione di $\rho$ riporta la semiretta su se stessa. Una rotazione di un angolo strettamente compreso tra $0^\circ$ e $360^\circ$ porta ogni semiretta uscente dall'origine in un'altra semiretta. Quindi $\rho = 0$ e $\beta = \alpha + k \cdot 360^\circ$.
:::

Ogni angolo ha esattamente un angolo coterminale nell'intervallo $0^\circ \le \theta < 360^\circ$. Per trovarlo, somma o sottrai $360^\circ$ finché il risultato rientra in questo intervallo.

::: example ex:uci-coterminal (Trovare angoli coterminali)
(a) $1000^\circ = 2 \cdot 360^\circ + 280^\circ$, quindi $1000^\circ$ è coterminale con $280^\circ$ e si trova nel quarto quadrante.

(b) $-200^\circ + 360^\circ = 160^\circ$, quindi $-200^\circ$ si trova nel secondo quadrante.

(c) Gli angoli coterminali con $60^\circ$ sono $\ldots, -660^\circ, -300^\circ, 60^\circ, 420^\circ, 780^\circ, \ldots$. Solo $60^\circ$ è compreso tra $0^\circ$ e $360^\circ$.
:::

::: pitfall pit:uci-negative-quadrant (Un angolo negativo nel quadrante sbagliato)
L'angolo $-120^\circ$ non si trova nel secondo quadrante. Ruota in senso orario dall'asse $x$ positivo, oltre l'asse $y$ negativo, e si ferma nel terzo quadrante. Il suo angolo coterminale tra $0^\circ$ e $360^\circ$ è $-120^\circ + 360^\circ = 240^\circ$, il che lo conferma. Disegna la rotazione prima di indicare il quadrante.
:::

## Ruotare e contare

Un angolo in posizione normale registra più del suo lato finale. La ruota della @fig:uci-opening ruota di $30^\circ$ oppure di $390^\circ$, e il sedile si ferma nello stesso punto. Ma nel secondo caso ha fatto un giro in più. Per la posizione del sedile conta solo il lato finale. Quindi in questo capitolo tutto ciò che dipende da un punto del lato finale, come il seno e il coseno, assume lo stesso valore per angoli coterminali.

::: example ex:uci-clock (La lancetta dei minuti)
Alle 3:00 la lancetta dei minuti di un orologio punta sul 12. Mettiamo il centro dell'orologio nell'origine e il 3 sull'asse $x$ positivo, così la lancetta parte dall'angolo $90^\circ$. In un minuto ruota di $6^\circ$ in senso orario, cioè di $-6^\circ$. Alle 3:25 ha ruotato di $-150^\circ$ e si trova a $90^\circ - 150^\circ = -60^\circ$. Questo angolo si trova nel quarto quadrante e la lancetta punta sul 5. Alle 5:25 ha compiuto altri due giri completi, per un totale di $-870^\circ$, e punta di nuovo sul 5.
:::

::: check chk:uci-standard
1. In quale quadrante si trova ciascun angolo: $200^\circ$, $-30^\circ$, $480^\circ$, $-400^\circ$?
2. Trova l'angolo tra $0^\circ$ e $360^\circ$ che è coterminale con $-1000^\circ$.
3. Sono coterminali $-75^\circ$ e $645^\circ$? Indica una ragione.
:::
