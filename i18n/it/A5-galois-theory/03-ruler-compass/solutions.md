---
title: Soluzioni
source: content/A5-galois-theory/03-ruler-compass/solutions.md
source_hash: "cbb1ba0f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rcc-rules
1. La perpendicolare all'asse reale in 1 incontra la circonferenza di centro 1 passante per 0 in $1 + i$ e $1 - i$. Le circonferenze di centri 0 e 1 e raggio 1 si incontrano in $\frac12 \pm \frac{\sqrt 3}{2}i$. La retta per questi due punti incontra l'asse reale in $\frac12$.
2. La circonferenza di centro 0 passante per $z$ e quella di centro 1 passante per $z$ si incontrano in $z$ e $\bar z$, poiché entrambe sono simmetriche rispetto all'asse reale. Se $z = \bar z$ è reale, allora $\bar z = z$ è già costruibile. La retta per 0 e $z$ incontra la circonferenza di centro 0 passante per $z$ in $z$ e $-z$.
3. Sottraendo si ottiene $x^2 - (x - 2)^2 = 0$, cioè $4x - 4 = 0$. La corda comune è la retta $x = 1$. Allora $y^2 = 3$, e le circonferenze si incontrano in $1 + i\sqrt 3$ e $1 - i\sqrt 3$.
:::

::: answer chk:rcc-field
1. Per $i$: $a = 0$, $b = 1$, $r = 1$, quindi $x = y = \frac{1}{\sqrt 2}$ e $\sqrt i = \frac{1 + i}{\sqrt 2}$. Per $-3 + 4i$: $r = 5$, quindi $x = \sqrt{1} = 1$ e $y = \sqrt 4 = 2$. Infatti $(1 + 2i)^2 = -3 + 4i$.
2. Ponendo $y = x$ in $x^2 + y^2 = 2$: si ha $x^2 = 1$, e i punti d'incontro sono $1 + i$ e $-1 - i$. Le loro coordinate appartengono a $\mathbb{Q}$, quindi qui il passo ha grado 1.
3. $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt 2, \sqrt{1 + \sqrt 2})$. Ogni passo aggiunge la radice quadrata di un elemento del campo sottostante.
:::

::: answer chk:rcc-degree
1. $\sqrt[4]{3} = \sqrt{\sqrt 3}$ è costruibile. Ha grado 4, poiché $x^4 - 3$ soddisfa il criterio di Eisenstein con $p = 3$. Il numero $\sqrt[5]{3}$ ha grado 5 per lo stesso criterio, e 5 non è una potenza di 2, quindi non è costruibile.
2. Una radice razionale sarebbe un intero che divide 4. I valori in $1, -1, 2, -2, 4, -4$ sono $2, 6, 6, 2, 56, -48$. Quindi il polinomio di terzo grado non ha radici razionali, è irriducibile, e la sua radice reale ha grado 3. Non è costruibile.
3. No. Per il @thm:rcc-wantzel il grado di un numero costruibile è una potenza di 2, e 12 non lo è.
:::

::: answer chk:rcc-trisect
1. Poniamo $\theta = 40^\circ$. Allora $\cos 3\theta = \cos 120^\circ = -\frac12$, quindi $4c^3 - 3c = -\frac12$ con $c = \cos 40^\circ$. Moltiplicando per 2 e ponendo $x = 2c$: $x^3 - 3x + 1 = 0$.
2. L'angolo di $45^\circ$ può essere trisecato, poiché $\cos 15^\circ = \frac{\sqrt 6 + \sqrt 2}{4}$ è costruibile. L'angolo di $30^\circ$ non può essere trisecato con riga e compasso. Se $10^\circ$ fosse costruibile, lo sarebbe anche il suo doppio $20^\circ$, in contraddizione con la @prop:rcc-cos20.
3. $4 \cdot \frac{27}{64} - 3 \cdot \frac34 = \frac{27}{16} - \frac{36}{16} = -\frac{9}{16}$. Quindi $\cos\theta = \frac34$ è razionale, e $\theta$ è costruibile, con $e^{i\theta} = \frac34 + \frac{\sqrt 7}{4}i$.
:::

