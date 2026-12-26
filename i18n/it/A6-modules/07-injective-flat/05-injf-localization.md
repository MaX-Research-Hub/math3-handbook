---
title: Localizzazione di moduli
source: content/A6-modules/07-injective-flat/05-injf-localization.md
source_hash: "9c566958"
translator: agent
reviewed_by: ""
---

## Frazioni con un modulo al numeratore

In questa sezione e nella successiva, $R$ è un anello commutativo. A4 ha costruito l'anello delle frazioni $S^{-1}R$ di un dominio. Ora mettiamo al numeratore gli elementi di un modulo. Prendiamo $M = \mathbb{Z}/12$ e siano i denominatori gli interi dispari. Una frazione è $m/s$ con $m \in \mathbb{Z}/12$ e $s$ dispari. Poiché $3$ è un denominatore, dovrebbe diventare invertibile. Ma $3 \cdot 4 = 0$ in $\mathbb{Z}/12$, quindi $4/1$ deve essere $0$. La regola di A4, $m/s = m'/s'$ quando $s'm = sm'$, non rende $4/1$ uguale a $0/1$, e qui non è nemmeno transitiva. Infatti $4/1 \sim 0/3$, poiché $3 \cdot 4 = 0 = 1 \cdot 0$ in $\mathbb{Z}/12$, e $0/3 \sim 0/1$. Ma $1 \cdot 4 \neq 1 \cdot 0$. Un fattore aggiuntivo $u$ tra i denominatori risolve il problema.

