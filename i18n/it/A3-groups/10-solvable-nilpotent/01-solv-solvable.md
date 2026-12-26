---
title: Gruppi risolubili
source: content/A3-groups/10-solvable-nilpotent/01-solv-solvable.md
source_hash: "0d4a9426"
translator: agent
reviewed_by: ""
---

Il gruppo $S_4$ non è abeliano, ma si scompone in strati abeliani. Il suo sottogruppo dei commutatori è $A_4$ (@sec:hom-abelianization), e il quoziente $S_4/A_4$ ha ordine 2. Il sottogruppo dei commutatori di $A_4$ è il gruppo di Klein $V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$, e $A_4/V$ ha ordine 3. Il gruppo $V$ è abeliano, quindi il suo sottogruppo dei commutatori è $\{e\}$. Questo dà la catena
$$ S_4 \supseteq A_4 \supseteq V \supseteq \{e\} $$
di ordini $24, 12, 4, 1$, e ogni quoziente $\mathbb{Z}/2$, $\mathbb{Z}/3$, $V$ è abeliano. Il gruppo $S_5$ si comporta diversamente. Il suo sottogruppo dei commutatori è $A_5$, e il sottogruppo dei commutatori di $A_5$ è di nuovo $A_5$, quindi la catena si ferma a un gruppo di ordine 60. Questa sezione dà un nome a queste catene e scopre quali gruppi le ammettono.

## Serie a fattori abeliani

::: definition def:solv-solvable (Gruppo risolubile)
Un gruppo $G$ è **risolubile** quando ammette una serie subnormale
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\} $$
i cui fattori $G_i/G_{i+1}$ sono tutti abeliani.
:::

Ogni gruppo abeliano è risolubile, con la serie $G \supseteq \{e\}$. Il gruppo $S_3$ è risolubile, con la serie $S_3 \supseteq A_3 \supseteq \{e\}$ e i fattori $\mathbb{Z}/2$ e $\mathbb{Z}/3$. Il gruppo diedrale $D_n$ è risolubile per ogni $n$: le rotazioni $\langle r \rangle$ formano un sottogruppo di indice 2, che è normale (@prop:hom-index-two), e
$$ D_n \supseteq \langle r \rangle \supseteq \{e\} $$
ha i fattori $\mathbb{Z}/2$ e $\langle r \rangle \cong \mathbb{Z}/n$. Un gruppo di ordine $p^n$ con $p$ primo è risolubile, poiché la serie della @prop:jh-p-group-series ha fattori $\mathbb{Z}/p$.

Per verificare la risolubilità di un gruppo non è necessario esaminare tutte le sue serie. Basta una sola serie.

::: definition def:solv-derived-series (Serie derivata)
Sia $G$ un gruppo. Poniamo $G^{(0)} = G$ e $G^{(i+1)} = (G^{(i)})'$, il sottogruppo dei commutatori di $G^{(i)}$ (@def:hom-commutator-subgroup). La catena
$$ G = G^{(0)} \supseteq G^{(1)} \supseteq G^{(2)} \supseteq \dots $$
è la **serie derivata** di $G$.
:::

Quindi $G^{(1)} = G'$, e $G^{(2)} = G''$. Per $S_4$ la serie derivata è $S_4 \supseteq A_4 \supseteq V \supseteq \{e\}$, come nella @fig:solv-derived-s4. Ogni termine della serie derivata è normale in $G$, e non solo nel termine precedente.

::: figure fig:solv-derived-s4 {fig=a3-solv-derived-s4 width=0.85}
La serie derivata di $S_4$. Le barre hanno le altezze $24, 12, 4, 1$ di $S_4$, $A_4$, $V$ e $\{e\}$, e ogni freccia porta il quoziente abeliano di un termine per quello successivo.
:::

::: lemma lem:solv-derived-normal (La serie derivata è normale)
Sia $G$ un gruppo e sia $\varphi$ un automorfismo di $G$. Allora $\varphi(G^{(i)}) = G^{(i)}$ per ogni $i$. In particolare, ogni $G^{(i)}$ è un sottogruppo normale di $G$.
:::

