---
title: Piani affini finiti
source: content/G2-classical-geometry/01-hilbert-axioms/07-hax-finite-models.md
source_hash: "c057391d"
translator: agent
reviewed_by: ""
---

Il modello a quattro punti della @sec:hax-incidence soddisfa gli assiomi di incidenza e l'assioma di Playfair con esattamente una parallela. È il più piccolo membro di una famiglia di modelli finiti. In questa sezione ordine e congruenza non hanno alcun ruolo.

::: definition def:hax-affine-plane (Piano affine finito)
Un piano affine è una geometria di incidenza in cui, per ogni retta $\ell$ e ogni punto $P$ non su $\ell$, esattamente una retta per $P$ è parallela a $\ell$. Un **piano affine finito** è un piano affine con un numero finito di punti.
:::

::: lean def:hax-affine-plane
:::

## Il piano su un campo

Sia $K$ un [[field|campo]] con $q$ elementi. Il piano affine su $K$ ha come punti le coppie $(x, y)$ con $x, y \in K$, e due tipi di rette: per ogni $m, b \in K$ la retta $y = mx + b$, e per ogni $c \in K$ la retta $x = c$.

::: proposition prop:hax-plane-over-field (Il piano su un campo) {lean="none: this library has not stated it yet"}
Per ogni campo finito $K$ con $q$ elementi, il piano affine su $K$ è un piano affine finito con $q^2$ punti e $q^2 + q$ rette.
:::

::: proof
Sia $(x_1, y_1) \ne (x_2, y_2)$. Se $x_1 = x_2$, la retta $x = x_1$ contiene entrambi i punti, e nessuna retta $y = mx + b$ li contiene, poiché essa contiene un punto per ogni valore di $x$. Se $x_1 \ne x_2$, la retta $y = mx + b$ contiene entrambi esattamente quando $m = (y_2 - y_1)/(x_2 - x_1)$ e $b = y_1 - m x_1$, e nessuna retta $x = c$ contiene entrambi. Quindi vale I1. Ogni retta ha $q \ge 2$ punti, e $(0, 0)$, $(1, 0)$, $(0, 1)$ non sono allineati.

