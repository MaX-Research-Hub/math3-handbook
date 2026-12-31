---
title: Varietà razionali
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/08-mrat-rational-varieties.md
source_hash: "157ba0c0"
translator: agent
reviewed_by: ""
---

I punti di $\mathbb{P}^n$ sono facili da elencare. Se una varietà è birazionale a $\mathbb{P}^n$, allora quasi tutti i suoi punti si possono elencare con $n$ parametri liberi, come per la circonferenza.

::: definition def:mrat-rational-variety (Varietà razionale) {lean="none: Mathlib has no birational equivalence of quasi-projective varieties, so rational varieties have no statement there"}
Una varietà quasi-proiettiva irriducibile $X$ è una **varietà razionale** se è birazionale a $\mathbb{P}^n$ per qualche $n \ge 0$. Per il @cor:mrat-birational questo significa che $k(X)$ è un'estensione puramente trascendente $k(t_1, \dots, t_n)$ di $k$.
:::

## Quadriche

Le rette per un punto di una circonferenza determinano tutti gli altri punti. Per una quadrica nello spazio facciamo lo stesso (@fig:mrat-projection).

::: proposition prop:mrat-quadric (Le quadriche irriducibili sono razionali) {lean="none: Mathlib has no birational equivalence of quasi-projective varieties, so the rationality of a quadric has no statement there"}
Sia $\operatorname{char} k \ne 2$ e sia $X \subseteq \mathbb{P}^n$ una quadrica di rango $r \ge 3$. Allora $X$ è irriducibile ed è birazionale a $\mathbb{P}^{n - 1}$.
:::

