In this meeting, we made a general plan & where to start making the project. we started off by discussing contents of a couple papers on mechanistic interpretability. namely

* [A Mathematical Framework for Transformer Circuits](https://transformer-circuits.pub/2021/framework/index.html)
* [In-Context Learning and Induction Heads](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html)
* [Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html) -not sure but i guess i might have briefly mentioned about this one-
* [Towards Automated Circuit Discovery for Mechanistic Interpretability](https://arxiv.org/abs/2304.14997)

then we mentioned what we might work on in this project, we decided to work on explaining behaviours of already trained bigger models (Top-Down approach), we also decided to focus on circuit discovery on those models, as some possible future paths to follow on the project, we mentioned that we can:
* use circuit discovery to obtain more efficient task-spesific network topologies
* use circuit discovery techniques we have to interpret other types of neural nets -like GNN's etc.-
* propose a novel circuit discovery algoritm

however for the time being we decided to take more basic steps. tasks we decided to do right now are:
* [ ] searching literature for tasks for which 
we will carve the networks we get. possibly making our own ones.
> I have found 3 common benchmarks used in benchmarking automated circuit finding algorithms, all 3 have human detected circuitry on spesific models to compare the algortihm detected circuits against 
> * [IOI](https://arxiv.org/abs/2211.00593) this carves the circuitry from GPT2-small model
> * [GreaterThan](https://arxiv.org/abs/2305.00586) this also carves circuitry from GPT2-small model
> * [Docstring](https://www.alignmentforum.org/posts/u6KXXmKFbXfWzoAXn/a-circuit-for-python-docstrings-in-a-4-layer-attention-only) this carves from a 4 layer transformer accessible from transformerlens library by loading as ```HookedTransformer.from_pretrained( "attn-only-4l")```
> * in general most methods require a corrupted sample for each clean one, and hence most datasets include a mild corruptability of each query in them, in gegneral, clean versions have some implications on the next token, and corrupted versions try to be as similar to the clean ones while avoiding the implication, programming languages are a good way to represent this, for example, in java ```int[] data1 = {1,2};data1 = new``` is likely be followed by ```int```(or ```int[]```) token, but the sentence ```int[] data1 = {1,2};data2= new``` does not have that implication, while being almost identical in terms of the shape
* [ ] searching literature for different approaches on automated circuit discovery, and implementing them. to get a grasp on what has been done and what can be done.
> I'm still erading papers & implementations yet, but some of the papers i've found:
> * [ACDC](https://arxiv.org/abs/2304.14997) [code](https://github.com/ArthurConmy/Automatic-Circuit-Discovery)
> * [Edge Attribution Patching](https://arxiv.org/abs/2310.10348) this paper aims to calculate edge importances in 2 forward and 1 backward pass, by approximating individual activations' effect on result via 1st order taylor expansion. [code](https://github.com/Aaquib111/edge-attribution-patching/tree/minimal-implementation)
> * [Edge Attribution Patching w Integrated Gradients](https://arxiv.org/abs/2403.17806) this paper builds on the previous paper and changes one big exrtapolation to multiple small ones, gets higher faithfullness in original model than EAP by this. [code](https://github.com/hannamw/eap-ig)
> * [Sparse Feature Circuits](https://arxiv.org/abs/2403.19647) this paper tries to interpret the nodes of the graph as features of a Sparse Auotencoder, it results in pretty interpretable circuits and is a pretty good way to look at the problem, as you can label the nodes with their approhimate meaning directly, as an example i've created the circuit below performing task of deciding whether a word gets -s suffix in simple present tense, using it's code at its repo it's full code is [here](https://github.com/saprmarks/feature-circuits)
 <img width="3936" height="1211" alt="pythia-70m-deduped_rc_train_n100_aggnone_node0 1_edge0 01" src="https://github.com/user-attachments/assets/dec02abe-14c1-49e4-97c6-fcc8ef84c052" /> 

> ### Some Gradient Based Methods
> * [edge pruning](https://arxiv.org/abs/2406.16778): this paper proposes to hold the residual stream as a disentangled set of vectors, and learning a masking that changes original activations to corrupted ones to increase the computation graph's sparsity while staying as faithful to the original model, i haven't been able to read the implementation in detail yet, however it claims to surpass the faithfullness of both ACDC and EAP in a time efficient manner. it's code can be found [here](https://github.com/princeton-nlp/Edge-Pruning)

> * [IBCircuit](https://raw.githubusercontent.com/mlresearch/v267/main/assets/bian25a/bian25a.pdf) this paper is quite new and doesn't have many citations yet, however i included it because it tries to isolate circuits by introducing gaussian noise to edges to minimize the network's [Information Bottleneck](https://en.wikipedia.org/wiki/Information_bottleneck_method) score, and since we talked briefly about introducing noise to circuits, the main motivation of authors as i understand is that it does not rely on ablating edges with corrupted activations hence does not require corrupted queries for each clean query. i haven't been able to read it but it's code is [here](https://github.com/ivanniu/IBCircuit)

* [ ] getting access to school's GPU cluster, to make our experiments.
