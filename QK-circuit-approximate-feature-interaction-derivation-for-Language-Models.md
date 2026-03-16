## problem statement
we previously decomposed the activations post-layernorm, and pre-attention, however, when dealing with Language models, we can't train our own high quality SAE's due to lack of compute and data, and the Sparse autoencoders provided by the labs almost never has SAE's for that spesific location, below is a picture of locations provided by Gemma-Scope 2 SAE's.

<img width="823" height="1359" alt="image" src="https://github.com/user-attachments/assets/61c17e5d-79f5-47ff-bbc1-d6c6a038cf24" />

hence, i come up with an alternative formulation for our theoretical 'feature attraction scores' to derive feature attraction scores per head from pre-layernorm -resid- SAE features.
## Converting Pre-LayerNorm Features to Post-LayerNorm Features

similar to what we have did previously, if we say $$act_i$$ to a token in residual stream and assuming we can mostly decompose it with a Sparse Autoencoder, we can formulize what layernorm does as:

$$LN(act_i) = b_{LN} + W_{LN} \cdot \frac{act_i - \mu_i \vec{1}}{\sigma_i} = W_{LN} \cdot \frac{(\sum f_{ij} V_j + \varepsilon) - \mu_i \vec{1}}{\sigma_i} + b_{LN}$$

Where $$W_{LN}$$ is a Diagonal matrix, afterwards, we can decompose all the feature vectors to $$O_j$$ and $$P_j$$ and $$\varepsilon$$ to $$\varepsilon_o$$ and $$\varepsilon_p$$ for components orthogonal and parallel to the vector $$\vec{1}$$ respectively: 


$$LN(act_i) = b_{LN} + W_{LN} \cdot \frac{\sum f_{ij} O_j + \varepsilon_o + \underbrace{\sum f_{ij} P_j + \varepsilon_p - \mu_i \vec{1}}_{\text{cancel out}}}{\sigma_i}$$

after canceling out, we get:

$$A'_{ab} = \left[ b_{LN} + \frac{\sum f_{aj} O_j + \varepsilon_{ao}}{\sigma_a} W_{LN}^T \right] W_Q^T W_K \left[ b_{LN} + \frac{\sum f_{bj} O_j + \varepsilon_{bo}}{\sigma_b} W_{LN} \right]$$

note that the the addition coming from constant term in right side is coming form all the terms $$b$$, hence it'll be eventually canceled out by softmax, so we write that as a insignificant constant $$C$$

$$A'_{ab} = b_{LN} W_Q^T W_K W_{LN} \frac{\sum f_{bj} O_j + \varepsilon_{bo}}{\sigma_b} + \frac{1}{\sigma_a \sigma_b} \left[ \sum f_{aj} O_j^T + \varepsilon_{ao}^T \right] W_{LN}^T W_Q^T W_K W_{LN} \left[ \sum f_{bj} O_j + \varepsilon_{bo} \right] + C$$

finally we remove the noise terms $$\varepsilon$$ and get the final derivation:

$$A'_{ab} \approx b_{LN}^T W_Q^{(h)T} W_K^{(h)} W_{LN} \sum O_j \cdot \frac{f_{bj}}{\sigma_b} + \sum_{j_1=1}^{n} \sum_{j_2=1}^{n} \frac{f_{aj_1}}{\sigma_a} \cdot \frac{f_{bj_2}}{\sigma_b} \cdot O_{j_1}^T W_{LN}^T W_Q^T W_K W_{LN} O_{j_2} + C$$

note that:
* the fist summation term is same in all receiving nodes, hence we can hypothesize that the features that maximize that feature are going to be diffused across the tokens (after being transformed by $$W_{ov}$$ circuitry).
* the second summation can be interpreted as the summation of attractions across two features, hence we can hypothesize that feature pairs maximizee that summation will be moved to each other by the attention head (also after being transformed by $$W_{ov}$$ circuitry).
