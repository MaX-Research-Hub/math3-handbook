---
title: La stessa forma da lontano
source: content/G17-geometric-group-theory/02-quasi-isometries/01-qiso-opening.md
source_hash: "05161aa5"
translator: agent
reviewed_by: ""
---

Confrontiamo tre coppie di spazi e guardiamo solo le grandi distanze.

I numeri interi $\mathbb{Z}$ stanno sulla retta $\mathbb{R}$. Nessuna applicazione $\mathbb{R} \to \mathbb{Z}$ conserva tutte le distanze, perché non può essere iniettiva. Ma l'applicazione che approssima per difetto cambia ogni distanza al più di $1$. Se $|x - y| = 1000$, un errore così non conta.

Il gruppo $\mathbb{Z}^2$ sta nel piano. La sua metrica delle parole rispetto ai generatori $(1, 0)$ e $(0, 1)$ è $|x| + |y|$, mentre il piano ha distanza $\sqrt{x^2 + y^2}$. Da $(0, 0)$ a $(n, n)$ queste valgono $2n$ e $\sqrt2 \, n$. La differenza cresce con $n$, ma il fattore non supera mai $\sqrt2$.

Nella terza coppia tutti e due gli spazi sono alberi. Sia $T_k$ l'albero in cui ogni vertice ha valenza $k$. A distanza $n \geq 1$ da un vertice, $T_3$ ha $3 \cdot 2^{n-1}$ vertici e $T_4$ ne ha $4 \cdot 3^{n-1}$. Le palle grandi di $T_4$ hanno molti più vertici, quindi nessuna applicazione da $T_4$ a $T_3$ cambia tutte le distanze di al più una costante. La Sezione 2.2 trova invece un'applicazione da $T_3$ a $T_4$ che le cambia di un fattore al più $2$ e di un errore al più $1$.

Quindi ammettiamo sia un fattore sia un errore. Non chiediamo niente sulle piccole distanze: l'applicazione può non essere continua né iniettiva. La Sezione 2.5 elenca ciò che resta comunque.

::: check chk:qiso-opening
1. Di quanto può cambiare una distanza l'applicazione $\mathbb{R} \to \mathbb{Z}$ che approssima all'intero più vicino?
2. Esiste un'applicazione $\mathbb{Z}^2 \to \mathbb{R}^2$ che cambia tutte le distanze, da $|x| + |y|$ a $\sqrt{x^2 + y^2}$, di al più una costante e ha la forma $(x, y) \mapsto (ax, by)$?
:::
