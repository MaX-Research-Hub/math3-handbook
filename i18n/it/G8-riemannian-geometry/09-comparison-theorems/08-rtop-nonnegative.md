---
title: Curvatura non negativa
source: content/G8-riemannian-geometry/09-comparison-theorems/08-rtop-nonnegative.md
source_hash: "76de717f"
translator: agent
reviewed_by: ""
---

Per $K \ge k > 0$ il gruppo fondamentale è finito (@thm:svar-bonnet-myers). Per $K \ge 0$ può essere infinito, come per un toro piatto. Ma non può essere complicato.

## Generatori corti

::: theorem thm:rtop-gromov-generators (Gromov)
Sia $M$ una varietà riemanniana completa, connessa, di dimensione $n \ge 2$ con $K \ge 0$. Allora $\pi_1(M)$ è generato da al più $3^n$ elementi.
:::

::: proof
*Idea: scegli i generatori del gruppo delle trasformazioni di rivestimento uno dopo l'altro, ognuno il più corto possibile. Per il teorema di Toponogov formano angoli di almeno $60°$.*

*La scelta.* Sia $\pi \colon \tilde{M} \to M$ il rivestimento universale (@thm:covr-universal) con la metrica che rende $\pi$ un'isometria locale. È completa (@cor:hori-covering-complete) con $K \ge 0$. Il gruppo $\Gamma$ delle trasformazioni di rivestimento è formato da isometrie ed è isomorfo a $\pi_1(M)$ (@thm:covr-deck-group). Fissa $\tilde{p} \in \tilde{M}$ e poni $|g| = d(\tilde{p}, g\tilde{p})$. I punti $g\tilde{p}$ sono distinti al variare di $g$ e formano una fibra di $\pi$, che è chiusa e discreta. Le palle chiuse sono compatte, quindi ogni palla ne contiene solo un numero finito. Scegli $g_1 \ne 1$ con $|g_1|$ minimo. Se $g_1, \dots, g_j$ non generano $\Gamma$, scegli $g_{j+1}$ con $|g_{j+1}|$ minimo tra tutti gli elementi fuori dal sottogruppo generato da $g_1, \dots, g_j$. I $g_j$ si dicono **generatori corti**.

