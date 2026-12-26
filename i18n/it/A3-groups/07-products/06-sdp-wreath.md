---
title: Prodotti intrecciati
source: content/A3-groups/07-products/06-sdp-wreath.md
source_hash: "b96e1045"
translator: agent
reviewed_by: ""
---

Prendiamo $n$ copie di un gruppo $G$ e lasciamo che un gruppo $H$ di permutazioni mescoli le copie. Il risultato è un prodotto semidiretto con un grande sottogruppo normale $G^n$, detto prodotto intrecciato. Descrive le simmetrie del cubo in ogni dimensione, le posizioni del cubo di Rubik e i sottogruppi di Sylow dei gruppi simmetrici.

## La definizione

Sia $G$ un gruppo e sia $H$ un sottogruppo di $S_n$. Scriviamo $G^n = G \times \dots \times G$ per il prodotto diretto di $n$ copie di $G$, con elementi $g = (g_1, \dots, g_n)$. Per $\sigma \in H$, sia $\varphi_\sigma$ l'applicazione che sposta le coordinate secondo $\sigma$:
$$ \varphi_\sigma(g_1, \dots, g_n) = (g_{\sigma^{-1}(1)}, \dots, g_{\sigma^{-1}(n)}) . $$ {#eq:sdp-shuffle}
L'elemento nella posizione $i$ si sposta nella posizione $\sigma(i)$. L'applicazione $\varphi_\sigma$ è un automorfismo di $G^n$, poiché il prodotto in $G^n$ è calcolato posizione per posizione. Per $\sigma, \tau \in H$, l'elemento di $\varphi_\sigma(\varphi_\tau(g))$ nella posizione $i$ è l'elemento di $\varphi_\tau(g)$ nella posizione $\sigma^{-1}(i)$, cioè $g_{\tau^{-1}(\sigma^{-1}(i))} = g_{(\sigma\tau)^{-1}(i)}$. Quindi $\varphi_\sigma \circ \varphi_\tau = \varphi_{\sigma\tau}$ e $\varphi$ è un omomorfismo da $H$ a $\operatorname{Aut}(G^n)$.

::: definition def:sdp-wreath (Prodotto intrecciato)
Sia $G$ un gruppo e sia $H \leq S_n$. Il **prodotto intrecciato** di $G$ per $H$ è il prodotto semidiretto
$$ G \wr H = G^n \rtimes_\varphi H , $$
con $\varphi$ dato dall'@eq:sdp-shuffle.
:::

Per il @thm:sdp-semidirect-group, $G \wr H$ è un gruppo di ordine $|G|^n \, |H|$, e $G^n$ è un sottogruppo normale con complemento $H$. Il suo prodotto è
$$ (g, \sigma)(g', \tau) = (g \, \varphi_\sigma(g'), \ \sigma\tau) . $$
Interpreta $(g, \sigma)$ come una ricetta: prima sposta le $n$ copie secondo $\sigma$, poi agisci sulla copia nella posizione $i$ con $g_i$. Se $G$ agisce su un insieme $X$, allora $G \wr H$ agisce su $n$ copie di $X$ in questo modo. Nell'@exr:sdp-wreath-action verifichi che questa regola sia un'azione.

## Permutazioni segnate

Una matrice di permutazione segnata è una matrice $n \times n$ con esattamente un elemento $\pm 1$ in ogni riga e in ogni colonna, e $0$ altrove. Questa matrice manda ogni versore $e_i$ in $\pm e_j$. Le matrici di permutazione segnata formano un gruppo $B_n$, il **gruppo iperottaedrico**. Per $n = 2$ ce ne sono 8, disegnate nella @fig:sdp-signed-permutations.

::: figure fig:sdp-signed-permutations {fig=a3-sdp-signed-permutations width=0.95}
Le otto matrici di permutazione segnata per $n = 2$, ciascuna disegnata con le immagini di $e_1$, a tratto continuo, e di $e_2$, in tratto tratteggiato. La riga superiore conserva gli assi e cambia i segni; quella inferiore scambia gli assi. Sono le 8 simmetrie del quadrato.
:::

::: proposition prop:sdp-hyperoctahedral-order (Le simmetrie del cubo)
Sia $C = [-1, 1]^n$ il cubo in $\mathbb{R}^n$.
1. Una matrice ortogonale $A$ soddisfa $A(C) = C$ se e solo se $A \in B_n$.
2. $B_n \cong \mathbb{Z}/2 \wr S_n$, quindi $|B_n| = 2^n \, n!$.
:::

