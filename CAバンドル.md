はい、Python（requestsなど）でHTTPS通信時にSSL証明書の検証を行う際、  
**CAバンドル（ca_bundle）**は「信頼できる認証局（CA）の証明書をまとめたファイル」です。  
独自のCA証明書や社内CAなどを使いたい場合は、適切なca_bundleを作成する必要があります。

---

## CAバンドル（ca_bundle）の作成手順

### 1. 必要な証明書を集める

- 信頼したいCA証明書（*.crt, *.pemなど）を用意します。
  - 例: `mycompany_rootCA.crt`, `intermediateCA.crt` など

### 2. 証明書を1つのファイルにまとめる

- テキストエディタで各証明書を**順番に連結**します（ルートCA→中間CAの順）。
- 例: `my_ca_bundle.pem`

```bash
cat mycompany_rootCA.crt intermediateCA.crt > my_ca_bundle.pem
```
または  
各証明書をテキストエディタでコピペして1ファイルにまとめてもOKです。

- ファイルの中身はこんな感じになります：

```text
-----BEGIN CERTIFICATE-----
（ルートCA証明書の内容）
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
（中間CA証明書の内容）
-----END CERTIFICATE-----
```

### 3. Pythonリクエストで利用する

- requestsの`verify`引数にca_bundleファイルのパスを指定します。

```python
import requests

response = requests.get(
    'https://your-server.example.com',
    verify='my_ca_bundle.pem'
)
print(response.text)
```

### 4. システム全体で利用したい場合

- OSやPythonの設定でca_bundleを指定することも可能です（環境変数`REQUESTS_CA_BUNDLE`など）。

```bash
export REQUESTS_CA_BUNDLE=/path/to/my_ca_bundle.pem
```

---

## 注意点

- 証明書は**PEM形式**（-----BEGIN CERTIFICATE----- ...）である必要があります。
- 証明書の順序は「ルートCA→中間CA→...」の順が推奨されます。
- 既存の`certifi`パッケージのca_bundleに独自CAを追記しても良いですが、  
  将来のアップデートで上書きされるため、**別途ファイルを作る方が安全**です。

---
## windowsの証明書を取得する
ファイル名を指定して実行で"certmgr.msc"を指定→実行。  
![image](https://github.com/user-attachments/assets/c108df6d-baa9-425d-8588-f96e414da7d6)


Pythonでrequestsなどのライブラリで利用する**CAバンドル（cert-bundle）**を作成する場合、  
**ファイル形式は「Base64（PEM形式）」**を使うのが一般的です。

---

## 理由

- PythonのrequestsやOpenSSL、curlなど多くのツールは、**PEM形式（Base64でエンコードされたテキストファイル）**を標準でサポートしています。
- PEM形式は人間が読めるテキストファイルで、  
  `-----BEGIN CERTIFICATE-----` と `-----END CERTIFICATE-----` で囲まれたBase64エンコードの証明書です。
- 一方、**DER形式はバイナリ形式**であり、多くのライブラリでそのままCAバンドルとして利用することはできません。

---

## まとめ

- **PEM（Base64）形式が推奨**です。
- 証明書ファイルは拡張子 `.pem` や `.crt` で保存します。
- 1つのファイルに複数の証明書を連結してCAバンドルとします。

---

### 例

```text
-----BEGIN CERTIFICATE-----
（Base64でエンコードされた証明書1）
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
（Base64でエンコードされた証明書2）
-----END CERTIFICATE-----
```

---

## 参考：DER→PEM変換方法

もし証明書がDER形式（バイナリ）で配布されている場合は、OpenSSLでPEM形式に変換できます。

```bash
openssl x509 -in cert.der -inform DER -out cert.pem -outform PEM
```

---

**結論：Pythonで使うCAバンドルは「PEM（Base64）」形式にしてください。**