---
title: Riepilogo
source: content/A3-groups/06-symmetric-alternating/summary.md
source_hash: "e1cf6600"
translator: agent
reviewed_by: ""
---

- Ogni permutazione è un prodotto di cicli disgiunti, unico a meno dell'ordine dei fattori (@thm:alt-cycle-decomposition). I cicli sono le orbite di $\langle \sigma \rangle$, e l'ordine è il mcm delle lunghezze dei cicli.
- Il coniugio cambia i nomi: $\sigma (a_1\ \dots\ a_k) \sigma^{-1} = (\sigma(a_1)\ \dots\ \sigma(a_k))$. Due permutazioni sono coniugate in $S_n$ esattamente quando hanno lo stesso tipo di ciclo (@thm:alt-conjugacy), e una classe ha $n!/\prod_k k^{m_k} m_k!$ elementi (@prop:alt-class-size).
- Le trasposizioni generano $S_n$, e lo fanno anche le trasposizioni adiacenti (@prop:alt-transpositions-generate). Il segno è un omomorfismo, una trasposizione è dispari, e un $k$-ciclo ha segno $(-1)^{k-1}$ (@prop:alt-sign-hom).
- Il gruppo alternato $A_n$ è il nucleo del segno, di ordine $n!/2$ (@def:alt-alternating-group). È generato dai 3-cicli (@prop:alt-three-cycles-generate).
- Una classe di $S_n$ contenuta in $A_n$ si spezza in due classi di $A_n$ esattamente quando il centralizzatore è contenuto in $A_n$, cioè quando le lunghezze dei cicli sono dispari e distinte (@prop:alt-class-split). $A_4$ ha le classi $1, 3, 4, 4$ e $A_5$ le classi $1, 15, 20, 12, 12$.
- Nel quindici, un percorso che riporta il vuoto al suo posto produce una permutazione pari (@prop:alt-fifteen-puzzle), e ogni permutazione pari è raggiungibile. Nel cubo, le permutazioni di angoli e spigoli hanno lo stesso segno (@prop:alt-rubik-parity), e il gruppo ha $43\,252\,003\,274\,489\,856\,000$ elementi.
- $A_5$ è semplice, per le dimensioni delle sue classi (@thm:alt-a5-simple), e lo è anche il gruppo delle rotazioni dell'icosaedro. $A_n$ è semplice per $n \geq 5$, tramite commutatori che producono un 3-ciclo (@thm:alt-an-simple), e i sottogruppi normali di $S_n$ sono $\{e\}$, $A_n$ e $S_n$ (@cor:alt-normal-sn).
- Una catena di stabilizzatori dà $|G|$ come prodotto delle dimensioni delle orbite elementari (@prop:alt-chain-order) e verifica l'appartenenza con il setaccio (@alg:alt-sift). Il lemma di Schreier fornisce generatori di uno stabilizzatore (@lem:alt-schreier), e l'algoritmo di Schreier-Sims costruisce la catena dai generatori (@alg:alt-schreier-sims).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $A_n$ | il gruppo alternato delle permutazioni pari di $n$ punti | @sec:alt-sign |
