---
title: Soluzioni
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/solutions.md
source_hash: "c812c6cc"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pyt-similar
1. L'ipotenusa è $\sqrt{36 + 64} = 10$ cm. L'altezza è $6 \cdot 8 / 10 = 4.8$ cm, perché $ab = ch$. I pezzi sono $36 / 10 = 3.6$ cm accanto al cateto 6 e $64 / 10 = 6.4$ cm accanto al cateto 8.
2. $h^2 = 1 \cdot 4 = 4$, quindi $h = 2$ cm.
3. Per il @lem:pyt-foot-between: gli angoli agli estremi dell'ipotenusa sono acuti, e un piede esterno darebbe un triangolo con un angolo retto e un angolo ottuso.
:::

::: answer chk:pyt-euclid
1. $\triangle NBA$. Il quarto di giro attorno a $B$ che porta $C$ in $N$ porta $D$ in $A$.
2. $AB = 13$ cm. Il rettangolo $AHLE$ accanto ad $A$ ha l'area del quadrato su $CA$, 144 cm², e $HBDL$ ha 25 cm². Poiché $AE = 13$, $AH = 144 / 13 \approx 11.08$ cm.
3. Fatto 4, l'area di un triangolo con base $AG$ e altezza $AC$, e il @cor:pgm-parallel-segments per l'altezza. Il Fatto 3 dà l'area $b^2$ del quadrato.
:::

::: answer chk:pyt-garfield
1. Come trapezio: $\tfrac12 (3 + 4) \cdot 7 = 24.5$. Come tre triangoli: $6 + 6 + \tfrac12 \cdot 25 = 24.5$.
2. I lati $PU$ e $QV$ sono entrambi perpendicolari a $PQ$, quindi sono paralleli (@thm:pll-alternate-parallel).
3. L'area di un trapezio.
:::

::: answer chk:pyt-converse
1. $64 + 225 = 289 = 17^2$: rettangolo. $36 + 81 = 117 \ne 121$: non rettangolo. $2.25 + 4 = 6.25 = 2.5^2$: rettangolo. $1 + 1 = 2$: rettangolo.
2. $36 < 16 + 25 = 41$: acutangolo. $49 > 41$: ottusangolo.
3. Nella riga 2, passare da $DE^2 = a^2 + b^2$ a $DE^2 = c^2$.
:::

::: answer chk:pyt-special
1. $s\sqrt2 = 10$, quindi $s = 10 / \sqrt2 = 5\sqrt2 \approx 7.07$ cm.
2. L'ipotenusa è 14 cm, e l'altro cateto è $7\sqrt3 \approx 12.12$ cm.
3. $(35, 12, 37)$. È primitiva: 37 è un primo e non divide né 35 né 12.
:::

::: answer chk:pyt-distance
1. $\sqrt{6^2 + 8^2} = 10$.
2. I quadrati dei lati sono $25$, $1 + 4 = 5$ e $16 + 4 = 20$. Poiché $5 + 20 = 25$, il triangolo è rettangolo, con l'angolo retto in $(1, 2)$.
3. $\sqrt{1 + 1 + 1} = \sqrt3 \approx 1.73$ m.
:::

## Esercizi

::: solution exr:pyt-missing-side
(a) $c = \sqrt{81 + 144} = 15$. (b) $b = \sqrt{289 - 64} = 15$. (c) $c = \sqrt5 \approx 2.24$. (d) $a = \sqrt{100 - 36} = 8$. (e) $c = \sqrt{50} = 5\sqrt2 \approx 7.07$.
:::

::: solution exr:pyt-altitude-numbers
$AB = 20$. Per il @thm:pyt-altitude, $CH^2 = 4 \cdot 16 = 64$, quindi $CH = 8$. $AC^2 = AH \cdot AB = 80$, quindi $AC = 4\sqrt5 \approx 8.94$. $BC^2 = HB \cdot AB = 320$, quindi $BC = 8\sqrt5 \approx 17.89$. Verifica: $80 + 320 = 400 = 20^2$.
:::

