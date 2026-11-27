# **20_出口の扉からステージ1へ戻る**

## **この単元でやること**

1. ダンジョンに出口の扉を置く
2. 触れたらステージ1の入口付近へ戻る
3. 戻った直後に入口へ触れない位置にプレイヤーを置く

第19回の敵まで反映した状態が前提です。画像は既存の開いた扉 `door2.png` を使います。出口は最初から開いていて、触れるとすぐ戻ります。今回の実装対象は **`dungeon.dart` と `game.dart`** です。

![ステージ1の入口からダンジョンへ入り出口から入口の左へ戻る図](img/20_exit_route.svg)

画面のSTAGE1は `currentStage == 0`、ダンジョンのSTAGE3は `currentStage == 2` です。画面表示の番号と変数の値を混同しないようにしましょう。

## **1. 出口の位置を決める**

今回は現在の18行×27列のマップで、地面の右寄りの **行16・列24** へ置きます。番号は0からです。真下の行17・列24はブロックです。

扉の表示は幅64・高さ96です。高さが1マスを超えるので、行16だけでなく上の行15も空間である必要があります。現在の配置では両方0です。自分の地形が違う場合は、扉全体が壁に埋まらない場所を選びます。

![下中央を床へそろえ高さ96の扉を配置する図](img/20_exit_position.svg)

地形の0・1を出口用の数字に変える必要はありません。アイテム・宝箱と同じく、地形とは別の部品として置きます。

## **2. 出口の部品を追加する**

**【dungeon.dart】ファイル末尾のクラス・関数の外へ追加します。**

第18回の `components.dart`・`collisions.dart`・`material.dart`・`game.dart`・`setting.dart` のimportがあれば、追加のimportは不要です。

```dart
// 出口を置く空間の行・列（番号は0から）
const int dungeonExitRow = 16;
const int dungeonExitColumn = 24;

class DungeonExitDoor extends SpriteComponent
    with HasGameRef<MainGame>, CollisionCallbacks {
  bool isLeaving = false;

  @override
  Future<void> onLoad() async {
    await super.onLoad();
    sprite = await gameRef.loadSprite(doorlist[0].opened_img);
    size = Vector2(dungeonTileSize, dungeonTileSize * 1.5);
    anchor = Anchor.bottomCenter;
    position = Vector2(
      (dungeonExitColumn + 0.5) * dungeonTileSize,
      dungeonMapTop + (dungeonExitRow + 1) * dungeonTileSize,
    );
    priority = 2;
    paint = Paint()..filterQuality = FilterQuality.none;
    await add(RectangleHitbox()..collisionType = CollisionType.passive);
  }

  @override
  void onCollisionStart(
    Set<Vector2> intersectionPoints,
    PositionComponent other,
  ) {
    super.onCollisionStart(intersectionPoints, other);
    if (other != gameRef.player ||
        isLeaving ||
        currentStage != 2 ||
        isGameOver ||
        isGoal ||
        gameRef.player.TekihasCollided) {
      return;
    }

    isLeaving = true;
    gameRef.exitDungeon();
  }
}
```

`doorlist[0].opened_img` は既存の入口で使う開いた画像名です。`Door` をそのまま使うと入口用の `enterDungeon()` を呼ぶため、今回は出口専用の `DungeonExitDoor` を作ります。入口の `Door` やその画像設定は変更しません。

`Anchor.bottomCenter` により、扉の下中央を足場の上面にそろえます。yは `dungeonMapTop + (行 + 1) × 64`、xは `(列 + 0.5) × 64` です。

### **接触で何を調べる？**

- 触れた相手は現在のプレイヤーか
- すでに退出を始めていないか
- 今いるのはダンジョンか
- ゲームオーバー・ゴール後ではないか
- 敵との接触演出の途中ではないか

`TekihasCollided` がtrueの間は、既存のダメージや踏みつけのタイマーが動いています。その途中で場面を変えると、戻った後にタイマーがプレイヤーなどへ作用する可能性があるため、今回はその間の退出を受け付けません。演出が終わってから、一度扉を離れて触れ直してください。

