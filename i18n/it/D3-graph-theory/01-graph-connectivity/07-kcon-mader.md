---
title: I grafi densi hanno sottografi altamente connessi
source: content/D3-graph-theory/01-graph-connectivity/07-kcon-mader.md
source_hash: "aeaa9e7b"
translator: agent
reviewed_by: ""
---

Due copie disgiunte di $K_{100}$ hanno $\delta = 99$ e $\kappa = 0$, ma ogni copia è 99-connessa. Mader dimostrò che abbastanza archi obbligano sempre il grafo ad avere un sottografo altamente connesso [@mader1972].

Il [grado medio]{.idx} di un grafo con $n$ vertici e $m$ archi è $2m/n$, per il lemma delle strette di mano (@thm:handshake). Per un sottografo $H$ indichiamo con $n_H$ e $m_H$ il suo numero di vertici e archi.

::: theorem thm:kcon-mader (Teorema di Mader) {lean="none: needs the vertex connectivity of subgraphs; the extremal proof is long"}
Sia $k \ge 1$. Ogni grafo $G$ con grado medio almeno $4k$ ha un sottografo $(k + 1)$-connesso $H$ con $m_H/n_H > m/n - k$.
:::

La dimostrazione che segue è quella di [@diestel2017, Sezione 1.4]. Sceglie il più piccolo sottografo che è denso in un certo senso. Un insieme separante di al più $k$ vertici lo spezzerebbe in due parti, e una di queste sarebbe densa nello stesso senso.

::: proof
Sia $\gamma = m/n \ge 2k$. Chiama [ricco]{.idx} un sottografo $H$ di $G$ quando
$$ n_H \ge 2k \quad \text{e} \quad m_H > \gamma\,(n_H - k) . $$ {#eq:kcon-rich}
Il grafo $G$ è ricco: ha un vertice di grado almeno $4k$, quindi $n \ge 4k + 1$, e $m = \gamma n > \gamma(n - k)$. Scegli un sottografo ricco $H$ con il minor numero possibile di vertici.

Nessun sottografo ricco ha esattamente $2k$ vertici, perché altrimenti avrebbe più di $\gamma k \ge 2k^2$ archi, mentre $K_{2k}$ ha $k(2k - 1) < 2k^2$ archi. Quindi $n_H \ge 2k + 1$. Se un vertice $v$ di $H$ avesse grado al più $\gamma$ in $H$, allora $H - v$ avrebbe $n_H - 1 \ge 2k$ vertici e
$$ m_{H - v} \ge m_H - \gamma > \gamma(n_H - k) - \gamma = \gamma\bigl((n_H - 1) - k\bigr) $$
archi, quindi $H - v$ sarebbe ricco con meno vertici. Perciò ogni vertice di $H$ ha grado strettamente maggiore di $\gamma$ in $H$, e $n_H > \gamma$.

Supponi che $H$ non sia $(k + 1)$-connesso. Poiché $n_H \ge 2k + 1 > k + 1$, esiste un insieme $S$ di al più $k$ vertici tale che $H - S$ è disconnesso. Sia $V_1$ l'insieme dei vertici di una componente connessa di $H - S$ e $V_2$ il resto di $H - S$. Sia $H_1$ il sottografo di $H$ indotto da $V_1 \cup S$ e $H_2$ il sottografo indotto da $V_2 \cup S$. Ogni arco di $H$ appartiene a $H_1$ oppure a $H_2$, poiché nessun arco unisce $V_1$ a $V_2$. Un vertice $v \in V_1$ ha tutti i suoi vicini in $H_1$, quindi $n_{H_1} \ge \deg_H(v) + 1 > \gamma \ge 2k$, e nello stesso modo $n_{H_2} \ge 2k$. Quindi $H_1$ e $H_2$ soddisfano la prima condizione dell'@eq:kcon-rich e hanno meno vertici di $H$. Per la scelta di $H$, non sono ricchi: $m_{H_i} \le \gamma(n_{H_i} - k)$. Allora
$$ m_H \le m_{H_1} + m_{H_2} \le \gamma\,(n_{H_1} + n_{H_2} - 2k) \le \gamma\,(n_H - k) , $$
poiché $n_{H_1} + n_{H_2} = n_H + \lvert S \rvert \le n_H + k$. Ma $H$ è ricco, una contraddizione. Quindi $H$ è $(k + 1)$-connesso.

Infine, $m_H > \gamma(n_H - k)$ dà $m_H/n_H > \gamma - \gamma k/n_H > \gamma - k$, poiché $n_H > \gamma$.
:::

La costante 4 non è la migliore, ma la soglia deve crescere in modo lineare con $k$. Il grafo $K_{k, N}$ ha grado medio vicino a $2k$ e non ha nessun sottografo $(k + 1)$-connesso, poiché un vertice del suo lato grande ha grado $k$. L'@exr:kcon-edge-mader dimostra l'analogo per la connettività per archi.

::: check chk:kcon-mader
1. Quale sottografo trova la dimostrazione in $K_9$ per $k = 2$? È 3-connesso?
2. Dove la dimostrazione usa la condizione $n_H \ge 2k$ dell'@eq:kcon-rich? Che cosa succede per $K_1$ senza di essa?
:::
