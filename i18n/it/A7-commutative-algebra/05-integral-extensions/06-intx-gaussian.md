---
title: Gli interi di Gauss
source: content/A7-commutative-algebra/05-integral-extensions/06-intx-gaussian.md
source_hash: "376b86e1"
translator: agent
reviewed_by: ""
---

L'estensione $\mathbb{Z} \subseteq \mathbb{Z}[i]$ è il modello per i teoremi della @sec:intx-going-up e della @sec:intx-going-down. È intera, poiché $i$ è radice di $x^2 + 1$, e $\mathbb{Z}[i]$ è la chiusura integrale di $\mathbb{Z}$ in $\mathbb{Q}(i)$ per la @prop:intx-quadratic con $d = -1$. A4 ha determinato i primi gaussiani (@thm:ufd-gaussian-primes), e nella @sec:lclz-fibres abbiamo calcolato gli anelli delle fibre $\mathbb{F}_p[x]/(x^2 + 1)$. Questa sezione rilegge gli stessi dati come lying over e incomparabilità, e conta i primi sopra $p$ con le loro molteplicità.

## Le fibre come ideali

La fibra sopra $(0)$ è l'unico punto $(0)$. Un primo non nullo $\mathfrak{q}$ di $\mathbb{Z}[i]$ contiene un certo $\alpha \ne 0$, e allora l'intero $N(\alpha) = \alpha\bar\alpha \ne 0$ appartiene a $\mathfrak{q} \cap \mathbb{Z}$. Quindi $\mathfrak{q}$ sta sopra un primo $p$, contiene $p$, ed è massimale per la @prop:intx-field, applicata a $\mathbb{F}_p \subseteq \mathbb{Z}[i]/\mathfrak{q}$. Sopra un primo $p$, i primi di $\mathbb{Z}[i]$ sono gli ideali massimali che contengono $p$. L'enunciato seguente li scrive come ideali e dice come $p$ si scompone nel loro prodotto. Per un primo $\mathfrak{q}$ sopra $p$, la teoria dei numeri chiama $f = \dim_{\mathbb{F}_p} \mathbb{Z}[i]/\mathfrak{q}$ il *grado residuo*, e l'esponente $e$ di $\mathfrak{q}$ in $(p)$ l'*indice di ramificazione*.

::: proposition prop:intx-gaussian-fibres (I primi di $\mathbb{Z}[i]$ sopra $p$)
Sia $p$ un primo di $\mathbb{Z}$, e sia $g$ il numero dei primi di $\mathbb{Z}[i]$ sopra $p$.

1. Per $p = 2$, l'unico primo sopra $2$ è $\mathfrak{q} = (1 + i)$, e $(2) = \mathfrak{q}^2$ con $\mathbb{Z}[i]/\mathfrak{q} \cong \mathbb{F}_2$. Quindi $e = 2$, $f = 1$ e $g = 1$.
2. Per $p \equiv 3 \pmod 4$, l'unico primo sopra $p$ è $(p)$, e $\mathbb{Z}[i]/(p) \cong \mathbb{F}_{p^2}$. Quindi $e = 1$, $f = 2$ e $g = 1$.
3. Per $p \equiv 1 \pmod 4$, sia $r$ tale che $r^2 \equiv -1 \pmod p$. I primi sopra $p$ sono $\mathfrak{q}_1 = (p, i - r)$ e $\mathfrak{q}_2 = (p, i + r)$. Sono distinti, $(p) = \mathfrak{q}_1 \mathfrak{q}_2$, ed entrambi i campi residui sono $\mathbb{F}_p$. Quindi $e = 1$, $f = 1$ e $g = 2$.

In ogni caso $efg = 2 = [\mathbb{Q}(i) : \mathbb{Q}]$.
:::

