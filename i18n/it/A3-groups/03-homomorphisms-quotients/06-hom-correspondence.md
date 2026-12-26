---
title: Il secondo e il terzo teorema di isomorfismo
source: content/A3-groups/03-homomorphisms-quotients/06-hom-correspondence.md
source_hash: "23226c7d"
translator: agent
reviewed_by: ""
---

Il primo teorema di isomorfismo ha tre compagni. Rispondono a tre domande. Che cosa succede a un sottogruppo quando si divide per un sottogruppo normale? Che cos'è un quoziente di un quoziente? Quali sono i sottogruppi di un quoziente?

## Il secondo teorema di isomorfismo

::: theorem thm:hom-second-isomorphism (Secondo teorema di isomorfismo)
Sia $H$ un sottogruppo e $N$ un sottogruppo normale di $G$. Allora $HN = \{hn : h \in H, n \in N\}$ è un sottogruppo di $G$, $N$ è normale in $HN$, $H \cap N$ è normale in $H$ e
$$ HN/N \cong H/(H \cap N) . $$
:::

La dimostrazione è nell'@exr:hom-second-proof. L'idea è applicare il primo teorema di isomorfismo all'applicazione $H \to HN/N$, $h \mapsto hN$, che è suriettiva con nucleo $H \cap N$. La @fig:hom-diamond disegna i quattro sottogruppi come un rombo. Il teorema dice che i due lati spessi danno quozienti isomorfi. Per i gruppi finiti dà $|HN| = |H|\,|N|/|H \cap N|$, che è la @prop:cos-product-formula nel caso in cui $N$ sia normale.

::: figure fig:hom-diamond {fig=a3-hom-diamond width=0.95}
Il rombo del secondo teorema di isomorfismo. A sinistra: i sottogruppi $HN$, $H$, $N$ e $H \cap N$, con i due quozienti isomorfi sui lati spessi. A destra: il caso di $S_4$, con $H = S_3$ le permutazioni che fissano 4 e $N = V$, dove entrambi i quozienti hanno ordine 6.
:::

::: example ex:hom-s4-mod-v (Il quoziente di $S_4$ per $V$)
In $S_4$ sia $N = V$, che è normale per l'@ex:hom-normal-examples, e sia $H = S_3$ il sottogruppo delle sei permutazioni che fissano 4. Un elemento di $V$ diverso da $e$ sposta ogni punto, quindi $H \cap V = \{e\}$. Allora $|HV| = 6 \cdot 4 / 1 = 24$, dunque $HV = S_4$. Il teorema dà
$$ S_4/V = HV/V \cong H/\{e\} \cong S_3 . $$
Quindi ogni classe laterale di $V$ contiene esattamente una permutazione che fissa 4. I test del pacchetto `quotient` verificano ciò sulla tabella di $S_4$.
:::

## Il terzo teorema di isomorfismo

::: theorem thm:hom-third-isomorphism (Terzo teorema di isomorfismo)
Siano $K$ e $N$ sottogruppi normali di $G$ con $K \subseteq N$. Allora $N/K$ è un sottogruppo normale di $G/K$ e
$$ (G/K)/(N/K) \cong G/N . $$
:::

::: proof
L'applicazione quoziente $\pi_N : G \to G/N$ ha nucleo $N$, che contiene $K$. Per la @prop:hom-universal esiste un omomorfismo $\psi : G/K \to G/N$ con $\psi(aK) = aN$. È suriettivo, poiché ogni $aN$ è un valore assunto. Il suo nucleo è l'insieme delle $aK$ con $a \in N$, cioè $N/K$. Quindi $N/K$ è normale in $G/K$ per la @prop:hom-kernel-normal, e il primo teorema di isomorfismo dà $(G/K)/(N/K) \cong G/N$.
:::

Per esempio, prendi $G = \mathbb{Z}$, $N = 4\mathbb{Z}$ e $K = 12\mathbb{Z}$. Il teorema dice che $\mathbb{Z}/12$ modulo i multipli di 4 è $\mathbb{Z}/4$, come abbiamo trovato a mano nell'@ex:hom-quotients. Dividere prima per $K$ e poi per l'immagine di $N$ equivale a dividere direttamente per $N$.

## Sottogruppi di un quoziente

::: theorem thm:hom-correspondence (Teorema di corrispondenza)
Sia $N$ un sottogruppo normale di $G$, con applicazione quoziente $\pi : G \to G/N$. L'applicazione $H \mapsto H/N = \pi(H)$ è una biiezione dai sottogruppi $H$ di $G$ che contengono $N$ ai sottogruppi di $G/N$. La sua inversa manda un sottogruppo $\bar H$ di $G/N$ in $\pi^{-1}(\bar H)$. La biiezione conserva l'inclusione, conserva l'indice, $[G : H] = [G/N : H/N]$, e $H$ è normale in $G$ esattamente quando $H/N$ è normale in $G/N$.
:::

La dimostrazione è nell'@exr:hom-correspondence-proof. Lo schema è nella @fig:hom-correspondence. Sopra $N = \langle 4 \rangle$ in $\mathbb{Z}/24$ ci sono tre sottogruppi, $\langle 4 \rangle$, $\langle 2 \rangle$ e $\langle 1 \rangle$, e il quoziente $\mathbb{Z}/4$ ha esattamente tre sottogruppi, in una catena. Il resto del reticolo di $\mathbb{Z}/24$ non è visibile nel quoziente.

::: figure fig:hom-correspondence {fig=a3-hom-correspondence width=0.95}
Il teorema di corrispondenza per $G = \mathbb{Z}/24$ e $N = \langle 4 \rangle$. A sinistra: gli otto sottogruppi di $\mathbb{Z}/24$, con i tre che contengono $N$ evidenziati. A destra: i tre sottogruppi di $(\mathbb{Z}/24)/N \cong \mathbb{Z}/4$, con i loro ordini. La catena evidenziata a sinistra corrisponde alla catena a destra.
:::

Il teorema di corrispondenza trasforma domande su un quoziente in domande su $G$. Per esempio, i sottogruppi di $S_4$ che contengono $V$ corrispondono ai sottogruppi di $S_4/V \cong S_3$. Ce ne sono sei. I tre sottogruppi normali $\{e\}$, $A_3$ e $S_3$ di $S_3$ corrispondono ai sottogruppi normali $V$, $A_4$ e $S_4$ di $S_4$.

::: check chk:hom-correspondence
1. Quali sottogruppi di $\mathbb{Z}$ contengono $12\mathbb{Z}$? Mettili in corrispondenza con i sottogruppi di $\mathbb{Z}/12$.
2. Applica il secondo teorema di isomorfismo a $H = \langle 6 \rangle$ e $N = \langle 4 \rangle$ in $\mathbb{Z}$, scritto additivamente.
3. Sia $N \trianglelefteq G$ con $[G : N] = 5$. Quanti sottogruppi di $G$ contengono $N$?
:::
