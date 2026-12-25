---
title: Soluzioni
source: content/S12-geometry-and-transformations/08-root-two/solutions.md
source_hash: "daf40cc6"
translator: agent
reviewed_by: ""
---

::: answer chk:irr-diagonal
1. $5\sqrt{2}$ cm, circa $7.1$ cm.
2. $\sqrt{8}$. È il lato del quadrato inclinato nella @fig:irr-meno (c), la diagonale di un quadrato di lato 2. Quindi $\sqrt{8} = 2\sqrt{2} \approx 2.83$.
3. $1.414^2 = 1.999396 < 2 < 2.002225 = 1.415^2$, quindi $1.414 < \sqrt{2} < 1.415$.
:::

::: answer chk:irr-search
1. $p = 4$, perché $\frac{4}{3} \approx 1.33$ è più vicino di $\frac{5}{3} \approx 1.67$. Poi $p^2 - 2q^2 = 16 - 18 = -2$.
2. $\left(\frac{7}{5}\right)^2 = \frac{49}{25} = 1.96$, minore di 2.
3. Lo studente non ha provato i denominatori più grandi di 1000. Uno di loro potrebbe funzionare. Una ricerca non può provare tutti i numeri interi.
:::

::: answer chk:irr-proof
1. Dispari, perché 15 è dispari. Questa è la @prop:irr-odd-square.
2. Ogni frazione ha una forma irriducibile con lo stesso valore: dividi numeratore e denominatore per il loro massimo comun divisore. Quindi se $\sqrt{2}$ è una frazione, è anche una frazione in forma irriducibile.
3. $2q - p = 7$ e $p - q = 5$. Allora $(2q - p)^2 = 49$ e $2(p - q)^2 = 50$. Non sono uguali, perché $17^2 = 289$ non è $2 \cdot 12^2 = 288$. La figura dà aree uguali solo per una soluzione esatta.
:::

::: answer chk:irr-other-roots
1. $\sqrt{49} = 7$ e $\sqrt{121} = 11$ sono razionali. $\sqrt{50}$ e $\sqrt{200}$ sono irrazionali, perché $50 = 2 \cdot 5^2$ e $200 = 2^3 \cdot 5^2$ hanno il 2 con esponente dispari.
2. È irrazionale. Il numero $\sqrt{3}$ è irrazionale per il @thm:irr-whole-root, e 5 è razionale, quindi $5 + \sqrt{3}$ è irrazionale per la @prop:irr-sum.
3. $\sqrt{3}$ e $\sqrt{3}$. Un'altra coppia è $\sqrt{6}$ e $\frac{\sqrt{6}}{2}$, perché $\sqrt{6} \cdot \sqrt{6} = 6$.
:::

::: answer chk:irr-real-line
1. Disegna un quadrato di lato 1 sul segmento da 0 a 1. Metti il compasso su 0 e aprilo fino al vertice opposto. Ruotalo verso destra per segnare $\sqrt{2}$, e verso sinistra per segnare $-\sqrt{2}$.
2. La media: $\frac{1}{2}\left(\frac{41}{29} + \frac{3}{2}\right) = \frac{1}{2} \cdot \frac{82 + 87}{58} = \frac{169}{116}$.
3. Razionale: $0.75 = \frac{3}{4}$, $\sqrt{16} = 4$ e $0.\overline{12} = \frac{4}{33}$. Irrazionale: $\sqrt{17}$, perché 17 non è un quadrato perfetto, e $2\pi$, per la @prop:irr-sum.
:::

::: solution exr:irr-diagonals
1. $3\sqrt{2} \approx 4.24$ cm.
2. $10\sqrt{2} \approx 14.14$ m.
3. $0.5\sqrt{2} \approx 0.71$ m.
:::

::: solution exr:irr-even-odd
1. Dispari. 2. Pari. 3. Dispari. 4. Sì: $n^2$ è pari, quindi $n$ è pari per la @prop:irr-odd-square. Infatti $n = 12$.
:::