*Gli angoli.* Sia $i < j$. Allora $|g_i| \le |g_j|$. L'elemento $g_i^{-1} g_j$ sta anch'esso fuori dal sottogruppo generato da $g_1, \dots, g_{j-1}$. Quindi $d(g_i\tilde{p}, g_j\tilde{p}) = |g_i^{-1} g_j| \ge |g_j|$. Sia $v_i$ il vettore iniziale di una geodetica minima di velocità unitaria da $\tilde{p}$ a $g_i \tilde{p}$ e sia $\alpha$ l'angolo fra $v_i$ e $v_j$. Per il @thm:rtop-toponogov con $k = 0$
$$ |g_j|^2 \le |g_i|^2 + |g_j|^2 - 2|g_i| |g_j| \cos\alpha . $$ {#eq:rtop-sixty}
Quindi $\cos\alpha \le \frac{|g_i|}{2|g_j|} \le \frac12$ e $|v_i - v_j|^2 = 2 - 2\cos\alpha \ge 1$.

*Il conteggio.* Scegli $m$ elementi. Le palle aperte di raggio $\frac12$ attorno a $v_1, \dots, v_m$ in $T_{\tilde{p}}\tilde{M}$ sono disgiunte e tutte contenute nella palla di raggio $\frac32$ attorno a $0$ (@fig:rtop-generators). Confronta i volumi: $m \, (\frac12)^n \le (\frac32)^n$, quindi $m \le 3^n$. Così la scelta termina e i $g_j$ generano $\Gamma$.
:::

::: figure fig:rtop-generators {fig=g8-rtop-generators width=1.0}
(a) Il reticolo generato da $(1, 0)$ e $(0.3, 1.1)$ e i suoi generatori corti $g_1$ e $g_2$. Il terzo lato del triangolo non è più corto di $g_2$, quindi l'angolo in $0$, che è $74.74°$, è almeno $60°$. (b) Il conteggio per $n = 2$: le circonferenze di raggio $\frac12$ attorno a versori con angoli di $60°$ non si sovrappongono e tutte stanno nella circonferenza di raggio $\frac32$.
:::

::: example ex:rtop-lattices (Tori piatti)
Sia $M = \mathbb{R}^n/\Lambda$ con un reticolo $\Lambda$ e $\tilde{p} = 0$. Allora $\Gamma = \Lambda$, $|g|$ è la lunghezza abituale e $g_1$ è un vettore minimo di $\Lambda \setminus \{0\}$. Per $\Lambda = \mathbb{Z}^n$ ottieni la base standard, a meno dei segni e dell'ordine. Per dieci reticoli casuali in $\mathbb{R}^3$ il nostro programma trova in ogni caso tre generatori corti, con angoli minimi fra $63.75°$ e $87.69°$.

Possono esserci più di $n$ generatori corti. In $\mathbb{R}^4$ sia $\Lambda$ generato da $\mathbb{Z}^4$ e da $h = \frac12(1, 1, 1, 1)$. Tutti i vettori di $\Lambda \setminus \{0\}$ hanno lunghezza almeno $1$. Possiamo quindi scegliere $e_1, e_2, e_3, e_4$. Generano solo $\mathbb{Z}^4$ e possiamo prendere $h$ come quinto. Il suo angolo con ogni $e_i$ è $60°$.
:::

## Tre fatti senza dimostrazione

*L'anima.* Cheeger e Gromoll hanno dimostrato il fatto seguente [@cheegergromoll1972]. Sia $M$ completa, connessa e non compatta con $K \ge 0$. Allora $M$ ha una sottovarietà totalmente geodetica compatta $S$ senza bordo, l'*anima*, e $M$ è diffeomorfa al fibrato normale di $S$. Su un cilindro piatto ogni geodetica chiusa $S^1 \times \{s\}$ è un'anima. Perelman ha dimostrato che $S$ è un punto, e quindi $M$ è diffeomorfa a $\mathbb{R}^n$, se $K > 0$ per tutti i piani in un punto di $M$ [@wilking2006, Sezione 3]. Il primo passo della dimostrazione del teorema è l'@exr:rtop-horoball.

*Numeri di Betti.* Sia $M$ completa e connessa di dimensione $n$ con $K \ge 0$ e sia $F$ un campo. Gromov ha dimostrato che la somma delle dimensioni di tutti gli $H_i(M; F)$ è al più un numero $C(n)$ [@gromov1981]. Quindi una somma connessa di troppe copie di $\mathbb{C}P^2$ non ha metrica con $K \ge 0$. La dimostrazione usa i punti critici delle funzioni distanza e il teorema di Toponogov.

*Curvatura di Ricci.* Sia $M$ completa con solo $\operatorname{Ric} \ge 0$. Milnor congetturò che $\pi_1(M)$ è finitamente generato. Bruè, Naber e Semola hanno trovato una varietà completa di dimensione $7$ con $\operatorname{Ric} \ge 0$ e $\pi_1(M) = \mathbb{Q}/\mathbb{Z}$ [@bruenabersemola2025]. Questo gruppo non è finitamente generato, quindi il @thm:rtop-gromov-generators non vale per $\operatorname{Ric}$.

::: check chk:rtop-nonnegative
1. Sia $M$ completa, connessa e piatta di dimensione $2$. Quanti generatori corti può avere $\pi_1(M)$ per il piano, per il cilindro e per un toro?
2. Dove la dimostrazione usa che i $g_j$ sono scelti il più possibile corti?
3. Perché la dimostrazione usa il rivestimento universale e non i lacci in $M$?
:::
