---
title: Nuovi campi da campi vecchi
source: content/A4-rings/02-quotient-rings/06-rquo-adjoin.md
source_hash: "7b6c66d4"
translator: agent
reviewed_by: ""
---

Un polinomio su un campo può non avere radici in quel campo. Il polinomio $x^2 + 1$ non ha radici reali, e $x^2 + x + 1$ non ha radici in $\mathbb{F}_2$. La costruzione del quoziente produce un campo più grande in cui il polinomio ha una radice. La radice è la classe di $x$. Questa sezione costruisce tali campi e insegna a farci i calcoli.

In tutto quello che segue, $F$ è un campo. Ricorda dal Capitolo 5 di A2 che un polinomio $f \in F[x]$ di grado almeno 1 è [[irreducible-polynomial|irriducibile]] se non è prodotto di due polinomi di grado minore.

## Quali quozienti di F[x] sono campi

::: proposition prop:rquo-irreducible-maximal (I polinomi irriducibili danno campi)
Sia $f \in F[x]$ di grado $n \geq 1$. Sono equivalenti:

1. $f$ è irriducibile;
2. $(f)$ è un ideale massimale di $F[x]$;
3. $F[x]/(f)$ è un campo;
4. $F[x]/(f)$ è un dominio.
:::

::: proof
I punti 2 e 3 sono equivalenti per il @thm:rquo-prime-maximal, e un campo è un dominio.

Supponiamo che $f$ sia irriducibile e sia $g \notin (f)$. Un divisore monico di $f$ è $1$ o un multiplo costante di $f$, quindi il massimo comune divisore $d$ di $f$ e $g$ (@def:minp-gcd) è $1$ oppure $f$ diviso per il suo coefficiente direttore. Il secondo caso è impossibile, poiché $f$ non divide $g$. Quindi $d = 1$ e per la @prop:minp-bezout esistono $s$ e $t$ in $F[x]$ tali che
$$ sf + tg = 1 . $$
In $F[x]/(f)$ la classe di $sf$ è zero, quindi $\bar t \bar g = \bar 1$. Quindi ogni classe non nulla ha un inverso e $F[x]/(f)$ è un campo.

Supponiamo ora che $f$ non sia irriducibile, diciamo $f = gh$ con $g$ e $h$ di grado compreso tra 1 e $n - 1$. Le classi $\bar g$ e $\bar h$ non sono nulle, poiché $f$ non divide un polinomio non nullo di grado minore. Ma $\bar g \bar h = \bar f = \bar 0$. Quindi $F[x]/(f)$ non è un dominio.
:::

::: lean prop:rquo-irreducible-maximal
:::

La dimostrazione è anche un metodo. Per calcolare l'inverso di $\bar g$, esegui l'[[extended-euclidean-algorithm|algoritmo di Euclide esteso]] su $f$ e $g$ e ricava $t$.

## La costruzione di Kronecker

::: theorem thm:rquo-adjoin-root (Un campo con una radice)
Sia $f \in F[x]$ irriducibile di grado $n$. Sia $K = F[x]/(f)$ e sia $\alpha = x + (f)$ la classe di $x$. Allora:

1. $K$ è un campo;
2. l'applicazione $F \to K$, $a \mapsto a + (f)$, è un omomorfismo di anelli iniettivo, quindi $K$ contiene una copia di $F$;
3. $f(\alpha) = 0$ in $K$;
4. gli elementi $1, \alpha, \dots, \alpha^{n-1}$ formano una base di $K$ su $F$, quindi $[K : F] = n$.
:::

::: proof
1. È la @prop:rquo-irreducible-maximal.
2. L'applicazione è l'inclusione $F \to F[x]$ seguita dalla proiezione quoziente, quindi è un omomorfismo di anelli. L'insieme di partenza è un campo e $K$ non è l'anello nullo, quindi è iniettiva per la @prop:rng-hom-from-field.
3. La proiezione quoziente $\pi$ è un omomorfismo di anelli, quindi $f(\pi(x)) = \pi(f(x))$. Cioè $f(\alpha) = \overline{f} = \bar 0$.
4. È la @prop:quo-polys-mod-p: le classi di $1, x, \dots, x^{n-1}$ formano una base di $F[x]/(f)$.
:::

