---
title: Sollevare gli idempotenti
source: content/A6-modules/12-jacobson-radical/06-jrad-idempotents.md
source_hash: "7ec9427c"
translator: agent
reviewed_by: ""
---

## Il passo di sollevamento

Sia $N$ un ideale bilatero di $R$ e sia $a \in R$ con immagine idempotente in $R/N$, cioè $a^2 - a \in N$. Cerchiamo un idempotente $e$ con $e - a \in N$. In $R = \mathbb{Z}/72$ con $N = (6)$, l'elemento $a = 3$ soddisfa $a^2 - a = 6 \in N$, ma $3$ non è idempotente. Il passo
$$ a \mapsto b = 3a^2 - 2a^3 $$
funziona come il metodo di Newton: eleva al quadrato l'errore. Scriviamo $n = a^2 - a$ e $c = 1 - 2a$. Allora $b - a = nc$ e $c^2 = 1 + 4n$, quindi
$$ b^2 - b = n + 2anc + n^2c^2 - nc = n(1 - c^2) + n^2c^2 = n^2(4n - 3) . $$
Gli elementi $a$, $n$, $b$ e $c$ sono polinomi in $a$, quindi commutano, e il calcolo è valido in qualsiasi anello.

::: theorem thm:jrad-lifting-idempotents (Sollevamento di idempotenti)
Sia $N$ un ideale bilatero nilpotente di $R$ e sia $a \in R$ con $n = a^2 - a \in N$. Definiamo $a_0 = a$ e $a_{i+1} = 3a_i^2 - 2a_i^3$. Se $n^m = 0$ e $2^k \geq m$, allora $e = a_k$ è un idempotente con $e - a \in N$.
:::

::: proof
Dimostriamo per induzione che $a_i - a \in N$ e $a_i^2 - a_i = n^{2^i} u_i$ per un polinomio $u_i$ in $a$ a coefficienti interi. Per $i = 0$ prendiamo $u_0 = 1$. Se vale per $i$, sia $n_i = a_i^2 - a_i \in N$. Il calcolo qui sopra dà $a_{i+1} - a_i = n_i(1 - 2a_i) \in N$ e
$$ a_{i+1}^2 - a_{i+1} = n_i^2(4n_i - 3) = n^{2^{i+1}} u_i^2 (4n_i - 3) . $$
Quindi $e = a_k$ soddisfa $e - a \in N$ ed $e^2 - e = n^{2^k} u_k = 0$.
:::

::: lean thm:jrad-lifting-idempotents
:::

In $\mathbb{Z}/72$ con $a = 3$ i passi sono $3 \mapsto 45 \mapsto 9$ (@fig:jrad-lifting). Gli errori $a_i^2 - a_i$ sono $6$, $36$ e $0$, e infatti $6^2 = 36$ e $36^2 = 0$. L'idempotente $9$ e il suo complemento $1 - 9 = 64$ scompongono $\mathbb{Z}/72 \cong \mathbb{Z}/8 \times \mathbb{Z}/9$, poiché $9 \equiv 1 \pmod 8$ e $9 \equiv 0 \pmod 9$. Sollevano gli idempotenti $3$ e $4$ di $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$.

::: figure fig:jrad-lifting {fig=a6-jrad-lifting width=0.8}
I $72$ elementi di $\mathbb{Z}/72$ su una circonferenza, con la classe $3 + (6)$ evidenziata: i dodici elementi $3, 9, 15, \dots, 69$. Il passo $a \mapsto 3a^2 - 2a^3$ manda $3$ in $45$ e $45$ in $9$, all'interno della classe. Gli errori $a^2 - a$ sono $6$, $36$ e $0$, quindi $9$ è idempotente.
:::

::: algorithm alg:jrad-lift (Sollevamento di un idempotente) {lean="none: the proof needs the explicit iteration and its bound on the number of steps, which are not in Lean yet"}
Ingressi: un anello $R$, un modo per stabilire l'appartenenza a un ideale nilpotente $N$, un elemento $a$ con $a^2 - a \in N$ e un limite $s$ sul numero di passi. Uscita: un idempotente $e$ con $e - a \in N$.

