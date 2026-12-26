---
title: Riepilogo
source: content/A5-galois-theory/03-ruler-compass/summary.md
source_hash: "5e212d9b"
translator: agent
reviewed_by: ""
---

- Un numero complesso è costruibile quando il suo punto si può raggiungere da 0 e 1 con riga e compasso (@def:rcc-constructible-number). Ciò accade esattamente quando la parte reale e la parte immaginaria sono costruibili (@prop:rcc-coordinates).
- I numeri costruibili formano un sottocampo di $\mathbb{C}$ chiuso rispetto alle radici quadrate e al coniugio complesso (@prop:rcc-field).
- Due rette si intersecano risolvendo un'equazione lineare, una retta e una circonferenza risolvendo un'equazione di secondo grado, e due circonferenze si intersecano lungo la loro corda comune. Quindi un singolo passo aggiunge al più una radice quadrata, e un nuovo punto si trova sopra $F(\sqrt d)$ con $d \in F$ (@prop:rcc-new-point-degree).
- Un numero è costruibile esattamente quando si trova in cima a una torre di estensioni quadratiche $\mathbb{Q} = K_0 \subset K_1 \subset \dots \subset K_n$ (@thm:rcc-tower). Per la legge della torre, il suo grado su $\mathbb{Q}$ è allora una potenza di 2 (@thm:rcc-wantzel).
- Un polinomio irriducibile di terzo grado ha radici di grado 3, che non sono costruibili (@thm:rcc-cube). Quindi $\sqrt[3]{2}$ non è costruibile e nessuna costruzione raddoppia il cubo.
- Poiché $\cos 3\theta = 4\cos^3\theta - 3\cos\theta$, il numero $2\cos 20^\circ$ è radice del polinomio irriducibile di terzo grado $x^3 - 3x - 1$ (@prop:rcc-cos20). Quindi nessuna costruzione triseca l'angolo di $60^\circ$ (@thm:rcc-trisection). Con una riga con due tacche si può trisecare, perché farla scorrere equivale a risolvere un'equazione di terzo grado.
- Lindemann dimostrò che $\pi$ è trascendente, quindi $\sqrt\pi$ non è costruibile e nessuna costruzione quadra il cerchio (@prop:rcc-squaring). I numeri costruibili sono numerabili.
- $2\cos 72^\circ = \frac{\sqrt 5 - 1}{2}$ dà il pentagono (@prop:rcc-pentagon). $2\cos\frac{2\pi}{7}$ è radice del polinomio irriducibile di terzo grado $x^3 + x^2 - 2x - 1$, quindi l'ettagono non è costruibile (@prop:rcc-heptagon).
- Una radice primitiva dell'unità di ordine $p^a$ ha grado $p^{a-1}(p - 1)$ (@lem:rcc-prime-power). Quindi il poligono regolare di $n$ lati richiede $n = 2^k p_1 \cdots p_r$ con primi di Fermat distinti $p_i = 2^{2^{m_i}} + 1$ (@thm:rcc-polygon-necessary). I primi di Fermat noti sono 3, 5, 17, 257 e 65537. La condizione dice che $\varphi(n)$ è una potenza di 2, e 24 valori di $n$ fino a 100 la soddisfano.
- Un grado che è una potenza di 2 non basta. La radice di $x^4 - x - 1$ ha grado 4 e non è costruibile (@ex:rcc-quartic), e solo il gruppo di Galois del Capitolo 6 può dimostrarlo.
