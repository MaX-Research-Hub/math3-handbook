---
title: Gruppi liberi senza parole
source: content/F6-category-theory/07-adjoint-functor-theorems/04-aft-free-groups.md
source_hash: "5439b6dd"
translator: agent
reviewed_by: ""
---

Il funtore dimenticante $U \colon \mathsf{Grp} \to \mathsf{Set}$ ha un aggiunto sinistro, il gruppo libero. A3 lo ha costruito a partire dalle parole ridotte (A3, Capitolo 11). Questa sezione lo costruisce tramite il @thm:aft-general, senza usare parole. L'unico dato in ingresso è un limite alla cardinalità di un gruppo generato da un insieme.

## Un limite alla cardinalità

::: proposition prop:aft-size-bound (Cardinalità di un sottogruppo generato)
Sia $H$ un gruppo, sia $T \subseteq H$ e sia $\kappa = \max(|T|, \aleph_0)$. Allora il sottogruppo $\langle T \rangle$ ha al massimo $\kappa$ elementi.
:::

::: proof
Per la @prop:cos-words, ogni elemento di $\langle T \rangle$ è un prodotto $t_1^{\epsilon_1} \cdots t_n^{\epsilon_n}$ con $n \ge 0$, $t_i \in T$ ed $\epsilon_i = \pm 1$. Sia $A_n$ l'insieme di questi prodotti di lunghezza $n$. È l'immagine di $(T \times \{1, -1\})^n$. Per il @thm:crd-hessenberg, $|T \times \{1, -1\}| \le \kappa \cdot \kappa = \kappa$, e per induzione su $n$, $|A_n| \le \kappa^n = \kappa$ per $n \ge 1$. Inoltre $|A_0| = 1$. Per il @thm:crd-union-bound, $|\langle T \rangle| = |\bigcup_n A_n| \le \aleph_0 \cdot \kappa = \kappa$.
:::

::: lean prop:aft-size-bound
:::

Entrambi i termini del massimo sono necessari. Il gruppo libero su un insieme finito non vuoto è infinito numerabile, quindi serve $\aleph_0$. Un insieme $T$ di $\kappa$ elementi distinti dà almeno $\kappa$ elementi, quindi serve $|T|$.

## Il gruppo libero tramite il teorema generale

Un insieme delle soluzioni deve essere un insieme. I gruppi di cardinalità al massimo $\kappa$ formano una classe propria, ma ciascuno di essi è isomorfo a un gruppo i cui elementi stanno in un fissato insieme $M$ con $|M| = \kappa$. Per trasportare una struttura di gruppo, sia $K$ un gruppo e $\beta \colon K \to A$ una biiezione su un insieme $A$. Allora $a \cdot b = \beta(\beta^{-1}(a) \, \beta^{-1}(b))$ rende $A$ un gruppo, e $\beta$ un isomorfismo.

::: proposition prop:aft-free-group (I gruppi liberi esistono)
Il funtore dimenticante $U \colon \mathsf{Grp} \to \mathsf{Set}$ ha un aggiunto sinistro.
:::

::: proof
La categoria $\mathsf{Grp}$ è completa e $U$ conserva i limiti, per la @prop:lim-grp-creates. Sia $S$ un insieme, sia $\kappa = \max(|S|, \aleph_0)$ e sia $M$ un insieme con $|M| = \kappa$. Sia $\Sigma$ l'insieme delle coppie $(H, f)$ formate da un gruppo $H$ il cui insieme sottostante è un sottoinsieme di $M$ e da un'applicazione $f \colon S \to H$. Una struttura di gruppo su $A \subseteq M$ è un'applicazione $A \times A \to A$, quindi $\Sigma$ è un insieme.

Sia $g \colon S \to K$ un'applicazione in un gruppo $K$, e sia $K' = \langle g(S) \rangle$. Per la @prop:aft-size-bound, $|K'| \le \kappa$, quindi esiste una biiezione $\beta$ da $K'$ su un sottoinsieme $A$ di $M$. Trasporta la struttura di gruppo di $K'$ su $A$, sia $H$ il risultato e $f = \beta \circ g$. Allora $(H, f) \in \Sigma$, e $g = \varphi \circ f$ con $\varphi$ il composto di $\beta^{-1}$ e dell'inclusione $K' \to K$. Quindi $\Sigma$ è un insieme delle soluzioni in $S$, e il @thm:aft-general dà un aggiunto sinistro.
:::

::: lean prop:aft-free-group
:::

