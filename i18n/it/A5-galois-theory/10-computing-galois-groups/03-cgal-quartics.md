---
title: Polinomi di quarto grado
source: content/A5-galois-theory/10-computing-galois-groups/03-cgal-quartics.md
source_hash: "b4ea0cd6"
translator: agent
reviewed_by: ""
---

Il gruppo di un polinomio irriducibile di quarto grado è un sottogruppo transitivo di $S_4$. Ce ne sono più che in grado 3, e il discriminante da solo non riesce a distinguerli. Un secondo polinomio, la risolvente cubica, completa l'opera.

## I sottogruppi transitivi di S4

Numeriamo le radici $1, 2, 3, 4$. In questo capitolo $V_4$ è il gruppo di Klein (@def:grp-klein-four) formato dalle doppie trasposizioni, $V_4 = \{e, (12)(34), (13)(24), (14)(23)\}$. È un sottogruppo normale di $S_4$, perché il coniugio conserva il tipo di ciclo. Il gruppo diedrale $D_4$ di ordine 8 (@def:grp-dihedral) agisce sui vertici di un quadrato. Numeriamo i vertici $1, 3, 2, 4$ in ordine attorno al quadrato. Allora $D_4 = \langle (1324), (12) \rangle$, e $C_4 = \langle (1324) \rangle$ è il suo sottogruppo delle rotazioni.

::: proposition prop:cgal-transitive-s4 (I sottogruppi transitivi di S4) {lean="none: the statement is a classification of subgroups of S_4 up to conjugacy, a computation left to a later pass"}
Un sottogruppo transitivo di $S_4$ è coniugato a esattamente uno tra
$$ S_4 \ (24), \quad A_4 \ (12), \quad D_4 \ (8), \quad C_4 \ (4), \quad V_4 \ (4) . $$
$S_4$, $A_4$ e $V_4$ sono normali in $S_4$. $D_4$ e $C_4$ hanno ciascuno tre coniugati.
:::

::: proof
Sia $H$ transitivo. L'orbita di 1 ha 4 elementi, quindi $4$ divide $\lvert H\rvert$ per il teorema orbita-stabilizzatore, e $\lvert H\rvert \in \{4, 8, 12, 24\}$.

L'ordine 24 dà $S_4$. Un sottogruppo di ordine 12 ha indice 2, quindi è normale e contiene il quadrato di ogni elemento. Il quadrato di un 3-ciclo è un 3-ciclo, e gli otto 3-cicli generano $A_4$, quindi il sottogruppo è $A_4$. Un sottogruppo di ordine 8 è un 2-sottogruppo di Sylow. Questi sono coniugati, e $D_4$ è uno di essi, con i tre coniugati che conservano gli accoppiamenti $\{12 \mid 34\}$, $\{13 \mid 24\}$ e $\{14 \mid 23\}$.

L'ordine 4 dà un gruppo ciclico o un gruppo di Klein. Un sottogruppo ciclico di ordine 4 è generato da un 4-ciclo. Ogni 4-ciclo è transitivo, e i sei 4-cicli danno tre sottogruppi, i coniugati di $C_4$. In un gruppo di Klein gli elementi di ordine 2 commutano. Due trasposizioni commutano esattamente quando sono disgiunte, e una trasposizione commuta con una sola doppia trasposizione, quella che la contiene. Quindi i gruppi di Klein sono $V_4$ e i tre gruppi $\langle (ab), (cd) \rangle$. Ciascuno degli ultimi tre ha le due orbite $\{a, b\}$ e $\{c, d\}$, quindi solo $V_4$ è transitivo.
:::

## La risolvente cubica

I tre accoppiamenti delle radici danno tre elementi del campo di spezzamento.

::: definition def:cgal-resolvent-cubic (Risolvente cubica)
Sia $f = x^4 + ax^3 + bx^2 + cx + d \in K[x]$ con radici $\alpha_1, \dots, \alpha_4$. Poniamo
$$ \theta_1 = \alpha_1\alpha_2 + \alpha_3\alpha_4, \qquad \theta_2 = \alpha_1\alpha_3 + \alpha_2\alpha_4, \qquad \theta_3 = \alpha_1\alpha_4 + \alpha_2\alpha_3 . $$
La **risolvente cubica** di $f$ è $R = (x - \theta_1)(x - \theta_2)(x - \theta_3)$.
:::

