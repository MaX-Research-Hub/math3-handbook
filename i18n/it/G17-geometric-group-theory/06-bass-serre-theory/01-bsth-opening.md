---
title: "Gruppi che agiscono su alberi"
source: content/G17-geometric-group-theory/06-bass-serre-theory/01-bsth-opening.md
source_hash: "3ba17bbd"
translator: agent
reviewed_by: ""
---

Il gruppo $\mathbb{Z}$ sposta la retta di passi interi. Se identifichiamo i punti di ogni orbita, otteniamo una circonferenza con un vertice e un lato. Quindi abbiamo bisogno di grafi con lacci, e di una direzione sui lati.

## Grafi con lati orientati

In questo capitolo un *grafo* è un grafo topologico connesso (@def:svk-graph). Ogni lato $e$ ha un *inizio* $e_-$ e una *fine* $e_+$. Inizio e fine possono coincidere, e due vertici possono essere uniti da più lati. Un grafo di Cayley ha un lato da $g$ a $gs$ per ogni coppia $(g, s)$. Un cammino può attraversare un lato in avanti o all'indietro. Un cammino è *ridotto* se non attraversa mai un lato e poi subito dopo lo stesso lato in senso inverso.

Un *albero* è un grafo in cui nessun cammino chiuso di lunghezza positiva ha lati distinti. Allora nessun cammino chiuso di lunghezza positiva è ridotto. Infatti la più corta parte chiusa di un cammino ridotto chiuso passa per vertici distinti e non torna indietro, quindi i suoi lati sono distinti. Quindi due vertici qualsiasi $v$ e $w$ di un albero sono gli estremi di un unico cammino ridotto. Lo indichiamo con $[v, w]$, e indichiamo la sua lunghezza con $d(v, w)$.

::: lemma lem:bsth-local (Applicazioni localmente iniettive in un albero)
Sia $f \colon X \to T$ un'applicazione da un grafo a un albero che manda vertici in vertici e lati in lati e conserva le orientazioni. Supponi che in ogni vertice di $X$ lati iniziali distinti abbiano immagini distinte, e lo stesso per i lati finali. Allora $f$ è iniettiva e $X$ è un albero.
:::

::: proof
L'immagine di un cammino ridotto è un cammino ridotto. Se $f(v) = f(w)$ per due vertici $v \neq w$, allora un cammino ridotto da $v$ a $w$ ha un'immagine chiusa ridotta di lunghezza positiva. Questo è impossibile in $T$. Quindi $f$ è iniettiva sui vertici. Due lati con la stessa immagine hanno allora lo stesso inizio, quindi sono uguali. Un cammino chiuso ridotto in $X$ ha un'immagine chiusa ridotta, quindi la sua lunghezza è $0$.
:::

Possiamo anche contrarre parti di un albero. Sia $E'$ un insieme di lati di un albero $T$, e contraiamo in un punto ogni componente di $T$ privato di questi lati. Il risultato è di nuovo un albero. Infatti in un suo cammino chiuso ridotto possiamo inserire cammini ridotti all'interno delle componenti. Questo dà un cammino chiuso ridotto in $T$, quindi la sua lunghezza è $0$.

## Azioni

::: definition def:bsth-action (Azione su un albero)
Un'**azione su un albero** $T$ di un gruppo $G$ è un'azione sui vertici e sui lati di $T$ tale che $g$ manda gli estremi di $e$ negli estremi di $ge$. Un elemento $g$ *inverte* $e$ se $ge = e$ e $g$ scambia gli estremi di $e$. L'azione è *senza inversioni* se nessun elemento inverte un lato.
:::

Supponi che $G$ agisca senza inversioni. Allora possiamo scegliere le orientazioni dei lati in modo che $G$ le conservi, una scelta per ogni orbita. Il *grafo quoziente* $G \backslash T$ ha come vertici le orbite dei vertici e come lati le orbite dei lati, con l'inizio e la fine ereditati. Può avere lacci e lati doppi. Indichiamo con $G_v$ e $G_e$ gli stabilizzatori di un vertice e di un lato. Il gruppo $G_e$ è contenuto in $G_{e_-}$ e in $G_{e_+}$.

Le inversioni si eliminano facilmente. Mettiamo un nuovo vertice in mezzo a ogni lato. Un elemento che invertiva $e$ ora fissa questo vertice. Quindi sull'albero *suddiviso* ogni azione è senza inversioni.

::: example ex:bsth-three (Tre azioni)
La @fig:bsth-opening mostra tre alberi con i loro grafi quoziente.

- **$\mathbb{Z}$ su una retta.** Il numero $n$ sposta il vertice $x \in \mathbb{Z}$ in $x + n$. Il grafo quoziente è un laccio.
- **$F_2$ sul suo grafo di Cayley.** C'è un'orbita di vertici, e c'è un'orbita di lati per ogni lettera. Il grafo quoziente ha un vertice e due lacci.
- **$D_\infty$ su una retta.** Le riflessioni $x \mapsto -x$ e $x \mapsto 1 - x$ generano il gruppo. La seconda inverte il lato da $0$ a $1$, quindi suddividiamo. Il grafo quoziente è un lato. I suoi due vertici vengono da $0$ e $\frac12$, e i loro stabilizzatori hanno ordine $2$.
:::

Nei primi due esempi solo l'elemento $1$ fissa un vertice. Un'azione così è *libera*.

