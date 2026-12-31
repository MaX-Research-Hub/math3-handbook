---
title: Propagazione
source: content/G13-schemes/05-properties-of-morphisms/07-mph-spreading.md
source_hash: "40f71f4e"
translator: agent
reviewed_by: ""
---

## Un'equazione sopra quasi tutti i primi

Prendi l'equazione $x^3 = 2$ e lo schema $X = \operatorname{Spec}\mathbb{Z}[x]/(x^3 - 2)$ su $\operatorname{Spec}\mathbb{Z}$. La fibra generica è lo spettro del campo $\mathbb{Q}(\sqrt[3]{2})$. Su una chiusura algebrica di $\mathbb{Q}$ diventa tre punti. Quali sono le fibre sopra i primi?

Modulo $2$ si ha $x^3$, e modulo $3$ si ha $x^3 - 2 = (x + 1)^3$. Queste due fibre sono punti tripli. Per ogni altro primo $p$ la derivata $3x^2$ e $x^3 - 2$ non hanno uno zero comune. Quindi su $\overline{\mathbb{F}_p}$ la fibra diventa tre punti distinti, come nella fibra generica. Il modo in cui i tre punti sono raggruppati su $\mathbb{F}_p$ cambia con $p$ (@fig:mph-spreading).

::: figure fig:mph-spreading {fig=g13-mph-spreading width=0.95}
Le fibre di $x^3 = 2$ su $\operatorname{Spec}\mathbb{Z}$. Le fibre sopra $2$ e $3$ sono punti tripli. Sopra ogni altro primo ci sono tre punti sulla chiusura algebrica. Una cornice contiene punti coniugati, cioè un punto della fibra. La fibra generica a destra determina la figura per tutti i primi tranne un numero finito.
:::

Per $x^n = 2$ con $n \ge 2$ i primi cattivi sono quelli che dividono $2n$. Se $p$ non divide $2n$, allora $nx^{n - 1}$ e $x^n - 2$ non hanno uno zero comune, e ci sono $n$ punti distinti su $\overline{\mathbb{F}_p}$. Modulo $2$ il polinomio è $x^n$. Se $p$ divide $n$, con $n = pm$, allora modulo $p$ il polinomio è $(x^m - 2)^p$. Quindi i primi buoni sono i punti chiusi dell'aperto $\operatorname{Spec}\mathbb{Z}[1/2n]$.

Un enunciato sulla fibra generica che usa un numero finito di polinomi vale dopo aver invertito un numero finito di denominatori. Il metodo di dimostrazione, e ogni risultato di questo tipo, si chiama **propagazione**.

## Il teorema

Sia $S$ uno schema integro con punto generico $\eta$ e campo delle funzioni $K = \kappa(\eta)$. Per uno $S$-schema $X$ e un aperto $V \subseteq S$ sia $X_V$ la controimmagine di $V$. Per un $S$-morfismo $f : X \to Y$ scriviamo $f_\eta : X_\eta \to Y_\eta$ e $f_V : X_V \to Y_V$.

::: proposition prop:mph-spreading (Propagazione) {lean="none: the proof is long and is left to a later pass"}
Sia $S$ uno schema noetheriano integro, siano $X$ e $Y$ schemi di tipo finito su $S$, e sia $f : X \to Y$ un $S$-morfismo. Se $f_\eta$ ha una delle seguenti proprietà, allora esiste un aperto non vuoto $V \subseteq S$ tale che $f_V$ abbia la stessa proprietà:

1. è suriettivo;
2. è finito;
3. è un isomorfismo.
:::

::: proof
Possiamo sostituire $S$ con un aperto affine non vuoto $\operatorname{Spec} A$. Allora $A$ è un dominio noetheriano con campo delle frazioni $K$. «Restringere $S$» significa sostituire $A$ con $A_a$ per un $a \in A$ non nullo. Possiamo farlo un numero finito di volte. Tutti gli schemi qui sono noetheriani, e $f$ è di tipo finito.

*Un'osservazione per tutte e tre le parti.* Sia $q : Y \to S$ il morfismo strutturale e $C \subseteq Y$ un insieme costruibile che non contiene alcun punto di $Y_\eta$. Per il @thm:mph-chevalley l'insieme $q(C)$ è costruibile, e non contiene $\eta$. Il complementare di $q(C)$ è costruibile e contiene $\eta$, quindi contiene un aperto non vuoto $V$, come nella dimostrazione del @cor:mph-generic-image. Dopo aver ristretto $S$, l'insieme $C$ è vuoto.

*Suriettivo.* L'insieme $f(X)$ è costruibile in $Y$. Il suo complementare $C$ non contiene alcun punto di $Y_\eta$, poiché $f_\eta$ è suriettivo. Per l'osservazione $C$ diventa vuoto.

*Finito.* Lo schema $Y$ è un'unione finita di aperti affini $Y_j$. Basta trattare ogni $Y_j$ e prendere l'intersezione degli insiemi $V$. Sia quindi $Y = \operatorname{Spec} C$. Allora $X_\eta$ è affine, perché $f_\eta$ è finito.