`isLeaving` を先にtrueにすることで、同じ出口から退出処理を繰り返し始めることを防ぎます。

ここでは `exitDungeon()` がまだないため、参照のエラーが出ます。次の手順3まで入力してから解析してください。

## **3. ステージ1へ戻す関数を追加する**

**【game.dart】`MainGame` クラスの中、既存の `enterDungeon()` の後、クラスを閉じる最後の `}` の前へ追加します。`enterDungeon()` は残します。**

```dart
  Future<void> exitDungeon() async {
    if (currentStage != 2 || isGameOver || isGoal || player.TekihasCollided) {
      return;
    }

    // awaitより先に変更し、出口が続けて反応しないようにする
    currentStage = 0;
    player.stopMovement();
    player.velocity.setZero();

    final entrance = doorlist[0];
    final halfPlayerWidth = player.size.x / 2;
    const gap = 32.0;

    // 入口の左側に、プレイヤー全体と余白が収まる位置
    final returnX = entrance.pos_x - entrance.size_x / 2
        - halfPlayerWidth - gap;

    player.position = Vector2(
      returnX.clamp(halfPlayerWidth, FIELD_SIZE_X - halfPlayerWidth).toDouble(),
      Y_GROUND_POSITION - player.size.y / 2,
    );
    player.previousY = player.position.y;
    player.isOnGround = true;
    player.isFall = false;

    // 入口側の地面へ戻す。以前の中間地点は解除する
    RetryFlg = false;
    RetryPosition = PLAYER_SIZE_X / 2;

    // Playerを消さず、ステージの背景・敵・文字などを作り直す
    await objectRemove(keepPlayer: true);
  }
```

`currentStage = 0` を `objectRemove()` より先に行います。`objectRemove()` は現在のステージ番号に応じて、背景・地面とswitchのcase 0の部品を作るためです。値を変えるだけでは、今見えているダンジョンの部品は片付きません。

### **プレイヤーを消さずに使う**

```dart
await objectRemove(keepPlayer: true);
```

第11回で使った仕組みを、帰り道でも使います。プレイヤーを削除すると、既存の `Player.onRemove()` がさらにステージを作り直すため、この退出ではプレイヤーを残します。`initializeGame()` はコインや残機を初期化するので、ここでは呼びません。

速度を0にし、位置・前回のy・接地状態を戻り先に合わせます。コイン数や残機数、プレイヤーが持つ強化の所持数は書き換えません。強化の残り時間は、停止せず通常どおり減り続けます。

### **再入場しない位置へ戻す計算**

![入口の左端から半幅と余白32を離してプレイヤー中心を置く図](img/20_return_gap.svg)

入口の中心が800、幅80、プレイヤー幅60の場合：

- 入口の左端：800−40＝760
- プレイヤー中心：760−30−32＝698
- プレイヤーの右端：698＋30＝728
- 入口までの隙間：760−728＝32

`clamp()` はプレイヤーをフィールドの左右端からはみ出させないためです。この教材は、入口の左にプレイヤーと余白が収まる配置を前提にします。入口を左端へ移した場合、clampで位置が変わり隙間がなくなることがあるため、戻り先を右側へ変更するなどの調整が必要です。

yは通常ステージの地面へそろえます。現在の入口は地面より上に配置されていますが、戻り先まで入口の高さへ合わせるわけではありません。戻り先に罠・敵・動く足場が重なる配置へ変更した場合は、その場所も調整してください。安全な空間を自動で探索する処理ではありません。

中間地点は解除します。帰還後に倒された場合の復帰は、既存の通常ステージの初期位置になります。

## **4. タイマー表示を作り直す処理をそろえる**

**【game.dart】`objectRemove()` 内の次のif全体を置き換えます。**

変更前：

```dart
if (!world.children.contains(_countTimer)) {
  _countTimer = countTimer(stagelist[2]);
  await world.add(_countTimer);
}
```

変更後：

```dart
// 古いタイマーは上の削除ループで片付け、新しい表示を作る
_countTimer = countTimer(stagelist[2]);
await world.add(_countTimer);
```

