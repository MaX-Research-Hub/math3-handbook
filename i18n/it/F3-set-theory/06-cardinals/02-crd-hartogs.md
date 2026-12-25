---
title: Il teorema di Hartogs e gli aleph
source: content/F3-set-theory/06-cardinals/02-crd-hartogs.md
source_hash: "90b7a23c"
translator: agent
reviewed_by: ""
---

Esiste un ordinale più che numerabile? Il teorema di Cantor dà un insieme più che numerabile, $\mathcal{P}(\omega)$, ma nessun buon ordinamento su di esso. Questa sezione costruisce, per ogni insieme $A$, un ordinale che non si inietta in $A$. La dimostrazione usa il rimpiazzamento e nessuna scelta. Con esso elenchiamo in ordine i cardinali infiniti, come gli aleph.

## Il numero di Hartogs

::: definition def:crd-hartogs (Numero di Hartogs)
Il **numero di Hartogs** $h(A)$ di un insieme $A$ è il più piccolo ordinale che non si inietta in $A$.
:::

::: lean def:crd-hartogs
:::

La definizione ha senso una volta che si sa che un ordinale così esiste. Per un insieme finito $A$ con $n$ elementi, $h(A) = n + 1$. Per $A = \omega$, $h(A)$ è il più piccolo ordinale più che numerabile.

::: theorem thm:crd-hartogs (Teorema di Hartogs)
Per ogni insieme $A$ esiste un ordinale che non si inietta in $A$. Il numero di Hartogs $h(A)$ è l'insieme degli ordinali che si iniettano in $A$, ed è un cardinale. La dimostrazione non usa l'assioma della scelta.
:::

::: proof
Sia $W$ l'insieme delle coppie $(B, R)$ tali che $B \subseteq A$ e $R \subseteq B \times B$ è un buon ordinamento su $B$. È un insieme, per separazione da $\mathcal{P}(A) \times \mathcal{P}(A \times A)$. Ogni coppia in $W$ ha un tipo d'ordine, per il @thm:wo-ordinal-type, e il rimpiazzamento dà l'insieme

$$
H = \{\operatorname{type}(B, R) : (B, R) \in W\}.
$$

Un ordinale $\alpha$ sta in $H$ esattamente quando si inietta in $A$. Se $f \colon \alpha \to A$ è iniettiva, allora l'immagine $B = f[\alpha]$ con l'ordine trasportato tramite $f$ è un sottoinsieme ben ordinato di tipo $\alpha$. Viceversa, se $\alpha$ è il tipo di $(B, R)$, allora l'isomorfismo da $\alpha$ su $B$ è un'iniezione in $A$.

$H$ è un insieme di ordinali, ed è chiuso verso il basso: se $\beta < \alpha$ e $\alpha$ si inietta in $A$, allora anche $\beta \subseteq \alpha$ lo è. Quindi $H$ è un insieme transitivo di ordinali, cioè un ordinale (@def:wo-ordinal). Nessun ordinale è elemento di sé stesso, quindi $H \notin H$, e $H$ non si inietta in $A$. Ogni ordinale minore di $H$ sta in $H$ ed si inietta in $A$. Quindi $H$ è il più piccolo ordinale che non si inietta in $A$, e $H = h(A)$.

Supponiamo che qualche $\beta < h(A)$ sia in biiezione con $h(A)$. Allora $h(A) \approx \beta$, e $\beta$ si inietta in $A$, quindi $h(A)$ si inietterebbe in $A$. Questo è falso, quindi $h(A)$ è un ordinale iniziale.
:::

::: lean thm:crd-hartogs
:::

La @fig:crd-hartogs mostra l'idea. I tipi d'ordine dei sottoinsiemi ben ordinati di $A$ riempiono un segmento iniziale degli ordinali, e $h(A)$ è il primo ordinale dopo di esso. Il passo che richiede attenzione è l'insieme $H$. La classe di tutti i buoni ordinamenti che si iniettano in $A$ non è un insieme, ma ciascuno di essi è isomorfo a un buon ordinamento di un sottoinsieme di $A$, e questi ultimi formano un insieme.

