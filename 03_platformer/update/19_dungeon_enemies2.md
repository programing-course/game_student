# **19_ダンジョンの敵を歩かせる・壁で反転させる**

## **この単元でやること**

1. 敵を左右へ歩かせる
2. ブロックの側面に当たると反転する
3. 足場の端から落下し、下のブロックに着地して歩き続ける
4. 既存のダメージ・踏みつけ・弾で倒す処理と組み合わせる

第18回までのアイテムと宝箱は残します。新しい画像は不要で、既存の `Teki` と `tako.png` を使います。**この版はcopyWith()を使わず、TekiData(...)で直接データを作ります。** 敵の歩行・反転・落下は従来の改訂版と同じです。

![敵が壁で反転し、端から落ちて下の床へ着地する図](img/19_enemy_walk_fall.svg)

## **すでに旧19を実装した人へ**

同じクラスや関数を2つ作らず、次の表で進めてください。すでに歩行・反転版を実装した場合は、手順3のcreateDungeonEnemies()を直接生成する版へ置き換えれば、他の実装済み処理はそのまま使えます。

| ファイル | 第18回から始める場合 | 旧19を実装済みの場合 |
| --- | --- | --- |
| setting.dart | 変更不要。手順2は確認のみ | 変更不要 |
| dungeon.dart | 手順3の配置と関数を追加 | DungeonEnemyDataからcreateDungeonEnemiesまで置換 |
| teki.dart | 手順4・5を反映 | 同じく反映 |
| player.dart | 手順6の2箇所を修正 | 同じく修正 |
| game.dart | 手順7のcase 2へ置換 | 敵のforがあれば変更不要 |
| tama.dart | 手順8の弾の範囲を修正 | 旧19の修正済みなら変更不要 |

## **1. 敵にもブロック判定が必要**

プレイヤーの `updateDungeonPhysics()` は、敵には自動では使われません。通常ステージの敵は `Y_GROUND_POSITION` の地面を見ているため、そのままでは高いブロックを通り抜けます。

今回は `Teki` にダンジョン専用の移動処理を作ります。順番は **重力 → 横移動と壁判定 → 縦移動と着地判定** です。

横移動は速度を保ち、壁へ入った分を戻して向きを変えます。足場の端では反転しません。下に床がなければ、そのまま落ちます。敵が空中を歩いて戻るような処理は入れません。

## **2. 既存のTekiDataをそのまま使う**

**【setting.dart】確認のみ。コードの追加・変更はありません。**

`TekiData` は、敵のサイズ・位置・速度・画像名などをまとめるクラスです。既存の `TekiData({ ... });` コンストラクターへ必要な値を渡せば、新しい敵のデータを作れます。

この版では `copyWith()` を追加しません。すでに別の回で追加したものがあっても、削除する必要はありません。ほかの場所から呼ばれている可能性があるため、そのまま残してください。

次の手順では、`tekilist` の見本からサイズと画像名を読み取り、位置・速度・重力をダンジョン用に指定して `TekiData(...)` を作ります。元の `tekilist` は書き換えません。

| 指定する値 | どこから用意するか |
| --- | --- |
| サイズ・画像名 | 見本のtemplateから読み取る |
| 位置 | 配置したい行・列から計算する |
| 横速度 | 配置データのspawn.speed |
| 縦の初期速度・重力 | 0・trueを指定する |
| idx・isShooter | 見本の値を引き継ぐ |

`idx` は見本の値を引き継ぎますが、生成されるデータと敵はそれぞれ別のオブジェクトです。今回はidxを敵ごとの保存IDとしては使いません。`isShooter` もデータ項目として渡しますが、この回のTekiに敵弾を撃つ処理は追加しません。

## **3. 敵の配置と歩く速さを指定する**

**【dungeon.dart】初めてならファイル末尾のクラス外へ追加します。旧19がある場合は `class DungeonEnemyData` から `createDungeonEnemies()` の終わりまでを、次で置き換えます。**

