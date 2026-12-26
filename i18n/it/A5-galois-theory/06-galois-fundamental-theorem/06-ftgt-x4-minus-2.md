---
title: Il campo di spezzamento di x⁴ − 2
source: content/A5-galois-theory/06-galois-fundamental-theorem/06-ftgt-x4-minus-2.md
source_hash: "e08005ce"
translator: agent
reviewed_by: ""
---

Il campo di spezzamento di $x^4 - 2$ su $\mathbb{Q}$ è il classico esempio del teorema fondamentale. Il suo gruppo è il gruppo diedrale di ordine 8, con dieci sottogruppi, e quattro di essi non sono normali. Questa sezione trova tutti e dieci i campi e verifica il punto 3 del @thm:ftgt-fundamental su di essi.

## Il gruppo

Sia $\delta = \sqrt[4]{2}$, la radice reale positiva. Le radici di $x^4 - 2$ sono $\delta, i\delta, -\delta, -i\delta$, quindi il campo di spezzamento è $L = \mathbb{Q}(\delta, i)$. Per l'@exr:splf-x4-minus-2 ha grado 8 su $\mathbb{Q}$: prima $[\mathbb{Q}(\delta) : \mathbb{Q}] = 4$ per il criterio di Eisenstein, poi $i \notin \mathbb{Q}(\delta) \subset \mathbb{R}$. Essendo campo di spezzamento di un polinomio separabile, $L$ è di Galois su $\mathbb{Q}$ per il @thm:ftgt-galois-equiv, e $\lvert G\rvert = 8$ con $G = \operatorname{Gal}(L/\mathbb{Q})$.

Un automorfismo manda $\delta$ in una delle quattro radici e $i$ in $\pm i$. Ciò dà al più 8 scelte, e ogni scelta si realizza. Sia
$$ \sigma : \delta \mapsto i\delta, \ i \mapsto i, \qquad \tau : \delta \mapsto \delta, \ i \mapsto -i . $$
Allora $\sigma$ ha ordine 4 e $\tau$, il coniugio complesso, ha ordine 2. Sui generatori, $\tau\sigma\tau(\delta) = \tau\sigma(\delta) = \tau(i\delta) = -i\delta = \sigma^{-1}(\delta)$, ed entrambi i membri fissano $i$. Quindi $\tau\sigma\tau = \sigma^{-1}$, e $G$ è il gruppo diedrale $D_4$ della @def:grp-dihedral, con elementi $\sigma^k$ e $\sigma^k\tau$ per $0 \le k \le 3$.

Le radici stanno sui vertici di un quadrato in $\mathbb{C}$, e $G$ agisce su di esse come le simmetrie di quel quadrato (@fig:ftgt-x4-minus-2-square). Il quarto di giro è $\sigma$. Le quattro riflessioni sono $\tau$ e $\sigma^2\tau$, lungo i due assi, e $\sigma\tau$ e $\sigma^3\tau$, lungo le due diagonali.

::: figure fig:ftgt-x4-minus-2-square {fig=a5-ftgt-x4-minus-2-square width=0.6}
Le quattro radici di $x^4 - 2$ sui vertici di un quadrato. L'automorfismo $\sigma$ ruota il quadrato di un quarto di giro. Il coniugio complesso $\tau$ lo riflette rispetto all'asse reale, $\sigma^2\tau$ rispetto all'asse immaginario, e $\sigma\tau$ e $\sigma^3\tau$ rispetto alle diagonali.
:::

Per esempio, $\sigma\tau(\delta) = \sigma(\delta) = i\delta$ e $\sigma\tau(i\delta) = \sigma(-i\delta) = \delta$. Quindi $\sigma\tau$ scambia $\delta$ e $i\delta$, e fissa la loro somma $(1 + i)\delta$.

## I dieci campi

::: proposition prop:ftgt-d4 (I campi di Q(∜2, i)) {lean="none: the statement lists the intermediate fields of a concrete extension of Q, a computation Mathlib does not carry out"}
Il gruppo $D_4 = \langle\sigma, \tau\rangle$ ha dieci sottogruppi, e $L = \mathbb{Q}(\delta, i)$ ha dieci campi intermedi. La corrispondenza è la seguente.

