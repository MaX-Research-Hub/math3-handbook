---
title: "I lati di un triangolo rettangolo, visti da un angolo"
source: content/S19-trigonometry/01-right-triangles/01-rtt-sides.md
source_hash: "21c5e29c"
translator: agent
reviewed_by: ""
---

Un bastone alto 1.5 m sta verticale su terreno piano e la sua ombra è lunga 2 m. Nello stesso istante, un albero vicino proietta un'ombra lunga 12 m. Quanto è alto l'albero? I raggi del sole sono paralleli, quindi il bastone e l'albero vedono il sole sotto lo stesso angolo. In questa sezione dimostriamo che due triangoli rettangoli con un angolo acuto uguale hanno gli stessi rapporti tra i lati, e usiamo questo fatto per rispondere a domande come questa.

## Cateto opposto e cateto adiacente

In un triangolo rettangolo, il lato più lungo sta di fronte all'angolo retto. È l'[[hypotenuse|ipotenusa]]. Gli altri due lati sono i cateti. Quando fissiamo uno dei due angoli acuti, i due cateti svolgono ruoli diversi.

::: definition def:rtt-sides (Cateto opposto e cateto adiacente)
Sia $ABC$ un triangolo con angolo retto in $C$. Rispetto all'angolo acuto $A$, il cateto $BC$ che non tocca $A$ è il **cateto opposto** ad $A$. Il cateto $AC$, che è un lato dell'angolo $A$, è il **cateto adiacente** ad $A$.
:::

Usiamo le lettere consuete: $a = BC$, $b = CA$ e $c = AB$, così ogni lato porta la lettera minuscola del vertice opposto. Allora, per l'angolo $A$, il cateto opposto è $a$, il cateto adiacente è $b$ e l'ipotenusa è $c$. Per l'angolo $B$ i due cateti cambiano ruolo: il cateto opposto è $b$ e il cateto adiacente è $a$. La @fig:rtt-sides mostra entrambi i punti di vista.

::: figure fig:rtt-sides {fig=s19-rtt-sides width=1}
(a) Visto dall'angolo $A$, il cateto $a$ è opposto e il cateto $b$ è adiacente. (b) Visto dall'angolo $B$, il cateto $b$ è opposto e il cateto $a$ è adiacente. L'ipotenusa $c$ è la stessa nei due punti di vista.
:::

