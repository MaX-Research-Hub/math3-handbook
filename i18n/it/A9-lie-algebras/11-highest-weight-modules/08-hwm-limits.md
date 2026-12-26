---
title: Oltre la dimensione finita
source: content/A9-lie-algebras/11-highest-weight-modules/08-hwm-limits.md
source_hash: "a9e9049d"
translator: agent
reviewed_by: ""
---

I sottomoduli di un modulo di Verma di $\mathfrak{sl}_2$ sono a loro volta moduli di Verma. Anche per algebre di dimensione maggiore le applicazioni tra moduli di Verma sono note. Questa sezione dimostra i primi fatti ed enuncia i due teoremi principali.

## Applicazioni tra moduli di Verma

::: proposition prop:hwm-verma-injective (Le applicazioni sono iniettive) {lean="none: Mathlib has no Verma modules and no PBW theorem"}
Siano $\lambda, \mu \in H^*$. Ogni omomorfismo non nullo $M(\mu) \to M(\lambda)$ è iniettivo. Se ne esiste uno, allora $\mu \leq \lambda$.
:::

::: proof
Sia $\varphi$ un omomorfismo di questo tipo. Per la @prop:hwm-verma-free, $\varphi(v_\mu) = uv_\lambda$ con $u \in U(\mathfrak{n}^-)$. Poiché $v_\mu$ genera $M(\mu)$, si ha $u \neq 0$. Ogni elemento di $M(\mu)$ è della forma $u'v_\mu$ con $u' \in U(\mathfrak{n}^-)$, e la sua immagine è $u'uv_\lambda$. Se $u' \neq 0$, allora $u'u \neq 0$ per il @cor:pbw-domain, e l'immagine non è $0$. Il secondo enunciato vale perché $\mu$ è un peso di $M(\lambda)$.
:::

