# **19_ダンジョンに敵を置く**

## **この単元でやること**

1. 既存の敵の画像・接触処理を使い、ダンジョンへ敵を出す
2. 地面と高い足場に、行・列で敵を配置する
3. 高い場所でも弾が消えないよう、弾の移動範囲を合わせる

**第18回の宝箱まで反映したコードが前提です。** 第17回のアイテム、第18回の宝箱を残して追加します。今回は **足場上で待機する敵** を作ります。敵の歩行・壁での反転・足場からの落下はまだ追加しません。

既存の `Teki` と `tako.png` を使用するため、新しいゲーム画像は不要です。

| ファイル | 今回の変更 |
| --- | --- |
| setting.dart | TekiData.copyWithで速度と重力も指定可能にする |
| dungeon.dart | 敵の配置リストと、座標を作る関数を追加する |
| game.dart | case 2で敵をworldへ追加する |
| tama.dart | プレイヤーの弾の範囲外判定をダンジョンへ対応させる |

`player.dart` の移動速度・ジャンプ処理、`teki.dart` の既存の敵の処理は今回変更しません。

## **1. なぜ、そのまま敵を追加するだけではいけないの？**

通常ステージの `tekilist[0]` は、横速度−100・重力ありの敵です。そのまま高い足場に置くと、敵の既存処理はダンジョンのブロックを床として調べないため、足場を通り抜けて下の地面へ落ちます。

プレイヤーに作った `updateDungeonPhysics()` はプレイヤー専用です。敵を追加しただけで、その処理が敵にも使われるわけではありません。

![通常ステージの敵データから、速度0・重力なしのコピーを作る図](img/19_enemy_copy.svg)

そこで今回の敵は、速度を0にして重力を切り、足場の上へ最初から配置します。置いた位置で待機しますが、接触判定はあるので、プレイヤーが触れたり弾を当てたりできます。

## **2. TekiDataのcopyWithを拡張する**

**【setting.dart】`class TekiData` の中にある `TekiData copyWith(...)` 関数全体を、次に置き換えます。クラス本体や下の `tekilist` は残します。**

同じファイルにはボス用の `copyWith()` もあります。変更するのは **TekiDataの方だけ** です。

```dart
  TekiData copyWith({
    double? pos_x,
    double? pos_y,
    double? speed_x,
    double? speed_y,
    bool? gravity,
  }) {
    return TekiData(
      idx: idx,
      size_x: size_x,
      size_y: size_y,
      pos_x: pos_x ?? this.pos_x,
      pos_y: pos_y ?? this.pos_y,
      speed_x: speed_x ?? this.speed_x,
      speed_y: speed_y ?? this.speed_y,
      gravity: gravity ?? this.gravity,
      right_img1: right_img1,
      right_img2: right_img2,
      left_img1: left_img1,
      left_img2: left_img2,
      stop_left_img1: stop_left_img1,
      stop_left_img2: stop_left_img2,
      stop_right_img1: stop_right_img1,
      stop_right_img2: stop_right_img2,
      isShooter: isShooter,
    );
  }
```

新しく指定できるのは `speed_x`・`speed_y`・`gravity` です。省略した値は元のデータを使います。

```dart
speed_x: speed_x ?? this.speed_x,
```

`??` は「左がnullなら右を使う」です。`0` や `false` はnullではないので、今回の「速度0」「重力false」も正しく設定できます。

`copyWith()` は元の敵データを書き換える処理ではありません。画像などを引き継いだ別の `TekiData` を作ります。通常ステージの `tekilist[0]` は以前の設定のままです。

## **3. 行・列で配置を指定する**

**【dungeon.dart】ファイル末尾、`DungeonChest` クラスを閉じる最後の `}` の後へ追加します。クラスの中ではありません。**

既存の `import 'setting.dart';` を利用するので、新しいimportは不要です。

```dart
// 敵を置く空間の行・列と、見本にする敵の番号
class DungeonEnemyData {
  final int row;
  final int column;
  final int templateIndex;

  const DungeonEnemyData({
    required this.row,
    required this.column,
    this.templateIndex = 0,
  });
}

const dungeonEnemyList = [
  DungeonEnemyData(row: 16, column: 10),
  DungeonEnemyData(row: 10, column: 11),
  DungeonEnemyData(row: 7, column: 17),
];

List<TekiData> createDungeonEnemies() {
  final enemies = <TekiData>[];

  for (final spawn in dungeonEnemyList) {
    final template = tekilist[spawn.templateIndex];
    final floorY = dungeonMapTop + (spawn.row + 1) * dungeonTileSize;

    enemies.add(template.copyWith(
      pos_x: (spawn.column + 0.5) * dungeonTileSize,
      pos_y: floorY - template.size_y / 2,
      speed_x: 0,
      speed_y: 0,
      gravity: false,
    ));
  }

  return enemies;
}
```