::: solution exr:pyt-euclid-rectangles
$AB = \sqrt{64 + 225} = 17$ cm. Per il @thm:pyt-euclid, il rettangolo $AHLE$ accanto ad $A$ ha l'area del quadrato su $CA$, 225 cm², e $HBDL$ ha l'area del quadrato su $BC$, 64 cm². Entrambi i rettangoli hanno il lato 17 cm, quindi $AH = 225 / 17 \approx 13.24$ cm e $HB = 64 / 17 \approx 3.76$ cm. La loro somma è $289 / 17 = 17$ cm.
:::

::: solution exr:pyt-classify
In ogni caso confrontiamo il quadrato del lato maggiore con la somma degli altri due quadrati (@thm:pyt-acute-obtuse).

(a) $81 + 144 = 225$: rettangolo. (b) $36 + 49 = 85 < 100$: ottusangolo. (c) $100 + 576 = 676$: rettangolo. (d) $25 + 36 = 61 > 49$: acutangolo. (e) $4 + 5 = 9$: rettangolo. (f) $0.49 + 5.76 = 6.25$: rettangolo.
:::

::: solution exr:pyt-special-numbers
(a) Ogni cateto è $10 / \sqrt2 = 5\sqrt2 \approx 7.07$ cm.

(b) Con la notazione della @prop:pyt-special, $s\sqrt3 = 6$, quindi $s = 6 / \sqrt3 = 2\sqrt3 \approx 3.46$ cm. L'ipotenusa è $2s = 4\sqrt3 \approx 6.93$ cm.

(c) L'altezza è $\tfrac{\sqrt3}{2} \cdot 8 = 4\sqrt3 \approx 6.93$ cm, e l'area è $\tfrac12 \cdot 8 \cdot 4\sqrt3 = 16\sqrt3 \approx 27.7$ cm².
:::

::: solution exr:pyt-distance-points
(a) $\sqrt{5^2 + 12^2} = 13$ e $\sqrt{3^2 + 4^2} = 5$.

(b) I quadrati dei lati sono $2^2 + 4^2 = 20$ da $(1, 0)$ a $(3, 4)$, $4^2 + 2^2 = 20$ da $(1, 0)$ a $(-3, 2)$, e $6^2 + 2^2 = 40$ da $(3, 4)$ a $(-3, 2)$. Poiché $20 + 20 = 40$, il triangolo ha un angolo retto in $(1, 0)$, per il @thm:pyt-converse. È anche isoscele.

(c) Un punto $(x, y)$ sta sulla circonferenza quando $x^2 + y^2 = 25$. Questo vale per $(5, 0)$, $(3, 4)$ e $(-3, -4)$, ma non per $(4, 4)$, dove $x^2 + y^2 = 32$.
:::

::: solution exr:pyt-triples-table
$(5, 1)$ dà $(24, 10, 26)$, $(5, 3)$ dà $(16, 30, 34)$, $(6, 5)$ dà $(11, 60, 61)$, e $(7, 2)$ dà $(45, 28, 53)$. Verifica: $45^2 + 28^2 = 2025 + 784 = 2809 = 53^2$. Le prime due hanno il fattore comune 2, perché $m$ e $n$ sono entrambi dispari. Le ultime due sono primitive: 61 e 53 sono primi e non dividono gli altri numeri.
:::

::: solution exr:pyt-screen
Siano i lati $16k$ e $9k$. Allora $(256 + 81) k^2 = 140^2$, quindi $k = 140 / \sqrt{337} \approx 7.626$ cm. La larghezza è circa 122.0 cm e l'altezza circa 68.6 cm. Il secondo schermo è simile al primo, con area doppia, quindi il rapporto di similitudine è $\sqrt2$ (@thm:smr-area-ratio). La sua dimensione è $140\sqrt2 \approx 198$ cm.
:::

::: solution exr:pyt-ladder
(a) $\sqrt{5^2 - 1.4^2} = \sqrt{25 - 1.96} = \sqrt{23.04} = 4.8$ m.

(b) Ora il piede dista 2 m dal muro, e la cima si trova a $\sqrt{25 - 4} = \sqrt{21} \approx 4.58$ m. La cima scende di circa 0.22 m, molto meno di 0.6 m. Le variazioni dei due cateti non sono uguali, perché la somma dei loro quadrati resta costante, non la loro somma.
:::