La dimostrazione del @thm:aft-general si può rendere esplicita qui. Sia $P = \prod_{(H, f) \in \Sigma} H$ e sia $p \colon S \to P$ l'applicazione con le componenti $f$. Sia $F = \langle p(S) \rangle \subseteq P$. Per un'applicazione $g \colon S \to K$, scegli $(H, f)$ e $\varphi$ come nella dimostrazione. Allora $\varphi \circ \pi_{(H, f)}$ ristretta a $F$ è un omomorfismo che manda $p(s)$ in $g(s)$. Due omomorfismi che coincidono su $p(S)$ coincidono su $F$. Quindi $(F, p)$ è una freccia universale da $S$ a $U$.

L'applicazione $p$ è iniettiva. Per $s \ne t$, qualche coppia $(H, f) \in \Sigma$ ha $H \cong \mathbb{Z}/2$, $f(s) = 1$ e $f(t) = 0$. Allora le componenti di $p(s)$ e $p(t)$ in $(H, f)$ sono diverse.

Il gruppo libero $F(S)$ delle parole ridotte è anche una freccia universale da $S$ a $U$ (@thm:pres-universal). Per il @thm:adj-unique, è isomorfo a $\langle p(S) \rangle$, tramite l'isomorfismo che manda ogni lettera $s$ in $p(s)$. Le due costruzioni mostrano cose diverse. Le parole danno una forma normale e risolvono il problema della parola. Il prodotto mostra che un gruppo libero si immerge in un prodotto di gruppi, e che due elementi diversi di $F(S)$ hanno immagini diverse in qualche gruppo generato da al massimo $|S|$ elementi.

La @fig:aft-free-group mostra l'insieme delle soluzioni in un caso finito. Ci sono $36$ applicazioni da un insieme con due elementi a $S_3$, e ciascuna si fattorizza attraverso il sottogruppo generato dalla sua immagine.

::: figure fig:aft-free-group {fig=f6-aft-free-group width=0.95}
Le applicazioni da un insieme con due elementi a $S_3$, ordinate per il sottogruppo che generano. Un'applicazione $f$ da $S = \{a, b\}$ a un gruppo $G$ si fattorizza attraverso il sottogruppo di $G$ generato da $f(a)$ e $f(b)$. A sinistra: questa fattorizzazione, con l'inclusione del sottogruppo $\langle f(S) \rangle$ in $G$. A destra: i sottogruppi di $S_3$ nel loro diagramma di Hasse, ciascuno con il numero di applicazioni $S \to S_3$ la cui immagine lo genera. Questi numeri sono $1$ per il gruppo banale, $3$ per ciascuno dei tre sottogruppi di ordine $2$, $8$ per il gruppo alternato $A_3$ e $18$ per $S_3$ stesso. Il programma esamina le $36$ applicazioni, calcola il sottogruppo generato da ciascuna immagine e verifica questi numeri. Verifica inoltre che ciascuna delle $18$ applicazioni su una coppia di generatori si estende a un unico omomorfismo dal gruppo libero, valutando le parole ridotte di lunghezza al massimo $3$.
:::

## La stessa dimostrazione per altre algebre

La dimostrazione della @prop:aft-free-group usa tre fatti: la categoria è completa, il funtore dimenticante conserva i limiti e una struttura generata da un insieme ha cardinalità limitata. Gli stessi tre fatti valgono per molte altre algebre.