`templateIndex` は `tekilist` の何番を見本にするかです。省略すると0になります。今回は3匹とも同じ画像ですが、別々の `Teki` として追加されるので、1匹を倒しても残りの敵は残ります。

教材作成時に確認したマップは18行×27列、1マス64です。

| 敵 | 敵を置く空間（0） | 真下の足場（1） |
| --- | --- | --- |
| 1匹目 | 行16・列10 | 行17・列10 |
| 2匹目 | 行10・列11 | 行11・列11 |
| 3匹目 | 行7・列17 | 行8・列17 |

番号は0から数えます。自分の配列が違う場合は、この行・列を自分の空間と足場へ合わせてください。今回の配置は第17回のアイテム、第18回の宝箱の位置を避けています。

### **敵の足元を足場にそろえる計算**

既存の `Teki` は `Anchor.center` で、サイズは50×50です。宝箱の `Anchor.bottomCenter` とは基準が違います。

![高さ50の敵の中心を足場の上面から25上へ配置する図](img/19_enemy_center.svg)

行10・列11なら、足場の上面は `dungeonMapTop + 11 × 64`。敵の中心をそこから25上に置きます。

```dart
final floorY = dungeonMapTop + (spawn.row + 1) * dungeonTileSize;
// 高さ50なら、床から25上を中心にする
pos_y: floorY - template.size_y / 2,
```

`floorY` をそのまま中心にすると、敵の下半分が足場に埋まります。高さの半分を引くのがポイントです。xはマス中央なので `(列 + 0.5) × 64` です。

この配置は「毎回床を探して乗せる」処理ではありません。マップを編集して下の足場を消すと、敵は空中に浮いたままです。空間と足場の組み合わせを自分で確認します。

**ここで一度確認：** 保存してエラーがないか確認します。まだ画面へ追加していないため、この段階で敵が見えなくても正常です。

## **4. case 2で敵を追加する**

**【game.dart】`MainGame.objectRemove()` のswitch内、`case 2:` から対応する `break;` までを置き換えます。case 0・case 1は残します。**

```dart
      case 2:
        await world.add(DungeonMapComponent());

        for (final data in createDungeonItems()) {
          final item = coin(data, 0, 0, 0)..priority = 2;
          await world.add(item);
        }
        for (final data in dungeonChestList) {
          await world.add(DungeonChest(data));
        }
        for (final data in createDungeonEnemies()) {
          await world.add(Teki(data));
        }
        break;
```

最後のforが今回の追加分です。1件ずつ別の `Teki(data)` を作って `world` へ追加します。これでカメラが動いても、敵と足場の位置関係が保たれます。

`Teki.onLoad()` がデータから画像・サイズ・位置・速度・重力を設定し、既存の `RectangleHitbox()` を追加します。表示だけでなく、既存の接触処理につながります。

停止して起動し直し、ダンジョンへ入り直してください。3匹が表示され、プレイヤーが触れる前はその場に留まることを確かめます。

## **5. 高い場所でも弾を使えるようにする**

現在のプレイヤーの弾は、`position.y < 0` になると消えます。しかしダンジョンでは、マップ上端が0より上（マイナス）になることがあります。このままでは、高い足場で撃った弾がすぐ消えます。

![世界のyがマイナスでもダンジョン内なら弾を残す図](img/19_bullet_bounds.svg)

**【tama.dart】ファイル先頭のimportに追加します。すでにあれば追加不要です。**

```dart
import 'dungeon.dart';
```

**【tama.dart】`class Playertama` の `update(double delta)` の末尾にある、次の範囲外判定だけを置き換えます。敵の弾 `Tekitama` 側ではありません。**

変更前：

```dart
if (position.y < 0 ||
    position.x < 0 ||
    position.x > FIELD_SIZE_X ||
    position.y > FIELD_SIZE_Y) {
  removeFromParent();
}
```

変更後：

```dart
    if (currentStage == 2) {
      final mapRight = dungeonMap[0].length * dungeonTileSize;
      final mapBottom = dungeonMapTop + dungeonMap.length * dungeonTileSize;

      if (position.x < 0 ||
          position.x > mapRight ||
          position.y < dungeonMapTop ||
          position.y > mapBottom) {
        removeFromParent();
      }
    } else {
      // 通常ステージの範囲はこれまでどおり
      if (position.y < 0 ||
          position.x < 0 ||
          position.x > FIELD_SIZE_X ||
          position.y > FIELD_SIZE_Y) {
        removeFromParent();
      }
    }
```