::: lean def:cgal-resolvent-cubic
:::

Una permutazione delle radici permuta i tre accoppiamenti, e di conseguenza i $\theta_i$. Quindi i coefficienti di $R$ sono simmetrici nelle radici e, per il @cor:splf-symmetric-roots, appartengono a $K$. Sviluppandoli in polinomi simmetrici elementari si ottiene
$$ R = x^3 - bx^2 + (ac - 4d)x - (a^2d - 4bd + c^2) . $$
Per $x^4 + px^2 + qx + r$ si ottiene $x^3 - px^2 - 4rx + 4pr - q^2$. L'@exr:kumm-lagrange-quartic del Capitolo 8 tratta lo stesso polinomio, con le stesse radici, scritte lì come $p - \theta_i$ per i $\theta_i$ del @thm:kumm-quartic.

::: theorem thm:cgal-quartic (Il gruppo di un polinomio di quarto grado) {lean="none: the case analysis by the resolvent cubic needs the transitive subgroups of S_4, and the proof is left to a later pass"}
Sia $K$ di caratteristica 0, e sia $f \in K[x]$ un polinomio monico irriducibile di quarto grado con discriminante $\Delta$, risolvente cubica $R$ e gruppo $G$. Allora $R$ ha radici distinte, $\Delta(R) = \Delta$, e:

1. se $R$ non ha radici in $K$, allora $G = A_4$ quando $\Delta$ è un quadrato in $K$, e $G = S_4$ altrimenti;
2. se $R$ si spezza in fattori lineari su $K$, allora $G = V_4$;
3. se $R$ ha esattamente una radice in $K$, allora $G$ è $D_4$ o $C_4$.
:::

::: proof
Sottraendo i $\theta_i$ a coppie si ottiene
$$ \theta_1 - \theta_2 = (\alpha_1 - \alpha_4)(\alpha_2 - \alpha_3), \quad \theta_1 - \theta_3 = (\alpha_1 - \alpha_3)(\alpha_2 - \alpha_4), \quad \theta_2 - \theta_3 = (\alpha_1 - \alpha_2)(\alpha_3 - \alpha_4) . $$
I sei fattori a destra sono le sei differenze tra radici, a meno di segno. Quindi il prodotto dei quadrati è $\delta^2$, e $\Delta(R) = \Delta(f) \neq 0$. In particolare i $\theta_i$ sono distinti.

Ogni $\sigma \in S_4$ permuta i tre accoppiamenti, e questo dà un omomorfismo $S_4 \to S_3$. Il suo kernel è $V_4$, cioè gli elementi che conservano ogni accoppiamento. Lo stabilizzatore dell'accoppiamento $\{12 \mid 34\}$ è $D_4$. Poiché i $\theta_i$ sono distinti, $\sigma \in G$ fissa $\theta_1$ esattamente quando $\sigma \in D_4$, e fissa tutti e tre esattamente quando $\sigma \in V_4$. Inoltre $G$ è transitivo (@prop:ftgt-transitive), quindi è uno dei gruppi della @prop:cgal-transitive-s4.

1. Un polinomio di terzo grado senza radici in $K$ è irriducibile, quindi $G$ permuta transitivamente i $\theta_i$. Allora 3 divide $\lvert G\rvert$, e anche 4, quindi $\lvert G\rvert$ è 12 o 24. Il gruppo è $A_4$ o $S_4$, e il @thm:cgal-discriminant-square decide.
2. Ogni $\theta_i$ appartiene a $K$, quindi $G$ fissa tutti e tre, e $G \subseteq V_4$. Poiché $G$ è transitivo, $G = V_4$.
3. Numeriamo le radici in modo che $\theta_1 \in K$. Allora $G$ fissa $\theta_1$, quindi $G \subseteq D_4$, e $G \not\subseteq V_4$, poiché $\theta_2 \notin K$. I sottogruppi di ordine 4 di $D_4$ sono $C_4$, $V_4$ e $\langle (12), (34) \rangle$, e quest'ultimo non è transitivo. Quindi $G$ è $D_4$ o $C_4$.

