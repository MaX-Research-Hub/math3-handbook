---
title: Il teorema di Rice-Shapiro
source: content/F5-computability/08-computably-enumerable/04-cenum-rice-shapiro.md
source_hash: "4b81429a"
translator: agent
reviewed_by: ""
---

Per il teorema di Rice, nessun insieme di indici non banale è decidibile. Alcuni insiemi di indici sono però ricorsivamente enumerabili. L'insieme $\{ e : W_e \ne \emptyset \}$ lo è: cerca tra le coppie $(x, t)$ un'esecuzione di $P_e$ su $x$ che si ferma in $t$ passi. Lo stesso vale per $\{ e : \varphi_e(3) = 5 \}$. In entrambi i casi una parte finita di $\varphi_e$ mostra già che $e$ appartiene. Questa sezione dimostra che ogni insieme di indici ricorsivamente enumerabile funziona così.

::: definition def:cenum-index-ce (Funzioni finite, classi r.e.)
Una *funzione finita* è una funzione parziale $\theta \colon \mathbb{N} \rightharpoonup \mathbb{N}$ con dominio finito. Per funzioni parziali $\theta$ e $\psi$, $\theta \subseteq \psi$ significa che $\psi(x) = \theta(x)$ per ogni $x$ nel dominio di $\theta$. Una classe $\mathcal{C}$ di funzioni calcolabili parziali di un argomento è *r.e.* se il suo insieme di indici $\{ e : \varphi_e \in \mathcal{C} \}$ è r.e.
:::

::: lean def:cenum-index-ce
:::

::: theorem thm:cenum-rice-shapiro (Teorema di Rice-Shapiro) {lean="none: the proof is long and is left to a later pass"}
Sia $\mathcal{C}$ una classe r.e. di funzioni calcolabili parziali. Allora per ogni funzione calcolabile parziale $\psi$,
$$ \psi \in \mathcal{C} \iff \theta \in \mathcal{C} \text{ per qualche parte finita } \theta \subseteq \psi . $$
:::

Il **teorema di Rice-Shapiro** prende il nome da Rice [@rice1956] e Shapiro [@shapiro1956]. La @fig:cenum-rice-shapiro mostra la direzione da sinistra a destra per una funzione.

::: figure fig:cenum-rice-shapiro {fig=f5-cenum-rice-shapiro width=0.9}
La funzione $\psi(x) = (x^2 + 3) \bmod 7$ per $x = 0, \dots, 9$, e la classe $\mathcal{C}$ delle funzioni parziali che assumono il valore $0$. Il suo insieme di indici è r.e.: cerca un ingresso e un'esecuzione con uscita $0$. Il primo $0$ di $\psi$ è in $x = 2$, quindi la funzione finita $\theta$ con dominio $\{ 0, 1, 2 \}$, disegnata piena, appartiene già a $\mathcal{C}$.
:::

::: proof
Sia $A = \{ e : \varphi_e \in \mathcal{C} \}$, che è r.e. Ciascuna metà della dimostrazione suppone che l'implicazione sia falsa e costruisce una riduzione $\overline{K} \le_m A$. Per la @prop:cenum-union questo renderebbe $\overline{K}$ r.e., in contraddizione con la @prop:cenum-k-ce.

($\Rightarrow$) Sia $\psi \in \mathcal{C}$ e supponiamo che nessuna $\theta \subseteq \psi$ finita appartenga a $\mathcal{C}$. Per il teorema s-m-n esiste una funzione calcolabile totale $g$ tale che $P_{g(e)}$ su $x$ fa quanto segue. Esegue $P_e$ su $e$ per $x$ passi. Se quell'esecuzione si è fermata, entra in ciclo; altrimenti calcola $\psi(x)$. Se $e \notin K$, allora $\varphi_{g(e)} = \psi \in \mathcal{C}$. Se $P_e$ si ferma su $e$ dopo $t$ passi, allora $\varphi_{g(e)}$ coincide con $\psi$ sugli ingressi $x < t$ e non è definita altrove. Questa è una funzione finita minore di $\psi$, quindi non appartiene a $\mathcal{C}$. Quindi $e \in \overline{K} \iff g(e) \in A$.

($\Leftarrow$) Sia $\theta \subseteq \psi$ finita con $\theta \in \mathcal{C}$ e supponiamo che $\psi \notin \mathcal{C}$. Per il teorema s-m-n esiste una funzione calcolabile totale $g$ tale che $P_{g(e)}$ su $x$ restituisce $\theta(x)$ se $x$ è nel dominio di $\theta$, e altrimenti esegue $P_e$ su $e$ e poi calcola $\psi(x)$. Se $e \in K$, allora $\varphi_{g(e)} = \psi \notin \mathcal{C}$, poiché $\theta \subseteq \psi$. Se $e \notin K$, allora $\varphi_{g(e)} = \theta \in \mathcal{C}$. Di nuovo $e \in \overline{K} \iff g(e) \in A$.
:::

Il teorema trasforma domande su funzioni intere in domande su pezzi finiti. I pezzi finiti formano un insieme r.e. (@exr:cenum-finite-codes). I suoi primi utilizzi sono negativi.

::: proposition prop:cenum-tot (Totalità, vuoto e finitezza)
Nessuno degli insiemi $\mathrm{Tot} = \{ e : \varphi_e \text{ è totale} \}$, $\overline{\mathrm{Tot}}$, $E = \{ e : W_e = \emptyset \}$ e $\mathrm{Fin} = \{ e : W_e \text{ è finito} \}$ è ricorsivamente enumerabile.
:::

::: proof
L'identità è totale, mentre nessuna funzione finita è totale. Quindi la classe delle funzioni totali viola la direzione da sinistra a destra, e $\mathrm{Tot}$ non è r.e. Le altre tre classi contengono la funzione vuota, che è una parte finita di ogni funzione. Per la direzione da destra a sinistra, una classe r.e. che contiene la funzione vuota contiene ogni funzione calcolabile parziale. Nessuna delle tre le contiene tutte, poiché l'identità è totale e ha dominio infinito.
:::

::: lean prop:cenum-tot
:::

Quindi $\mathrm{Tot}$ non è né r.e. né co-r.e. Una riduzione $\mathrm{Tot} \le_m K$ renderebbe $\mathrm{Tot}$ r.e. (@prop:cenum-union), e una verso $\overline{K}$ lo renderebbe co-r.e. Nessuna delle due esiste, e $\mathrm{Tot}$ è più difficile di $K$ nel senso promesso nel Capitolo 7. La @fig:cenum-landscape colloca gli insiemi del capitolo.

::: figure fig:cenum-landscape {fig=f5-cenum-landscape width=0.9}
Gli insiemi r.e. e quelli co-r.e. Si sovrappongono sugli insiemi decidibili, come $\emptyset$ e i numeri pari. $K$ e $K_0$ sono r.e. e non decidibili, e i loro complementari sono co-r.e. e non r.e. Lo stesso vale per $E$, il cui complementare $\{ e : W_e \ne \emptyset \}$ è r.e. $\mathrm{Tot}$ e $\mathrm{Fin}$ non appartengono a nessuna delle due classi.
:::

::: check chk:cenum-rice-shapiro
1. L'insieme $\{ e : 5 \in W_e \}$ è r.e. Quali funzioni finite fanno entrare una funzione nella sua classe?
2. Perché $\{ e : \varphi_e \text{ è la costante } 0 \}$ non è r.e.?
3. $\mathrm{Fin}$ è co-r.e.?
:::
