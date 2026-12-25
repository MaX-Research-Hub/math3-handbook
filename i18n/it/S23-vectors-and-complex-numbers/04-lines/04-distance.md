---
title: Distanza da un punto a una retta
source: content/S23-vectors-and-complex-numbers/04-lines/04-distance.md
source_hash: "08d5c4e9"
translator: agent
reviewed_by: ""
---

Un nuotatore si trova in un punto $P$ di un lago e vuole raggiungere la riva retta il più rapidamente possibile. Quale punto della riva è il più vicino? Conosci la risposta dalla geometria: nuota lungo la perpendicolare alla riva. In questa sezione troviamo quel punto con i vettori e diamo una formula per la distanza. Poi rispondiamo alle domande sulla nave della pagina iniziale.

## Il punto più vicino di una retta

La [distanza da un punto a una retta]{.idx sub="da un punto a una retta"} è la distanza minima dal punto a un punto della retta. La proposizione seguente trova il punto della retta in cui si raggiunge.

::: proposition prop:line-foot (Piede della perpendicolare)
Sia $\ell$ la retta $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ e sia $P$ un punto con vettore posizione $\mathbf{p}$. Sia $F$ il punto di $\ell$ con parametro
$$ t_0 = \frac{\mathbf{d} \cdot (\mathbf{p} - \mathbf{a})}{\mathbf{d} \cdot \mathbf{d}}. $$ {#eq:line-foot}
Allora $\overrightarrow{FP}$ è perpendicolare a $\mathbf{d}$ e $F$ è il punto di $\ell$ più vicino a $P$. Ogni altro punto $Q$ di $\ell$ soddisfa $PQ > PF$.
:::

::: proof
Il punto $F$ ha $\mathbf{f} = \mathbf{a} + t_0\mathbf{d}$. Allora
$$ \mathbf{d} \cdot (\mathbf{p} - \mathbf{f}) = \mathbf{d} \cdot (\mathbf{p} - \mathbf{a}) - t_0\,\mathbf{d} \cdot \mathbf{d} = 0 $$
per la scelta di $t_0$. Quindi $\overrightarrow{FP}$ è perpendicolare a $\mathbf{d}$. Sia $Q$ un altro punto di $\ell$, con $\mathbf{q} = \mathbf{a} + t\mathbf{d}$. Allora $\overrightarrow{FQ} = (t - t_0)\mathbf{d}$ è perpendicolare a $\overrightarrow{FP}$ e il triangolo $PFQ$ ha un angolo retto in $F$. Per il teorema di Pitagora, $PQ^2 = PF^2 + FQ^2 > PF^2$, poiché $FQ > 0$.
:::

::: lean prop:line-foot
:::

Il punto $F$ è il [piede della perpendicolare]{.idx} da $P$ a $\ell$ (@fig:line-foot). Se $P$ appartiene a $\ell$, allora $F = P$. Il vettore $t_0\mathbf{d}$ è la [[vector-projection|proiezione]] di $\mathbf{p} - \mathbf{a}$ su $\mathbf{d}$ del Capitolo 3. Quindi il piede è $A$ più la proiezione di $\overrightarrow{AP}$ sulla retta.

::: figure fig:line-foot {fig=s23-line-foot width=0.55}
Il piede $F$ della perpendicolare da $P$ alla retta $\mathbf{r} = \mathbf{a} + t\mathbf{d}$. Qui $\mathbf{a} = (1, 1)$, $\mathbf{d} = (3, 1)$ e $\mathbf{p} = (3, 4)$, quindi $t_0 = \tfrac{9}{10}$ e $F = (3.7, 1.9)$.
:::

Nella @fig:line-foot, $\mathbf{p} - \mathbf{a} = (2, 3)$, quindi $\mathbf{d} \cdot (\mathbf{p} - \mathbf{a}) = 6 + 3 = 9$ e $\mathbf{d} \cdot \mathbf{d} = 10$. Allora $t_0 = \tfrac{9}{10}$, $F = (1 + 2.7, \; 1 + 0.9) = (3.7, 1.9)$ e $\overrightarrow{FP} = (-0.7, 2.1)$. La distanza è $\lVert \overrightarrow{FP} \rVert = \sqrt{0.49 + 4.41} = \sqrt{4.9} = 7 / \sqrt{10} \approx 2.21$.

## Una formula per la distanza

Quando la retta ha equazione $n_1 x + n_2 y = c$, la distanza ha una formula breve.

::: theorem thm:distance-point-line (Distanza da un punto a una retta)
Sia $\ell$ la retta $n_1 x + n_2 y = c$ con $\mathbf{n} = (n_1, n_2) \ne \mathbf{0}$ e sia $P = (x_0, y_0)$. La distanza da $P$ a $\ell$ è
$$ \frac{|n_1 x_0 + n_2 y_0 - c|}{\sqrt{n_1^2 + n_2^2}} = \frac{|\mathbf{n} \cdot \mathbf{p} - c|}{\lVert \mathbf{n} \rVert}. $$ {#eq:distance-point-line}
:::

::: proof
Idea della dimostrazione: spostiamoci da $P$ lungo la normale fino a raggiungere $\ell$, e mostriamo che il punto raggiunto è il piede della perpendicolare.

Poniamo $k = (\mathbf{n} \cdot \mathbf{p} - c) / (\mathbf{n} \cdot \mathbf{n})$ e sia $F$ il punto con $\mathbf{f} = \mathbf{p} - k\mathbf{n}$. Allora $\mathbf{n} \cdot \mathbf{f} = \mathbf{n} \cdot \mathbf{p} - k\,\mathbf{n} \cdot \mathbf{n} = c$, quindi $F$ appartiene a $\ell$. Per ogni punto $Q$ di $\ell$ si ha $\mathbf{n} \cdot \mathbf{q} = c$, quindi
$$ \overrightarrow{FP} \cdot \overrightarrow{FQ} = k\mathbf{n} \cdot (\mathbf{q} - \mathbf{f}) = k(c - c) = 0. $$
Quindi il triangolo $PFQ$ ha un angolo retto in $F$ e $PQ^2 = PF^2 + FQ^2 \ge PF^2$. La distanza da $P$ a $\ell$ è quindi $PF = \lVert k\mathbf{n} \rVert = |k| \, \lVert \mathbf{n} \rVert$. Poiché $\mathbf{n} \cdot \mathbf{n} = \lVert \mathbf{n} \rVert^2$, questo è uguale a $|\mathbf{n} \cdot \mathbf{p} - c| / \lVert \mathbf{n} \rVert$.
:::

::: lean thm:distance-point-line
:::

Il riquadro qui sopra mostra il teorema così come lo enuncia Lean, l'assistente alle dimostrazioni.

La @fig:line-distance dà una seconda lettura della formula. Prendi un punto qualsiasi $A$ della retta. La distanza è la lunghezza dell'ombra di $\overrightarrow{AP}$ sulla normale, e $\mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = \mathbf{n} \cdot \mathbf{p} - c$.

::: example ex:line-distance
La distanza da $P = (5, 4)$ alla retta $3x + 4y = 12$ è
$$ \frac{|3 \cdot 5 + 4 \cdot 4 - 12|}{\sqrt{3^2 + 4^2}} = \frac{19}{5} = 3.8. $$
Il punto $(1, 1)$ dà $|3 + 4 - 12| / 5 = 1$. Il numero $3x_0 + 4y_0 - 12$ è positivo per $P$ e negativo per $(1, 1)$, quindi i due punti stanno da parti opposte della retta.
:::

::: figure fig:line-distance {fig=s23-line-distance width=0.55}
La distanza da $P = (5, 4)$ alla retta $3x + 4y = 12$. Il rettangolo colorato mostra che $PF$ è lunga quanto l'ombra $AN$ di $\overrightarrow{AP}$ sulla normale $\mathbf{n} = (3, 4)$ per $A = (4, 0)$. Entrambi misurano $3.8$.
:::

::: pitfall pit:line-distance-absolute (Mantieni il valore assoluto e dividi per la lunghezza)
Senza il valore assoluto, l'@eq:distance-point-line può dare un numero negativo, e una distanza non è mai negativa. Il segno indica soltanto da quale lato della retta si trova $P$. Un secondo errore è dimenticare di dividere per $\lVert \mathbf{n} \rVert$. Scrivi prima la retta nella forma $n_1 x + n_2 y = c$, con solo $c$ nel secondo membro.
:::

## La nave e il faro

Ora possiamo rispondere alle domande della pagina iniziale.

::: example ex:line-lighthouse
La nave si trova in $\mathbf{r} = (1, 1) + t(2, 1)$, con $t$ in passi di 10 minuti dopo le 12:00, e il faro è in $L = (6, 6)$. Per l'@eq:line-foot, con $\mathbf{l} - \mathbf{a} = (5, 5)$,
$$ t_0 = \frac{(2, 1) \cdot (5, 5)}{(2, 1) \cdot (2, 1)} = \frac{15}{5} = 3. $$
Quindi la nave è più vicina al faro per $t = 3$, cioè alle 12:30, nel punto $C = (7, 4)$ (@fig:line-lighthouse). La distanza è $\lVert (6, 6) - (7, 4) \rVert = \sqrt{1 + 4} = \sqrt{5} \approx 2.24$ km. La formula del @thm:distance-point-line lo conferma: la rotta è $x - 2y = -1$ e $|6 - 12 + 1| / \sqrt{5} = 5 / \sqrt{5} = \sqrt{5}$.
:::

::: figure fig:line-lighthouse {fig=s23-line-lighthouse width=0.7}
La nave passa più vicina al faro $L$ alle 12:30, nel punto $C = (7, 4)$. Lì la retta da $L$ è perpendicolare alla rotta, e $LC = \sqrt{5} \approx 2.24$ km.
:::

Il primo metodo dà il momento e il luogo. La formula dà solo la distanza, ma è più rapida. Usa il metodo che risponde alla tua domanda.

::: check chk:distance
1. Calcola la distanza da $(2, 3)$ alla retta $4x - 3y = 5$.
2. Trova il piede della perpendicolare da $(0, 5)$ alla retta $\mathbf{r} = t(1, 2)$.
3. Un punto $P$ ha distanza 0 da una retta. Che cosa ci dice questo su $P$?
:::