Per il @lem:hwm-simple-step applicazioni di questo tipo esistono quando $\lambda(h_\alpha)$ è un intero $\geq 0$ per una radice semplice $\alpha$: si ottiene $M(\lambda - (m + 1)\alpha) \subseteq M(\lambda)$ con $m = \lambda(h_\alpha)$. Per vedere lo schema, sia
$$ \rho = \tfrac12\sum_{\beta \in \Phi^+} \beta . $$ {#eq:hwm-rho}
Per $\mathfrak{sl}_2$ si ha $\rho = \tfrac12\alpha$, quindi $\rho(h) = 1$. Per $\mathfrak{sl}_3$ si ha $\rho = \alpha_1 + \alpha_2$, e $\rho(h_{\alpha_1}) = \rho(h_{\alpha_2}) = 2 - 1 = 1$.

In generale $\rho(h_\alpha) = 1$ per ogni radice semplice $\alpha$. Infatti $s_\alpha$ permuta le radici positive diverse da $\alpha$ (@lem:wgrp-simple-permutes) e manda $\alpha$ in $-\alpha$. Ne segue $s_\alpha(\rho) = \rho - \alpha$, e $\rho(h_\alpha) = 1$. Quindi il sottomodulo sopra ha peso massimo
$$ \lambda - (\lambda + \rho)(h_\alpha)\,\alpha = s_\alpha(\lambda + \rho) - \rho . $$ {#eq:hwm-dot}
Il secondo membro ha senso per ogni radice positiva $\alpha$. Per $\mathfrak{sl}_2$ è la riflessione $\lambda \mapsto -\lambda - 2$.

## Due teoremi

Siano $\lambda, \mu \in H^*$ e $\alpha \in \Phi^+$. Diciamo che $\mu$ è un passo sotto $\lambda$ se $(\lambda + \rho)(h_\alpha)$ è un intero $\geq 1$ e $\mu = s_\alpha(\lambda + \rho) - \rho$. Scriviamo $\mu \preceq \lambda$ se esiste una catena di passi di questo tipo da $\lambda$ a $\mu$, per varie radici $\alpha$. La catena può essere vuota.

Enunciamo due teoremi senza dimostrazione.

Il teorema di Verma [@verma1968] dice che se $\mu \preceq \lambda$, allora esiste un omomorfismo non nullo $M(\mu) \to M(\lambda)$, ed è unico a meno di un fattore. Per la @prop:hwm-verma-injective è iniettivo. Quindi $M(\lambda)$ contiene esattamente un sottomodulo isomorfo a $M(\mu)$.

Un teorema di Bernstein, Gelfand e Gelfand [@bernstein1971] dà il viceversa. Se esiste un omomorfismo non nullo $M(\mu) \to M(\lambda)$, allora $\mu \preceq \lambda$. Gli autori dimostrano di più. Ogni modulo di Verma ha una catena finita di sottomoduli con quozienti irriducibili. Ogni quoziente è un $L(\mu)$, e $L(\mu)$ compare in $M(\lambda)$ esattamente quando $\mu \preceq \lambda$.

Entrambi i teoremi valgono per ogni $\mathfrak{g}$ semisemplice su $\mathbb{C}$ e per tutti $\lambda, \mu \in H^*$. Le dimostrazioni si trovano in [@etingof2024, Lemma 15.9 e Teoremi 15.11 e 20.13]. L'@exr:hwm-verma-maps dimostra la parte di esistenza del teorema di Verma per $\mathfrak{sl}_3$.

::: example ex:hwm-six (Sei moduli di Verma in $M(0)$ per $\mathfrak{sl}_3$)
Sia $\mathfrak{g} = \mathfrak{sl}_3$ e $\lambda = 0$, quindi $\lambda + \rho = \rho = \alpha_1 + \alpha_2$. I passi con le tre riflessioni, ripetuti il più a lungo possibile, raggiungono i pesi
$$ 0, \quad -\alpha_1, \quad -\alpha_2, \quad -2\alpha_1 - \alpha_2, \quad -\alpha_1 - 2\alpha_2, \quad -2\alpha_1 - 2\alpha_2 . $$
Dopo lo scorrimento di $\rho$ questi sono le sei radici, quindi si tratta di sei pesi distinti. Per i due teoremi $M(0)$ contiene esattamente i sei moduli di Verma con questi pesi massimi. In $-2\alpha_1 - 2\alpha_2$ nessun $(\mu + \rho)(h_\alpha)$ è positivo, quindi $M(-2\alpha_1 - 2\alpha_2)$ è irriducibile.
:::

## La categoria di questi moduli

I moduli di Verma e i loro quozienti vivono in una categoria di moduli introdotta da Bernstein, Gelfand e Gelfand. È detta categoria $\mathcal{O}$. I suoi oggetti sono i $\mathfrak{g}$-moduli $V$ con tre proprietà [@etingof2024, Definizione 15.1].

- $V$ è generato da un numero finito di vettori.
- $V$ è la somma diretta dei suoi spazi di peso.
- Esistono $\lambda_1, \dots, \lambda_r \in H^*$, in numero finito, tali che ogni peso $\mu$ di $V$ soddisfa $\mu \leq \lambda_i$ per un certo $i$.

Per il @thm:hwm-structure ogni modulo di peso massimo è un oggetto, con $r = 1$.

Ogni oggetto irriducibile $V$ è uno degli $L(\lambda)$. Infatti la terza proprietà lascia solo un numero finito di pesi sopra un dato peso, quindi $V$ ha un peso massimo $\lambda$. Un vettore non nullo di $V_\lambda$ è un vettore di peso massimo che genera $V$.

## Algebre di dimensione infinita

La costruzione richiede una decomposizione come l'@eq:hwm-triangular, un teorema PBW e un ordine sui pesi. Non richiede che $\dim \mathfrak{g}$ sia finita. Le algebre di Kac-Moody hanno una decomposizione di questo tipo e possono avere un numero infinito di radici positive. Hanno moduli di Verma e quozienti irriducibili $L(\lambda)$ dello stesso tipo [@kac1990, Capitolo 9]. Se ne occupa il volume *Algebre di Kac-Moody*.

::: check chk:hwm-limits
1. Sia $\mathfrak{g} = \mathfrak{sl}_2$. Per quali $\lambda$ esiste un $\mu \neq \lambda$ con $\mu \preceq \lambda$? Confronta con la @prop:hwm-sl2-verma.
2. Per $\mathfrak{sl}_3$ sia $\lambda(h_{\alpha_1}) = \lambda(h_{\alpha_2}) = -\tfrac12$. Per quale radice positiva puoi fare un passo sotto $\lambda$, e quale peso raggiungi?
:::