::: lean thm:rquo-adjoin-root
:::

Identifichiamo $F$ con la sua copia in $K$ e scriviamo $K = F(\alpha)$. La classe $\alpha$ è una **radice aggiunta** di $f$. Ogni elemento di $K$ è $a_0 + a_1\alpha + \cdots + a_{n-1}\alpha^{n-1}$ per un'unica scelta degli $a_i$ in $F$. Per moltiplicare due elementi, moltiplicali come polinomi in $\alpha$ e poi riduci con la regola $f(\alpha) = 0$. Il numero $n$ è il [[extension-degree|grado]] di $K$ su $F$.

::: corollary cor:rquo-root-exists (Ogni polinomio ha una radice da qualche parte)
Sia $g \in F[x]$ di grado almeno 1. Esiste un campo $K$ che contiene $F$ in cui $g$ ha una radice.
:::

::: proof
Esiste un fattore irriducibile $f$ di $g$: prendiamo un fattore di $g$ di grado minimo $\geq 1$. Allora $f$ ha una radice $\alpha$ in $K = F[x]/(f)$ per il @thm:rquo-adjoin-root, e $g(\alpha) = 0$ poiché $f$ divide $g$.
:::

::: lean cor:rquo-root-exists
:::

Ripeti il corollario, una radice alla volta, e $g$ si spezza in fattori di primo grado su un campo abbastanza grande. A5 parte da questo punto.

::: example ex:rquo-q-sqrt2 (Il campo $\mathbb{Q}(\sqrt 2)$)
Il polinomio $x^2 - 2$ non ha radici razionali, e un polinomio di grado 2 senza radici è irriducibile. Quindi $K = \mathbb{Q}[x]/(x^2 - 2)$ è un campo con base $1, \alpha$ e regola $\alpha^2 = 2$. La valutazione in $\sqrt 2$ manda $\mathbb{Q}[x]$ in $\mathbb{R}$. Il suo nucleo contiene l'ideale massimale $(x^2 - 2)$ e non è tutto $\mathbb{Q}[x]$, quindi il nucleo è $(x^2 - 2)$. Dunque
$$ \mathbb{Q}[x]/(x^2 - 2) \cong \mathbb{Q}(\sqrt 2) = \{a + b\sqrt 2 : a, b \in \mathbb{Q}\} . $$
Per calcolare l'inverso di $1 + \alpha$, dividi: $x^2 - 2 = (x + 1)(x - 1) - 1$. Quindi $1 = (x + 1)(x - 1) - (x^2 - 2)$ e $(1 + \alpha)^{-1} = \alpha - 1$.
:::

## Campi finiti

Per $F = \mathbb{F}_p$ e $f$ irriducibile di grado $n$, il campo $\mathbb{F}_p[x]/(f)$ ha $p^n$ elementi, uno per ogni scelta degli $n$ coefficienti $a_0, \dots, a_{n-1}$. Un polinomio di grado 2 o 3 su un campo è irriducibile esattamente quando non ha radici, poiché una scomposizione avrebbe un fattore di grado 1. Su $\mathbb{F}_p$ si provano i $p$ elementi uno alla volta.

::: example ex:rquo-f4 (Un campo con quattro elementi)
Il polinomio $x^2 + x + 1$ su $\mathbb{F}_2$ vale 1 sia in 0 che in 1, quindi è irriducibile. Il campo $\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$ ha i quattro elementi $0$, $1$, $\alpha$ e $\alpha + 1$, con la regola $\alpha^2 = \alpha + 1$, poiché $-1 = 1$ in $\mathbb{F}_2$. Per esempio,
$$ \alpha(\alpha + 1) = \alpha^2 + \alpha = 2\alpha + 1 = 1, \qquad (\alpha + 1)^2 = \alpha^2 + 2\alpha + 1 = \alpha . $$
La @fig:rquo-f4-table dà entrambe le tabelle. L'anello $\mathbb{Z}/4$ ha anch'esso quattro elementi, ma non è un campo, poiché $\bar 2 \cdot \bar 2 = \bar 0$. In $\mathbb{F}_4$ si ha $1 + 1 = 0$, quindi il suo gruppo additivo è $\mathbb{Z}/2 \times \mathbb{Z}/2$, non $\mathbb{Z}/4$.
:::

