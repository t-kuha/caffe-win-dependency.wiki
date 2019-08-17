# MNIST

## Create dataset

```PowerShell
> set BACKEND=lmdb

> convert_mnist_data.exe --backend %BACKEND% data/train-images.idx3-ubyte data/train-labels.idx1-ubyte examples/mnist/mnist_train_%BACKEND%
I0817 15:24:36.148756  7696 common.cpp:36] System entropy source not available, using fallback algorithm to
generate seed instead.
I0817 15:24:36.152755  7696 db_lmdb.cpp:40] Opened lmdb examples/mnist/mnist_train_lmdb
I0817 15:24:36.152755  7696 convert_mnist_data.cpp:93] A total of 60000 items.
I0817 15:24:36.152755  7696 convert_mnist_data.cpp:94] Rows: 28 Cols: 28
I0817 15:24:41.033435  7696 convert_mnist_data.cpp:113] Processed 60000 files.

> convert_mnist_data.exe --backend %BACKEND% data/t10k-images.idx3-ubyte data/t10k-labels.idx1-ubyte examples/mnist/mnist_test_%BACKEND%
I0817 15:24:49.952648  5200 common.cpp:36] System entropy source not available, using fallback algorithm to
generate seed instead.
I0817 15:24:49.960641  5200 db_lmdb.cpp:40] Opened lmdb examples/mnist/mnist_test_lmdb
I0817 15:24:49.960641  5200 convert_mnist_data.cpp:93] A total of 10000 items.
I0817 15:24:49.960641  5200 convert_mnist_data.cpp:94] Rows: 28 Cols: 28
I0817 15:24:50.776712  5200 convert_mnist_data.cpp:113] Processed 10000 files.
```

## Train

```PowerShell
> caffe.exe train --solver=examples/mnist/lenet_solver.prototxt
I0817 15:25:20.333501 10132 caffe.cpp:219] Using GPUs 0
I0817 15:25:20.521616 10132 caffe.cpp:224] GPU 0: GeForce GTX 1070
I0817 15:25:20.909369 10132 common.cpp:36] System entropy source not available, using fallback algorithm to
generate seed instead.
I0817 15:25:20.922385 10132 solver.cpp:44] Initializing solver from parameters:

...

I0817 15:25:47.344606 10132 sgd_solver.cpp:105] Iteration 9900, lr = 0.00596843
I0817 15:25:47.559485 10132 solver.cpp:447] Snapshotting to binary proto file examples/mnist/lenet_iter_10000.caffemodel
I0817 15:25:47.571487 10132 sgd_solver.cpp:273] Snapshotting solver state to binary proto file examples/mnist/lenet_iter_10000.solverstate
I0817 15:25:47.577476 10132 solver.cpp:310] Iteration 10000, loss = 0.00286898
I0817 15:25:47.577476 10132 solver.cpp:330] Iteration 10000, Testing net (#0)
I0817 15:25:47.688412  6148 data_layer.cpp:73] Restarting data prefetching from start.
I0817 15:25:47.692431 10132 solver.cpp:397]     Test net output #0: accuracy = 0.99
I0817 15:25:47.692431 10132 solver.cpp:397]     Test net output #1: loss = 0.0317468 (* 1 = 0.0317468 loss)
I0817 15:25:47.692431 10132 solver.cpp:315] Optimization Done.
I0817 15:25:47.692431 10132 caffe.cpp:260] Optimization Done.
```

