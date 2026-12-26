---
title: Torsione, moduli liberi e moduli ciclici
source: content/A4-rings/09-pid-modules/08-snf-corollaries.md
source_hash: "212016b7"
translator: agent
reviewed_by: ""
---

Il teorema di struttura risponde alla maggior parte delle domande su un modulo finitamente generato su un dominio a ideali principali. Questa sezione raccoglie le risposte che useremo nei capitoli successivi.

::: corollary cor:snf-torsion-free (I moduli privi di torsione sono liberi)
Un modulo finitamente generato su un dominio a ideali principali, senza elementi di torsione oltre a $0$, è libero.
:::

::: proof
Nel @thm:snf-structure ogni addendo $R/(d_i)$ con $d_i$ non invertibile ha l'elemento di torsione $1 + (d_i) \neq 0$, poiché $d_i \cdot 1 \in (d_i)$ e $d_i \neq 0$. Quindi un modulo privo di torsione ha $t = 0$, e $M \cong R^s$.
:::

::: lean cor:snf-torsion-free
:::

Entrambe le condizioni sono necessarie. Il modulo $\mathbb{Q}$ su $\mathbb{Z}$ non ha torsione, ma non è finitamente generato né libero (@prop:modh-q-not-free). L'ideale $(2, x)$ di $\mathbb{Z}[x]$ non ha torsione ed è finitamente generato, ma $\mathbb{Z}[x]$ non è un dominio a ideali principali e l'ideale non è libero (@pit:snf-not-pid).

::: corollary cor:snf-torsion-split (La parte di torsione si stacca)
Sia $M$ un modulo finitamente generato su un dominio a ideali principali $R$. Allora $M_{\mathrm{tors}}$ è un sottomodulo finitamente generato, $M / M_{\mathrm{tors}}$ è libero di rango $s$, e $M \cong M_{\mathrm{tors}} \oplus R^s$.
:::

::: proof
La dimostrazione del @thm:snf-uniqueness ha trovato $M_{\mathrm{tors}} \cong R/(d_1) \oplus \dots \oplus R/(d_t)$ e $M / M_{\mathrm{tors}} \cong R^s$. La successione $0 \to M_{\mathrm{tors}} \to M \to R^s \to 0$ si spezza per la @prop:modh-free-splits, poiché $R^s$ è libero.
:::

Il sottomodulo di torsione è determinato da $M$, ma un complemento libero non lo è. La @fig:snf-torsion-free mostra $M = \mathbb{Z} \oplus \mathbb{Z}/6$. Il sottomodulo di torsione è $0 \oplus \mathbb{Z}/6$. Sia $\mathbb{Z}(1, 0)$ sia $\mathbb{Z}(1, 1)$ sono complementi di esso, e sono sottomoduli diversi.

::: figure fig:snf-torsion-free {fig=a4-snf-torsion-free width=0.85}
Il modulo $\mathbb{Z} \oplus \mathbb{Z}/6$ come sei righe orizzontali di interi, la riga $b$ per la classe $b$ modulo $6$, per $a$ da $0$ a $8$. Il sottomodulo di torsione è la colonna $a = 0$. A sinistra: il complemento $\mathbb{Z}(1, 0)$ è la riga $b = 0$. A destra: il complemento $\mathbb{Z}(1, 1)$ sale di una riga a ogni passo e riprende dalla riga $5$ alla riga $0$. Ciascuno dei due interseca la colonna $a = 0$ solo in $(0, 0)$.
:::

Il teorema di struttura fornisce anche il numero minimo di generatori. Su un campo è la dimensione. Su un dominio a ideali principali si ottiene una limitazione inferiore passando a un campo. Per un elemento irriducibile $p$, il quoziente $M / pM$ è uno spazio vettoriale su $R/(p)$, e un insieme di generatori di $M$ va in un insieme di generatori di $M/pM$.

::: proposition prop:snf-generators (Il numero minimo di generatori)
Sia $M \cong R^s \oplus R/(d_1) \oplus \dots \oplus R/(d_t)$ come nel @thm:snf-structure. Allora $M$ può essere generato da $s + t$ elementi, e non da meno.
:::

::: proof
Le immagini della base standard di $R^s$ e di $1$ in ogni $R/(d_i)$ generano $M$, quindi $s + t$ elementi bastano.