::: pitfall pit:rtt-which-angle (I nomi dei lati dipendono dall'angolo)
«Opposto» e «adiacente» non hanno significato finché non dici quale angolo stai fissando. Il cateto opposto ad $A$ è il cateto adiacente a $B$. Prima di scrivere un rapporto, segna l'angolo nella figura e poi segna il suo cateto opposto e il suo cateto adiacente. Solo l'ipotenusa conserva lo stesso nome per entrambi gli angoli.
:::

## I rapporti dipendono solo dall'angolo

Disegna due triangoli rettangoli con un angolo acuto di $35^\circ$, uno piccolo e uno grande. Non hanno gli stessi lati, ma hanno la stessa forma. Il teorema seguente dice che i loro rapporti tra i lati sono uguali.

::: theorem thm:rtt-ratios (I rapporti dipendono solo dall'angolo)
Siano $ABC$ e $A'B'C'$ triangoli con angoli retti in $C$ e $C'$, e sia $\angle A = \angle A'$. Allora
$$ \frac{BC}{AB} = \frac{B'C'}{A'B'}, \qquad \frac{AC}{AB} = \frac{A'C'}{A'B'}, \qquad \frac{BC}{AC} = \frac{B'C'}{A'C'} . $$
:::

::: proof
I triangoli hanno $\angle A = \angle A'$ e $\angle C = \angle C' = 90^\circ$. Per il criterio AA (@thm:smr-aa), $\triangle ABC \sim \triangle A'B'C'$, con $A \to A'$, $B \to B'$ e $C \to C'$. Dalla @def:smr-similar esiste un numero $k > 0$ tale che
$$ A'B' = k \cdot AB, \qquad B'C' = k \cdot BC, \qquad C'A' = k \cdot CA . $$
Quindi $\frac{B'C'}{A'B'} = \frac{k \cdot BC}{k \cdot AB} = \frac{BC}{AB}$. Il fattore $k$ si semplifica allo stesso modo negli altri due rapporti.
:::

A parole: il rapporto tra il cateto opposto e l'ipotenusa è lo stesso in tutti i triangoli rettangoli con l'angolo $A$. Lo stesso vale per il cateto adiacente sull'ipotenusa e per il cateto opposto sul cateto adiacente. Questi rapporti appartengono all'angolo, non al triangolo.

::: example ex:rtt-measure (Misurare i rapporti di $35^\circ$)
Disegna un raggio da un punto $A$ e un secondo raggio da $A$ che con esso forma l'angolo $35^\circ$. Alle distanze 2 cm, 4 cm e 6 cm da $A$ sul primo raggio, traccia le perpendicolari fino al secondo raggio, come nella @fig:rtt-similar. Un disegno accurato dà le altezze 1.4 cm, 2.8 cm e 4.2 cm. In ciascuno dei tre triangoli rettangoli,
$$ \frac{\text{cateto opposto}}{\text{cateto adiacente}} = \frac{1.4}{2} = \frac{2.8}{4} = \frac{4.2}{6} = 0.70 . $$
Per il @thm:rtt-ratios, questa uguaglianza non è una fortunata casualità del disegno. Ogni triangolo rettangolo con l'angolo $35^\circ$ ha questo rapporto, circa 0.70.
:::

::: figure fig:rtt-similar {fig=s19-rtt-similar width=0.9}
Tre triangoli rettangoli con l'angolo di $35^\circ$ in $A$. I cateti adiacenti misurano 2, 4 e 6, e i cateti opposti circa 1.4, 2.8 e 4.2. Ogni cateto opposto è circa 0.70 volte il suo cateto adiacente.
:::

Un disegno dà un rapporto con una o due cifre. Nella sezione successiva la calcolatrice lo dà con molte cifre, ma l'idea è la stessa.

## Altezze dalle ombre

I raggi del sole sono paralleli. Quindi in un dato istante il sole forma con il terreno lo stesso angolo ovunque nelle nostre vicinanze: gli angoli sono angoli corrispondenti rispetto ai raggi paralleli. Un bastone verticale e la sua ombra formano un triangolo rettangolo con questo angolo, e lo stesso fanno un albero e la sua ombra.

::: example ex:rtt-shadow (L'altezza di un albero)
Rispondiamo alla domanda all'inizio della sezione. Nella @fig:rtt-shadow, il bastone e la sua ombra formano un triangolo rettangolo con l'angolo $\alpha$ del sole all'estremità dell'ombra. L'albero e la sua ombra formano un altro triangolo rettangolo con lo stesso angolo $\alpha$. Rispetto all'angolo $\alpha$, l'altezza è il cateto opposto e l'ombra è il cateto adiacente. Per il @thm:rtt-ratios,
$$ \frac{h}{12} = \frac{1.5}{2} = 0.75, \qquad \text{quindi} \qquad h = 0.75 \cdot 12 = 9 . $$
L'albero è alto 9 m. Non abbiamo avuto bisogno di conoscere l'angolo $\alpha$. Ci è bastato sapere che è lo stesso in entrambi i triangoli.
:::

::: figure fig:rtt-shadow {fig=s19-rtt-shadow width=1}
Un bastone alto 1.5 m proietta un'ombra lunga 2 m. Un albero proietta un'ombra lunga 12 m nello stesso istante. I raggi paralleli del sole formano lo stesso angolo $\alpha$ con il terreno in entrambi i triangoli rettangoli.
:::

Si dice che Talete di Mileto abbia misurato l'altezza di una piramide in questo modo, più di 2500 anni fa. Le note in fondo al capitolo raccontano questa storia.

::: check chk:rtt-sides
1. Il triangolo $PQR$ ha un angolo retto in $Q$. Indica l'ipotenusa, il lato opposto all'angolo $P$ e il cateto adiacente all'angolo $R$.
2. Un palo alto 2 m proietta un'ombra lunga 3 m. Nello stesso istante un edificio proietta un'ombra lunga 27 m. Quanto è alto l'edificio?
3. Due triangoli rettangoli hanno un angolo acuto uguale $A$. Nel primo, il lato opposto ad $A$ misura 3 e l'ipotenusa misura 4. Nel secondo, l'ipotenusa misura 10. Trova il lato opposto ad $A$ nel secondo triangolo.
:::