::: figure fig:rquo-f4-table {fig=a4-rquo-f4-table width=0.9}
Le tabelle di $\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$, con $\alpha$ la classe di $x$. A sinistra: la somma. Ogni elemento è il proprio opposto, quindi la diagonale è $0$. A destra: il prodotto. Ogni riga non nulla contiene ogni elemento non nullo una volta, quindi ogni elemento non nullo ha un inverso.
:::

::: example ex:rquo-f8 (Un campo con otto elementi)
Il polinomio $x^3 + x + 1$ su $\mathbb{F}_2$ vale 1 in 0 e in 1, e ha grado 3, quindi è irriducibile. In $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ la regola è $\alpha^3 = \alpha + 1$. Le potenze di $\alpha$ sono
$$ 1, \ \alpha, \ \alpha^2, \ \alpha^3 = \alpha + 1, \ \alpha^4 = \alpha^2 + \alpha, \ \alpha^5 = \alpha^2 + \alpha + 1, \ \alpha^6 = \alpha^2 + 1, $$
e $\alpha^7 = \alpha^3 + \alpha = 1$. Queste sette potenze sono i sette elementi non nulli. Quindi il gruppo degli elementi invertibili di $\mathbb{F}_8$ è ciclico di ordine 7, generato da $\alpha$, e i prodotti sono facili: $\alpha^i \alpha^j = \alpha^{i + j}$ con $i + j$ preso modulo 7. Per esempio, $(\alpha^2 + 1)^{-1} = \alpha^{-6} = \alpha$, e infatti $\alpha(\alpha^2 + 1) = \alpha^3 + \alpha = 1$.
:::

::: example ex:rquo-f9 (Un campo con nove elementi)
Su $\mathbb{F}_3$, il polinomio $x^2 + 1$ vale $1$, $2$, $2$ in $0$, $1$, $2$. Quindi è irriducibile, e $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$ è un campo con la regola $\alpha^2 = -1 = 2$. Qui $\alpha$ ha ordine 4, quindi le sue potenze lasciano fuori quattro degli otto elementi non nulli. L'elemento $\beta = 1 + \alpha$ fa di meglio:
$$ \beta^2 = 1 + 2\alpha + \alpha^2 = 2\alpha, \qquad \beta^4 = (2\alpha)^2 = 4\alpha^2 = -4 = 2, \qquad \beta^8 = 4 = 1 . $$
Quindi $\beta$ ha ordine 8 e le sue potenze sono tutti gli elementi non nulli (@fig:rquo-f9-cycle). Per l'@ex:rquo-two-steps, $\mathbb{Z}[i]/(3) \cong \mathbb{F}_9$. Quindi $(3)$ è un ideale massimale di $\mathbb{Z}[i]$.
:::

::: figure fig:rquo-f9-cycle {fig=a4-rquo-f9-cycle width=0.75}
Gli otto elementi non nulli di $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$ disposti su una circonferenza, come le potenze $\beta^k$ di $\beta = 1 + \alpha$. Ogni freccia è la moltiplicazione per $\beta$. Le potenze pari, $1$, $2\alpha$, $2$ e $\alpha$, sono i quadrati.
:::

Su $\mathbb{F}_5$, $x^2 + 1 = (x - 2)(x + 2)$, quindi $\mathbb{Z}[i]/(5)$ non è un campo: lì $(2 + i)(2 - i) = 0$. Un campo con 25 elementi si ottiene da $x^2 + 2$, che non ha radici in $\mathbb{F}_5$.

::: example ex:rquo-f2-not-field (Un quoziente con un divisore dello zero)
Su $\mathbb{F}_2$, $x^2 + 1 = (x + 1)^2$, poiché $2x = 0$. In $\mathbb{F}_2[x]/(x^2 + 1)$ la classe $\alpha + 1$ non è zero, ma $(\alpha + 1)^2 = 0$. Quindi è un [[nilpotent-element|elemento nilpotente]], e il quoziente non è un dominio.
:::

