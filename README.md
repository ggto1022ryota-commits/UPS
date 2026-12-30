# UPS

オムロン製UPSと、自動シャットダウンソフト「PowerAttendant Standard Edition」V2.3.0（Windows版）の導入メモです。

- 作成日: 2026-12-30
- 環境: Windows 11 Home、UPSはUSB接続

## 公式資料

説明書は著作物のため、このリポジトリには含めていません。公式サイトを参照してください。

- [ユーザーズマニュアル V2.3.0（Windows版、PDF）](https://socialsolution.omron.com/jp/ja/products_service/ups/support/download/soft/powerattendant_standardedition/pas_users_manual_windows_230.pdf)
- [FAQ00140（サービス起動失敗について）](https://socialsolution.omron.com/jp/ja/products_service/ups/support/faq/soft-card/faq00140.html)

以下の「p.」は、このマニュアルのページ番号です。

## 「サービス起動失敗」エラーの原因と対処

**原因:** 必要な .NET 10.0 が入っていなかった（入っていたのは 8.0.6 と 11.0.1）。

**対処:** 次の2つの **x64版** をインストールしてから、PowerAttendantを入れ直す（p.21）。

- ASP.NET Core Runtime 10.0
- .NET Runtime 10.0

8.0や11.0など、ほかのメジャーバージョンでは代用できない。10.0.x の「x」の違いは問題ない。

## インストールの確認方法

.NETのバージョンを確認する。

```powershell
dotnet --list-runtimes
```

`Microsoft.AspNetCore.App 10.0.x` と `Microsoft.NETCore.App 10.0.x` の両方が表示されればよい。

サービスの状態を確認する。

```powershell
Get-Service PowerAttendant_Service
```

`Status` が `Running` ならよい。その後、ブラウザで <http://localhost/> を開き、管理画面が表示されることを確認する。

## 停電時の動作

次の時間は、マニュアルの画面例の値（待機時間60秒、OSシャットダウンに必要な時間1分、出力停止までの時間2分）で計算したもの。初期値とは明記されていないため、実際の値は管理画面の「シャットダウンパラメータ」で確認する。

| 停電からの時間 | 動作 |
|---|---|
| 0秒 | UPSがバッテリー運転に切り替わる |
| 0～60秒 | 復電を待つ。この間に復電すればシャットダウンしない |
| 60秒 | PCのシャットダウンを開始 |
| 約3分 | UPSが出力を停止し、接続機器の電源が切れる |

- 待機時間を過ぎてから復電した場合も、UPSはいったん停止してから再起動する。UPSが停止する前にPCの電源を入れないこと（p.44）。
- バッテリロー時の緊急シャットダウンは、初期値がオフ（p.41）。

## 設定案

まだ適用・動作確認はしていない案。合計時間がUPSのバックアップ時間内に収まることを確認してから使う。

| 項目 | 値 |
|---|---|
| モード | 休止（PCが対応している場合） |
| 待機時間 | 60秒 |
| OSシャットダウンに必要な時間 | 3分 |
| 出力停止までの時間 | 5分 |
| バッテリロー時の緊急シャットダウン | オン |

## 未確認の項目

- UPSの型式とバックアップ時間
- 管理画面に設定されている実際の値
- 復電後の出力開始設定（p.92）
- 停電を想定した動作テスト
