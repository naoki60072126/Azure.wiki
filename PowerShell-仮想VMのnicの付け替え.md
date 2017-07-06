【[PowerShell 仮想VMのnicの付け替え](http://blog.karamem0.jp/entry/2016/09/12/190000)】

**目的**

Backupより復元したvmのネットワークインターフェイスの付け替え

**メモ**

powershellにて実施

> $vmName = "仮想マシン名"

> $resourceGroupName = "リソースグループ名"

> $nicName = "付け替えたいネットワークインターフェイス名"

> $vm = Get-AzureRmVM -Name $vmName -ResourceGroupName $resourceGroupName

> $nic = Get-AzureRmNetworkInterface -Name $nicName -ResourceGroupName $resourceGroupName

> $vm.NetworkProfile.NetworkInterfaces[0].Id = $nic.Id

> Update-AzureRmVM -VM $vm　-ResourceGroupName $resourceGroupName