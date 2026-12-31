---
title: Complessi cubici speciali
source: content/G17-geometric-group-theory/11-cube-complexes/05-spcc-special.md
source_hash: "0a588374"
translator: agent
reviewed_by: ""
---

In $S_\Gamma$ gli iperpiani e le lettere sono la stessa cosa. Per quali altri complessi cubici possiamo usare gli iperpiani come lettere? Haglund e Wise hanno trovato che quattro configurazioni non devono comparire (@fig:spcc-pathologies).

::: figure fig:spcc-pathologies {fig=g17-spcc-pathologies width=1.0}
Le quattro configurazioni vietate. In (a) e (b) i lati con la stessa freccia sono incollati. (a) Un iperpiano si auto-incrocia. (b) Un iperpiano non è bilatero. (c) Un iperpiano oscula se stesso direttamente: due lati paralleli partono dallo stesso vertice, il punto nero. Le frecce indicano i lati paralleli. (d) Due iperpiani si incrociano in un quadrato, e nel punto nero si osculano: lì hanno lati che non appartengono a nessun quadrato comune. La striscia in (c) ha anche il difetto (d).
:::

::: definition def:spcc-special (Complesso cubico speciale)
Un complesso cubico a curvatura non positiva $X$ è un **complesso cubico speciale** se ha queste proprietà.

1. Nessun iperpiano si auto-incrocia.
2. Ogni iperpiano è bilatero.
3. Nessun iperpiano oscula se stesso direttamente: due lati paralleli orientati distinti non partono mai dallo stesso vertice.
4. Non ci sono due iperpiani che si incrociano e si osculano. Se $H$ e $K$ si incrociano, siano $e$, $f$ lati orientati duali a $H$ e $K$ che partono dallo stesso vertice $x$. Allora $e$ e $f$ sono uniti nel link di $x$. Quindi sono lati di un quadrato con un vertice in $x$.
:::

Questa è la [@haglundwise2008, Definition 3.2], dove il nome è A-speciale. Un lato duale a $H$ può finire dove inizia un lato parallelo. Questa è un'auto-osculazione *indiretta*, ed è ammessa.

::: example ex:spcc-special-salvetti (Il complesso di Salvetti è speciale)
In un quadrato di $S_\Gamma$ i lati opposti sono lo stesso laccio con la stessa direzione. Quindi il laccio orientato $v$ è parallelo solo a se stesso, e c'è un iperpiano per ogni $v \in V$. Il quadrato di un lato $uv$ ha i lati $u$ e $v$ con $u \neq v$, e questo dà 1. Inoltre $v$ non è parallelo a $\bar v$, e questo dà 2, e 3 vale perché $v$ non ha altri lati paralleli. Se gli iperpiani di $u$ e $v$ si incrociano, allora $uv$ è un lato di $\Gamma$. Tutte e quattro le coppie $u^{\pm}, v^{\pm}$ sono angoli del suo quadrato, e questo dà 4. Il laccio $v$ finisce anche dove inizia, quindi ci sono auto-osculazioni indirette.
:::

La bottiglia di Klein con la parola $a\,a\,b\,b$ non è speciale, per l'@ex:spcc-klein.

## Isometrie locali

Un'*applicazione cubica* $\varphi \colon Y \to X$ manda ogni cubo di $Y$ su un cubo di $X$ della stessa dimensione con un'isometria. Manda i lati orientati in un vertice $y$ in lati orientati in $\varphi(y)$.

::: definition def:spcc-local-isometry (Isometria locale)
Siano $X$ e $Y$ complessi cubici a curvatura non positiva. Un'applicazione cubica $\varphi \colon Y \to X$ è un'**isometria locale di complessi cubici** se per ogni vertice $y$ di $Y$

1. lati orientati distinti che partono da $y$ hanno immagini distinte;
2. se $e$ e $f$ partono da $y$ e le loro immagini sono unite nel link di $\varphi(y)$, allora $e$ e $f$ sono uniti nel link di $y$.
:::

Quindi il link di $y$ è mandato iniettivamente su un sottocomplesso completo del link di $\varphi(y)$. Il nome deriva dal fatto che un'applicazione di questo tipo conserva le distanze piccole. Noi usiamo solo le due proprietà. I rivestimenti sono isometrie locali, e lo è anche l'inclusione $S_\Delta \to S_\Gamma$ per un sottografo completo.

