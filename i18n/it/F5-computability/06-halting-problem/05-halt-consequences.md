---
title: Conseguenze
source: content/F5-computability/06-halting-problem/05-halt-consequences.md
source_hash: "eac53361"
translator: agent
reviewed_by: ""
---

Ogni risultato di questa sezione afferma che un certo oggetto naturale non è calcolabile, per riduzione al @thm:halt-halting o per il ragionamento diagonale.

## Nessun limite superiore ai tempi di esecuzione

Un programma che si ferma su $e$ lo fa dopo un certo numero di passi. Se tale numero fosse limitabile in anticipo, il programma universale dovrebbe solo attendere per quel tempo.

::: proposition prop:halt-time-bound (Nessun limite calcolabile sul tempo)
Non esiste una funzione calcolabile totale $b$ tale che per ogni $e \in K$ l'esecuzione di $P_e$ su $e$ si fermi entro $b(e)$ passi.
:::

::: proof
Supponiamo che $b$ sia una tale funzione. Per decidere se $e \in K$, calcola $b(e)$, esegui $P_e$ su $e$ per $b(e)$ passi e rispondi $1$ se l'esecuzione si è fermata entro tale numero di passi, $0$ altrimenti. L'esecuzione di $b(e)$ passi è calcolabile: parti da $\operatorname{init}_1(e, e)$ e applica $\operatorname{step}$ al massimo $b(e)$ volte, verificando $\operatorname{Halt}$ a ogni passo (@thm:murec-step-primitive). Se $e \in K$, l'esecuzione si ferma entro $b(e)$ passi e la risposta è $1$. Se $e \notin K$, l'esecuzione non si ferma mai e la risposta è $0$. Quindi $\chi_K$ è calcolabile, il che contraddice il @thm:halt-halting.
:::

::: lean prop:halt-time-bound
:::

Il tempo di esecuzione di $P_e$ su $e$ è esso stesso una funzione calcolabile parziale, con dominio $K$; ciò che la proposizione esclude è un limite calcolabile totale.

## L'alacre castoro

Il Capitolo 2 ha definito la funzione di Radó $\Sigma(n)$, il numero massimo di $1$ che una macchina con $n$ stati lascia sul nastro vuoto quando si ferma (@def:turm-busy-beaver). La ricerca del Capitolo 2 fornisce solo limiti inferiori, e Lin dimostrò che sono esatti per $n = 3$. Una ricerca non può fare di più, perché non può distinguere una macchina che si ferma tardi da una che non si ferma mai. Il teorema seguente afferma che nessun metodo può farlo.

::: theorem thm:halt-busy-beaver (Radó) {lean="none: this library has no busy beaver function yet"}
Per ogni funzione calcolabile totale $f \colon \mathbb{N} \to \mathbb{N}$ esiste un $n_0$ tale che $\Sigma(n) > f(n)$ per ogni $n \ge n_0$. In particolare $\Sigma$ non è calcolabile, e nemmeno $S$ lo è.
:::

::: proof
Sia $F(x) = x^2 + \sum_{i \le x} f(i)$. Allora $F$ è totale e calcolabile, mediante un ciclo su $i \le x$. Essa soddisfa $F(x) \ge f(x)$ e $F(x) \ge x^2$, ed è crescente, poiché $F(x + 1) - F(x) = 2x + 1 + f(x + 1) > 0$.

Per il @thm:turm-equivalence e l'@exr:turm-two-symbols-proof, una qualche macchina $M_F$ con alfabeto del nastro $\{ \sqcup, 1 \}$ calcola $F$ nel senso della @def:turm-computable. Possiamo supporre che $M_F$ si fermi solo entrando in uno stato $h$ privo di righe: sostituisci ogni riga mancante $q, a$ con $q, a \mapsto a, \mathrm{R}, h'$, dove $h'$ è un nuovo stato con le righe $h', b \mapsto b, \mathrm{L}, h$. Sia $C$ il numero di stati di $M_F$ escluso $h$.