```dart
// 敵を置く空間の行・列と、見本にする敵の番号
class DungeonEnemyData {
  final int row;
  final int column;
  final int templateIndex;
  final double speed;

  const DungeonEnemyData({
    required this.row,
    required this.column,
    this.templateIndex = 0,
    this.speed = -80,
  });
}

const dungeonEnemyList = [
  DungeonEnemyData(row: 16, column: 10),
  DungeonEnemyData(row: 10, column: 11, speed: 80),
  DungeonEnemyData(row: 7, column: 17),
];

List<TekiData> createDungeonEnemies() {
  final enemies = <TekiData>[];

  for (final spawn in dungeonEnemyList) {
    final template = tekilist[spawn.templateIndex];
    final floorY = dungeonMapTop + (spawn.row + 1) * dungeonTileSize;

    enemies.add(TekiData(
      idx: template.idx,
      size_x: template.size_x,
      size_y: template.size_y,
      pos_x: (spawn.column + 0.5) * dungeonTileSize,
      pos_y: floorY - template.size_y / 2,
      speed_x: spawn.speed,
      speed_y: 0,
      gravity: true,
      right_img1: template.right_img1,
      right_img2: template.right_img2,
      left_img1: template.left_img1,
      left_img2: template.left_img2,
      stop_left_img1: template.stop_left_img1,
      stop_left_img2: template.stop_left_img2,
      stop_right_img1: template.stop_right_img1,
      stop_right_img2: template.stop_right_img2,
      isShooter: template.isShooter,
    ));
  }

  return enemies;
}
```

`TekiData(...)` には、既存のコンストラクターでrequiredになっている項目をすべて渡しています。画像名を毎回手入力せず、`template.right_img1` などから読み取ります。

`speed` は横方向の初期速度です。プラスなら右、マイナスなら左。単位は「ゲーム世界の距離／秒」です。80なら1秒で80、64のブロック約1.25個分を進みます。

`speed_x: spawn.speed` と `gravity: true` が、待機する旧19からの主な変更です。`speed_y` は最初だけ0にし、その後は重力が縦速度を増やします。

現在の18行×27列のマップで、行16・列10は地面の上、行10・列11と行7・列17は高い足場の上です。自分の地形が違う場合、配置マスが0、すぐ下が1であることを確認してください。

![敵の中心を足場の上面から半分の高さだけ上に置く図](img/19_enemy_center.svg)

敵は `Anchor.center` なので、足場上面から敵の高さの半分を引きます。高さ50なら25上です。宝箱の下中央を基準にした配置とは違います。

## **4. Tekiにダンジョン用の移動処理を追加する**

**【teki.dart】先頭のimportへ追加します。重複させません。**

```dart
import 'dungeon.dart';
```

**【teki.dart】`class Teki` の変数宣言で、`bool isGravity = true;` の下に追加します。後半の `class boss` には追加しません。**

```dart
bool isDefeated = false; // 踏まれて、消えるのを待っているか
```

**【teki.dart】`class Teki` の中、`applyGravity()` の直前へ、次のgetterと関数を追加します。**

```dart
  Rect get dungeonEnemyRect => Rect.fromCenter(
        center: Offset(position.x, position.y),
        width: size.x,
        height: size.y,
      );

  void updateDungeonEnemy(double dt) {
    if (dt <= 0 || isGameOver || isGoal) return;
    final frameDt = dt > 0.05 ? 0.05 : dt;

    // 踏まれた後は歩行に戻さず、既存の削除タイマーを待つ
    if (isDefeated) {
      position += velocity * frameDt;
      return;
    }

    final blocks = createDungeonBlockRects();
    final mapWidth = dungeonMap[0].length * dungeonTileSize;
    final mapBottom = dungeonMapTop + dungeonMap.length * dungeonTileSize;

    // 足場から離れたら落ちるよう、毎回重力を加える
    if (isGravity) velocity.y += gravity * frameDt;

    final moveX = velocity.x * frameDt;
    final moveY = velocity.y * frameDt;
    final longest = moveX.abs() > moveY.abs() ? moveX.abs() : moveY.abs();
    final steps = (longest / 8).ceil();
    final count = steps < 1 ? 1 : steps;
    final stepDt = frameDt / count;

    for (int i = 0; i < count; i++) {
      // 横に動かしてから、壁に入った分を戻す
      final dx = velocity.x * stepDt;
      position.x += dx;
      bool hitWall = false;

      for (final block in blocks) {
        if (!dungeonEnemyRect.overlaps(block)) continue;
        if (dx > 0) {
          position.x = block.left - size.x / 2;
          hitWall = true;
        } else if (dx < 0) {
          position.x = block.right + size.x / 2;
          hitWall = true;
        }
      }

      // マップの左右端でも内側に戻して反転する
      if (position.x < size.x / 2) {
        position.x = size.x / 2;
        hitWall = dx < 0;
      } else if (position.x > mapWidth - size.x / 2) {
        position.x = mapWidth - size.x / 2;
        hitWall = dx > 0;
      }

      // 1つの小移動につき反転は1回だけ
      if (hitWall) velocity.x = -velocity.x;

      // 縦に動かし、上面への着地・下面への衝突を調べる
      final dy = velocity.y * stepDt;
      position.y += dy;
      isOnGround = false;

      for (final block in blocks) {
        if (!dungeonEnemyRect.overlaps(block)) continue;
        if (dy > 0) {
          position.y = block.top - size.y / 2;
          velocity.y = 0;
          isOnGround = true;
        } else if (dy < 0) {
          position.y = block.bottom + size.y / 2;
          velocity.y = 0;
        }
      }
    }

    if (velocity.x < 0) {
      animation = leftAnimation;
    } else if (velocity.x > 0) {
      animation = rightAnimation;
    }

    // 最下段に穴を作った場合、画面外ではなくマップの下で消す
    if (position.y - size.y / 2 > mapBottom) {
      removeFromParent();
    }
  }
```

