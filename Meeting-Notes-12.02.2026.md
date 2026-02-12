in this meeting, we discussed in which path to progress:
* we decided that while we might go back to language models, we'll try out the circuit discovery on vision transformers first
* we discussed whether adversarial attacks will give the most interpretable circuitry, and we might also apply our pipeline to other image modifications, like color filters, scaling, rotation etc.
* for now, we'll use the the pga-generated adversarial images on CIFAR-10 dataset, the attacks ,for now, are made on total loss function, however, once the circuit discovery pipeline is finished we might try out different attacks, or attacks on different aspects, other than raw loss function.
* right now, we decided to prioritize the implementation of automated circuit discovery through EAP -or maybe EAP-IG for more accuracy- on ViT family of models, finish before next week's meeting if possible, and check the resulting circuitry on current dataset before we move forward.

