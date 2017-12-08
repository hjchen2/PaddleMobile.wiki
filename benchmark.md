- mobilenet benchmark on xiaomi MI5    
  fator=1.0

  | framework     | speed    | cpu     | memory   | size     |
  |:-------------:|:--------:|:-------:|:--------:|:--------:|
  |paddlepaddle   |  320ms   | 25%     | 22M      |  3M      |
  |tensorflow-lite|          |         |          |          |
  |ncnn(1 threads)|  310ms   | 25%     | 43M      |  322K    |
  |ncnn(2 threads)|  172ms   | 40%     | 43M      |  322K    |
  |ncnn(4 threads)|  133ms   | 70%     | 43M      |  322K    |
  |caffe2         |          |         |          |          |