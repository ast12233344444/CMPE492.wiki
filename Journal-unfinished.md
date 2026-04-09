projected score:

$$
\text{Score}_{l-1, i \rightarrow l, j} = \text{Proj}_{v_j} \left[ \text{LN}_l \left( f_i \sum_{h \in H} a_{ji} W_{ov}^{(h)} v_i \right) \right]
$$

Also

$$
\text{Score}_{l-k, i \rightarrow l, j} = \sum_{m \in [0, n_{SAE}]}{\text{Score}_{l-k, i \rightarrow l-k+1, m} \cdot \text{Score}_{l-k+1, m \rightarrow l, j}}
$$

Normally, full effect would be given as, had we not constrainted effects to traverse only one layer at a time:

$$
\text{Score}_{l-k, i \rightarrow l, j} = \sum_{x \in [1, k]}{\sum_{m \in [0, n_{SAE}]}{\text{Score}_{l-k, i \rightarrow l-k+x, m} \cdot \text{Score}_{l-k+x, m \rightarrow l, j}}}
$$

with edge cases

$$
\text{Score}_{l, i \rightarrow l, j} = 0, i \neq j
$$
$$
\text{Score}_{l, i \rightarrow l, j} = 1, i = j
$$

NOTE: The layer normalization is defined as:

$$
\text{LN}_l(V) = b_l + W_l \cdot \frac{V - \text{Proj}_{\rightarrow 1}(V)}{\sigma_l}
$$