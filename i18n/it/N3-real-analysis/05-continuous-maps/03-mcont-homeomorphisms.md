---
title: Omeomorfismi
source: content/N3-real-analysis/05-continuous-maps/03-mcont-homeomorphisms.md
source_hash: "104043b6"
translator: agent
reviewed_by: ""
---

Un'isometria conserva tutte le distanze, e quindi conserva tutto ciò che la metrica definisce. Un modo più debole di considerare uguali due spazi conserva soltanto gli insiemi aperti. Allora i due spazi hanno le stesse successioni convergenti e le stesse applicazioni continue, ma le distanze possono cambiare.

::: definition def:mcont-homeomorphism (Omeomorfismo)
Un **omeomorfismo** da $X$ a $Y$ è una biiezione $f \colon X \to Y$ tale che $f$ e la sua inversa $f^{-1} \colon Y \to X$ sono entrambe continue. Due spazi metrici sono omeomorfi quando esiste un omeomorfismo da uno all'altro.
:::

::: lean def:mcont-homeomorphism
:::

Per il @thm:mcont-open-preimage, una biiezione $f$ è un omeomorfismo esattamente quando per ogni $U \subseteq X$ l'insieme $U$ è aperto in $X$ esattamente quando $f(U)$ è aperto in $Y$. Infatti $f(U)$ è la controimmagine di $U$ tramite $f^{-1}$. Quindi un omeomorfismo mette in corrispondenza gli insiemi aperti di $X$ con quelli di $Y$. L'inversa di un omeomorfismo e la composizione di due omeomorfismi sono omeomorfismi, per la @prop:mcont-composition.

