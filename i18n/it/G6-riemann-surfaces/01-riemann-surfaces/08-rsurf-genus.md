---
title: Il genere
source: content/G6-riemann-surfaces/01-riemann-surfaces/08-rsurf-genus.md
source_hash: "558ae052"
translator: agent
reviewed_by: ""
---

Una superficie di Riemann compatta è prima di tutto una superficie compatta. G5 ha classificato le superfici compatte a meno di omeomorfismo. Questa sezione determina quali di esse ammettono una struttura complessa e nomina l'unico numero che le distingue.

Sia $X$ una superficie di Riemann compatta. È connessa e di Hausdorff, e le sue carte la rendono una varietà topologica di dimensione $2$. Quindi è una superficie chiusa nel senso di G5. Per il teorema di triangolazione di Radó (@thm:cw-rado) è omeomorfa alla superficie $X_W$ di una famiglia $W$ di triangoli, e per il @lem:cw-one-polygon alla superficie $X_w$ di una parola $w$. Una seconda via alla triangolazione evita questo teorema. La struttura liscia di $X$ della Sezione 1.2 ammette una triangolazione liscia per il @thm:pou-triangulation, e l'@exr:rsurf-triangulable la trova. Per il @thm:cw-classification, $X$ è allora omeomorfa a esattamente una tra $S^2$, le superfici $M_g$ con $g \ge 1$ e le superfici $N_h$ con $h \ge 1$.

Le superfici $N_h$ non compaiono. Per la @prop:rsurf-orientable, $X$ ammette un atlante orientato. Su una varietà liscia un atlante orientato induce un'orientazione omologica, come mostra la Sezione 11.7 di G5, quindi $X$ è orientabile nel senso del Capitolo 11 di G5. Per il @thm:pdual-top-homology, $H_2(X) \cong \mathbb{Z}$. Lo stesso teorema dà $H_2(N_h) = 0$, poiché $N_h$ non è orientabile. L'omologia è un invariante topologico, quindi $X$ non è omeomorfa a nessuna $N_h$. Questo dimostra la prima metà della definizione che segue.

::: definition def:rsurf-genus (Genere) {lean="none: the definition needs the classification of compact surfaces, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta. Allora $X$ è omeomorfa a $S^2$ oppure a esattamente una superficie $M_g$ con $g \ge 1$. Il **genere di una superficie di Riemann compatta** $X$ è $g(X) = 0$ nel primo caso e $g(X) = g$ nel secondo.
:::

Ricorda che $M_g$ è la superficie della parola $a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$. La sua struttura cellulare ha un vertice, $2 g$ spigoli e una faccia. Quindi la sua caratteristica di Eulero è $\chi(M_g) = 1 - 2g + 1$. Per la @prop:shom-euler applicata al complesso di catene cellulare, questo numero è anche la somma alternata dei ranghi dei gruppi di omologia. Quindi si tratta di un invariante topologico e per ogni superficie di Riemann compatta
$$ \chi(X) = \sum_{n=0}^{2} (-1)^n \operatorname{rank} H_n(X) = 2 - 2 g(X) . $$ {#eq:rsurf-euler-genus}
Qui $H_0(X) \cong H_2(X) \cong \mathbb{Z}$, quindi $H_1(X)$ ha rango $2g$. Ogni triangolazione di $X$, con $V$ vertici, $E$ spigoli e $F$ triangoli, dà $V - E + F = 2 - 2g$. Ecco come il Capitolo 2 calcola il genere: solleva lungo un'applicazione olomorfa una triangolazione di $\mathbb{P}^1$.

Le prime due superfici guida hanno già il loro genere. La sfera $\mathbb{P}^1$ è omeomorfa a $S^2$ per proiezione stereografica, quindi $g(\mathbb{P}^1) = 0$. Per un reticolo $\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$, l'applicazione lineare reale che manda $1$ in $\omega_1$ e $i$ in $\omega_2$ manda $\mathbb{Z}^2$ su $\Lambda$. Induce un omeomorfismo $\mathbb{R}^2/\mathbb{Z}^2 \to \mathbb{C}/\Lambda$. Il quadrato unitario con i lati incollati per traslazione è la parola $a b a^{-1} b^{-1}$, quindi $\mathbb{C}/\Lambda \cong M_1$ e $g(\mathbb{C}/\Lambda) = 1$.

Per la superficie $y^2 = x^5 - 1$ un conteggio per fogli suggerisce già la risposta. Sopra $\mathbb{P}^1$ ha due fogli, che si incontrano sulle cinque radici di $x^5 - 1$ e su $\infty$, come nella Sezione 1.7. Triangola $\mathbb{P}^1$ con questi sei punti tra i vertici, in modo che $V - E + F = 2$. Solleva la triangolazione alla superficie. Ogni spigolo e ogni faccia ha due sollevamenti, e ogni vertice ne ha due, tranne i sei punti di diramazione, che ne hanno uno. Quindi $\chi = 2 \cdot 2 - 6 = -2$, e il genere è $2$. Il Capitolo 2 trasforma questo conteggio nella formula di Riemann-Hurwitz. Dimostra anche che la quartica di Klein ha genere $3$ e che la curva di Fermat di grado $d$ ha genere $(d - 1)(d - 2)/2$ (@fig:rsurf-genus).

::: figure fig:rsurf-genus {fig=g6-rsurf-genus width=0.95}
Le superfici chiuse orientabili di genere $0$, $1$, $2$ e $3$, ognuna con una superficie in movimento di quel genere: la sfera $\mathbb{P}^1$, il toro $\mathbb{C}/\Lambda$, la superficie $y^2 = x^5 - 1$ e la quartica di Klein. Anche la quartica di Fermat ha genere $3$.
:::

Il genere è un invariante topologico, ma non determina la struttura complessa. Tutti i tori $\mathbb{C}/\Lambda$ sono omeomorfi a $M_1$. Due di essi sono biolomorfi soltanto quando i reticoli sono simili, $\Lambda' = a \Lambda$ per un qualche $a \ne 0$, e il Capitolo 7 lo dimostra con l'invariante $j$. Quindi le strutture complesse su $M_1$ formano una famiglia con un parametro complesso. Il genere $0$ è diverso: il Capitolo 6 mostra che ogni superficie di Riemann compatta di genere $0$ è biolomorfa a $\mathbb{P}^1$.

::: check chk:rsurf-genus
1. Trova il genere delle superfici di Riemann compatte $\mathbb{P}^1$ e $\mathbb{C}/(\mathbb{Z} + \mathbb{Z} i)$, e il rango di $H_1$ di ognuna.
2. Conta i vertici, gli spigoli e le facce dell'ottaedro, e verifica che la sfera abbia genere $0$.
3. La superficie $y^2 = h(x)$, con $\deg h = 3$ e radici distinte, ha quattro punti di diramazione su $\mathbb{P}^1$. Ripeti il conteggio per fogli e trova il suo genere.
:::