## Calcolare nel quoziente

Il pacchetto Go `examples/A4/fpoly` calcola in $\mathbb{F}_p[x]$ e nei suoi quozienti. Un polinomio è una slice (una successione) di coefficienti modulo $p$, con il termine noto per primo. Ogni operazione in $\mathbb{F}_p[x]/(f)$ riduce il risultato con la divisione con resto.

::: algorithm alg:rquo-divmod (Divisione con resto su un campo primo)
1. Sia $m = \deg g$ e sia $u$ l'inverso modulo $p$ del coefficiente direttore di $g$
2. Poni $q = 0$ e $r = f$
3. finché $\deg r \geq m$
4. | sia $k = \deg r - m$ e $a = u \cdot (\text{coefficiente direttore di } r)$
5. | aggiungi $a x^k$ a $q$ e sostituisci $r$ con $r - a x^k g$
6. restituisci $q$ e $r$
:::

```go file=examples/A4/fpoly/fpoly.go region=divmod
for r.Deg() >= m {
    k := r.Deg() - m      // the degree of the next term of q
    a := r.Lead() * u % p // its coefficient
    qc[k] = a
    for j, b := range g.C { // r = r - a x^k g
        r.C[j+k] = mod(r.C[j+k]-a*b, p)
    }
    r.C = trim(r.C) // the term of degree k + m is now 0
}
```

Ogni passo del ciclo elimina il termine direttore di $r$, quindi $\deg r$ diminuisce e il ciclo termina. Alla fine $f = qg + r$ con $\deg r < m$. Per esempio, su $\mathbb{F}_3$ l'algoritmo dà
$$ x^4 + 1 = (x^2 + 2)(x^2 + 1) + 2 . $$
Quindi in $\mathbb{F}_9$ si ha $\alpha^4 + 1 = 2$, il che è coerente con $\alpha^4 = 1$.

::: algorithm alg:rquo-quotient-field (L'inverso in $\mathbb{F}_p[x]/(f)$)
1. esegui l'algoritmo di Euclide esteso su $a$ e $f$, per ottenere $d$, $s$ e $t$ con $sa + tf = d$ e $d$ monico
2. se $\deg d \geq 1$
3. | restituisci «nessun inverso»: $d$ è un fattore comune di $a$ e $f$
4. restituisci il resto di $s$ nella divisione per $f$
:::

```go file=examples/A4/fpoly/quotient.go region=inverse
d, s, _ := ExtGCD(a, q.F) // s a + t f = d
if d.Deg() != 0 {
    return Poly{}, false // d is a factor of f of degree at least 1
}
return q.Reduce(s), true // d = 1, so s a = 1 modulo f
```

Se $d$ ha grado almeno 1, allora $a$ e $f / d$ hanno grado minore di $\deg f$, e $a \cdot (f/d)$ è un multiplo di $f$. Quindi $\bar a$ è un divisore dello zero. Il tipo `Quotient` costruisce anche le tabelle, calcola l'ordine di un elemento e verifica se il quoziente è un campo.

I test del pacchetto verificano che i quozienti per $\mathbb{F}_4$, $\mathbb{F}_8$, $\mathbb{F}_9$ e $\mathbb{F}_{25}$ siano campi, e che $\mathbb{F}_2[x]/(x^2 + 1)$ abbia un divisore dello zero. Verificano anche la @prop:rquo-irreducible-maximal per ogni $f$ monico di grado al più 3 su $\mathbb{F}_2$, $\mathbb{F}_3$ e $\mathbb{F}_5$.

::: check chk:rquo-adjoin
1. $x^2 + 1$ è irriducibile su $\mathbb{F}_7$? $\mathbb{Z}[i]/(7)$ è un campo?
2. In $\mathbb{F}_8$ dell'@ex:rquo-f8, calcola $(\alpha + 1)(\alpha^2 + \alpha)$ con la tabella delle potenze.
3. In $\mathbb{Q}(\sqrt 2)$, trova l'inverso di $3 + \sqrt 2$.
4. Quanti elementi ha $\mathbb{F}_3[x]/(x^3 + 2x + 1)$, se è un campo?
:::
