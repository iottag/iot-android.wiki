##接続時　POST
| Property Name   |   | Type   |
|-----------------|---|--------|
| userId          |   | String |
| name            |   | String |
| roomId          |   | int    |
| macAddressRight |   | String |
| macAddressLeft  |   | String |

##他メンバー入室時　GET

* 全員分Listで更新度に欲しい

| Property Name |        | Type   |
|---------------|--------|--------|
| members       |        | Array  |
|               | userId | String |
|               | name   | String |

##他メンバー退室時　GET
| Property Name |   | Type   |
|---------------|---|--------|
| userId        |   | String |

##ゲームスタートボタン押下時　POST

* 何かしらスタート合図

##ゲームスタートボタン押下時　GET
| Property Name |   | Type   |         |
|---------------|---|--------|---------|
| readyTime     |   | int    |逃げる時間|

##ゲームスタート時　GET

* readyTimeが終了したとき送ってほしい

| Property Name |   | Type    |                  |
|---------------|---|---------|------------------|
| gameTime      |   | int     | ゲームの時間。これを基準にクライアント側でカウントダウンする |
| isTag         |   | boolean | 自分が鬼かどうか |

##footprint POST
| Property Name   |             | Type       |                                                    |
|--------|----------------------|------------|----------------------------------------------------|
| point  |                      | int        | 点数計算をクライアントでする場合はここにいれておく |
| side   |                      | int        |                                                    |
| sensor |                      | Dictionary |                                                    |
|        | pressure_thumb       | int        |                                                    |
|        | pressure_pinkie      |            |                                                    |
|        | pressure_heel        |            |                                                    |
|        | acceleration_x       |            |                                                    |
|        | acceleration_y       |            |                                                    |
|        | acceleration_z       |            |                                                    |
|        | gyro_x               |            |                                                    |
|        | gyro_y               |            |                                                    |
|        | gyro_z               |            |                                                    |
|        | compass_x            |            |                                                    |
|        | compass_y            |            |                                                    |
|        | compass_z            |            |                                                    |
|        | atmospheric_pressure |            |                                                    |
| gps    |                      | Dictionary |                                                    |
|        | latitude             | double     |                                                    |
|        | longitude            | double     |                                                    |

##footprint GET
| Property Name |           | Type       |
|---------------|-----------|------------|
| userId        |           | String     |
| name          |           | String     |
| point         |           | int        |
| isTag         |           | boolean    |
| isMoving      |           | boolean    |
| gps           |           | Dictionary |
|               | latitude  | double     |
|               | longitude | double     |

##鬼が代わったとき　POST

* 鬼の人が次鬼になる人の情報を送る。
* BLEで受信するため、センサのMACアドレスを送る
* MACアドレスから誰かを判別するため、入室時に予めMACアドレスを送っておいてサーバで紐づけておく必要がある。

| Property Name |   | Type   |
|---------------|---|--------|
| macAddress    |   | String |

##鬼が代わったとき　GET

* 誰から誰に代わったのか。
* 鬼を返せない仕様にするため、fromが必要。fromユーザに紐づけられたセンサのMacアドレスも欲しい。

| Property Name       |   | Type   |
|---------------------|---|--------|
| fromMacAddressRight |   | String |
| fromMacAddressLeft  |   | String |
| fromUserId          |   | String |
| toUserId            |   | String |
| fromName            |   | String |
| toName              |   | String |

##終了時　GET

gameTimeが終了したとき送ってほしい

| Property Name |        | Type   |
|---------------|--------|--------|
| members       |        | Array  |
|               | userId | String |
|               | name   | String |
|               | point  | int    |