::: proof
Per il @thm:pvar-quadrics la forma di $X$ non è un prodotto di forme lineari, perché $r \ge 3$. Quindi è irriducibile, genera l'ideale primo $I(X)$ e $X$ è irriducibile (@exr:pvar-irreducible-cone). Per il @thm:pvar-quadrics possiamo supporre che $X$ sia l'insieme degli zeri di
$$ Q = x_0x_1 + g(x_2, \dots, x_n) , \qquad g \ne 0 , $$ {#eq:mrat-quadric}
perché una somma di due quadrati è un prodotto $x_0x_1$ in coordinate opportune. La forma $g$ ha rango $r - 2 \ge 1$. La quadrica contiene il punto $p = [1 : 0 : \dots : 0]$. La proiezione da $p$ e la sua inversa sono
$$ \begin{aligned} \pi &: X \dashrightarrow \mathbb{P}^{n - 1} , & [x_0 : x_1 : \dots : x_n] &\mapsto [x_1 : \dots : x_n] , \\ \rho &: \mathbb{P}^{n - 1} \dashrightarrow X , & [u_1 : \dots : u_n] &\mapsto [-g(u_2, \dots, u_n) : u_1^2 : u_1u_2 : \dots : u_1u_n] . \end{aligned} $$ {#eq:mrat-projection}
Il punto $\rho([u])$ appartiene a $X$, poiché $-g(u) \cdot u_1^2 + g(u_1u_2, \dots, u_1u_n) = 0$. Nell'insieme aperto $u_1 \ne 0$ si ha $\pi \circ \rho = \mathrm{id}$. Nell'insieme aperto $x_1 \ne 0$ di $X$ si ha $-g(x_2, \dots, x_n) = x_0x_1$. Quindi $\rho(\pi([x])) = [x_0x_1 : x_1^2 : x_1x_2 : \dots : x_1x_n] = [x]$. Tutti e due gli insiemi aperti sono non vuoti, quindi le due applicazioni sono inverse l'una dell'altra.
:::

La dimostrazione comprende anche le quadriche singolari. Se $r \le n$, allora $X$ è un cono e $p$ è un punto fuori dal suo vertice. Una quadrica di rango $1$ è un iperpiano contato due volte, e una di rango $2$ è unione di due iperpiani.

::: figure fig:mrat-projection {fig=g7-mrat-projection width=0.62}
Una sfera proiettata dal suo punto più alto $p$ su un piano. La retta per $p$ e un punto $u$ del piano incontra la sfera in un altro punto $\rho(u)$. Le rette per $p$ tangenti alla sfera sono parallele al piano, quindi non danno alcun punto nel disegno.
:::

Che cosa succede fuori dagli insiemi aperti? Per la quadrica $xw = yz$ in $\mathbb{P}^3$ e il punto $p = [1 : 0 : 0 : 0]$ le applicazioni sono
$$ \pi([x : y : z : w]) = [y : z : w] , \qquad \rho([u : v : w]) = [uv : uw : vw : w^2] . $$ {#eq:mrat-segre-plane}
Le due rette $y = w = 0$ e $z = w = 0$ della quadrica passano per $p$. L'applicazione $\pi$ manda tutti i punti della prima retta tranne $p$ in $[0 : 1 : 0]$, e quelli della seconda in $[1 : 0 : 0]$. In questi due punti $\rho$ non è definita, perché le sue quattro forme non hanno un fattore comune e vi si annullano tutte (@exr:mrat-pgln). Allo stesso modo $\pi$ non è definita in $p$, poiché assume valori costanti diversi sulle due rette. Tutti gli altri punti della retta $w = 0$ nel piano vanno in $p$. Quindi un'applicazione birazionale può contrarre curve in punti, e la sua inversa fa lo stesso con altre curve.

Il procedimento generale per una quadrica parte da un punto $p$ e usa le rette per quel punto. Sia $B(p, v) = Q(p + v) - Q(p) - Q(v)$. Se $Q(p) = 0$, allora $Q(\lambda p + v) = \lambda B(p, v) + Q(v)$. Quindi il secondo punto sulla retta per $p$ e $v$ è
$$ B(p, v)\,v - Q(v)\,p . $$ {#eq:mrat-second-point}
Se $B(p, v) = 0$ e $Q(v) \ne 0$, la retta è tangente alla quadrica in $p$ e la formula restituisce di nuovo $p$.

::: algorithm alg:mrat-param (Una quadrica da uno dei suoi punti)
Input: una forma $Q$ di grado $2$ a coefficienti in $\mathbb{Z}$ o $\mathbb{F}_m$ con $m$ primo, un punto $p$ con $Q(p) = 0$ e un vettore $v$ che non è un multiplo di $p$. Output: il secondo punto della quadrica sulla retta per $p$ e $v$.

1. Calcola $Q(v)$ e $B(p, v) = Q(p + v) - Q(v)$.
2. Calcola $B(p, v)\,v - Q(v)\,p$. Se è $0$, la retta intera sta sulla quadrica e non c'è risposta.
3. Dividi per il massimo comune divisore degli elementi, oppure su $\mathbb{F}_m$ per il primo elemento che non è $0$.
:::

```go file=examples/G7/maps/maps.go region=second
b := make([]int, len(p))
for i := range p {
    b[i] = p[i] + v[i]
}
qv := q.At(v)
bpv := q.At(b) - qv // Q(p) = 0
for i := range p {
    b[i] = bpv*v[i] - qv*p[i]
}
return normal(b, m)
```

Per la circonferenza $x^2 + y^2 - z^2$, con il punto $p = (-1, 0, 1)$ e $v = (2, 1, 0)$ la funzione restituisce $(3, 4, 5)$ a meno di segno, e $v = (3, 2, 0)$ dà $(5, 12, 13)$. L'@exr:mrat-quadric-f7 usa l'algoritmo su $\mathbb{F}_7$.

## La trasformazione di Cremona quadratica

::: proposition prop:mrat-cremona (Trasformazione di Cremona quadratica)
L'applicazione razionale
$$ \kappa : \mathbb{P}^2 \dashrightarrow \mathbb{P}^2 , \qquad \kappa([x : y : z]) = [yz : xz : xy] $$ {#eq:mrat-cremona}
soddisfa $\kappa \circ \kappa = \mathrm{id}$, quindi è birazionale. Il suo dominio è $\mathbb{P}^2$ privato dei tre punti $[1 : 0 : 0]$, $[0 : 1 : 0]$ e $[0 : 0 : 1]$.
:::

::: proof
Se $xyz \ne 0$, allora $\kappa([x : y : z]) = [\tfrac1x : \tfrac1y : \tfrac1z]$. Quindi $\kappa$ è la propria inversa su questo insieme. Le forme $yz, xz, xy$ hanno come unici zeri comuni i tre vertici, quindi $\kappa$ è definita in tutti gli altri punti.

Supponi che $\kappa$ sia definita in $[0 : 0 : 1]$. Intorno a questo punto è data da tre forme $F_0, F_1, F_2$ dello stesso grado, non tutte nulle nel punto. Tutte e due le formule danno la stessa applicazione, quindi $F_0 \cdot xz = F_1 \cdot yz$ e $F_0 \cdot xy = F_2 \cdot yz$ come forme. Quindi $xF_0 = yF_1$ e $xF_0 = zF_2$. Quindi $F_0$ è divisibile per $y$ e per $z$, $F_1$ per $x$ e $F_2$ per $x$. Tutte e tre si annullano in $[0 : 0 : 1]$, una contraddizione. Gli altri vertici seguono per simmetria.
:::

::: lean prop:mrat-cremona
:::

L'applicazione $\kappa$ è la **trasformazione di Cremona quadratica**. Manda ogni lato del triangolo $xyz = 0$, privato dei vertici, nel vertice opposto. Una retta $ax + by + cz = 0$ con $abc \ne 0$ va nella conica $ayz + bxz + cxy = 0$ per i tre vertici (@fig:mrat-cremona). Per una retta che passa per un vertice questa conica si spezza e solo una sua parte è l'immagine (@exr:mrat-cremona-line).

::: figure fig:mrat-cremona {fig=g7-mrat-cremona width=0.95}
A sinistra, tre rette, nessuna delle quali passa per un vertice del triangolo $xyz = 0$. A destra, le loro immagini con $\kappa$, tre coniche per i tre vertici. Ogni conica ha il colore della sua retta. Due rette si incontrano in un punto, e le loro immagini si incontrano nell'immagine di quel punto e nei vertici.
:::

Una composizione di applicazioni date da forme ha di solito un fattore comune. Per $\kappa \circ \kappa$ la sostituzione dà $[x^2yz : xy^2z : xyz^2]$, con fattore comune $xyz$. Finché il fattore è presente, la formula nasconde una parte del dominio.

::: algorithm alg:mrat-compose (Composizione di applicazioni razionali)
Input: forme $F_0, \dots, F_m$ di un grado in $n + 1$ variabili, e forme $G_0, \dots, G_l$ di un grado in $m + 1$ variabili. Output: forme senza un fattore comune che danno $G \circ F$, oppure la risposta che tutte le $G_i(F_0, \dots, F_m)$ sono $0$.

1. Sostituisci: $H_i = G_i(F_0, \dots, F_m)$. Se tutti gli $H_i$ sono $0$, fermati.
2. Calcola il massimo comune divisore $D$ di tutti gli $H_i$. Restituisci $H_0/D, \dots, H_l/D$.
:::

```go file=examples/G7/maps/maps.go region=compose
h := make(Map, len(g))
var d Poly
for i := range g {
    h[i] = g[i].Subst(f)
    d = Gcd(d, h[i])
}
if d.IsZero() {
    return nil, false // the image of f lies where g is not defined
}
for i := range h {
    h[i], _ = h[i].Div(d)
}
return h, true
```

Per $\mathbb{P}^n$ la risposta determina il dominio: poiché $S$ ha fattorizzazione unica, il dominio dell'applicazione è l'insieme dei punti dove le forme senza fattore comune non si annullano tutte. Il ragionamento è quello che abbiamo usato per $\kappa$ (@exr:mrat-pgln).

## Curve ricoperte da una retta

Una varietà $X$ è *unirazionale* se esiste un'applicazione razionale dominante $\mathbb{P}^n \dashrightarrow X$ per qualche $n$. Per $n = 1$ non è più generale di razionale.

::: corollary cor:mrat-luroth (Curve con un'applicazione dalla retta) {lean="none: Mathlib has Luroth's theorem only for fields, not for rational maps from P^1 to a variety"}
Sia $X$ una varietà quasi-proiettiva irriducibile che non è un punto. Se esiste un'applicazione razionale dominante $\mathbb{P}^1 \dashrightarrow X$, allora $X$ è birazionale a $\mathbb{P}^1$.
:::

::: proof
Per il @thm:mrat-function-fields esiste un omomorfismo $k(X) \to k(\mathbb{P}^1) = k(t)$ di $k$-algebre. Quindi $k(X)$ è isomorfo a un campo $M$ con $k \subseteq M \subseteq k(t)$. Se $M = k$, allora tutte le coordinate sono costanti su un aperto affine di $X$ e $X$ è un punto. Quindi $M \ne k$, e $M = k(u) \cong k(t)$ per il teorema di Lüroth (A5, @thm:aclo-luroth).
:::

## Una cubica non razionale

La cubica nodale $y^2 = x^3 + x^2$ ha la parametrizzazione $(t^2 - 1, t^3 - t)$ (@prop:avar-node-points). La curva $y^2 = x^3 - x$ sembra simile, ma non ne ha nessuna.

::: proposition prop:mrat-cubic-not-rational (Una cubica non razionale) {lean="none: Mathlib has no rational maps to a curve, and the proof needs the four squares lemma for polynomials, which is not there either"}
Sia $\operatorname{char} k \ne 2$. La curva $X = V(y^2 - x^3 + x) \subseteq \mathbb{A}^2$ è irriducibile e non è razionale.
:::

La dimostrazione è la discesa di Fermat. Produce soluzioni più piccole di un'equazione a partire da soluzioni più grandi, con polinomi al posto degli interi. Il grado misura la grandezza.

::: lemma lem:mrat-four-squares (Quattro quadrati in un fascio) {lean="none: the descent argument with square roots in k[t] and the degrees of p and q is a long proof that Mathlib does not give"}
Sia $\operatorname{char} k \ne 2$ e siano $p, q \in k[t]$ coprimi. Supponi che $\lambda p + \mu q$ sia un quadrato in $k[t]$ per quattro punti distinti $[\lambda : \mu] \in \mathbb{P}^1$. Allora $p$ e $q$ sono costanti.
:::

::: proof
Supponi che esistano queste coppie in cui $p$ e $q$ non sono tutte e due costanti. Fra queste scegli una per cui $m = \max(\deg p, \deg q)$ è il più piccolo possibile. Possiamo sostituire $p$ e $q$ con due combinazioni lineari indipendenti di loro. Questo mantiene le ipotesi e il numero $m$. Dopo moltiplicazione per costanti possiamo supporre che tre dei quattro quadrati siano $p$, $q$ e $p - q$, poiché ogni costante è un quadrato in $k$. Per lo stesso motivo possiamo scrivere il quarto come $p - c^2q$ con $c \in k$ e $c^2 \ne 0, 1$, a meno di un fattore costante.

Scrivi $p = a^2$ e $q = b^2$. Allora $a$ e $b$ sono coprimi, e
$$ p - q = (a - b)(a + b) , \qquad p - c^2q = (a - cb)(a + cb) $$
sono quadrati. I fattori $a - b$ e $a + b$ sono coprimi, poiché la loro somma è $2a$ e la loro differenza è $2b$ a meno di segno. Quindi ognuno di essi è un quadrato. Allo stesso modo $a - cb$ e $a + cb$ sono quadrati, perché $c \ne 0$. Le quattro combinazioni $a \pm b$, $a \pm cb$ appartengono a quattro punti distinti di $\mathbb{P}^1$, perché $c \ne 0$, $c \ne \pm 1$ e $1 \ne -1$. Quindi $a, b$ è una coppia dello stesso tipo, e $\max(\deg a, \deg b) = m/2$. Questo è minore di $m$ e non è $0$, una contraddizione.
:::

::: proof (Dimostrazione della @prop:mrat-cubic-not-rational)
Il polinomio $x^3 - x = x(x - 1)(x + 1)$ non è un quadrato in $k(x)$. Quindi $y^2 - (x^3 - x)$ è irriducibile in $k(x)[y]$ e per il lemma di Gauss è irriducibile in $k[x, y]$. Quindi $X$ è irriducibile. Nessun polinomio non nullo in $x$ si annulla su $X$, quindi $x$ è trascendente su $k$ in $k(X)$ e $k(X)$ è un'estensione finita di $k(x)$.

Supponi che $X$ sia razionale. Il grado di trascendenza di $k(X)$ è $1$, quindi $k(X) \cong k(t)$. Le immagini di $x$ e $y$ sono quozienti $p/q$ e $r/s$ di polinomi in $k[t]$ ridotti ai minimi termini, con $r^2/s^2 = (p/q)^3 - p/q$, e $p/q$ non è costante. Moltiplica per i denominatori:
$$ r^2q^3 = s^2\,p\,(p - q)(p + q) . $$ {#eq:mrat-descent}
Poiché $p$ e $q$ sono coprimi, $q^3$ è coprimo con $p(p - q)(p + q)$. Inoltre $r^2$ è coprimo con $s^2$. Quindi $q^3 = cs^2$ e $c\,r^2 = p(p - q)(p + q)$ con una costante $c \ne 0$. In $q^3$ ogni fattore primo ha esponente pari, quindi anche in $q$ ha esponente pari. Quindi $q$ è un quadrato. I fattori $p$, $p - q$ e $p + q$ sono coprimi a due a due, perché $\operatorname{char} k \ne 2$. Il loro prodotto è un quadrato, quindi ognuno di essi è un quadrato. Ora $p$, $q$, $p - q$ e $p + q$ sono quadrati, e il @lem:mrat-four-squares dice che $p$ e $q$ sono costanti. Ma $p/q$ non è costante, una contraddizione.
:::

::: pitfall pit:mrat-char-two (Caratteristica 2)
In caratteristica $2$ la curva è $y^2 = x(x + 1)^2$. Allora $u = y/(x + 1)$ soddisfa $u^2 = x$, quindi $k(X) = k(u)$ e $X$ è razionale.
:::

I sottoinsiemi chiusi di $X$ diversi da $X$ sono finiti (@prop:avar-plane-closed), quindi un'applicazione razionale non costante da $\mathbb{P}^1$ a $X$ sarebbe dominante. Per il @cor:mrat-luroth non esiste nessuna. Per le superfici vale un enunciato analogo, che non dimostriamo: se $\operatorname{char} k = 0$, ogni superficie unirazionale è razionale. In dimensione $3$ è falso: una cubica liscia in $\mathbb{P}^4$ è unirazionale se $\operatorname{char} k \ne 2$ (@exr:mrat-cubic-threefold), e su $\mathbb{C}$ non è mai razionale, per un teorema di Clemens e Griffiths [@clemensgriffiths1972].

::: check chk:mrat-rational-varieties
1. Trova un'applicazione birazionale dal cono quadrico $xz = y^2$ in $\mathbb{P}^3$ (con coordinate $x, y, z, w$) a $\mathbb{P}^2$.
2. Calcola $\kappa([1 : 2 : 3])$ e $\kappa([0 : 1 : 1])$.
3. Dove fallisce la dimostrazione della @prop:mrat-cubic-not-rational per $y^2 = x^3 + x^2$?
:::