Un polinomio di terzo grado in $K[x]$ con due radici in $K$ ha anche la terza radice in $K$, poiché la somma delle radici appartiene a $K$. Quindi i tre casi coprono ogni $R$.
:::

Il caso 3 richiede un ulteriore criterio. In $C_4$ l'elemento $(1324)^2 = (12)(34)$ è pari, e i due elementi di ordine 4 sono dispari.

::: proposition prop:cgal-c4-d4 (Distinguere C4 da D4) {lean="none: the test rests on the case analysis of the group of a quartic, which is left to a later pass"}
Nel caso 3 del @thm:cgal-quartic, sia $t \in K$ la radice di $R$. Allora $\Delta$ non è un quadrato in $K$. Diciamo che $u \in K$ è buono se $u = 0$, oppure $u$ è un quadrato in $K$, oppure $u\Delta$ è un quadrato in $K$. Allora $G = C_4$ esattamente quando $t^2 - 4d$ e $a^2 - 4(b - t)$ sono entrambi buoni. Questo accade esattamente quando $f$ si scompone su $K(\sqrt\Delta)$.
:::

::: proof
Il gruppo $G$ non è contenuto in $A_4$, poiché $D_4$ e $C_4$ contengono cicli di lunghezza 4. Per il @thm:cgal-discriminant-square $\Delta$ non è un quadrato, e $K(\sqrt\Delta)$ ha grado 2, con $\operatorname{Gal}(L/K(\sqrt\Delta)) = G \cap A_4$ (@thm:cgal-discriminant-square). Numeriamo le radici in modo che $t = \theta_1$. Le coppie $\alpha_1\alpha_2, \alpha_3\alpha_4$ e $\alpha_1 + \alpha_2, \alpha_3 + \alpha_4$ sono le radici di
$$ y^2 - ty + d \quad \text{e} \quad y^2 + ay + (b - t) , $$
poiché $\alpha_1\alpha_2 + \alpha_3\alpha_4 = t$, il prodotto di tutte e quattro le radici è $d$, la loro somma è $-a$ e $(\alpha_1 + \alpha_2)(\alpha_3 + \alpha_4) = b - t$. Un elemento $u \in K$ è un quadrato in $K(\sqrt\Delta)$ esattamente quando è buono: se $(x + y\sqrt\Delta)^2 = u$ con $x, y \in K$, allora $2xy = 0$, quindi $u = x^2$ oppure $u\Delta = (y\Delta)^2$. Viceversa, 0 e i quadrati sono quadrati, e se $u\Delta = s^2$ allora $u = (s/\sqrt\Delta)^2$. Quindi entrambi i polinomi di secondo grado si spezzano su $K(\sqrt\Delta)$ esattamente quando entrambi i discriminanti sono buoni.

Se $G = C_4$, allora $G \cap A_4 = \langle (12)(34) \rangle$. Questo gruppo fissa $\alpha_1\alpha_2$ e $\alpha_1 + \alpha_2$, quindi entrambi appartengono a $K(\sqrt\Delta)$, ed entrambi i polinomi di secondo grado si spezzano su questo campo. Inoltre $\alpha_1, \alpha_2$ sono le radici di $x^2 - (\alpha_1 + \alpha_2)x + \alpha_1\alpha_2$, quindi $f$ ha questo fattore di secondo grado su $K(\sqrt\Delta)$.

Se $G = D_4$, allora $G \cap A_4 = V_4$, che è transitivo, quindi $f$ è irriducibile su $K(\sqrt\Delta)$ per la @prop:ftgt-transitive. Supponiamo che entrambi i polinomi di secondo grado si spezzino su $K(\sqrt\Delta)$. Allora $V_4$ fissa $\alpha_1\alpha_2$ e $\alpha_1 + \alpha_2$. L'elemento $(13)(24)$ le manda in $\alpha_3\alpha_4$ e $\alpha_3 + \alpha_4$, quindi questi valori sono uguali ai primi. Allora $\{\alpha_1, \alpha_2\}$ e $\{\alpha_3, \alpha_4\}$ sono entrambi l'insieme delle radici di uno stesso polinomio di secondo grado, mentre le quattro radici sono distinte: una contraddizione. Quindi non entrambi i discriminanti sono buoni.
:::

