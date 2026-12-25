---
title: Soluzioni
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/solutions.md
source_hash: "98976418"
translator: agent
reviewed_by: ""
---

::: answer chk:dist-two-points
1. Le differenze sono 8 e 15, quindi la distanza è $\sqrt{64 + 225} = \sqrt{289} = 17$.
2. Le differenze sono $2 - (-3) = 5$ e $-8 - 4 = -12$, quindi la distanza è $\sqrt{25 + 144} = 13$.
3. $\sqrt{36 + 64} = \sqrt{100} = 10$ e $\sqrt{4 + 9} = \sqrt{13}$.
4. Lo studente ha sommato i due cateti, $2 + 2 = 4$. La distanza è $\sqrt{2^2 + 2^2} = \sqrt{8} \approx 2.83$. È più corta del percorso lungo i due cateti.
:::

::: answer chk:dist-midpoint
1. $\left(\frac{-4 + 10}{2}, \frac{7 - 1}{2}\right) = (3, 3)$.
2. $\left(\frac{0.5 + 2}{2}, \frac{3 - 3}{2}\right) = (1.25, 0)$.
3. $Q = (2 \cdot 0 - 3, \ 2 \cdot 0 + 7) = (-3, 7)$. Il punto $Q$ è l'immagine simmetrica di $P$ rispetto all'origine.
:::

::: answer chk:dist-circles
1. $(x + 1)^2 + (y - 3)^2 = 25$.
2. Il centro è $(4, 0)$ e il raggio è $\sqrt{7}$.
3. $1^2 + (1 + 2)^2 = 1 + 9 = 10$. È più di 9, quindi il punto è esterno.
:::

::: answer chk:dist-shapes
1. I quadrati dei lati sono $4^2 + 1^2 = 17$, $(-1)^2 + 4^2 = 17$ e $3^2 + 5^2 = 34$. Poiché $17 + 17 = 34$, c'è un angolo retto in $(4, 1)$, opposto al lato più lungo.
2. I lati sono $6$, $\sqrt{3^2 + 4^2} = 5$ e $\sqrt{(-3)^2 + 4^2} = 5$. Due lati sono uguali, quindi il triangolo è isoscele.
3. Le diagonali $PR$ e $QS$ hanno lo stesso punto medio. Il punto medio di $QS$ è $(3, 3.5)$, quindi $R = (2 \cdot 3 - 1, \ 2 \cdot 3.5 - 1) = (5, 6)$.
:::

::: answer chk:dist-space
1. $\sqrt{4 + 36 + 81} = \sqrt{121} = 11$ cm.
2. $4\sqrt{3}$ cm, circa 6.93 cm.
3. $\sqrt{4 + 100 + 121} = \sqrt{225} = 15$.
:::

::: solution exr:dist-find
1. $\sqrt{9 + 16} = 5$.
2. $\sqrt{64 + 225} = \sqrt{289} = 17$.
3. I punti stanno su una retta verticale: la distanza è $|9 - (-2)| = 11$.
4. $\sqrt{9 + 4} = \sqrt{13}$.
:::

::: solution exr:dist-mid
1. $(5, 3)$.
2. $(0.5, -1)$.
3. $(-4, -5)$.
:::

::: solution exr:dist-origin-points
$\sqrt{81 + 144} = \sqrt{225} = 15$, poi $\sqrt{1 + 4} = \sqrt{5}$ e $\sqrt{0.36 + 0.64} = \sqrt{1} = 1$.
:::

::: solution exr:dist-circle-eq
1. $x^2 + y^2 = 36$.
2. $(x - 3)^2 + (y + 2)^2 = 16$.
3. Il centro è $(-1, 6)$ e il raggio è 7.
4. Il centro è $(0, 3)$ e il raggio è $\sqrt{2}$.
:::

::: solution exr:dist-box-diag
1. $\sqrt{36 + 36 + 49} = \sqrt{121} = 11$ cm.
2. $\sqrt{1 + 4 + 4} = \sqrt{9} = 3$ m.
3. $\sqrt{100 + 100 + 25} = \sqrt{225} = 15$ dm.
:::

::: solution exr:dist-error
Lo studente ha scritto $9 - 3$ invece di $9 - (-3)$. Le differenze sono $12$ e $-5$, quindi la distanza è $\sqrt{144 + 25} = \sqrt{169} = 13$.
:::

::: solution exr:dist-on-circle
Confronta ogni quadrato della distanza da $(-2, 3)$ con $13^2 = 169$.

- $(3, 15)$: $25 + 144 = 169$, sulla circonferenza.
- $(10, -2)$: $144 + 25 = 169$, sulla circonferenza.
- $(4, 10)$: $36 + 49 = 85$, interno.
- $(9, 13)$: $121 + 100 = 221$, esterno.
- $(-2, -10)$: $0 + 169 = 169$, sulla circonferenza.
:::

::: solution exr:dist-triangle-kind
1. $AB^2 = 36 + 4 = 40$, $BC^2 = 4 + 16 = 20$ e $AC^2 = 16 + 36 = 52$.
2. Il lato più lungo è $AC$. Poiché $52 < 40 + 20 = 60$, l'angolo in $B$ è acuto per il @thm:pyth-angle-test. Gli altri due angoli sono opposti a lati più corti, quindi sono anch'essi acuti. Il triangolo è acutangolo.
3. $\sqrt{40} + \sqrt{20} + \sqrt{52} \approx 6.32 + 4.47 + 7.21 = 18.0$.
:::

