---
title: Un operatore centrale
source: content/A9-lie-algebras/02-sl2-representations/07-sltw-casimir.md
source_hash: "0e66060b"
translator: agent
reviewed_by: ""
---

## Un operatore che commuta con tutto

Gli operatori $e$, $h$ e $f$ su un modulo non commutano tra loro. Una combinazione di grado $2$ commuta con tutti e tre.

::: proposition prop:sltw-c-central (L'operatore $c$ è centrale) {lean="none: Mathlib has no Casimir element of sl2 in the enveloping algebra"}
Su ogni modulo su $\mathfrak{sl}_2$ l'operatore
$$ c = ef + fe + \tfrac12 h^2 $$ {#eq:sltw-c}
commuta con $e$, $h$ e $f$.
:::

::: proof
Usiamo $[ab, z] = a[b, z] + [a, z]b$ per gli operatori. Con $[f, e] = -h$ e $[h, e] = 2e$,
$$ \begin{aligned} [ef, e] &= e[f, e] = -eh, \\ [fe, e] &= [f, e]e = -he, \\ [\tfrac12 h^2, e] &= \tfrac12(h \cdot 2e + 2e \cdot h) = he + eh . \end{aligned} $$
La somma è $0$. Con $[e, f] = h$ e $[h, f] = -2f$, nello stesso modo, $[ef, f] = hf$, $[fe, f] = fh$ e $[\tfrac12 h^2, f] = -hf - fh$, con somma $0$. Infine, $[ef, h] = e[f, h] + [e, h]f = 2ef - 2ef = 0$. Nello stesso modo $[fe, h] = 0$, e $h^2$ commuta con $h$.
:::

Nota che $c$ è un operatore su $V$ e non un elemento di $\mathfrak{sl}_2$. Il prodotto $ef$ non ha significato in un'algebra di Lie. Il Capitolo 10 costruisce un'algebra associativa in cui vive $c$. Con $ef = fe + h$ possiamo scrivere anche
$$ c = 2fe + h + \tfrac12 h^2 = 2ef - h + \tfrac12 h^2 . $$ {#eq:sltw-c-two-forms}

Ad esempio, su $V(2)$, l'@ex:sltw-v2-v4 dà $ef = \operatorname{diag}(2, 2, 0)$, $fe = \operatorname{diag}(0, 2, 2)$ e $\tfrac12 h^2 = \operatorname{diag}(2, 0, 2)$. La somma è $\operatorname{diag}(4, 4, 4)$, uno scalare.

::: proposition prop:sltw-c-scalar (Lo scalare di $c$) {lean="none: Mathlib has no Casimir element of sl2, and the scalar needs the module V(m)"}
Su $V(m)$ l'operatore $c$ è lo scalare $m(m + 2)/2$.
:::

::: proof
Sia $R$ l'algebra degli operatori su $V(m)$ generata da $e$, $h$ e $f$. Un sottospazio è un sottomodulo per $\mathfrak{sl}_2$ esattamente quando è un sottomodulo per $R$, quindi $V(m)$ è un [[simple-module|modulo semplice]] su $R$. Per la @prop:sltw-c-central, $c$ commuta con $R$. Quindi il [[schur-lemma|lemma di Schur]], nella forma della @prop:ssm-schur-closed per il campo algebricamente chiuso $\mathbb{C}$, dice che $c$ è uno scalare.

Per trovarlo, applichiamo $c = 2fe + h + \tfrac12 h^2$ al vettore primitivo $v_0$. Poiché $ev_0 = 0$ e $hv_0 = mv_0$, si ha $cv_0 = (m + \tfrac12 m^2)v_0 = \tfrac12 m(m + 2)v_0$.
:::

I valori crescono con $m \ge 0$, poiché $\tfrac12(m + 1)(m + 3) - \tfrac12 m(m + 2) = m + \tfrac32 > 0$. Quindi due moduli irriducibili di dimensione finita con lo stesso scalare sono isomorfi (@fig:sltw-c-values).

::: figure fig:sltw-c-values {fig=a9-sltw-c-values width=0.85}
Lo scalare $m(m + 2)/2$ di $c$ su $V(m)$ per $m = 0, \dots, 7$. I valori $0, \tfrac32, 4, \tfrac{15}{2}, 12, \tfrac{35}{2}, 24, \tfrac{63}{2}$ crescono, quindi $c$ distingue i moduli irriducibili.
:::

::: algorithm alg:sltw-c (La matrice di $c$ su un modulo)
Ingressi: le matrici di $e$, $h$, $f$ su un modulo. Uscita: la matrice di $c$.

1. Calcola i prodotti $ef$, $fe$ e $h^2$.
2. Restituisci $ef + fe + \tfrac12 h^2$.
:::

```go file=examples/A9/sl2/sl2.go region=central
c := Add(Mul(v.E, v.F), Mul(v.F, v.E))
c = Add(c, Scale(big.NewRat(1, 2), Mul(v.H, v.H)))
```

I test trovano $\tfrac{15}{2}$ su $V(3)$ e $\tfrac{63}{2}$ su $V(7)$. Su $V(3) \otimes V(2)$ la matrice di ordine $12$ non è uno scalare, e soddisfa $(c - \tfrac{35}{2})(c - \tfrac{15}{2})(c - \tfrac32) = 0$, come deve accadere su $V(5) \oplus V(3) \oplus V(1)$.

::: example ex:sltw-c-tensor (Spezzamento di un prodotto tensoriale con $c$)
Su $V(1) \otimes V(1)$ consideriamo lo spazio di peso $0$, con base $x \otimes y$, $y \otimes x$. Qui $h = 0$, quindi $c = 2fe$ per l'@eq:sltw-c-two-forms. Entrambi i vettori vanno in $x \otimes x$ sotto $e$, e $f(x \otimes x) = x \otimes y + y \otimes x$. Quindi $c$ manda entrambi in $2(x \otimes y + y \otimes x)$. Su $x \otimes y + y \otimes x$ ha autovalore $4$, lo scalare di $V(2)$, e su $x \otimes y - y \otimes x$ ha autovalore $0$, lo scalare di $V(0)$. Quindi gli autospazi di $c$ sono i due addendi.
:::

## Ogni modulo è una somma diretta di moduli irriducibili

::: proposition prop:sltw-complete-reducibility (I moduli di dimensione finita sono semisemplici) {lean="none: Mathlib has no complete reducibility for modules of sl2; the proof uses the Casimir element"}
Ogni modulo di dimensione finita su $\mathfrak{sl}_2(\mathbb{C})$ è una somma diretta di moduli irriducibili. Quindi è un [[semisimple-module|modulo semisemplice]], e ogni sottomodulo ha un complemento che è un sottomodulo.
:::

::: proof
Sia $V$ un modulo di dimensione finita.

*Passo 1: un autovalore di $c$.* Per il @thm:jor-decomposition, $V$ è la somma diretta degli [[generalized-eigenspace|autospazi generalizzati]] di $c$. Ciascuno di essi è il nucleo di una potenza di $c - a$ per un certo $a \in \mathbb{C}$. È un sottomodulo, poiché $c$ commuta con $e$, $h$ e $f$. Quindi possiamo supporre che $c - a$ sia nilpotente su $V$, e $V \ne 0$. Sia $U$ un quoziente non nullo di $V$. Come nella dimostrazione della @prop:sltw-symmetric, $U$ ha una catena di sottomoduli con quozienti irriducibili. Su ogni quoziente $V(m)$, $c$ è lo scalare $m(m + 2)/2$, e $c - a$ è nilpotente, quindi $m(m + 2)/2 = a$. Gli scalari per $m$ diversi sono diversi. Quindi lo stesso $m$ compare in tutti i quozienti di tutte queste catene, per ogni $U$.

*Passo 2: il peso massimo.* Sia $r$ il numero dei quozienti $V(m)$ in una catena di $V$. Per l'@eq:sltw-count-strings i pesi di $V$ sono $m, m - 2, \dots, -m$, ciascuno con $n_\lambda = r$. Sia $P$ l'autospazio generalizzato di $h$ per $m$, quindi $\dim P = r$. Poiché $(h - \lambda - 2)e = e(h - \lambda)$ e $(h - \lambda + 2)f = f(h - \lambda)$, $e$ e $f$ spostano gli autospazi generalizzati di $h$ nello stesso modo in cui spostano gli spazi di peso. I numeri $m + 2$ e $-m - 2$ non sono pesi di $V$, quindi $eP = 0$ e $f^{m+1}P = 0$.

*Passo 3: $h$ è lo scalare $m$ su $P$.* Intanto, $f^m$ è iniettiva su $P$. Il nucleo $K$ di $f^m$ su $P$ è stabile per $h$, poiché $hf^m = f^m(h - 2m)$. Se $K \ne 0$, allora $K$ contiene un autovettore $v$ di $h$. Il suo autovalore è $m$, e $ev = 0$, quindi $v$ è primitivo di peso $m$. Ma allora $f^mv \ne 0$ per il @thm:sltw-classification, una contraddizione. Ora prendiamo un qualsiasi $v \in P$. Per il @lem:sltw-commutation,
$$ 0 = e f^{m+1} v = f^{m+1} e v + (m + 1) f^m (h - m) v = (m + 1) f^m(h - m)v . $$
Poiché $(h - m)v \in P$ e $f^m$ è iniettiva su $P$, si ha $(h - m)v = 0$.

*Passo 4: ci sono abbastanza scale.* Quindi ogni $v \in P$ non nullo è un vettore primitivo di peso $m$, e genera un sottomodulo irriducibile per il @thm:sltw-classification. Sia $S$ la somma di questi sottomoduli. In $V/S$ la molteplicità del peso $m$ è $r - r = 0$, poiché $P \subseteq S$. Se $V/S \ne 0$, allora per il Passo 1 ha una catena con quozienti $V(m)$, e il peso $m$ vi compare, una contraddizione. Quindi $V = S$ è una somma di sottomoduli irriducibili.

Come nella dimostrazione della @prop:sltw-c-scalar, i sottomoduli per $\mathfrak{sl}_2$ sono i sottomoduli per l'algebra generata da $e$, $h$ e $f$. Quindi il @thm:ssm-equivalent si applica: una somma di moduli semplici è una somma diretta di moduli semplici, e ogni sottomodulo ha un complemento.
:::

Quindi su ogni modulo di dimensione finita su $\mathfrak{sl}_2(\mathbb{C})$ l'operatore $h$ è diagonalizzabile, e $n_\lambda = \dim V_\lambda$. I numeri $a_m = \dim V_m - \dim V_{m+2}$ descrivono completamente il modulo: due moduli con gli stessi pesi e molteplicità sono isomorfi.

::: pitfall
La proposizione non vale per ogni algebra di Lie. La retta generata da $e$ è un'algebra di Lie abeliana, e $\mathbb{C}^2$ è un modulo su di essa, in cui $\mathbb{C}\mathbf{e}_1$ è un sottomodulo senza complemento.
:::

Il Capitolo 5 definisce un operatore come $c$ per ogni algebra di Lie semisemplice su $\mathbb{C}$, l'elemento di Casimir, e lo usa per dimostrarvi lo stesso risultato. L'@exr:sltw-second-proof svolge quella dimostrazione per $\mathfrak{sl}_2$.

::: check chk:sltw-casimir
1. Quale scalare è $c$ su $V(8)$? Esiste un modulo irriducibile di dimensione finita su cui $c$ vale $5$?
2. Calcola la traccia di $c$ su $V(2) \oplus V(1)$.
3. Nel Passo 3 dell'ultima dimostrazione, dove si usa che la caratteristica è $0$?
:::
