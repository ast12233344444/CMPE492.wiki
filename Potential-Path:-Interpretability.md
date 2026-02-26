## Initial Derivations

the derivations about transformer circuits is taken from [here1](https://transformer-circuits.pub/2021/framework/index.html) and ones regarding Sparse Autoencodes is taken from [here2](https://transformer-circuits.pub/2023/monosemantic-features/index.html)

**Sparse autoencoder:** we train a 2 layer mlp to serve as an overcomplete basis for activations in a given location in a model, satisfying

$$x = \sum_{k=1}^{n\_\text{sae}} a_k v_k + b + \epsilon$$

$$s.t.$$ $$||v_k||_2 = 1 \quad \forall k$$


**Multi Head Attention Formulation**: mostly following the workpreviously done, we can write out the transformation done by a multi-head attention layer as following: 

**and we can write transformation from pre to post attention as:**

$$[\text{token}]_i := [\text{token}]_i + \sum_{h \in H} \sum_{j=1}^{n_{\text{token}}} \left[ \frac{\exp({A'}^{(h)}_{ij})}{\sum_{k=1}^{n_{\text{token}}} \exp({A'}^{(h)}_{ik})} \cdot W_O^{(h)} \cdot W_V^{(h)} \cdot [\text{token}]_j \right]$$

where $$H$$ is set of all heads in a layer and the matrix $$A'$$ is the pre-softmax attention matrix, which we'll investigate under $$QK$$ circuit

## OV circuit

we can now interpret the effect of having a feature at a given embedding on out output probabilities

$$P(y_i | f_m \neq 0 \text{ at layer } n) - P(y_i)$$

$$= \sum_{h \in H(n)} \mathbb{E}_j \left[ A_{0j} | \text{token } j \text{ has feature } m \right] W_O^{(h)} \cdot W_V^{(h)} \cdot v_m \cdot \mathbb{E}(f_m | f_m > 0)$$

$$\approx \mathbb{E}_j \left[ A_{0j} | \text{token } j \text{ has feature } m \right] \cdot \mathbb{E}(f_m | f_m > 0) \cdot \nabla_{\text{resid}_0} P_{y_i} \cdot \sum_{h \in H(n)} W_O^{(h)} W_V^{(h)} v_m$$

where $$resid_0$$ is the first token that is fed into the clasifier, i expect this approximation to be highly accurate, because there is very little nonlinearity between the first token in residual stream and the logit (only a layernorm)

## QK circuit

**pre-softmax attention:**

$$A' = x^T W_Q^T W_K x \in \mathbb{R}^{n_{\text{token}} \times n_{\text{token}}}$$

**a specific attention coeff:**

$${A'}^{(h)}_{ij} = x_i \cdot W_Q^T W_K x_j = \left( \sum_{k=1}^{n_{\text{sae}}+1} a_{ik} v_k + \epsilon_1 \right) W_Q^{(h)^T} W_K^{(h)} \left( \sum_{m=1}^{n_{\text{sae}}+1} a_{jm} v_m + \epsilon_2 \right)$$

**(ignore $\epsilon$'s $\Rightarrow$)**

$${A'}^{(h)}_{ij} = \sum_{k=1}^{n_{\text{sae}}+1} \sum_{m=1}^{n_{\text{sae}}+1} a_{ik} \cdot a_{jm} \cdot [ v_k^T W_Q^{(h)^T} W_K^{(h)} v_m ]$$

(we added bias term to summation as another feature vecotr, with constant activation 1)
from here, we can hypothesize that at each layer, an attetnion head given have tendency to carry certain features to some other features under  transformation dictated by $$OV$$ circuit, however as much as it is easy to think that way, this might not be the case in practice and we must experiment on our candidate features to see if they really 'absorb' on another, as some features may be highly coupled in the activations, but may have neutralising effects, since those features are 'packaged' together all the time, we might not see the carrying effect proposed by this derivation in practice.

## visualising features:

of course, finding the feature interactions doesn't mean a lot if we can't find what they mean in the first place one [recent paper](https://neurips.cc/virtual/2025/loc/san-diego/poster/118006) i found does this interpretation by finding the images at which the feature is activated the most, and manually interpret those images

alternatively, we can try to make interpretations similar to the ones [here](https://distill.pub/2020/circuits/zoom-in/) one problem that we might encounter is that ViT's seperate images into patches, which might give ugly results for our purpose, to deal with this issue we might try generating 'on manifold' images by parametrizing the latent space of a generator model instead of the full input space, which has way more degrees of freedom. a similar methodology is employed [here](https://arxiv.org/abs/1812.00740) for generating on-manifold adversarial examples.

## novelty

while there's a lot of work done on especially SAE's in mechanistical interpretability, the method is fairly new, and i couldn't find a work doing feature interactions exactly in the way i stated above -might be that i'm missing something-