Quando l'arrivo è $S_\Gamma$, un'applicazione cubica è un'etichettatura. Ogni lato orientato di $Y$ riceve una lettera, e $\bar e$ riceve la lettera inversa. I lati opposti di un quadrato hanno la stessa lettera, e lati consecutivi hanno lettere unite. Viceversa un'etichettatura così dà un'applicazione: le direzioni di un $n$-cubo hanno $n$ lettere a due a due unite, quindi il cubo ha un'immagine. Allora le due proprietà dicono:

- da ogni vertice parte al più un lato con una data lettera;
- due lati che partono da un vertice con lettere unite sono lati di un quadrato.

::: theorem thm:spcc-special (Haglund e Wise)
Sia $X$ un complesso cubico a curvatura non positiva con un numero finito di iperpiani. Sia $\Gamma$ il grafo i cui vertici sono gli iperpiani di $X$, e in cui due iperpiani sono uniti esattamente quando si incrociano.

1. Se $X$ è speciale, esiste un'isometria locale $X \to S_\Gamma$.
2. Se esiste un'isometria locale da $X$ a $S_{\Gamma'}$ per qualche grafo finito $\Gamma'$, allora $X$ è speciale.
:::

::: proof
1\. Per la proprietà 2 della @def:spcc-special i lati orientati duali a un iperpiano $H$ formano due classi di lati paralleli, e l'inverso cambia classe. Scegli una classe per ogni $H$. I suoi lati ricevono la lettera $H$, e i loro inversi ricevono la lettera $H^{-1}$. I lati opposti di un quadrato hanno la stessa lettera. Lati consecutivi di un quadrato sono duali a iperpiani che si incrociano. Questi sono distinti per la proprietà 1, quindi sono uniti in $\Gamma$. Questo dà un'applicazione cubica $\varphi \colon X \to S_\Gamma$.

Se due lati con la stessa lettera partono da $x$, sono paralleli, quindi sono uguali per la proprietà 3. Se due lati con lettere unite partono da $x$, i loro iperpiani si incrociano, quindi sono lati di un quadrato per la proprietà 4. Quindi $\varphi$ è un'isometria locale.