::: solution exr:pyt-rhombus
Un rombo è un parallelogramma, quindi le sue diagonali si dimezzano a vicenda (@thm:pgm-properties), e sono perpendicolari (@thm:pgm-rectangle-rhombus). Lo dividono in quattro triangoli rettangoli con cateti 5 cm e 12 cm. Quindi il lato è $\sqrt{25 + 144} = 13$ cm, e l'area è $4 \cdot \tfrac12 \cdot 5 \cdot 12 = 120$ cm², che è la metà del prodotto delle diagonali.
:::

::: solution exr:pyt-isosceles-height
(a) L'altezza dal vertice incontra la base nel suo punto medio (@prop:iso-apex-line). Divide il triangolo in due triangoli rettangoli con ipotenusa 13 e cateto 5, quindi l'altezza è 12 e l'area è $\tfrac12 \cdot 10 \cdot 12 = 60$.

(b) L'area è anche metà di un cateto per l'altezza ad esso: $\tfrac12 \cdot 13 \cdot h = 60$, quindi $h = 120 / 13 \approx 9.23$.

(c) Gli angoli maggiori sono opposti ai lati 13: $169 < 169 + 100$, quindi sono acuti. L'angolo al vertice è opposto al lato 10: $100 < 169 + 169$, quindi è acuto. Il triangolo è acutangolo.
:::

::: solution exr:pyt-rhs-again
Siano $ABC$ e $DEF$ con angoli retti in $C$ e $F$, con $AB = DE$ e $AC = DF$. Per il teorema di Pitagora, $BC^2 = AB^2 - AC^2 = DE^2 - DF^2 = EF^2$, quindi $BC = EF$. Allora il criterio LLL (@thm:cgr-sss) dà $\triangle ABC \cong \triangle DEF$. La dimostrazione non è circolare, perché la dimostrazione del @thm:pyt-similar non usa il criterio IC. Usa la somma degli angoli, il criterio AA e il teorema di Talete, e le loro dimostrazioni nei Capitoli 3, 5 e 6 non usano il criterio IC nemmeno.
:::

::: solution exr:pyt-thirty-converse
Sia $ABC$ con angolo retto in $C$ e $BC = \tfrac12 AB$. Come nella dimostrazione della @prop:pyt-special, scegli $D$ sulla semiretta opposta a $CB$ con $CD = CB$. Per il criterio LAL, $\triangle ACB \cong \triangle ACD$, quindi $AD = AB$. Inoltre $BD = 2BC = AB$. Quindi il triangolo $ABD$ è equilatero, e $\angle B = 60^\circ$ (@cor:pll-angle-facts). Gli angoli acuti di $ABC$ hanno somma $90^\circ$, quindi $\angle A = 30^\circ$, ed questo è l'angolo opposto a $BC$.
:::

::: solution exr:pyt-rearrange
In entrambe le figure quattro copie del triangolo sono disposte nel quadrato di lato $a + b$, senza sovrapposizioni. Quindi le parti non coperte hanno la stessa area, $(a + b)^2 - 2ab$. Nella @fig:pyt-garfield (b) la parte non coperta è un quadrato di lato $c$, e nella nuova figura è un quadrato di lato $a$ e un quadrato di lato $b$. Quindi $c^2 = a^2 + b^2$. La figura non mostra che la parte non coperta della @fig:pyt-garfield (b) è un quadrato: i suoi quattro angoli sono retti perché i due angoli acuti del triangolo hanno somma $90^\circ$ (@pit:pyt-picture-proof).
:::

::: solution exr:pyt-midpoint-hypotenuse
Il punto medio è $M = (\tfrac{b}{2}, \tfrac{a}{2})$. Per il @cor:pyt-distance,
$$ MA^2 = \left(\tfrac{b}{2}\right)^2 + \left(\tfrac{a}{2}\right)^2, \quad MB^2 = \left(\tfrac{b}{2}\right)^2 + \left(\tfrac{a}{2}\right)^2, \quad MC^2 = \left(\tfrac{b}{2}\right)^2 + \left(\tfrac{a}{2}\right)^2 . $$
Quindi $MA = MB = MC = \tfrac12 \sqrt{a^2 + b^2} = \tfrac{c}{2}$. La circonferenza di diametro $AB$ ha centro $M$ e raggio $\tfrac{c}{2}$, quindi passa per $C$: il vertice dell'angolo retto sta sulla circonferenza che ha l'ipotenusa come diametro.
:::

