---
title: Cardinali inaccessibili
source: content/F3-set-theory/10-cumulative-hierarchy/05-cum-inaccessible.md
source_hash: "6d8ddf1f"
translator: agent
reviewed_by: ""
---

Lo stadio $V_{\omega + \omega}$ non soddisfa l'assioma di rimpiazzamento perché un insieme di cardinalità $\aleph_0$ ha un'immagine che esce dallo stadio. Uno stadio $V_\kappa$ è chiuso rispetto al rimpiazzamento quando i suoi elementi sono insiemi piccoli e $\kappa$ non si raggiunge con meno di $\kappa$ passi. I cardinali con queste proprietà sono i cardinali inaccessibili.

::: definition def:cum-inaccessible (Cardinale inaccessibile)
Un cardinale $\kappa$ è un **cardinale inaccessibile** se è più che numerabile, regolare (@def:cof-regular) e un limite forte (@def:cof-strong-limit): $2^\mu < \kappa$ per ogni cardinale $\mu < \kappa$.
:::

::: lean def:cum-inaccessible
:::

Il cardinale $\aleph_0$ è regolare ed è un limite forte, ma è numerabile; la definizione richiede di più. Sotto l'ipotesi del continuo generalizzata, $2^\mu = \mu^+$ per ogni $\mu$ infinito, quindi ogni cardinale limite è un limite forte. Senza di essa, un cardinale più che numerabile che è regolare e limite, ma non per forza limite forte, si dice *debolmente inaccessibile*.

*Gli stadi sotto un inaccessibile sono piccoli.* Sia $\kappa$ inaccessibile. Mostriamo che $|V_\alpha| < \kappa$ per ogni $\alpha < \kappa$, per induzione su $\alpha$. Per $\alpha = 0$, lo stadio è vuoto. Se $|V_\alpha| = \mu < \kappa$, allora $|V_{\alpha + 1}| = 2^\mu < \kappa$, poiché $\kappa$ è un limite forte. Se $\alpha < \kappa$ è un limite, allora $V_\alpha$ è un'unione di $|\alpha| < \kappa$ insiemi, ciascuno di cardinalità minore di $\kappa$. Le cardinalità hanno un estremo superiore minore di $\kappa$ (@lem:cof-bounded), quindi l'unione ha cardinalità minore di $\kappa$ per il @thm:crd-union-bound. Ogni $x \in V_\kappa$ appartiene a qualche $V_\alpha$ con $\alpha < \kappa$, quindi $x \subseteq V_\alpha$ e $|x| < \kappa$. Infine, $V_\kappa$ è un'unione di $\kappa$ insiemi di cardinalità minore di $\kappa$, e contiene $\kappa$, quindi $|V_\kappa| = \kappa$.

::: theorem thm:cum-inaccessible-model (Modelli di Zermelo)
Se $\kappa$ è un cardinale inaccessibile, allora $V_\kappa$ è un modello di ZFC.
:::

::: proof
Poiché $\kappa$ è un ordinale limite maggiore di $\omega$, la @prop:cum-zermelo-model dà tutti gli assiomi tranne il rimpiazzamento. Sia $x \in V_\kappa$ e sia $F$ una funzione da $x$ in $V_\kappa$ definita da una formula in $V_\kappa$. L'immagine di $F$ è un insieme per il rimpiazzamento in $V$, e mostriamo che appartiene a $V_\kappa$. Per ogni $y \in x$, sia $\alpha_y = \operatorname{rank}(F(y)) < \kappa$. Come abbiamo mostrato sopra, $|x| < \kappa$. Un insieme di meno di $\kappa$ ordinali minori di $\kappa$ è limitato in $\kappa$, poiché $\kappa$ è regolare (@lem:cof-bounded). Quindi esiste $\beta < \kappa$ con $\alpha_y < \beta$ per ogni $y \in x$. Allora l'immagine di $F$ è un sottoinsieme di $V_\beta$, ed è un elemento di $V_{\beta + 1} \subseteq V_\kappa$.
:::

La @fig:cum-inaccessible mostra lo schema. Sotto $\kappa$, l'universo è una copia piccola dell'intero: un modello di ZFC che è un insieme. Questo ha un prezzo.

::: figure fig:cum-inaccessible {fig=f3-cum-inaccessible width=0.75}
L'universo tagliato all'altezza di un cardinale inaccessibile $\kappa$. La parte $V_\kappa$, in colore, è un modello di ZFC. Ogni stadio $V_\alpha$ con $\alpha < \kappa$ ha meno di $\kappa$ elementi, quindi nessun insieme di $V_\kappa$ raggiunge il livello $\kappa$.
:::

*ZFC non dimostra che esistano cardinali inaccessibili, se ZFC è coerente.* Supponiamo che ZFC dimostri che esiste un inaccessibile $\kappa$. Allora ZFC dimostra che l'insieme $V_\kappa$ è un modello di ZFC, per il @thm:cum-inaccessible-model. Una teoria che ha un modello è coerente, e ZFC dimostra anche questo fatto. Quindi ZFC dimostra la propria coerenza. Per il secondo teorema d'incompletezza di Gödel (@thm:inc-second), ZFC sarebbe allora incoerente. Quindi, se ZFC è coerente, non dimostra che esistano cardinali inaccessibili.

Anche l'enunciato «non esistono cardinali inaccessibili» è coerente con ZFC, se ZFC lo è. Se un modello di ZFC non ha alcun cardinale inaccessibile, abbiamo finito. Altrimenti sia $\kappa$ il suo più piccolo cardinale inaccessibile. Allora $V_\kappa$ contiene tutti i sottoinsiemi dei suoi elementi, quindi calcola correttamente insiemi delle parti e cofinalità sotto $\kappa$. Quindi $V_\kappa$ è un modello di ZFC in cui nessun cardinale è inaccessibile. L'enunciato «esiste un cardinale inaccessibile» è il primo degli assiomi dei *grandi cardinali*, che F9 ritrova tra i modelli di ZFC.

::: check chk:cum-inaccessible
1. Perché $\aleph_\omega$ non è inaccessibile? Perché $\aleph_1$ non è inaccessibile?
2. Se $\kappa$ è inaccessibile, $\mathbb{R}$ è un elemento di $V_\kappa$? E $V_{\omega + \omega}$?
3. Dove la dimostrazione del @thm:cum-inaccessible-model usa il fatto che $\kappa$ è regolare? E il fatto che è un limite forte?
:::