2\. Prendi le lettere da $S_{\Gamma'}$. Lati paralleli hanno la stessa lettera. Lati consecutivi di un quadrato hanno lettere unite, che appartengono a vertici distinti di $\Gamma'$. Quindi non sono duali allo stesso iperpiano, e questa è la proprietà 1. Una lettera è diversa dalla sua inversa, e questo dà la proprietà 2. Due lati distinti che partono da un vertice hanno lettere distinte, e questo dà la proprietà 3. Se $H$ e $K$ si incrociano, le loro lettere sono unite, poiché questo vale nel quadrato in cui si incrociano. Quindi due lati duali a $H$ e $K$ che partono da un vertice sono lati di un quadrato, e questa è la proprietà 4.
:::

Ora confrontiamo i gruppi. Un laccio in $X$ si può deformare in un cammino di lati, e le lettere lungo questo cammino danno la sua immagine in $A_\Gamma$.

::: lemma lem:spcc-lift (Le mosse sulle parole si sollevano)
Sia $\varphi \colon X \to S_\Gamma$ un'isometria locale, e sia $p$ un cammino di lati in $X$ con la parola $w$. Se $w'$ si ottiene da $w$ con uno scambio o una cancellazione, esiste un cammino di lati con la parola $w'$ e gli stessi estremi che è omotopo a $p$.
:::

::: proof
Il cammino $p$ percorra $e$ e poi $f$, con le lettere $x$ e $y$, e sia $q$ il vertice tra i due lati. I lati $\bar e$ e $f$ partono da $q$ con le lettere $x^{-1}$ e $y$.

Siano $x$ e $y$ unite. Allora $\bar e$ e $f$ sono lati di un quadrato. Sostituisci $e, f$ con gli altri due lati del quadrato. I lati opposti hanno le stesse lettere, quindi la nuova parola è $y\,x$. Sia $y = x^{-1}$. Allora $\bar e$ e $f$ partono da $q$ con la stessa lettera, quindi $f = \bar e$, e possiamo eliminare tutti e due.
:::

::: corollary cor:spcc-embedding (Embedding)
Sia $\varphi \colon X \to S_\Gamma$ un'isometria locale e $x$ un vertice di $X$. Allora $\varphi_* \colon \pi_1(X, x) \to A_\Gamma$ è iniettiva. Un elemento $g$ è nell'immagine esattamente quando una parola ridotta di $g$ è la parola di un cammino di lati chiuso in $x$, e allora lo è ogni parola ridotta di $g$.

Quindi il gruppo fondamentale di un complesso cubico speciale con un numero finito di iperpiani, per esempio uno compatto, è un sottogruppo di un gruppo di Artin ad angoli retti. Non ha torsione.
:::

::: proof (Dimostrazione)
Un cammino di lati chiuso in $x$ abbia la parola $w$, e sia $w = 1$ in $A_\Gamma$. Per il @thm:spcc-normal-form scambi e cancellazioni portano da $w$ alla parola vuota. Per il @lem:spcc-lift il cammino è omotopo al cammino costante. Se $g$ è l'immagine di un cammino chiuso, le stesse mosse danno un cammino chiuso con una parola ridotta di $g$. Altri scambi danno tutte le parole ridotte. L'ultima affermazione segue dal @thm:spcc-special e dal @cor:spcc-subgroups.
:::

La dimostrazione non usa distanze. Un'isometria locale generale tra complessi cubici a curvatura non positiva è iniettiva anche sui gruppi. La dimostrazione usa il @thm:catz-cartan-hadamard, poiché le geodetiche locali in uno spazio CAT(0) sono geodetiche.

::: example ex:spcc-genus-two (Una superficie di genere 2)
Sia $\Theta$ il grafo con due vertici e tre lati tra essi. In $\Theta \times \Theta$ siano $1, 3, 5$ i lati del primo fattore e $2, 4, 6$ quelli del secondo. Prendi i sei quadrati $1 \times 2$, $3 \times 2$, $3 \times 4$, $5 \times 4$, $5 \times 6$ e $1 \times 6$, cioè $i$ e $i + 1$ modulo $6$ (@fig:spcc-special). Contengono tutti i $4$ vertici e tutti i $12$ lati di $\Theta \times \Theta$.

Da ogni vertice partono sei lati, uno per ogni $i$, e $i$ è unito a $i + 1$. Il link è allora un laccio con sei lati. Quindi i quadrati formano una superficie chiusa $X$ a curvatura non positiva, con $\chi(X) = 4 - 12 + 6 = -2$. Orienta ogni quadrato secondo gli ordini dei due fattori. Due quadrati vicini ricevono orientamenti contrari, quindi cambiali nel secondo, quarto e sesto quadrato. La superficie è orientabile e ha genere $2$.

I due lati con il numero $i$ sono paralleli, quindi ci sono sei iperpiani $H_1, \dots, H_6$, tutti circonferenze di lunghezza $2$. Qui $H_i$ e $H_{i+1}$ si incrociano. Tutte le condizioni della @def:spcc-special valgono, poiché ogni $H_i$ ha un solo lato che parte da un dato vertice, e $i$, $i + 1$ sono uniti in ogni link. Quindi $\Gamma$ è il ciclo con sei vertici, e il gruppo della superficie è un sottogruppo di $A_\Gamma$.
:::

::: figure fig:spcc-special {fig=g17-spcc-special width=1.0}
(a) I sei quadrati dell'@ex:spcc-genus-two in una fila a scalini. I numeri rappresentano i lati, e i lati con lo stesso numero e la stessa freccia sono incollati. Le linee colorate sono gli iperpiani. (b) Il grafo di intersezione degli iperpiani è un ciclo con sei vertici.
:::

Un complesso cubico compatto $X$ è *virtualmente speciale* se qualche suo rivestimento finito è speciale. Allora $\pi_1(X)$ ha un sottogruppo di indice finito che è un sottogruppo di un gruppo di Artin ad angoli retti.

::: check chk:spcc-special
1. Un toro è un quadrato con la parola $[a, b]$. È speciale, e qual è $\Gamma$?
2. Quale delle quattro condizioni può non valere in un grafo (un complesso cubico di dimensione $1$)? Quale gruppo $A_\Gamma$ dà il @thm:spcc-special per un grafo finito?
:::