`removeFromParent()` は削除を予約するため、その直後には古いタイマーがchildrenに残って見える場合があります。`contains()` の結果で追加を省くと、その後古い表示だけが消えてしまう可能性があります。

今回はステージの部品を作るたびにタイマー表示も新しく作ります。**タイマーは入場・退出・再開時に0から計り直す仕様**です。全ステージを通した合計時間の保存は、この回では行いません。通常ステージの表示位置も新しい部品の `onLoad()` で設定されます。

この変更は、ステージを作り直す `objectRemove()` の中だけです。起動時の `onLoad()` やタイマークラス全体を置き換えないでください。

## **5. ダンジョンへ出口を追加する**

**【game.dart】`objectRemove()` のcase 2で、敵を追加するforの後、breakの前へ1行追加します。**

```dart
await world.add(DungeonExitDoor());
```

確認用にcase 2全体を示します。既存のアイテム・宝箱・敵のforを残し、出口の追加は1回だけにします。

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

        await world.add(DungeonExitDoor());
        break;
```

`world` に追加するので、出口は足場と一緒にスクロールします。扉は接触を受け取る部品であり、プレイヤーを押し戻す壁ではありません。

## **6. 引き継ぐもの・作り直すもの**

| 内容 | 退出時の扱い |
| --- | --- |
| コイン数・残機数 | そのまま引き継ぐ |
| 強化アイテムの所持数 | 同じプレイヤーを使うので引き継ぐ |
| 強化の残り時間 | 引き継ぎ、通常どおり減る |
| プレイヤー位置・速度 | 入口左側の地面へ移し、速度0にする |
| 背景・敵・アイテム・入口・文字 | case 0で作り直す |
| タイマー表示と計測時間 | 新しく作り、0から計り直す |
| ダンジョンの敵・取得物・宝箱 | 片付ける。再入場すると初期配置で復活する |

今回の切り替えは「訪れたステージの状態を保存して戻す」方式ではありません。ステージ1の敵やアイテムも初期配置で復活するため、往復してコインを再取得できます。取得済み状態の保存は今後の追加機能です。

## **動作確認**

保存してアプリを再起動し、順番に確認します。

1. ダンジョンに入り、行16・列24の出口が地面に置かれている。
2. コインを取り、退出前のCOINとPLAYの値をメモする。
3. 敵との接触演出が終わった状態で出口に触れる。
4. STAGE1へ切り替わり、入口の左側の地面に戻る。
5. コイン・残機が引き継がれ、タイマーが0付近から進む。
6. キーを押していないのに再入場したり、ダンジョンの敵やブロックが残ったりしない。
7. 入口へ自分から触れ、もう一度ダンジョンへ入れる。
8. 再入場後は敵・アイテム・閉じた宝箱・出口が再生成される。

出口が見えない場合は、配置した行・列とworldへの追加を確認します。出られない場合は `currentStage == 2`、ゲーム終了フラグ、敵との接触演出中でないかを確認してください。

## **練習と確認問題**

1. ステージ1へ戻すのに、currentStageへ1ではなく0を入れるのはなぜですか？
2. 戻り先を入口の中心と同じ位置にすると、何が起こり得ますか？
3. `initializeGame()` ではなく `objectRemove(keepPlayer: true)` を使う理由は何ですか？
4. 一度開けた宝箱は、再入場後も開いていますか？

<details>
<summary>答えと解説</summary>

1. 変数のステージ番号は0からで、case 0が画面のSTAGE1だからです。
2. 新しい入口とプレイヤーが重なり、自動でダンジョンへ戻ってしまう可能性があります。
3. コイン・残機を初期化せず、プレイヤーを削除せずにステージ部品を作り直すためです。
4. いいえ。今回は初期配置から作り直すので閉じた状態に戻ります。

</details>

## **今日の課題・退避対象**

出口を到達できる別の足場へ移してください。高さ96の扉が入る空間と、その下の床を確認し、退出・再入場まで試しましょう。

実装後の退避対象は **`dungeon.dart` と `game.dart`** です。実行用の名前を残してコピーを保存してください。図解は `img/20_*.svg` を使います。今回は第20回で止め、次回は次の指示で決めます。
