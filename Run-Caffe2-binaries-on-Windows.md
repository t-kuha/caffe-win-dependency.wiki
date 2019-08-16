#### make_mnist_db
```PowerShell
> make_mnist_db.exe ^
--image_file t10k-images-idx3-ubyte ^
--label_file t10k-labels-idx1-ubyte ^
--output_file <Output directory name> ^
--db leveldb ^
--channel_first 0 
```