::: proof
1. Una matrice di permutazione segnata permuta le coordinate di un vettore e ne cambia alcuni segni. Quindi è ortogonale e manda $C$ su $C$. Viceversa, sia $A$ ortogonale con $A(C) = C$ e sia $a = A e_i$ una colonna di $A$. Poiché anche $A^{-1} = A^{\mathsf{T}}$ manda $C$ su $C$, per ogni $x \in C$ si ha
$$ |\langle a, x \rangle| = |\langle e_i, A^{\mathsf{T}} x \rangle| \leq 1 . $$
Prendiamo $x$ con $x_j = 1$ quando $a_j \geq 0$ e $x_j = -1$ quando $a_j < 0$. Allora $\langle a, x \rangle = \sum_j |a_j| \leq 1$. Quindi ogni $|a_j| \leq 1$, dunque $a_j^2 \leq |a_j|$, e
$$ 1 = \sum_j a_j^2 \leq \sum_j |a_j| \leq 1 . $$
L'uguaglianza vale ovunque, quindi $a_j^2 = |a_j|$ per ogni $j$, e ogni $a_j$ è $0$ oppure $\pm 1$. Un versore di questa forma è $\pm e_j$. Quindi ogni colonna di $A$ è $\pm e_j$ per un certo $j$, e le colonne sono diverse poiché $A$ è invertibile. Quindi $A \in B_n$.
2. Sia $N$ il gruppo delle matrici diagonali con elementi $\pm 1$, isomorfo a $(\mathbb{Z}/2)^n$, e sia $P$ il gruppo delle matrici di permutazione $P_\sigma e_i = e_{\sigma(i)}$, isomorfo a $S_n$. Una matrice di $B_n$ si scrive $D P_\sigma$ in un solo modo: $\sigma$ registra dove si trovano gli elementi $\pm 1$ e $D$ registra i loro segni. Quindi $B_n = NP$ e $N \cap P = \{I\}$. Per $D = \operatorname{diag}(d_1, \dots, d_n)$,
$$ P_\sigma D P_\sigma^{-1} e_{\sigma(i)} = P_\sigma D e_i = d_i \, e_{\sigma(i)} , $$
quindi $P_\sigma D P_\sigma^{-1}$ è la matrice diagonale con $d_{\sigma^{-1}(j)}$ nella posizione $j$. Quindi $N$ è normale in $B_n$ e il coniugio per $P_\sigma$ è il rimescolamento dell'@eq:sdp-shuffle. Per il @thm:sdp-internal-semidirect, $B_n \cong (\mathbb{Z}/2)^n \rtimes_\varphi S_n = \mathbb{Z}/2 \wr S_n$.
:::

Per $n = 2$ si ottiene $|B_2| = 8$, e $B_2$ è il gruppo diedrale $D_4$ del quadrato. Per $n = 3$ si ottengono le 48 simmetrie del cubo, rotazioni e riflessioni insieme. Le rotazioni sono le 24 matrici di $B_3$ con determinante 1. Il nome iperottaedrico deriva dal politopo croce, l'inviluppo convesso dei punti $\pm e_i$, che ha le stesse simmetrie del cubo; per $n = 3$ è l'ottaedro.

Il test `TestHyperoctahedral` nel pacchetto `products` scrive gli elementi di $B_n$ come permutazioni dei $2n$ punti $\pm e_i$. Fornisce i generatori $(e_i\ e_{i+1})(-e_i\ -e_{i+1})$ per $i < n$, e il cambio di segno $(e_1\ -e_1)$, al programma di Schreier-Sims della @sec:alt-schreier-sims. Per $n \leq 6$ trova l'ordine $2^n n! = 2 \cdot 4 \cdot 6 \cdots 2n$.

## Sottogruppi di Sylow dei gruppi simmetrici

Il gruppo $S_4$ ha ordine $24 = 2^3 \cdot 3$, quindi i suoi 2-sottogruppi di Sylow hanno ordine 8. Dividiamo $\{1, 2, 3, 4\}$ nelle coppie $\{1, 2\}$ e $\{3, 4\}$. Le permutazioni che conservano questa partizione sono generate da $(1\ 2)$ e $(3\ 4)$, che agiscono all'interno delle coppie, e da $(1\ 3)(2\ 4)$, che scambia le coppie. Formano il gruppo
$$ \langle (1\ 2), (3\ 4) \rangle \rtimes \langle (1\ 3)(2\ 4) \rangle \cong \mathbb{Z}/2 \wr \mathbb{Z}/2 , $$
con $\mathbb{Z}/2 = S_2$ che agisce su due posizioni. Ha ordine $2^2 \cdot 2 = 8$, quindi è un 2-sottogruppo di Sylow di $S_4$, ed è isomorfo a $B_2 \cong D_4$. Numera gli angoli di un quadrato $1, 3, 2, 4$ in ordine lungo il bordo: le simmetrie del quadrato sono esattamente queste 8 permutazioni.

La stessa idea funziona per $S_{p^2}$. Dividiamo $p^2$ punti in $p$ blocchi di $p$. I $p$-cicli all'interno dei blocchi e un $p$-ciclo dei blocchi generano $\mathbb{Z}/p \wr \mathbb{Z}/p$, di ordine $p^p \cdot p = p^{p+1}$. La più grande potenza di $p$ che divide $(p^2)!$ è $p^{p+1}$, poiché tra $1, \dots, p^2$ ci sono $p$ multipli di $p$ e uno di essi è $p^2$. Quindi $\mathbb{Z}/p \wr \mathbb{Z}/p$ è un $p$-sottogruppo di Sylow di $S_{p^2}$. Kaloujnine [@kaloujnine1948] descrisse i $p$-sottogruppi di Sylow di $S_{p^k}$ come prodotti intrecciati iterati nello stesso modo. L'@exr:sdp-sylow-symmetric considera $S_9$ e l'@exr:sdp-sylow-iterated considera $S_{p^k}$.

