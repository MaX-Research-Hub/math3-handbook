---
title: "Dimostrare identità"
source: content/S19-trigonometry/08-identities/03-idn-proving.md
source_hash: "39b9f04f"
translator: agent
reviewed_by: ""
---

In S11 un'identità è un'equazione soddisfatta da ogni numero, come $2(x + 3) = 2x + 6$. Le equazioni con la tangente o con le frazioni presentano un problema: alcuni numeri non appartengono al loro dominio. In questa sezione fissiamo il significato di identità goniometrica e vediamo come dimostrarne una e come mostrare che un'equazione non lo è.

## Che cos'è un'identità

::: definition def:idn-identity (Identità goniometrica)
Considera un'equazione tra due espressioni in una variabile $x$, costruita con il seno, il coseno, la tangente e le operazioni dell'algebra. È un'**identità goniometrica** se vale per ogni numero reale $x$ per cui entrambi i membri sono definiti.
:::

Quindi $\sin^2 x + \cos^2 x = 1$ è un'identità goniometrica, ed entrambi i membri sono definiti per ogni $x$. Anche l'equazione $1 + \tan^2 x = \frac{1}{\cos^2 x}$ è un'identità goniometrica. Entrambi i membri sono definiti esattamente quando $\cos x \ne 0$, e lì l'uguaglianza vale per il @cor:idn-tangent. Quando scriviamo un'identità, spesso ne indichiamo il dominio: «per ogni $x$ con $\cos x \ne 0$».

Un'equazione non è un'identità se esiste un numero $x$ per cui entrambi i membri sono definiti ma sono diversi. Un tale numero è un controesempio. Un solo controesempio basta a confutare un'equazione.

::: example ex:idn-not (Non è un'identità)
È $\sin 2x = 2\sin x$ un'identità?

Per $x = \frac{\pi}{2}$ il primo membro è $\sin\pi = 0$ e il secondo è $2\sin\frac{\pi}{2} = 2$. Quindi non è un'identità. La @fig:idn-sample mostra i due grafici. Si incontrano in 0, $\pi$ e $2\pi$, quindi un controllo su questi tre numeri non rivelerebbe alcuna differenza.
:::

::: figure fig:idn-sample {fig=s19-idn-sample width=0.7}
I grafici di $y = \sin 2x$ (continuo) e $y = 2\sin x$ (tratteggiato). Coincidono in $0$, $\pi$ e $2\pi$, e differiscono in tutti gli altri punti di $(0, 2\pi)$.
:::

Un controllo con la calcolatrice su alcuni numeri può mostrare che un'equazione è falsa. Non può mai mostrare che un'equazione è un'identità, perché i numeri da controllare sono infiniti. Ma un controllo è utile prima di iniziare una dimostrazione: se l'equazione non vale per $x = 1$, non c'è nulla da dimostrare.

## Come dimostrare un'identità

La dimostrazione di un'identità è una catena di espressioni uguali che passa da un membro all'altro. Ogni passaggio usa l'algebra oppure un'identità che già conosciamo, come @eq:idn-pythagorean o una regola della @prop:rad-symmetry. Le strade più comuni sono tre:

1. parti dal membro più complesso e trasformalo, passo dopo passo, nell'altro membro;
2. trasforma separatamente entrambi i membri nella stessa terza espressione;
3. dimostra che la differenza tra i due membri è 0.

In ogni passaggio, di' quale regola usi. Scrivi le frazioni con un denominatore comune e sostituisci $\tan x$ con $\frac{\sin x}{\cos x}$ quando non vedi altro modo.

::: example ex:idn-square (Da un membro all'altro)
Dimostra che $(\sin x + \cos x)^2 = 1 + 2\sin x\cos x$ per ogni $x$.

Parti dal membro di sinistra e usa il quadrato di una somma @thm:sp-square-sum:
$$ (\sin x + \cos x)^2 = \sin^2 x + 2\sin x\cos x + \cos^2 x = 1 + 2\sin x\cos x . $$
L'ultimo passaggio è @eq:idn-pythagorean.
:::

::: example ex:idn-fourth-power (Una differenza di quadrati)
Dimostra che $\sin^4 x - \cos^4 x = \sin^2 x - \cos^2 x$ per ogni $x$.

Per la differenza di due quadrati, il membro di sinistra è
$$ (\sin^2 x - \cos^2 x)(\sin^2 x + \cos^2 x) = (\sin^2 x - \cos^2 x) \cdot 1 . $$
:::

::: example ex:idn-fraction (Frazioni e relativo dominio)
Dimostra che
$$ \frac{1 - \cos x}{\sin x} = \frac{\sin x}{1 + \cos x} $$
per ogni $x$ con $\sin x \ne 0$.

Prima il dominio. Il membro di sinistra richiede $\sin x \ne 0$. Il membro di destra richiede $\cos x \ne -1$. Se $\sin x \ne 0$, allora $\cos^2 x = 1 - \sin^2 x < 1$, quindi $\cos x \ne -1$. Quindi entrambi i membri sono definiti esattamente quando $\sin x \ne 0$. Per tali $x$, moltiplica il membro di sinistra per $\frac{1 + \cos x}{1 + \cos x}$, che vale 1:
$$ \frac{1 - \cos x}{\sin x} = \frac{(1 - \cos x)(1 + \cos x)}{\sin x\,(1 + \cos x)} = \frac{\sin^2 x}{\sin x\,(1 + \cos x)} = \frac{\sin x}{1 + \cos x} . $$
Il passaggio intermedio usa la terza forma dell'identità fondamentale. L'ultimo passaggio divide per $\sin x \ne 0$.
:::

::: example ex:idn-tan-sum (Con la tangente)
Dimostra che $\tan x + \frac{1}{\tan x} = \frac{1}{\sin x\cos x}$ per ogni $x$ con $\sin x \ne 0$ e $\cos x \ne 0$.

Sostituisci la tangente e usa un denominatore comune:
$$ \frac{\sin x}{\cos x} + \frac{\cos x}{\sin x} = \frac{\sin^2 x + \cos^2 x}{\sin x\cos x} = \frac{1}{\sin x\cos x} . $$
:::

::: pitfall pit:idn-backwards (Non partire dalla tesi)
Una dimostrazione errata di $\sin x = \sqrt{1 - \cos^2 x}$: si elevano al quadrato entrambi i membri, si ottiene $\sin^2 x = 1 - \cos^2 x$, che è vero, quindi l'enunciato è vero. Ma l'enunciato è falso per $x = -\frac{\pi}{2}$, dove il membro di sinistra vale $-1$ e quello di destra vale 1. L'elevamento al quadrato non è reversibile e una catena che termina con un enunciato vero non dimostra nulla sul suo punto di partenza. Parti da un membro e arriva all'altro.
:::

::: check chk:idn-proving
1. È $\cos(x + \pi) = \cos x + 1$ un'identità? Trova un controesempio o dimostralo.
2. Dimostra che $\cos^2 x - \sin^2 x = 1 - 2\sin^2 x$ per ogni $x$.
3. Qual è il dominio dell'identità $\frac{\sin x}{\tan x} = \cos x$?
:::
