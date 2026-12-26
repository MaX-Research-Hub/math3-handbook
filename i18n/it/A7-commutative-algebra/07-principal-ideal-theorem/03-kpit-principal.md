---
title: Il teorema dell'ideale principale
source: content/A7-commutative-algebra/07-principal-ideal-theorem/03-kpit-principal.md
source_hash: "87bc5044"
translator: agent
reviewed_by: ""
---

Una sola equazione abbassa la dimensione al più di uno. Nel linguaggio dei primi, questo è il **teorema dell'ideale principale di Krull**.

::: theorem thm:kpit-principal (Teorema dell'ideale principale di Krull)
Sia $A$ un anello noetheriano, $x \in A$ e $\mathfrak{p}$ un ideale primo minimale sopra $(x)$. Allora $\operatorname{ht}(\mathfrak{p}) \le 1$.
:::

::: lean thm:kpit-principal
:::

La dimostrazione usa le potenze simboliche del Capitolo 4 e la lunghezza di un anello locale artiniano del Capitolo 3.

::: proof
*Riduzione a un anello locale.* L'anello $A_{\mathfrak{p}}$ è noetheriano per la @prop:lclz-noetherian, ed è locale con ideale massimale $\mathfrak{p} A_{\mathfrak{p}}$ per la @prop:lclz-local. Per il @thm:lclz-prime-correspondence, i suoi primi corrispondono ai primi di $A$ contenuti in $\mathfrak{p}$. Quindi $\mathfrak{p} A_{\mathfrak{p}}$ è minimale sopra $(x/1)$, e ha l'altezza di $\mathfrak{p}$ per la @prop:lclz-height. Sostituendo $A$ con $A_{\mathfrak{p}}$, possiamo supporre che $A$ sia un anello locale con ideale massimale $\mathfrak{m} = \mathfrak{p}$.

*Il piano.* Dopo la riduzione, sia $\mathfrak{q} \subsetneq \mathfrak{m}$ un primo. Mostriamo che $\operatorname{ht}(\mathfrak{q}) = 0$ in quattro passi. (1) $A/(x)$ ha lunghezza finita. (2) Quindi gli ideali $\mathfrak{q}^{(n)} + (x)$ si stabilizzano. (3) Il lemma di Nakayama in $A$ elimina $x$: anche le potenze simboliche $\mathfrak{q}^{(n)}$ si stabilizzano. (4) Il lemma di Nakayama in $A_{\mathfrak{q}}$ mostra che una potenza di $\mathfrak{q}A_{\mathfrak{q}}$ è $0$. Allora una catena $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r = \mathfrak{m}$ ha $r \le 1$, poiché altrimenti $\mathfrak{p}_{r - 1}$ avrebbe altezza almeno $1$. Osserviamo che $x \notin \mathfrak{q}$, dato che $\mathfrak{m}$ è minimale sopra $(x)$.

*Un anello artiniano.* Ogni primo di $A$ è contenuto in $\mathfrak{m}$. Quindi l'unico primo che contiene $x$ è $\mathfrak{m}$, e $A/(x)$ è un anello noetheriano di dimensione $0$. Per il @thm:nart-akizuki è artiniano, e come anello locale ha lunghezza finita $\ell(A/(x))$ come $A$-modulo, per la @prop:nart-local-length.

*Potenze simboliche.* Sia $\mathfrak{q}^{(n)}$ la potenza simbolica della @def:pdec-symbolic-power. Queste potenze decrescono e ciascuna è $\mathfrak{q}$-primaria per la @prop:pdec-symbolic. Anche gli ideali $J_n = \mathfrak{q}^{(n)} + (x)$ decrescono. Ciascun $A/J_n$ è un quoziente di $A/(x)$, quindi per il @thm:flen-length-additive le lunghezze $\ell(A/J_n)$ crescono e sono limitate da $\ell(A/(x))$. Dunque $\ell(J_n/J_{n + 1}) = 0$ per $n$ sufficientemente grande. Fissiamo un $n$ così, in modo che $J_n = J_{n + 1}$.

Sia $a \in \mathfrak{q}^{(n)}$. Allora $a = b + cx$ con $b \in \mathfrak{q}^{(n + 1)}$ e $c \in A$. Quindi $cx = a - b$ appartiene a $\mathfrak{q}^{(n)}$. Questo ideale è $\mathfrak{q}$-primario e $x \notin \mathfrak{q}$, dunque $c \in \mathfrak{q}^{(n)}$. Quindi
$$ \mathfrak{q}^{(n)} = \mathfrak{q}^{(n + 1)} + x \mathfrak{q}^{(n)} . $$
Il modulo finitamente generato $M = \mathfrak{q}^{(n)}/\mathfrak{q}^{(n + 1)}$ soddisfa $M = xM \subseteq \mathfrak{m} M$. Per il lemma di Nakayama (@thm:jrad-nakayama), $M = 0$ e $\mathfrak{q}^{(n)} = \mathfrak{q}^{(n + 1)}$.

*Di nuovo in un anello locale.* Sia $\iota : A \to A_{\mathfrak{q}}$. Allora $\mathfrak{q}^{(n)} = \iota^{-1}(\mathfrak{q}^n A_{\mathfrak{q}})$, e per il @lem:lclz-ideals l'ideale $\mathfrak{q}^n A_{\mathfrak{q}}$ è l'estensione di $\mathfrak{q}^{(n)}$. Lo stesso vale per $n + 1$. Quindi, posto $\mathfrak{n} = \mathfrak{q} A_{\mathfrak{q}}$,
$$ \mathfrak{n}^n = \mathfrak{q}^{(n)} A_{\mathfrak{q}} = \mathfrak{q}^{(n + 1)} A_{\mathfrak{q}} = \mathfrak{n}^{n + 1} = \mathfrak{n} \cdot \mathfrak{n}^n . $$
Il lemma di Nakayama nell'anello locale $A_{\mathfrak{q}}$ dà $\mathfrak{n}^n = 0$. Un ideale nilpotente è contenuto in ogni primo, quindi $\mathfrak{n}$ è l'unico primo di $A_{\mathfrak{q}}$. Dunque $\operatorname{ht}(\mathfrak{q}) = \dim A_{\mathfrak{q}} = 0$.
:::

::: example ex:kpit-symbolic-stop (La dimostrazione su un esempio)
Sia $A = k[u, v]_{(u, v)}/(u^2 v)$, con l'elemento $u + v$ nel ruolo di $x$ e il primo $\mathfrak{q} = (u)$. Qui $A/(u + v) \cong k[u]_{(u)}/(u^3)$ ha lunghezza $3$, quindi $\mathfrak{m} = (u, v)$ è minimale sopra $(u + v)$. In $A_{\mathfrak{q}}$ l'elemento $v$ è invertibile, quindi lì $u^2 = 0$. Dunque $\mathfrak{q}^{(1)} = (u)$, e per $n \ge 2$ l'ideale $\mathfrak{q}^{(n)}$ è il nucleo di $A \to A_{\mathfrak{q}}$, che è $(u^2)$. Gli ideali $\mathfrak{q}^{(n)} + (u + v)$ sono $(u, v)$ per $n = 1$ e $(u^2, u + v)$ per $n \ge 2$, con quozienti di lunghezza $1, 2, 2, \dots$. L'ultimo passo dà $(\mathfrak{q}A_{\mathfrak{q}})^2 = 0$, quindi $\operatorname{ht}(\mathfrak{q}) = 0$.

Confrontiamo $k[u, v]_{(u, v)}$ con l'elemento $v$ e $\mathfrak{q} = (u)$. Lì $\mathfrak{q}^{(n)} + (v) = (u^n, v)$ decresce all'infinito. Il quoziente rispetto a $(v)$ ha lunghezza infinita, poiché $\mathfrak{m}$ non è minimale sopra $(v)$.
:::

In un dominio d'integrità il valore $1$ è raggiunto.

::: proposition prop:kpit-principal-prime (I primi principali hanno altezza uno)
Sia $A$ un dominio d'integrità noetheriano e $x \neq 0$ un elemento non invertibile. Ogni primo minimale sopra $(x)$ ha altezza $1$. In particolare, un primo principale non nullo di $A$ ha altezza $1$.
:::

::: lean prop:kpit-principal-prime
:::

La dimostrazione è l'@exr:kpit-principal-prime. Per un $f$ non costante in $A = k[x_1, \dots, x_n]$ su un campo, i primi minimali di $(f)$ sono gli ideali $(g)$, con $g$ fattore irriducibile di $f$. Quindi il @cor:nlst-polynomial-dimension dà già la conclusione in questo caso, e l'insieme degli zeri di $f$ è un'unione di ipersuperfici (@fig:kpit-hypersurface). Il teorema vale anche per gli anelli senza fattorizzazione unica.

::: figure fig:kpit-hypersurface {fig=a7-kpit-hypersurface width=0.6}
L'insieme degli zeri di $f = z(x^2 + y^2 - 1)$ in $\mathbb{R}^3$. Ha due componenti, il piano $z = 0$ e il cilindro $x^2 + y^2 = 1$, che si incontrano lungo una circonferenza. Entrambe sono superfici, e i primi minimali $(z)$ e $(x^2 + y^2 - 1)$ di $(f)$ hanno altezza $1$.
:::

::: example ex:kpit-quadric-cone (Un cono in quattro variabili)
Sia $A = k[x, y, z, w]/(xw - yz)$, un dominio di dimensione $3$ poiché $xw - yz$ è irriducibile. I primi di $A$ che contengono $x$ provengono dai primi di $k[x, y, z, w]$ che contengono $(x, yz)$. Quindi i primi minimali di $(x)$ in $A$ sono $(x, y)$ e $(x, z)$, ed entrambi hanno altezza $1$ per la @prop:kpit-principal-prime. In $k[x, y, z, w]$ gli stessi ideali hanno altezza $2$. La @sec:kpit-consequences mostra che non sono principali in $A$.
:::

::: check chk:kpit-principal
1. In $\mathbb{Z}$, trova i primi minimali sopra $(12)$ e le loro altezze.
2. Sia $A$ un anello noetheriano e $x \in A$ nilpotente. Quali primi sono minimali sopra $(x)$, e quali sono le loro altezze?
:::
