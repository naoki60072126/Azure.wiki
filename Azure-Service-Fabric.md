【[Azure Service Fabric](https://docs.microsoft.com/ja-jp/azure/service-fabric/service-fabric-overview)】

**目的**

拡張性と信頼性に優れたマイクロサービスのパッケージ化とデプロイ、管理するためのミドルウェア プラットフォーム

**メモ**

Service Fabricができること
* 小さなサービスを組み合わせて一つのサービスとする
* それぞれのサービスは自動的にスケールする
* 各サービスが個別に冗長化される
* ステートフルなサービスとステートレスなサービスを明示的に分けられる
* 更新のあったサービスのみを更新するライブアップデートが標準装備
* サービス間の通信を標準化できる
* コンテナをサービスとして実行できる（2016/10時点ではDockerのみ、Linux サーバー限定）
* Azure/オンプレ間で同一の実装を動かせる

**作成手順（途中）**

事前準備
> #Azure ログイン
> Login-AzureRmAccount

> #使用するサブスクリプション
> Get-AzureRmSubscription

Key Vault 作成
> #リソース グループの作成
> New-AzureRmResourceGroup -Name serfab-keyvault -Location 'West US'

{code}
New-AzureRmKeyVault -VaultName 'myvault' -ResourceGroupName 'serfab-keyvault' -Location 'West US' -EnabledForDeployment
{/code}
下記メッセージが返され失敗する
{code}

**参考資料**
【[Cloud Services と Service Fabric の違い](https://docs.microsoft.com/ja-jp/azure/service-fabric/service-fabric-cloud-services-migration-differences)】
【[Azure で Service Fabric クラスターを作成](https://docs.microsoft.com/ja-jp/azure/service-fabric/service-fabric-cluster-creation-via-portal)】
