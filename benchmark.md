- mobilenet benchmark on xiaomi MI5    
  fator=1.0 单线程

  | framework     | speed    | cpu     | memory   | size     |
  |:-------------:|:--------:|:-------:|:--------:|:--------:|
  |paddlepaddle   |  320ms   | 25%     | 22M      |  3M      |
  |tensorflow-lite|          |         |          |          |
  |ncnn           |          |         |          |          |
  |ncnn(2 threads)|          |         |          |          |
  |ncnn(4 threads)|          |         |          |          |
  |caffe2         |          |         |          |          |