::: solution exr:pyt-acute-range
(a) Per la disuguaglianza triangolare (@thm:iso-triangle-inequality), $12 - 5 < x < 12 + 5$, quindi $x$ è uno tra $8, 9, \ldots, 16$.

(b) Se $x \le 12$, il lato maggiore è 12 e l'angolo opposto è acuto quando $144 < 25 + x^2$, cioè $x^2 > 119$, quindi per $x = 11$ e $x = 12$. Non è mai retto, perché 119 non è un quadrato. Se $x \ge 13$, il lato maggiore è $x$ e confrontiamo $x^2$ con $169$: retto per $x = 13$, ottuso per $x = 14$, 15 e 16. Quindi il triangolo è retto per $x = 13$, acuto per $x = 11$ e 12, e ottuso per $x = 8$, 9, 10, 14, 15 e 16.
:::

::: hint exr:pyt-bhaskara
Ogni lato del quadrato piccolo è un pezzo del cateto maggiore $b$ da cui è stato tagliato un cateto minore $a$ del triangolo successivo. Per gli angoli del quadrato piccolo, usa gli angoli retti dei triangoli.
:::

::: solution exr:pyt-bhaskara
(a) Lungo il cateto maggiore di ogni triangolo sta il cateto minore del successivo, a partire dallo stesso vertice del quadrato grande, perché gli angoli in quel vertice hanno somma $90^\circ$. Il resto del cateto maggiore, di lunghezza $b - a$, è un lato del quadrato piccolo. I suoi angoli sono retti, perché ciascuno è opposto al vertice o supplementare a un angolo retto di un triangolo.

(b) $c^2 = 2ab + b^2 - 2ab + a^2 = a^2 + b^2$.

(c) Il quadrato piccolo si riduce a un punto, e i quattro triangoli riempiono il quadrato grande. Allora $c^2 = 2a^2$, che è la @prop:pyt-special (a).
:::

::: hint exr:pyt-parallelogram-law
Per (a), poni $A = (0, 0)$, $B = (p, 0)$ e $D = (q, r)$. Per (b), prolunga la mediana oltre il punto medio della sua stessa lunghezza.
:::

::: solution exr:pyt-parallelogram-law
(a) Con $A = (0, 0)$, $B = (p, 0)$ e $D = (q, r)$, il quarto vertice è $C = (p + q, r)$. Per il @cor:pyt-distance,
$$ AC^2 + BD^2 = (p + q)^2 + r^2 + (q - p)^2 + r^2 = 2p^2 + 2q^2 + 2r^2 . $$
Qui $AB^2 = p^2$ e $BC^2 = AD^2 = q^2 + r^2$, quindi la somma è $2AB^2 + 2BC^2$.

(b) Sia il triangolo $PQR$ con $PQ = c$, $QR = a$, $RP = b$, e sia $M$ il punto medio di $PQ$, quindi $RM = m$. Scegli $S$ sulla semiretta opposta a $MR$ con $MS = MR$. Le diagonali $PQ$ e $RS$ di $PRQS$ si dimezzano a vicenda, quindi è un parallelogramma (@thm:pgm-tests), con lati $a$ e $b$ e diagonali $c$ e $2m$. Per (a), $c^2 + 4m^2 = 2a^2 + 2b^2$.
:::

::: hint exr:pyt-flag
Poni il rettangolo sugli assi: $A = (0, 0)$, $B = (w, 0)$, $C = (w, h)$, $D = (0, h)$, e $P = (x, y)$.
:::

::: solution exr:pyt-flag
Per il @cor:pyt-distance,
$$ PA^2 + PC^2 = x^2 + y^2 + (x - w)^2 + (y - h)^2, \qquad PB^2 + PD^2 = (x - w)^2 + y^2 + x^2 + (y - h)^2 . $$
Le due somme hanno gli stessi quattro termini.
:::

::: hint exr:pyt-perp-diagonals
Le diagonali dividono il quadrilatero in quattro triangoli rettangoli con vertice comune $O$.
:::