L'intero procedimento è riassunto nella @fig:cgal-quartic-table, con un esempio per ogni foglia.

::: figure fig:cgal-quartic-table {fig=a5-cgal-quartic-table width=0.95}
Il gruppo di un polinomio irriducibile $f$ di quarto grado a partire dalla sua risolvente cubica $R$ e dal suo discriminante $\Delta$. Il numero di radici di $R$ in $K$ sceglie un ramo. Sul ramo sinistro decide $\Delta$; sul ramo centrale $G = V_4$. Con una sola radice, $G = C_4$ quando $f$ si scompone su $K(\sqrt\Delta)$ (@prop:cgal-c4-d4), e $G = D_4$ altrimenti.
:::

::: algorithm alg:cgal-quartic (Il gruppo di un polinomio irriducibile di quarto grado su Q)
1. in input un polinomio monico irriducibile $f = x^4 + ax^3 + bx^2 + cx + d \in \mathbb{Z}[x]$
2. $\Delta \gets \Delta(f)$ con l'@alg:cgal-discriminant, e $R \gets$ la risolvente cubica
3. trova le radici razionali di $R$; sono 0 oppure interi che dividono il suo coefficiente non nullo di grado più basso
4. se non ce ne sono, restituisci $A_4$ se $\Delta$ è un quadrato e $S_4$ altrimenti
5. se ce ne sono tre, restituisci $V_4$
6. sia $t$ l'unica radice; se $t^2 - 4d$ e $a^2 - 4(b - t)$ sono entrambi buoni, restituisci $C_4$
7. altrimenti restituisci $D_4$
:::

La funzione `Group` esegue l'algoritmo. Prima ha già calcolato $\Delta$, e per un polinomio di terzo grado restituisce $A_3$ o $S_3$.

```go file=examples/A5/galoisgroup/galoisgroup.go region=quartic
roots := distinct(ResolventCubic(f))
switch len(roots) {
case 0: // the resolvent cubic is irreducible
    if square {
        return "A4", nil
    }
    return "S4", nil
case 3: // it splits
    return "V4", nil
}
// One rational root t = a1a2 + a3a4: G lies in D4, and G = C4 exactly
// when f factors over Q(sqrt(delta)), that is, when both
// y^2 - t y + d (roots a1a2, a3a4) and y^2 + a y + (b - t)
// (roots a1 + a2, a3 + a4) split over Q(sqrt(delta)).
t := roots[0]
a, b, d := new(big.Rat).SetInt(f.Coeff(3)), new(big.Rat).SetInt(f.Coeff(2)), new(big.Rat).SetInt(f.Coeff(0))
u1 := new(big.Rat).Mul(t, t)
u1.Sub(u1, new(big.Rat).Mul(big.NewRat(4, 1), d)) // t^2 - 4d
u2 := new(big.Rat).Sub(b, t)
u2.Mul(u2, big.NewRat(-4, 1)).Add(u2, new(big.Rat).Mul(a, a)) // a^2 - 4(b - t)
if inQSqrt(u1, delta) && inQSqrt(u2, delta) {
    return "C4", nil
}
return "D4", nil
```

::: example ex:cgal-quartic-groups (Cinque polinomi, cinque gruppi)
Tutti e cinque sono irriducibili su $\mathbb{Q}$. Per $x^4 - 2$ e $x^4 - 4x^2 + 2$ vale il criterio di Eisenstein con $p = 2$, e $x^4 - x - 1$ è quello dell'@ex:rcc-quartic. Per $x^4 + 1$ vale la @prop:irrt-x4-plus-1. Il polinomio $x^4 + 8x + 12$ non ha radici razionali, e modulo 5 è il prodotto di un fattore lineare e di uno irriducibile di terzo grado, quindi non ha nemmeno un fattore di secondo grado.

