after our discussion about training a SAE and clipping it's activations to map the activations to 'valid manifold', i did a primitive implementation of what we discussed, and got some -not so birght results-

**Sparse autoencoder:** is trained to get an overcomplete basis of its input domain, satisfying

$$x = \sum_{k=1}^{n\_\text{sae}} a_k v_k + b + \epsilon$$

$$s.t.$$ $$||v_k||_2 = 1 \quad \forall k$$

## my methodology

following the intuition that most attacks target only a few edges rooting from $$input$$ and $$m11$$ (last mlp) nodes, i trained a SAE on the activations on the $$input$$ node activations, and on the training set of CIFAR-10 dataset, i collected (for every feature nad also residual) :
* max activation
* mean activation, given activation is nonzero
* 0.999 quantile, of acts. given nonzero
* 0.99 quantil of acts. given nonzero
and then i clipped the activations in SAE basis to to be at max mean activation before remapping to input domain, i tried other ways too, however this was performing much better. one important detail is i have used no adversarial examples here, to avoid overfitting.

## results
* clean images no intervention accuracy : %98
* corrupted images no intervention accuracy: %0
* clean images, intervention accuracy : %90
* corrupted images, intervention accuracy: %27

given there's more work doing purification, mainly based on diffusion models, i the results are not quite impressive, however, there are several subtleties we can add to this framework ones that i can think of are:

* edge based intervention: we did node based intervention (for simplicity) but our investigations mainly found edge concentrations, we can do edge based intervention to keep the clean accuracy higher
* more SAE's: we might increase our coverage of edges by training simply more SAE's at different activation locations, which will be an obvious but expensive step.

## novelty

current sota actually can use diffusion or less expensive similar architectures to get near-clean scores on corrupted images, [reference1](https://arxiv.org/abs/2205.07460) [refernce2](https://arxiv.org/abs/2408.17064)