## Azioni libere

Il lemma seguente solleva un albero massimale (@def:svk-maximal-tree) del grafo quoziente.

::: lemma lem:bsth-lift (Un albero di rappresentanti)
Supponi che $G$ agisca senza inversioni su un albero $T$. Esiste un sottoalbero $T_0 \subseteq T$ che contiene esattamente un vertice per ogni orbita. L'applicazione $T_0 \to G \backslash T$ è iniettiva e la sua immagine è un albero massimale.
:::

::: proof
Considera i sottoalberi che contengono al più un vertice per ogni orbita. L'unione di una catena di essi è ancora un sottoalbero di questo tipo, quindi per il lemma di Zorn (@thm:cho-zorn) esiste uno massimale, $T_0$. Supponi che manchi qualche orbita. Un cammino da $T_0$ a un vertice di questa orbita ha un primo vertice $w$ la cui orbita manca. Il vertice che precede $w$ è $gx$ per un qualche $x \in T_0$. Allora un lato unisce $g^{-1}w$ a $x$, e possiamo aggiungerlo a $T_0$. Questo contraddice la scelta di $T_0$.

Se $e$ e $ge$ sono lati di $T_0$, allora i loro inizi stanno nella stessa orbita, quindi sono uguali. Allo stesso modo sono uguali anche le loro fini, quindi $ge = e$. Quindi l'applicazione nel grafo quoziente è iniettiva. La sua immagine è un albero che contiene tutti i vertici.
:::

::: theorem thm:bsth-free (Gruppi liberi e alberi) {lean="none: Mathlib has no actions on trees"}
Un gruppo $G$ è libero esattamente quando agisce liberamente e senza inversioni su un albero. In questo caso sia $T_0$ come nel @lem:bsth-lift, e sia $S$ l'insieme di tutti gli $s \in G$ con $s \neq 1$ per cui un lato inizia in $T_0$ e finisce in $sT_0$. Allora $S$ è una base di $G$. I suoi elementi corrispondono ai lati di $G \backslash T$ esterni all'albero massimale.
:::

::: proof
Sia $G$ libero con base $S$. Un cammino chiuso ridotto nel grafo di Cayley di $G$ e $S$ legge una parola ridotta che è $1$ in $G$. Per il @thm:pres-reduced-unique questa parola è vuota. Quindi il grafo di Cayley è un albero, e $G$ vi agisce liberamente e conserva le orientazioni dei lati.

Ora supponi che $G$ agisca liberamente e senza inversioni su $T$, con orientazioni che $G$ conserva. I sottoalberi $gT_0$ contengono tutti i vertici. Sono disgiunti: se $gx = hy$ con $x, y \in T_0$, allora $x$ e $y$ stanno nella stessa orbita. Quindi $x = y$, e $g^{-1}h$ fissa $x$, quindi $g = h$. Contraiamo ogni $gT_0$ in un punto. Il risultato è un albero $T'$, e i suoi vertici corrispondono agli elementi di $G$.

Sia $e$ un lato di $T'$ che inizia in $1$. Finisce in un qualche $s \neq 1$, e $s \in S$. Lati $e$ diversi danno $s$ diversi, poiché due lati con gli stessi estremi formerebbero un ciclo in $T'$. Per ogni $g \in G$ i lati che iniziano in $g$ vanno agli elementi $gs$ con $s \in S$. Quindi $T'$ è il grafo di Cayley di $G$ e $S$. È connesso, quindi $S$ genera $G$. Non possono esistere sia un lato da $1$ a $s$ sia un lato da $1$ a $s^{-1}$. Infatti $s$ manderebbe il secondo in un lato da $s$ a $1$, e ci sarebbero due lati con estremi $1$ e $s$. Quindi $S$ e $S^{-1}$ sono disgiunti, e una parola ridotta non vuota nelle lettere di $S$ è un cammino ridotto in $T'$. Questo cammino non è chiuso, quindi la parola non è $1$ in $G$. Quindi $S$ è una base. Ogni orbita di lati esterna ai traslati di $T_0$ ha un lato che inizia in $T_0$, e questo dà l'affermazione finale.
:::

Se il grafo quoziente è finito con $V$ vertici ed $E$ lati, allora il rango è
$$ E - (V - 1) = E - V + 1 . $$ {#eq:bsth-rank}

::: corollary cor:bsth-nielsen-schreier (Sottogruppi di gruppi liberi) {lean="none: this is a second proof of a theorem of A3"}
Ogni sottogruppo di un gruppo libero è libero.
:::

::: proof
Un gruppo libero agisce liberamente e senza inversioni su un albero, e lo stesso vale per ogni suo sottogruppo.
:::

Questo è il @thm:pres-nielsen-schreier, e il @cor:covr-nielsen-schreier lo dimostra con i rivestimenti. Nel resto del capitolo gli stabilizzatori non sono banali.

::: check chk:bsth-opening
1. $\mathbb{Z}/2$ agisce su un albero con un solo lato e scambia i due vertici. Che cosa cambia con la suddivisione?
2. $F_2$ agisce sul suo grafo di Cayley. Sia $H$ il sottogruppo delle parole con un numero pari di lettere. Quanti vertici e quanti lati ha $H \backslash T$, e qual è il rango di $H$?
3. Il gruppo $\mathbb{Z}/3$ può agire liberamente su un albero?
:::