Due rette $y = mx + b$ e $y = m'x + b'$ con $m \ne m'$ si incontrano in $x = (b' - b)/(m - m')$. Con $m = m'$ e $b \ne b'$ esse sono parallele. Due rette $x = c$ e $x = c'$ con $c \ne c'$ sono parallele, e una retta $x = c$ incontra ogni retta $y = mx + b$. Quindi le parallele a una retta sono le rette della stessa pendenza, oppure le altre rette $x = c'$. Per un punto fuori dalla retta ne passa esattamente una. Ci sono $q^2$ rette $y = mx + b$ e $q$ rette $x = c$.
:::

Per un primo $p$ ciò dà il piano su $\mathbb{F}_p$ di ordine $p$. Gli interi modulo $4$ non formano un campo, e non danno un piano: i punti $(0, 0)$ e $(2, 0)$ stanno sulle due rette $y = 0$ e $y = 2x$. Esiste comunque un campo con quattro elementi. I suoi elementi sono $0$, $1$, $a$ e $a + 1$, con $1 + 1 = 0$ e $a^2 = a + 1$. Le tavole seguono da queste regole; per esempio $a(a + 1) = a^2 + a = 2a + 1 = 1$.

## Conteggi

::: proposition prop:hax-finite-affine-counts (Conteggi in un piano affine finito) {lean="none: the proof is long and is left to a later pass"}
In un piano affine finito esiste un numero $n \ge 2$, l'[ordine]{.idx key="finite affine plane!order"} del piano, tale che:

1. ogni retta ha $n$ punti;
2. ogni punto sta su $n + 1$ rette;
3. ci sono $n^2$ punti;
4. ci sono $n^2 + n$ rette.
:::

::: proof
Chiamiamo due rette parallele anche quando sono uguali. In un piano affine questa relazione è transitiva. Siano $k \parallel m$ e $m \parallel l$, e supponiamo che $k$ e $l$ si incontrino in un punto $P$. Se $P$ sta su $m$, allora $k = m = l$. Altrimenti $k$ e $l$ sono parallele a $m$ per $P$, quindi $k = l$.

(1) Supponiamo prima che $\ell$ e $m$ si incontrino in un punto $O$. Scegliamo $A$ su $\ell$ e $B$ su $m$, entrambi diversi da $O$, e sia $k$ la retta $AB$. Per un punto $X$ di $\ell$, sia $X'$ il punto in cui la parallela a $k$ per $X$ incontra $m$. Questa parallela incontra $m$, perché una retta parallela sia a $k$ sia a $m$ renderebbe $k \parallel m$ per transitività, ma $k$ incontra $m$ solo in $B$. L'applicazione $X \mapsto X'$ è una biiezione da $\ell$ a $m$, poiché la stessa regola da $m$ a $\ell$ è la sua inversa. Quindi $\ell$ e $m$ hanno lo stesso numero di punti. Se $\ell \parallel m$, una retta $t$ per un punto di $\ell$ e un punto di $m$ le incontra entrambe, e $\ell$ e $m$ hanno ciascuna tanti punti quante $t$.

(2) Sia $P$ un punto, e $\ell$ una retta non per $P$, che esiste per I3. Ciascuno degli $n$ punti $Q$ di $\ell$ dà la retta $PQ$, e queste rette sono distinte. Ogni altra retta per $P$ non incontra $\ell$, quindi è la parallela. Ciò dà $n + 1$ rette.

(3) Questo è l'@exr:hax-n-squared.

(4) Contiamo le coppie formate da un punto e una retta per esso. Ciascuno degli $n^2$ punti sta su $n + 1$ rette, e ogni retta ha $n$ punti, quindi il numero $L$ di rette soddisfa $L n = n^2 (n + 1)$.
:::

Quindi il modello a quattro punti ha ordine $2$, e il piano su un campo con $q$ elementi ha ordine $q$. Ogni campo finito ha un numero di elementi che è una potenza di un primo, ed esiste un campo per ogni potenza di un primo, quindi ogni potenza di un primo è l'ordine di un piano affine. Non esiste alcun piano affine di ordine $6$ o $10$, e nessuno sa se esista un piano il cui ordine non sia una potenza di un primo.

## Verificare gli assiomi con un programma

Una struttura di incidenza finita è un elenco di rette, ciascuna un elenco di punti. Il programma examples/G2/incidence verifica gli assiomi in questa forma. Il programma numera i punti $0, 1, \dots, N - 1$.

::: algorithm alg:hax-check-axioms (Verifica gli assiomi di incidenza)
1. per ogni coppia di punti $p < q$, conta le rette che le contengono entrambe; se il conteggio non è $1$, segnala I1
2. per ogni retta, se ha meno di due punti, segnala I2; se contiene tutti i punti, segnala I3
3. se non c'è alcuna retta, segnala I3
:::

Il passo 2 verifica I3 in una forma adatta a un programma: esiste una retta, e nessuna retta contiene tutti i punti. Con I1 e I2 ciò è equivalente a I3.

```go file=examples/G2/incidence/incidence.go region=check-axioms
// CheckAxioms returns nil when the structure satisfies the three incidence
// axioms: two points lie on exactly one line, a line has two points, and
// three points lie on no line. Otherwise it returns the first failure.
func (s Structure) CheckAxioms() error {
    on := s.on()
    for p := 0; p < s.N; p++ {
        for q := p + 1; q < s.N; q++ {
            k := 0
            for i := range s.Lines {
                if on[i][p] && on[i][q] {
                    k++
                }
            }
            if k != 1 {
                return fmt.Errorf("I1: points %d and %d lie on %d lines", p, q, k)
            }
        }
    }
    for i, l := range s.Lines {
        if len(l) < 2 {
            return fmt.Errorf("I2: line %d has %d points", i, len(l))
        }
        if len(l) == s.N {
            return fmt.Errorf("I3: line %d holds every point", i)
        }
    }
    if len(s.Lines) == 0 {
        return fmt.Errorf("I3: there is no line")
    }
    return nil
}
```

Lo stesso pacchetto conta, per una retta $\ell$ e un punto $P$ fuori di essa, le rette per $P$ che non incontrano $\ell$. Il suo file di test verifica che il modello a tre punti e il piano di Fano non abbiano parallele, e che il modello a quattro punti ne abbia una. Verifica inoltre che i piani sui campi con $2$, $3$, $4$, $5$ e $7$ elementi siano piani affini con i conteggi della @prop:hax-finite-affine-counts.

::: algorithm alg:hax-affine-plane (Costruisci il piano su un campo)
1. numera il punto $(x, y)$ come $xq + y$
2. per ogni pendenza $m$ e ogni $b$, aggiungi la retta dei punti $(x, mx + b)$
3. per ogni $c$, aggiungi la retta dei punti $(c, y)$
:::

```go file=examples/G2/incidence/incidence.go region=affine-plane
// AffinePlane returns the affine plane over the field f. The point (x, y)
// has the number x*q + y. The lines are y = m x + b for all m and b, and
// x = c for all c, so there are q*q + q of them.
func AffinePlane(f Field) Structure {
    q := f.Q
    s := Structure{N: q * q}
    for m := 0; m < q; m++ {
        for b := 0; b < q; b++ {
            var l []int
            for x := 0; x < q; x++ {
                y := f.Add[f.Mul[m][x]][b]
                l = append(l, x*q+y)
            }
            s.Lines = append(s.Lines, l)
        }
    }
    for c := 0; c < q; c++ {
        var l []int
        for y := 0; y < q; y++ {
            l = append(l, c*q+y)
        }
        s.Lines = append(s.Lines, l)
    }
    return s
}
```

Il campo è dato dalle sue tavole di addizione e moltiplicazione. Per il campo con quattro elementi, il programma scrive $a$ come $2$ e $a + 1$ come $3$. L'addizione è allora lo XOR dei bit, poiché $1 + 1 = 0$ e $a + a = 0$.

::: check chk:hax-finite-models
1. Quanti punti e quante rette ha un piano affine di ordine $5$? Quante rette passano per ogni punto?
2. Nel piano su $\mathbb{F}_5$, trova la retta per $(1, 2)$ parallela a $y = 3x + 1$.
3. Nel campo con quattro elementi, calcola $a \cdot a$, $(a + 1)(a + 1)$ e l'inverso di $a$.
:::
