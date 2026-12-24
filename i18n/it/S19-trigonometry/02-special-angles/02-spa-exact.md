---
title: "Calcolo con valori esatti"
source: content/S19-trigonometry/02-special-angles/02-spa-exact.md
source_hash: "914c8ba4"
translator: agent
reviewed_by: ""
---

Un numero come $\frac{\sqrt3}{2}$ è esatto, mentre un numero come 0.8660 è approssimato. In questa sezione calcoliamo con i valori esatti della Sezione 1. Semplifichiamo espressioni, risolviamo triangoli e verifichiamo formule.

## Valori esatti e approssimazioni

Un **valore esatto** è un numero scritto con interi, frazioni e radici, senza arrotondamenti. I numeri $\frac12$, $\sqrt3$ e $\frac{\sqrt2}{2}$ sono valori esatti. Un decimale come 0.8660 è un'approssimazione di $\frac{\sqrt3}{2}$: coincide con il valore esatto fino a quattro cifre e l'errore è minore di 0.00005.

I valori esatti seguono le regole sulle radici quadrate di S15. Per esempio, $\left(\frac{\sqrt3}{2}\right)^2 = \frac{3}{4}$ esattamente, mentre $0.8660^2 = 0.74995600$, che non è $\frac34$. Gli errori di arrotondamento si accumulano quando si calcola con approssimazioni. Con i valori esatti non ci sono questi errori e si arrotonda una sola volta, alla fine, se serve un decimale.

::: example ex:spa-expressions (Tre espressioni)
Trova i valori esatti.

(a) $\sin 30^\circ \cos 60^\circ + \cos 30^\circ \sin 60^\circ = \frac12 \cdot \frac12 + \frac{\sqrt3}{2} \cdot \frac{\sqrt3}{2} = \frac14 + \frac34 = 1$.

(b) $\tan^2 60^\circ - 2 \sin^2 45^\circ = (\sqrt3)^2 - 2 \cdot \left(\frac{\sqrt2}{2}\right)^2 = 3 - 2 \cdot \frac24 = 2$.

(c) $\dfrac{\sin 60^\circ}{1 + \cos 60^\circ} = \dfrac{\sqrt3 / 2}{3/2} = \dfrac{\sqrt3}{3}$.

La risposta in (c) è $\tan 30^\circ$. Questa è la regola dell'@exr:rtt-half-tangent, $\tan \frac{A}{2} = \frac{\sin A}{1 + \cos A}$, per $A = 60^\circ$.
:::

Come in (a) e (c), le risposte sono spesso più semplici delle domande. Il Capitolo 9 spiega perché (a) dà 1.

## Razionalizzazione del denominatore

Per la tangente di $30^\circ$ abbiamo trovato $\frac{1}{\sqrt3}$. Preferiamo $\frac{\sqrt3}{3}$, senza radice al denominatore, come in S15 (@def:surd-rationalize). Entrambi sono lo stesso numero, e il secondo è più facile da confrontare e da sommare. Per eliminare una somma come $a + \sqrt b$ da un denominatore, moltiplica sopra e sotto per $a - \sqrt b$ (@prop:surd-conjugate-product).

::: example ex:spa-rationalize (Una radice in una somma)
Trova $\dfrac{1}{1 + \tan 30^\circ}$ con denominatore razionale.

Prima di tutto, $1 + \tan 30^\circ = 1 + \frac{\sqrt3}{3} = \frac{3 + \sqrt3}{3}$. Quindi
$$ \frac{1}{1 + \tan 30^\circ} = \frac{3}{3 + \sqrt3} = \frac{3(3 - \sqrt3)}{(3 + \sqrt3)(3 - \sqrt3)} = \frac{3(3 - \sqrt3)}{9 - 3} = \frac{3 - \sqrt3}{2} . $$
Una verifica con la calcolatrice: entrambi i membri valgono circa 0.6340.
:::

## Risolvere triangoli esattamente

Quando gli angoli di un triangolo rettangolo sono notevoli, i suoi lati sono valori esatti. Le regole del Capitolo 1 valgono ancora: i cateti sono $c \sin A$ e $c \cos A$, e il cateto opposto è il cateto adiacente moltiplicato per $\tan A$.