::: solution exr:pyt-perp-diagonals
I triangoli $AOB$, $BOC$, $COD$ e $DOA$ hanno angoli retti in $O$. Per il teorema di Pitagora, $AB^2 = OA^2 + OB^2$, $BC^2 = OB^2 + OC^2$, $CD^2 = OC^2 + OD^2$ e $DA^2 = OD^2 + OA^2$. Quindi
$$ AB^2 + CD^2 = OA^2 + OB^2 + OC^2 + OD^2 = BC^2 + DA^2 . $$
:::

::: hint exr:pyt-lunes
Un semicerchio su un segmento di lunghezza $s$ ha area $\tfrac{\pi}{8} s^2$. Per (b), calcola l'area della figura formata dal triangolo e dai due semicerchi piccoli in due modi.
:::

::: solution exr:pyt-lunes
(a) I semicerchi hanno aree $\tfrac{\pi}{8} a^2$, $\tfrac{\pi}{8} b^2$ e $\tfrac{\pi}{8} c^2$, e $\tfrac{\pi}{8} a^2 + \tfrac{\pi}{8} b^2 = \tfrac{\pi}{8} c^2$ per il teorema di Pitagora.

(b) Sia $T$ l'area del triangolo e $L$ l'area dei due lunule. Il triangolo con i due semicerchi piccoli è la stessa figura del semicerchio grande con le due lunule. Quindi $T + \tfrac{\pi}{8} a^2 + \tfrac{\pi}{8} b^2 = \tfrac{\pi}{8} c^2 + L$, e per (a), $L = T$. Ippocrate di Chio, nel V secolo a.C., trovò l'area di una tale lunula per il triangolo rettangolo isoscele, la prima area esatta di una regione delimitata da archi di circonferenza [@oconnor1999hc]. Ibn al-Haytham, intorno al 1000 d.C., scrisse sulle aree di tali lunule, e l'enunciato per ogni triangolo rettangolo gli è spesso attribuito [@oconnor1999ah].
:::

::: hint exr:pyt-even-leg
Per (b), se $x$ e $y$ sono entrambi dispari, qual è il resto di $x^2 + y^2$ diviso per 4?
:::

::: solution exr:pyt-even-leg
(a) $(2k + 1)^2 = 4(k^2 + k) + 1$ e $(2k)^2 = 4k^2$.

(b) Se $x$ e $y$ sono entrambi dispari, $x^2 + y^2$ dà resto 2 quando diviso per 4. Nessun quadrato lo fa, per (a). Quindi $x$ o $y$ è pari.

(c) Se $x$ e $y$ sono entrambi pari, allora $z^2$ è pari, quindi $z$ è pari, e 2 è un fattore comune. In una terna primitiva questo non può accadere, quindi per (b) esattamente uno tra $x$ e $y$ è pari. Allora $z^2 = x^2 + y^2$ dà resto 1, quindi $z$ è dispari.
:::

::: hint exr:pyt-spider
Ci sono tre modi di sviluppare due facce in un rettangolo, a seconda dello spigolo che il percorso attraversa. In ogni caso, il percorso è la diagonale di un rettangolo.
:::

::: solution exr:pyt-spider
Il percorso passa da una faccia a una faccia adiacente. Sviluppa le due facce in un rettangolo; il percorso più breve è la sua diagonale. I tre rettangoli possibili sono $6 \times (4 + 3)$, $4 \times (6 + 3)$ e $3 \times (6 + 4)$, con diagonali $\sqrt{36 + 49} = \sqrt{85} \approx 9.22$ m, $\sqrt{16 + 81} = \sqrt{97} \approx 9.85$ m e $\sqrt{9 + 100} = \sqrt{109} \approx 10.44$ m. Il percorso più breve è di circa 9.22 m: attraverso il pavimento e su su per la parete lunga. La diagonale dello spazio è $\sqrt{36 + 16 + 9} = \sqrt{61} \approx 7.81$ m.
:::

::: hint exr:pyt-all-triples
Scrivi $y^2 = (z - x)(z + x)$. Dimostra che $z - x$ e $z + x$ sono pari, e che $\tfrac{z + x}{2}$ e $\tfrac{z - x}{2}$ non hanno un fattore comune. Il loro prodotto è il quadrato $(\tfrac{y}{2})^2$, quindi ciascuno di essi è un quadrato: $\tfrac{z + x}{2} = m^2$ e $\tfrac{z - x}{2} = n^2$.
:::
