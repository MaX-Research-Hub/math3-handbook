---
title: Il primo teorema di isomorfismo
source: content/A4-rings/02-quotient-rings/02-rquo-first.md
source_hash: "8d4ee528"
translator: agent
reviewed_by: ""
---

Un anello quoziente è definito per classi, e le classi sono difficili da immaginare. Il primo teorema di isomorfismo identifica un quoziente con un anello che già conosciamo. Lo strumento è un omomorfismo il cui nucleo è l'ideale.

## Applicazioni che partono da un quoziente

::: proposition prop:rquo-universal (Applicazioni che partono da un anello quoziente)
Sia $I$ un ideale di $R$ e sia $\varphi : R \to S$ un omomorfismo di anelli con $I \subseteq \ker \varphi$. Esiste esattamente un omomorfismo di anelli $\bar\varphi : R/I \to S$ tale che $\bar\varphi(a + I) = \varphi(a)$ per ogni $a$ in $R$.
:::

::: proof
Per la @prop:hom-universal, applicata ai gruppi additivi, la regola $\bar\varphi(a + I) = \varphi(a)$ definisce un omomorfismo di gruppi ben definito. In breve, se $a + I = b + I$, allora $a - b \in I \subseteq \ker\varphi$, quindi $\varphi(a) = \varphi(b)$. L'applicazione $\bar\varphi$ rispetta anche i prodotti e l'identità:
$$ \bar\varphi(\bar a \bar b) = \bar\varphi(\overline{ab}) = \varphi(ab) = \varphi(a)\varphi(b) = \bar\varphi(\bar a)\bar\varphi(\bar b), \qquad \bar\varphi(\bar 1) = \varphi(1) = 1 . $$
La regola fissa il valore di $\bar\varphi$ su ogni classe, quindi $\bar\varphi$ è l'unica applicazione con questa proprietà.
:::

::: lean prop:rquo-universal
:::

A parole: un omomorfismo che annulla $I$ si fattorizza attraverso $R/I$. L'equazione $\bar\varphi \circ \pi = \varphi$ è un triangolo di applicazioni, e la @fig:rquo-first-iso lo disegna.

## Il teorema

::: theorem thm:rquo-first-isomorphism (Primo teorema di isomorfismo per gli anelli)
Sia $\varphi : R \to S$ un omomorfismo di anelli. Allora $\ker\varphi$ è un ideale di $R$, l'immagine $\varphi(R)$ è un sottoanello di $S$, e l'applicazione
$$ \bar\varphi : R/\ker\varphi \to \varphi(R), \qquad \bar\varphi(a + \ker\varphi) = \varphi(a), $$
è un isomorfismo di anelli.
:::

::: proof
Il nucleo è un ideale per il @thm:rng-kernel-ideal. L'immagine contiene $\varphi(1) = 1$ ed è chiusa rispetto alle differenze e ai prodotti, poiché $\varphi(a) - \varphi(b) = \varphi(a - b)$ e $\varphi(a)\varphi(b) = \varphi(ab)$. Quindi è un sottoanello per la @prop:rng-subring-test. Per la @prop:rquo-universal con $I = \ker\varphi$, l'applicazione $\bar\varphi$ è un omomorfismo di anelli ed è suriettiva su $\varphi(R)$. È iniettiva, poiché $\bar\varphi(a + \ker\varphi) = 0$ significa $a \in \ker\varphi$, cioè $a + \ker\varphi$ è la classe zero. Un omomorfismo di anelli biiettivo è un [[ring-isomorphism|isomorfismo di anelli]].
:::

::: lean thm:rquo-first-isomorphism
:::

Questo è il @thm:hom-first-isomorphism per i gruppi additivi, con una riga in più sui prodotti. Per identificare un quoziente $R/I$, trova un omomorfismo $\varphi$ da $R$ in un anello noto, trova la sua immagine e dimostra che il suo nucleo è esattamente $I$. L'inclusione $I \subseteq \ker\varphi$ è di solito una verifica sui generatori di $I$. L'altra inclusione richiede un ragionamento, e la divisione con resto spesso la fornisce.

::: figure fig:rquo-first-iso {fig=a4-rquo-first-iso width=0.95}
A sinistra: il triangolo del @thm:rquo-first-isomorphism. L'applicazione $\varphi$ da $R$ a $S$ è uguale all'applicazione quoziente $\pi$ seguita dall'isomorfismo $\bar\varphi$ sull'immagine. A destra: il caso della valutazione in $i$, con $\mathbb{R}[x]/(x^2 + 1)$ al centro e $\mathbb{C}$ a destra.
:::

## I numeri complessi

::: example ex:rquo-complex (I numeri complessi come quoziente)
Sia $\varphi : \mathbb{R}[x] \to \mathbb{C}$ la valutazione in $i$, $\varphi(f) = f(i)$. È un omomorfismo di anelli, perché la somma e il prodotto dei polinomi sono calcolati con le stesse regole della somma e del prodotto dei loro valori.

L'immagine è tutto $\mathbb{C}$, poiché $\varphi(a + bx) = a + bi$.

Il nucleo contiene $x^2 + 1$, poiché $i^2 + 1 = 0$, quindi contiene l'ideale $(x^2 + 1)$. Viceversa, sia $f(i) = 0$. Dividiamo: $f = q(x^2 + 1) + a + bx$ con $a$ e $b$ reali. Allora $0 = f(i) = q(i) \cdot 0 + a + bi$, dunque $a = b = 0$, e $f$ è un multiplo di $x^2 + 1$. Perciò $\ker\varphi = (x^2 + 1)$ e
$$ \mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}, \qquad a + b\alpha \mapsto a + bi . $$
:::

