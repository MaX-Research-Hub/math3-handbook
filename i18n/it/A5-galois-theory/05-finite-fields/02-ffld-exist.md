---
title: Esistenza e unicità
source: content/A5-galois-theory/05-finite-fields/02-ffld-exist.md
source_hash: "d299889f"
translator: agent
reviewed_by: ""
---

I campi della @sec:ffld-order dipendono da una scelta di polinomio irriducibile. Questa sezione mostra che la scelta non conta. Ogni campo con $q$ elementi è il campo di spezzamento dell'unico polinomio $x^q - x$ su $\mathbb{F}_p$.

## Ogni elemento è radice di $x^q - x$

::: proposition prop:ffld-roots-xq (Gli elementi di un campo finito sono le radici di $x^q - x$)
Sia $F$ un campo finito con $q$ elementi. Allora $a^q = a$ per ogni $a \in F$, e
$$ x^q - x = \prod_{a \in F} (x - a) \quad \text{in } F[x] . $$
:::

::: proof
Il gruppo $F^\times$ ha ordine $q - 1$. Per il teorema di Lagrange l'ordine di ogni $a \in F^\times$ divide $q - 1$, quindi $a^{q-1} = 1$ e $a^q = a$. Inoltre $0^q = 0$. Così ciascuno dei $q$ elementi di $F$ è radice di $x^q - x$, e $x - a$ lo divide per ogni $a$. Questi fattori sono distinti e monici, quindi il loro prodotto divide $x^q - x$. Entrambi i membri sono monici di grado $q$, quindi sono uguali.
:::

::: lean prop:ffld-roots-xq
:::

Per $F = \mathbb{F}_p$ la proposizione è il piccolo teorema di Fermat, $a^p = a$ (@cor:idom-fermat). Per il campo $\mathbb{F}_4$ dell'@ex:ffld-f4 afferma che $x^4 - x = x(x + 1)(x + \alpha)(x + \alpha + 1)$, e lo si può verificare moltiplicando.

## Esistenza

::: theorem thm:ffld-existence (Esiste un campo con $p^n$ elementi)
Sia $p$ un primo, $n \geq 1$ e $q = p^n$. Sia $L$ un campo di spezzamento di $x^q - x$ su $\mathbb{F}_p$. Allora le radici di $x^q - x$ in $L$ sono distinte e formano un sottocampo, e questo sottocampo è $L$. Quindi $L$ è un campo con esattamente $q$ elementi.
:::

::: proof
Sia $f = x^q - x$. La sua derivata formale è $f' = qx^{q-1} - 1 = -1$, poiché $q = 0$ in $\mathbb{F}_p$. Quindi $\gcd(f, f') = 1$, e per il @thm:sepn-multiple-root $f$ ha $q$ radici distinte in $L$. Sia $R$ l'insieme di queste radici.

$R$ è un sottocampo di $L$. L'applicazione $\psi(a) = a^q$ è l'applicazione di Frobenius $a \mapsto a^p$ di A4 ripetuta $n$ volte, quindi è un omomorfismo di anelli per la @prop:idom-frobenius-hom. L'insieme $R$ è l'insieme degli $a$ con $\psi(a) = a$. Se $a, b \in R$, allora $\psi(a \pm b) = a \pm b$ e $\psi(ab) = ab$. Se $a \neq 0$, allora $\psi(a^{-1}) = \psi(a)^{-1} = a^{-1}$. Inoltre $0, 1 \in R$.

Quindi $R$ è un campo che contiene $\mathbb{F}_p$, e $f$ si spezza su $R$. Un campo di spezzamento è generato dalle radici, quindi $L = R$, e $L$ ha $q$ elementi.
:::

::: lean thm:ffld-existence
:::

La dimostrazione ha trovato il campo senza scegliere un polinomio irriducibile di grado $n$. Il prezzo è che gli elementi non sono dati in coordinate. Per calcolare, si sceglie comunque un $f$ irriducibile di grado $n$ e si lavora in $\mathbb{F}_p[x]/(f)$.

## Unicità

::: theorem thm:ffld-uniqueness (I campi con lo stesso numero di elementi sono isomorfi)
Siano $F$ e $F'$ campi finiti con lo stesso numero $q$ di elementi. Allora $F \cong F'$.
:::

::: proof
Entrambi i campi hanno caratteristica $p$, dove $q = p^n$, ed entrambi contengono il campo primo $\mathbb{F}_p$. Per la @prop:ffld-roots-xq, $x^q - x$ si spezza su $F$, e le sue radici sono tutti gli elementi di $F$. Quindi $F$ è generato su $\mathbb{F}_p$ dalle radici, e $F$ è un campo di spezzamento di $x^q - x$ su $\mathbb{F}_p$. Lo stesso vale per $F'$. Due campi di spezzamento di un polinomio su $\mathbb{F}_p$ sono isomorfi (@cor:splf-unique-over-k).
:::

::: lean thm:ffld-uniqueness
:::

Possiamo quindi parlare del campo con $q$ elementi e scrivere $\mathbb{F}_q$. I libri più vecchi scrivono $\mathrm{GF}(q)$, dall'inglese *Galois field*. L'isomorfismo non è unico. Per esempio, $\mathbb{F}_4$ ha l'automorfismo $\alpha \mapsto \alpha + 1$, e la @sec:ffld-frobenius trova tutti gli automorfismi.

::: example ex:ffld-f9-two-ways (Due descrizioni del campo con nove elementi)
Nell'@ex:ffld-f9, $\mathbb{F}_3[x]/(x^2 + 1)$ e $\mathbb{F}_3[x]/(x^2 + x + 2)$ hanno entrambi nove elementi, quindi sono isomorfi per il @thm:ffld-uniqueness. La dimostrazione del @thm:splf-uniqueness costruisce un isomorfismo mandando la classe di $x$ nel secondo campo in una radice di $x^2 + x + 2$ nel primo. La radice $1 + i$ dà l'applicazione $a + bx \mapsto a + b(1 + i)$, e l'altra radice dà un secondo isomorfismo. L'altra radice è $1 + 2i$, poiché le due radici hanno somma $-1 = 2$.
:::

La @fig:ffld-xq-factor anticipa il risultato. Poiché $\mathbb{F}_{16}$ è l'insieme delle radici di $x^{16} - x$, ogni elemento ha un polinomio minimo che divide $x^{16} - x$. Raggruppando gli elementi per polinomio minimo si ottiene la scomposizione di $x^{16} - x$ su $\mathbb{F}_2$.

::: figure fig:ffld-xq-factor {fig=a5-ffld-xq-factor width=0.95}
Le sedici radici di $x^{16} - x$ su $\mathbb{F}_2$, raggruppate per polinomio minimo: due di grado 1, uno di grado 2 e tre di grado 4, con $2 + 2 + 12 = 16$. Gli elementi di $\mathbb{F}_{16}$ sono le radici, e la @sec:ffld-irreducible dimostra che questo raggruppamento è la scomposizione in tutti i polinomi irriducibili di grado 1, 2 e 4.
:::

::: check chk:ffld-exist
1. Verifica l'identità $x^4 - x = x(x + 1)(x + \alpha)(x + \alpha + 1)$ in $\mathbb{F}_4[x]$.
2. Perché $x^q - x$ è separabile su $\mathbb{F}_p$, mentre $x^q - 1$ non lo è?
3. Usa la @prop:ffld-roots-xq per dimostrare che un campo con 8 elementi non ha un sottocampo con 4 elementi.
:::
