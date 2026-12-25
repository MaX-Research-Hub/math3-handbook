---
title: Il teorema di Löwenheim-Skolem ascendente
source: content/F2-logic/08-compactness-lowenheim-skolem/06-lsk-upward.md
source_hash: "b35d960e"
translator: agent
reviewed_by: ""
---

Il teorema discendente rende le strutture più piccole. Questa sezione le rende più grandi. La compattezza fornisce un modello con molti elementi distinti, e un insieme di enunciati che contiene un nome per ogni elemento di $\mathfrak{A}$ fa di $\mathfrak{A}$ una sottostruttura elementare di quel modello. Insieme, i due teoremi mostrano che una teoria del primo ordine con un modello infinito non determina la dimensione dei suoi modelli.

## Il diagramma elementare

Sia $\mathfrak{A}$ una $\mathcal{L}$-struttura. Sia $\mathcal{L}_A$ il linguaggio $\mathcal{L}$ con un nuovo simbolo di costante $c_a$ per ogni $a \in A$, e sia $\mathfrak{A}_A$ la $\mathcal{L}_A$-struttura che è $\mathfrak{A}$ con $c_a$ interpretato come $a$. Il *diagramma elementare* di $\mathfrak{A}$ è la teoria $\operatorname{Th}(\mathfrak{A}_A)$. Elenca tutti i fatti sugli elementi di $\mathfrak{A}$ che le formule possono enunciare. Per una formula $\varphi(x_1, \dots, x_n)$ di $\mathcal{L}$ e $a_1, \dots, a_n \in A$, scriviamo $\varphi(c_{a_1}, \dots, c_{a_n})$ per l'enunciato di $\mathcal{L}_A$ ottenuto mettendo $c_{a_i}$ al posto delle occorrenze libere di $x_i$.

::: lemma lem:lsk-diagram (Modelli del diagramma elementare)
Sia $\mathfrak{B}'$ un modello di $\operatorname{Th}(\mathfrak{A}_A)$ e sia $\mathfrak{B}$ la $\mathcal{L}$-struttura che è $\mathfrak{B}'$ senza le costanti $c_a$. Allora l'applicazione $h(a) = c_a^{\mathfrak{B}'}$ è un'immersione elementare di $\mathfrak{A}$ in $\mathfrak{B}$.
:::

::: proof
Sia $\varphi(x_1, \dots, x_n)$ una formula di $\mathcal{L}$ e $a_1, \dots, a_n \in A$, e sia $\sigma$ l'enunciato $\varphi(c_{a_1}, \dots, c_{a_n})$. Per il lemma di sostituzione (@thm:fol-substitution), applicato una volta per ogni variabile, $\mathfrak{A} \models \varphi[a_1, \dots, a_n]$ se e solo se $\mathfrak{A}_A \models \sigma$, e $\mathfrak{B}' \models \sigma$ se e solo se $\mathfrak{B} \models \varphi[h(a_1), \dots, h(a_n)]$. Se $\mathfrak{A}_A \models \sigma$, allora $\sigma \in \operatorname{Th}(\mathfrak{A}_A)$, quindi $\mathfrak{B}' \models \sigma$. Se $\mathfrak{A}_A \models \sigma$ non vale, allora $\neg \sigma \in \operatorname{Th}(\mathfrak{A}_A)$, quindi $\mathfrak{B}' \models \neg \sigma$. Quindi $\mathfrak{A}_A \models \sigma$ se e solo se $\mathfrak{B}' \models \sigma$, e le due equivalenze danno la tesi.
:::

Un'immersione elementare $h$ di $\mathfrak{A}$ in $\mathfrak{B}$ fa di $\mathfrak{A}$ una struttura isomorfa alla sottostruttura elementare su $h[A]$. Sostituiamo agli elementi di $h[A]$ i corrispondenti elementi di $A$, e usiamo oggetti nuovi per gli altri elementi di $B$. Si ottiene così una copia isomorfa di $\mathfrak{B}$ che è un'estensione elementare di $\mathfrak{A}$. Quindi un'immersione elementare in una struttura di una data dimensione fornisce un'estensione elementare della stessa dimensione.

## Il teorema

Nel teorema seguente «$K$ è almeno grande quanto $A$» significa che esiste una funzione iniettiva da $A$ in $K$ (@def:card-at-most).

::: theorem thm:lsk-upward (Teorema di Löwenheim-Skolem ascendente)
Sia $\mathfrak{A}$ una $\mathcal{L}$-struttura infinita e sia $K$ un insieme almeno grande quanto $A$ e quanto l'insieme delle formule di $\mathcal{L}$. Allora esiste una $\mathcal{L}$-struttura $\mathfrak{B}$ con una biiezione da $K$ su $B$ e un'immersione elementare di $\mathfrak{A}$ in $\mathfrak{B}$.
:::

