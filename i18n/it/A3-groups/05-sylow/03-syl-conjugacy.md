---
title: Coniugio e numero dei sottogruppi di Sylow
source: content/A3-groups/05-sylow/03-syl-conjugacy.md
source_hash: "5d2fb746"
translator: agent
reviewed_by: ""
---

Se $P$ è un $p$-sottogruppo di Sylow di $G$, allora anche ogni coniugato $gPg^{-1}$ lo è, poiché il coniugio per $g$ è un automorfismo di $G$ e conserva gli ordini. Il secondo teorema afferma che non ce ne sono altri: i $p$-sottogruppi di Sylow formano una sola classe per coniugio. Il terzo teorema li conta. Entrambe le dimostrazioni fanno agire un $p$-gruppo e contano i suoi punti fissi modulo $p$, per la @prop:act-fixed-points-mod-p.

## Il secondo teorema

::: theorem thm:syl-second (Il secondo teorema di Sylow)
Sia $G$ un gruppo finito, $P$ un $p$-sottogruppo di Sylow di $G$ e $Q$ un $p$-sottogruppo di $G$. Allora $Q \subseteq gPg^{-1}$ per un certo $g \in G$. In particolare, due $p$-sottogruppi di Sylow qualsiasi di $G$ sono coniugati.
:::

::: proof
Sia $X = G/P$ l'insieme delle classi laterali sinistre di $P$. Ha $[G : P] = m$ elementi, e $p \nmid m$. Facciamo agire $Q$ su $X$ per moltiplicazione a sinistra, $q \cdot gP = qgP$. Poiché $Q$ è un $p$-gruppo, la @prop:act-fixed-points-mod-p dà $|X^Q| \equiv m \not\equiv 0 \pmod p$. Quindi qualche classe laterale $gP$ è fissa per ogni $q \in Q$.

Ora $qgP = gP$ significa $g^{-1} q g \in P$, cioè $q \in gPg^{-1}$. Quindi $Q \subseteq gPg^{-1}$. Se $Q$ è anche un $p$-sottogruppo di Sylow, allora sia $Q$ sia $gPg^{-1}$ hanno $p^k$ elementi, quindi $Q = gPg^{-1}$.
:::

Il teorema ha una seconda lettura. Ogni $p$-sottogruppo è contenuto in un $p$-sottogruppo di Sylow, quindi i $p$-sottogruppi di Sylow sono i più grandi $p$-sottogruppi. Per esempio, ogni sottogruppo di ordine 2 o 4 di $S_4$ è contenuto in una delle tre copie di $D_4$ nella @fig:syl-s4-two-subgroups.

::: figure fig:syl-s4-two-subgroups {fig=a3-syl-s4-two-subgroups width=0.9}
I tre 2-sottogruppi di Sylow di $S_4$. Ognuno è il gruppo di simmetrie di un quadrato i cui vertici portano le etichette da 1 a 4 in un certo ordine attorno al quadrato, e ognuno conserva la coppia di diagonali del proprio quadrato. Ci sono tre modi di dividere $\{1, 2, 3, 4\}$ in due coppie, quindi ci sono tre quadrati.
:::

I tre sottogruppi in figura sono coniugati. La permutazione $(3\ 4)$ cambia i nomi dei vertici del primo quadrato in quelli del secondo, quindi coniuga il primo sottogruppo nel secondo. Allo stesso modo $(2\ 3)$ coniuga il primo sottogruppo nel terzo.

## Il terzo teorema

Scriviamo $N_G(P) = \{g \in G : gPg^{-1} = P\}$ per il normalizzatore di $P$, come nella @def:act-centralizer. È un sottogruppo che contiene $P$.

::: theorem thm:syl-third (Il terzo teorema di Sylow)
Sia $G$ un gruppo finito con $|G| = p^k m$ e $p \nmid m$, e sia $P$ un $p$-sottogruppo di Sylow. Allora:

1. $n_p = [G : N_G(P)]$;
2. $n_p$ divide $m$;
3. $n_p \equiv 1 \pmod p$.
:::

::: proof
Facciamo agire $G$ su $\operatorname{Syl}_p(G)$ per coniugio, $g \cdot Q = gQg^{-1}$. Per il @thm:syl-second questa azione ha un'orbita, i coniugati di $P$. Lo stabilizzatore di $P$ è $N_G(P)$, quindi per la @prop:act-class-size l'orbita ha $[G : N_G(P)]$ elementi. Questo dimostra il punto 1.

Per il punto 2, $P \subseteq N_G(P) \subseteq G$, quindi la legge della torre (@prop:cos-index-tower) dà $m = [G : P] = [G : N_G(P)] \, [N_G(P) : P] = n_p \, [N_G(P) : P]$. Quindi $n_p$ divide $m$.