Ogni isometria da $X$ su $Y$ è un omeomorfismo. Due metriche $d$ e $d'$ su un insieme sono equivalenti esattamente quando l'applicazione identità da $(X, d)$ a $(X, d')$ è un omeomorfismo, per il @cor:mcont-equivalent-metrics.

::: example ex:mcont-line-homeomorphism (Un intervallo e la retta)
Due intervalli aperti qualsiasi $(a, b)$ e $(c, d)$ sono omeomorfi, tramite l'applicazione affine $x \mapsto c + (d - c)(x - a)/(b - a)$. L'intervallo limitato $(-1, 1)$ e la retta $\mathbb{R}$ sono anch'essi omeomorfi. L'applicazione
$$ h(x) = \frac{x}{1 - |x|} , \qquad x \in (-1, 1) , $$
è continua e crescente. Tende a $+\infty$ in $1$ e a $-\infty$ in $-1$, quindi manda $(-1, 1)$ su $\mathbb{R}$, come mostra la @fig:mcont-line-homeomorphism. La sua inversa è $y \mapsto y/(1 + |y|)$, che è di nuovo continua. Quindi $h$ è un omeomorfismo.
:::

::: figure fig:mcont-line-homeomorphism {fig=n3-mcont-line-homeomorphism width=0.55}
Il grafico di $h(x) = x/(1 - |x|)$ su $(-1, 1)$. La funzione è continua e crescente, e assume ogni valore reale una sola volta. La sua inversa $y \mapsto y/(1 + |y|)$ è continua, quindi $h$ è un omeomorfismo da $(-1, 1)$ su $\mathbb{R}$.
:::

L'esempio mostra che un omeomorfismo può cambiare molto. L'intervallo $(-1, 1)$ è limitato, mentre $\mathbb{R}$ non lo è. La retta $\mathbb{R}$ è completa, e $(-1, 1)$ non lo è: la successione $1 - 1/n$ è una successione di Cauchy in $(-1, 1)$ priva di limite in questo intervallo, e la sua immagine tramite $h$ è $n - 1$, che non è una successione di Cauchy.

Per una funzione reale su un intervallo, N1 ha dimostrato che una biiezione continua definita su un intervallo ha inversa continua (@thm:continuous-inverse). Negli spazi metrici questo non vale.

::: example ex:mcont-circle-bijection (Una biiezione continua che non è un omeomorfismo)
Sia $S$ la circonferenza unitaria di $\mathbb{R}^2$, e sia $f(t) = (\cos t, \sin t)$ per $t \in [0, 2\pi)$. L'applicazione $f$ è continua, ed è una biiezione da $[0, 2\pi)$ su $S$. La sua inversa non è continua nel punto $(1, 0) = f(0)$. I punti $t_n = 2\pi - 1/n$ soddisfano $f(t_n) \to f(0)$, come mostra la @fig:mcont-circle-bijection, mentre $t_n \to 2\pi$ e non a $0$.
:::

::: figure fig:mcont-circle-bijection {fig=n3-mcont-circle-bijection width=0.95}
L'applicazione $f(t) = (\cos t, \sin t)$ avvolge l'intervallo $[0, 2\pi)$ una volta attorno alla circonferenza $S$. I punti $t_n$ vicini a $2\pi$ hanno immagini vicine a $f(0)$, mentre restano lontani da $0$. Quindi l'applicazione inversa da $S$ a $[0, 2\pi)$ non è continua in $f(0)$.
:::

## Proprietà topologiche

Una proprietà determinata dagli insiemi aperti si trasferisce da uno spazio a ogni spazio ad esso omeomorfo. Queste proprietà hanno un nome.

::: definition def:mcont-topological-property (Proprietà topologica)
Una proprietà degli spazi metrici è una **proprietà topologica** quando ogni spazio metrico omeomorfo a uno spazio che ha la proprietà la ha anch'esso.
:::

::: lean def:mcont-topological-property
:::

Essere limitato ed essere completo non sono proprietà topologiche, per l'@ex:mcont-line-homeomorphism. Nemmeno essere totalmente limitato lo è, poiché $(-1, 1)$ è totalmente limitato e $\mathbb{R}$ non lo è. La proposizione seguente elenca proprietà che sono topologiche.

::: proposition prop:mcont-topological (Proprietà conservate dagli omeomorfismi)
Sia $f \colon X \to Y$ un omeomorfismo. Allora:

1. una successione $x_n$ converge a $x$ in $X$ esattamente quando $f(x_n)$ converge a $f(x)$ in $Y$;
2. un insieme $A$ è aperto, o chiuso, o denso in $X$ esattamente quando $f(A)$ è aperto, o chiuso, o denso in $Y$, e $f$ applicazione la chiusura di $A$ sulla chiusura di $f(A)$;
3. un punto $x$ è isolato in $X$ esattamente quando $f(x)$ è isolato in $Y$;
4. $X$ è separabile esattamente quando $Y$ è separabile;
5. $X$ è compatto esattamente quando $Y$ è compatto.
:::

::: proof
1. Un verso è la @prop:mcont-sequential per $f$, e l'altro è la @prop:mcont-sequential per $f^{-1}$.
2. Per gli insiemi aperti, si veda l'osservazione dopo la @def:mcont-homeomorphism, e gli insiemi chiusi sono i complementari degli aperti. La chiusura di $A$ è l'insieme dei limiti delle successioni di $A$ (@thm:mtop-closure-limits), quindi il punto 1 dà $f(\overline{A}) = \overline{f(A)}$. Un insieme è denso quando la sua chiusura è tutto lo spazio, e $f$ è suriettiva.
3. Un punto $x$ è isolato quando $\{ x \}$ è aperto.
4. Un insieme denso numerabile di $X$ viene mandato in un insieme denso numerabile di $Y$, per il punto 2, e $f^{-1}$ fa lo stesso nel verso opposto.
5. Uno spazio è compatto esattamente quando è sequenzialmente compatto (@thm:cpt-sequential-equivalence). Sia $X$ sequenzialmente compatto, e sia $(y_n)$ una successione di $Y$. Una sottosuccessione di $(f^{-1}(y_n))$ converge, e per il punto 1 anche la stessa sottosuccessione di $(y_n)$ converge. L'altro verso segue nello stesso modo con $f^{-1}$.
:::

::: lean prop:mcont-topological
:::

Quindi $[0, 1]$ e $(0, 1)$ non sono omeomorfi, poiché uno è compatto e l'altro no. La circonferenza $S$ e $[0, 2\pi)$ non sono omeomorfi per lo stesso motivo, e nessun'altra applicazione può riparare l'@ex:mcont-circle-bijection. Altre coppie richiedono altre proprietà. Gli intervalli $[0, 1)$ e $(0, 1)$ sono entrambi separabili, non compatti e privi di punti isolati. Non sono omeomorfi: togliendo il punto $0$ da $[0, 1)$ si ottiene un intervallo, mentre togliendo un punto qualsiasi da $(0, 1)$ si ottengono due pezzi. Il Capitolo 6 precisa la nozione di pezzo, e l'@exr:mcont-circle-interval usa questa idea con il teorema dei valori intermedi.

::: check chk:mcont-homeomorphisms
1. Trova un omeomorfismo da $(0, 1)$ su $(1, \infty)$ e uno da $\mathbb{R}$ su $(0, \infty)$.
2. Dimostra che l'applicazione $x \mapsto x^3$ è un omeomorfismo di $\mathbb{R}$. Deduci che $d(x, y) = |x^3 - y^3|$ è una metrica su $\mathbb{R}$ equivalente a $|x - y|$.
3. Dimostra che essere finito ed essere numerabile sono proprietà topologiche. La proprietà secondo cui ogni palla è un insieme finito è una proprietà topologica?
:::