Per prima cosa mostriamo che $X$ diventa affine. Sia $R = \Gamma(X, \mathcal{O}_X)$ e sia $X$ l'unione degli aperti affini $U_1, \dots, U_r$. L'anello $R$ è il nucleo di un omomorfismo da $\prod_i \mathcal{O}_X(U_i)$ a un prodotto finito di anelli $\mathcal{O}_X(U_{ijk})$, dove gli $U_{ijk}$ sono un numero finito di aperti affini che ricoprono $U_i \cap U_j$. La localizzazione è esatta, quindi $\Gamma(X_\eta, \mathcal{O}_{X_\eta}) = R \otimes_A K$. Allo stesso modo $\Gamma(X_a, \mathcal{O}_X) = R_a$ per un $a \in A$ non nullo. Lo schema affine $X_\eta$ è ricoperto da un numero finito dei suoi aperti principali $(X_\eta)_{h_1}, \dots, (X_\eta)_{h_m}$, ciascuno contenuto in qualche $(U_i)_\eta$. Esistono quindi $g_j \in R \otimes_A K$ tali che $\sum_j g_jh_j = 1$. Restringi $S$ in modo che tutti i $g_j$ e gli $h_j$ vengano da $R$ e che l'equazione valga in $R$. Per ogni $j$ l'insieme $X_{h_j} \setminus U_{i(j)}$ è localmente chiuso e non contiene punti di $X_\eta$. Per l'osservazione, con $X$ al posto di $Y$, possiamo restringere $S$ in modo che $X_{h_j} \subseteq U_{i(j)}$ per ogni $j$. Allora $X_{h_j}$ è un aperto principale dello schema affine $U_{i(j)}$, quindi è affine. Per il @thm:schm-affine-criterion $X$ è affine.

Sia $X = \operatorname{Spec} B$, con $B$ generato da $b_1, \dots, b_m$ su $C$. In $B \otimes_A K$ ogni $b_j$ soddisfa un'equazione monica con coefficienti in $C \otimes_A K$. Restringi $S$ in modo che i coefficienti vengano da $C$ e le equazioni valgano in $B$. Allora $B$ è finito su $C$.

*Isomorfismo.* Con la seconda parte restringi $S$ in modo che $f$ sia finito. Sia di nuovo $Y = \operatorname{Spec} C$ e $X = \operatorname{Spec} B$, con $B$ finito su $C$. Il nucleo $I$ e il conucleo $M$ di $C \to B$ sono $C$-moduli finitamente generati, perché $C$ è noetheriano. Per ipotesi $I \otimes_A K = 0$ e $M \otimes_A K = 0$. Quindi ciascuno dei generatori, che sono in numero finito, è annullato da un elemento non nullo di $A$. Il prodotto $a$ di questi elementi annulla $I$ e $M$. Dopo aver ristretto $S$ a $D(a)$, l'omomorfismo $C \to B$ è un isomorfismo.
:::

L'aperto $V$ non è vuoto, quindi per $S = \operatorname{Spec}\mathbb{Z}$ contiene tutti i primi tranne un numero finito.

::: pitfall pit:mph-spreading (La condizione di tipo finito è necessaria)
Sia $S = Y = \operatorname{Spec}\mathbb{Z}$ e $X = \operatorname{Spec}\mathbb{Q}$. Allora $f_\eta$ è un isomorfismo, ma $f_V$ non è suriettiva per alcun aperto non vuoto $V$.
:::

Per la versione con la presentazione finita al posto della condizione noetheriana, e per un elenco di ulteriori proprietà, vedi [@grothendieck1966, Theorem 8.10.5]. Lo stesso metodo mostra che uno schema di tipo finito su un campo proviene da uno schema su un anello finitamente generato su $\mathbb{Z}$. Nell'@exr:mph-ax usi questo fatto per dimostrare un teorema sulle varietà complesse con campi finiti.

::: check chk:mph-spreading
1. Trova i primi cattivi di $x^2 = 5$. Confronta con la tabella nell'@ex:mph-root-five.
2. Sia $f : \operatorname{Spec}\mathbb{Z}[x]/(3x - 1) \to \operatorname{Spec}\mathbb{Z}$. Dimostra che $f_\eta$ è un isomorfismo. Trova il più grande $V$ per cui $f_V$ è un isomorfismo.
3. Il $\mathbb{Z}$-morfismo $\operatorname{Spec}\mathbb{Z}[x, y]/(xy - 6) \to \mathbb{A}^1_{\mathbb{Z}}$ è la proiezione su $x$. Sopra quali primi tutte le sue fibre sono finite?
4. Sia $X$ di tipo finito su $\mathbb{Z}$ con $X_\eta = \varnothing$. Dimostra che $X$ è di tipo finito su $\mathbb{Z}/m$ per qualche $m \ge 1$, oppure fornisci un controesempio.
:::
