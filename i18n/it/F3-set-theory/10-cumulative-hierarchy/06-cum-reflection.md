---
title: Il principio di riflessione
source: content/F3-set-theory/10-cumulative-hierarchy/06-cum-reflection.md
source_hash: "42cd513a"
translator: agent
reviewed_by: ""
---

ZFC non può dimostrare che qualche stadio $V_\alpha$ sia un modello di tutta ZFC, a meno di essere incoerente, per il ragionamento della Sezione 10.5. Ma ogni singolo enunciato vero in $V$ è vero in molti stadi. Questo è il **principio di riflessione**, che ora rendiamo preciso.

::: definition def:cum-reflects (Una classe riflette una formula)
Sia $M$ una classe e sia $\varphi(x_1, \dots, x_n)$ una formula. La classe $M$ *riflette* $\varphi$ se, per ogni $a_1, \dots, a_n \in M$,
$$
\varphi^M(a_1, \dots, a_n) \iff \varphi(a_1, \dots, a_n) .
$$ {#eq:cum-reflects}
:::

Quindi $M$ riflette $\varphi$ quando $\varphi$ ha lo stesso valore di verità in $M$ e in $V$, per ogni scelta dei parametri in $M$. Una classe transitiva riflette ogni formula i cui quantificatori sono tutti limitati, come $\exists y \in x$. Per esempio, ogni $V_\alpha$ riflette «$x \subseteq y$» e «$x$ è transitiva». Lo stadio $V_{\omega + 1}$ non riflette «$x$ ha un insieme delle parti»: la formula è vera per $\omega$ in $V$, ma $\mathcal{P}(\omega)$ non appartiene a $V_{\omega + 1}$.

::: theorem thm:cum-reflection (Il principio di riflessione)
Siano $\varphi_1, \dots, \varphi_k$ formule. Per ogni ordinale $\beta$ esiste un ordinale limite $\alpha > \beta$ tale che $V_\alpha$ riflette ogni $\varphi_i$.
:::

Si tratta di uno schema: un teorema di ZF per ogni lista finita di formule. Non è un singolo enunciato su tutte le formule, e il @cor:cum-not-finite mostra che non può esserlo.

::: proof
Possiamo aggiungere alla lista tutte le sottoformule delle $\varphi_i$, e possiamo scrivere $\forall$ come $\neg \exists \neg$. Quindi la lista è chiusa per sottoformule e l'unico quantificatore che vi compare è $\exists$.

Per ogni formula $\exists y\, \psi(\bar x, y)$ nella lista e per ogni terna $\bar x$, sia $f_\psi(\bar x)$ il più piccolo ordinale $\gamma$ tale che, se qualche $y$ soddisfa $\psi(\bar x, y)$, allora qualche $y \in V_\gamma$ lo soddisfa. Esiste per il @thm:cum-foundation-hierarchy. Per un ordinale $\delta$, sia $g(\delta)$ il più piccolo ordinale maggiore di $\delta$ e maggiore di $f_\psi(\bar x)$ per ogni $\psi$ nella lista e ogni terna $\bar x$ di $V_\delta$. Esiste per rimpiazzamento, poiché $V_\delta$ è un insieme. Siano $\beta_0 = \beta$ e $\beta_{m+1} = g(\beta_m)$, e sia $\alpha = \sup_m \beta_m$. Allora $\alpha > \beta$ è un ordinale limite.

Lo stadio $V_\alpha$ ha questa proprietà di chiusura: se $\bar x \in V_\alpha$ e qualche $y$ soddisfa $\psi(\bar x, y)$, allora qualche $y \in V_\alpha$ lo soddisfa. Infatti $\bar x$ appartiene a qualche $V_{\beta_m}$, e un testimone appartiene a $V_{\beta_{m+1}} \subseteq V_\alpha$.

Dimostriamo ora l'@eq:cum-reflects per induzione sulle formule della lista. Le formule atomiche hanno lo stesso significato in $V_\alpha$ e in $V$, e i passi per $\neg$ e $\wedge$ sono immediati. Sia $\varphi = \exists y\, \psi$, con $\bar x \in V_\alpha$. Se $\varphi^{V_\alpha}(\bar x)$, allora qualche $y \in V_\alpha$ soddisfa $\psi^{V_\alpha}(\bar x, y)$, quindi $\psi(\bar x, y)$ per l'ipotesi induttiva, e dunque $\varphi(\bar x)$. Se $\varphi(\bar x)$, allora per la proprietà di chiusura qualche $y \in V_\alpha$ soddisfa $\psi(\bar x, y)$, quindi $\psi^{V_\alpha}(\bar x, y)$ per l'ipotesi induttiva, e dunque $\varphi^{V_\alpha}(\bar x)$.
:::

La dimostrazione produce più di un $\alpha$. Ogni limite $\alpha$ con $g(\delta) < \alpha$ per ogni $\delta < \alpha$ ha la proprietà di chiusura. Questi $\alpha$ formano una classe chiusa e non limitata negli ordinali, come i club del Capitolo 9. La @fig:cum-reflection disegna un club di stadi di questo tipo.

::: figure fig:cum-reflection {fig=f3-cum-reflection width=0.85}
Una formula $\varphi$ riflessa in un club di stadi. Gli ordinali procedono verso destra. Ogni successione $\beta_0 < \beta_1 < \beta_2 < \dots$ della dimostrazione sale a un limite $\alpha$, in colore, e $V_\alpha$ riflette $\varphi$. Anche i limiti di questi stadi riflettono $\varphi$.
:::

::: corollary cor:cum-not-finite (ZFC non ha un insieme finito di assiomi)
Se ZFC è coerente, nessuna lista finita di teoremi di ZFC dimostra tutti gli assiomi di ZFC.
:::

::: proof
Supponiamo che $\sigma$ sia la congiunzione di una lista finita di teoremi di ZFC e che $\sigma$ dimostri ogni assioma di ZFC. Applichiamo il @thm:cum-reflection a $\sigma$: ZFC dimostra che qualche $V_\alpha$ riflette $\sigma$. Poiché $\sigma$ è vera, ZFC dimostra che $\sigma$ è vera in $V_\alpha$. Un modello di $\sigma$ è un modello di ZFC, e ZFC dimostra questo fatto. Quindi ZFC dimostra che l'insieme $V_\alpha$ è un modello di ZFC, e quindi che ZFC è coerente. Per il @thm:inc-second, ZFC è incoerente.
:::

Quindi gli schemi di assiomi di separazione e rimpiazzamento non si possono sostituire con un numero finito dei loro casi.

::: check chk:cum-reflection
1. $V_\omega$ riflette la formula «$x$ ha un elemento»? Riflette «esiste un insieme infinito»?
2. Sia $\varphi$ la formula «per ogni $x$, l'insieme delle parti di $x$ esiste». $\varphi$ è vera in $V_{\omega + \omega}$? $V_{\omega + \omega}$ riflette $\varphi$?
3. Perché la dimostrazione del @cor:cum-not-finite non mostra che ZFC dimostra la propria coerenza?
:::