::: solution exr:irr-sort
1. Razionale: $\sqrt{25} = 5$.
2. Irrazionale: 26 non è un quadrato perfetto.
3. Razionale: $\sqrt{0.36} = 0.6$.
4. Razionale: è una frazione.
5. Irrazionale: $8 = 2^3$ ha un esponente dispari.
6. Irrazionale: $\sqrt{5}$ è irrazionale, quindi $2 + \sqrt{5}$ è irrazionale per la @prop:irr-sum.
:::

::: solution exr:irr-closest
Per $q = 4$: $p = 6$, e $36 - 32 = 4$. Per $q = 6$: $p = 8$, e $64 - 72 = -8$. Per $q = 8$: $p = 11$, e $121 - 128 = -7$. Nessuno di questi è 0.
:::

::: solution exr:irr-squeeze-three
$1.7^2 = 2.89$ e $1.8^2 = 3.24$, quindi $1.7 < \sqrt{3} < 1.8$. Poi $1.73^2 = 2.9929$ e $1.74^2 = 3.0276$, quindi $1.73 < \sqrt{3} < 1.74$.
:::

::: solution exr:irr-on-line
Segna $\sqrt{2}$ e $-\sqrt{2}$ come nell'@alg:irr-compass e nel @chk:irr-real-line. Per $1 + \sqrt{2}$, metti il compasso su 1 e aprilo fino al vertice opposto di un quadrato di lato 1 sul segmento da 1 a 2. Ruotalo verso destra.
:::

::: solution exr:irr-root-three
Ogni numero intero è $3k$, $3k + 1$ oppure $3k + 2$. I quadrati sono $(3k + 1)^2 = 3(3k^2 + 2k) + 1$ e $(3k + 2)^2 = 3(3k^2 + 4k + 1) + 1$. Nessuno dei due è un multiplo di 3. Quindi se $p^2$ è un multiplo di 3, allora $p$ è un multiplo di 3. Ora supponi che $\frac{p}{q}$ sia in forma irriducibile e che $p^2 = 3q^2$. Allora $p^2$ è un multiplo di 3, quindi $p = 3m$. Allora $9m^2 = 3q^2$, quindi $q^2 = 3m^2$, e anche $q$ è un multiplo di 3. Questo contraddice la forma irriducibile.
:::

::: solution exr:irr-factors
$12 = 2^2 \cdot 3$, $48 = 2^4 \cdot 3$, $50 = 2 \cdot 5^2$ e $1000 = 2^3 \cdot 5^3$ hanno esponenti dispari, quindi le loro radici sono irrazionali. $225 = 3^2 \cdot 5^2$ e $1764 = 2^2 \cdot 3^2 \cdot 7^2$ hanno solo esponenti pari, quindi $\sqrt{225} = 15$ e $\sqrt{1764} = 2 \cdot 3 \cdot 7 = 42$ sono razionali.
:::

::: solution exr:irr-half
$\sqrt{\frac{9}{4}} = \frac{3}{2}$ è razionale. Il numero $\frac{\sqrt{2}}{2}$ è 0 o positivo, e $\left(\frac{\sqrt{2}}{2}\right)^2 = \frac{2}{4} = \frac{1}{2}$. Quindi $\sqrt{\frac{1}{2}} = \frac{\sqrt{2}}{2} = \frac{1}{2} \cdot \sqrt{2}$. Per la @prop:irr-sum con $r = \frac{1}{2}$, è irrazionale.
:::

::: solution exr:irr-meno-three
Disegna quattro quadrati di lato 3 dentro un quadrato di lato 6, e disegna il quadrato inclinato sulle quattro diagonali. Contiene quattro mezzi quadrati di area 9, quindi la sua area è 18. Il suo lato è $\sqrt{18} = 3\sqrt{2} \approx 4.24$.
:::

::: solution exr:irr-next
Le frazioni sono $\frac{3}{2}$, $\frac{7}{5}$, $\frac{17}{12}$, $\frac{41}{29}$ e $\frac{99}{70}$. I numeri $p^2 - 2q^2$ sono $-1$ per $\frac{1}{1}$, poi $1, -1, 1, -1, 1$. Il segno cambia a ogni passo, e il valore assoluto resta 1. Quindi le frazioni si trovano ora a destra ora a sinistra di $\sqrt{2}$.
:::

