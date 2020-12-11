# Searching for Learning Rates Using The Adam Optimizer
![mr_baseresnet_hyp](https://user-images.githubusercontent.com/43583679/101925017-624d3d00-3b9f-11eb-8db0-9bf7472ce3f1.PNG)\
*Figure 1:* **(Top and Bottom Left)** *Training and validation losses of ResNet50 as a function of learning rate after 1 epoch.*
**(Top and Bottom Right)** *Training and validation losses of ResNet50 as a function of learning rate after 5 epoch.*
***
In my very limited experience fine-tuning the ResNet architectures, I have found that they are more responsive to lower learning rates. By responsive, I mean not exhibiting some strange saturation behavior in their accuracies. Here, I believe it is no different. I see that the first epoch is much more narrow being centered at about `2e-4`, whereas after fifth epoch the training loss has widened considerably and is now centered at just left of `1e-4`.\
Something to note here though, is that the findings from 1 epoch were not generalizable: which is to say that no significant trends are seen in the validation loss.

***

What I will try next is: **(1)** learning ResNet50 architectures with vanilla Adam and compare it with **(2)** Adam with a scheduler that rapidly reduce the learning rate by about a factor of 10 within the first 5 epochs.\
After performing this, I will fit a final ResNet50 and investigate whether or not regularization is needed.