::: proof
Per la @prop:ufd-gaussian-mod-p, $\mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1)$, con $i$ che va in $x$. I primi sopra $p$ corrispondono ai primi di quest'anello, cioè ai fattori irriducibili monici di $x^2 + 1$ su $\mathbb{F}_p$. Un fattore $h$ dà il primo $(p, h(i))$, con campo residuo $\mathbb{F}_p[x]/(h)$.

Per $p = 2$, $x^2 + 1 = (x - 1)^2$, quindi il primo è $(2, i - 1)$. Poiché $(1 + i)^2 = 2i$ e $i - 1 = i(1 + i)$, questo ideale è $(1 + i)$, e $(1 + i)^2 = (2)$. Per $p \equiv 3 \pmod 4$, $x^2 + 1$ non ha radici per il @lem:ufd-minus-one-square, quindi è irriducibile, e il quoziente è un campo con $p^2$ elementi.

Per $p \equiv 1 \pmod 4$, la radice $r$ esiste per il @lem:ufd-minus-one-square, e $x^2 + 1 = (x - r)(x + r)$ su $\mathbb{F}_p$. Le radici sono distinte, poiché $p$ è dispari e $r \not\equiv 0$. Il prodotto $\mathfrak{q}_1 \mathfrak{q}_2$ è generato da $p^2$, $p(i + r)$, $p(i - r)$ e $(i - r)(i + r) = -(1 + r^2)$. Ciascuno di questi è un multiplo di $p$, poiché $p$ divide $1 + r^2$. Contiene inoltre $p(i + r) - p(i - r) = 2rp$ e $p^2$. Poiché $2r$ e $p$ sono coprimi, $1 = 2ru + pv$ per interi $u$ e $v$, quindi $p = u \cdot 2rp + v \cdot p^2$ appartiene a $\mathfrak{q}_1 \mathfrak{q}_2$. Dunque $\mathfrak{q}_1 \mathfrak{q}_2 = (p)$.
:::

::: lean prop:intx-gaussian-fibres
:::

Per $p = 5$ prendi $r = 2$. Allora $\mathfrak{q}_1 = (5, i - 2) = (2 - i)$, poiché $5 = (2 - i)(2 + i)$ e $i - 2 = -(2 - i)$. Similmente $\mathfrak{q}_2 = (5, i + 2) = (2 + i)$. A4 scriveva $5 = (2 + i)(2 - i)$ come prodotto di elementi. Qui lo stesso prodotto è $(5) = \mathfrak{q}_1 \mathfrak{q}_2$, un prodotto di ideali, e il Capitolo 10 lo estende agli anelli in cui si scompongono gli ideali ma non gli elementi.

La relazione $efg = 2$ ha una ragione. L'anello $\mathbb{Z}[i]/(p)$ ha dimensione $2$ su $\mathbb{F}_p$, poiché $1$ e $i$ formano una $\mathbb{Z}$-base di $\mathbb{Z}[i]$. Quando $p$ si spezza, il teorema cinese dei resti (@thm:rcrt-crt) dà $\mathbb{Z}[i]/(p) \cong \mathbb{Z}[i]/\mathfrak{q}_1 \times \mathbb{Z}[i]/\mathfrak{q}_2$, di dimensione $1 + 1$. Quando $p$ si ramifica, la catena $\mathfrak{q}^2 \subset \mathfrak{q} \subset \mathbb{Z}[i]$ ha due passi, ciascuno di dimensione $1$.

## Lo spettro degli interi di Gauss sopra quello di ℤ

La @fig:intx-gaussian disegna $\operatorname{Spec}\mathbb{Z}[i]$ come una curva sopra la retta $\operatorname{Spec}\mathbb{Z}$, nello stile di Mumford. Vi si vede tutto il contenuto delle ultime due sezioni. Solo i punti generici $(0)$ non sono disegnati.

