## 概要
ymlファイルを使って、モデルのインスタンスを設定する方法について示す。  
YAMLファイルを使用してモデルのインスタンスを設定する方法は、設定ファイルを利用してモデルのパラメータや構造を柔軟に変更できる利点がある。  

## 手順
1. YAMLファイルの作成：  
モデルの設定を記述したYAMLファイルを作成します。  
まず、model_config.ymlという名前のYAMLファイルを作成します。このファイルには、モデルのパラメータや構造を記述します。  
```yml
# model_config.yml
model:
  input_channels: 3
  num_classes: 10
  layers:
    - type: Conv2d
      out_channels: 64
      kernel_size: 3
      stride: 1
      padding: 1
    - type: BatchNorm2d
      num_features: 64
    - type: ReLU
    - type: Linear
      in_features: 64 * 32 * 32
      out_features: 10
```

2. YAMLファイルの読み込み：  
PythonでYAMLファイルを読み込みます。  

3. モデルの定義  
YAMLファイルの設定に基づいてモデルを定義します。  

```python
import torch
import torch.nn as nn
import yaml

# YAMLファイルを読み込む
with open('model_config.yml', 'r') as file:
    config = yaml.safe_load(file)

# モデルの定義
class MyModel(nn.Module):
    def __init__(self, config):
        super(MyModel, self).__init__()
        layers = []
        for layer_config in config['model']['layers']:
            layer_type = layer_config.pop('type')
            if layer_type == 'Conv2d':
                layers.append(nn.Conv2d(config['model']['input_channels'], **layer_config))
            elif layer_type == 'BatchNorm2d':
                layers.append(nn.BatchNorm2d(**layer_config))
            elif layer_type == 'ReLU':
                layers.append(nn.ReLU())
            elif layer_type == 'Linear':
                layers.append(nn.Linear(**layer_config))
        self.model = nn.Sequential(*layers)

    def forward(self, x):
        return self.model(x)

# YAMLファイルの設定に基づいてモデルをインスタンス化
model = MyModel(config)

# モデルの概要を表示
print(model)
```