::: proof
Un omomorfismo manda un commutatore in un commutatore: $\varphi([a, b]) = \varphi(a)\varphi(b)\varphi(a)^{-1}\varphi(b)^{-1} = [\varphi(a), \varphi(b)]$. Mostriamo che $\varphi(G^{(i)}) \subseteq G^{(i)}$ per induzione su $i$. Per $i = 0$ non c'è nulla da dimostrare. Se $\varphi(G^{(i)}) \subseteq G^{(i)}$, allora $\varphi$ manda ogni commutatore $[a, b]$ con $a, b \in G^{(i)}$ in un commutatore di due elementi di $G^{(i)}$. Questi commutatori generano $G^{(i+1)}$, quindi $\varphi(G^{(i+1)}) \subseteq G^{(i+1)}$. Lo stesso vale per $\varphi^{-1}$, il che dà $G^{(i)} \subseteq \varphi(G^{(i)})$. Per $g \in G$, il coniugio $x \mapsto gxg^{-1}$ è un automorfismo, quindi $gG^{(i)}g^{-1} = G^{(i)}$.
:::

::: proposition prop:solv-derived-criterion (La serie derivata decide)
Un gruppo $G$ è risolubile esattamente quando $G^{(n)} = \{e\}$ per un certo $n$. Più precisamente, se $G = G_0 \supseteq \dots \supseteq G_n = \{e\}$ è una serie subnormale a fattori abeliani, allora $G^{(i)} \subseteq G_i$ per ogni $i$.
:::

::: proof
Supponiamo che $G^{(n)} = \{e\}$. Per la @prop:hom-abelianization, $G^{(i+1)}$ è normale in $G^{(i)}$ e il quoziente $G^{(i)}/G^{(i+1)}$ è abeliano. Quindi la serie derivata è una serie subnormale a fattori abeliani, e $G$ è risolubile.

Viceversa, sia $G_0 \supseteq \dots \supseteq G_n$ una serie subnormale a fattori abeliani. Dimostriamo che $G^{(i)} \subseteq G_i$ per induzione su $i$. Per $i = 0$ entrambi i membri sono $G$. Supponiamo che $G^{(i)} \subseteq G_i$. Ogni commutatore di due elementi di $G^{(i)}$ è allora un commutatore di due elementi di $G_i$, quindi $G^{(i+1)} \subseteq G_i'$. Il quoziente $G_i/G_{i+1}$ è abeliano, quindi la @prop:hom-abelianization dà $G_i' \subseteq G_{i+1}$. Quindi $G^{(i+1)} \subseteq G_{i+1}$. Per $i = n$ questo dà $G^{(n)} \subseteq \{e\}$.
:::

La serie derivata è la discesa più rapida: nessuna serie a fattori abeliani può raggiungere $\{e\}$ in meno passi. Il numero di passi necessari è la **lunghezza derivata** di $G$. Il gruppo $S_4$ ha lunghezza derivata 3, un gruppo abeliano diverso da $\{e\}$ ha lunghezza derivata 1, e $S_3$ e $D_n$ hanno lunghezza derivata 2 quando non sono abeliani.

Per un gruppo finito, la risolubilità si può leggere anche dai fattori di composizione del Capitolo 9.

::: proposition prop:solv-composition (Gruppi risolubili e fattori di composizione)
Un gruppo finito $G$ è risolubile esattamente quando tutti i suoi fattori di composizione sono ciclici di ordine primo.
:::