::: answer chk:rcc-circle
1. Un quadrato di area $\pi$ come quella del cerchio di raggio 1 ha lato $s$ con $s^2 = \pi$. Se $s$ fosse costruibile, lo sarebbe anche $s \cdot s = \pi$, poiché i numeri costruibili formano un campo.
2. Nessuno dei due è costruibile. Se $\pi + \sqrt 2$ fosse costruibile, lo sarebbe anche $\pi = (\pi + \sqrt 2) - \sqrt 2$. Se $\pi^2$ fosse costruibile, sarebbe algebrico, e allora lo sarebbe anche $\pi$, radice di $x^2 - \pi^2$.
3. Sì. Ciascuno è radice di $ax^2 + bx + c$ con $a, b, c$ interi. Questi polinomi sono numerabili, e ciascuno ha al più due radici.
:::

::: answer chk:rcc-polygons
1. $12 = 2^2 \cdot 3$, $20 = 2^2 \cdot 5$ e $51 = 3 \cdot 17$ hanno la forma del @thm:rcc-polygon-necessary, e tutti e tre i poligoni sono costruibili. Il poligono di 14 lati non lo è, poiché $14 = 2 \cdot 7$ e 7 non è un primo di Fermat.
2. $e^{2\pi i/9}$ ha grado $3 \cdot 2 = 6$, e $e^{2\pi i/25}$ ha grado $5 \cdot 4 = 20$.
3. Poniamo $y = 2^2$. Allora $2^6 + 1 = y^3 + 1 = (y + 1)(y^2 - y + 1)$, quindi $5$ divide $65 = 5 \cdot 13$. Con $y = 2^4$ la stessa identità dà $4097 = 17 \cdot 241$. Nessuno dei due numeri è primo.
:::

::: answer chk:rcc-converse
1. La derivata $4x^3 - 1$ ha uno zero reale, $x_0 = 4^{-1/3} \approx 0{,}63$. Quindi $f$ decresce fino a $x_0$ e cresce dopo, e $f(x_0) \approx -1{,}47 < 0$. Poiché $f$ tende a $+\infty$ ai due estremi, ha esattamente due radici reali.
2. Sì. Come equazione di secondo grado in $x^2$, le radici sono $x^2 = 2 \pm \sqrt 2$, quindi $x = \pm\sqrt{2 \pm \sqrt 2}$. Queste si trovano in una torre di due passi quadratici.
3. Ogni numero di grado 2 è costruibile, per la formula risolutiva dell'equazione di secondo grado. Non ogni numero di grado 8 lo è. Sia $\beta = \sqrt\alpha$ con $\alpha$ la radice reale dell'@ex:rcc-quartic. Se $\beta$ fosse costruibile, lo sarebbe anche $\alpha = \beta^2$. E $\beta$ è una radice di $x^8 - x^2 - 1$, che è irriducibile su $\mathbb{Q}$.
:::

## Esercizi

::: solution exr:rcc-sqrt-2-sqrt-3
$\left(\frac{\sqrt 6 + \sqrt 2}{2}\right)^2 = \frac{6 + 2 + 2\sqrt{12}}{4} = \frac{8 + 4\sqrt 3}{4} = 2 + \sqrt 3$. Entrambi i membri sono positivi, quindi sono uguali.

Per la costruzione, ottieni $\sqrt 3$ come altezza del triangolo sulla base da $-1$ a $1$ con lati 2. Aggiungi 2 per ottenere $2 + \sqrt 3$. Poi prendine la radice quadrata con la circonferenza di diametro $3 + \sqrt 3$, come nella @fig:rcc-square-root. Una torre è $\mathbb{Q} \subset \mathbb{Q}(\sqrt 3) \subset \mathbb{Q}(\sqrt 3, \sqrt{2 + \sqrt 3})$. Per l'identità, $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt 2, \sqrt 3)$ è un'altra.
:::

::: solution exr:rcc-which-polygons
I poligoni di 6, 10 e 15 lati sono costruibili, mentre quelli di 9 e 18 lati non lo sono, poiché 9 li divide.

- Il poligono di 6 lati: si biseca ogni arco del triangolo.
- Il poligono di 10 lati: si biseca ogni arco del pentagono.
- Il poligono di 15 lati: $\frac{2}{5} - \frac{1}{3} = \frac{1}{15}$. Quindi l'arco dal secondo vertice del pentagono al primo vertice del triangolo è un quindicesimo della circonferenza.
:::

