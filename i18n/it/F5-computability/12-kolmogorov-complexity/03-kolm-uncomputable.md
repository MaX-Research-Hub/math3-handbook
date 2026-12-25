---
title: La complessità non è calcolabile
source: content/F5-computability/12-kolmogorov-complexity/03-kolm-uncomputable.md
source_hash: "ce70ebd6"
translator: agent
reviewed_by: ""
---

Il paradosso di Berry chiede «l'intero più piccolo non nominabile con meno di diciannove sillabe». In inglese questa frase ha diciotto sillabe, quindi nomina l'intero con meno di diciannove. Russell pubblicò il paradosso nel 1908 e lo attribuì a G. G. Berry della Bodleian Library di Oxford [@russell1908]. «Nominabile» è troppo vago per una dimostrazione, ma «stampato da un programma di lunghezza $\ell$» non lo è, e il paradosso diventa un teorema.

::: theorem thm:kolm-uncomputable ($C$ non è calcolabile) {lean="none: the proof needs a machine that searches for strings of high complexity, and it is long"}
Sia $g$ una funzione calcolabile totale da stringhe a $\mathbb{N}$ con $g(x) \le C(x)$ per ogni $x$. Allora $g$ è limitata. In particolare, $C$ non è calcolabile.
:::

::: proof
Supponiamo che $g$ non sia limitata. Sia $B$ la macchina che su $p$ pone $L = \mathrm{num}(p)$, esamina le stringhe $x$ in ordine e stampa la prima $x$ con $g(x) > L$. Poiché $g$ è totale e non limitata, $B$ è totale. Sia $x_L = B(\mathrm{str}(L))$. Allora
$$ L < g(x_L) \le C(x_L) \le C_B(x_L) + c_B \le |\mathrm{str}(L)| + c_B \le \log_2(L + 1) + c_B $$
per il @thm:kolm-invariance. Questa disuguaglianza fallisce quando $L \ge \log_2(L + 1) + c_B$, il che vale per ogni $L$ abbastanza grande. Quindi $g$ è limitata. $C$ stessa non è limitata per il @thm:kolm-incompressible, quindi non è calcolabile.
:::

La macchina $B$ è il paradosso: stampa una stringa di complessità superiore a $L$, e il suo programma ha circa $\log_2 L$ bit. La @fig:kolm-berry mostra i due membri della disuguaglianza.

::: figure fig:kolm-berry {fig=f5-kolm-berry width=0.9}
A sinistra: il programma che cerca la prima stringa $x$ con $g(x) > L$, formato dal codice di $B$ e dal numero $L$ in binario. A destra: la retta $L$ e la curva $\log_2(L + 1) + c_B$ per un dato valore di $c_B$. Oltre il loro punto d'incontro $L_B$ la stringa trovata avrebbe $C(x) > L$ e una descrizione più corta di $L$.
:::

Quindi nessun programma calcola un limite inferiore di $C$ che cresca senza fine. Per i limiti superiori le cose vanno diversamente. Esegui $U$ su tutti i programmi corti contemporaneamente; ogni volta che uno si ferma con uscita $x$, la sua lunghezza è un limite superiore per $C(x)$.

::: proposition prop:kolm-from-above ($C$ è calcolabile dall'alto) {lean="none: the proof is long and is left to a later pass"}
Sia $c$ la costante della @prop:kolm-upper, e sia $C_s(x)$ il minimo $|p|$ tra i $p$ con $|p| \le |x| + c$ per cui $U$ si ferma con uscita $x$ entro $s$ passi, oppure $|x| + c$ se non ce ne sono. Allora $C_s(x)$ è calcolabile in $s$ e $x$, non cresce con $s$, e $C(x) = \lim_{s \to \infty} C_s(x)$. Dunque:

1. $C$ è calcolabile al limite come funzione di $\mathrm{num}(x)$ (@def:ahier-limit-computable);
2. l'insieme $\{ (x, L) : C(x) \le L \}$ è r.e., come insieme di coppie $(\mathrm{num}(x), L)$ tramite la funzione coppia (@alg:rgm-pair), e lo è anche l'insieme delle stringhe $x$ con $C(x) < |x|$.
:::

::: proof
C'è solo un numero finito di $p$ con $|p| \le |x| + c$, e un'esecuzione di $U$ per $s$ passi è un calcolo. Più passi danno più programmi che si fermano, quindi $C_s(x)$ non cresce. Una descrizione più corta di $x$ ha lunghezza al massimo $|x| + c$, e la sua esecuzione si ferma entro un certo numero $s_0$ di passi, quindi $C_s(x) = C(x)$ per $s \ge s_0$. Per la parte 2, $C(x) \le L$ esattamente quando $C_s(x) \le L$ per un certo $s$, che è la forma 4 del @thm:cenum-equivalent-forms. Le stringhe $x \ne \varepsilon$ con $C(x) < |x|$ sono quelle con $(x, |x| - 1)$ in questo insieme, e $\varepsilon$ non è una di queste.
:::

Ogni approssimazione $C_s(x)$ può solo diminuire, ma nessun programma sa quando ha raggiunto il suo limite. Per l'@exr:kolm-immune le stringhe $x$ con $C(x) < |x|$ formano un insieme semplice naturale (@def:tdeg-simple).

::: check chk:kolm-uncomputable
1. Nella dimostrazione del @thm:kolm-uncomputable, dove si usa che $g$ è totale?
2. È calcolabile la funzione $x \mapsto \min(C(x), 5)$? La tua risposta contraddice il @thm:kolm-uncomputable?
3. È decidibile l'insieme $\{ x : C(x) \ge |x| \}$? È r.e.?
:::