| ordine | sottogruppo $H$ | campo $L^H$ | grado su $\mathbb{Q}$ | normale |
|---|---|---|---|---|
| 1 | $\{1\}$ | $L$ | 8 | sì |
| 2 | $\langle\sigma^2\rangle$ | $\mathbb{Q}(\sqrt 2, i)$ | 4 | sì |
| 2 | $\langle\tau\rangle$ | $\mathbb{Q}(\delta)$ | 4 | no |
| 2 | $\langle\sigma^2\tau\rangle$ | $\mathbb{Q}(i\delta)$ | 4 | no |
| 2 | $\langle\sigma\tau\rangle$ | $\mathbb{Q}((1 + i)\delta)$ | 4 | no |
| 2 | $\langle\sigma^3\tau\rangle$ | $\mathbb{Q}((1 - i)\delta)$ | 4 | no |
| 4 | $\langle\sigma^2, \tau\rangle$ | $\mathbb{Q}(\sqrt 2)$ | 2 | sì |
| 4 | $\langle\sigma\rangle$ | $\mathbb{Q}(i)$ | 2 | sì |
| 4 | $\langle\sigma^2, \sigma\tau\rangle$ | $\mathbb{Q}(i\sqrt 2)$ | 2 | sì |
| 8 | $D_4$ | $\mathbb{Q}$ | 1 | sì |

L'ultima colonna dice se $H$ è normale in $D_4$, il che per il @thm:ftgt-fundamental equivale a dire che $L^H$ è di Galois su $\mathbb{Q}$.
:::

::: proof
Prima i sottogruppi. Per il teorema di Lagrange i loro ordini sono 1, 2, 4 oppure 8. Ogni elemento di ordine 2 dà un sottogruppo di ordine 2. Questi elementi sono $\sigma^2$ e le quattro riflessioni, quindi ci sono cinque sottogruppi di questo tipo. Un sottogruppo di ordine 4 è ciclico oppure è un gruppo di Klein. Gli unici elementi di ordine 4 sono $\sigma$ e $\sigma^3$, che danno $\langle\sigma\rangle$. Un gruppo di Klein è formato da $1$ e da tre elementi che commutano e hanno ordine 2. Una riflessione commuta con $\sigma^2$, che è centrale, e con la riflessione rispetto all'asse perpendicolare, e con nient'altro di ordine 2. Quindi i gruppi di Klein sono $\{1, \sigma^2, \tau, \sigma^2\tau\}$ e $\{1, \sigma^2, \sigma\tau, \sigma^3\tau\}$. Con $\{1\}$ e $D_4$ si arriva a dieci.

Quanto ai campi, basta verificare che ogni campo elencato è fissato da $H$ e ha grado $[G : H]$. Allora quel campo sta in $L^H$, ed entrambi hanno grado $[G : H]$ su $\mathbb{Q}$ per il @thm:ftgt-fundamental. Prendiamo i cinque sottogruppi di ordine 2, di indice 4. Il generatore $\sigma^2$ manda $\delta \mapsto -\delta$, quindi fissa $\delta^2 = \sqrt 2$ e $i$. Il campo $\mathbb{Q}(\sqrt 2, i)$ ha grado 4, poiché $i$ non sta nel campo reale $\mathbb{Q}(\sqrt 2)$. La riflessione $\tau$ fissa $\delta$, e $\sigma^2\tau$ fissa $i\delta$. Come calcolato sopra, $\sigma\tau$ fissa $(1 + i)\delta$, e nello stesso modo $\sigma^3\tau$ scambia $\delta$ e $-i\delta$ e fissa $(1 - i)\delta$. Ciascuno tra $\delta$, $i\delta$, $(1 + i)\delta$, $(1 - i)\delta$ ha un'orbita di quattro elementi rispetto a $G$, quindi ha grado 4 per la @prop:ftgt-orbit-minpoly. I polinomi minimi sono $x^4 - 2$ per i primi due e $x^4 + 8$ per gli altri, poiché $((1 \pm i)\delta)^4 = (\pm 2i)^2 \cdot 2 = -8$.