| $f$ | $R$ | $\Delta$ | $G$ |
| --- | --- | --- | --- |
| $x^4 - x - 1$ | $x^3 + 4x - 1$, irriducibile | $-283$ | $S_4$ |
| $x^4 + 8x + 12$ | $x^3 - 48x - 64$, irriducibile | $331776 = 576^2$ | $A_4$ |
| $x^4 + 1$ | $x(x - 2)(x + 2)$ | $256 = 16^2$ | $V_4$ |
| $x^4 - 4x^2 + 2$ | $(x + 4)(x^2 - 8)$ | $2048 = 2 \cdot 32^2$ | $C_4$ |
| $x^4 - 2$ | $x(x^2 + 8)$ | $-2048$ | $D_4$ |

Per $x^4 - 4x^2 + 2$ la radice è $t = -4$, con $t^2 - 4d = 8$ e $a^2 - 4(b - t) = 0$. Qui $8\Delta = 128^2$, quindi entrambi sono buoni e $G = C_4$. Per $x^4 - 2$ la radice è $t = 0$, con $t^2 - 4d = 8$, e né $8$ né $8 \cdot (-2048)$ è un quadrato. Quindi $G = D_4$, come abbiamo trovato a mano nella @sec:ftgt-x4-minus-2.
:::

Le radici di $x^4 - 4x^2 + 2$ sono $\pm\sqrt{2 \pm \sqrt 2}$. Poiché $\sqrt{2 + \sqrt 2}\sqrt{2 - \sqrt 2} = \sqrt 2$, ogni radice è un'espressione polinomiale in una qualsiasi delle altre. Quindi il campo di spezzamento ha grado 4, come richiede $C_4$.

## Tutti i campi per il gruppo S4

Per $x^4 - x - 1$ il gruppo è $S_4$, e il teorema fondamentale dà un campo per ciascuno dei suoi 30 sottogruppi. I sottogruppi coniugati danno campi coniugati (@prop:ftgt-conjugate-fields), quindi basta un campo per ogni classe di coniugio. La @fig:cgal-s4-lattices disegna le 11 classi di sottogruppi accanto agli 11 campi corrispondenti.

::: figure fig:cgal-s4-lattices {fig=a5-cgal-s4-lattices width=0.95}
A sinistra: le classi di coniugio dei sottogruppi di $S_4$, un rappresentante per ciascuna, con l'altezza proporzionale al logaritmo dell'indice, così che $\{1\}$ sta in cima. A destra: i campi fissi per $f = x^4 - x - 1$, con $\alpha_1, \dots, \alpha_4$ le sue radici e $\theta_1, \theta_2, \theta_3$ le radici di $R = x^3 + 4x - 1$. I sottogruppi transitivi e i loro campi sono in grassetto. Un segmento unisce due classi quando un sottogruppo della classe più in alto è massimale in uno della classe più in basso.
:::

Alcuni di questi campi li conosciamo già. Il campo fisso di $D_4$ è $\mathbb{Q}(\theta_1)$, di grado $[S_4 : D_4] = 3$. Il campo fisso di $V_4$ è $\mathbb{Q}(\theta_1, \theta_2, \theta_3)$, il campo di spezzamento di $R$, di grado 6. Il campo fisso di $A_4$ è $\mathbb{Q}(\sqrt{-283})$. Lo stabilizzatore $S_3$ di $\alpha_1$ fissa $\mathbb{Q}(\alpha_1)$, di grado 4.

Il gruppo $S_4$ ha ordine 24, che non è una potenza di 2. Quindi per il @thm:ftgt-constructible-2group nessuna radice di $x^4 - x - 1$ è costruibile, benché il suo grado sia 4. Questo mantiene la promessa della @sec:ftgt-consequences, e conclude l'@ex:rcc-quartic. Lo stesso vale per ogni polinomio di quarto grado con gruppo $A_4$ o $S_4$, e per nessuno con gruppo $D_4$, $C_4$ o $V_4$.

::: check chk:cgal-quartics
1. Trova la risolvente cubica e il gruppo di $x^4 + 4x^2 + 2$.
2. Dimostra che il gruppo di $x^4 + bx^2 + d$, quando è irriducibile, è contenuto in $D_4$. (Trova una radice di $R$.)
3. Quali sottogruppi transitivi di $S_4$ sono contenuti in $A_4$?
:::
