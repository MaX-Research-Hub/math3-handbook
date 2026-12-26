---
title: La trisezione dell'angolo
source: content/A5-galois-theory/03-ruler-compass/04-rcc-trisect.md
source_hash: "d3ede9e9"
translator: agent
reviewed_by: ""
---

Un angolo $\theta$ è determinato da tre punti: il vertice 0, il punto 1 su un lato e il punto $e^{i\theta}$ sull'altro. L'angolo è costruibile quando $e^{i\theta}$ è un numero costruibile. Poiché $e^{i\theta} = \cos\theta + i\sin\theta$ e $\sin\theta = \pm\sqrt{1 - \cos^2\theta}$, ciò accade esattamente quando $\cos\theta$ è costruibile (@prop:rcc-coordinates).

## La formula di triplicazione

Sviluppiamo $(\cos\theta + i\sin\theta)^3 = \cos 3\theta + i\sin 3\theta$ e prendiamo le parti reali. Con $c = \cos\theta$ e $\sin^2\theta = 1 - c^2$,
$$ \cos 3\theta = c^3 - 3c\sin^2\theta = 4c^3 - 3c . $$ {#eq:rcc-triple}
Quindi trisecare un angolo $3\theta$ significa risolvere l'equazione di terzo grado $4c^3 - 3c = \cos 3\theta$ rispetto a $c = \cos\theta$. Per $3\theta = 90^\circ$ l'equazione è $4c^3 - 3c = 0$, con radice $c = \cos 30^\circ = \sqrt 3/2$. Per $3\theta = 60^\circ$ è $4c^3 - 3c = \frac12$.

::: proposition prop:rcc-cos20 (Il coseno di 20 gradi)
Il numero $x = 2\cos 20^\circ$ è una radice di $x^3 - 3x - 1$, e questo polinomio è irriducibile su $\mathbb{Q}$. Quindi $\cos 20^\circ$ ha grado 3 su $\mathbb{Q}$.
:::

::: proof
Poniamo $\theta = 20^\circ$ nell'@eq:rcc-triple: $4c^3 - 3c = \cos 60^\circ = \frac12$. Moltiplichiamo per 2 e poniamo $x = 2c$: allora $x^3 - 3x - 1 = 0$. Una radice razionale di questo polinomio monico è un intero che divide 1. Ma $1 - 3 - 1 = -3$ e $-1 + 3 - 1 = 1$, quindi non ce n'è nessuna, e il polinomio è irriducibile per il @thm:irrt-degree-three. Poiché $\mathbb{Q}(\cos 20^\circ) = \mathbb{Q}(x)$, entrambi hanno grado 3.
:::

::: lean prop:rcc-cos20
:::

Le tre radici di $x^3 - 3x - 1$ sono $2\cos 20^\circ$, $2\cos 140^\circ$ e $2\cos 260^\circ$, poiché ciascuno di questi angoli ha triplo $60^\circ$ a meno di un multiplo di $360^\circ$. La @fig:rcc-trisect mostra l'angolo e il grafico del polinomio.

::: figure fig:rcc-trisect {fig=a5-rcc-trisect width=0.95}
A sinistra: l'angolo di $60^\circ$ in 0, con il punto $e^{i\pi/3}$ sulla circonferenza goniometrica, e il suo terzo, $20^\circ$, con $e^{i\pi/9}$. A destra: il grafico di $x^3 - 3x - 1$ con le sue tre radici reali $2\cos 20^\circ \approx 1.879$, $2\cos 140^\circ \approx -1.532$ e $2\cos 260^\circ \approx -0.347$. Nessuna di esse è razionale, quindi tutte hanno grado 3.
:::

::: theorem thm:rcc-trisection (L'angolo di 60 gradi non può essere trisecato) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
L'angolo di $60^\circ$ è costruibile, ma l'angolo di $20^\circ$ non lo è. Quindi nessuna costruzione con riga e compasso triseca ogni angolo.
:::

::: proof
Il punto $e^{i\pi/3} = \frac12 + \frac{\sqrt 3}{2}i$ è costruibile, perché è il terzo vertice del triangolo equilatero sul segmento da 0 a 1. Se l'angolo di $20^\circ$ fosse costruibile, allora $\cos 20^\circ$ sarebbe costruibile e, per il @thm:rcc-wantzel, il suo grado sarebbe una potenza di 2. Per la @prop:rcc-cos20 il suo grado è 3. Una costruzione che trisecasse ogni angolo trisecherebbe l'angolo di $60^\circ$, che è determinato dai punti costruibili 0, 1 e $e^{i\pi/3}$, e quindi costruirebbe $e^{i\pi/9}$ a partire da 0 e 1.
:::

Questo dimostra il @thm:cns-impossible (b) di S16.

## Angoli che possono essere trisecati

Il teorema riguarda un'unica costruzione per tutti gli angoli. Molti singoli angoli possono essere trisecati.

- L'angolo di $90^\circ$: il suo terzo, $30^\circ$, è costruibile, con $\cos 30^\circ = \sqrt 3/2$.
- L'angolo di $180^\circ$: il suo terzo è $60^\circ$.
- Ogni angolo $3\theta$ con $\theta$ costruibile, come $3 \cdot 15^\circ = 45^\circ$ (@ex:rcc-tower-15).

Se è dato un angolo $\varphi$, la domanda è se $\cos(\varphi/3)$ si trovi in cima a una torre di estensioni quadratiche di $\mathbb{Q}(\cos\varphi)$ e non di $\mathbb{Q}$. Per $\varphi = 60^\circ$ i due campi coincidono. L'@exr:rcc-trisect-criterion mostra che $\varphi$ può essere trisecato esattamente quando $4x^3 - 3x - \cos\varphi$ è riducibile su $\mathbb{Q}(\cos\varphi)$. Se $\cos\varphi$ è trascendente, quel polinomio è irriducibile su $\mathbb{Q}(\cos\varphi)$, quindi la maggior parte degli angoli non può essere trisecata.

## Una riga con due tacche

Con uno strumento in più, ogni angolo può essere trisecato. In S16 c'è la costruzione tratta dai *Lemmi* attribuiti ad Archimede (@rem:cns-neusis). La @fig:rcc-neusis la ripresenta.

::: figure fig:rcc-neusis {fig=a5-rcc-neusis width=0.7}
La trisezione di Archimede con una riga con due tacche. L'angolo $3x$ ha il vertice nel centro $O$ di una circonferenza di raggio $r$, con $B$ sulla circonferenza. Una riga passante per $B$ porta due tacche $C$ e $D$ a distanza $r$. Falla scorrere finché $D$ sta sulla retta passante per $O$ e $C$ sta sulla circonferenza. Allora l'angolo in $D$ è $x$.
:::

::: remark rem:rcc-neusis-cubic (Perché la riga con le tacche è fuori dalle regole)
Il passo «falla scorrere finché $D$ sta sulla retta» non è un incontro tra rette e circonferenze già tracciate. In coordinate risolve un'equazione di terzo grado, cioè l'@eq:rcc-triple per $\cos x$. Quindi la riga con le tacche sfugge al conteggio dei gradi della @prop:rcc-new-point-degree, e può anche raddoppiare il cubo. I teoremi di questo capitolo riguardano la riga senza tacche.
:::

::: check chk:rcc-trisect
1. Usa l'@eq:rcc-triple per dimostrare che $2\cos 40^\circ$ è una radice di $x^3 - 3x + 1$.
2. L'angolo di $45^\circ$ può essere trisecato? E quello di $30^\circ$?
3. L'angolo $3\theta$ ha $\cos 3\theta = -\frac{9}{16}$. Verifica che $c = \frac34$ è soluzione di $4c^3 - 3c = -\frac{9}{16}$. L'angolo $\theta$ è costruibile?
:::
