---
title: Le celle danno le catene
source: content/G5-algebraic-topology/08-cellular-homology/01-cell-examples.md
source_hash: "8c1e1fdd"
translator: agent
reviewed_by: ""
---

Le catene singolari del Capitolo 6 sono definite per ogni spazio, ed è questa la loro forza. È anche il motivo per cui non servono per calcolare. Il gruppo $C_2(S^2)$ è libero su tutte le applicazioni continue $\Delta^2 \to S^2$, un insieme con più elementi di $\mathbb{R}$. L'invarianza per omotopia, l'escissione e le successioni esatte lunghe del Capitolo 7 calcolano $H_n(S^n)$ senza mai scrivere una catena singolare. Non danno ancora un elenco finito di numeri da cui leggere l'omologia di uno spazio dato.

L'omologia simpliciale dà invece un elenco di questo tipo. L'icosaedro nella @fig:cell-opening è un complesso simpliciale il cui spazio è omeomorfo a $S^2$, per proiezione radiale dal centro. I suoi gruppi di catene sono $\mathbb{Z}^{12}$, $\mathbb{Z}^{30}$ e $\mathbb{Z}^{20}$, e le sue matrici di bordo hanno dimensioni $12 \times 30$ e $30 \times 20$. Per il @thm:shom-snf-homology e il @thm:shom-simplicial-singular, le forme normali di Smith di queste due matrici danno $H_0 \cong \mathbb{Z}$, $H_1 = 0$ e $H_2 \cong \mathbb{Z}$. Il programma del Capitolo 6 lo fa in un attimo, ma a mano è un calcolo lungo.

La seconda immagine nella @fig:cell-opening ha una $0$-cella $v$ e una $2$-cella. Supponi che le catene di un complesso CW siano libere sulle sue celle, con un bordo che possiamo calcolare. Qui i gruppi sarebbero $\mathbb{Z}$ in grado $0$ e $2$ e $0$ in grado $1$. Ogni applicazione di bordo partirebbe dal gruppo $0$ o ci arriverebbe, quindi sarebbe $0$, e l'omologia sarebbe $\mathbb{Z}$, $0$, $\mathbb{Z}$ senza fare niente. Questo capitolo mostra che è così. Il gruppo delle catene cellulari in grado $k$ è libero sulle $k$-celle, e l'omologia del complesso di catene cellulare è l'omologia singolare dello spazio.

Il bordo di una cella richiede attenzione. Prendi il piano proiettivo, con una cella in ogni dimensione $0$, $1$ e $2$ (@prop:cw-projective). Il suo $1$-scheletro è una circonferenza $a$ passante per il punto $v$, e il bordo della $2$-cella percorre due volte $a$ nello stesso verso, come dice la parola $a a$. Il bordo cellulare della $2$-cella è $2 a$, e il bordo di $a$ è $v - v = 0$. Quindi il complesso è
$$ 0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \to 0 , $$
e la sua omologia è $\mathbb{Z}$ in grado $0$, $\mathbb{Z}/2$ in grado $1$ e $0$ in grado $2$. Questi sono i gruppi della @prop:shom-rp2, trovati lì a partire da due triangoli.

Il toro ha un vertice $v$, due lati $a$ e $b$ e una $2$-cella, attaccata lungo la parola $a b a^{-1} b^{-1}$. Il bordo della $2$-cella percorre $a$ una volta in avanti e una volta all'indietro, quindi il coefficiente di $a$ è $1 - 1 = 0$, e lo stesso vale per $b$. Tutti i bordi sono $0$, e l'omologia è $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$, come per il toro a $7$ vertici del Capitolo 6 con i suoi $7$, $21$ e $14$ simplessi. La bottiglia di Klein ha la parola $a b a b^{-1}$. La lettera $a$ compare due volte in avanti e $b$ una volta in ogni verso, quindi il bordo della $2$-cella è $2 a$, e $H_1 \cong \mathbb{Z} \oplus \mathbb{Z}/2$.

In questi esempi il coefficiente di un lato nel bordo di una $2$-cella conta quante volte il laccio di attaccamento percorre il lato, con i segni per i versi. Per una cella di dimensione superiore, attaccata lungo un'applicazione $S^{k-1} \to X^{k-1}$, lo stesso conteggio è il grado di un'applicazione tra sfere. Il grado è l'oggetto della @sec:cell-degree, e la formula del bordo cellulare (@thm:cell-boundary-formula) rende preciso questo conteggio.

Il conteggio alternato delle celle è l'altra metà della storia. Per l'icosaedro è $12 - 30 + 20 = 2$, e per la sfera con due celle è $1 - 0 + 1 = 2$. Per il piano proiettivo è $1 - 1 + 1 = 1$, e per il toro e la bottiglia di Klein è $1 - 2 + 1 = 0$. In ogni caso è la somma alternata dei ranghi dei gruppi di omologia. Il @thm:cell-euler-invariance lo dimostra per ogni complesso CW finito. Allora il conteggio dipende solo dallo spazio, e anzi solo dal suo tipo omotopico.

Le celle non sono uniche, e il complesso cellulare non è un invariante. La sfera $S^2$ ha la struttura cellulare con due celle, l'icosaedro, e la struttura della @fig:cw-sphere-cells con due celle in ogni dimensione. I loro complessi cellulari sono diversi, e solo la loro omologia è la stessa.

::: check chk:cell-examples
1. Conta vertici, lati e facce del cubo, e verifica che la somma alternata sia $2$.
2. La superficie $N_3$ ha un vertice, tre lati $a_1$, $a_2$, $a_3$ e una $2$-cella con la parola $a_1 a_1 a_2 a_2 a_3 a_3$. Trova il bordo cellulare della $2$-cella e il gruppo $H_1(N_3)$.
3. Il wedge $S^1 \vee S^1 \vee S^2$ ha una $0$-cella, due $1$-celle e una $2$-cella, attaccata al punto. Dimostra che il suo complesso cellulare è lo stesso del toro. I due spazi sono omotopicamente equivalenti?
:::
