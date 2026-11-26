# **18_ダンジョンの宝箱に触れると開く**

## **この単元でやること**

1. 閉じた宝箱・開いた宝箱の2枚の画像を用意する
2. 行・列で宝箱を配置し、足場の上に底をそろえる
3. プレイヤーが触れたら、一度だけ開いた画像に切り替える

**第17回を反映した状態から進めます。** 今回の実装対象は `dungeon.dart` と `game.dart`、追加素材はPNG画像2枚です。第17回のアイテム配置は残します。

教材作成時に確認できた保存済みDartには、第17回の `createDungeonItems()` がまだありませんでした。自分のコードにこの関数がなければ、先に第17回の手順を反映してください。以下のcase 2は第17回のアイテム追加を含んでいます。

今回は「開く見た目と状態」の完成が目標です。報酬の加算、アイテムの出現、効果音、開封状況の保存はまだ加えません。第19回で敵を追加します。

## **1. 2枚の画像を用意する**

今回作成した画像を、ゲーム素材のフォルダへ保存しています。

| 状態 | ゲーム用の保存先 |
| --- | --- |
| 閉じた状態 | `assets/images/chest_closed.png` |
| 開いた状態 | `assets/images/chest_open.png` |

両方とも **64×64・透明背景のPNG** です。同じ表示サイズで切り替え、箱の底をそろえます。教材表示用のコピーは `img/` にあります。

| 閉じた宝箱 | 開いた宝箱 |
| --- | --- |
| ![閉じた宝箱](img/18_chest_closed.png) | ![開いた宝箱](img/18_chest_open.png) |

**【pubspec.yaml】確認のみ**

既存の設定に次の指定があるため、個別のファイル名追加は不要です。

```yaml
flutter:
  assets:
    - assets/images/
```

この設定を重複して追加しないでください。読み込みでは、Flameの既定の画像フォルダから見た `chest_closed.png` という名前を使います。

## **2. 開いたかどうかを記録する**

画像を変えるだけでなく、`isOpened` に「開いたか」を記録します。最初はfalse、プレイヤーが触れたらtrueです。

![閉じた状態からプレイヤーの接触で開いた状態に変わり、そのまま残る図](img/18_chest_state.svg)

宝箱ごとにこの変数を持つので、1個を開けても別の宝箱は閉じたままです。開いた箱を消す `removeFromParent()` は呼びません。

## **3. 必要なimportを追加する**

**【dungeon.dart】ファイル先頭のimportの並びに、次の2行を追加します。すでにある行は追加不要です。**

```dart
import 'package:flame/collisions.dart';
import 'player.dart';
```

`collisions.dart` は接触判定、`player.dart` は触れた相手がプレイヤーか調べるために使います。既存の `components.dart`・`material.dart`・`game.dart`・`setting.dart` のimportも残します。

## **4. 配置データと宝箱クラスを追加する**

**【dungeon.dart】第17回の `createDungeonItems()` を閉じる `}` の後、ファイル末尾へ追加します。既存クラスや関数の中には入れません。**

```dart
// rowは宝箱を置く空間の行。すぐ下の行を足場にする。
class DungeonChestData {
  final int row;
  final int column;

  const DungeonChestData({required this.row, required this.column});
}

const dungeonChestList = [
  DungeonChestData(row: 16, column: 5),
  DungeonChestData(row: 13, column: 5),
];

class DungeonChest extends SpriteComponent
    with HasGameRef<MainGame>, CollisionCallbacks {
  DungeonChest(this.data);
  final DungeonChestData data;

  bool isOpened = false;
  late Sprite openedSprite;

  @override
  Future<void> onLoad() async {
    await super.onLoad();
    final closedSprite = await gameRef.loadSprite('chest_closed.png');
    openedSprite = await gameRef.loadSprite('chest_open.png');
    sprite = closedSprite;

    size = Vector2.all(dungeonTileSize);
    anchor = Anchor.bottomCenter;
    position = Vector2(
      (data.column + 0.5) * dungeonTileSize,
      dungeonMapTop + (data.row + 1) * dungeonTileSize,
    );
    priority = 2;
    paint = Paint()..filterQuality = FilterQuality.none;

    // 透明な余白ではなく、箱本体付近を接触範囲にする
    await add(RectangleHitbox(
      position: Vector2(12, 32),
      size: Vector2(40, 32),
      collisionType: CollisionType.passive,
    ));
  }

  @override
  void onCollisionStart(
    Set<Vector2> intersectionPoints,
    PositionComponent other,
  ) {
    super.onCollisionStart(intersectionPoints, other);
    if (other is! Player || isOpened || isGameOver || isGoal) return;

    // 画像を変えても、宝箱そのものは消さない
    isOpened = true;
    sprite = openedSprite;
  }
}
```

### **置き場所は、地形とは別に管理する**

`dungeonChestList` は宝箱の置き場所です。`dungeonMap` の0や1を宝箱用の数値に変える必要はありません。ここでの `row` は宝箱を置く空間の行で、真下の行を足場にします。

現在の18行×27列のマップでは、次の配置が使えます。番号は0から数えます。

| 宝箱 | 宝箱を置く空間（0） | 真下の足場（1） |
| --- | --- | --- |
| 1個目 | 行16・列5 | 行17・列5 |
| 2個目 | 行13・列5 | 行14・列5 |

1個目は地面の上で開封を試すための箱です。2個目は高い足場に置き、カメラが動いても同じ位置に残ることを確認します。自分のマップが違う場合は、必ず空間と足場を確認して行・列を調整してください。重力で自動的に床へ落ちる箱ではありません。

### **Anchor.bottomCenterで底をそろえる**