::: proof
Se tutti i fattori di composizione hanno ordine primo, una serie di composizione è una serie subnormale a fattori abeliani. Viceversa, sia $G$ risolubile e prendiamo una serie subnormale a fattori abeliani. Ogni fattore $G_i/G_{i+1}$ è un gruppo abeliano finito e ammette una serie di composizione. Per il teorema di corrispondenza (@thm:hom-correspondence), i suoi termini sono $H/G_{i+1}$ per i sottogruppi $H$ con $G_{i+1} \subseteq H \subseteq G_i$. Per il terzo teorema di isomorfismo (@thm:hom-third-isomorphism), questi sottogruppi $H$ riempiono il passo da $G_i$ a $G_{i+1}$ con fattori semplici e abeliani. Un gruppo abeliano semplice è ciclico di ordine primo (@sec:alt-simplicity). Facendo questo per ogni $i$ si ottiene una serie di composizione di $G$ i cui fattori hanno tutti ordine primo. Per il teorema di Jordan-Hölder (@thm:jh-jordan-holder), ogni serie di composizione di $G$ ha gli stessi fattori.
:::

## Gruppi simmetrici

I gruppi $S_1$ e $S_2$ sono abeliani, e $S_3$ e $S_4$ sono risolubili grazie alle serie viste sopra. Da $n = 5$ in poi, la serie derivata di $S_n$ si ferma ad $A_n$, come mostra la @fig:solv-s5-stuck per $n = 5$.

::: theorem thm:solv-sn (Gruppi simmetrici risolubili)
Il gruppo simmetrico $S_n$ è risolubile esattamente quando $n \leq 4$. Per $n \geq 5$, $S_n' = A_n$ e $A_n' = A_n$.
:::

::: proof
Per $n \leq 4$ abbiamo trovato sopra una serie a fattori abeliani. Sia $n \geq 5$. Il quoziente $S_n/A_n$ ha ordine 2, quindi è abeliano, e $S_n' \subseteq A_n$ per la @prop:hom-abelianization. Il sottogruppo $S_n'$ è normale in $S_n$ e non è $\{e\}$, poiché $S_n$ non è abeliano. Per il @cor:alt-normal-sn, $S_n' = A_n$. Inoltre $A_n'$ è un sottogruppo normale di $A_n$, e $A_n$ è semplice (@thm:alt-an-simple). Quindi $A_n' = \{e\}$ oppure $A_n' = A_n$. Il primo caso renderebbe $A_n$ abeliano, ma $(1\ 2\ 3)$ e $(1\ 2\ 4)$ non commutano. Quindi $A_n' = A_n$. Allora $S_n^{(i)} = A_n \neq \{e\}$ per ogni $i \geq 1$, e $S_n$ non è risolubile per la @prop:solv-derived-criterion.
:::

::: figure fig:solv-s5-stuck {fig=a3-solv-s5-stuck width=0.85}
La serie derivata di $S_5$. Il primo passo passa da 120 a 60 con il quoziente $\mathbb{Z}/2$. Dopo, il sottogruppo dei commutatori di $A_5$ è di nuovo $A_5$, e la serie non raggiunge mai $\{e\}$.
:::

## Calcolo della serie derivata

Per un gruppo di permutazioni dato da generatori, calcoliamo la serie derivata senza elencare gli elementi. Due fatti lo rendono possibile. Sia $G = \langle S \rangle$.

1. Il sottogruppo dei commutatori $G'$ è il più piccolo sottogruppo normale di $G$ che contiene i commutatori $[s, t]$ con $s, t \in S$. Chiamiamolo $N$. Allora $N \subseteq G'$, poiché $G'$ è normale e contiene questi commutatori. In $G/N$ le immagini dei generatori commutano a coppie, quindi $G/N$ è abeliano, e $G' \subseteq N$ per la @prop:hom-abelianization.
2. Un sottogruppo $H = \langle T \rangle$ è normale in $G$ quando $s t s^{-1} \in H$ per ogni $s \in S$ e $t \in T$. Allora $sHs^{-1} \subseteq H$ per ogni generatore $s$. In un gruppo finito, $s^{-1}$ è una potenza di $s$, quindi lo stesso vale per $s^{-1}$ e per ogni elemento di $G$.

::: algorithm alg:solv-derived-series (Serie derivata)
Ingressi: un insieme $S$ di permutazioni che genera un gruppo $G$. Output: gli ordini dei termini della serie derivata di $G$.

