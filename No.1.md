### [No.1] Towards better understanding of gradient-based attribution methods for Deep Neural Networks

* Link: [https://arxiv.org/abs/1711.06104](https://arxiv.org/abs/1711.06104)
    
to start train model run code:
> ```bash
> python -u ./models/mnist/MnistTrain.py
> ```
    
see training log at `./trainlog/no1.log`
    
| model_type | activation_type | best_acc |
|--|--|--|
|dnn|relu|98.33%|
|dnn|tanh|97.65%|
|dnn|sigmoid|98.08%|
|dnn|softplus|98.20%|
|cnn|relu|99.26%|
|cnn|tanh|99.14%|
|cnn|sigmoid|99.00%|
|cnn|softplus|99.13%|
