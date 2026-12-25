---
title: Dove abitano gli insiemi
source: content/F3-set-theory/10-cumulative-hierarchy/04-cum-where.md
source_hash: "9b009107"
translator: agent
reviewed_by: ""
---

Ogni insieme ha un rango, quindi ogni oggetto matematico, codificato come insieme, abita a un certo stadio. Gli oggetti della matematica quotidiana abitano a stadi bassi. Per trovarli usiamo due fatti. Un insieme di insiemi finiti di rango minore di $n$ è un insieme di rango al più $n$, e una coppia ha un rango che supera di due il maggiore dei ranghi delle sue coordinate.

*Il rango di una coppia.* Siano $a$ e $b$ insiemi con $\rho = \max(\operatorname{rank}(a), \operatorname{rank}(b))$. La coppia di Kuratowski $(a, b) = \{\{a\}, \{a, b\}\}$ della @def:zrel-kuratowski-pair ha rango $\rho + 2$. Per la @prop:cum-rank-properties, punto 3, l'insieme $\{a, b\}$ ha rango $\rho + 1$, l'insieme $\{a\}$ ha rango al più $\rho + 1$, e la coppia ha rango $\rho + 2$.

*I numeri naturali.* Ogni $n \in \omega$ ha rango $n$, per la @prop:cum-rank-properties, punto 4. Quindi $V_\omega$ contiene ogni numero naturale, e $\omega \subseteq V_\omega$. L'insieme $\omega$ ha rango $\omega$, e $\omega \in V_{\omega + 1}$.

*Gli interi.* La Sezione 2.7 ha costruito $\mathbb{Z}$ come quoziente di $\omega \times \omega$. Una coppia di numeri naturali ha rango finito. Un intero è una classe di coppie $(m, n)$ con differenza fissa $m - n$, un insieme infinito di coppie di rango finito non limitato. Quindi ogni intero ha rango $\omega$, e $\mathbb{Z}$ ha rango $\omega + 1$.

*I razionali e i reali.* Una coppia di interi ha rango $\omega + 2$, quindi un numero razionale, una classe di coppie di questo tipo, ha rango $\omega + 3$, e $\mathbb{Q}$ ha rango $\omega + 4$. Un numero reale è un taglio, un insieme di razionali, quindi ha rango $\omega + 4$, e $\mathbb{R}$ ha rango $\omega + 5$. Allora $\mathbb{R} \in V_{\omega + 6}$, e $\mathcal{P}(\mathbb{R})$ ha rango $\omega + 6$. Una funzione da $\mathbb{R}$ a $\mathbb{R}$ è un insieme di coppie di reali, quindi ha rango $\omega + 7$.

I numeri esatti dipendono dal codice, e un altro codice dà altri numeri piccoli. La @fig:cum-where colloca questi insiemi nella gerarchia. La maggior parte dell'analisi e dell'algebra abita sotto lo stadio $V_{\omega + \omega}$.

::: figure fig:cum-where {fig=f3-cum-where width=0.75}
Dove abitano alcuni insiemi della matematica. I numeri naturali sono in $V_\omega$. L'insieme $\omega$ compare per la prima volta in $V_{\omega + 1}$, l'insieme $\mathbb{R}$ in $V_{\omega + 6}$, e $\mathcal{P}(\mathbb{R})$ in $V_{\omega + 7}$. Stanno tutti sotto lo stadio $V_{\omega + \omega}$.
:::

Quanta parte di ZFC vale in uno stadio? Una formula $\varphi$ è *vera in* una classe $M$(si scrive $\varphi^M$) quando è vera con ogni quantificatore $\exists y$ e $\forall y$ letto come $\exists y \in M$ e $\forall y \in M$. Una classe $M$ è un *modello* di una lista di assiomi quando ogni assioma è vero in $M$. Gli assiomi di Zermelo del 1908 sono gli assiomi di ZFC senza rimpiazzamento; noi aggiungiamo la fondazione, come fece Zermelo nel 1930.

::: proposition prop:cum-zermelo-model (Un modello degli assiomi di Zermelo)
Sia $\lambda > \omega$ un ordinale limite. Allora $V_\lambda$ è un modello di tutti gli assiomi di ZFC tranne il rimpiazzamento. Lo stadio $V_{\omega + \omega}$ non è un modello del rimpiazzamento.
:::

::: proof
Esaminiamo gli assiomi. L'estensionalità e la fondazione sono vere in ogni insieme transitivo: due elementi di $V_\lambda$ con gli stessi elementi in $V_\lambda$ hanno gli stessi elementi, poiché $V_\lambda$ è transitivo.

Separazione: se $x \in V_\lambda$ e $y \subseteq x$, allora $\operatorname{rank}(y) \le \operatorname{rank}(x) < \lambda$, quindi $y \in V_\lambda$. Coppia, unione e insieme delle parti: per la @prop:cum-rank-properties, gli insiemi $\{x, y\}$, $\bigcup x$ e $\mathcal{P}(x)$ hanno rango al più $\max(\operatorname{rank}(x), \operatorname{rank}(y)) + 1$, $\operatorname{rank}(x)$ e $\operatorname{rank}(x) + 1$. Ciascuno è minore di $\lambda$, poiché $\lambda$ è un limite. Infinito: $\omega \in V_{\omega + 1} \subseteq V_\lambda$. Scelta: una funzione di scelta su $x \in V_\lambda$ è un insieme di coppie di elementi di $x$ ed elementi dei loro elementi. Quindi il suo rango è al più $\operatorname{rank}(x) + 2$, ed appartiene a $V_\lambda$.

Per il rimpiazzamento, sia $\lambda = \omega + \omega$. Ogni ordinale $\omega + n$ sta in $V_{\omega + \omega}$, per la @prop:cum-rank-properties, punto 4. L'applicazione $n \mapsto \omega + n$ è definita da una formula i cui quantificatori variano su $V_{\omega + \omega}$. La sua immagine è $\{\omega + n : n \in \omega\}$, che ha rango $\omega + \omega$, quindi non sta in $V_{\omega + \omega}$.
:::

In ZFC, il rimpiazzamento dimostra che $\{\omega + n : n \in \omega\}$ è un insieme, e quindi che $\omega + \omega$ esiste. Gli assiomi di Zermelo non lo dimostrano. Senza rimpiazzamento non esiste l'ordinale di von Neumann $\omega + \omega$, e quindi neppure lo stadio $V_{\omega + \omega}$.

::: check chk:cum-where
1. Qual è il rango della coppia $(\omega, 3)$?
2. $\mathbb{R} \times \mathbb{R}$ sta in $V_{\omega + 7}$?
3. $V_{\omega + 2}$ è un modello dell'assioma dell'insieme delle parti? Quale parte della dimostrazione della @prop:cum-zermelo-model non funziona?
:::
