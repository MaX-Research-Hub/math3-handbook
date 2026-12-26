---
title: Che cosa si eredita da A4
source: content/A6-modules/01-modules-over-rings/04-lmod-carry-over.md
source_hash: "ab50fa76"
translator: agent
reviewed_by: ""
---

A4 ha costruito sottomoduli, quozienti, omomorfismi e somme dirette su un anello commutativo. Nella maggior parte delle dimostrazioni non si è mai usato $rs = sr$. Questa sezione le ripassa e segnala i due punti in cui la commutatività è stata usata.

## Le costruzioni che non cambiano

D'ora in poi un modulo è un modulo sinistro, salvo diversa indicazione. Le definizioni del Capitolo 8 di A4 valgono per i moduli sinistri su un anello qualsiasi, senza cambiare le parole.

- Un [[submodule|sottomodulo]] di $M$ è un sottogruppo $N$ tale che $rn \in N$ per ogni $r \in R$ e $n \in N$. Il criterio per i sottomoduli (@prop:modh-submodule-test) vale con la stessa dimostrazione. I sottomoduli di ${}_R R$ sono gli ideali sinistri.
- Il [[quotient-module|quoziente]] $M/N$ è un modulo con $r(m + N) = rm + N$. Questa definizione è ben posta perché $N$ è chiuso rispetto all'azione.
- Un [[module-homomorphism|omomorfismo]] $\varphi : M \to N$ è un'applicazione additiva tale che $\varphi(rm) = r\varphi(m)$. Il suo nucleo e la sua immagine sono sottomoduli.
- I tre teoremi di isomorfismo (@thm:modh-isomorphism-theorems) e la corrispondenza tra i sottomoduli di $M/N$ e i sottomoduli di $M$ che contengono $N$ valgono alla lettera.
- La [[module-direct-sum|somma diretta]] $M \oplus N$ ha $r(m, n) = (rm, rn)$, e valgono la somma diretta interna (@prop:modh-internal) e il criterio per gli addendi diretti tramite le proiezioni (@prop:modh-summand).
- Per un modulo destro o un bimodulo valgono enunciati analoghi con i prodotti scritti dall'altro lato.

Il sottomodulo generato da un sottoinsieme $S$ è l'insieme delle somme finite $r_1 s_1 + \dots + r_k s_k$ con $r_i \in R$ e $s_i \in S$. Notiamo il lato: i coefficienti stanno a sinistra. Per $S = \{m\}$ si ottiene il sottomodulo ciclico $Rm$, e l'applicazione $r \mapsto rm$ è un omomorfismo ${}_R R \to M$ su di esso, con nucleo l'ideale sinistro $\operatorname{Ann}(m) = \{r : rm = 0\}$. Quindi $Rm \cong R/\operatorname{Ann}(m)$, come in A4.

Quando $M$ è finito e l'anello è dato da pochi generatori che agiscono su $M$, il sottomodulo generato si può calcolare chiudendo un insieme rispetto alle somme e ai generatori. Facendo questo per un elemento dopo l'altro si elencano tutti i sottomoduli.

::: algorithm alg:lmod-submodules (Sottomoduli di un modulo finito) {lean="none: this library has only one step of the algorithm"}
Ingressi: un gruppo abeliano finito $M$ e le applicazioni $g_1, \dots, g_s$ di $M$ che generano l'azione dell'anello. Uscita: l'elenco dei sottomoduli di $M$.

1. Comincia l'elenco con il sottomodulo nullo.
2. Per ogni sottomodulo $N$ dell'elenco e ogni elemento $m \notin N$, calcola il sottomodulo generato da $N \cup \{m\}$: continua ad aggiungere le somme di due elementi e le immagini $g_i(n)$ finché non compare nulla di nuovo.
3. Aggiungi il sottomodulo generato all'elenco se è nuovo. Fermati quando un passaggio non aggiunge nulla.
:::

La funzione `Submodules` mantiene una coda dei sottomoduli trovati finora e un'applicazione `found` da ciascuno ai suoi elementi:

```go file=examples/A6/modules/modules.go region=submodules
for len(queue) > 0 {
    s := queue[0]
    queue = queue[1:]
    in := make([]bool, m.size)
    for _, x := range s {
        in[x] = true
    }
    for x := 0; x < m.size; x++ {
        if in[x] {
            continue
        }
        t := m.Span(append(append([]int(nil), s...), x))
        if k := key(t); found[k] == nil {
            found[k] = t
            queue = append(queue, t)
        }
    }
}
```

