---
title: Rango 2
source: content/A9-lie-algebras/07-root-systems/04-rsys-rank-two.md
source_hash: "1e39ca3f"
translator: agent
reviewed_by: ""
---

Ora dimostriamo che le quattro figure sono tutte e sole quelle di rango $2$. Partiamo da due radici vicine e lasciamo che le riflessioni producano le restanti.

## Il teorema

Scriviamo $A_1 \times A_1$, $A_2$, $B_2$ e $G_2$ per i sistemi di radici $R_2$, $R_3$, $R_4$ e $R_6$ dell'@ex:rsys-four, e per ogni sistema di radici isomorfo a essi.

::: theorem thm:rsys-rank-two (I sistemi di radici di rango 2) {lean="none: a classification of the root systems of rank 2; Mathlib does not state it"}
Ogni sistema di radici di rango $2$ è isomorfo a esattamente uno tra $A_1 \times A_1$, $A_2$, $B_2$ e $G_2$. Hanno $4$, $6$, $8$ e $12$ radici.
:::

::: proof
Il numero delle radici è diverso, quindi i quattro sistemi sono a due a due non isomorfi. Sia $\Phi$ un sistema di radici in un piano $E$.

*L'angolo più piccolo.* Poiché $\Phi$ genera $E$, contiene due radici non proporzionali. Sia $\theta$ l'angolo più piccolo tra due radici così scelte. Se $\alpha$ e $\beta$ formano un angolo maggiore di $90^\circ$, allora $\alpha$ e $-\beta$ formano un angolo minore. Quindi $\theta \leq 90^\circ$. Per la @prop:rsys-pairs, $\theta$ è $90^\circ$, $60^\circ$, $45^\circ$ o $30^\circ$. Quindi $\theta = 180^\circ/m$ con $m \in \{2, 3, 4, 6\}$. Siano $\alpha$ e $\beta$ radici con angolo $\theta$, e sia $\alpha$ quella più corta se le lunghezze differiscono. Scegliamo coordinate ortonormali in $E$ tali che $\alpha$ abbia direzione $0$ e $\beta$ abbia direzione $\theta$.

*Tutti i multipli di $\theta$ compaiono.* Siano $\gamma$ e $\delta$ radici nelle direzioni $(k - 1)\theta$ e $k\theta$. Allora $-s_\delta(\gamma)$ è una radice. L'applicazione $-s_\delta$ è la riflessione rispetto alla retta di $\delta$. Quindi la nuova radice ha direzione $(k + 1)\theta$ e la lunghezza di $\gamma$. Partiamo da $\alpha$ e $\beta$ e ripetiamo questo passo. Così c'è una radice in ogni direzione $k\theta$. Per $k$ pari ne abbiamo trovata una con la lunghezza di $\alpha$, e per $k$ dispari una con la lunghezza di $\beta$.

*Non ci sono altre radici.* Le direzioni $k\theta$ con $0 \leq k < 2m$ dividono la circonferenza in archi di angolo $\theta$. Una radice con direzione strettamente interna a un arco formerebbe un angolo minore di $\theta$ con una radice all'estremità dell'arco. Questo contraddice la scelta di $\theta$. Per (R2) ogni direzione contiene una sola radice. Quindi $\Phi$ ha $2m$ radici, con le direzioni e le lunghezze che abbiamo trovato.

*Le lunghezze.* Per $m = 2$ l'applicazione lineare con $\alpha \mapsto \varepsilon_1$ e $\beta \mapsto \varepsilon_2$ manda $\Phi = \{\pm\alpha, \pm\beta\}$ in $R_2$, e tutti gli accoppiamenti sono $0$ o $\pm2$ da entrambe le parti. Quindi è un isomorfismo. Per $m = 3, 4, 6$ la tabella della @prop:rsys-pairs dà il rapporto $1$, $\sqrt2$, $\sqrt3$ tra la lunghezza di $\beta$ e quella di $\alpha$. Moltiplichiamo per un numero positivo, in modo che $\alpha$ abbia lunghezza $1$. Allora $\Phi$ è $R_m$. La dilatazione conserva gli accoppiamenti, quindi $\Phi$ è isomorfo a $R_m$.
:::

::: example ex:rsys-square-run (Il secondo passo per $m = 4$)
Partiamo con $\alpha = \varepsilon_1$ e $\beta = \varepsilon_1 + \varepsilon_2$, quindi $\theta = 45^\circ$. Poiché $\langle\varepsilon_1, \beta\rangle = 1$, si ha $s_\beta(\varepsilon_1) = \varepsilon_1 - \beta = -\varepsilon_2$. La nuova radice è $-s_\beta(\varepsilon_1) = \varepsilon_2$, con direzione $90^\circ$. Allo stesso modo $\beta$ e $\varepsilon_2$ danno $-s_{\varepsilon_2}(\beta) = -\varepsilon_1 + \varepsilon_2$. I quattro passi successivi danno
$$ -\varepsilon_1, \quad -\varepsilon_1 - \varepsilon_2, \quad -\varepsilon_2, \quad \varepsilon_1 - \varepsilon_2 . $$
Un altro passo dà di nuovo $\varepsilon_1$, e il cerchio si chiude. Radici corte e lunghe si alternano, e abbiamo trovato le otto radici della @fig:rsys-b2.
:::