- Lying over (@thm:intx-lying-over): ogni punto di $\operatorname{Spec}\mathbb{Z}$ ha un punto sopra di esso, quindi l'applicazione è suriettiva.
- Incomparabilità (@prop:intx-incomparability): i punti sopra $p$ sono massimali, quindi non sono mai uno dentro l'altro.
- Going up e going down: la catena $(0) \subset (p)$ si solleva in $(0) \subset \mathfrak{q}$ per ogni $\mathfrak{q}$ sopra $p$. Il going down vale per il @thm:intx-going-down, poiché $\mathbb{Z}$ è integralmente chiuso.
- Dimensione (@cor:intx-dimension): $\dim \mathbb{Z}[i] = \dim \mathbb{Z} = 1$.

Sopra un primo $p \equiv 1 \pmod 4$ la curva ha due punti distinti. I due rami si incontrano sopra $2$, dove l'anello della fibra $\mathbb{F}_2[x]/((x + 1)^2)$ ha un nilpotente. Sopra un primo $p \equiv 3 \pmod 4$ i rami passano per un unico punto. Il suo campo residuo ha $p^2$ elementi, quindi ha grado $2$ su $\mathbb{F}_p$. Il punto generico $(0)$ sta sopra il punto generico di $\operatorname{Spec}\mathbb{Z}$, e il suo campo residuo è $\mathbb{Q}(i)$, di grado $2$ su $\mathbb{Q}$.

::: figure fig:intx-gaussian {fig=a7-intx-gaussian width=0.95}
$\operatorname{Spec}\mathbb{Z}[i]$ sopra $\operatorname{Spec}\mathbb{Z}$ come una curva a due rami. I due rami si toccano sopra $2$, dove $(2) = (1 + i)^2$. Sopra $3$, $7$ e $11$ passano per un unico punto grande con campo residuo $\mathbb{F}_{p^2}$. Sopra $5$ e $13$ ci sono due punti, $(2 \pm i)$ e $(3 \pm 2i)$. Tra un primo e l'altro le curve non hanno significato.
:::

Il programma seguente legge la fibra dalle radici di $x^2 + 1$ modulo $p$, come nella dimostrazione. Restituisce le radici $r$, ciascuna delle quali dà il primo $(p, i - r)$, con $e$, $f$ e $g$. I test lo eseguono su tutti i primi minori di $30$, e verificano che $2$ si ramifica, $3$ è inerte e $5$ si spezza, con le radici $2$ e $3$.

::: algorithm alg:intx-fibre (I primi di $\mathbb{Z}[i]$ sopra $p$)
Ingressi: un primo $p$. Uscita: si spezza, è inerte o si ramifica, le radici $r$ di $x^2 + 1$ modulo $p$, e $e$, $f$ e $g$.

```go file=examples/A7/integral/integral.go region=fibre
pts := rings.Fibre(0, 1, p) // the roots of x^2 + 1 in F_p, or one point with Root -1 when there is none
switch {
case pts[0].Root < 0:
    return Over{Kind: "inert", E: 1, F: 2, G: 1} // the fibre ring F_p[x]/(x^2 + 1) is a field of p^2 elements
case pts[0].Double:
    r := pts[0].Root // x^2 + 1 = (x - r)^2: (p) = (p, i - r)^2
    return Over{Kind: "ramified", Roots: []int{r}, E: 2, F: 1, G: 1}
default:
    r, s := pts[0].Root, pts[1].Root // (p) = (p, i - r)(p, i - s), two primes with residue field F_p
    return Over{Kind: "split", Roots: []int{r, s}, E: 1, F: 1, G: 2}
}
```
:::

::: check chk:intx-gaussian
1. Scrivi i due primi di $\mathbb{Z}[i]$ sopra $13$ nella forma $(13, i - r)$, e trova i loro generatori $a + bi$.
2. Dimostra che $(3)$ non è un prodotto di due ideali propri di $\mathbb{Z}[i]$.
3. In $\mathbb{Z}[\sqrt{-5}]$, trova $g$ e $f$ sopra $7$ e sopra $11$, dalla scomposizione di $x^2 + 5$ modulo $p$.
:::
