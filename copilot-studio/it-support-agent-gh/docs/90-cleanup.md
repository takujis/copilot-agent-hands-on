# 作成したエージェントや環境を削除する

ハンズオン終了後、作成したエージェントや環境を削除する場合の手順です。

## Microsoft 365 Copilot アプリ内のエージェントをアンインストールする

1. Microsoft 365 Copilot アプリ画面の左側の [エージェント] の [>] をクリックし、[IT Support Agent] を選択します。

   > **対象が表示されない場合**
   > 左側の [プラグイン] を開き、[追加済み] から [IT Support Agent] を選択します。

2. [...] > [アンインストール] をクリックします。
3. 確認画面で [アンインストール] をクリックします。

## Power Platform 環境からエージェントを削除する

1. Copilot Studio <https://copilotstudio.microsoft.com/> にアクセスします。
2. 該当のエージェントを開き、右上の [...] アイコンから [削除] をクリックします。
3. エージェントの名前を入力し、[エージェント の削除] をクリックします。

IT Support Agent と Device Assistant の両方について、上記の手順で削除します。

## Power Platform 環境を削除する

1. Power Platform 管理センター <https://admin.powerplatform.microsoft.com/> にアクセスします。
2. 該当の環境を選択し、右上の [...] アイコンから [削除] をクリックします。
3. 環境名を入力し、[確認] をクリックします。

> [!WARNING]
>
> Power Platform 環境を削除すると、その環境内の Dataverse テーブル、エージェント、フローなどのリソースもすべて削除されます。削除前に、残しておきたいデータがないか確認してください。

---

前へ: [エージェントを公開する](20-publish-agent.md) / [演習トップに戻る](../README.md)