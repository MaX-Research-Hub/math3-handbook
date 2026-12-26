---
title: Operazioni e limiti
source: content/N6-measure/04-measurable-functions/02-mfn-operations.md
source_hash: "b754b0ff"
translator: agent
reviewed_by: ""
---

L'integrale di Riemann del Capitolo 1 si inceppava con i limiti puntuali. Le funzioni $x^n$ su $[0, 1]$ sono continue, ma il loro limite è $0$ su $[0, 1)$ e $1$ nel punto $1$, e non è continuo. Le funzioni misurabili non hanno questo difetto. Questa sezione mostra che ogni operazione usuale, e ogni limite puntuale, dà ancora una funzione misurabile.

## La retta reale estesa

Un estremo superiore di numeri reali può essere $\infty$. Per esempio $\sup_n n x$ è $\infty$ in ogni $x > 0$. Perciò ammettiamo i valori $\pm\infty$.

::: definition def:mfn-extended-reals (Retta reale estesa)
La **retta reale estesa** è $\overline{\mathbb{R}} = [-\infty, \infty] = \mathbb{R} \cup \{-\infty, \infty\}$, con l'ordine $-\infty < x < \infty$ per ogni $x$ reale. Un insieme $B \subseteq \overline{\mathbb{R}}$ è un insieme di Borel quando $B \cap \mathbb{R}$ è un insieme di Borel di $\mathbb{R}$. Una funzione $f : X \to \overline{\mathbb{R}}$ su uno spazio misurabile è misurabile quando $f^{-1}(B)$ è misurabile per ogni $B$ di questo tipo.
:::

Ogni sottoinsieme di $\overline{\mathbb{R}}$ ha un estremo superiore e un estremo inferiore in $\overline{\mathbb{R}}$, ed è proprio per questo che la usiamo. Per l'aritmetica poniamo $x + \infty = \infty$ per $x > -\infty$, e $x \cdot \infty = \infty$ per $x > 0$. Poniamo anche $0 \cdot \infty = 0$. Quest'ultima regola è quella giusta per gli integrali: una funzione che vale $\infty$ su un insieme di misura nulla, o $0$ su un insieme di misura infinita, contribuisce con $0$. La somma $\infty + (-\infty)$ non ha valore.

Il criterio della @prop:mfn-test-sets vale per $f : X \to \overline{\mathbb{R}}$: $f$ è misurabile esattamente quando $\{f > t\}$ è misurabile per ogni $t$ reale. Infatti i punti $\pm\infty$ provengono dagli insiemi $\{f = \infty\} = \bigcap_n \{f > n\}$ e $\{f = -\infty\} = \bigcap_n \{f > -n\}^c$.

## Somme, prodotti, massimi

Prima un esempio del trucco principale. Sia $f(x) = x$ e $g(x) = 1 - x$ su $\mathbb{R}$, così che $f + g = 1$. Prendi la quota $t = 0.5$. Un punto $x$ soddisfa $f(x) + g(x) > 0.5$. Scegli un razionale $q$ compreso tra $0.5 - g(x)$ e $f(x)$, il che è possibile poiché $f(x) > 0.5 - g(x)$. Allora $x$ appartiene a $\{f > q\} \cap \{g > 0.5 - q\}$. Perciò l'insieme $\{f + g > t\}$ è un'unione numerabile di intersezioni di insiemi che sappiamo già essere misurabili.

::: theorem thm:mfn-operations (Operazioni su funzioni misurabili)
Siano $f, g : X \to \mathbb{R}$ misurabili e $c \in \mathbb{R}$. Allora $f + g$, $c f$, $f g$, $\max(f, g)$, $\min(f, g)$ e $|f|$ sono misurabili, e anche $f / g$ quando $g$ non ha zeri.
:::

::: proof
Per la somma, il ragionamento dell'esempio dà, per ogni $t$ reale,
$$ \{f + g > t\} = \bigcup_{q \in \mathbb{Q}} \big(\{f > q\} \cap \{g > t - q\}\big) . $$
Se $x$ appartiene al secondo membro, allora $f(x) + g(x) > q + t - q = t$. Viceversa, se $f(x) + g(x) > t$, un razionale $q$ con $t - g(x) < q < f(x)$ fa appartenere $x$ al secondo membro. Il secondo membro è un'unione numerabile di insiemi misurabili.