Dove la dimostrazione ha usato gli assiomi? (R1) ha fornito due radici non proporzionali e un angolo minimo. (R2) ha reso unica la radice in ogni direzione. (R3) ha fornito le nuove radici. (R4) è entrata solo attraverso la tabella, e limita $m$ a quattro valori.

Che cosa resta senza (R4)? Le riflessioni danno comunque una radice in ogni direzione $k\theta$ e per la scelta di $\theta$ non ce n'è nessuna fra loro. Poiché $-\alpha$ ha direzione $180^\circ$, otteniamo $\theta = 180^\circ/m$ per un intero $m \geq 2$. Ognuno di questi $m$ si realizza. Prendiamo i $2m$ vettori di lunghezza $1$ con direzioni $k \cdot 180^\circ/m$. Soddisfano (R1) e (R2), e anche (R3) grazie al calcolo nell'@ex:rsys-four, dato che tutte le lunghezze sono uguali. Per $m = 5$ puntano verso i vertici di un pentagono regolare e verso i punti opposti. Due vettori vicini formano l'angolo $36^\circ$ e $2\cos36^\circ = 1.618\ldots$ non è un intero. Quindi (R4) esclude questo insieme.

La @fig:rsys-g2 mostra il sistema più grande. Le sei radici corte formano un esagono come in $A_2$, e lo stesso vale per le sei radici lunghe. Il secondo esagono è più grande del fattore $\sqrt3$ e ruotato di $30^\circ$.

::: figure fig:rsys-g2 {fig=a9-rsys-g2 width=0.62}
Le dodici radici di $G_2$ su due esagoni, con le radici $\alpha_1$ (corta) e $\alpha_2$ (lunga) dell'@ex:rsys-g2-coordinates, che sono semplici nel senso della Sezione 7.5. I vertici dell'esagono esterno sono le radici lunghe, e i vertici dell'esagono interno sono le radici corte.
:::

::: example ex:rsys-g2-coordinates ($G_2$ in tre coordinate)
Nel piano $x_1 + x_2 + x_3 = 0$ di $\mathbb{R}^3$ prendiamo i sei vettori $\varepsilon_i - \varepsilon_j$ con $i \neq j$, e i sei vettori $\pm(2\varepsilon_i - \varepsilon_j - \varepsilon_k)$ con $\{i, j, k\} = \{1, 2, 3\}$. I primi sei hanno $(\alpha, \alpha) = 2$, e gli altri hanno $4 + 1 + 1 = 6$. Quindi il rapporto tra le lunghezze è $\sqrt3$.

Perché questo è il sistema $R_6$? I primi sei vettori formano l'esagono di $A_2$. Per gli altri scriviamo
$$ 2\varepsilon_i - \varepsilon_j - \varepsilon_k = (\varepsilon_i - \varepsilon_j) + (\varepsilon_i - \varepsilon_k) . $$
I due termini hanno prodotto scalare $1$, quindi il loro angolo è $60^\circ$ e sono vicini nell'esagono. La loro somma si trova a metà tra loro, ed è più lunga del fattore $\sqrt3$. Con i vettori opposti si riempiono tutti e sei gli spazi tra le radici corte, quindi l'insieme è $R_6$ a meno di una rotazione e di una dilatazione.

Per $\alpha_1 = \varepsilon_1 - \varepsilon_2$ e $\alpha_2 = -2\varepsilon_1 + \varepsilon_2 + \varepsilon_3$ si ottiene
$$ \langle\alpha_1, \alpha_2\rangle = \frac{2 \cdot (-3)}{6} = -1, \qquad \langle\alpha_2, \alpha_1\rangle = \frac{2 \cdot (-3)}{2} = -3 . $$
Quindi $\alpha_1$ è corta, $\alpha_2$ è lunga, e l'angolo è $150^\circ$. Tutte le coordinate sono intere, e questo aiuta un computer.
:::

::: pitfall pit:rsys-g2-two-hexagons
Le radici corte di $G_2$ formano un sistema di radici $A_2$, e lo stesso vale per le radici lunghe. Ma $G_2$ non è costituito da due parti indipendenti. Una radice corta e una lunga formano angolo $30^\circ$, $90^\circ$ o $150^\circ$, quindi molte di esse non sono ortogonali.
:::

## La stessa figura da algebre diverse

Con il teorema possiamo confrontare sistemi di radici contando. Le radici di $\mathfrak{so}_5$ e di $\mathfrak{sp}_4$ formano entrambe un sistema di radici di rango $2$ con otto radici. Quindi sono isomorfi, senza alcuna scelta di un'applicazione. Il Capitolo 9 mostra che due algebre semisemplici su $\mathbb{C}$ con sistemi di radici isomorfi sono isomorfe. Quella dimostrazione usa il teorema di Serre, enunciato senza dimostrazione.

Il duale di un sistema di radici di rango $2$ ha lo stesso numero di radici. Quindi ciascuno dei quattro è isomorfo al proprio duale. In $B_2$ e $G_2$ le radici lunghe hanno come coradici le radici corte.

::: check chk:rsys-rank-two
1. Un sistema di radici di rango $2$ contiene due radici con angolo $135^\circ$. Quale dei quattro è?
2. In quali sistemi di radici di rango $2$ ci sono due radici ortogonali?
3. Un'algebra di Lie semisemplice su $\mathbb{C}$ ha una sottoalgebra torale massimale di dimensione $2$. Quali sono le possibili dimensioni dell'algebra?
:::
