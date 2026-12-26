---
title: Unicità dei campi di spezzamento
source: content/A5-galois-theory/02-splitting-fields/05-splf-unique.md
source_hash: "30dcaacb"
translator: agent
reviewed_by: ""
---

La costruzione di Kronecker richiede delle scelte: quale fattore irriducibile usare per primo e quale radice chiamare $\alpha_1$. Su $\mathbb{Q}$ si potrebbero anche prendere le radici in $\mathbb{C}$. Questa sezione mostra che tutte queste scelte danno campi isomorfi. La dimostrazione ripete il @thm:splf-extension una volta per ogni radice, in tre passaggi:

1. si aggiunge una radice $\alpha$ di un fattore irriducibile $p$ di $f$ di grado almeno 2;
2. si estende $\sigma$ a $K(\alpha)$ tramite il @thm:splf-extension, in al più $\deg p$ modi;
3. si applica l'induzione a $L$ sul campo base più grande $K(\alpha)$, il cui grado $[L : K(\alpha)]$ è minore.

::: theorem thm:splf-uniqueness (Unicità dei campi di spezzamento)
Sia $\sigma \colon K \to K'$ un isomorfismo di campi e $f \in K[x]$ di grado almeno 1. Sia $L$ un campo di spezzamento di $f$ su $K$ e $L'$ un campo di spezzamento di $f^\sigma$ su $K'$. Allora:

1. $\sigma$ si estende a un isomorfismo $L \to L'$;
2. il numero degli isomorfismi $L \to L'$ che estendono $\sigma$ è al più $[L : K]$;
3. il numero è uguale a $[L : K]$ quando le radici di $f^\sigma$ in $L'$ sono distinte.
:::

::: proof
Per induzione su $[L : K]$. Se $[L : K] = 1$, allora $L = K$ e $f$ si spezza su $K$, come $c\prod(x - \alpha_i)$. Allora $f^\sigma = \sigma(c)\prod(x - \sigma(\alpha_i))$ si spezza su $K'$. Poiché $L'$ è generato su $K'$ dalle radici $\sigma(\alpha_i)$, si ha $L' = K'$. Quindi $\sigma$ stesso è l'unica estensione, e valgono tutte e tre le parti.

Sia $[L : K] > 1$. Qualche radice di $f$ in $L$ non sta in $K$, poiché $L$ è generato dalle radici. Il suo polinomio minimo $p$ è un fattore irriducibile di $f$ di grado $d \geq 2$. Scegliamo una radice $\alpha \in L$ di $p$. Il polinomio $p^\sigma$ divide $f^\sigma$, quindi si spezza su $L'$ (@prop:splf-split-factors). Siano $\alpha'_1, \dots, \alpha'_r$ le sue radici distinte in $L'$, quindi $1 \le r \le d$.

Per il @thm:splf-extension, ogni $\alpha'_j$ dà un isomorfismo $\tau_j \colon K(\alpha) \to K'(\alpha'_j)$ che estende $\sigma$. Ora $L$ è un campo di spezzamento di $f$ su $K(\alpha)$, poiché è generato su $K(\alpha)$ dalle stesse radici. Allo stesso modo $L'$ è un campo di spezzamento di $f^{\tau_j} = f^\sigma$ su $K'(\alpha'_j)$. Per la legge della torre, $[L : K(\alpha)] = [L : K]/d < [L : K]$. Quindi per induzione ogni $\tau_j$ si estende a un isomorfismo $L \to L'$, il che dimostra il punto 1. Inoltre si estende in al più $[L : K]/d$ modi, con uguaglianza quando le radici di $f^\sigma$ sono distinte.