1. verifica che $a^2 - a \in N$
2. ripeti al più $s$ volte: se $a^2 = a$, fermati; altrimenti sostituisci $a$ con $3a^2 - 2a^3$ e verifica che il nuovo $a$ appartenga alla vecchia classe modulo $N$
3. verifica che $a^2 = a$ e restituisci $e = a$
:::

La funzione `Lift` di `examples/A6/radical` funziona su qualsiasi tipo dotato delle operazioni dell'anello necessarie. I test la eseguono in $\mathbb{Z}/72$, $\mathbb{Z}/100$ e sulle matrici $2 \times 2$ su $\mathbb{Z}/4$.

```go file=examples/A6/radical/radical.go region=lift
for range maxSteps {
    e2 := r.Mul(e, e)
    if r.Equal(e2, e) {
        break
    }
    e = r.Sub(r.Scale(3, e2), r.Scale(2, r.Mul(e2, e))) // 3e^2 - 2e^3
    if !inN(r.Sub(e, a)) {
        return e, errors.New("radical: a step left the class of a")
    }
}
```

Anche un insieme completo di idempotenti si solleva. Gli idempotenti $e_1, \dots, e_r$ sono ortogonali quando $e_i e_j = 0$ per $i \neq j$, e completi quando $e_1 + \dots + e_r = 1$.

::: proposition prop:jrad-lift-orthogonal (Sollevamento di idempotenti ortogonali)
Sia $N$ un ideale bilatero nilpotente di $R$ e siano $\bar e_1, \dots, \bar e_r$ idempotenti ortogonali completi di $\bar R = R/N$. Allora esistono idempotenti ortogonali completi $e_1, \dots, e_r$ di $R$ con immagini $\bar e_i$.
:::

::: proof
Per induzione su $r$. Per $r = 1$, $\bar e_1 = 1$ e $e_1 = 1$. Per $r \geq 2$, solleviamo $\bar e_1$ a un idempotente $e_1$ per il @thm:jrad-lifting-idempotents, e poniamo $f = 1 - e_1$. L'anello $S = fRf$ ha identità $f$, e i suoi elementi $y$ soddisfano $e_1 y = y e_1 = 0$. L'applicazione $S \to \bar f \bar R \bar f$ è suriettiva, con nucleo $S \cap N = fNf$, un ideale nilpotente di $S$. Gli elementi $\bar e_2, \dots, \bar e_r$ appartengono a $\bar f \bar R \bar f$, poiché $\bar f = 1 - \bar e_1$ e $\bar e_1\bar e_i = \bar e_i\bar e_1 = 0$. Lì sono idempotenti ortogonali completi con somma $\bar f$. Per induzione si sollevano in idempotenti ortogonali completi $e_2, \dots, e_r$ di $S$, con somma $f$. Allora $e_1, \dots, e_r$ sono ortogonali, con somma $e_1 + f = 1$.
:::

::: lean prop:jrad-lift-orthogonal
:::

## Moduli principali indecomponibili

Se $e$ è un idempotente di $R$ e $e = f + f'$ con idempotenti ortogonali $f, f' \neq 0$, allora $Re = Rf \oplus Rf'$. Infatti $Rf \subseteq Re$, poiché $f = fe$, e analogamente $Rf' \subseteq Re$. Inoltre $x = xe = xf + xf'$ per $x \in Re$, e $y = rf = sf'$ implica $y = yf = sf'f = 0$. Viceversa, sia $Re = A \oplus B$ con $A, B \neq 0$ e scriviamo $e = f + f'$ con $f \in A$ e $f' \in B$. Per $x \in A$ si ha $x = xe = xf + xf'$ con $xf \in A$ e $xf' \in B$, quindi $xf = x$ e $xf' = 0$. Ponendo $x = f$ si ottiene $f^2 = f$ e $ff' = 0$. Poiché $xf = x$ per ogni $x \in A$ e $A \neq 0$, anche $f \neq 0$. Lo stesso vale per $B$, quindi $f$ e $f'$ sono idempotenti ortogonali non nulli.

