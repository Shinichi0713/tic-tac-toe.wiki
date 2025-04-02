## 目的
YAMLファイルの設定をPythonファイルで利用する方法について説明

## 手順
1. YAMLファイルの作成：  
設定を記述したYAMLファイルを作成します。
2. PythonでYAMLファイルを読み込む：  
PyYAMLライブラリを使用してYAMLファイルを読み込みます。
3. 読み込んだ設定をPythonで利用する：  
読み込んだ設定を辞書として扱い、必要な部分を利用します。

## 実装例
1. YAMLファイルの作成  
```yml
# config.yaml
database:
  host: localhost
  port: 3306
  user: root
  password: secret

api:
  endpoint: https://api.example.com
  token: your_api_token

logging:
  level: DEBUG
  file: app.log
```

2. PythonでYAMLファイルを読み込む

```python
import yaml

# YAMLファイルを読み込む関数
def load_config(file_path):
    with open(file_path, 'r') as file:
        config = yaml.safe_load(file)
    return config

# 設定ファイルのパス
config_file_path = 'config.yaml'

# 設定を読み込む
config = load_config(config_file_path)

# 読み込んだ設定を表示
print(config)
```

3. 読み込んだ設定をPythonで利用する  
読み込んだ設定をPythonの辞書として扱うことで、各設定項目にアクセスできます。  
```python
# データベース設定を取得
db_config = config['database']
db_host = db_config['host']
db_port = db_config['port']
db_user = db_config['user']
db_password = db_config['password']

# API設定を取得
api_config = config['api']
api_endpoint = api_config['endpoint']
api_token = api_config['token']

# ログ設定を取得
logging_config = config['logging']
log_level = logging_config['level']
log_file = logging_config['file']

# 設定を利用して処理を行う例
print(f"Connecting to database at {db_host}:{db_port} with user {db_user}")
print(f"API endpoint: {api_endpoint}, Token: {api_token}")
print(f"Logging level: {log_level}, Log file: {log_file}")
```