::: solution exr:rcc-cos-22
Per la formula di bisezione, $\cos^2 22{,}5^\circ = \frac{1 + \cos 45^\circ}{2} = \frac{2 + \sqrt 2}{4}$, e $\cos 22{,}5^\circ > 0$. Quindi $\cos 22{,}5^\circ = \frac12\sqrt{2 + \sqrt 2}$. Appartiene alla torre $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt 2, \sqrt{2 + \sqrt 2})$, quindi l'angolo è costruibile.

Con $c = \cos 22{,}5^\circ$, $(4c^2 - 2)^2 = 2$, quindi $c$ è radice di $8x^4 - 8x^2 + 1$. Poniamo $y = 2x$: allora $y^4 - 4y^2 + 2$ soddisfa il criterio di Eisenstein con $p = 2$. Quindi $c$ ha grado 4.
:::

::: solution exr:rcc-golden
Dalla @prop:rcc-pentagon, $2\cos 72^\circ = \frac{\sqrt 5 - 1}{2}$. Quindi $1 + 2\cos 72^\circ = \frac{1 + \sqrt 5}{2} = \phi$. Allora $\phi^2 = \frac{6 + 2\sqrt 5}{4} = \frac{3 + \sqrt 5}{2} = \phi + 1$. La torre è $\mathbb{Q} \subset \mathbb{Q}(\sqrt 5)$.
:::

::: solution exr:rcc-first-step
La retta è l'asse reale $y = 0$. Incontra la circonferenza $x^2 + y^2 = 1$ in $\pm 1$, e la circonferenza $(x - 1)^2 + y^2 = 1$ in 0 e 2. Sottraendo le equazioni delle circonferenze si ottiene $2x - 1 = 0$, quindi le circonferenze si incontrano in $\frac12 \pm \frac{\sqrt 3}{2}i$. I nuovi punti sono $-1$, $2$ e $\frac12 \pm \frac{\sqrt 3}{2}i$. Le loro coordinate appartengono a $\mathbb{Q}(\sqrt 3)$.

Con $F = \mathbb{Q}$, la @prop:rcc-new-point-degree prevede $F(\sqrt d)$ con $d \in \mathbb{Q}$. Qui $d = 1$ per i primi due incontri, che danno punti razionali, e $d = 3$ per il terzo.
:::

::: solution exr:rcc-trisect-some
L'angolo di $30^\circ$ è costruibile, con $\cos 30^\circ = \frac{\sqrt 3}{2}$, e triseca $90^\circ$. L'angolo di $15^\circ$ è la metà di $30^\circ$, e triseca $45^\circ$. Se $\theta$ è costruibile, allora $\theta$ stesso triseca $3\theta$.

Per $\cos\varphi = \frac{11}{16}$, poniamo $c = \frac{a}{4}$ in $4c^3 - 3c = \frac{11}{16}$. Moltiplicando per 16 si ottiene $a^3 - 12a - 11 = 0$. Qui $a = -1$ è una radice, e
$$ a^3 - 12a - 11 = (a + 1)(a^2 - a - 11) . $$
Quindi le tre radici $c$ sono $-\frac14$ e $\frac{1 \pm 3\sqrt 5}{8}$, tutte costruibili. Le radici di $4c^3 - 3c = \cos\varphi$ sono i coseni di $\frac{\varphi}{3}$, $\frac{\varphi + 2\pi}{3}$ e $\frac{\varphi + 4\pi}{3}$. Numericamente $\varphi \approx 46{,}57^\circ$, e $\cos(\varphi/3) = \frac{1 + 3\sqrt 5}{8} \approx 0.9635$. Quindi l'angolo $\varphi/3$ è costruibile, e $\varphi$ può essere trisecato.
:::

::: solution exr:rcc-nine-gon
La prima parte è la prima domanda di «Verifica se hai capito» nella @sec:rcc-trisect. Una radice razionale di $x^3 - 3x + 1$ sarebbe $\pm 1$, e i valori in questi punti sono $-1$ e $3$. Quindi il polinomio di terzo grado è irriducibile per il @thm:irrt-degree-three, e $2\cos 40^\circ$ ha grado 3.