Per i sottogruppi di ordine 4, di indice 2: $\sigma$ fissa $i$; $\sigma^2$ e $\tau$ fissano $\sqrt 2 = \delta^2$; $\sigma^2$ e $\sigma\tau$ fissano $i\sqrt 2 = i\delta^2$, poiché $\sigma\tau(\delta^2) = (i\delta)^2 = -\sqrt 2$ e $\sigma\tau(i) = -i$. Ciascuno tra $i$, $\sqrt 2$, $i\sqrt 2$ ha grado 2.

Infine, la normalità. I sottogruppi di indice 2 sono normali, così come $\{1\}$ e $D_4$. Il centro di $D_4$ è $\langle\sigma^2\rangle$, quindi è normale. Il coniugio per $\sigma$ dà $\sigma\tau\sigma^{-1} = \sigma^2\tau$ e $\sigma(\sigma\tau)\sigma^{-1} = \sigma^3\tau$, quindi i quattro sottogruppi generati dalle riflessioni non sono normali.
:::

La @fig:ftgt-x4-minus-2-lattices disegna i due reticoli. I quindici segmenti del reticolo dei sottogruppi diventano i quindici segmenti del reticolo dei campi. Un sottogruppo di ordine 2 sta esattamente in quei sottogruppi di ordine 4 che lo contengono. Per esempio, $\langle\tau\rangle$ sta solo in $\langle\sigma^2, \tau\rangle$, quindi $\mathbb{Q}(\delta)$ contiene esattamente un campo quadratico, $\mathbb{Q}(\sqrt 2)$. Al contrario $\langle\sigma^2\rangle$ sta in tutti e tre i sottogruppi di ordine 4, quindi $\mathbb{Q}(\sqrt 2, i)$ contiene tutti e tre i campi quadratici.

::: figure fig:ftgt-x4-minus-2-lattices {fig=a5-ftgt-x4-minus-2-lattices width=0.98}
I dieci sottogruppi di $D_4$ (a sinistra) e i dieci campi di $\mathbb{Q}(\sqrt[4]{2}, i)$ (a destra), con $\delta = \sqrt[4]{2}$. Ogni campo sta nel posto corrispondente al suo sottogruppo, e i segmenti sono le inclusioni di indice 2. I sei sottogruppi normali e i sei campi che sono di Galois su $\mathbb{Q}$ sono disegnati con il colore che spicca.
:::

## Campi coniugati e quozienti

I quattro campi che non sono di Galois formano due coppie di campi coniugati. Per la @prop:ftgt-conjugate-fields, $\sigma$ manda il campo fisso di $\langle\tau\rangle$ in quello di $\sigma\langle\tau\rangle\sigma^{-1} = \langle\sigma^2\tau\rangle$. Infatti, $\sigma(\mathbb{Q}(\delta)) = \mathbb{Q}(\sigma(\delta)) = \mathbb{Q}(i\delta)$. Nello stesso modo $\sigma((1 + i)\delta) = (i - 1)\delta = -(1 - i)\delta$, quindi $\sigma$ manda $\mathbb{Q}((1 + i)\delta)$ in $\mathbb{Q}((1 - i)\delta)$. Un campo è di Galois esattamente quando nessun automorfismo lo sposta, e ciascuno di questi quattro viene spostato.