::: definition def:injf-localized-module (Modulo localizzato)
Sia $R$ un anello commutativo, $S$ un insieme moltiplicativo di $R$ e $M$ un $R$-modulo. Su $M \times S$ poniamo $(m, s) \sim (m', s')$ quando $u(s'm - sm') = 0$ per un certo $u \in S$. Il **modulo localizzato** $S^{-1}M$ è l'insieme delle classi $m/s$ delle coppie, con
$$ \frac{m}{s} + \frac{m'}{s'} = \frac{s'm + sm'}{ss'}, \qquad \frac{r}{t} \cdot \frac{m}{s} = \frac{rm}{ts} . $$ {#eq:injf-operations}
Per un ideale primo $\mathfrak{p}$ di $R$, $M_{\mathfrak{p}}$ è $S^{-1}M$ con $S = R \setminus \mathfrak{p}$. Per $R = \mathbb{Z}$ e un primo $p$ scriviamo $M_{(p)}$ per $M_{p\mathbb{Z}}$.
:::

::: lean def:injf-localized-module
:::

La relazione è transitiva. Se $u(s'm - sm') = 0$ e $v(s''m' - s'm'') = 0$, allora
$$ uvs'(s''m - sm'') = vs'' \cdot u(s'm - sm') + us \cdot v(s''m' - s'm'') = 0 , $$
e $uvs' \in S$. Le verifiche che le operazioni dell'@eq:injf-operations sono ben definite e obbediscono alle regole di un modulo sono dello stesso tipo. Per $M = R$ danno l'anello $S^{-1}R$, e $S^{-1}M$ è un $S^{-1}R$-modulo. Se $R$ è un dominio e $0 \notin S$, il fattore $u$ può essere cancellato, e $S^{-1}R$ è l'anello delle frazioni della @def:idom-ring-of-fractions. Quindi $\mathbb{Z}_{(p)}$ è l'anello delle frazioni $a/b$ con $p \nmid b$ (@ex:idom-rings-of-fractions).

L'applicazione $\lambda: M \to S^{-1}M$, $\lambda(m) = m/1$, è $R$-lineare. Il suo nucleo è l'insieme degli $m$ tali che $um = 0$ per un certo $u \in S$. Se $0 \in S$, allora $S^{-1}M = 0$.

::: example ex:injf-z12 (Le localizzazioni degli interi modulo 12)
Sia $M = \mathbb{Z}/12$. Per il primo $2$, il numero dispari $3$ annulla $4$ e $8$, e nessun numero dispari annulla altri elementi non nulli, quindi $\ker \lambda = \{0, 4, 8\}$. Per $s$ dispari scegliamo $t$ tale che $st \equiv 1 \pmod 4$. Allora $m/s = tm/1$, poiché $3(m - stm) = 3(1 - st)m = 0$ in $\mathbb{Z}/12$. Quindi $\lambda$ è suriettiva, e $M_{(2)} \cong M/\{0, 4, 8\} \cong \mathbb{Z}/4$ (@fig:injf-localization). Allo stesso modo $4$ annulla $\{0, 3, 6, 9\}$, e $M_{(3)} \cong \mathbb{Z}/3$. Per un primo $p \geq 5$, il numero $12$ appartiene a $S = \mathbb{Z} \setminus p\mathbb{Z}$ e annulla $M$, quindi $M_{(p)} = 0$.
:::

::: figure fig:injf-localization {fig=a6-injf-localization width=0.9}
Le applicazioni $\lambda$ da $\mathbb{Z}/12$ alle sue localizzazioni. (a) $\lambda: \mathbb{Z}/12 \to (\mathbb{Z}/12)_{(2)} \cong \mathbb{Z}/4$. (b) $\lambda: \mathbb{Z}/12 \to (\mathbb{Z}/12)_{(3)} \cong \mathbb{Z}/3$. Ogni elemento va nel suo resto modulo $4$ o modulo $3$. I nuclei $\{0, 4, 8\}$ e $\{0, 3, 6, 9\}$ sono gli elementi annullati da $3$ e da $4$, numeri che diventano elementi invertibili.
:::

## Localizzazione come prodotto tensoriale

::: theorem thm:injf-localization-tensor (La localizzazione è un prodotto tensoriale)
Sia $R$ un anello commutativo, $S$ un insieme moltiplicativo e $M$ un $R$-modulo. Esiste un isomorfismo di $S^{-1}R$-moduli
$$ S^{-1}R \otimes_R M \cong S^{-1}M, \qquad \frac{r}{s} \otimes m \mapsto \frac{rm}{s} , $$
con inversa $m/s \mapsto (1/s) \otimes m$.
:::

::: proof
L'applicazione $\beta(r/s, m) = rm/s$ è ben definita: se $u(s'r - sr') = 0$, allora $u(s'rm - sr'm) = 0$, quindi $rm/s = r'm/s'$. È additiva in ciascuna variabile, e $\beta((r/s)a, m) = \beta(r/s, am)$ per $a \in R$. Per il @thm:tnsm-universal induce un omomorfismo $\varphi$ con $\varphi((r/s) \otimes m) = rm/s$.

Poniamo $\psi(m/s) = (1/s) \otimes m$. Se $u(s'm - sm') = 0$, allora
$$ \frac1s \otimes m = \frac{us'}{uss'} \otimes m = \frac{1}{uss'} \otimes us'm = \frac{1}{uss'} \otimes usm' = \frac{1}{s'} \otimes m' , $$
quindi $\psi$ è ben definita. È additiva, poiché $(1/ss') \otimes (s'm + sm') = (1/s) \otimes m + (1/s') \otimes m'$. Ora $\varphi\psi(m/s) = m/s$, e $\psi\varphi((r/s) \otimes m) = (1/s) \otimes rm = (r/s) \otimes m$. I tensori puri generano $S^{-1}R \otimes_R M$, quindi $\psi\varphi$ è l'identità. Per l'@eq:injf-operations, $\varphi$ è $S^{-1}R$-lineare.
:::

::: lean thm:injf-localization-tensor
:::

Quindi $\mathbb{Q} \otimes M \cong S^{-1}M$ con $S = \mathbb{Z} \setminus \{0\}$, che annulla la torsione di $M$, come ha mostrato la @prop:tnsm-q-torsion. Sia $n = p^e m$ con $p \nmid m$. Per la @prop:snf-crt-split, $\mathbb{Z}/n \cong \mathbb{Z}/p^e \oplus \mathbb{Z}/m$. Il numero $m$ appartiene a $S = \mathbb{Z} \setminus p\mathbb{Z}$ e annulla $\mathbb{Z}/m$, quindi $(\mathbb{Z}/m)_{(p)} = 0$. Ciascun $s \in S$ è un elemento invertibile modulo $p^e$, quindi $\lambda: \mathbb{Z}/p^e \to (\mathbb{Z}/p^e)_{(p)}$ è iniettiva, ed è suriettiva, poiché $x/s = s^{-1}x/1$. Per la @prop:tnsm-direct-sums, la localizzazione commuta con le somme dirette, quindi
$$ \mathbb{Z}_{(p)} \otimes \mathbb{Z}/n \cong (\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e . $$ {#eq:injf-zp-zn}
Questo dà le localizzazioni di ogni gruppo abeliano finito a partire dai suoi fattori invarianti.

::: algorithm alg:injf-localize (Localizzazione di un gruppo abeliano finito) {lean="none: the proof needs the localization of a finite cyclic group at a prime and the bookkeeping of invariant factors, which Mathlib does not have"}
Ingressi: i fattori invarianti $d_1 \mid d_2 \mid \dots \mid d_k$ di un gruppo abeliano finito $A$, e un primo $p$. Uscita: i fattori invarianti di $A_{(p)}$.

1. per ogni $i$: $e_i \gets$ l'esponente di $p$ in $d_i$
2. restituisci i numeri $p^{e_i}$ con $e_i > 0$, in ordine
:::

Poiché $d_i$ divide $d_{i+1}$, si ha $e_i \leq e_{i+1}$, quindi il risultato è di nuovo una catena di fattori invarianti. Per $A = \mathbb{Z}/6 \oplus \mathbb{Z}/60$, le localizzazioni sono $\mathbb{Z}/2 \oplus \mathbb{Z}/4$ in $2$, $\mathbb{Z}/3 \oplus \mathbb{Z}/3$ in $3$, e $\mathbb{Z}/5$ in $5$. I loro ordini sono $8$, $9$ e $5$, con prodotto $360 = 6 \cdot 60$. In generale $A \cong \bigoplus_p A_{(p)}$, per la @prop:snf-crt-split applicata a ciascun fattore invariante. La funzione `Localize` in `examples/A6/injflat` segue l'algoritmo, e `TestLocalize` verifica questo esempio.

```go file=examples/A6/injflat/injflat.go region=localize
var out []int64
for _, di := range d {
    q := int64(1)
    for di%p == 0 {
        q, di = q*p, di/p
    }
    if q > 1 {
        out = append(out, q)
    }
}
```

## La localizzazione è esatta

::: proposition prop:injf-localization-exact (La localizzazione è esatta)
Sia $R$ un anello commutativo e $S$ un insieme moltiplicativo. Per un'applicazione lineare $f: A \to B$, poniamo $S^{-1}f(a/s) = f(a)/s$.

1. Se $A \xrightarrow{f} B \xrightarrow{g} C$ è esatta in $B$, allora $S^{-1}A \xrightarrow{S^{-1}f} S^{-1}B \xrightarrow{S^{-1}g} S^{-1}C$ è esatta in $S^{-1}B$.
2. $S^{-1}R$ è un $R$-modulo piatto.
:::

::: proof
1. Poiché $gf = 0$, si ha $S^{-1}g\, S^{-1}f = 0$. Sia $g(b)/s = 0$ in $S^{-1}C$. Allora $u\,g(b) = 0$ per un certo $u \in S$, quindi $g(ub) = 0$ e $ub = f(a)$ per un certo $a \in A$. Così $b/s = ub/(us) = S^{-1}f(a/(us))$.

2. Sia $f: A \to B$ iniettiva. Per il @thm:injf-localization-tensor e l'isomorfismo $a \otimes x \mapsto x \otimes a$ da $A \otimes S^{-1}R$ a $S^{-1}R \otimes A$, l'applicazione $f \otimes 1$ diventa $S^{-1}f$. Per il punto 1, con la successione esatta $0 \to A \to B$, l'applicazione $S^{-1}f$ è iniettiva.
:::

::: lean prop:injf-localization-exact
:::

Quindi $\mathbb{Z}_{(p)}$, $\mathbb{Z}[1/2]$ e $\mathbb{Q}$ sono $\mathbb{Z}$-moduli piatti, e nessuno di essi è proiettivo (@prop:injf-q-not-projective, @exr:injf-zp-not-projective). Questo dà una seconda dimostrazione che $\mathbb{Q}$ è piatto, senza il @lem:injf-finite.

::: check chk:injf-localization
1. Trova il nucleo di $\lambda: \mathbb{Z}/18 \to (\mathbb{Z}/18)_{(3)}$, e il gruppo $(\mathbb{Z}/18)_{(3)}$.
2. Trova $(\mathbb{Z}/2 \oplus \mathbb{Z}/36)_{(2)}$ e $(\mathbb{Z}/2 \oplus \mathbb{Z}/36)_{(3)}$.
3. Dimostra che $\mathbb{Z}[1/2] \otimes \mathbb{Z}/6 \cong \mathbb{Z}/3$, dove $\mathbb{Z}[1/2] = S^{-1}\mathbb{Z}$ con $S = \{1, 2, 4, 8, \dots\}$.
:::