Per il punto 3, facciamo agire il sottogruppo $P$ su $\operatorname{Syl}_p(G)$ per coniugio. Per la @prop:act-fixed-points-mod-p, $n_p$ è congruo modulo $p$ al numero dei punti fissi. Il sottogruppo $P$ è un punto fisso. Sia $Q$ un punto fisso qualsiasi, quindi $xQx^{-1} = Q$ per ogni $x \in P$, cioè $P \subseteq N_G(Q)$. Allora $P$ e $Q$ sono sottogruppi di $N_G(Q)$ di ordine $p^k$. Poiché $|N_G(Q)|$ divide $|G|$, sono $p$-sottogruppi di Sylow di $N_G(Q)$. Per il @thm:syl-second, applicato nel gruppo $N_G(Q)$, esiste $y \in N_G(Q)$ con $P = yQy^{-1}$. Ma $yQy^{-1} = Q$ per la definizione di $N_G(Q)$. Quindi $P = Q$, c'è esattamente un punto fisso, e $n_p \equiv 1 \pmod p$.
:::

::: corollary cor:syl-normal-iff-unique (Un sottogruppo di Sylow normale)
Sia $P$ un $p$-sottogruppo di Sylow di $G$. Allora $n_p = 1$ esattamente quando $P$ è normale in $G$.
:::

::: proof
Per il @thm:syl-second i $p$-sottogruppi di Sylow sono i coniugati $gPg^{-1}$. Quindi $n_p = 1$ esattamente quando $gPg^{-1} = P$ per ogni $g$, che è la definizione di sottogruppo normale.
:::

::: example ex:syl-counts (I conti in S4 e A5)
1. In $S_4$, di ordine $24 = 8 \cdot 3$, il teorema ammette $n_2 \in \{1, 3\}$ e $n_3 \in \{1, 4\}$. Una copia di $D_4$ non è normale: $(3\ 4)$ la coniuga in un'altra copia. Quindi $n_2 = 3$, e $N_{S_4}(D_4) = D_4$, di indice 3. I quattro sottogruppi di ordine 3 danno $n_3 = 4$, e il normalizzatore di $\langle (1\ 2\ 3) \rangle$ è la copia di $S_3$ che fissa 4, di indice 4.
2. In $A_5$, di ordine $60 = 4 \cdot 3 \cdot 5$, il teorema ammette $n_5 \in \{1, 6\}$, $n_3 \in \{1, 4, 10\}$ e $n_2 \in \{1, 3, 5, 15\}$. I 24 elementi di ordine 5 stanno in sottogruppi di ordine 5, ognuno con 4 di essi, e due sottogruppi di questo tipo si intersecano solo in $e$. Quindi $n_5 = 24/4 = 6$. Allo stesso modo i 20 elementi di ordine 3 danno $n_3 = 20/2 = 10$. Infine, sia $V$ la copia di $V_4$ che fissa 5. Un elemento $g$ che normalizza $V$ coniuga i suoi elementi in elementi che fissano $g(5)$, quindi $g(5) = 5$. Perciò $N_{A_5}(V)$ è il gruppo delle 12 permutazioni pari che fissano 5, e $n_2 = 60/12 = 5$.
:::

## I conti ammissibili

Prima di cercare i sottogruppi di Sylow, il terzo teorema ti dice che cosa aspettarti. Scriviamo $|G| = p^k m$ con $p \nmid m$. Allora $n_p$ è un divisore $d$ di $m$ con $d \equiv 1 \pmod p$. Un breve programma elenca questi divisori.

::: algorithm alg:syl-admissible (I numeri ammissibili di sottogruppi di Sylow)
Ingressi: un ordine $n$ e un primo $p$. Output: i numeri $n_p$ che il @thm:syl-third ammette per un gruppo di ordine $n$.

1. Dividi $n$ per $p$ finché il quoziente è un intero, per ottenere $n = p^k m$ con $p \nmid m$.
2. Per $d = 1, 2, \dots, m$, tieni $d$ quando $d$ divide $m$ e $d \equiv 1 \pmod p$.
3. Restituisci l'elenco dei $d$ tenuti.
:::

```go file=examples/A3/sylow/sylow.go region=admissible
_, m := Split(n, p)
var ds []int
for d := 1; d <= m; d++ {
    if m%d == 0 && d%p == 1%p {
        ds = append(ds, d)
    }
}
return ds
```

Per $n = 60$ la funzione restituisce $\{1, 3, 5, 15\}$ per $p = 2$, $\{1, 4, 10\}$ per $p = 3$ e $\{1, 6\}$ per $p = 5$, come nell'@ex:syl-counts. Il pacchetto contiene anche una funzione `Subgroups` che trova i sottogruppi di Sylow di un gruppo piccolo a partire dalla sua tabella di Cayley. Parte da $\{e\}$ e aggiunge un elemento alla volta il cui ordine è una potenza di $p$, usando la chiusura del Capitolo 2. I test controllano i conti per $S_3$, $S_4$, $A_4$, $A_5$, $D_5$ e $\mathbb{Z}/12$, e i conti della @sec:syl-matrix per $\mathrm{GL}_3(\mathbb{F}_2)$.

::: check chk:syl-conjugacy
1. Un gruppo ha esattamente un sottogruppo di ordine 7 e ha ordine 21. Perché questo sottogruppo è normale?
2. Elenca i valori di $n_2$ e $n_3$ che il @thm:syl-third ammette per un gruppo di ordine 48.
3. Un gruppo di ordine 24 ha $n_3 = 4$. Qual è l'ordine del normalizzatore di un 3-sottogruppo di Sylow?
4. Perché due sottogruppi distinti di ordine 5 di un gruppo sono disgiunti a parte $e$?
:::