Per $x \ge 1$, sia $\mathrm{Wr}_x$ la macchina con gli stati $A_1, \dots, A_x, B$ e le righe $A_i, \sqcup \mapsto 1, \mathrm{L}, A_{i + 1}$ per $i < x$, $A_x, \sqcup \mapsto 1, \mathrm{L}, B$ e $B, \sqcup \mapsto \sqcup, \mathrm{R}, h$. Sul nastro vuoto essa scrive $1^x$ da destra a sinistra e si ferma con la testina sul primo $1$, dopo $x + 1$ passi. Per $x = 0$, $\mathrm{Wr}_0$ ha l'unico stato $B$. Unisci tre macchine in una sola macchina $M$: $\mathrm{Wr}_x$, poi una copia di $M_F$ che inizia dove $\mathrm{Wr}_x$ entra in $h$, poi una seconda copia di $M_F$ che inizia dove la prima entra in $h$. Sul nastro vuoto, $M$ scrive $1^x$, lo trasforma in $1^{F(x)}$ e poi in $1^{F(F(x))}$, ogni volta con ogni altra cella vuota, come richiede la @def:turm-computable.

 Nella forma della @def:turm-busy-beaver, lo stato di arresto di $M$ è $H$, e ogni riga che $M$ non possiede, che la sua esecuzione non usa mai, scrive ciò che legge, si muove a destra e va in $H$. Quindi $M$ ha $n = x + 1 + 2C$ stati, e
$$ \Sigma(x + 1 + 2C) \ge F(F(x)). $$ {#eq:halt-beaver-bound}
Ora prendi $x$ abbastanza grande che $x^2 > x + 1 + 2C$. Poiché $F$ è crescente e $F(x) \ge x^2$,
$$ F(F(x)) \ge F(x^2) > F(x + 1 + 2C) \ge f(x + 1 + 2C). $$
Con l'@eq:halt-beaver-bound questo dà $\Sigma(n) > f(n)$ per $n = x + 1 + 2C$, per ogni tale $x$, e quindi per ogni $n$ a partire da un certo $n_0$.

Se $\Sigma$ fosse calcolabile, il teorema con $f = \Sigma$ darebbe $\Sigma(n) > \Sigma(n)$. Poiché $S(n) \ge \Sigma(n)$, la funzione $S$ supera anch'essa ogni funzione calcolabile totale, e non è calcolabile.
:::

La @fig:halt-busy-beaver confronta i valori noti con due funzioni che crescono in fretta. Per $n = 4$ i valori sono piccoli: $\Sigma(4) = 13$ è minore di $2^4 = 16$. Per $n = 5$, $\Sigma(5) = 4098$ è più di $34$ volte $5! = 120$, e $S(5)$ è circa $393\,000$ volte $5!$.

::: figure fig:halt-busy-beaver {fig=f5-halt-busy-beaver width=0.85}
Le funzioni dell'alacre castoro $\Sigma(n)$ e $S(n)$ per $n \le 5$, accanto a $2^n$ e $n!$, su scala logaritmica. I valori di $\Sigma$ e $S$ sono quelli della tabella nel Capitolo 2.
:::

## Funzioni senza estensione totale

Una funzione calcolabile parziale può essere indefinita in modo essenziale. Potrebbe non avere alcuna estensione calcolabile totale.

::: theorem thm:halt-no-extension (Una funzione senza estensione calcolabile)
La funzione parziale $\psi(e) \simeq \varphi_e(e) + 1$ è una funzione calcolabile parziale, il suo dominio è $K$, e nessuna funzione calcolabile totale $g$ soddisfa $g(e) = \psi(e)$ per ogni $e \in K$.
:::

::: proof
$\psi(e) \simeq \Phi(e, e) + 1$ è una funzione calcolabile parziale per il @thm:halt-universal, ed è definita esattamente quando $\varphi_e(e) \downarrow$. Sia $g$ una funzione calcolabile totale e sia $d$ un indice di $g$. Allora $\varphi_d(d) = g(d)$ è definita, quindi $d \in K$. Se $g$ estendesse $\psi$, allora $g(d) = \psi(d) = \varphi_d(d) + 1 = g(d) + 1$, il che è falso.
:::

::: lean thm:halt-no-extension
:::

L'insieme $\{ e : \varphi_e \text{ totale} \}$ non è decidibile (@exr:halt-total-set), e il Capitolo 8 mostra che non è nemmeno elencabile.

::: check chk:halt-consequences
1. Scrivi le righe della macchina $\mathrm{Wr}_2$ nella dimostrazione del @thm:halt-busy-beaver, e la sua esecuzione sul nastro vuoto.
2. Applica la dimostrazione del @thm:halt-no-extension a $\psi$ stessa, che è una funzione calcolabile parziale. Perché non c'è contraddizione?
3. Nella dimostrazione del @thm:halt-busy-beaver, perché è necessaria $F$? Che cosa non va con $\Sigma(x + 1 + 2C) \ge f(f(x))$ per $f(x) = 0$?
:::