::: proof
Aggiungiamo a $\mathcal{L}_A$ un nuovo simbolo di costante $d_k$ per ogni $k \in K$, e poniamo
$$ \Sigma = \operatorname{Th}(\mathfrak{A}_A) \cup \{ \neg \, d_k = d_l : k, l \in K, \ k \neq l \} . $$
Un sottoinsieme finito $\Sigma_0$ di $\Sigma$ menziona solo un numero finito di costanti $d_k$. Poiché $A$ è infinito, possiamo interpretarle come elementi distinti di $A$ in $\mathfrak{A}_A$, e le altre $d_k$ come un qualsiasi elemento. Questa struttura è un modello di $\Sigma_0$. Per il @thm:lsk-compactness, $\Sigma$ ha un modello $\mathfrak{C}'$. I valori delle costanti $d_k$ sono distinti, quindi $D = \{ d_k^{\mathfrak{C}'} : k \in K \}$ è un sottoinsieme di $C$ in biiezione con $K$.

Il linguaggio di $\Sigma$ ha i simboli di $\mathcal{L}$ e un simbolo per ogni elemento di $A$ e di $K$. L'insieme $K$ è infinito e almeno grande quanto $A$ e quanto l'insieme delle formule di $\mathcal{L}$. Quindi, per l'aritmetica cardinale di F3, l'insieme delle sue formule non è più grande di $K$. Per l'@rem:lsk-downward-general, $\mathfrak{C}'$ ha una sottostruttura elementare $\mathfrak{B}'$ con $D \subseteq B$ e una biiezione da $K$ su $B$. Allora $\mathfrak{B}' \equiv \mathfrak{C}'$, quindi $\mathfrak{B}'$ è un modello di $\Sigma$. Per il @lem:lsk-diagram, la $\mathcal{L}$-struttura $\mathfrak{B}$ che è $\mathfrak{B}'$ senza le nuove costanti ha un'immersione elementare di $\mathfrak{A}$.
:::

::: lean thm:lsk-upward
:::

La @fig:lsk-sizes mostra come i due teoremi passano da una dimensione all'altra. Insieme, danno il corollario seguente. Lo enunciamo per un linguaggio numerabile, dove l'ipotesi sull'insieme delle formule vale per ogni $K$ infinito.

::: corollary cor:lsk-no-fixed-size (Modelli di ogni dimensione infinita)
Sia $\mathcal{L}$ numerabile e sia $T$ una teoria in $\mathcal{L}$ con un modello infinito. Allora per ogni insieme infinito $K$, $T$ ha un modello il cui universo è in biiezione con $K$.
:::

::: proof
Sia $\mathfrak{A}$ un modello infinito di $T$. Per il @thm:lsk-downward, $\mathfrak{A}$ ha una sottostruttura elementare numerabile $\mathfrak{A}_0$, che è infinita, poiché soddisfa gli enunciati $\lambda_n$ soddisfatti da $\mathfrak{A}$. Se $K$ è numerabile, $\mathfrak{A}_0$ è il modello cercato. Altrimenti $K$ è almeno grande quanto $A_0$ e quanto l'insieme numerabile delle formule, e il @thm:lsk-upward fornisce $\mathfrak{B}$ con un'immersione elementare di $\mathfrak{A}_0$. Allora $\mathfrak{B} \equiv \mathfrak{A}_0 \equiv \mathfrak{A}$, quindi $\mathfrak{B}$ è un modello di $T$.
:::

::: lean cor:lsk-no-fixed-size
:::

::: figure fig:lsk-sizes {fig=f2-lsk-sizes width=0.95}
Le dimensioni dei modelli di una teoria con un modello infinito, in un linguaggio numerabile. La compattezza fornisce modelli infiniti a partire da modelli finiti grandi. Il teorema discendente passa da un modello qualsiasi a una sottostruttura elementare numerabile. Il teorema ascendente passa da un modello numerabile a estensioni elementari di ogni dimensione maggiore. Tutti questi modelli soddisfano gli stessi enunciati.
:::

Quindi nessuna teoria del primo ordine con un modello infinito determina il suo modello a meno di isomorfismo: modelli di dimensioni diverse non sono isomorfi. Per esempio, $\operatorname{Th}(\mathfrak{N})$ ha modelli più che numerabili, e $\operatorname{Th}(\mathfrak{R})$ ha modelli numerabili (@ex:lsk-countable-reals). Alcune teorie determinano il loro modello di una data dimensione. La teoria degli ordini lineari densi senza minimo e senza massimo ha, a meno di isomorfismo, un solo modello numerabile, $(\mathbb{Q}, <)$. Il Capitolo 9 dimostra questo fatto con il metodo «avanti e indietro» di Cantor.

::: check chk:lsk-upward
1. Nella dimostrazione del @thm:lsk-upward, perché il sottoinsieme finito $\Sigma_0$ ha bisogno che $A$ sia infinito? Che cosa succede se $\mathfrak{A}$ è finito?
2. Sia $\mathfrak{A}$ una struttura finita e $\mathfrak{A} \preccurlyeq \mathfrak{B}$. Dimostra che $\mathfrak{A} = \mathfrak{B}$.
3. $\operatorname{Th}(\mathbb{Z}, <)$ ha un modello più che numerabile? Ha un modello numerabile non isomorfo a $(\mathbb{Z}, <)$?
:::
