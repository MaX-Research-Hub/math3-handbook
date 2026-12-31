---
title: Limiti
source: content/G13-schemes/06-separated-and-proper/01-vlc-opening.md
source_hash: "e9623d3f"
translator: agent
reviewed_by: ""
---

## Un punto mobile è un morfismo

Sia $k$ un campo. Un punto che si muove sulla retta affine è una funzione del tempo $t$, per esempio $t \mapsto t^2$ oppure $t \mapsto 1/t$. Ci interessano solo i tempi vicini a $0$. Quindi prendiamo funzioni che sono quozienti di polinomi e ammettiamo un polo in $0$. Sono gli elementi del campo $K = k(t)$. Le funzioni senza polo in $0$ formano l'anello $R = k[t]_{(t)}$. È un [[discrete-valuation-ring|anello di valutazione discreta]] con campo delle frazioni $K$.

Un punto mobile con coordinata $\varphi \in K$ è l'omomorfismo $k[x] \to K$, $x \mapsto \varphi$. Nel linguaggio degli schemi è un morfismo $a : \operatorname{Spec} K \to \mathbb{A}^1_k$. Lo schema $\operatorname{Spec} R$ ha due punti. Il punto generico porta $\operatorname{Spec} K$, e il punto chiuso è il tempo $t = 0$. Quindi $\operatorname{Spec} R$ è $\operatorname{Spec} K$ insieme al tempo $0$.

Questo dà una formulazione esatta della domanda. Sia $X$ uno schema su $k$ e $a : \operatorname{Spec} K \to X$ un morfismo su $k$. Esiste un morfismo su $k$, $c : \operatorname{Spec} R \to X$, la cui composizione con $\operatorname{Spec} K \to \operatorname{Spec} R$ sia $a$? Se esiste, chiamiamo immagine del punto chiuso un *limite* di $a$. Nessuna distanza compare in questa definizione. L'unica informazione su «vicino a $0$» è l'anello $R$, che sa quali funzioni hanno un polo.

## Due, nessuno e uno

::: example ex:vlc-three-schemes (Un moto in quattro schemi)
Sia $a$ il punto con coordinata $t$.

1. *La retta affine.* Un morfismo $\operatorname{Spec} R \to \mathbb{A}^1_k$ è un elemento di $R$. Poiché $t \in R$, esiste un'estensione $c$, e il suo valore in $t = 0$ è l'origine. Il punto con coordinata $1/t$ non ha limite in $\mathbb{A}^1_k$, perché $1/t \notin R$.
2. *La retta senza origine.* È $\operatorname{Spec} k[x, x^{-1}]$. Un morfismo da $\operatorname{Spec} R$ è un'unità di $R$. L'elemento $t$ non è un'unità, quindi $a$ non ha limite.
3. *La retta con due origini.* Ha due pezzi $U_1$ e $U_2$, entrambi isomorfi alla retta affine (@ex:schm-two-origins). Un morfismo $c$ dallo spettro di un anello locale ha la sua immagine in un pezzo affine (@eq:schm-local-in-affine). In ogni pezzo c'è un'estensione di $a$, per la parte 1. In $U_1$ il limite è la prima origine $o_1$, e in $U_2$ è la seconda origine $o_2$. Quindi $a$ ha due limiti.
4. *La retta proiettiva.* Per il @thm:schm-local-points un morfismo $\operatorname{Spec} R \to \mathbb{P}^1$ è una coppia $(b_0, b_1)$ di elementi di $R$, uno dei quali un'unità, a meno di unità di $R$. I moti $(1 : t)$ e $(1 : 1/t)$ sono entrambi dati da queste coppie, poiché $(1 : 1/t) = (t : 1)$. In $t = 0$ si leggono i limiti $(1 : 0)$ e $(0 : 1)$.
:::

Nel punto 4 il limite è unico. Siano $(b_0, b_1)$ e $(\lambda b_0, \lambda b_1)$ due queste coppie per lo stesso punto, con $\lambda \in K^\times$. Nella prima coppia un $b_i$ è un'unità, quindi $\lambda = \lambda b_i/b_i$ appartiene a $R$. Per simmetria $1/\lambda$ appartiene a $R$. Quindi $\lambda$ è un'unità di $R$, e le due coppie hanno lo stesso valore in $t = 0$.

::: pitfall pit:vlc-limit-topology
Un limite in questo senso non è un limite nella topologia di Zariski. Nella topologia di Zariski di $\mathbb{A}^1_{\mathbb{C}}$ la successione $1, 2, 3, \dots$ converge a ogni punto. La parola limite qui riguarda un morfismo da $\operatorname{Spec} K$ e un anello $R$, non una successione di punti.
:::

## La stessa domanda per i numeri

Sostituisci $k[t]_{(t)}$ con $\mathbb{Z}_{(p)}$ per un numero primo $p$. Questo è l'anello delle frazioni senza $p$ al denominatore. Il suo campo delle frazioni è $\mathbb{Q}$, e il suo campo residuo è $\mathbb{F}_p$. Un punto razionale $\operatorname{Spec}\mathbb{Q} \to \mathbb{A}^1_{\mathbb{Z}}$ è un numero razionale. «Il valore al tempo $0$» è ora il suo resto modulo $p$.

Il numero $3/5$ ha un resto modulo $2$, $3$ e $7$, e nessuno modulo $5$. Sulla retta proiettiva è il punto $(5 : 3)$. Modulo $5$ questo è $(0 : 1)$, il punto all'infinito. Hai visto questo percorso attraverso tutti i primi nella prima figura del Capitolo 3 (@fig:schm-opening). Alla fine della @sec:schm-projective-points il percorso di un punto di $\mathbb{P}^n$ attraversava tutto $\operatorname{Spec}\mathbb{Z}$. Questa è la proprietà che studiamo ora.

## Due domande

Per un morfismo $X \to S$ e un anello come $R$ ci sono due domande.

- Un punto mobile ha *al più un* limite? La risposta è no quando alcuni punti di $X$ sono doppi. Questo porta ai morfismi separati (dalla @sec:vlc-separated alla @sec:vlc-valuative-separated).
- Un punto mobile ha *almeno un* limite? La risposta è no quando mancano punti di $X$. Questo porta ai morfismi propri (dalla @sec:vlc-proper alla @sec:vlc-curves).

Gli anelli di valutazione discreta non bastano per tutti gli schemi. In generale servono gli anelli $R$ con campo delle frazioni $K$ tali che per ogni $\varphi \in K^\times$ uno tra $\varphi$ e $1/\varphi$ appartenga a $R$. Sono gli [[valuation-ring|anelli di valutazione]] (@def:dede-valuation-ring). Per essi ogni $\varphi$ ha un valore nel punto chiuso, oppure $1/\varphi$ ha valore $0$ lì.

::: check chk:vlc-opening
1. Quali tra i moti $t^2 + 1$, $(t + 1)/t$ e $t/(t + t^2)$ su $\mathbb{A}^1_k$ hanno un limite? Trovalo.
2. Sia $X$ il piano senza origine. Il moto $(t, t^2)$ ha un limite in $X$? E il moto $(t, 1 + t)$?
3. Incolla due copie di $\mathbb{A}^1_k$ lungo $\mathbb{A}^1_k \setminus \{0\}$ mediante $u = 1/t$. Quale schema ottieni? Perché il moto $t$ ha lì un solo limite, benché la retta con due origini abbia gli stessi pezzi?
4. Per quali primi $p$ il numero $7/12$ ha un limite in $\mathbb{A}^1_{\mathbb{Z}}$? Trova il limite per $p = 5$.
:::
