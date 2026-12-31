---
title: Curve spesse
source: content/G9-differential-topology/05-tubular-neighbourhoods/01-tubn-opening.md
source_hash: "a641bcbe"
translator: agent
reviewed_by: ""
---

La @fig:tubn-opening mostra due strisce. La prima ha due bordi, la seconda ne ha uno solo. Questa sezione mostra che una striscia sottile attorno a una curva chiusa non ha una terza forma.

## Due strisce e non più

Sia $C$ una curva chiusa in una superficie $M$ senza bordo, cioè una sottovarietà compatta connessa di dimensione $1$ senza bordo. Per il @lem:trnv-compact-tube un intorno di $C$ ha l'aspetto dell'insieme $D_c\nu_C$ dei vettori normali corti, per un piccolo $c > 0$. Il [[normal-bundle|fibrato normale]] $\nu_C$ è un fibrato in linea su una circonferenza. Per il @thm:vbd-line-bundles-circle esistono due fibrati di questo tipo a meno di isomorfismo, il cilindro e il nastro di Möbius. La lunghezza $|v|$ di un vettore normale non cambia quando $v$ diventa $-v$, quindi i vettori con $|v| \leq c/2$ formano un anello chiuso o un nastro di Möbius chiuso, con $C$ in mezzo.

Quindi la striscia ha bisogno di un bit di informazione, e il fibrato normale ce l'ha. Tre fatti dei capitoli precedenti dicono come trovare questo bit.

- In una superficie orientabile ogni curva chiusa è a due lati, e la sua striscia è un anello (@prop:mint-one-sided).
- La striscia di $C$ è un nastro di Möbius esattamente quando $C \cdot C = 1$ modulo $2$ (@prop:mint-one-sided).
- Se $C$ è un insieme di livello di una funzione vicino a $C$, con derivata diversa da $0$ lungo $C$, allora il gradiente è un campo normale senza zeri. Quindi la striscia è un anello.

::: example ex:tubn-klein-curves (Quattro curve sulla bottiglia di Klein)
Sia $K$ il quoziente di $\mathbb{R}^2$ rispetto alle applicazioni $(x, y) \mapsto (x, y + 1)$ e $(x, y) \mapsto (x + 1, -y)$. Segui il vettore normale $\partial/\partial y$ lungo l'immagine della retta $y = 0$, da $x = 0$ a $x = 1$. La seconda applicazione identifica $(0, 0)$ con $(1, 0)$ e trasforma $\partial/\partial y$ in $-\partial/\partial y$. Quindi questa curva ha un nastro di Möbius come striscia. Lo stesso vale per $y = \tfrac12$, poiché $-\tfrac12$ e $\tfrac12$ sono identificati dalla prima applicazione.

La retta $y = \tfrac14$ ha bisogno della lunghezza $2$ nella direzione $x$ per chiudersi, poiché passa a $y = -\tfrac14$ dopo la lunghezza $1$. Dopo la lunghezza $2$ il vettore normale torna a se stesso, quindi la striscia è un anello. La retta $x = 0$ si chiude dopo la lunghezza $1$ nella direzione $y$, dove $\partial/\partial x$ torna a se stesso. La sua striscia è anch'essa un anello.
:::

## Domande per questo capitolo

In dimensioni superiori ci sono più fibrati normali, e le domande sono le stesse.

1. Ogni sottovarietà ha un intorno che è una copia del suo fibrato normale? La @sec:tubn-tubes dice di sì, anche per una sottovarietà non compatta.
2. Due intorni di questo tipo sono uguali a meno di un moto di tutta la varietà? Questa è una domanda sui moti, e la @sec:tubn-isotopy e la @sec:tubn-uniqueness rispondono.
3. Possiamo tagliare le varietà lungo i bordi dei tubi e incollare i pezzi in un altro modo? Sì, e il risultato è ben definito (@sec:tubn-gluing, @sec:tubn-discs, @sec:tubn-corners).
4. Che aspetto ha una famiglia di sottovarietà disgiunte? La @sec:tubn-ehresmann tratta le fibre di un'applicazione.
5. Quanto può essere spesso il tubo? La @sec:tubn-computing trova un numero per una data curva o superficie.

Un disegno in una superficie nasconde una cosa. Le due estremità di una striscia chiusa possono essere unite in due modi, poiché $\mathrm{GL}_1(\mathbb{R})$ ha due componenti e una striscia chiusa ha una cucitura sola. Su una sfera $S^2$ con vettori normali in un piano ci sono infiniti fibrati orientati, uno per ogni numero di Eulero (@ex:oint-clutching). La curva in una superficie mostra i primi due membri di un lungo elenco.

::: check chk:tubn-opening
1. Quali curve sul toro hanno un nastro di Möbius come striscia?
2. Il piano proiettivo contiene l'immagine $C$ dell'equatore di $S^2$. Quale striscia ha $C$, e cos'è il resto del piano proiettivo?
3. Taglia la striscia di $C$ lungo $C$. Quanti pezzi ottieni in ognuno dei due casi?
:::