### **壁で位置を戻してから、速度の符号を変える**

![右へ動く敵を壁の左へ戻し、横速度80をマイナス80へ変える図](img/19_enemy_wall.svg)

例えば壁の左端が320、敵の幅が50なら、中心を `320 − 25 = 295` へ戻します。その後、`velocity.x = -velocity.x` で80を−80へ変えます。左向きなら逆です。

ブロックを調べるループ内で毎回符号を変えると、複数に重なった場合に2回反転して元へ戻る可能性があります。そこで `hitWall` に接触を記録し、1つの小移動の最後に1回だけ反転します。

マップの左右端でも反転させます。足場の端とマップの端は別です。**足場の端では落下、マップの左右端では反転**します。初期配置は敵が壁に埋まっていない場所を選びます。

### **足場の上でも、毎回重力を加える理由**

床にいる間も小さく下へ動かし、床へ重なったら上面へ戻して `velocity.y = 0` にします。足場から外れると、戻す床がないので落下が続きます。着地しても横速度は0にしないため、そのまま歩けます。

この敵はジャンプ入力を受けないので、プレイヤーのような足元の細い判定は追加していません。`isOnGround` は着地時に更新しますが、次の重力を止める条件には使いません。

### **移動を8以下に分ける理由**

速い落下で1回に大きく移動すると、ブロックの上から下へ通り抜け、重なりを見逃すことがあります。横・縦の移動量の大きい方から分割回数を求めます。例えば20動くなら3回に分けます。

`dt` の上限0.05秒も、第14回と同じ安全策です。長い停止後の急な移動を抑えます。更新が遅い環境では実時間より動きが遅くなる場合があります。

通常の `Teki` にある移動の二重加算は、この専用処理には持ち込みません。ダンジョンの速度80は1秒で約80です。

### **踏まれた後は歩行へ戻さない**

`isDefeated` がtrueなら、既存の踏まれた演出の速度だけで動かし、壁判定や歩行へ戻さずに終了します。削除のタイミングは既存の1秒タイマーを使います。次の手順6で、この変数をtrueにします。

## **5. Teki.updateから呼ぶ**

**【teki.dart】最初の `class Teki` にある `update(double dt)` 全体を置き換えます。`boss.update()` は変更しません。**

```dart
  @override
  void update(double dt) {
    super.update(dt);

    if (currentStage == 2) {
      updateDungeonEnemy(dt);
      return;
    }

    // 通常ステージの処理は既存のまま
    applyGravity(dt, gravity);
    checkGroundCollision();

    if (position.x < size.x / 2) {
      removeFromParent();
    }

    position += velocity * dt;
  }
```

`super.update(dt)` はアニメーションなどの更新に必要なので残します。ダンジョンでは専用処理後に `return` し、その下の通常地面判定・移動を実行しません。これにより、同じ敵を1回の更新で2度動かすことを防ぎます。

通常ステージ側の処理は既存のままです。通常の敵も移動を1回に整理する場合は、その速度調整と一緒に別途行います。

## **6. 踏まれた敵を記録する**

**【player.dart】`onCollisionStart()` 内の敵との接触条件を1箇所置き換えます。**

変更前：

```dart
if (other is Teki && !TekihasCollided) {
```

変更後：

```dart
if (other is Teki && !other.isDefeated && !TekihasCollided) {
```

次に、同じifの中の「落下中に敵を踏んだ方のelse」にある `other.velocity.x = 0;` の直前へ、1行追加します。変更後の周辺は次の形です。

```dart
} else {
  velocity.y = -300;
  velocity.x = 100;
  other.isDefeated = true; // この1行を追加
  other.velocity.x = 0;
  other.velocity.y = 100;
  other.size = Vector2(other.data.size_x, other.data.size_y / 5);
  // この下の既存のTimerComponentは残す
```