## Il cubo di Rubik

Nella @sec:alt-puzzles le mosse del cubo di Rubik permutano gli 8 cubetti d'angolo e i 12 cubetti di spigolo, e li ruotano sul posto. Registriamo una posizione con quattro dati. Per gli angoli, prendiamo la loro permutazione $\sigma \in S_8$ e le loro torsioni $t \in (\mathbb{Z}/3)^8$ nelle loro nuove posizioni. Per gli spigoli, prendiamo la loro permutazione $\tau \in S_{12}$ e i loro ribaltamenti $f \in (\mathbb{Z}/2)^{12}$. Con una scelta opportuna di una faccetta di riferimento su ogni cubetto e in ogni posizione, eseguire una mossa dopo l'altra moltiplica questi dati come nel prodotto intrecciato [@joyner2008]. Quindi il gruppo del cubo $G$ è un sottogruppo di
$$ W = (\mathbb{Z}/3 \wr S_8) \times (\mathbb{Z}/2 \wr S_{12}) , \qquad |W| = 3^8 \, 8! \cdot 2^{12} \, 12! . $$
Non verifichiamo qui la scelta delle faccette di riferimento. La @fig:sdp-rubik-twists mostra le torsioni degli angoli per due mosse, con una scelta di questo tipo. Una rotazione della faccia superiore non ruota alcun angolo, e una rotazione della faccia anteriore ruota i quattro angoli anteriori di $1, 2, 1, 2$ terzi di giro.

::: figure fig:sdp-rubik-twists {fig=a3-sdp-rubik-twists width=0.8}
Le torsioni degli angoli prodotte da un quarto di giro di una faccia. A sinistra: la faccia superiore ruota, e ogni angolo ha torsione $0$. A destra: la faccia anteriore ruota, e i quattro angoli anteriori ricevono le torsioni $1, 2, 1, 2$, lette dall'angolo in alto a sinistra in senso orario. La loro somma è $6$, che è divisibile per 3.
:::

Il prodotto intrecciato spiega i tre invarianti della @sec:alt-puzzles. L'applicazione $(t, \sigma) \mapsto t_1 + \dots + t_8$ è un omomorfismo da $\mathbb{Z}/3 \wr S_8$ a $\mathbb{Z}/3$. Nel prodotto $(t, \sigma)(t', \sigma') = (t + \varphi_\sigma(t'), \sigma\sigma')$, il rimescolamento $\varphi_\sigma$ sposta soltanto gli elementi di $t'$. Quindi la somma degli elementi è la somma per $t$ più la somma per $t'$. Allo stesso modo la somma dei ribaltamenti è un omomorfismo da $\mathbb{Z}/2 \wr S_{12}$ a $\mathbb{Z}/2$. Insieme ai segni di $\sigma$ e $\tau$ si ottiene un omomorfismo
$$ \Theta \colon W \to \mathbb{Z}/3 \times \mathbb{Z}/2 \times \{\pm 1\}, \qquad \Theta(t, \sigma, f, \tau) = \Big(\sum_i t_i, \ \sum_j f_j, \ \operatorname{sgn} \sigma \operatorname{sgn} \tau\Big) . $$
È suriettivo, poiché una singola torsione, un singolo ribaltamento e un singolo scambio di due angoli raggiungono i tre fattori. Per il primo teorema di isomorfismo (@thm:hom-first-isomorphism), il suo nucleo $K$ ha indice 12 in $W$. I tre invarianti dicono esattamente che $\Theta$ è banale sulle sei rotazioni di faccia, quindi $G \leq K$. Nella @sec:alt-schreier-sims il calcolatore ha trovato $|G| = |W|/12 = |K|$. Quindi $G = K$. Una posizione del cubo è raggiungibile se e solo se le torsioni hanno somma $0$ modulo 3, i ribaltamenti hanno somma $0$ modulo 2, e le due permutazioni hanno lo stesso segno. Il gruppo $W$ è il gruppo delle posizioni che si ottengono quando si smonta il cubo e lo si rimonta, quindi solo 1 su 12 di queste può essere risolta ruotando le facce.

::: check chk:sdp-wreath
1. Qual è l'ordine di $S_3 \wr S_2$, e di $\mathbb{Z}/3 \wr S_8$?
2. Quale matrice di permutazione segnata in $B_2$ è la rotazione del quadrato di un quarto di giro, e qual è la riflessione rispetto alla retta $y = x$?
3. In $\mathbb{Z}/2 \wr S_3$, calcola $\big((1, 0, 0), (1\ 2\ 3)\big)\big((1, 1, 0), e\big)$.
:::