Se il poligono regolare di 9 lati fosse costruibile, allora lo sarebbe anche $e^{2\pi i/9}$, e anche la sua parte reale $\cos 40^\circ$. Il grado 3 non è una potenza di 2, quindi ciò è impossibile. Il @lem:rcc-prime-power conferma: $e^{2\pi i/9}$ ha grado $3 \cdot 2 = 6$, non una potenza di 2.
:::

::: solution exr:rcc-fourth-root
$\sqrt[4]{2} = \sqrt{\sqrt 2}$ appartiene a $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt[4]{2})$, quindi è costruibile. $\sqrt[3]{2}$ non lo è, per il @thm:rcc-cube.

La somma $s = \sqrt[4]{2} + \sqrt[3]{2}$ non è costruibile. Se lo fosse, allora $s - \sqrt[4]{2} = \sqrt[3]{2}$ lo sarebbe, poiché i numeri costruibili formano un campo. Il prodotto $\sqrt[3]{2}\cdot\sqrt[3]{4} = \sqrt[3]{8} = 2$ è costruibile. Quindi un prodotto o una somma di numeri non costruibili può essere costruibile.
:::

::: solution exr:rcc-cos-2pi-9
Per l'@exr:rcc-nine-gon, $2\cos(2\pi/9)$ è radice del polinomio irriducibile di terzo grado $x^3 - 3x + 1$. Quindi $\cos(2\pi/9)$ ha grado 3. Per il @lem:rcc-prime-power, $\zeta = e^{2\pi i/9}$ ha grado 6.

Sia $c = \cos(2\pi/9)$. Allora $\zeta + \zeta^{-1} = 2c$, quindi $\zeta$ è radice di $x^2 - 2cx + 1$ su $\mathbb{Q}(c)$. Poiché $\zeta$ non è reale e $\mathbb{Q}(c) \subset \mathbb{R}$, questo polinomio è irriducibile su $\mathbb{Q}(c)$. Quindi $[\mathbb{Q}(\zeta) : \mathbb{Q}(c)] = 2$, e per la legge della torre $6 = 2 \cdot 3$.
:::

::: solution exr:rcc-quartic-tower
Come equazione di secondo grado in $\beta^2$, $\beta^2 = 5 \pm 2\sqrt 6$. Quindi $\beta = \pm\sqrt{5 \pm 2\sqrt 6}$ appartiene alla torre $\mathbb{Q} \subset \mathbb{Q}(\sqrt 6) \subset \mathbb{Q}(\sqrt 6, \sqrt{5 + 2\sqrt 6})$, per il segno $+$. Per il segno $-$, si usa $\sqrt{5 - 2\sqrt 6}$ al posto di $\sqrt{5 + 2\sqrt 6}$.