Ogni sottomodulo viene raggiunto, poiché è generato dai suoi elementi, aggiunti uno alla volta. I test del pacchetto trovano $6$ sottomoduli di $\mathbb{Z}/12$, $8$ di $\mathbb{Z}/4 \oplus \mathbb{Z}/2$ e $5$ di $\mathbb{F}_2^2$ senza azione. Trovano $2$ sottomoduli di $\mathbb{F}_2^2$ come modulo su $M_2(\mathbb{F}_2)$, dove solo $0$ e tutto lo spazio sono chiusi rispetto a tutte le matrici.

## La prima differenza: gli omomorfismi sono solo un gruppo

La @prop:modh-hom-module faceva di $\operatorname{Hom}_R(M, N)$ un $R$-modulo con $(r\varphi)(m) = r\varphi(m)$. Su un anello non commutativo questa applicazione non è un omomorfismo:
$$
(r\varphi)(sm) = rs\,\varphi(m), \qquad s\,(r\varphi)(m) = sr\,\varphi(m),
$$
e queste differiscono quando $rs \neq sr$. La somma di due omomorfismi è ancora un omomorfismo, quindi $\operatorname{Hom}_R(M, N)$ è un gruppo abeliano. In generale non è più di così.

Un bimodulo restituisce un po' di struttura. Se $M$ è un $(R, S)$-bimodulo, allora $\operatorname{Hom}_R(M, N)$ è un $S$-modulo sinistro con $(s\varphi)(m) = \varphi(ms)$. La verifica è breve:
$$
(s\varphi)(rm) = \varphi(rms) = r\varphi(ms) = r(s\varphi)(m),
$$
e $((st)\varphi)(m) = \varphi(mst) = (t\varphi)(ms) = (s(t\varphi))(m)$. Il lato cambia: l'azione destra su $M$ dà un'azione sinistra sulle applicazioni da $M$. Allo stesso modo, se $N$ è un $(R, T)$-bimodulo, allora $\operatorname{Hom}_R(M, N)$ è un $T$-modulo destro con $(\varphi t)(m) = \varphi(m)t$.

Per esempio, l'isomorfismo $\operatorname{Hom}_R(R, N) \to N$, $\varphi \mapsto \varphi(1)$, della @prop:modh-hom-from-r vale su un anello qualsiasi, ed è un isomorfismo di $R$-moduli sinistri quando $R$ agisce sulle applicazioni con $(s\varphi)(r) = \varphi(rs)$.

## La seconda differenza: la moltiplicazione per r non è un omomorfismo

Su un anello commutativo, ogni $r$ definisce un omomorfismo $\mu_r : M \to M$, $m \mapsto rm$. A4 lo ha usato spesso, per esempio per definire il sottogruppo di torsione e il modulo $M/rM$. Su un anello qualsiasi,
$$
\mu_r(sm) = rsm \quad\text{e}\quad s\mu_r(m) = srm,
$$
quindi $\mu_r$ è un omomorfismo di $R$-moduli sinistri quando $r$ commuta con tutti gli elementi di $R$, cioè quando $r$ appartiene al centro $Z(R)$. Per $r$ fuori dal centro, $rM$ non è necessariamente un sottomodulo.

::: example ex:lmod-rm (Un insieme rM che non è un sottomodulo)
Sia $R = M_2(k)$, $M = R$ e $r = e_{11} = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$. Allora $rM$ è l'insieme delle matrici con seconda riga nulla. Non è chiuso per moltiplicazione a sinistra, poiché $\begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} e_{11} = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$. È un ideale destro, come nella @sec:lmod-right. L'insieme $Mr$ è l'insieme delle matrici con seconda colonna nulla, ed è un ideale sinistro.
:::

La soluzione è usare gli ideali. Per un ideale bilatero $I$, l'insieme $IM$ delle somme finite $\sum a_i m_i$ con $a_i \in I$ è un sottomodulo, poiché $r a_i \in I$. Allora $M/IM$ è un modulo sull'anello $R/I$. È la forma in cui compare il lemma di Nakayama nel Capitolo 12.

::: check chk:lmod-carry-over
1. Sia $R = T_2(k)$ che agisce sulle colonne $k^2$. Trova $\operatorname{Ann}(e_1)$ e $\operatorname{Ann}(e_2)$.
2. Sia $M$ un $M_2(k)$-modulo sinistro. $\operatorname{Hom}_{M_2(k)}(M, M)$ è un modulo su $M_2(k)$ con $(r\varphi)(m) = r\varphi(m)$?
3. Quali elementi $r \in \mathbb{H}$ danno un omomorfismo $m \mapsto rm$ dell'$\mathbb{H}$-modulo sinistro $\mathbb{H}$?
:::