::: example ex:spa-hypotenuse-ten (L'ipotenusa 10 e l'angolo 60°)
Un triangolo rettangolo ha ipotenusa 10 e un angolo di $60^\circ$. Il cateto opposto a $60^\circ$ è $10 \sin 60^\circ = 5\sqrt3$, e il cateto adiacente è $10 \cos 60^\circ = 5$. L'area è $\frac12 \cdot 5 \cdot 5\sqrt3 = \frac{25\sqrt3}{2}$.
:::

::: example ex:spa-hexagon (Un esagono regolare)
Un esagono regolare ha lato 2. Trova la distanza tra due lati opposti e l'area.

Le rette dal centro ai sei vertici dividono l'esagono in sei triangoli. Ognuno ha angolo $\frac{360^\circ}{6} = 60^\circ$ al centro e due lati uguali, quindi anche gli altri due suoi angoli sono $60^\circ$ (@thm:cgr-base-angles e @thm:pll-angle-sum). Quindi i sei triangoli sono equilateri di lato 2. L'altezza di ciascuno è $2 \sin 60^\circ = \sqrt3$. La distanza tra due lati opposti è il doppio di questa altezza, $2\sqrt3$. L'area è $6 \cdot \frac12 \cdot 2 \cdot \sqrt3 = 6\sqrt3 \approx 10.39$.
:::

Nell'esempio successivo si usa un triangolo isoscele in un modo nuovo. La Sezione 3 usa la stessa idea per dimezzare un angolo.

::: example ex:spa-two-angles (Due angoli, una lunghezza)
Un triangolo $ABC$ ha l'angolo retto in $C$ e $\angle A = 30^\circ$. Un punto $D$ sul cateto $CA$ ha $\angle BDC = 60^\circ$ e $AD = 20$. Trova $BC$.

L'angolo $ADB$ è $180^\circ - 60^\circ = 120^\circ$. Gli angoli del triangolo $ABD$ hanno somma $180^\circ$, quindi $\angle ABD = 180^\circ - 30^\circ - 120^\circ = 30^\circ$. Il triangolo $ABD$ ha due angoli di $30^\circ$, quindi $BD = AD = 20$ (@thm:iso-converse). Nel triangolo rettangolo $BCD$, il cateto opposto a $60^\circ$ è $BC = 20 \sin 60^\circ = 10\sqrt3 \approx 17.32$.
:::

Nel Capitolo 3, $A$ e $D$ sono due punti a terra e $B$ è la cima di una torre. L'esempio misura allora l'altezza della torre.

## Verificare una formula

I valori esatti sono una buona prova per una formula. Metti un angolo notevole in entrambi i membri. Se i due membri non coincidono, la formula è falsa. Se coincidono, la formula può essere vera, ma un solo angolo non basta a dimostrarlo.

::: pitfall pit:spa-add (I rapporti non si sommano)
È vero che $\sin(A + B) = \sin A + \sin B$? Prova con $A = B = 30^\circ$. Il membro di sinistra è $\sin 60^\circ = \frac{\sqrt3}{2} \approx 0.866$, mentre quello di destra è $\frac12 + \frac12 = 1$. Quindi la regola è falsa. Allo stesso modo, $\tan(30^\circ + 30^\circ) = \sqrt3$, ma $2 \tan 30^\circ = \frac{2\sqrt3}{3} \approx 1.155$. Il Capitolo 9 dà le regole vere per $\sin(A + B)$ e $\tan(A + B)$.
:::

::: example ex:spa-test (Una formula che supera la prova)
Verifica la formula $\sin 2A = 2 \sin A \cos A$ per $A = 30^\circ$. Il membro di sinistra è $\sin 60^\circ = \frac{\sqrt3}{2}$. Il membro di destra è $2 \cdot \frac12 \cdot \frac{\sqrt3}{2} = \frac{\sqrt3}{2}$. Coincidono. La formula supera la prova anche per $A = 15^\circ$ e per $A = 22.5^\circ$ con i valori della Sezione 3, e il Capitolo 10 la dimostra per tutti gli angoli.
:::

::: check chk:spa-exact
1. Trova il valore esatto di $\sin^2 60^\circ + \cos^2 45^\circ - \tan 45^\circ$.
2. Scrivi $\dfrac{2}{\sqrt3 - 1}$ con denominatore razionale.
3. Un triangolo rettangolo ha ipotenusa 8 e un angolo di $45^\circ$. Trova esattamente i suoi cateti e la sua area.
4. Verifica la formula $\cos 2A = 2 \cos A - 1$ con $A = 30^\circ$. È vera?
:::
