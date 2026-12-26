---
title: Estensioni di Galois
source: content/A6-modules/05-tensor-modules/08-tnsm-link-a5.md
source_hash: "a03cad09"
translator: agent
reviewed_by: ""
---

## Estensioni di Galois {#sec:tnsm-a5-link link=A5}

Questa sezione facoltativa fa un collegamento con la teoria di Galois. Il Capitolo 4 e il Capitolo 6 di A5 studiano un'estensione finita $K/k$ attraverso polinomi minimi e automorfismi. La @sec:tnsm-fields suggerisce un secondo punto di vista, attraverso l'algebra $K \otimes_k K$. Questa algebra è $K \times K$ nell'@ex:tnsm-sqrt2, $K$ per un campo più grande nell'@ex:tnsm-cube-root, e ha un nilpotente non nullo nell'@ex:tnsm-inseparable.

Un anello commutativo è ridotto quando il suo unico nilpotente è $0$.

1. Un'estensione finita $K/k$ è [[separable-extension|separabile]] esattamente quando $K \otimes_k K$ è ridotto.
2. Un'estensione finita $K/k$ di grado $n$ è [[galois-extension|di Galois]] esattamente quando $K \otimes_k K \cong K^n$ come algebre su $K$, con $K$ che agisce sul fattore di destra.

Per il punto 1, sia $K/k$ separabile (@def:sepn-separable). Per il @thm:sepn-primitive-element, $K = k(\alpha) \cong k[x]/(f)$, con $f$ il polinomio minimo di $\alpha$. Poiché $f$ non ha radici multiple, il @thm:tnsm-fields rende $K \otimes_k K$ un prodotto di campi. Viceversa, sia $\beta \in K$ inseparabile, con polinomio minimo $m_\beta$ su $k$. Allora $k$ ha caratteristica $p > 0$, e la @prop:sepn-inseparable-form dà $m_\beta = q(x^p)$ con $q(\beta^p) = 0$. Quindi $y - \beta^p$ divide $q(y)$ in $K[y]$, e $(x - \beta)^p = x^p - \beta^p$ divide $m_\beta$ in $K[x]$. Per il @thm:tnsm-fields, $K \otimes_k k(\beta) \cong K[x]/(m_\beta)$ ha un nilpotente non nullo. Una base di $K$ su $k$ che estende una base di $k(\beta)$ rende $K \otimes_k k(\beta)$ un sottoanello di $K \otimes_k K$ (@prop:tnsm-direct-sums), quindi $K \otimes_k K$ non è ridotto.

Per il punto 2, sia $K/k$ di Galois con gruppo $G$. Allora $K = k(\alpha)$, e il polinomio minimo $f$ di $\alpha$ si spezza su $K$ negli $n$ fattori distinti $x - \sigma(\alpha)$, $\sigma \in G$. Quindi il @thm:tnsm-fields dà
$$ K \otimes_k K \cong K[x]/(f) \cong K^n, \qquad a \otimes b \mapsto \bigl(\sigma(a)b\bigr)_{\sigma \in G} . $$
Viceversa, sia $K \otimes_k K \cong K^n$ come algebre su $K$. Un omomorfismo di $K$-algebre $K^n \to K$ manda in $1$ un idempotente della base canonica e in $0$ gli altri, quindi queste applicazioni sono le $n$ proiezioni. Ognuna dà un omomorfismo di $K$-algebre $\pi : K \otimes_k K \to K$. Allora $\sigma(a) = \pi(a \otimes 1)$ è un'immersione $k$-lineare $K \to K$, suriettiva poiché $K$ ha dimensione finita, e $\pi(a \otimes b) = \sigma(a)b$. Quindi le $n$ applicazioni $\pi$ danno $n$ automorfismi distinti, e $|\operatorname{Aut}(K/k)| \geq n = [K : k]$. La disuguaglianza $|\operatorname{Aut}(K/k)| \leq [K : k]$ della @prop:sepn-aut-equality dà l'uguaglianza. Per la condizione (c) del @thm:ftgt-galois-equiv, $K/k$ è di Galois.

L'@ex:tnsm-cube-root è il caso intermedio: $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ è separabile ma non di Galois. Il suo quadrato tensoriale è un prodotto di campi, con un fattore $K$ per il suo unico automorfismo.
