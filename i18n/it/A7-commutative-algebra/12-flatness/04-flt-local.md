---
title: Moduli piatti e localmente liberi
source: content/A7-commutative-algebra/12-flatness/04-flt-local.md
source_hash: "df2bf2c0"
translator: agent
reviewed_by: ""
---

Un modulo libero di rango $r$ dà lo stesso spazio vettoriale di dimensione $r$ sopra ogni punto di $\operatorname{Spec} A$, cioè $A^r \otimes_A k(\mathfrak{p}) = k(\mathfrak{p})^r$ (@fig:flt-local). Mostriamo che un modulo piatto finitamente presentato ha questo aspetto intorno a ogni punto.

::: figure fig:flt-local {fig=a7-flt-local width=0.9}
A sinistra: il modulo libero $A^2$ su $A = \mathbb{Z}$, con una fibra di dimensione $2$ sopra ogni primo. A destra: il modulo $\mathbb{Z} \oplus \mathbb{Z}/3$, la cui fibra ha dimensione $1$ tranne che sopra $(3)$, dove ha dimensione $2$. Questo modulo non è piatto.
:::

::: proposition prop:flt-local (La piattezza è locale)
Per un $A$-modulo $M$ le condizioni seguenti sono equivalenti.

1. $M$ è piatto su $A$.
2. $M_{\mathfrak{p}}$ è piatto su $A_{\mathfrak{p}}$ per ogni primo $\mathfrak{p}$.
3. $M_{\mathfrak{m}}$ è piatto su $A_{\mathfrak{m}}$ per ogni ideale massimale $\mathfrak{m}$.
:::

::: lean prop:flt-local
:::

La dimostrazione è nell'@exr:flt-local. Si basa su due fatti. Un $A_{\mathfrak{p}}$-modulo $N$ soddisfa $N \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{p}} \cong N \otimes_A M$, e un'applicazione è iniettiva se lo è dopo la localizzazione in ogni ideale massimale (@prop:lclz-exact-local).

## Moduli piatti su un anello locale

::: theorem thm:flt-local-free (I moduli piatti finitamente generati su un anello locale sono liberi)
Sia $(A, \mathfrak{m})$ un anello locale e $M$ un $A$-modulo piatto finitamente generato. Allora $M$ è libero, e ogni insieme minimale di generatori di $M$ è una base. In particolare ogni modulo piatto finitamente presentato su un anello locale è libero.
:::

::: proof
Sia $x_1, \dots, x_n$ un insieme minimale di generatori. Per la @prop:jrad-minimal-generators, le loro immagini formano una base di $M/\mathfrak{m}M$ su $A/\mathfrak{m}$. Sia $\sum_i a_i x_i = 0$. Per il @thm:flt-equational questa relazione è banale, quindi in forma matriciale $x = By$ con $aB = 0$. Gli $x_i$ generano $M$, quindi $y = Cx$ per una matrice $C$ su $A$, e $x = BCx$. Modulo $\mathfrak{m}$ le componenti di $x$ sono linearmente indipendenti, quindi $BC$ si riduce alla matrice identità. Dunque $\det(BC) \equiv 1 \pmod{\mathfrak{m}}$ è invertibile, e $BC$ è invertibile. Da $a(BC) = (aB)C = 0$ segue $a = 0$. Quindi gli $x_i$ sono linearmente indipendenti e formano una base.
:::

::: lean thm:flt-local-free
:::

L'ipotesi che il modulo sia finitamente generato è necessaria. Il $\mathbb{Z}_{(p)}$-modulo $\mathbb{Q}$ è piatto e non libero: due qualsiasi dei suoi elementi sono linearmente dipendenti, e non è generato da un solo elemento.

## Moduli piatti finitamente presentati

Un modulo $M$ è *finitamente presentato* quando esiste una successione esatta $A^m \to A^n \to M \to 0$ con $m$ e $n$ finiti. Su un anello noetheriano ogni modulo finitamente generato è finitamente presentato.

::: definition def:flt-locally-free (Modulo localmente libero)
Un $A$-modulo $M$ è un **modulo localmente libero** quando $M_{\mathfrak{p}}$ è un $A_{\mathfrak{p}}$-modulo libero per ogni primo $\mathfrak{p}$. È localmente libero di rango $r$ quando $M_{\mathfrak{p}} \cong A_{\mathfrak{p}}^r$ per ogni primo $\mathfrak{p}$.
:::

::: lean def:flt-locally-free
:::

Basta sapere che $M_{\mathfrak{m}}$ è libero per gli ideali massimali $\mathfrak{m}$, poiché $M_{\mathfrak{p}}$ è una localizzazione di $M_{\mathfrak{m}}$ quando $\mathfrak{p} \subseteq \mathfrak{m}$.

::: proposition prop:flt-projective (Piatto, proiettivo e localmente libero)
Per un $A$-modulo $M$ finitamente presentato le condizioni seguenti sono equivalenti.

1. $M$ è piatto.
2. $M$ è proiettivo.
3. $M$ è localmente libero.

Sia $r \ge 0$ e poniamo $\operatorname{Fitt}_{-1}(M) = 0$. Un $A$-modulo $M$ finitamente generato è localmente libero di rango $r$ esattamente quando $\operatorname{Fitt}_r(M) = A$ e $\operatorname{Fitt}_{r - 1}(M) = 0$.
:::

