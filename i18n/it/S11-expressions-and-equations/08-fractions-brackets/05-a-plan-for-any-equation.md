---
title: Un piano per qualsiasi equazione
source: content/S11-expressions-and-equations/08-fractions-brackets/05-a-plan-for-any-equation.md
source_hash: "869e9516"
translator: agent
reviewed_by: ""
---

Ora hai uno strumento per ogni cosa che può rendere difficile un'equazione: frazioni, decimali, parentesi e la lettera in entrambi i membri. Metti gli strumenti in un ordine fisso e ottieni un piano. La @fig:fra-plan mostra il piano come una catena di passi, con un esempio lungo accanto.

::: figure fig:fra-plan {fig=s11-fra-plan width=0.8}
Il piano come catena di cinque passi e una verifica. Accanto a ogni passo c'è l'equazione dopo quel passo, per l'esempio $\frac{x - 1}{2} - \frac{x - 3}{3} = 2 - \frac{x}{6}$. La verifica sostituisce $x = \frac{9}{2}$ nell'equazione iniziale, e i due membri valgono $\frac{5}{4}$.
:::

::: algorithm alg:fra-plan (Un piano per un'equazione di primo grado)
Per risolvere un'equazione di primo grado con frazioni, decimali o parentesi:

1. Elimina i denominatori e i decimali: moltiplica ogni termine per un multiplo comune dei denominatori.
2. Sviluppa le parentesi. Attenzione al segno davanti a ogni parentesi.
3. Riduci i termini simili in ogni membro.
4. Porta i termini con $x$ in un membro e i numeri nell'altro.
5. Dividi entrambi i membri per il coefficiente di $x$.
6. Verifica la risposta nell'equazione iniziale, non in una successiva.
:::

Ognuno dei primi cinque passi dà un'equazione equivalente, quindi l'ultima equazione ha le stesse soluzioni della prima. La verifica scopre gli errori di calcolo. Falla nell'equazione iniziale, perché un errore nel passo 2 si nasconde anche in ogni equazione successiva.

::: example ex:fra-plan-long (Ogni passo del piano)
Risolvi $\frac{x - 1}{2} - \frac{x - 3}{3} = 2 - \frac{x}{6}$.

I denominatori sono 2, 3 e 6. Il loro minimo comune multiplo è 6.

$$
\begin{aligned} \frac{x - 1}{2} - \frac{x - 3}{3} &= 2 - \frac{x}{6} && \text{l'equazione} \\ 3(x - 1) - 2(x - 3) &= 12 - x && \text{passo 1: moltiplica ogni termine per } 6 \\ 3x - 3 - 2x + 6 &= 12 - x && \text{passo 2: sviluppa, } -2 \cdot (-3) = 6 \\ x + 3 &= 12 - x && \text{passo 3: riduci i termini simili} \\ 2x &= 9 && \text{passo 4: aggiungi } x\text{, togli } 3 \\ x &= \tfrac{9}{2} && \text{passo 5: dividi per } 2 \end{aligned}
$$

Passo 6, la verifica. Per $x = \frac{9}{2}$ il primo membro è $\frac{7/2}{2} - \frac{3/2}{3} = \frac{7}{4} - \frac{1}{2} = \frac{5}{4}$. Il secondo membro è $2 - \frac{9}{12} = 2 - \frac{3}{4} = \frac{5}{4}$. I due membri coincidono, quindi $x = \frac{9}{2}$.

Copri la parte destra di ogni riga e rifai i passi su un foglio. Nel passo 1, controlla che anche il 2 a destra sia moltiplicato e che i numeratori conservino le parentesi.
:::

Il piano funziona anche quando l'equazione mescola decimali e frazioni. Li elimini insieme, in un solo passo, con un solo multiplo.

::: example ex:fra-plan-mixed (Decimali e frazioni insieme)
Risolvi $0.5(x + 4) = \frac{x + 14}{4}$. Il numero $0.5$ è $\frac{1}{2}$, quindi i denominatori sono 2 e 4, e moltiplichi per 4.

$$
\begin{aligned} 0.5(x + 4) &= \frac{x + 14}{4} && \text{l'equazione} \\ 2(x + 4) &= x + 14 && \text{passo 1: moltiplica per } 4 \\ 2x + 8 &= x + 14 && \text{passo 2: sviluppa} \\ x &= 6 && \text{passo 4: togli } x \text{ e } 8 \end{aligned}
$$

Verifica: $0.5 \cdot 10 = 5$ e $\frac{20}{4} = 5$.
:::

::: remark rem:fra-skip (Salta un passo che non ti serve)
Il piano è un elenco di strumenti, non un obbligo: non servono sempre tutti. In $3x + 4 = 19$ non c'è nulla da eliminare, sviluppare o ridurre, quindi parti dal passo 4. In $4(x + 1) = 20$ dividere subito è più veloce. A volte tutte le lettere spariscono al passo 4. Allora l'equazione è vera per ogni numero, oppure per nessuno. Il Capitolo 12 studia queste equazioni, tra cui le [[identity>|identità]].
:::

::: check chk:fra-plan
1. Risolvi $\frac{2(x - 1)}{3} = \frac{x + 4}{2}$ con il piano. Indica ogni passo.
2. Quali passi del piano ti servono per $3x + 4 = 19$?
3. Risolvi $0.2(x - 5) = \frac{x}{10}$.
:::