::: definition def:jrad-principal-indecomposable (Moduli principali indecomponibili)
Un idempotente $e \neq 0$ è un **idempotente primitivo** quando non è la somma di due idempotenti ortogonali non nulli, cioè quando $Re$ è indecomponibile. Per un anello artiniano a sinistra $R$, un **modulo principale indecomponibile** è un modulo sinistro $Re$ con $e$ idempotente primitivo.
:::

::: lean def:jrad-principal-indecomposable
:::

Sia $R$ artiniano a sinistra con $J = J(R)$. Scriviamo l'anello semisemplice $\bar R = R/J$ come somma diretta di ideali sinistri semplici, $\bar R = \bar R \bar e_1 \oplus \dots \oplus \bar R \bar e_r$, con idempotenti ortogonali completi $\bar e_i$. Per la @prop:jrad-lift-orthogonal si sollevano a $e_1, \dots, e_r$, e $R = Re_1 \oplus \dots \oplus Re_r$. Per un idempotente $e$, l'applicazione $Re \to \bar R \bar e$ è suriettiva con nucleo $Re \cap J = Je$, poiché $x = xe$ per $x \in Re$. Quindi $Re/Je \cong \bar R \bar e$. Questo quoziente è la cima di $Re$.

::: proposition prop:jrad-pim-simple (Moduli principali indecomponibili e moduli semplici) {lean="none: the proof needs the lifting of idempotents and projective covers in several steps, a long argument that is not in Lean yet"}
Sia $R$ un anello artiniano a sinistra e $J = J(R)$.

1. Se $e$ è un idempotente primitivo, allora $Re/Je$ è semplice.
2. Per idempotenti primitivi $e$ e $f$, $Re \cong Rf$ esattamente quando $Re/Je \cong Rf/Jf$.
3. Ogni modulo semplice è $Re_i/Je_i$ per uno degli $e_i$ qui sopra.

Quindi $P \mapsto P/JP$ è una biiezione dai moduli principali indecomponibili ai moduli semplici, a meno di isomorfismo.
:::