1. Poni $T$ uguale all'insieme dei commutatori $[s, t]$ con $s, t \in S$, escludendo l'identità. Sia $H = \langle T \rangle$.
2. Per ogni $t \in T$ e $s \in S$, verifica se $s t s^{-1} \in H$. In caso contrario, aggiungi $s t s^{-1}$ a $T$ e ingrandisci $H$. Ripeti finché tutte le verifiche non riescono. Allora $H = G'$.
3. Registra $|H|$. Se $|H| = 1$, fermati: $G$ è risolubile. Se $|H| = |G|$, fermati: $G' = G$, e $G$ non è risolubile. Altrimenti sostituisci $S$ con $T$ e $G$ con $H$, e torna al passo 1.
:::

Le verifiche e gli ordini provengono da una catena di stabilizzatori costruita dall'algoritmo di Schreier-Sims (@alg:alt-schreier-sims). Il pacchetto `solvable` calcola la chiusura normale del passo 2 nel modo seguente.

```go file=examples/A3/solvable/solvable.go region=closure
var gens []perm.Perm
for _, x := range s {
    if !isIdentity(x) {
        gens = append(gens, x)
    }
}
h := New(g.N, gens)
for i := 0; i < len(h.Gens); i++ {
    for _, y := range g.Gens {
        c := perm.Mul(perm.Mul(y, h.Gens[i]), y.Inv())
        if !h.Chain.Contains(c) {
            h = New(g.N, append(h.Gens, c))
        }
    }
}
return h
```

Il ciclo scorre i generatori di $H$ man mano che ne arrivano di nuovi in fondo all'elenco, quindi si ferma solo quando $H$ è chiuso rispetto al coniugio per ogni generatore di $G$. La serie derivata ripete questo passo.

```go file=examples/A3/solvable/solvable.go region=derived
orders := []*big.Int{g.Order()}
for {
    h := Derived(g)
    if h.Order().Cmp(g.Order()) == 0 {
        return orders // G' = G: the series is stuck
    }
    orders = append(orders, h.Order())
    if h.Order().Cmp(big.NewInt(1)) == 0 {
        return orders // G is solvable
    }
    g = h
}
```

Le verifiche in `examples/A3/solvable/` danno i seguenti ordini. Il gruppo del cubo è il gruppo del cubo di Rubik della @sec:alt-puzzles, generato dalle sei rotazioni delle facce.

| Gruppo | Ordini della serie derivata |
|---|---|
| $S_4$ | $24, 12, 4, 1$ |
| $S_5$ | $120, 60$, poi $A_5' = A_5$ |
| $S_6$ | $720, 360$, poi $A_6' = A_6$ |
| $D_4$, $Q_8$ | $8, 2, 1$ |
| $D_6$ | $12, 3, 1$ |
| $D_8$ | $16, 4, 1$ |
| gruppo di Heisenberg mod 3 | $27, 3, 1$ |
| gruppo del cubo | $43\,252\,003\,274\,489\,856\,000$, $21\,626\,001\,637\,244\,928\,000$, poi $G'' = G'$ |

Il sottogruppo dei commutatori del gruppo del cubo ha indice 2 ed è il proprio sottogruppo dei commutatori. Quindi il gruppo del cubo non è risolubile. L'indice 2 ha un motivo che si può vedere sul cubo. Un quarto di giro sposta quattro cubetti d'angolo in un ciclo di lunghezza 4, quindi il segno della permutazione degli otto angoli è un omomorfismo dal gruppo del cubo su $\{\pm 1\}$. Il suo nucleo ha indice 2 e contiene $G'$ per la @prop:hom-abelianization, quindi il nucleo è $G'$.

::: check chk:solv-solvable
1. Scrivi la serie derivata di $D_4$ e di $\mathbb{Z}/2 \times S_3$.
2. $A_4 \times \mathbb{Z}/5$ è risolubile? E $A_5 \times \mathbb{Z}/2$?
3. Perché ogni termine di una serie a fattori abeliani contiene il termine corrispondente della serie derivata?
:::