第17回のアイテムは中心をマスの中央へ置きました。宝箱は床に置きたいので、**画像の下中央を位置の基準**にします。

![行16列5の下中央を行17の足場上面へそろえる図](img/18_chest_anchor.svg)

行16・列5なら、横は `(5 + 0.5) × 64 = 352`。縦は `dungeonMapTop + (16 + 1) × 64` です。行16の下辺と、行17の上辺は同じ位置になります。

`dungeonMapTop` は画面の左上ではなく、ゲーム世界のマップ上端です。カメラの位置をこの計算へ足す必要はありません。

### **画像の透明部分を接触範囲にしない**

閉じた画像の上には、開いたふたのための透明な余白があります。画像全体を接触範囲にすると、箱の上の何もない場所でも開きやすくなります。

![64四方の画像のうち左上から12・32の位置に40×32の接触範囲を置く図](img/18_chest_hitbox.svg)

今回は箱本体付近に幅40・高さ32の四角形を置きます。ここでの `Vector2(12, 32)` は **画像の左上からの位置**です。宝箱を置く世界座標ではありません。

`CollisionType.passive` は、プレイヤーのようなactiveな判定相手との接触を調べる設定です。既存のプレイヤーの `RectangleHitbox()` はactiveなので、そのまま使えます。宝箱同士をぶつける必要はありません。

これは「触れたことを知る」判定です。宝箱を壁のように押し戻したり、箱の上に乗せたりする処理はありません。

### **触れたときの処理を読む**

```dart
if (other is! Player || isOpened || isGameOver || isGoal) return;
```

`||` は「どれか1つでも」です。プレイヤー以外が触れた、すでに開いた、ゲームオーバー中、ゴール後のいずれかなら処理を終えます。

条件を通過したら、次の2行で開きます。

```dart
isOpened = true;
sprite = openedSprite;
```

`openedSprite` は `onLoad()` で先に読み込みます。接触するたびに画像を読み込む処理はありません。`late` の変数も、接触用のHitboxを追加する前に準備が終わる順番です。

宝箱自身が接触を受け取るため、`player.dart` のアイテム取得処理へ新たな分岐を追加する必要はありません。宝箱は `coin` クラスでもないため、コインの取得処理で消えません。

**ここで一度確認：** 保存してエラーがないか確認します。この段階ではまだworldへ追加していないので、宝箱が見えなくても正常です。

## **5. ダンジョンに追加する**

**【game.dart】`MainGame.objectRemove()` のswitch内の `case 2:` から対応する `break;` までを、次に置き換えます。case 0・case 1は変更しません。**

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
        break;
```

順番は「ブロックを追加 → 第17回のアイテムを追加 → 宝箱を追加」です。`world.add()` なので、ブロックと同じ世界の中に置かれます。画面固定の `viewport` へは追加しません。

宝箱のpriorityは2です。ブロックの1より手前、プレイヤーの10より奥に表示します。画像が重なったときの描画順であり、当たり判定の強さではありません。

## **6. 動かして確認する**

画像を追加したので、アプリを停止して起動し直し、ダンジョンへ入り直してください。

1. 地面の宝箱が閉じた画像で表示される。
2. プレイヤーで近づき、箱本体へ触れると開いた画像になる。
3. 離れて再度触れても、開いたままで消えない。
4. 1個目を開けても、2個目は閉じている。
5. 高い足場の宝箱も開き、カメラを動かしても足場との位置関係が変わらない。
6. 第17回のコイン・強化アイテムも以前どおり取れる。

今回は開いてもCOINは増えません。箱からアイテムが飛び出す処理もまだありません。

開封状態は、その宝箱のインスタンスが生きている間だけ記録されます。`objectRemove()` などでステージを作り直すと、新しい宝箱が生成されて閉じた状態に戻ります。画面外へスクロールしただけでは作り直されません。

### **うまくいかないとき**

| 症状 | 確認すること |
| --- | --- |
| 画像の読み込みエラー | `assets/images/` のファイル名と、停止後の再起動 |
| 宝箱が出ない | case 2への追加、マップ内の行・列、入り直し |
| 足場に埋まる・浮く | rowは空間の行、yはrow＋1、Anchor.bottomCenter |
| 触れても開かない | プレイヤーのHitboxが残っているか、箱の下半分へ触れているか |
| 開いたら位置がずれる | 同じ64×64の画像を使い、positionやsizeを開封時に変更していないか |

## **練習と確認問題**

1. 開いた宝箱を残すために、呼ばない処理は何ですか？
2. なぜ `isOpened` をtrueにしますか？
3. 行13に置いた宝箱の底は、どの行の上辺にそろいますか？
4. 宝箱をもう1個増やすには、どこを変更しますか？

<details>
<summary>答えと解説</summary>

1. `removeFromParent()` です。今回はspriteだけ切り替えます。
2. 開封済みと記録し、再接触時に開封処理を繰り返さないためです。
3. 行14です。`(13 + 1) × 64` で求めます。
4. `dungeonChestList` へ配置データを追加します。現在のマップなら行9・列14は空間で、その下の行10・列14はブロックです。

```dart
DungeonChestData(row: 9, column: 14),
```

</details>

## **今日の課題**

宝箱をもう1個追加し、1個ずつ別々に開けてください。すべて開いても箱が残ること、ステージを作り直すと閉じることを確認しましょう。

## **次回と退避対象**

**第19回は「ダンジョンに敵を置く」** です。今回はここで終了します。

実装後に退避するDartファイルは **`dungeon.dart` と `game.dart`** です。実行用の名前を残してコピーを別名で保存してください。PNG2枚は `assets/images/` に残し、教材と一緒に配布する場合は `img/18_*` も含めます。