::: figure fig:crd-hartogs {fig=f3-crd-hartogs width=0.8}
Il numero di Hartogs di un insieme $A$. Ogni sottoinsieme ben ordinato $W$ di $A$ ha un tipo d'ordine, e questi tipi d'ordine formano un segmento iniziale degli ordinali. Il numero di Hartogs $h(A)$ è il più piccolo ordinale dopo tutti questi, quindi non si inietta in $A$.
:::

Se $A$ ha un buon ordinamento, allora $|A| < h(A)$, e nessun cardinale sta strettamente fra i due. Se $|A| < \kappa$, allora $\kappa$ non si inietta in $A$ per la @prop:crd-compare, quindi $h(A) \le \kappa$. Quindi $h(\kappa)$ è il più piccolo cardinale maggiore di $\kappa$. Scriviamo $\kappa^+ = h(\kappa)$, il *cardinale successore* di $\kappa$.

## Gli aleph

La ricorsione transfinita del Capitolo 4, il @thm:tfr-recursion, con tre casi come nella @prop:tfr-three-cases, dà ora in ordine i cardinali infiniti.

::: definition def:crd-aleph (Aleph)
Per ricorsione sull'ordinale $\alpha$, poni

1. $\omega_0 = \omega$;
2. $\omega_{\alpha + 1} = \omega_\alpha^+ = h(\omega_\alpha)$;
3. $\omega_\lambda = \sup \{\omega_\alpha : \alpha < \lambda\}$ per un ordinale limite $\lambda$.

Il cardinale $\omega_\alpha$ si scrive anche $\aleph_\alpha$, ed è l'**aleph** di indice $\alpha$.
:::

::: lean def:crd-aleph
:::

I due nomi $\omega_\alpha$ e $\aleph_\alpha$ indicano un unico insieme. Scriviamo $\omega_\alpha$ quando lo usiamo come ordinale, per esempio come dominio di una successione, e $\aleph_\alpha$ quando lo usiamo come cardinalità. La @fig:crd-cardinal-line mostra i primi tre sulla retta degli ordinali.

::: figure fig:crd-cardinal-line {fig=f3-crd-cardinal-line width=1}
Gli ordinali su una retta, con gli ordinali iniziali $\omega$, $\omega_1$ e $\omega_2$ segnati. Tra $\omega$ e $\omega_1$ stanno gli ordinali infiniti numerabili, come $\omega + 1$, $\omega \cdot 2$, $\omega^2$ e $\omega^\omega$. Tra $\omega_1$ e $\omega_2$ stanno gli ordinali di cardinalità $\aleph_1$.
:::

::: proposition prop:crd-alephs (Gli aleph elencano i cardinali infiniti)
1. Ogni $\omega_\alpha$ è un cardinale infinito, e $\alpha < \beta$ implica $\omega_\alpha < \omega_\beta$.
2. L'applicazione $\alpha \mapsto \omega_\alpha$ è una funzione normale.
3. Ogni cardinale infinito è $\omega_\alpha$ per un solo $\alpha$.
:::

::: proof
1. Per induzione su $\alpha$, con i tre casi. L'ordinale $\omega$ è un cardinale infinito, e $h(\omega_\alpha)$ è un cardinale maggiore di $\omega_\alpha$ per il @thm:crd-hartogs. Per un limite $\lambda$, sia $\beta < \omega_\lambda$ e supponiamo che $\beta \approx \omega_\lambda$. Allora $\beta < \omega_\alpha$ per un certo $\alpha < \lambda$. Ora $\omega_{\alpha + 1} \subseteq \omega_\lambda$ si inietta in $\beta \subseteq \omega_\alpha$, in contraddizione con la scelta di $\omega_{\alpha + 1}$ come $h(\omega_\alpha)$. Quindi $\omega_\lambda$ è un cardinale. L'applicazione è strettamente crescente perché $\omega_\alpha < \omega_{\alpha + 1}$, e nei limiti prende gli estremi superiori.