Ogni isomorfismo $\rho \colon L \to L'$ che estende $\sigma$ manda $\alpha$ in una radice di $p^\sigma$, quindi estende esattamente un $\tau_j$. Dunque il numero di estensioni di $\sigma$ è al più
$$ r \cdot \frac{[L : K]}{d} \le d \cdot \frac{[L : K]}{d} = [L : K] . $$
Quando le radici di $f^\sigma$ sono distinte, lo sono anche quelle del suo fattore $p^\sigma$. Allora $r = d$, ogni disuguaglianza qui sopra è un'uguaglianza, e il numero è $[L : K]$.
:::

::: lean thm:splf-uniqueness
:::

::: corollary cor:splf-unique-over-k (Campi di spezzamento sullo stesso campo)
Due campi di spezzamento qualsiasi $L_1$ e $L_2$ di $f \in K[x]$ su $K$ sono isomorfi tramite un isomorfismo che fissa ogni elemento di $K$.
:::

::: proof
Applichiamo il @thm:splf-uniqueness con $K' = K$ e $\sigma$ l'identità, così che $f^\sigma = f$.
:::

::: lean cor:splf-unique-over-k
:::

Possiamo quindi parlare del campo di spezzamento di $f$ su $K$, purché ricordiamo che l'isomorfismo tra due copie non è unico. Per $f$ su $\mathbb{Q}$ prendiamo la copia dentro $\mathbb{C}$.

::: example ex:splf-two-routes (Due strade verso il campo di spezzamento di x³ − 2)
La costruzione di Kronecker può partire da una qualsiasi radice. Partendo da $\theta = \sqrt[3]{2}$ si ottiene la torre $\mathbb{Q} \subset \mathbb{Q}(\theta) \subset \mathbb{Q}(\theta, \omega)$. Partendo da $\omega\theta$ si ottiene $\mathbb{Q} \subset \mathbb{Q}(\omega\theta) \subset \mathbb{Q}(\omega\theta, \theta)$, che è lo stesso campo dentro $\mathbb{C}$. Partendo da una radice astratta $t$ di $x^3 - 2$ si ottiene il campo $K_2$ dell'@ex:splf-kronecker-cbrt2. Il corollario dice che $K_2 \cong \mathbb{Q}(\theta, \omega)$. Il teorema dice di più: esistono esattamente $6 = [K_2 : \mathbb{Q}]$ isomorfismi di questo tipo, poiché $x^3 - 2$ ha radici distinte.
:::

Il conteggio nel punto 2 è l'inizio della teoria di Galois. Quando $L' = L$, gli isomorfismi $L \to L$ che fissano $K$ formano un gruppo, e il punto 2 ne limita l'ordine. Quel gruppo è l'oggetto della sezione successiva.

::: pitfall pit:splf-not-canonical (L'isomorfismo non è canonico)
Due campi di spezzamento sono isomorfi, ma nessun isomorfismo è privilegiato. Il campo $\mathbb{Q}(\theta, \omega)$ ha sei isomorfismi in sé stesso che fissano $\mathbb{Q}$, e ciascuno di essi composto con un isomorfismo $K_2 \to \mathbb{Q}(\theta, \omega)$ dà un altro isomorfismo. Quindi «la» radice $t$ di $x^3 - 2$ in $K_2$ non corrisponde a una specifica radice cubica complessa. Può essere mandata in una qualsiasi delle tre.
:::

::: check chk:splf-unique
1. Nella dimostrazione, perché $L$ è un campo di spezzamento di $f$ su $K(\alpha)$?
2. Sia $f = (x^2 - 2)^2$. Quanti sono gli isomorfismi $\mathbb{Q}(\sqrt 2) \to \mathbb{Q}(\sqrt 2)$ che fissano $\mathbb{Q}$? Confronta con la limitazione del teorema.
3. Su $\mathbb{F}_2$, il polinomio $x^2 + x + 1$ ha come campo di spezzamento $\mathbb{F}_4$. Quanti sono gli isomorfismi $\mathbb{F}_4 \to \mathbb{F}_4$ che fissano $\mathbb{F}_2$?
:::