::: solution exr:dist-unknown
I quadrati danno $3^2 + (5 - k)^2 = 25$, quindi $(5 - k)^2 = 16$. Allora $5 - k = 4$ oppure $5 - k = -4$, e $k = 1$ oppure $k = 9$. I punti alla distanza 5 da $(4, 5)$ formano una circonferenza di raggio 5. La retta verticale $x = 1$ interseca questa circonferenza in due punti, $(1, 1)$ e $(1, 9)$.
:::

::: solution exr:dist-other-end
1. $B = (2 \cdot 2 - 6, \ 2 \cdot 3 + 1) = (-2, 7)$.
2. $B = (1.5, -4)$.
:::

::: solution exr:dist-rhombus
1. $AB^2 = 16 + 9 = 25$, $BC^2 = 25 + 0 = 25$, $CD^2 = 16 + 9 = 25$ e $DA^2 = 25$. Tutti e quattro i lati sono 5.
2. $AC = \sqrt{81 + 9} = \sqrt{90} \approx 9.49$ e $BD = \sqrt{1 + 9} = \sqrt{10} \approx 3.16$. Entrambe le diagonali hanno punto medio $(4.5, 1.5)$.
:::

::: solution exr:dist-three-points
Sia $P(x, y)$. Da $PO^2 = PA^2$ si ha $x^2 + y^2 = (x - 8)^2 + y^2$, quindi $16x = 64$ e $x = 4$. Da $PO^2 = PB^2$ si ha $x^2 + y^2 = x^2 + (y - 6)^2$, quindi $12y = 36$ e $y = 3$. Quindi $P = (4, 3)$ e $PO = 5$. La circonferenza è $(x - 4)^2 + (y - 3)^2 = 25$. Il punto $P$ è il punto medio di $AB$, e $AB = 10$ è un diametro.
:::

::: solution exr:dist-on-a-line
1. $AB = \sqrt{4 + 16} = \sqrt{20} = 2\sqrt{5}$, $BC = \sqrt{9 + 36} = \sqrt{45} = 3\sqrt{5}$ e $AC = \sqrt{25 + 100} = \sqrt{125} = 5\sqrt{5}$, per il @thm:sqr-product.
2. $2\sqrt{5} + 3\sqrt{5} = 5\sqrt{5}$. Se $B$ non stesse sulla retta $AC$, allora $ABC$ sarebbe un triangolo e la disuguaglianza triangolare (@thm:ruc-triangle-inequality) darebbe $AC < AB + BC$. Quindi $B$ sta sulla retta $AC$.
:::

::: solution exr:dist-space-points
1. Le differenze sono 2, 3 e 6, quindi la distanza è $\sqrt{4 + 9 + 36} = 7$.
2. $\sqrt{40^2 + 30^2 + 120^2} = \sqrt{1600 + 900 + 14\,400} = \sqrt{16\,900} = 130$ m.
:::

::: hint exr:dist-ant
Il percorso sulla faccia superiore e su quella anteriore diventa un solo segmento quando apri le due facce in un rettangolo di 6 cm per $3 + 2 = 5$ cm.
:::

::: solution exr:dist-ant
1. La diagonale del solido è $\sqrt{36 + 9 + 4} = \sqrt{49} = 7$ cm. Passa per l'interno del parallelepipedo, mentre la formica resta sulla superficie esterna.
2. I tre rettangoli aperti sono 6 per $3 + 2$, 3 per $6 + 2$ e 2 per $6 + 3$. Le loro diagonali sono $\sqrt{36 + 25} = \sqrt{61} \approx 7.81$, $\sqrt{9 + 64} = \sqrt{73} \approx 8.54$ e $\sqrt{4 + 81} = \sqrt{85} \approx 9.22$. Il percorso più breve è $\sqrt{61} \approx 7.81$ cm. È più lungo della diagonale del solido, come deve essere.
:::

::: hint exr:dist-mid-segment
Calcola le differenze delle coordinate da $M$ a $N$, come nella dimostrazione del @thm:dist-midpoint.
:::

::: solution exr:dist-mid-segment
Per il @thm:dist-midpoint, $M = \left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right)$ e $N = \left(\frac{x_1 + x_3}{2}, \frac{y_1 + y_3}{2}\right)$. Da $M$ a $N$, le coordinate variano di $\frac{x_3 - x_2}{2}$ e $\frac{y_3 - y_2}{2}$. Queste sono la metà delle variazioni da $B$ a $C$. Quindi per la formula della distanza (@thm:dist-formula),
$$
MN = \frac{1}{2}\sqrt{(x_3 - x_2)^2 + (y_3 - y_2)^2} = \frac{1}{2} BC .
$$
Verifica: $M = (4, 1)$ e $N = (1, 3)$, quindi $MN = \sqrt{9 + 4} = \sqrt{13}$. Inoltre $BC = \sqrt{36 + 16} = \sqrt{52} = 2\sqrt{13}$.
:::

::: hint exr:dist-whole-points
Sia $x^2$ sia $y^2$ sono quadrati perfetti al massimo 50. Elenca i quadrati 0, 1, 4, 9, 16, 25, 36 e 49, e trova le coppie con somma 50.
:::

::: solution exr:dist-whole-points
Poiché $x^2 \le 50$, il numero $x$ è compreso tra $-7$ e $7$. Per $x^2 = 0, 1, 4, 9, 16, 25, 36, 49$, il resto $50 - x^2$ è $50, 49, 46, 41, 34, 25, 14, 1$. Solo 49, 25 e 1 sono quadrati perfetti. Quindi $x^2$ è 1, 25 o 49, e $y^2$ è 49, 25 o 1. I punti sono $(\pm 1, \pm 7)$, $(\pm 5, \pm 5)$ e $(\pm 7, \pm 1)$, con tutte le combinazioni di segni. Ci sono $4 + 4 + 4 = 12$ punti.
:::