::: proof
*1 implica 2.* Sia $x = (x_i)$ una colonna di generatori, e sia $P$ una matrice $m \times n$ le cui righe generano le relazioni tra essi, quindi $Px = 0$. Per il punto 3 del @thm:flt-equational, $x = By$ con $PB = 0$ e $y \in M^q$. Definiamo $s : M \to A^q$ mandando $x_i$ nella $i$-esima riga di $B$. L'applicazione è ben definita, poiché $PB = 0$ dice che le righe di $B$ soddisfano tutte le relazioni. Definiamo $\pi : A^q \to M$ ponendo $e_j \mapsto y_j$. Allora $\pi s(x_i) = \sum_j b_{ij} y_j = x_i$, quindi $\pi s = 1_M$. Dunque $M$ è un addendo diretto di $A^q$, ed è proiettivo (@thm:proj-equivalent).

*2 implica 3.* Se $M \oplus N$ è libero, allora anche $M_{\mathfrak{p}} \oplus N_{\mathfrak{p}}$ lo è su $A_{\mathfrak{p}}$. Quindi $M_{\mathfrak{p}}$ è finitamente generato e proiettivo, ed è libero per la @prop:jrad-local-free.

*3 implica 1.* I moduli liberi sono piatti, quindi $M$ è piatto per la @prop:flt-local.

*Ideali di Fitting.* Non dipendono dai generatori (@thm:talg-fitting-invariant), e $\operatorname{Fitt}_j(M_{\mathfrak{p}}) = \operatorname{Fitt}_j(M)A_{\mathfrak{p}}$, poiché la localizzazione conserva le relazioni (@sec:lclz-nakayama). Se $M_{\mathfrak{p}} \cong A_{\mathfrak{p}}^r$ per ogni $\mathfrak{p}$, non ci sono relazioni su una base, quindi $\operatorname{Fitt}_{r - 1}(M)A_{\mathfrak{p}} = 0$ e $\operatorname{Fitt}_r(M)A_{\mathfrak{p}} = A_{\mathfrak{p}}$ per ogni $\mathfrak{p}$. Per la @prop:lclz-exact-local, $\operatorname{Fitt}_{r - 1}(M) = 0$. L'ideale $\operatorname{Fitt}_r(M)$ non è contenuto in nessun primo, quindi è $A$.

Viceversa, sia $\operatorname{Fitt}_r(M) = A$ e $\operatorname{Fitt}_{r - 1}(M) = 0$. Per la @prop:lclz-fitting-generators, $M_{\mathfrak{p}}$ è generato da $r$ elementi. Per $r = 0$ è nullo. Per $r \ge 1$ l'ideale $\operatorname{Fitt}_{r - 1}(M_{\mathfrak{p}}) = 0$ è generato dai coefficienti di tutte le relazioni tra questi $r$ elementi. Quindi c'è solo la relazione nulla, e $M_{\mathfrak{p}} \cong A_{\mathfrak{p}}^r$.
:::

::: lean prop:flt-projective
:::

Sia $M$ finitamente presentato e piatto. Allora $M$ ha una base non solo in ogni primo $\mathfrak{p}$, ma anche in un suo intorno. Siano $x_1, \dots, x_r \in M$ elementi che danno una base di $M_{\mathfrak{p}}$. Il conucleo $C$ di $A^r \to M$, $e_i \mapsto x_i$, è finitamente generato, e $C_{\mathfrak{p}} = 0$. Quindi un certo $f \notin \mathfrak{p}$ annulla $C$, e $A_f^r \to M_f$ è suriettiva. Il modulo $M_f$ è proiettivo, quindi questa applicazione si spezza. Il suo nucleo $K$ è quindi finitamente generato, e $K_{\mathfrak{p}} = 0$. Quindi un certo $g \notin \mathfrak{p}$ annulla $K$, e $M_{fg} \cong A_{fg}^r$. Molti testi definiscono «localmente libero» con l'esistenza di una base su un intorno aperto $D(h)$ di ogni punto. Per i moduli finitamente presentati le due definizioni coincidono.

Una base globale può non esistere. L'ideale $(2, 1 + \sqrt{-5})$ di $\mathbb{Z}[\sqrt{-5}]$ è proiettivo e localmente libero di rango $1$, ma non libero (@sec:lclz-local). Per il modulo $M = \mathbb{Z}/2 \oplus \mathbb{Z}/10$ dell'@ex:lclz-fitting, $\operatorname{Fitt}_0(M) = (20)$, $\operatorname{Fitt}_1(M) = (2)$ e $\operatorname{Fitt}_2(M) = \mathbb{Z}$, quindi $M$ non ha rango costante. Su un dominio d'integrità un modulo piatto finitamente presentato ha rango costante, perché da ogni modulo libero $M_{\mathfrak{p}}$ si ottiene $M_{(0)}$ con un'altra localizzazione. Quindi $M$ non è piatto.

Il punto 2 non vale per i moduli che sono solo finitamente generati. Sia $A = \prod_{n \ge 1} \mathbb{F}_2$ e sia $I$ l'ideale delle successioni con un numero finito di $1$. Allora $A/I$ è piatto e generato da un elemento, ma non è proiettivo (@exr:flt-not-projective). È perfino localmente libero nel senso della @def:flt-locally-free, per il @thm:flt-local-free. Ma non ha una base intorno a ogni punto. Un modulo che è finitamente presentato intorno a ogni punto di $\operatorname{Spec} A$ è finitamente presentato, quindi $A/I$ sarebbe proiettivo.

::: check chk:flt-local
1. $\mathbb{Z}/2$ è un modulo piatto su $\mathbb{Z}/6$? È proiettivo? È libero?
2. Trova gli ideali di Fitting del $\mathbb{Z}$-modulo $\mathbb{Z}^2/(1, 2)\mathbb{Z}$, e stabilisci se è piatto.
3. L'ideale $\mathfrak{m} = (x, y) \subseteq k[x, y]$ è localmente libero?
:::