Le funzioni $c f$, $|f|$ e $f^2$ sono $g \circ f$ con $g$ continua, quindi sono misurabili per la @prop:mfn-composition. Allora $f g = \frac14 \big((f + g)^2 - (f - g)^2\big)$ è misurabile. Per il massimo, $\{\max(f, g) > t\} = \{f > t\} \cup \{g > t\}$, e $\min(f, g) = -\max(-f, -g)$. Infine, $1/g$ è la composizione di $g$ con l'applicazione continua $y \mapsto 1/y$ su $\mathbb{R} \setminus \{0\}$, quindi $f/g = f \cdot (1/g)$ è misurabile.
:::

In particolare la parte positiva $f^+ = \max(f, 0)$ e la parte negativa $f^- = \max(-f, 0)$ sono misurabili, e $f = f^+ - f^-$, $|f| = f^+ + f^-$. Il Capitolo 5 definisce l'integrale di $f$ con queste due parti.

## Limiti

Ora prendi una successione $f_1, f_2, \dots$ di funzioni $X \to \overline{\mathbb{R}}$. Il loro estremo superiore, estremo inferiore, limsup e liminf si prendono punto per punto. Per esempio $(\limsup_n f_n)(x) = \limsup_n f_n(x)$, come nella @def:limsup.

::: theorem thm:mfn-limits (Limiti di funzioni misurabili)
Siano $f_1, f_2, \dots : X \to \overline{\mathbb{R}}$ misurabili. Allora $\sup_n f_n$, $\inf_n f_n$, $\limsup_n f_n$ e $\liminf_n f_n$ sono misurabili. Se $f_n(x) \to f(x)$ per ogni $x$, allora $f$ è misurabile.
:::

::: proof
L'estremo superiore è maggiore di $t$ in $x$ esattamente quando qualche $f_n(x)$ è maggiore di $t$, quindi
$$ \Big\{\sup_n f_n > t\Big\} = \bigcup_n \{f_n > t\} , $$
un'unione numerabile di insiemi misurabili. Allora $\inf_n f_n = -\sup_n (-f_n)$ è misurabile. Poi $\limsup_n f_n = \inf_n g_n$ con $g_n = \sup_{k \ge n} f_k$, e ogni $g_n$ è misurabile per il primo passo. Allo stesso modo $\liminf_n f_n = \sup_n \inf_{k \ge n} f_k$ è misurabile. Se $f_n \to f$ in ogni punto, allora $f = \limsup_n f_n$.
:::

La @fig:mfn-envelopes mostra le due funzioni $\limsup f_n$ e $\liminf f_n$ per una successione che non converge.

::: figure fig:mfn-envelopes {fig=n6-mfn-envelopes width=0.8}
Le funzioni $f_n(x) = (-1)^n (1 + 1/n) \sin(\pi x)$ su $[0, 1]$ per $n = 1, \dots, 6$, in linee sottili. I termini pari decrescono verso $\sin(\pi x)$, il limsup, e i termini dispari crescono verso $-\sin(\pi x)$, il liminf. La successione converge solo in $0$ e $1$.
:::

Perciò la classe delle funzioni misurabili è chiusa rispetto ai limiti puntuali. Il limite di $x^n$ su $[0, 1]$ è l'indicatrice di $\{1\}$, una funzione misurabile secondo Borel. Il limite di funzioni continue può essere molto più irregolare, e resta comunque misurabile. L'insieme in cui una successione converge è anch'esso misurabile (@exr:mfn-convergence-set).

Il teorema usa la numerabilità della successione. Un estremo superiore su una famiglia non numerabile di funzioni misurabili non è necessariamente misurabile: per un insieme $E \subseteq \mathbb{R}$ che non è di Borel, $\mathbf{1}_E = \sup_{a \in E} \mathbf{1}_{\{a\}}$.

::: check chk:mfn-operations
1. Sia $f_n(x) = n x$ su $\mathbb{R}$. Trova $\sup_n f_n$ e $\inf_n f_n$ come funzioni a valori in $\overline{\mathbb{R}}$.
2. Dimostra che $f^+ = \frac12 (|f| + f)$, e ricavane una seconda dimostrazione che $f^+$ è misurabile.
3. Sia $f$ misurabile. La funzione $x \mapsto \lfloor f(x) \rfloor$ è misurabile?
:::