I sottocampi di Galois hanno come gruppi dei quozienti, per il punto 3 del @thm:ftgt-fundamental. Per $E = \mathbb{Q}(\sqrt 2, i)$,
$$ \operatorname{Gal}(E/\mathbb{Q}) \cong D_4/\langle\sigma^2\rangle \cong V_4 , $$
poiché ogni elemento di $D_4$ elevato al quadrato cade in $\langle\sigma^2\rangle$. La restrizione a $E$ manda $\sigma$ nell'applicazione $\sqrt 2 \mapsto -\sqrt 2$, $i \mapsto i$, e $\tau$ in $\sqrt 2 \mapsto \sqrt 2$, $i \mapsto -i$. Per $\mathbb{Q}(i)$ il quoziente $D_4/\langle\sigma\rangle$ ha ordine 2, e la restrizione manda la classe laterale $\tau\langle\sigma\rangle$ nel coniugio complesso su $\mathbb{Q}(i)$.

Anche i campi di grado 4 hanno gruppi rispetto ai loro sottocampi. Per la @prop:ftgt-galois-over-intermediate, $L/E$ è di Galois per ogni campo intermedio $E$, con gruppo $\operatorname{Gal}(L/L^H) = H$. E $\mathbb{Q}(\delta)$ è di Galois su $\mathbb{Q}(\sqrt 2)$, poiché $\langle\tau\rangle$ ha indice 2 in $\langle\sigma^2, \tau\rangle$ e quindi è normale in esso. Quindi una torre di estensioni di Galois $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\delta)$ non è necessariamente di Galois da cima a fondo: la normalità di un sottogruppo non è transitiva, e non lo è nemmeno l'essere di Galois.

## Il reticolo al computer

Il pacchetto della @sec:ftgt-worked calcola tutta la corrispondenza per un gruppo dato come permutazioni delle radici.

::: algorithm alg:ftgt-lattice-pair (I reticoli dei sottogruppi e dei campi)
1. $S \gets$ tutti i sottogruppi di $G$, con l'@alg:cos-all-subgroups
2. per ogni $H$ in $S$:
3. | trova un generatore $\beta$ di $L^H$ e $m_\beta$ con l'@alg:ftgt-fixed-generator
4. | segna $H$ come normale se $gHg^{-1} = H$ per ogni $g \in G$
5. $E \gets$ le coppie $H \subset H'$ in $S$ senza sottogruppi strettamente intermedi
6. restituisci $S$ con i campi, e $E$, letti dall'alto verso il basso per i sottogruppi e dal basso verso l'alto per i campi
:::

```go file=examples/A5/galois/galois.go region=pair
t := Table(G)
subs := subgroups.All(t) // alg:cos-all-subgroups of A3
out := make([]Field, len(subs))
for i, h := range subs {
    H := make([]perm.Perm, len(h))
    for j, k := range h {
        H[j] = G[k]
    }
    gen, m, _, err := FixedGenerator(G, H, roots, Candidates(len(roots)))
    if err != nil {
        return nil, nil, err
    }
    out[i] = Field{H: H, Normal: IsNormal(G, h), Gen: gen, Min: m}
}
return out, subgroups.Hasse(subs), nil
```

Per $x^4 - 2$, con le radici numerate $\delta, i\delta, -\delta, -i\delta$, i generatori sono $\sigma = (0\,1\,2\,3)$ e $\tau = (1\,3)$. I test del pacchetto verificano i polinomi minimi per i nove sottogruppi non banali. Quasi tutti sono quelli della tabella, ma per $\langle\sigma^2\rangle$ la ricerca trova $\sqrt 2 + i\sqrt 2$, una radice di $x^4 + 16$, e per $\langle\sigma\rangle$ trova $2i$. Per tutto il campo trova $(1 + 2i)\delta$, con polinomio minimo
$$ x^8 + 28x^4 + 2500 . $$
Quindi $L = \mathbb{Q}((1 + 2i)\sqrt[4]{2})$, un elemento primitivo come promette il @thm:sepn-primitive-element.

::: check chk:ftgt-x4-minus-2
1. Quale elemento di $D_4$ fissa $(1 - i)\delta$? Qual è il suo polinomio minimo su $\mathbb{Q}$?
2. Elenca i campi intermedi di grado 2 su $\mathbb{Q}(\sqrt 2)$.
3. Perché $\mathbb{Q}(i\delta)$ non è di Galois su $\mathbb{Q}$? Indica un automorfismo che lo sposta.
:::
