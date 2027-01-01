---
title: Comportamento su tempi lunghi
source: content/C1-numerical-analysis/10-one-step-methods/07-osm-long-time.md
source_hash: "18c550d7"
translator: agent
reviewed_by: ""
---

Il @thm:osm-convergence limita l'errore su un intervallo fisso $[t_0, T]$, e la stima cresce come $e^{\Lambda T}$. Le orbite dei pianeti, le molecole in una simulazione e il pendolo della @fig:osm-pendulum devono essere seguiti per migliaia di periodi. Su intervalli del genere l'ordine di un metodo non è l'unica questione. Conta anche se il metodo conserva le quantità che conserva l'equazione.

## L'energia dell'oscillatore

Prendi l'oscillatore armonico $y_1' = y_2$, $y_2' = -y_1$, con energia $E = \frac{1}{2} (y_1^{2} + y_2^{2})$. Le sue soluzioni sono circonferenze e $E$ è costante. Scrivi $y = y_1 + i y_2$ come numero complesso, così l'equazione diventa $y' = -i y$. Ogni metodo di questo capitolo si riduce a $y_{n + 1} = R(-ih) \, y_n$, con la funzione $R$ dell'equazione di prova $y' = \lambda y$, e l'energia cambia del fattore $\lvert R(-ih) \rvert^{2}$ a ogni passo.

- *Metodo di Eulero:* $R(z) = 1 + z$, e $\lvert 1 - ih \rvert^{2} = 1 + h^{2}$.
- *Metodo di Runge-Kutta classico:* $R(z) = 1 + z + \frac{1}{2} z^{2} + \frac{1}{6} z^{3} + \frac{1}{24} z^{4}$. Un calcolo dà $\lvert R(-ih) \rvert^{2} = 1 - \frac{1}{72} h^{6} + \frac{1}{576} h^{8}$. L'energia diminuisce lentamente.
- *Metodo dei trapezi:* $R(z) = (1 + \frac{1}{2} z) / (1 - \frac{1}{2} z)$, e $\lvert R(-ih) \rvert = 1$, perché numeratore e denominatore sono complessi coniugati. L'energia resta esattamente costante (@exr:osm-trapezoid-energy).

La @fig:osm-energy mostra l'errore relativo di energia su 1000 periodi con 100 passi per periodo, $h = 2\pi/100$. L'energia di Eulero cresce del $48$ per cento nel primo periodo e di un fattore 50 in dieci periodi, poiché $(1 + h^{2})^{1000} = e^{3.94}$. L'errore del RK4 cresce di $8.5 \cdot 10^{-8}$ per periodo, in proporzione al tempo, fino a $8.5 \cdot 10^{-5}$ dopo 1000 periodi. Il quarto metodo, quello di Eulero simplettico, ha un errore grande del $3$ per cento che non cresce affatto.

::: figure fig:osm-energy {fig=c1-osm-energy width=0.8}
Il più grande errore relativo di energia $\lvert E_n / E_0 - 1 \rvert$ in ogni periodo per l'oscillatore armonico, con 100 passi per periodo su 1000 periodi, in scala logaritmica. Il metodo di Eulero esce dal grafico dopo 10 periodi, e l'errore del metodo di Runge-Kutta classico cresce in proporzione al tempo. Il metodo di Eulero simplettico resta vicino a $0.03$, mentre il metodo dei trapezi si mantiene al livello dell'errore di arrotondamento.
:::

La differenza tra il RK4 e il metodo dei trapezi è una questione di struttura, non di ordine: il metodo dei trapezi ha ordine 2 e la sua energia è esatta.

## Il metodo di Eulero simplettico

Scrivi un sistema meccanico come $q' = p$, $p' = F(q)$, con la posizione $q$ e la quantità di moto $p$; per l'oscillatore $F(q) = -q$. Il [metodo di Eulero simplettico]{.idx} aggiorna le due parti una dopo l'altra, ciascuna con i valori più recenti:
$$ p_{n + 1} = p_n + h F(q_n) , \qquad q_{n + 1} = q_n + h p_{n + 1} . $$ {#eq:osm-symplectic-euler}
È esplicito, costa una valutazione di $F$ per passo e ha ordine 1, come il metodo di Eulero.

```go file=examples/C1/ode/ode.go region=symplectic-euler
p1 := axpy(p, h, force(q)) // p_{n+1} = p_n + h F(q_n)
q1 := axpy(q, h, p1)       // q_{n+1} = q_n + h p_{n+1}
return q1, p1
```

Per l'oscillatore mantiene esattamente un'energia vicina. Sia $\tilde E = \frac{1}{2} (p^{2} + q^{2} - h p q)$. Da $p_n = p_{n + 1} + h q_n$ e $q_{n + 1} = q_n + h p_{n + 1}$,
$$ p_n^{2} + q_n^{2} - h p_n q_n = p_{n + 1}^{2} + h p_{n + 1} q_n + q_n^{2} = p_{n + 1}^{2} + q_{n + 1}^{2} - h p_{n + 1} q_{n + 1} , $$
dove l'ultimo passaggio usa $q_{n + 1} (q_{n + 1} - h p_{n + 1}) = q_{n + 1} q_n = q_n^{2} + h p_{n + 1} q_n$. Quindi $\tilde E$ è costante lungo i punti calcolati. Poiché $\lvert pq \rvert \le E$, la vera energia soddisfa $\lvert E_n - \tilde E \rvert \le \frac{1}{2} h E_n$. Qui $E_0 = \tilde E$, poiché $p_0 = 0$, quindi $E_n (1 - \frac{1}{2} h) \le E_0$ e l'errore relativo di energia resta inferiore a $h / (2 - h) = 0.032$ per tutto il tempo, come mostra la @fig:osm-energy.

Questo non vale solo per l'oscillatore. Un metodo è [simplettico]{.idx} se ogni passo conserva le aree nel piano delle fasi e, più in generale, la forma simplettica di un sistema hamiltoniano. Per questi metodi a passo fisso, la teoria dell'analisi dell'errore all'indietro mostra che i punti calcolati sono vicini alla soluzione esatta di un sistema hamiltoniano modificato. L'errore di energia resta allora di ordine $h^{p}$ su tempi che crescono esponenzialmente in $1/h$ [@hairer2006]. Lo studio dei metodi che conservano queste strutture si chiama [integrazione geometrica]{.idx}. Il metodo di Eulero simplettico, il metodo di Störmer-Verlet di ordine 2 e alcuni metodi di Runge-Kutta impliciti sono simplettici; i metodi di Runge-Kutta espliciti come il RK4 non lo sono.

::: pitfall pit:osm-adaptive-structure
Il controllo del passo come nella @sec:osm-step-control distrugge il comportamento su tempi lunghi di un metodo simplettico: con passi che cambiano in base alla soluzione, l'errore di energia torna a crescere. Per simulazioni lunghe di sistemi meccanici, i programmi usano un metodo simplettico a passo fisso, oppure tecniche speciali a passo variabile [@hairer2006].
:::

::: check chk:osm-long-time
1. Di quale fattore varia l'energia dell'oscillatore con il metodo di Eulero con $h = 0.01$ in 1000 passi?
2. Calcola $\lvert R(-ih) \rvert$ per il metodo di Eulero implicito. La sua energia cresce o decade?
3. Per il metodo di Eulero simplettico sull'oscillatore, dimostra che in generale $p_{n + 1}^{2} + q_{n + 1}^{2} \ne p_n^{2} + q_n^{2}$, partendo da $(q_0, p_0) = (1, 0)$.
:::