2. È strettamente crescente per il punto 1, e continua per il caso 3 della definizione. Questa è la @def:tfr-normal.

3. Sia $\kappa$ un cardinale infinito. Una funzione strettamente crescente di ordinali soddisfa $\alpha \le \omega_\alpha$, per induzione, quindi $\kappa \le \omega_\kappa$. Sia $\alpha$ il più piccolo ordinale con $\kappa \le \omega_\alpha$. Se $\alpha = 0$, allora $\kappa = \omega$. Se $\alpha = \gamma + 1$, allora $\omega_\gamma < \kappa$. Quindi $\kappa$ non si inietta in $\omega_\gamma$, per la @prop:crd-compare, e $h(\omega_\gamma) \le \kappa$. Quindi $\kappa = \omega_\alpha$. Se $\alpha$ è un limite, allora $\omega_\gamma < \kappa$ per ogni $\gamma < \alpha$, quindi $\omega_\alpha \le \kappa$, e di nuovo $\kappa = \omega_\alpha$. L'indice è unico, per il punto 1.
:::

::: lean prop:crd-alephs
:::

Il punto 2 e il teorema del punto fisso del Capitolo 4, il @thm:tfr-fixed-point, danno un cardinale $\kappa$ con $\aleph_\kappa = \kappa$. Il più piccolo è l'estremo superiore di $\omega$, $\omega_\omega$, $\omega_{\omega_\omega}$ e così via. Un cardinale così ha sotto di sé $\kappa$ cardinali.

## Il primo ordinale più che numerabile

L'ordinale $\omega_1 = h(\omega)$ è l'insieme degli ordinali che si iniettano in $\omega$, cioè l'insieme degli ordinali numerabili. È il più piccolo ordinale più che numerabile. Ogni ordinale numerabile, come $\omega^\omega$ o $\varepsilon_0$ del Capitolo 5, è minore di $\omega_1$. Il Capitolo 3 ha mostrato che ogni ordinale numerabile è il tipo d'ordine di un sottoinsieme di $\mathbb{Q}$ (@thm:wo-countable-in-q). Quindi $\omega_1$ è anche l'insieme dei tipi d'ordine dei sottoinsiemi ben ordinati di $\mathbb{Q}$.

Il cardinale $\aleph_1$ è il più piccolo cardinale più che numerabile. L'insieme $\mathbb{R}$ è più che numerabile, quindi $\aleph_1 \le |\mathbb{R}|$ non appena $\mathbb{R}$ ha un buon ordinamento. L'ipotesi del continuo di F1, il @rem:card-continuum-hypothesis, afferma che $|\mathbb{R}| = \aleph_1$. ZFC non dimostra né questo enunciato né la sua negazione.

::: example ex:crd-omega-one-limit (Una successione numerabile in $\omega_1$ è limitata)
Siano $\alpha_0, \alpha_1, \alpha_2, \dots$ ordinali numerabili. Il loro estremo superiore è l'unione $\bigcup_n \alpha_n$, un'unione numerabile di insiemi numerabili. Scegliendo una biiezione $f_n \colon \omega \to \alpha_n$ per ogni $n$, si vede che è numerabile, per la dimostrazione della @prop:card-countable-union. Quindi l'estremo superiore è un ordinale numerabile, e sta sotto $\omega_1$. Il Capitolo 8 chiama questa proprietà di $\omega_1$ regolarità.
:::

::: check chk:crd-hartogs
1. Quanto vale $h(\{a, b, c\})$? Quanto vale $h(\omega + 5)$?
2. Perché l'insieme $H$ nella dimostrazione del @thm:crd-hartogs è un ordinale?
3. $\omega_\omega$ è un cardinale successore? È un ordinale limite?
:::