Questo spiega il prodotto dell'@ex:rquo-reals-mod-x2. Un numero complesso è una classe di polinomi a coefficienti reali, e $i$ è la classe di $x$. La @fig:rquo-complex confronta i due lati. Il quoziente è il modo più semplice di costruire $\mathbb{C}$ a partire da $\mathbb{R}$: non richiede geometria né una radice quadrata di $-1$ data in anticipo. La @sec:rquo-adjoin usa la stessa idea per costruire una radice di un qualsiasi polinomio irriducibile.

::: figure fig:rquo-complex {fig=a4-rquo-complex width=0.95}
A sinistra: le classi $a + b\alpha$ di $\mathbb{R}[x]$ modulo $x^2 + 1$, disegnate nei punti $(a, b)$, con una classe $p$ e il prodotto $\alpha p$. A destra: i numeri complessi corrispondenti $a + bi$. In entrambi i disegni la moltiplicazione per $\alpha$, o per $i$, è un quarto di giro.
:::

## Altri esempi

::: example ex:rquo-evaluation (Valutazione in un punto)
Sia $F$ un campo e $a \in F$. La valutazione $f \mapsto f(a)$ è un omomorfismo da $F[x]$ su $F$, poiché una costante $c$ va in $c$. La divisione per $x - a$ dà $f = q \cdot (x - a) + f(a)$, quindi $f(a) = 0$ esattamente quando $x - a$ divide $f$. Quindi il nucleo è $(x - a)$, e
$$ F[x]/(x - a) \cong F . $$
:::

::: example ex:rquo-integer-adjoin (Gli anelli $\mathbb{Z}[i]$ e $\mathbb{Z}[\sqrt 2]$)
La valutazione in $\sqrt 2$ manda $\mathbb{Z}[x]$ in $\mathbb{R}$, e la sua immagine è $\mathbb{Z}[\sqrt 2] = \{a + b\sqrt 2 : a, b \in \mathbb{Z}\}$. Il nucleo contiene $x^2 - 2$. Poiché $x^2 - 2$ è monico, la divisione per esso funziona su $\mathbb{Z}$: $f = q \cdot (x^2 - 2) + a + bx$ con $a$ e $b$ interi. Se $f(\sqrt 2) = 0$, allora $a + b\sqrt 2 = 0$. Poiché $\sqrt 2$ è irrazionale, $b = 0$ e quindi $a = 0$. Dunque
$$ \mathbb{Z}[x]/(x^2 - 2) \cong \mathbb{Z}[\sqrt 2] . $$
Lo stesso ragionamento con la valutazione in $i$ dà $\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$, poiché $a + bi = 0$ impone $a = b = 0$.
:::

::: example ex:rquo-gaussian-z5 (Gli interi gaussiani modulo $2 + i$)
Definiamo $\varphi : \mathbb{Z}[i] \to \mathbb{Z}/5$ ponendo $\varphi(a + bi) = \overline{a + 3b}$. In $\mathbb{Z}/5$ si ha $\bar 3^2 = \bar 9 = -\bar 1$, quindi $\bar 3$ ha il ruolo di $i$. L'applicazione rispetta le somme, e per i prodotti
$$ \varphi\bigl((a + bi)(c + di)\bigr) = \overline{ac - bd + 3(ad + bc)}, \qquad \varphi(a + bi)\varphi(c + di) = \overline{ac + 3(ad + bc) + 9bd} . $$
Le due espressioni coincidono poiché $9bd \equiv -bd \pmod 5$. L'applicazione è suriettiva, poiché $\varphi(a) = \bar a$.

Il nucleo contiene $2 + i$, poiché $2 + 3 = 5$. Viceversa, sia $a + 3b \equiv 0 \pmod 5$. Allora $a - 2b$ è anch'esso un multiplo di 5, diciamo $5k$. Ora
$$ a + bi = b(2 + i) + (a - 2b) = b(2 + i) + (2 + i)(2 - i)k , $$
poiché $(2 + i)(2 - i) = 5$. Quindi $a + bi \in (2 + i)$, il nucleo è $(2 + i)$, e
$$ \mathbb{Z}[i]/(2 + i) \cong \mathbb{Z}/5 . $$
Questo è l'anello dei cinque colori della @fig:rquo-opening. La classe di $a + bi$ è la classe di $a + 3b$ modulo 5, che è anche la classe di $a - 2b$.
:::

Ogni anello $R$ ammette esattamente un omomorfismo da $\mathbb{Z}$, cioè $k \mapsto k \cdot 1$. Il suo nucleo è $n\mathbb{Z}$ per un $n \geq 0$, per il @thm:rng-ideals-of-z. Quindi la sua immagine, il più piccolo sottoanello di $R$, è una copia di $\mathbb{Z}/n$ o di $\mathbb{Z}$. Il numero $n$ è la [[characteristic|caratteristica]] di $R$.

::: pitfall pit:rquo-image-not-target (L'immagine, non il codominio)
Il teorema identifica $R/\ker\varphi$ con l'immagine di $\varphi$, non con $S$. La valutazione in $i$ manda $\mathbb{Z}[x]$ in $\mathbb{C}$ con nucleo $(x^2 + 1)$, ma il quoziente è $\mathbb{Z}[i]$, non $\mathbb{C}$.
:::

::: check chk:rquo-first
1. Usa la valutazione in $0$ per identificare $\mathbb{Q}[x]/(x)$.
2. $a + bi \mapsto \overline{a + 2b}$ è un omomorfismo di anelli da $\mathbb{Z}[i]$ a $\mathbb{Z}/5$? Qual è il suo nucleo?
3. Sia $\varphi : \mathbb{R}[x] \to \mathbb{R} \times \mathbb{R}$, $\varphi(f) = (f(0), f(1))$. Indica un elemento del nucleo di grado 2.
:::
