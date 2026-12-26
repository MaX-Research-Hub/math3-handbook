---
title: Le rappresentazioni sono moduli
source: content/A8-representations-of-finite-groups/01-representations-modules/04-rgal-modules.md
source_hash: "78a7323d"
translator: agent
reviewed_by: ""
---

A6 ha mostrato che un modulo sull'algebra di gruppo $k[G]$ è uno spazio vettoriale con un'azione lineare di $G$ (@prop:lmod-group-action). Così ogni nozione della sezione precedente ha un nome nel linguaggio dei moduli, e i teoremi di A6 si applicano alle rappresentazioni.

::: theorem thm:rgal-modules (Rappresentazioni e moduli)
Sia $G$ un gruppo finito e $k$ un campo.

1. Una rappresentazione $(V, \rho)$ di $G$ su $k$ è la stessa cosa di un $k[G]$-modulo sinistro $V$, con $\bigl(\sum_g a_g g\bigr)v = \sum_g a_g \rho(g)v$.
2. Le applicazioni equivarianti $V \to W$ sono gli omomorfismi di $k[G]$-moduli, e rappresentazioni equivalenti sono moduli isomorfi.
3. Le sottorappresentazioni di $V$ sono i sottomoduli, e le rappresentazioni irriducibili sono i moduli semplici.
4. La rappresentazione regolare è il modulo $k[G]$ stesso.
:::

::: proof
Il punto 1 è la @prop:lmod-group-action. Per il punto 2, un omomorfismo di moduli $f$ soddisfa $f(av) = af(v)$ per $a \in k$, quindi è lineare, e $f(gv) = gf(v)$, quindi è un'applicazione equivariante. Viceversa, un'applicazione lineare $f$ con $f\rho(g) = \sigma(g)f$ soddisfa $f\bigl(\sum a_g \rho(g)v\bigr) = \sum a_g \sigma(g)f(v)$. Un isomorfismo di moduli è un omomorfismo biiettivo, che è un'equivalenza. Per il punto 3, un sottospazio è chiuso rispetto a tutto $k[G]$ esattamente quando è chiuso rispetto a ogni $\rho(g)$, poiché un elemento di $k[G]$ è una combinazione lineare dei $g$. Un modulo semplice è un modulo non nullo senza sottomoduli diversi da $0$ e da sé stesso, che è la definizione di rappresentazione irriducibile. Il punto 4 vale poiché $\rho_{\mathrm{reg}}(g)$ è la moltiplicazione a sinistra per $g$ in $k[G]$.
:::

::: lean thm:rgal-modules
:::

La @fig:rgal-dictionary mette i due linguaggi uno accanto all'altro. Anche le somme dirette corrispondono: $\rho \oplus \sigma$ agisce su $V \oplus W$ tramite matrici a blocchi diagonali, che è la somma diretta di moduli.

::: figure fig:rgal-dictionary {fig=a8-rgal-dictionary width=0.95}
Il dizionario del @thm:rgal-modules. La colonna sinistra elenca le parole per le rappresentazioni: rappresentazione, applicazione equivariante, equivalenza, sottorappresentazione, rappresentazione irriducibile, somma diretta, rappresentazione regolare. La colonna destra elenca le parole per i $k[G]$-moduli: modulo, omomorfismo, isomorfismo, sottomodulo, modulo semplice, somma diretta, il modulo $k[G]$.
:::

## Lemma di Schur

A6 ha dimostrato il lemma di Schur per i moduli (@thm:ssm-schur). Per il dizionario, esso afferma che un'applicazione equivariante tra due rappresentazioni irriducibili è $0$ oppure un'equivalenza. Su $\mathbb{C}$ esso afferma di più (@prop:ssm-schur-closed): se $V$ è irriducibile, allora ogni applicazione equivariante $f: V \to V$ è uno scalare $\lambda I$. Ecco la dimostrazione breve. L'applicazione $f$ ha un autovalore $\lambda$, poiché $\mathbb{C}$ è algebricamente chiuso. Allora $f - \lambda I$ è un'applicazione equivariante con nucleo non nullo, che è una sottorappresentazione, quindi il nucleo è $V$ e $f = \lambda I$.

::: theorem thm:rgal-abelian-degree-one (Gruppi abeliani)
Sia $G$ un gruppo abeliano finito. Ogni rappresentazione irriducibile di $G$ su $\mathbb{C}$ ha grado $1$.
:::

::: proof
Sia $V$ irriducibile e $h \in G$. Poiché $hg = gh$ per ogni $g$, l'applicazione $\rho(h)$ soddisfa $\rho(h)\rho(g) = \rho(g)\rho(h)$, quindi è un'applicazione equivariante $V \to V$. Per il lemma di Schur, $\rho(h)$ è uno scalare. Quindi ogni sottospazio di $V$ è una sottorappresentazione, e poiché $V$ è irriducibile, $\dim V = 1$.
:::

::: lean thm:rgal-abelian-degree-one
:::

Lo stesso ragionamento applicato al centro $Z(G)$ dà un fatto valido per ogni gruppo.

::: corollary cor:rgal-center-scalar (Il centro agisce per scalari)
Sia $V$ una rappresentazione irriducibile di $G$ su $\mathbb{C}$. Ogni elemento $z$ del centro $Z(G)$ agisce su $V$ come uno scalare.
:::

::: proof
Poiché $z$ commuta con ogni $g$, l'applicazione $\rho(z)$ è un'applicazione equivariante $V \to V$, e il lemma di Schur la rende uno scalare.
:::

::: lean cor:rgal-center-scalar
:::

In $Q_8$ l'elemento $-1$ è centrale, e agisce come $-I$ nella rappresentazione di grado $2$. In $D_4$ l'elemento $r^2$ è centrale, e agisce come $-I$ sul quadrato. Entrambe le rappresentazioni sono irriducibili su $\mathbb{C}$ (@exr:rgal-q8-check e la @sec:rgal-small).

Il campo conta. La rotazione di $120^\circ$ dà una rappresentazione di $C_3$ su $\mathbb{R}^2$. È irriducibile su $\mathbb{R}$, poiché la rotazione non ha autovettori reali, ed ha grado $2$. La rotazione commuta con tutto il gruppo, ma non è uno scalare. Su $\mathbb{R}$ non c'è alcun autovalore per iniziare la dimostrazione del lemma di Schur. Su $\mathbb{C}$ il piano si spezza in due rette, su cui il generatore agisce per $\omega$ e per $\omega^2$.

::: check chk:rgal-modules
1. Sia $V$ un $k[G]$-modulo. Dimostra che $v \mapsto (\sum_g g)v$ è un'applicazione equivariante $V \to V$.
2. $Z(S_3)$ agisce per scalari sul piano del triangolo? Che cos'è $Z(S_3)$?
3. Trova una base di $\mathbb{C}^2$ in cui la rotazione di $90^\circ$ sia diagonale.
:::