この短いコードは挿入位置の確認用です。else全体をこれだけに置き換えず、下の1秒後に敵を消すタイマーを残してください。ダメージを受ける側の処理も残します。

既存の踏みつけは `isFall` による簡易判定なので、落下中なら横から触れても倒せる場合があります。厳密な「上から踏んだか」の判定へ作り直す回ではありません。

## **7. case 2で敵を追加する**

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

停止して起動し直し、ダンジョンへ入り直してください。3匹が表示され、歩いて足場の端から落下することを確かめます。

## **8. 高い場所でも弾を使えるようにする**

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

## **9. 動きを確認するための地形**

最初に、既存の高い足場から敵が歩いて落ちることを確認します。壁のない地面では、敵はマップ端まで歩きます。ブロックとの反転を見たい場合は、地面に壁を置いて試します。

現在の18行×27列のマップでは、行16・列12は空間です。この1マスを1にすると、地面の上に高さ64の壁ができます。配列はconstなので、実行中に代入するのではなく、**ソースの行16・列12の0を1へ変更して再起動**します。0から数えて17行目・13列目です。

そのテストでは、1匹目の設定を次のように右向きにしてください。

```dart
DungeonEnemyData(row: 16, column: 10, speed: 80),
```

行16・列10から右へ歩き、列12の壁で左へ反転するか確認できます。自分の配列が違う場合は、到達できる地面の上に敵と壁を置いてください。

## **動作確認**

1. 地面の敵が設定した向きへ歩く。
2. ブロックの右側・左側からぶつかると反転し、壁へ埋まらない。
3. 高い足場の端から出ると、反転せずに下へ落ちる。
4. 下のブロックで止まり、横へ歩き続ける。
5. マップの左右端では反転する。
6. 踏まれた敵は縮んで消え、途中で歩行に戻らない。
7. Eキーの弾で倒せる。高い場所でも弾がすぐ消えない。
8. ダメージ後の再開、アイテム取得、宝箱の開封が以前どおり行える。
9. 通常ステージの敵とボスの動きが以前どおりである。

敵同士は今回互いを押し戻しません。箱やアイテムも壁にはしません。最下段に穴を作った場合、敵は下へ落ち、体全体がマップ下端を越えたら消えます。画面から見えなくなっただけでは消えません。

ダメージ後などに既存の `objectRemove()` でステージを作り直すと、敵・アイテム・宝箱は再生成されます。倒した敵や開封状態を保存する処理はまだありません。

## **困ったとき**

| 症状 | 確認すること |
| --- | --- |
| 敵が歩かない | speedが0でないか、createDungeonEnemiesがspawn.speedを使うか |
| 敵が浮いている | gravity:trueになっているか、専用関数を呼んでいるか |
| ブロックを抜ける | Teki.updateが専用処理後にreturnするか、敵が最初から壁の中にいないか |
| 反転後すぐ元へ戻る | 毎フレームvelocity.xへ初期速度を入れ直していないか |
| 踏んだ敵が動き続ける | player.dartでisDefeated=trueを追加したか |
| 敵が地面へ吸い寄せられる | ダンジョンで既存checkGroundCollisionを呼んでいないか |

## **練習と確認問題**

1. speedを−80から80にすると何が変わりますか？
2. 壁に当たってvelocity.xを0にすると、反転できますか？
3. 足場の端で下に床がなくなると、敵はなぜ落ちますか？
4. ダンジョン用処理の後のreturnを消すと、何が問題になりますか？

<details>
<summary>答えと解説</summary>

1. 初めに進む向きが左から右へ変わります。速さの大きさは同じです。
2. できません。その場で止まります。符号を反転して向きを変えます。
3. 毎回重力が加わり、床への衝突で位置を戻す処理が起きなくなるためです。
4. 通常ステージ用の移動と地面判定も走り、移動量や着地位置が崩れます。

</details>

## **今日の課題・退避対象**

「高い足場 → 下の床 → 床の上の壁」という順に敵が移動する地形を作ってください。落下・着地・反転を確認したら、speedを80から120へ変え、速さの違いを比べましょう。

第18回から実装する場合の退避対象は **`dungeon.dart`・`teki.dart`・`player.dart`・`game.dart`・`tama.dart`** です。旧19からの主な追加修正は `dungeon.dart`・`teki.dart`・`player.dart` です。この版では `setting.dart` の変更は不要です。実行用のファイル名を残し、コピーを別名で保存してください。

今回は第19回で終了します。次回の内容は次の指示で決めます。図解は `img/19_*.svg` を使います。