Supponiamo $t \geq 1$. Allora $d_1$ non è un elemento invertibile, quindi ha un fattore irriducibile $p$, e $p$ divide ogni $d_i$. Abbiamo $pR^s = (p)^s$, quindi $R^s / pR^s \cong (R/(p))^s$. Per un singolo addendo, $p(R/(d_i)) = (p)/(d_i)$ poiché $(d_i) \subseteq (p)$, e quindi $(R/(d_i)) / p(R/(d_i)) \cong R/(p)$ per il terzo teorema di isomorfismo. Quindi $M / pM \cong (R/(p))^{s+t}$, uno spazio vettoriale di dimensione $s + t$ sul campo $R/(p)$. Se $m_1, \dots, m_k$ generano $M$, le loro classi generano $M/pM$, quindi $k \geq s + t$. Se $t = 0$ e $R$ non è un campo, prendiamo un irriducibile qualsiasi $p$; lo stesso conteggio dà $k \geq s$. Se $t = 0$ e $R$ è un campo, allora $M \cong R^s$ è uno spazio vettoriale di dimensione $s$, quindi di nuovo $k \geq s$.
:::

::: corollary cor:snf-cyclic-test (Quando un modulo è ciclico)
Un modulo finitamente generato su un dominio a ideali principali è ciclico esattamente quando $s + t \leq 1$ nel @thm:snf-structure, cioè quando è isomorfo a $R$ oppure a $R/(d)$ per un certo $d$. In particolare, $\mathbb{Z}/m \oplus \mathbb{Z}/n$ è ciclico esattamente quando $\gcd(m, n) = 1$.
:::

::: proof
La prima affermazione è la @prop:snf-generators con $s + t \leq 1$. Per la seconda, sia $g = \gcd(m, n)$ e $l = \operatorname{lcm}(m, n)$. La forma normale di Smith di $\operatorname{diag}(m, n)$ è $\operatorname{diag}(g, l)$ per la @prop:snf-minors, poiché $\Delta_1 = g$ e $\Delta_2 = mn$. Quindi $\mathbb{Z}/m \oplus \mathbb{Z}/n \cong \mathbb{Z}/g \oplus \mathbb{Z}/l$. Se $g = 1$ questo è $\mathbb{Z}/l$, che è ciclico. Se $g > 1$ ci sono due fattori invarianti, $t = 2$, e il gruppo non è ciclico.
:::

::: example ex:snf-generators (Contare i generatori)
1. Il gruppo $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ ha fattori invarianti $2, 12$, quindi richiede $2$ generatori. Modulo $p = 2$ si ottiene $(\mathbb{Z}/2)^2$. Modulo $p = 3$ si ottiene solo $\mathbb{Z}/3$, quindi la limitazione ottenuta da un singolo primo può essere minore di $s + t$. Il primo giusto è un primo che divide $d_1$.
2. Il modulo $\mathbb{Q}[x]/(x^2) \oplus \mathbb{Q}[x]/(x - 1)$ è ciclico su $\mathbb{Q}[x]$, poiché $x^2$ e $x - 1$ sono coprimi. È isomorfo a $\mathbb{Q}[x]/(x^3 - x^2)$, generato da $1$. Come spazio vettoriale su $\mathbb{Q}$ richiede $3$ generatori.
3. Un sottomodulo può richiedere più generatori del modulo stesso. Su $R = \mathbb{Z}$ questo non accade: un sottogruppo di $\mathbb{Z}^n$ è libero di rango al più $n$ per il @thm:snf-submodule-free. Su $\mathbb{Z}[x]$ l'anello è generato da $1$, ma il suo ideale $(2, x)$ richiede $2$ generatori.
:::

::: check chk:snf-corollaries
1. Quali tra $\mathbb{Z}/10 \oplus \mathbb{Z}/21$, $\mathbb{Z}/10 \oplus \mathbb{Z}/15$ e $\mathbb{Z} \oplus \mathbb{Z}/2$ sono ciclici?
2. Trova il numero minimo di generatori di $\mathbb{Z}/2 \oplus \mathbb{Z}/4 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}/9 \oplus \mathbb{Z}$.
3. In $M = \mathbb{Z} \oplus \mathbb{Z}/2$, indica due sottomoduli diversi $F$ tali che $M = M_{\mathrm{tors}} \oplus F$.
:::