::: solution exr:irr-four
Da $4m^2 = 4q^2$ si ottiene $m^2 = q^2$, quindi $m = q$ e $p = 2q$. Nulla dice che $q$ sia pari, quindi non c'è contraddizione. In forma irriducibile, $q = 1$ e $p = 2$. La dimostrazione deve fermarsi, perché $\sqrt{4} = \frac{2}{1}$ è una frazione, e una dimostrazione corretta non può dimostrare una frase falsa.
:::

::: solution exr:irr-paper-a0
Sia $s$ il lato corto in metri. Il lato lungo è $\sqrt{2}\,s$, quindi l'area è $\sqrt{2}\,s^2 = 1$. Allora $s^2 = \frac{1}{\sqrt{2}} \approx 0.7071$, e $s \approx 0.8409$ m, circa 841 mm. Il lato lungo è $\sqrt{2}\,s \approx 1.1892$ m, circa 1189 mm. Ogni piega dimezza il lato lungo: A1 è circa 594 mm per 841 mm, A2 circa 420 per 594, A3 circa 297 per 420, e A4 circa 210 per 297.
:::

::: hint exr:irr-pell
Sviluppa entrambi i quadrati e raccogli i termini.
:::

::: solution exr:irr-pell
$(p + 2q)^2 - 2(p + q)^2 = p^2 + 4pq + 4q^2 - 2p^2 - 4pq - 2q^2 = -(p^2 - 2q^2)$. Quindi $1$ diventa $-1$, e $-1$ diventa $1$. Il nuovo denominatore $p + q$ è più grande di $q$. Se $p^2 - 2q^2 = \pm 1$, allora $\left(\frac{p}{q}\right)^2 - 2 = \pm\frac{1}{q^2}$. Quindi il quadrato della frazione differisce da 2 di $\frac{1}{q^2}$, e questo diventa più piccolo a ogni passo.
:::

::: hint exr:irr-cube-root
Segui la dimostrazione del @thm:irr-root-two con $p^3 = 2q^3$. Il cubo di un numero dispari è dispari.
:::

::: solution exr:irr-cube-root
Supponiamo che $\left(\frac{p}{q}\right)^3 = 2$ con $\frac{p}{q}$ in forma irriducibile. Allora $p^3 = 2q^3$, quindi $p^3$ è pari. Il cubo di un numero dispari è un prodotto di tre numeri dispari, quindi è dispari. Quindi $p$ è pari, $p = 2m$. Allora $8m^3 = 2q^3$, quindi $q^3 = 4m^3$ è pari, e $q$ è pari. Questo contraddice la forma irriducibile.
:::

::: hint exr:irr-two-roots
Supponiamo che $\sqrt{2} + \sqrt{3} = s$ sia razionale, e calcola $s^2$.
:::

::: solution exr:irr-two-roots
Supponiamo che $\sqrt{2} + \sqrt{3} = s$ sia razionale. Allora $s^2 = 2 + 2\sqrt{2}\sqrt{3} + 3 = 5 + 2\sqrt{6}$, per il @thm:sqr-product. Quindi $\sqrt{6} = \frac{s^2 - 5}{2}$ è razionale. Ma 6 non è un quadrato perfetto, quindi $\sqrt{6}$ è irrazionale per il @thm:irr-whole-root. Questa è una contraddizione.
:::

::: hint exr:irr-between
Prima mostra che $0 < \frac{\sqrt{2}}{2} < 1$. Poi usa la @prop:irr-sum due volte.
:::

::: solution exr:irr-between
Poiché $1 < 2 < 4$, si ha $1 < \sqrt{2} < 2$, quindi $0 < \frac{\sqrt{2}}{2} < 1$. Allora $0 < (b - a) \cdot \frac{\sqrt{2}}{2} < b - a$, quindi il numero si trova tra $a$ e $b$. Il numero $\frac{b - a}{2}$ è razionale e diverso da 0, quindi $\frac{b - a}{2} \cdot \sqrt{2}$ è irrazionale per la @prop:irr-sum. Allora $a$ più questo numero è irrazionale, sempre per la @prop:irr-sum.
:::
