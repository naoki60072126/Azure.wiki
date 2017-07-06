【[Azure Container Service](https://azure.microsoft.com/ja-jp/services/container-service/)】

**目的**

コンテナー化されたアプリケーションを実行するように事前構成されている仮想マシンのクラスターを作成

**メモ**

【[クラスターへのリモート接続を確立](https://docs.microsoft.com/ja-jp/azure/container-service/container-service-connect)】
ACS クラスターを作成後、クラスターに接続してワークロードのデプロイと管理を行う必要がある。

DC/OS のトンネルを構成したら、関連するエンドポイントに次のアドレスでアクセスできます。
* DC/OS: http://localhost/
* Marathon: http://localhost/marathon
* Mesos: http://localhost/mesos

例：（http://dc-containeragents.japaneast.cloudapp.azure.com/）

【[Operations Management Suite を使用した Azure Container Service DC/OS クラスターの監視](https://docs.microsoft.com/ja-jp/azure/container-service/container-service-monitoring-oms)】

DC/OS          ： [Universe] よりOMSのインストール
OMS             ： [Solution Gallery]の [コンテナー]のインストール
Azure Portal：Log Analyticsに対象の仮想マシンの接続が必要