マップの左端は0、右端は列数×64です。縦は `dungeonMapTop` から「上端＋行数×64」までです。ダンジョン中だけこの範囲を使い、通常ステージでは以前の判定を使います。

この処理は弾の位置を基準にします。画面外に出てもマップ内なら残り、マップ外に出ると消えます。カメラが今見ている範囲と、ゲーム世界のマップの範囲は別です。

**今回は弾とブロックの衝突までは追加しません。** 高い足場で弾が跳ね返る処理や壁で消える処理はまだなく、ブロックを通り抜けます。通常弾の既存の地面バウンドはそのままです。

## **6. 既存のダメージ・倒す処理を確認する**

**【player.dart・tama.dart】確認だけです。下記の処理を重ねて追加しません。**

![歩いて接触、落下中の接触、弾の命中で分かれる既存処理の図](img/19_enemy_contact.svg)

| 状況 | 既存の処理 |
| --- | --- |
| 落下していないプレイヤーが接触 | ダメージ演出の後、player_countを減らす |
| 落下中のプレイヤーが接触 | 敵を縮め、少し後に削除する |
| プレイヤーの弾が命中 | 弾と敵を削除する |

今回は既存の `Teki` を使うため、`other is Teki` の条件に当てはまります。新しい敵専用のダメージ処理をもう1つ追加する必要はありません。

既存の踏みつけは `isFall` による簡易判定です。敵の上面から当たったかを厳密に判定していないため、落下中なら横から触れても倒せる場合があります。また、踏まれた敵には既存処理が縦速度を与えるので、縮んで消えるまで動く場合があります。「待機する敵」は、接触前の動きを指しています。

残機が残っていてダメージ後にプレイヤーが消えると、既存の `onRemove()` からステージを作り直します。そのため敵・アイテム・宝箱も再生成されます。倒した敵や開けた箱の状態の保存は、まだ行っていません。

## **確認すること**

1. 再起動してダンジョンへ入り、地面の敵が勝手に歩かないことを確かめる。
2. 歩いて触れ、残機が減って再開することを確認する。
3. ジャンプして落下中に触れ、既存の踏みつけで敵が消えることを確認する。
4. Eキーで弾を当て、敵と弾が消えることを確認する。
5. 高い足場でも敵が落ちずに待機し、Eキーの弾がすぐ消えないことを確認する。
6. 1匹を倒しても、他の敵と足場・宝箱が残ることを確認する。
7. 通常ステージの敵の移動や重力が以前どおりであることを確認する。

高い場所へ届かない場合は、いったん到達できる地面の空間へ敵を移して接触と弾のテストを行います。配置リストだけで調整してください。

### **うまくいかないとき**

| 症状 | 確認する箇所 |
| --- | --- |
| speed_xなどの名前付き引数がエラー | TekiData.copyWithを手順2の全体に置き換えたか |
| 敵が足場を抜ける・歩く | コピー時の速度0・gravity:falseが反映されたか |
| 足場に半分埋まる | yから敵の高さの半分を引いたか |
| 高い場所で弾が消える | Playertama側の範囲外判定を置き換えたか |
| 敵が出ない | case 2への追加、配置行列、ステージへの入り直し |

## **練習と確認問題**

1. `gravity: false` だけで、元の横速度が−100なら敵は止まりますか？
2. 高さ50の敵の中心へ足場の上面と同じyを指定すると、どうなりますか？
3. `copyWith()` を使うと、通常ステージの元データも変わりますか？
4. 弾を消す基準が `y < 0` では困るのはなぜですか？

<details>
<summary>答えと解説</summary>

1. 止まりません。横速度も0にします。今回、縦の初期速度も0にします。
2. 下半分の25が足場へ埋まります。足場上面から25引いた位置を中心にします。
3. 変わりません。指定した値だけを変えた新しいデータを作ります。
4. ダンジョンの中でも世界座標のyがマイナスになる場所があるからです。マップ上端と比較します。

</details>

## **今日の課題**

足場を選んで敵を1匹追加してください。現在のマップなら次の配置が使えます。行12・列8が足場です。

```dart
DungeonEnemyData(row: 11, column: 8),
```

敵が空間に収まり、触れる前に落下しないこと、弾や接触で倒せることを確かめます。

## **次回と退避対象**

今回はここで終了します。敵の巡回・ブロックとの衝突・厳密な踏みつけ判定などは、この先で追加できます。次回の内容は次の指示で決めます。

実装後の退避対象は **`setting.dart`・`dungeon.dart`・`game.dart`・`tama.dart`** です。実行用の名前を残し、コピーを別名で保存してください。教材の図は `img/19_*.svg` を使います。