::: proposition prop:aft-abelianization (L'abelianizzazione esiste)
L'inclusione $I \colon \mathsf{Ab} \to \mathsf{Grp}$ ha un aggiunto sinistro.
:::

::: proof
Un prodotto di gruppi abeliani è abeliano, e allo stesso modo un sottogruppo di un gruppo abeliano. Quindi i prodotti e gli equalizzatori di $\mathsf{Grp}$ formati da gruppi abeliani stanno in $\mathsf{Ab}$, e sono prodotti ed equalizzatori anche lì, poiché $\mathsf{Ab}$ è una sottocategoria piena. Per il @thm:lim-products-equalizers, $\mathsf{Ab}$ è completa, e $I$ conserva i limiti, poiché i suoi limiti sono costruiti a partire da prodotti ed equalizzatori nello stesso modo in entrambe le categorie.

Sia $G$ un gruppo. Un omomorfismo $f \colon G \to A$ in un gruppo abeliano si fattorizza attraverso la sua immagine $f(G)$, un gruppo abeliano con al massimo $|G|$ elementi. Quindi le coppie $(B, f)$ formate da un gruppo abeliano $B$ il cui insieme sottostante è un sottoinsieme di $G$ e da un omomorfismo $f \colon G \to B$ formano un insieme delle soluzioni in $G$. Per il @thm:aft-general, $I$ ha un aggiunto sinistro.
:::

::: lean prop:aft-abelianization
:::

Per il @thm:adj-unique, questo aggiunto sinistro è $G \mapsto G^{\mathrm{ab}}$ della @prop:adj-abelianization. Lo stesso ragionamento dà il [[free-abelian-group|gruppo abeliano libero]] e il [[free-module|modulo libero]] su un anello $R$: un sottomodulo generato da un insieme $T$ ha al massimo $\max(|T|, |R|, \aleph_0)$ elementi. Dà anche l'anello libero e il monoide libero, senza alcuna descrizione dei loro elementi. In ogni caso il @thm:aft-general dimostra l'esistenza, e un ragionamento a parte trova una forma normale.

Le algebre della @sec:aft-question sono l'eccezione. Le algebre di Boole complete hanno operazioni infinitarie, e la sottoalgebra completa generata da un insieme numerabile non ha un limite alla sua cardinalità, per il @thm:aft-gaifman-hales. Quindi non esiste un insieme delle soluzioni, e non esiste l'algebra di Boole completa libera su $\mathbb{N}$.

## Insiemi delle soluzioni nei gruppi finiti

Per un gruppo finito $G$ e un insieme $\{1, \dots, k\}$, il pacchetto `aft` elenca i sottogruppi $\langle f(1), \dots, f(k) \rangle$ per tutte le applicazioni $f \colon \{1, \dots, k\} \to G$. Questi sottogruppi, con le applicazioni in essi, formano un insieme delle soluzioni per le applicazioni da $\{1, \dots, k\}$ a $G$.

::: algorithm alg:aft-solution-set (Insieme delle soluzioni delle applicazioni da un insieme finito a un gruppo finito)
1. per ogni applicazione $f \colon \{1, \dots, k\} \to G$, nell'ordine di un contachilometri
2. | calcola $H = \langle f(1), \dots, f(k) \rangle$, come chiusura di $\{e\}$ per moltiplicazione a sinistra per ogni $f(i)$
3. | se $H$ è nella lista, aggiungi $1$ al suo conteggio; altrimenti aggiungi $H$ alla lista con conteggio $1$
:::

::: lean alg:aft-solution-set
:::

In un gruppo finito, un sottoinsieme non vuoto chiuso per prodotto è un sottogruppo, poiché $g^{-1}$ è una potenza di $g$. Quindi il passo 2 calcola $\langle f(1), \dots, f(k) \rangle$. Ci sono $|G|^k$ applicazioni, e il passo 2 richiede $O(k \, |G|)$ prodotti per ciascuna, quindi l'algoritmo richiede $O(k \, |G|^{k+1})$ prodotti. Ecco il ciclo.

```go file=examples/F6/aft/aft.go region=solution
for {
    gens := make([]perm.Perm, k)
    for i, j := range f {
        gens[i] = G.Elems[j]
    }
    h := Generated(n, gens)
    key := ""
    for _, s := range h {
        key += s + ";"
    }
    if i, ok := index[key]; ok {
        count[i]++
    } else {
        index[key] = len(subgroups)
        subgroups = append(subgroups, h)
        count = append(count, 1)
    }
    i := 0 // the next map, in the order of an odometer
    for i < k && f[i] == len(G.Elems)-1 {
        f[i] = 0
        i++
    }
    if i == k {
        break
    }
    f[i]++
}
```

I test verificano i numeri della @fig:aft-solution-set e della @fig:aft-free-group. Per $G = S_3$ e $k = 1$ ci sono $5$ sottogruppi, di ordini $1, 2, 2, 2, 3$. Per $k = 2$ ci sono $6$ sottogruppi, con i conteggi $1, 3, 3, 3, 8, 18$. Per $G = S_4$ e $k = 2$, le $576$ applicazioni generano sottogruppi il cui ordine divide $24$, e alcune di esse generano tutto $S_4$.

::: check chk:aft-free-groups
1. Sia $T$ un sottoinsieme numerabile di un gruppo. Quanto può essere grande $\langle T \rangle$?
2. Nella dimostrazione della @prop:aft-free-group, perché $\Sigma$ non può essere la classe di tutte le coppie $(H, f)$ con $|H| \le \kappa$?
3. Quante applicazioni $\{a, b\} \to \mathbb{Z}/2 \times \mathbb{Z}/2$ hanno immagine che genera tutto il gruppo?
:::