Poiché $(\sqrt 2 + \sqrt 3)^2 = 5 + 2\sqrt 6$, le quattro radici sono $\pm\sqrt 2 \pm \sqrt 3$. La cima della torre è $\mathbb{Q}(\sqrt 2 + \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$, e il suo campo intermedio è $\mathbb{Q}(\sqrt 6)$. La torre attraverso $\mathbb{Q}(\sqrt 2)$ o $\mathbb{Q}(\sqrt 3)$ raggiunge la stessa cima.
:::

::: solution exr:rcc-polygon-list
Basta un ciclo che usa il pacchetto:

```text
for n := 3; n <= 300; n++ {
    if construct.PowerOfTwo(construct.Phi(n)) != construct.Constructible(n) {
        panic(n)
    }
}
```

Il ciclo non segnala mai un errore, e l'elenco ha 37 voci, come verifica il test `TestPhiAgrees`:

- Fino a 100: 3, 4, 5, 6, 8, 10, 12, 15, 16, 17, 20, 24, 30, 32, 34, 40, 48, 51, 60, 64, 68, 80, 85, 96.
- Da 101 a 300: 102, 120, 128, 136, 160, 170, 192, 204, 240, 255, 256, 257, 272.

La più piccola voce dispari superiore a 100 è $255 = 3 \cdot 5 \cdot 17$. La successiva voce dispari è il primo 257.
:::

::: solution exr:rcc-lean-power-of-two
Se 3 divide $2^n$, allora 3 divide 2, poiché 3 è primo. Questo è falso, e `omega` lo vede:

```lean
example (n : ℕ) : ¬ (3 ∣ 2 ^ n) := by
  intro h
  have := Nat.Prime.dvd_of_dvd_pow Nat.prime_three h
  omega
```

Nel @thm:rcc-cube questo fatto mostra che il grado 3 di $\sqrt[3]{2}$ non divide alcuna potenza $2^n$.
:::

::: solution exr:rcc-phi-power-two
Scriviamo $n = 2^k \prod p^{a}$ sui primi dispari $p$ che dividono $n$, con $p^a$ che divide esattamente $n$. Allora
$$ \varphi(n) = \varphi(2^k)\prod p^{a - 1}(p - 1) , $$
e $\varphi(2^k)$ è 1 oppure $2^{k-1}$.

Supponiamo che $\varphi(n)$ sia una potenza di 2. Ciascun fattore $p^{a-1}(p - 1)$ è allora una potenza di 2. Il primo dispari $p$ non può dividerlo, quindi $a = 1$. Inoltre $p - 1 = 2^m$, dunque $p = 2^m + 1$. Per il punto 1 dell'@exr:rcc-fermat-form, $m$ è una potenza di 2 e $p$ è un primo di Fermat.

Viceversa, se $n = 2^k p_1 \cdots p_r$ con primi di Fermat distinti, allora $\varphi(n) = \varphi(2^k)\prod(p_i - 1)$, un prodotto di potenze di 2.
:::

::: solution exr:rcc-trisect-criterion
1. Le dimostrazioni della @prop:rcc-new-point-degree e del @thm:rcc-tower non hanno mai usato che il campo di base è $\mathbb{Q}$. Sostituiamo $\mathbb{Q}$ con il campo reale $F$ che contiene le coordinate dei punti iniziali. Lo stesso ragionamento mostra che un punto costruibile si trova sopra una torre di estensioni quadratiche reali di $F$. Aggiungendo $i$ si ottiene una torre su $F(i)$. Viceversa, ogni elemento di una torre così è costruibile a partire da 0, 1 e $e^{i\varphi}$, per la stessa induzione.
2. L'angolo $\varphi$ può essere trisecato esattamente quando $\cos(\varphi/3)$ è costruibile a partire dai punti iniziali. È radice di $g = 4x^3 - 3x - \cos\varphi \in F[x]$, per l'@eq:rcc-triple. Se $g$ ha una radice in $F$, allora $g$ è quel fattore lineare moltiplicato per un polinomio di secondo grado, e tutte e tre le radici sono costruibili. Se $g$ non ha radici in $F$, è irriducibile su $F$, essendo un polinomio di terzo grado. Allora $\cos(\varphi/3)$ ha grado 3 su $F$. Ogni elemento di una torre su $F(i)$ ha grado su $F$ che divide $2^{n+1}$. Quindi $\cos(\varphi/3)$ non è costruibile a partire dai punti iniziali.
:::

::: solution exr:rcc-fermat-form
1. Supponiamo che $m$ abbia un fattore dispari $q > 1$, e scriviamo $m = jq$. Poniamo $y = 2^j$. Poiché $q$ è dispari, $y + 1$ divide $y^q + 1 = 2^m + 1$. E $1 < y + 1 < 2^m + 1$, quindi $2^m + 1$ non è primo. Dunque $m$ non ha fattori dispari maggiori di 1, ed è una potenza di 2.
2. $5 \cdot 2^7 + 1 = 641$ e $5^4 + 2^4 = 625 + 16 = 641$. Quindi modulo 641, $5 \cdot 2^7 \equiv -1$. Elevando alla quarta potenza, $5^4 \cdot 2^{28} \equiv 1$. Poiché $5^4 \equiv -2^4$, ciò dà $-2^{32} \equiv 1$, quindi 641 divide $2^{32} + 1$.
3. Sia $F_k = 2^{2^k} + 1$. Allora $F_0 F_1 \cdots F_{k-1} = F_k - 2$, per induzione: $(F_k - 2)F_k = (2^{2^k} - 1)(2^{2^k} + 1) = F_{k+1} - 2$. Quindi per $j < k$, un divisore comune di $F_j$ e $F_k$ divide 2. Tutti i $F_k$ sono dispari, quindi sono coprimi.
:::

::: solution exr:rcc-countable
Una costruzione è un elenco finito di passi. Ogni passo nomina alcuni dei punti già costruiti, che sono in numero finito, e una di tre mosse. Quindi le costruzioni di lunghezza $m$ sono in numero finito, e le costruzioni formano un'unione numerabile di insiemi finiti. Ogni costruzione produce un numero finito di punti. Quindi i numeri costruibili sono numerabili. Poiché $\mathbb{R}$ non è numerabile, qualche numero reale non è costruibile.

Sia $C$ il campo dei numeri costruibili. Per ogni $n$, il numero $\sqrt[2^n]{2}$ appartiene a $C$, perché si ottiene da 2 con $n$ radici quadrate. È radice di $x^{2^n} - 2$, che è irriducibile per il criterio di Eisenstein con $p = 2$. Quindi $[C : \mathbb{Q}] \geq 2^n$ per ogni $n$, e $C$ non è un'estensione finita. Ogni elemento di $C$ appartiene a una torre di grado $2^n$, un'estensione finita, quindi è algebrico.
:::

::: solution exr:rcc-wantzel
1. Sia $r_1, \dots, r_n$ la catena, con $r_j^2 = d_j$ costruito con operazioni di campo a partire da $r_1, \dots, r_{j-1}$. Poniamo $K_j = \mathbb{Q}(r_1, \dots, r_j)$. Allora $d_j \in K_{j-1}$, e $[K_j : K_{j-1}]$ è 1 oppure 2. La radice appartiene a $K_n$, e $[K_n : \mathbb{Q}]$ divide $2^n$ per la legge della torre. Il grado dell'equazione irriducibile della radice è il grado della radice su $\mathbb{Q}$. Divide $[K_n : \mathbb{Q}]$, quindi divide $2^n$.
2. $x^3 - 2$ non ha radici razionali, quindi è irriducibile di grado 3, e 3 non divide $2^n$. Per $4x^3 - 3x - a$ con $a = \pm\frac{u}{16}$, poniamo $y = 4x$. Allora $y^3 - 12y \mp u = 0$. Per $a = \pm\frac12, \pm\frac14, \pm\frac34$ il valore $u$ è 8, 4 oppure 12. Una radice razionale sarebbe un intero che divide $u$, e provando ciascuno non ce n'è. Per $a = \frac{11}{16}$, $y = -1$ è una radice, e per $a = -\frac{11}{16}$, $y = 1$ lo è. È il caso dell'@exr:rcc-trisect-some.
3. Se il poligono di $p$ lati è costruibile, allora $e^{2\pi i/p}$ ha grado $p - 1$, una potenza di 2, per il @lem:rcc-prime-power. Se il poligono di $p^2$ lati è costruibile, allora $e^{2\pi i/p^2}$ ha grado $p(p - 1)$, che il primo dispari $p$ divide. Questo non è una potenza di 2.
:::

::: solution exr:rcc-gauss
1. L'elenco dell'@exr:rcc-polygon-list è l'elenco di Gauss: ogni voce è una potenza di 2 moltiplicata per primi distinti tra 3, 5, 17 e 257.
2. L'affermazione di Gauss è che il poligono di $n$ lati è costruibile solo per questi $n$. Questo è l'enunciato del @thm:rcc-polygon-necessary.
3. Sia $\eta_0 = \sum_{k \in S}\zeta^k$ e $\eta_1$ la somma sugli altri otto residui non nulli. Poiché $1 + \zeta + \dots + \zeta^{16} = 0$, $\eta_0 + \eta_1 = -1$. Il prodotto $\eta_0\eta_1$ ha 64 termini $\zeta^{s + t}$ con $s \in S$ e $t \notin S$. Poiché $-1 = 16 \in S$, $s + t \equiv 0$ non accade mai: $t = -s$ sarebbe un quadrato. La moltiplicazione per un quadrato $q$ manda le coppie con somma $r$ in coppie con somma $qr$. Per un non-quadrato $m$, l'applicazione $(s, t) \mapsto (mt, ms)$ manda le coppie con somma $r$ in coppie con somma $mr$. Quindi ogni $r$ non nullo è la somma di $64/16 = 4$ coppie, e $\eta_0\eta_1 = 4\eta_0 + 4\eta_1 = -4$. Dunque $\eta_0$ e $\eta_1$ sono le radici di $x^2 + x - 4$. Numericamente $\eta_0 \approx 1.562$ e $\eta_1 \approx -2.562$, che sono $\frac{-1 \pm \sqrt{17}}{2}$.
:::