::: proof
1. $Re/Je \neq 0$ per il @thm:jrad-nakayama, poiché $Re \neq 0$ è finitamente generato. L'ideale sinistro $\bar R \bar e \cong Re/Je$ di $\bar R$ è semisemplice. Se non è semplice, allora $\bar R \bar e = A \oplus B$ con $A, B \neq 0$, e $\bar e = \bar f + \bar f'$ con idempotenti ortogonali. Questi appartengono a $\bar e \bar R \bar e$, poiché $\bar e \bar f = (\bar f + \bar f')\bar f = \bar f$ e $\bar f \bar e = \bar f$. L'anello $eRe$ ha identità $e$, e $eRe \to \bar e \bar R \bar e$ è suriettiva con nucleo nilpotente $eJe$. Per la @prop:jrad-lift-orthogonal, $e = f + f'$ con idempotenti ortogonali non nulli $f, f' \in eRe$. Questo contraddice la primitività.

2. Un isomorfismo $Re \cong Rf$ manda $JRe = Je$ su $Jf$. Viceversa, sia $\varphi : Re \to Rf/Jf$ la composizione di $Re \to Re/Je$ e l'isomorfismo. Poiché $Re$ è proiettivo, come addendo diretto di $R$, $\varphi$ si solleva a $\psi : Re \to Rf$. Allora $\psi(Re) + Jf = Rf$, quindi $\psi$ è suriettiva per il @thm:jrad-nakayama. Poiché $Rf$ è proiettivo, $\psi$ si spezza, e $Re \cong Rf \oplus \ker \psi$. Poiché $Re$ è indecomponibile e $Rf \neq 0$, $\ker \psi = 0$.

3. $Re_i/Je_i \cong \bar R\bar e_i$ è semplice per la scelta degli $\bar e_i$. Quindi ogni $e_i$ è primitivo. Se $e_i = f + f'$ con idempotenti ortogonali non nulli, allora $Re_i/Je_i \cong Rf/Jf \oplus Rf'/Jf'$. Entrambi gli addendi sono non nulli per il @thm:jrad-nakayama, e questo contraddice la semplicità. Ora sia $S$ semplice. Poiché $S = \sum_i e_i S$, esistono $i$ e $s \in S$ con $e_i s \neq 0$. L'applicazione $Re_i \to S$, $x \mapsto xs$, non è $0$, quindi è suriettiva. Il suo nucleo contiene $Je_i$, poiché $JS = 0$, e $Re_i/Je_i$ è semplice. Quindi il nucleo è $Je_i$, e $S \cong Re_i/Je_i$.
:::

## Due esempi

**L'anello triangolare $T_2(k)$.** Gli idempotenti $E_{11}$ ed $E_{22}$ sono primitivi, poiché $T_2(k)E_{jj}$ è la $j$-esima colonna, e le colonne sono indecomponibili, come calcolato qui sotto. Quindi $T_2(k)$ ha due moduli principali indecomponibili (@fig:jrad-pims):

- $P_1 = T_2(k) E_{11} = kE_{11}$, di dimensione $1$. È semplice, e $P_1 \cong S_1$.
- $P_2 = T_2(k) E_{22} = kE_{12} + kE_{22}$, di dimensione $2$. Il suo radicale $JP_2 = kE_{12}$ è una copia di $S_1$, e la sua cima $P_2/JP_2$ è $S_2$. Il sottomodulo $kE_{12}$ è il suo unico sottomodulo diverso da $0$ e $P_2$, quindi $P_2$ è indecomponibile.

I sollevamenti di $\bar e_1$ non sono unici: ogni $E_{11} + bE_{12}$ è un idempotente di $T_2(k)$ con immagine $\bar e_1$. Il passo di sollevamento serve davvero in $T_3(k)$: $a = E_{11} + E_{23}$ ha $a^2 = E_{11}$, quindi $a^2 - a = -E_{23} \in J$, e un passo dà $3E_{11} - 2E_{11} = E_{11}$.

::: figure fig:jrad-pims {fig=a6-jrad-pims width=0.8}
I due moduli principali indecomponibili di $T_2(k)$. A sinistra: $P_1 = kE_{11}$, la prima colonna, che è semplice. A destra: $P_2$, la seconda colonna, con cima $S_2$, generata dall'immagine di $E_{22}$, sopra il suo radicale $kE_{12} \cong S_1$. La freccia è la moltiplicazione a sinistra per $E_{12}$, che manda $E_{22}$ in $E_{12}$.
:::

**L'algebra di gruppo $\mathbb{F}_p[C_p]$.** È locale, con $R/J \cong \mathbb{F}_p$. Un idempotente $e$ di un anello locale è $0$ oppure $1$: uno tra $e$ e $1 - e$ è un elemento invertibile, poiché la loro somma è $1$ e $e(1 - e) = 0$. Quindi $1$ è l'unico idempotente primitivo, e $R$ è l'unico modulo principale indecomponibile. La sua cima è l'unico modulo semplice $\mathbb{F}_p$, e i suoi strati del radicale sono $p$ copie di $\mathbb{F}_p$, come per $\mathbb{F}_2[C_4]$ nella @fig:jrad-loewy.

::: check chk:jrad-idempotents
1. Solleva l'idempotente $3$ di $\mathbb{Z}/6$ a $\mathbb{Z}/36$.
2. $a = E_{11} + E_{12}$ è un idempotente di $T_2(k)$? Vale $T_2(k) a = T_2(k) E_{11}$? Vale $T_2(k) a \cong T_2(k) E_{11}$?
3. Trova i moduli principali indecomponibili di $\mathbb{Z}/72$ e le loro cime.
:::
