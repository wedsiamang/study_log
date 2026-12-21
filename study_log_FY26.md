#### study_log (FY26)
----

<details><summary>Java_Gold_study </summary>

[学習ノートPages](https://wedsiamang.github.io/Java_Gold_Notes/#/)

</details>

<details><summary>Python_study </summary>

**2026-12-21**

EC2にデプロイ、slackbotを常時稼働.  
作業時間：AIに教わりながら2時間.  
[README](https://github.com/wedsiamang/slack_activity_pie_chart_python/blob/main/README.md)

---

**2026-12-20**

Graphdia Python ミニアプリ8割完成  
[slack bolt matplotlib python study](https://github.com/wedsiamang/slack_activity_pie_chart_python/tree/main). 
24hメモリやラベルやカラーをつけ、1日の同じユーザーの投稿を投稿時刻に添い一つの円グラフに集約表示できるようになった。  

1. モーダル.  
各blockに block_id、要素に action_id を付けて、values[block_id][action_id] で値を取り出す.  
json からデータを探す。block_id が無くてキーが合わない。timepicker の initial_time に日付を入れていた。today_str がアプリ起動時に固定されていたので書く位置を関数の中に変更、関数を呼ばれるたびにtodayが更新されるようになった.  
- 参考: https://docs.slack.dev/tools/bolt-python/ja-jp/concepts/opening-modals

2. データベース.  
「登録 → find_id → その結果を user_id に入れる」の順番。ORDER BY start_timeで、時系列で投稿しなくても、dbでソートされエラーが出なくなる。.   
CREATE TABLE IF NOT EXISTS は古いテーブルを作り直さない。UNIQUE(user_id, date) の残り。fetchAll はfetchall が正しい。小文字に注意。アプリの二重起動（num_connections）このトラブルばかり.初回投稿が空白グラフになるのは、フォームデータinsert前に1つのパイチャートのuser_idをselectしていなかったから。メソッドを呼ぶ順番に気をつける。   
- 参考: https://docs.python.org/ja/3/library/sqlite3.html

3. カラーとサイズ.  
 dbに入っているstart,endtimeを分に変換し、 sizes に配列として入れる。matplotの仕様上、C{番号}で色は自動登録され、colorsも同様1件につき1回append。1440-endtimeの空白時間をappendすることで、合計1440分で1周になる。figsize、savefig(bbox_inches="tight", transparent=True)で、グラフが大きく、背景色を透明にできた.   
ネスト for range(color_index) が0回しか回らず全部白になった。ネストfor は使わなくていい.   
- 参考: https://matplotlib.org/stable/users/explain/colors/colors.html

4. ラベル.  
 f"{subject}\n{(e-s)/60:.1f}h" で教科と時間をdurationで表示。labeldistance で内側に置く。textprops はjsonで渡す .1fとは定型分でよくわからないが。  
- 参考: https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.pie.html

5. ax.text（目盛り）.  
3時間、45度間隔のメモリを付けることを考えた。資料を参照して、90はグラフをトップから開始、マイナスにすることで時計回りに配置。1時間が15度、radiansに変換した値からmath.cos(x座標) と math.sin(y座標) の座標を出す。sin45=cos45=√2分の1=45度間隔で配置ができることになる。1.15を掛けるとメモリを円の外側に配置できる.
ax.pieを呼ぶ前に処理を書いていたため UnboundLocalError。pythonは関数の外にもfor文を書いて良いらしい.   
- https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.text.html
- https://anagraft.com/column/articleID=638/
- https://www.try-it.jp/chapters-6150/sections-6151/lessons-6168/

6. ack.  
Slackは3秒以内に応答が無いと再送する。入力チェックをしてから ack() を1回だけ呼ぶ.   
ack を関数の中で２度書き呼ぶことはできない.   
- https://docs.slack.dev/tools/bolt-python/ja-jp/concepts/acknowledge

---

**2026-12-17**

ミニアプリ作成 [slack bolt matplotlib python study](https://github.com/wedsiamang/slack_activity_pie_chart_python/tree/main)

---

**2026-12-13**

ミニアプリ作成に着手。Slack 連携と SQLite の保存まで。
slackフォームでタイムログ入力したら、パイチャート学習ログを学習仲間とシェアできるようにしたい

#### 1. Slack 接続（Bolt for Python）
参考: [Bolt for Python 公式ドキュメント](https://docs.slack.dev/tools/bolt-python/creating-an-app)

**できたこと**
- メッセージ投稿
- スラッシュコマンド（`/w`）
- ユーザーID（`user_id`）の取得

**学んだこと**
- `if __name__ == "__main__":` は Java の main メソッドにあたる。実行処理はファイル末尾に一度だけ書く
- 他ファイルの関数は `from ファイル名 import 関数名` で読み込む

**Slack から受け取ったデータを DB に保存する流れ**
1. `db.py` に INSERT する関数を書く

```python
def add_user(slack_id):
    conn = sqlite3.connect('graphdia.db')
    c = conn.cursor()
    c.execute(
        "INSERT INTO users (slack_id) VALUES (?)", (slack_id,)
    )
    conn.commit()
    c.close()
```

2. `slack.py` から呼び出す

```python
add_user(command["user_id"])
```

#### 2. SQLite 接続
- `CREATE TABLE` と `INSERT` を実装
- commit()はcursorの中にないので connectから探す必要がある
- JavaEE の DAO に近い感覚。関数ごとに接続の開始と終了、例外処理が必要
- Java と違って複数のクラスを書かなくてよいので、直感的で楽しい
- 参考：[Python SQLite接続](https://docs.python.org/ja/3.5/library/sqlite3.html#sqlite-and-python-types)

---

**2026-12-1**

- フィボナッチ数列トレース
  - 間違えたところ
  - pythonはインデントの深さでどのブロックに属するか決まるので while と同じ階層にある print() は、while 終了後に1度だけ実行される。今回 while の中で繰り返してしまったので削除した。
[Python Fibonacci sequence trace](/trace.md)

---

**2026-11-28**

- Python 3.15をインストールし、venvで環境を作り直した（VS Code）
- Python3.15.2公式チュートリアル 2章〜4章（passまで）
- https://docs.python.org/ja/3/tutorial/
- for〜elseでつまずく。elseはifではなくforに付いて、breakせずにループが終わったときにだけ動く
```
>>> range(5) # 5個の値を生成し長さ5のインデクスとなる
0,1,2,3,4
>>> list(range(2,5)) #5のインデクスの中で2から最後まで
[2,3,4]
>>> list(range(0,10,3)) #10のインデクスの中で0から最後まで3飛びで
[0,3,6,9]
```
[Python prime number trace](/trace.md)

</details>

<details><summary>応用情報技術者試験対策 </summary>

前期結果：科目A_11/4：57.5/100

<details><summary>AP 過去問道場 </summary>
[科目A]

| 日付| 問題数 | 正答率 | テクノロジ | マネジメント |ストラテジ |
| --- | --- | --- | --- | --- | --- |
|10/18|60|55%|42.9|87.5|64.7|
|10/31|84|47.6%|42.1|50|66.7|
|11/1|80|56.2%|50|70.6|61.5|
|11/1|80|56.3%|50|50|81.3|
|11/3|80|68.8%|65.3|81.8|70|
|11/3|80|58.0%|58.2|66.7|52.9|
|11/3|80|52.4%|47.4|66.7|63.2|

</details>

<details><summary>AP_Mock_exam✒️ </summary>

| No.| 分野 | 項目 | 状態 | 日付 |
| --- | --- | --- | --- | --- |
|01|科目A|習熟度テスト1(テクノロジ1) |  |  |
|02|科目A|習熟度テスト2(テクノロジ2)|||
|03|科目A|習熟度テスト3(テクノロジ3)|||
|04|科目A|習熟度テスト4()|||
|05|科目A|習熟度テスト5()|||
|06|科目A|習熟度テスト6()|||
|07|科目A|模試1|33/80 3h|10/18|
|08|科目A|解説|done|10/18|
|09|科目A|模試2|done|10/24|
|10|科目A|模試3|done|10/24|
|13|科目B|模試1|done|10/26|
|14|科目B|模試2|done|10/26|
|15|科目B|模試3|done|10/25|

</details>


<details><summary>AP_video_lecture🪧 2026/10/16 update </summary>

[科目A]
| No.| 分野 | 項目 | 状態 | 日付 |
| --- | --- | --- | --- | --- |
|01| テクノロジ |基礎理論1 | 10/18 |done  |
|02| テクノロジ | 基礎理論2 |  |  |
|03| テクノロジ |コンピュータ構成要素  |  |  |
|04| テクノロジ |ハードウェア | done | 10/16 |
|00|習熟度テスト1|||
|05| テクノロジ | アルゴリズム1|done|10/10|
|06| テクノロジ | アルゴリズム2 |done  |10/11  |
|07| テクノロジ | ソフトウェア | done | 10/11 |
|00|習熟度テスト2|||
|08| テクノロジ | データベース | done |10/12  |
|09| テクノロジ |データベース  | done | 10/12 |
|10| テクノロジ |ネットワーク1  | done |  |
|11| テクノロジ |ネットワーク2  | done |  |
|00|習熟度テスト3|||
|12| テクノロジ | 情報セキュリティ | done | 10/12 |
|13| テクノロジ |システム開発技術  | done | 10/12 |
|00|習熟度テスト4|||
|14| マネジメント |プロジェクトマネジメント  | done |10/13  |
|00|習熟度テスト5|||
|15| ストラテジ |ソリューションビジネス  | done |10/14  |
|16| ストラテジ |企業活動  | done |10/14  |
|00|習熟度テスト6  |  |  |
||応用講義1|基礎理論~テクノロジ | | |
||応用講義2|テクノロジ~ストラテジ | | |


[科目B]
| No.| 分野 | 項目 | 状態 | 日付 |
| --- | --- | --- | --- | --- |
|01| 情報セキュリティ | 1 | done |10/18  |
|02| 情報セキュリティ | 2 |done  |10/18  |
|03| ストラテジ | 1 | done |  |
|04| ストラテジ | 2 | done |  |
|05| プログラミング | 1| done |  |
|06| プログラミング | 2 |  |  |
|07| システムアーキテクチャ | 1 | done |  |
|08| システムアーキテクチャ | 2 |  |  |
|09| ネットワーク | 1 |  |  |
|10| ネットワーク | 2 |  |  |
|11| データベース | 1 |done  |10/17  |
|12| データベース | 2 |done  |10/17  |
|13| 組み込みシステム | 1 |  |  |
|14| 組み込みシステム | 2 |  |  |
|15| 情報システム開発 | 1 |  |  |
|16| 情報システム開発 | 2 |  |  |
|17| プロジェクトマネジメント | 1 | done |  |
|18| プロジェクトマネジメント | 2 | done |  |
|19| サービスマネジメント | 1 |done  |10/18  |
|20| サービスマネジメント | 2 |  |  |
|21| システム監査 | 1 |done  |10/17  |
|22| システム監査 | 2 |done  |10/17  |

</details>

<details><summary>AP_Text_transcription📘 2026/10/06 update</summary>

[科目A]
AP_Bと重複しない項目のみ [ 6 / 6 ]
| 分野 | 項目 | 状態 | 日付 |
| --- | --- | --- | --- |
| テクノロジ | 基礎理論 | done | 9/22 |
| テクノロジ | コンピュータ構成要素 | done | 9/22 |
| テクノロジ | ハードウェア| done | 9/23 |
| テクノロジ | ソフトウェア | done | 9/24 |
| テクノロジ | ユーザインタフェース | - ||
| テクノロジ | ソフトウェア開発管理技術 | done | 9/24 |


[科目B]
| No.| 分野 | 項目 | 状態 | 日付 |
| --- | --- | --- | --- | --- |
|01| ネットワーク | 1 ネットワーク構成 | done | 9/16 |
|02| ネットワーク | 2 TCP/IP | done | 9/19 |
|03| ネットワーク | 3 LAN | done |10/5|
|04| ネットワーク | 4 ネットワーク応用 |  ||
|05| セキュリティ | 1 情報セキュリティとマネジメント | done ||
|06| セキュリティ | 2 盗聴・改ざん対策 | done ||
|07| セキュリティ | 3 不正アクセス対策 | done | 9/17 |
|08| セキュリティ | 4 脆弱性対策 | done | 10/3 |
|09| セキュリティ | 5 マルウェア対策 | done |10/3|
|10| セキュリティ | 6 サービス妨害対策 | done |10/3|
|11| データベース | 1 データモデル | - ||
|12| データベース | 2 正規化 | done | 9/17 |
|13| データベース | 3 SQL | - ||
|14| データベース | 4 データベース応用 | done | 9/17 |
|15|システムアーキテクチャ|1.方式設計・機能分割 | done | 9/26 |
|16|システムアーキテクチャ|2.提案依頼書 | done | 9/26 |
|17|システムアーキテクチャ|3.要求分析 | done | 9/26 |
|18|システムアーキテクチャ|4.信頼性・性能 | done | 9/26 |
|19|システムアーキテクチャ|5.Web技術 | done | 9/26 |
|20|システムアーキテクチャ|6.仮想化技術 | done | 9/26 |
|21|情報システム開発|1.ソフトウェア設計手法 | done | |
|22|情報システム開発|2.業務分析や要求分析に用いられる手法 | done | |
|23|情報システム開発|3.レビュー|done|10/4|
|24|情報システム開発|4.テスト|done|10/4|
|25|情報システム開発|5.アジャイル開発|done|10/4|
|26|情報システム開発|6.開発環境|done|10/4|
|27|プロジェクトマネジメント|1.プロジェクト全体計画| done | 9/27|
|28|プロジェクトマネジメント|2.スコープの管理| done | 9/27 |
|29|プロジェクトマネジメント|3.プロジェクトチームのマネジメント| done | 9/27 |
|30|プロジェクトマネジメント|4.スケジュールの管理|done|10/4|
|31|プロジェクトマネジメント|5.コストの管理|done|10/4|
|32|プロジェクトマネジメント|6.リスクの管理|done|10/4|
|33|プロジェクトマネジメント|7.品質管理の遂行|done|10/4|
|34|プロジェクトマネジメント|8.調達の運用管理|done|10/4|
|35|プロジェクトマネジメント|9.コミュニケーションのマネジメント|done|10/4|
|36|システム監査|1.内部統制| done | 9/27 |
|37|システム監査|2.|  |  |
|38|ストラテジ|1.経営戦略手法|done|10/6|
|39|ストラテジ|2.マーケティング|done|10/6|
|40|ストラテジ|3.ビジネス戦略と目標・評価|done|10/6|
|41|ストラテジ|4.|||
|42|ストラテジ|5.|||
|43|ストラテジ|6.|||
|44|ストラテジ|7.|||
|45|ストラテジ|8.|||
|46|サービスマネジメント|1.サービスマネジメントプロセス|done|9/28|
|47|サービスマネジメント|2.サービスの運用|done|9/28|

</details>

</details>

> [!TIP]
> **About MkDocs × OrbStack Ubuntu**.  
> MkDocs で作っている応用情報学習ノートを OrbStack Ubuntu ローカルで動かし、Mac の画面を消してもサーバーを止めず 同じWi-Fi上 iPhone からいつでも開けるようにしました。  
> Running my MkDocs study notes on OrbStack Ubuntu so I can access them from my iPhone anytime, even when my Mac screen is turned off.

<details><summary>MkDocsをOrbStack Ubuntuで常時起動していつでもモバイルで開く / Always-on MkDocs on OrbStack, read from my phone</summary>


## やりたかったこと

- テキスト書き起こしを **Claude で Markdown 整形 → リポジトリに置く**
- それを **MkDocs でローカル配信**し、綺麗なUI＋全文検索で読み返す
- **Mac の画面を消してもサーバーは動かし続ける**
- **iPhone からいつでも**ノートにアクセスできる

---

## なぜこの構成なのか（理由）

- **MkDocs をローカルで動かす**：著作権がある教材は書き起こす場合公開せずローカルで扱う必要がある。加えて、md を保存すると即座に反映される同期が楽しくて学習がはかどる。
- **書き起こし → Claude で md 化**：疲れている時の脳に低負荷高速回転書き起こしタイピングは、**書く過程そのものが記憶に残る**（自分の経験則）。整形済み md は検索・再読に素晴らしい。
- **OrbStack の Ubuntu で動かす**：Mac 本体を汚さず、使い捨ての Linux 環境で完結できる。VS Code の Remote-SSH から中のファイルを直接編集できるので、編集と配信が一つのアプリで回る。
- mac にはバッテリー以外ほとんど負荷がかからない。

---

## 手順

### 1. OrbStack の Ubuntu に MkDocs を入れる
```bash
sudo apt update && sudo apt install -y python3-pip python3-venv
python3 -m venv venv
source venv/bin/activate
pip install mkdocs
```

- **なぜこう書いたか**：システムの Python を汚さないよう `venv`（仮想環境）に入れる。`(venv)` がプロンプト先頭に出れば有効化成功。
- **何をしているか**：apt でビルド用の pip/venv を用意 → 仮想環境を作って有効化 → その中に MkDocs をインストール。
- **参考**：MkDocs 公式（Installation）。

### 2. 「スリープ禁止つき」でバックグラウンド起動する（これ1本でOK）

```bash
nohup caffeinate mkdocs serve -a 0.0.0.0:8000 > /dev/null 2>&1 &
```

3つの役割を1行に詰めている:

- **`mkdocs serve -a 0.0.0.0:8000`（なぜ `0.0.0.0`）**：MkDocs の既定は `127.0.0.1:8000`（ローカルホスト限定）で、これだと Mac 以外から届かない。`0.0.0.0` で全インターフェースに bind すると、OrbStack がその port を **LAN にも露出**する（`machines.expose_ports_to_lan` が既定 ON）。
- **`caffeinate <コマンド>`（なぜ Ubuntu 内で効くのか）**：`caffeinate` は指定コマンドを子プロセスとして起動し、**そのコマンドが終わるまで Mac をスリープさせない** macOS 標準ツール。OrbStack は macOS コマンドを Linux マシンの PATH に**ブリッジ**しているため、**Ubuntu 内で打っても実際の Mac のスリープ制御に効く**。公式ドキュメントも「マシン内で caffeinate を使って Mac を起こしておける」と明記している。→ mkdocs が生きている間だけ Mac が起きているので、停止すれば抑止も自動解除。
- **`nohup ... &`**：`&` で裏に回し、`nohup` で**ターミナルを閉じてもプロセスを維持**。`> /dev/null 2>&1` は出力を捨てて静かに走らせるらしい。

> [!NOTE]
> **「画面オフ」と「システムスリープ」は別物。** OrbStack の Ubuntu は Mac 上の VM なので、**Mac が本スリープすると VM ごと止まる**。`nohup` はターミナル切断には耐えるがスリープは防げない。上の `caffeinate` が「画面は消えてもシステムは起こしておく」を担当する。
>
> ただし MacBook で**蓋を閉じる（クラムシェル）**と、電源接続でも強制スリープする。蓋を閉じて運用したいなら、電源＋外部ディスプレイ（or 入力デバイス）を挿すか、`Amphetamine` などのアプリが要る。

### 3. 本当に動いているか確認する

`> /dev/null` で出力を捨てているので、`[1] 5451` の表示だけでは「起動を試みた」までしか分からない。実配信とスリープ抑止を確定させる:

```bash
# Ubuntu内：プロセス生存 & 200 OK が返るか
pgrep -f "mkdocs serve"
curl -sI localhost:8000

# Mac側：スリープ抑止アサーションが立っているか
pmset -g assertions | grep -i sleep
# → PreventUserIdleSystemSleep … 1 なら caffeinate が効いている
```

止めたいときは `pkill -f "mkdocs serve"`（caffeinate の抑止も自動で外れる）。

### 4. iPhone からアクセスする

iPhone のブラウザで **`http://<ホスト名>.local:8000`** を開く（この形で動作確認済み）。

- **なぜ `.local` で届くのか**：`.local` は Bonjour/mDNS の名前で、**同じ LAN 上の iPhone が自力で名前解決できる**。MkDocs を `0.0.0.0` で起動 → OrbStack が port を LAN に露出しているので、その `<ホスト名>.local:8000` に届く。
- **IP でなく名前を使う利点**：DHCP で IP が変わっても `.local` 名なら追従する。IP を直接使うなら Mac 側 `ipconfig getifaddr en0` で確認できる。
- **ホスト名が分からないとき**：Mac 側 `scutil --get LocalHostName` の返り値に `.local` を付ける。

> [!IMPORTANT]
> **`.local`（Bonjour）と `.orb.local`（OrbStack）は別物。**
> スマホから使えるのは Bonjour の **`<ホスト名>.local`** の方。
> 一方 `<マシン名>.orb.local` は OrbStack を動かす **Mac 本体でしか解決されず**、iPhone からは応答せずハングする（remote device からは解決不可の既知挙動）。混同しないこと。

---

## 全体の流れ

```
VS Code (Remote-SSH) ──編集──▶ OrbStack Ubuntu の Markdown（Macの/Users配下を共有）
                                   │  nohup caffeinate mkdocs serve -a 0.0.0.0:8000 &
                                   ▼
              caffeinate が Mac を起こしたまま Ubuntu:8000 で配信
                                   │  0.0.0.0 + expose_ports_to_lan で LAN に露出
                                   ▼
                     Mac は画面オフでもスリープしない（caffeinate 経由）
                                   │
                                   ▼
        iPhone ── http://<ホスト名>.local:8000 (Bonjour) ──▶ 閲覧・全文検索
```

---

## つまずきメモ（自分用）

- **`.orb.local` と `.local` を混同**：スマホから使うのは Bonjour の `<ホスト名>.local:8000`。`.orb.local` は Mac 本体専用で iPhone からは開けない。
- **Mac がスリープすると全部止まる**：OrbStack は Mac 上の VM。**画面オフ ≠ スリープ**。`caffeinate` で対応。
- **`caffeinate` は Ubuntu 内で打ってOK**：OrbStack が macOS コマンドをブリッジしているので、Ubuntu 内の `caffeinate` が実際の Mac のスリープを止める。`caffeinate mkdocs serve ...` のように「起こしておきたいコマンド」を引数に渡すのが定石。
- **`> /dev/null` にすると失敗が見えない**：`[1] 5451` は起動を試みた表示。`curl -sI localhost:8000` と `pmset -g assertions` で確定確認。
- **VS Code を `Cmd + Q` で完全終了するとサーバーが落ちることがある**：普段の編集は VS Code、起動プロセスは `nohup` で切り離しておくと安全。
- **MacBook 蓋閉じで落ちる**：クラムシェルは強制スリープ。電源＋外部ディスプレイ、または `Amphetamine`。

---

## 参考

- OrbStack Docs — Commands（マシン内で `caffeinate` を使い Mac を起こしておける）: https://docs.orbstack.dev/machines/commands
- OrbStack Docs — Linux networking（`0.0.0.0`/`::` で他デバイスから到達可能、`machines.expose_ports_to_lan`）: https://docs.orbstack.dev/machines/network
- OrbStack Issue #1893 — `.orb.local` は remote device から解決できない（`.local`/IP を使う）: https://github.com/orbstack/orbstack/issues/1893
- MkDocs 公式（`mkdocs serve` の `-a` / `--dev-addr`）: https://www.mkdocs.org/
- macOS `man caffeinate` / `man nohup` / `pmset -g assertions` / `scutil`

---

## What I wanted

- Turn my rough notes into Markdown with Claude and keep them in a repo.
- Serve them locally with MkDocs for a clean UI and full-text search.
- Keep the server up **even with the Mac's screen off**.
- Reach the notes **from my iPhone**, anytime.

## Why this setup

- **MkDocs, locally**: notes derived from a prep-school textbook are copyrighted, so they must stay local, not published. Also, the instant save-to-refresh sync is fun, which keeps me going.
- **Rough notes → Claude → Markdown**: rough notes are easy to re-read, and the act of writing them sticks in memory (my own experience). Cleaned-up md is great for search and review.
- **On OrbStack Ubuntu**: a disposable Linux env that doesn't clutter the Mac; VS Code Remote-SSH edits the files inside it directly (the Mac's `/Users/...` is mounted at the same path). Editing and serving in one app.

## Steps

**1. Install MkDocs in the OrbStack Ubuntu machine**
```bash
sudo apt update && sudo apt install -y python3-pip python3-venv
python3 -m venv venv
source venv/bin/activate
pip install mkdocs
```
Use a `venv` so the system Python stays clean. `(venv)` in the prompt = activated. Ref: MkDocs Installation.

**2. Start it in the background, with sleep-prevention baked in (one line)**
```bash
nohup caffeinate mkdocs serve -a 0.0.0.0:8000 > /dev/null 2>&1 &
```
- `mkdocs serve -a 0.0.0.0:8000`: MkDocs defaults to `127.0.0.1:8000` (localhost only). Binding `0.0.0.0` makes OrbStack expose the port to the LAN too (`machines.expose_ports_to_lan`, on by default).
- `caffeinate <command>`: runs the command as a child and keeps the **Mac** awake until it exits. OrbStack **bridges macOS commands into the Linux machine's PATH**, so typing it in Ubuntu still controls the real Mac's sleep — the docs literally say you can run `caffeinate` in a machine to keep the Mac awake. Stop mkdocs and the wakelock releases automatically.
- `nohup ... &`: survive terminal close, run in background.

> [!NOTE]
> **Display off ≠ system sleep.** OrbStack's Ubuntu is a VM on the Mac; if the Mac fully sleeps, the VM stops with it. `nohup` survives a terminal close, not sleep — that's what `caffeinate` is for. But a MacBook with the lid closed (clamshell) force-sleeps even on power; you need power + an external display/input, or an app like Amphetamine.

**3. Confirm it's really up**
```bash
# In Ubuntu: process alive + HTTP 200?
pgrep -f "mkdocs serve"
curl -sI localhost:8000

# On the Mac: is a sleep-prevention assertion held?
pmset -g assertions | grep -i sleep    # PreventUserIdleSystemSleep ... 1 = caffeinate working
```
Stop it with `pkill -f "mkdocs serve"` (the wakelock releases too).

**4. Access from iPhone**

Open **`http://<hostname>.local:8000`** on the phone (this is the form that works for me).
- **Why `.local` resolves**: `.local` is a Bonjour/mDNS name that an iPhone on the same LAN resolves by itself. With MkDocs on `0.0.0.0` and OrbStack exposing the port to the LAN, `<hostname>.local:8000` reaches it.
- **Name over IP**: a `.local` name follows the host even when its DHCP IP changes. For a raw IP instead, `ipconfig getifaddr en0` on the Mac. Find the name with `scutil --get LocalHostName` (+ `.local`).

> [!IMPORTANT]
> **`.local` (Bonjour) and `.orb.local` (OrbStack) are different things.** The phone uses the Bonjour `<hostname>.local`. `<machine>.orb.local` only resolves on the Mac running OrbStack and hangs from remote devices — don't confuse the two.

## The whole flow
```
VS Code (Remote-SSH) ──edit──▶ Markdown in OrbStack Ubuntu (Mac's /Users shared)
                                   │  nohup caffeinate mkdocs serve -a 0.0.0.0:8000 &
                                   ▼
            caffeinate keeps the Mac awake while Ubuntu:8000 serves
                                   │  0.0.0.0 + expose_ports_to_lan → visible on LAN
                                   ▼
                    Mac stays awake with the screen off (via caffeinate)
                                   │
                                   ▼
        iPhone ── http://<hostname>.local:8000 (Bonjour) ──▶ read + full-text search
```

## Trap notes
- Don't confuse `.orb.local` with `.local` — the phone uses Bonjour `<hostname>.local:8000`; `.orb.local` is Mac-only.
- Was serving on 127.0.0.1 — must be `-a 0.0.0.0:8000` to reach it from other devices.
- If the Mac sleeps, everything stops — OrbStack is a VM on the Mac. Screen off ≠ sleep. Use `caffeinate`.
- `caffeinate` works from inside Ubuntu — OrbStack bridges macOS commands, so `caffeinate` in the machine controls the real Mac. Pass the command you want kept alive as its argument.
- `> /dev/null` hides failures — `[1] 5451` only means a job was launched. Verify with `curl -sI localhost:8000` and `pmset -g assertions`.
- `Cmd + Q` on VS Code can kill the server — edit in VS Code, but detach the serving process with `nohup`.
- MacBook dies when the lid closes — clamshell force-sleeps; use power + external display, or Amphetamine.

## References
- OrbStack Docs — Commands (run `caffeinate` in a machine to keep the Mac awake): https://docs.orbstack.dev/machines/commands
- OrbStack Docs — Linux networking: https://docs.orbstack.dev/machines/network
- OrbStack Issue #1893 (`.orb.local` from remote devices): https://github.com/orbstack/orbstack/issues/1893
- MkDocs: https://www.mkdocs.org/
- macOS `man caffeinate` / `man nohup` / `pmset -g assertions` / `scutil`

</details>

<details><summary>基本情報技術者試験対策</summary>

##### 2026/08/31
基本情報技術者受験結果

- 科目A：685
- 科目B：625

##### 2026/08/30

<details><summary>📗FE_A </summary>

`██████░░░░` 68.3%　41/60問 

| 教材 | R7 |

</details>

<details><summary>📗FE_A 判定B-</summary>

`██████░░░░` 65.1%　41/63問 

| 教材 | 過去問道場 |
|---|---|
|テクノロジ|57.9%|
|マネジメント|85.7%|
|ストラテジ|72.2%|

</details>


##### 2026/08/29 

<details><summary>📗FE_A 判定B-</summary>

`███████░░░` 71.7%　43/60問 

| 教材 | 過去問道場 |
|---|---|
|テクノロジ|65.8%|
|マネジメント|100.0%|
|ストラテジ|73.3%|

</details>

<details><summary>📕 FE 科目B ・ 10問</summary>

`████████░░` 80%　8/10問 · 49分

| 教材 | パーフェクトラーニング技術評論社06 / 3_対策問題①_B , 4_対策問題②_B |
|---|---|
| 分野 | アルゴリズム , セキュリティ |
| 最長 | アルゴリズム No.11（16分） |
| 誤答 | アルゴリズム No.11 , 14 |

</details>

##### 2026/08/28

<details><summary>📗FE_A 判定B-</summary>

`███████░░░` 72.1%　44/60問 

| 教材 | 過去問道場 |
|---|---|
|テクノロジ|73.8%|
|マネジメント|66.7%|
|ストラテジ|69.2%|

</details>

##### 2026/08/27

<details><summary>📗FE_A 判定B-</summary>

`██████░░░░` 60.0%　15/25問 

| 教材 | 過去問道場 |
|---|---|
|テクノロジ|55.0%|
|マネジメント|50.0%|
|ストラテジ|100.0%|

</details>

##### 2026/08/26

<details><summary>📗FE_A 判定B-</summary>

`██████░░░░` 70.0%　42/60問 

| 教材 | 過去問道場 |
|---|---|
|テクノロジ|74.4%|
|マネジメント|66.7%|
|ストラテジ|54.5%|

</details>

##### 2026/08/25

<details><summary>📗FE_A 判定B-</summary>

`██████░░░░` 62.9%　39/62問 

| 教材 | 過去問道場 |
|---|---|
|テクノロジ|56.8%|
|マネジメント|57.1%|
|ストラテジ|77.8%|

</details>

##### 2026/08/24

<details><summary>📗FE_A 判定B-</summary>

`██████░░░░` 67.7%　42/62問 

| 教材 | 過去問道場 |
|---|---|
|テクノロジ|63.3%|
|マネジメント|70.0%|
|ストラテジ|72.7%|

</details>

##### 2026/08/23

<details><summary>📕 FE 科目B ・ 13問</summary>

`███████░░░` 69%　9/13問 · 1時間56分

| 教材 | 大原練習問題 / 第3部 代表的なアルゴリズム① , 第4部 データ構造とアルゴリズム② , 第5部 代表的なアルゴリズム② |
|---|---|
| 分野 | 探索（サーチ） , リスト , 木 , ハッシュ法 |
| 最長 | 探索（サーチ） No.43（35分） |
| 誤答 | 探索（サーチ） , リスト No.40 , 46 , 48 , 50 |

</details>

<details><summary>📗FE_A 判定B-</summary>

`██████░░░░` 63.6%　77/121問 

| 教材 | 過去問道場 |
|---|---|
|テクノロジ|58.1%|
|マネジメント|77.8%|
|ストラテジ|76.9% |

</details>

##### 2026/08/16

<details><summary>📕 FE 科目B ・ 19問</summary>

`█████░░░░░` 53%　10/19問 · 2時間30分

| 教材 | 大原練習問題 / 第2部 データ構造とアルゴリズム① |
|---|---|
| 分野 | 配列 |
| 最長 | 配列 No.31（21分） |
| 誤答 | 配列 No.21 , 22 , 23 , 25 , 31 , 33 , 36 , 38 , 39 |

</details>

<details><summary>📗FE_A 判定C-</summary>

`█████░░░░░` 54.2%　13/24問 

| 教材 | 過去問道場 |
|---|---|
|テクノロジ|46.7%|
|マネジメント|100%|
|ストラテジ|62.5% |

</details>

##### 2026/08/15

<details><summary>📗FE_A 判定C+</summary>

`█████░░░░░` 56.3%　45/80問 

| 教材 | 過去問道場 |
|---|---|
|テクノロジ|48.1%|
|マネジメント|66.7%|
|ストラテジ|76.5% |

</details>

##### 2026/08/11

<details><summary>📗FE_A 判定C-</summary>

`█████░░░░░` 52.0%　26/50問 

| 教材 | 過去問道場 |
|---|---|
|テクノロジ|41.9%|
|マネジメント|75.0%|
|ストラテジ|66.7% |

</details>

<details><summary>📕 FE 科目B ・ 16問</summary>

`█████████░` 94%　15/16問 · 1時間19分

| 教材 | 大原練習問題 / 第1部 アルゴリズムの表現方法 |
|---|---|
| 分野 | 疑似言語 |
| 最長 | 疑似言語 No.8（16分） |
| 誤答 | 疑似言語 No.18 |

</details>

##### 2026/08/09

<details><summary>📗FE_A 判定C+</summary>

`█████░░░░░` 55.3%　47/85問 

| 教材 | 過去問道場 |
|---|---|
|テクノロジ|44.6%|
|マネジメント|88.9%|
|ストラテジ|70.0% |

</details>

##### 2026/08/06 · FE 科目B

<details><summary>📕 FE 科目B ・ 6問</summary>

`███████░░░` 67%　4/6問 · 47分

| 教材 | パーフェクトラーニング技術評論社06 / 3_対策問題①_B |
|---|---|
| 分野 | アルゴリズム |
| 最長 | アルゴリズム No.5（16分） |
| 誤答 | アルゴリズム No.5 , 7 |

</details>

##### 2026/08/04 · FE 科目B

<details><summary>📕 FE 科目B ・ 18問</summary>

`█████████░` 89%　16/18問 · 1時間23分

| 教材 | 確認テスト / 2_サンプル問題_B |
|---|---|
| 分野 | アルゴリズム, セキュリティ |
| 最長 | アルゴリズム No.9（7分） |
| 誤答 | アルゴリズム No.16, 17 |

</details>

##### 📅 2026/08/04

<details><summary>FE_B</summary>

📗 基本情報テキスト：パーフェクトラーニング技術評論社06  
✏️ 解いた問題数：18問  
🔢 2_サンプル問題_B  
🎨 カテゴリー：アルゴリズム , セキュリティ  
🕰️ 解答時間合計：-613656:56:09  
⭕️ 正答率：88.89%  
⚠️ 最長解答問題：【アルゴリズム】No.9 ／ 00:07:00  
❌ 間違えた問題：【アルゴリズム , セキュリティ】No.16 , 17

</details>

##### 📅 2026/08/03

<details><summary>FE_B</summary>

📗 基本情報テキスト：パーフェクトラーニング技術評論社06  
✏️ 解いた問題数：2問  
🔢 2_サンプル問題_B  
🎨 カテゴリー：アルゴリズム  
🕰️ 解答時間合計：00:00:52  
⭕️ 正答率：100.00%  
⚠️ 最長解答問題：【アルゴリズム】No.1 ／ 00:00:50  
❌ 間違えた問題：【】No.

</details>

##### 📅 2026/08/02 

<details><summary>FE_A</summary>

- 大原科目A: 57%
  - テクノロジ
    - ユーザーインタフェース 9/12
    - マルチメディア 14/20
    - ネットワーク 38/77

</details>

##### 📅 2026/08/01.   

<details><summary>FE_B</summary>

📗　基本情報テキスト：パーフェクトラーニング技術評論社06.    
✏️　解いた問題数：20問.    
🔢　1_令和5年度_B.   
🎨　カテゴリー：アルゴリズム , セキュリティ.   
🕰️　解答時間合計：02:42:15.    
⭕️　正答率：100.00%.   
⚠️　最長解答問題：【アルゴリズム】No.16　／　00:38:02.   
❌　間違えた問題：【】No.     
Sent from AppSheet.   

</details>

##### 📅 2026/07/14

<details><summary>FE_A_B</summary>

- FE_演習
    - | FE旧午後 H29秋問1(セキュリティ) |  40% | 30分 
    - | trace | R7年　問5 | 理論度数 | 30分 
    - | FE_A | 大原問題集 | ストラテジ |  15問 40%  

</details>

##### 📅 2026/07/13

<details><summary>FE_A_B</summary>

- FE_演習
    - | FE旧午後 H30春問1(セキュリティ) |  80% | 30分 
    - | trace | サンプル2　問5 | 文字の連接確率(バイグラム) | 40分 
    - | FE_A | 大原問題集 | マネジメント |  50問 74%  

</details>

##### 📅 2026/07/09  

<details><summary>FE_A_B</summary>

- FE_演習
    - | FE旧午後 R1秋問1(セキュリティ) |  75% | 20分 
    - | trace | サンプル　問6 | ビット列の反転 | 70分 
    - | FE_A | 過去問道場 |  10問  

</details>

##### 📅 2026/07/08  

<details><summary>FE_A_B</summary>

- FE_演習
    - | FE旧午後 H28春問1(セキュリティ) |  60% | 30分 
    - | trace | 令和5年　問1 | 素数列挙 | 90分 
    - | FE_A | 過去問道場 |  20問  

</details>

##### 📅 2026/07/07  

<details><summary>FE_A_B</summary>

- FE_演習
    - | FE旧午後 H21春問4(セキュリティ) |  50% | 30分 
    - | trace | 令和6年　問2 | 2進数文字列から10進数への変換 | 25分 
    - | FE_A | 過去問道場 |  50問  

</details>

##### 📅 2026/07/06  

<details><summary>FE_A_B</summary>

- FE_演習
    - | FE旧午後 H26秋問1(セキュリティ) | 5/5 (100%) | 50分 
    - | trace | 令和6年　問3 | 隣接行列 | 20分 
    - | FE_A | 過去問道場 |  50問  

</details>


</details>

<details><summary>develop</summary>
2026/07/27
- spring-boot slackbotをAIで学習開発
    - [RoomBooking_slack_bot](https://github.com/wedsiamang/RoomBooking_slack_bot/tree/main)
        -  Slack WF Builder からのフォーム送信データをspring-bootでh2dbのデータと照合し、ルールに添い判定結果をスレッドに返信する申請系bot

</details>

> [!TIP]
> **About AppSheet × webhook × GitHub Actions**  
> AppSheet Automation と GitHub Actions を webhook でつなぐと、リポジトリを自動更新できるようになりました。  
> Connecting AppSheet Automation to GitHub Actions via a webhook lets me update the repo automatically.


<details><summary>AppSheetのボタン押すとリポジトリ学習ログを自動更新する / Auto-updating my study log with one button via webhook</summary>


## やりたかったこと

基本情報技術者の勉強記録を参考書毎に AppSheet で時間計測と正答率について管理していました。
Appsheetで、1日の終わりにボタンを押すと、その日の「解いた問題数・正答率・解答時間・間違えた問題」を集計して、
GitHub の Markdown に草を生やさず追記できるようにしたい。

- AppSheet
- GitHub のリポジトリ
- GitHub Actions
- PAT（Personal Access Token）

---

### オートメーションの変更

AppSheetで今日はここまでというアクションボタンを押すと、今日の日付で解いた問題が
ex:アプリオーナーである自分にメール送信され、それをリポジトリmdファイルに手動で追記していた。
now:webhookでGithubに送り、Actionsでmdファイルを自動更新

Github Actions が起動できるイベントは push / pull_request / schedule などで、
外部の出来事で起動したいときは **`repository_dispatch`** という仕組みを使う。
GitHub の API を叩いて Actions を外から起こすためのもの。

> 「AppSheet ボタン押下で GitHub の API を叩く → Actions が起きる」という流れになる。

AppSheet でCall a webhook設定

```
- HTTP Verb：`POST`
- URL：`https://api.github.com/repos/<ユーザー名>/<リポジトリ>/dispatches`
- Headers：
  - `Authorization`：`Bearer <PAT>`
  - `Accept`：`application/vnd.github+json`
- Body（JSON）：`event_type` と `client_payload` を入れる
```

Json-body例(テキストごとにbotを作ってテンプレートも書き換えるということを今はやっているが)
```
{
  "event_type": "study-log-entry",
  "client_payload": {
    "log": {
"correct": "<<COUNT(SELECT(パーフェクトラーニング技術評論社06[id],AND([1st_date]=today(),[1st_lap]=true)))>>",
      "text": "パーフェクトラーニング技術評論社06",
      "solved": "<<COUNT(SELECT(パーフェクトラーニング技術評論社06[id],AND([1st_date]=today(),ISNOTBLANK([1st_lap]))))>>",
      "chapter": "<<SELECT(パーフェクトラーニング技術評論社06[chapter],[1st_date]=today(),true)>>",
      "category": "<<SELECT(パーフェクトラーニング技術評論社06[category],[1st_date]=today(),true)>>",
      "time_total": "<<SUM(SELECT(パーフェクトラーニング技術評論社06[1st_chapter_time],[1st_date]=today()))>>",
      "rate": "<<IF(COUNT(SELECT(パーフェクトラーニング技術評論社06[id],AND([1st_date]=today(),ISNOTBLANK([1st_lap]))))=0,\"—\",TEXT(COUNT(SELECT(パーフェクトラーニング技術評論社06[id],AND([1st_date]=today(),[1st_lap]=true))) / DECIMAL(COUNT(SELECT(パーフェクトラーニング技術評論社06[id],AND([1st_date]=today(),ISNOTBLANK([1st_lap]))))) * 100))>>",
      "longest_cat": "<<SELECT(パーフェクトラーニング技術評論社06[category],AND([1st_chapter_time]=MAX(SELECT(パーフェクトラーニング技術評論社06[1st_chapter_time],[1st_date]=today())),[1st_date]=today()))>>",
      "longest_no": "<<SELECT(パーフェクトラーニング技術評論社06[no.],AND([1st_chapter_time]=MAX(SELECT(パーフェクトラーニング技術評論社06[1st_chapter_time],[1st_date]=today())),[1st_date]=today()))>>",
      "longest_time": "<<MAX(SELECT(パーフェクトラーニング技術評論社06[1st_chapter_time],[1st_date]=today()))>>",
      "wrong_cat": "<<SELECT(パーフェクトラーニング技術評論社06[category],AND([1st_lap]=false,[1st_date]=today()),true)>>",
      "wrong_no": "<<SELECT(パーフェクトラーニング技術評論社06[no.],AND([1st_lap]=false,[1st_date]=today()))>>"
    }
  }
}
```
> **AppSheetあるある**
> Header の値をそのまま書くと、AppSheet が `application/vnd.github+json` の `/` を「割り算」と解釈してエラーになる。
> AppSheet の設定欄は式として評価されるので、**固定文字列はダブルクォートで囲む**必要があった。
> `"application/vnd.github+json"` のように。

---

## 送るデータの組み立て

AppSheet は数値や文字を項目ごとにデータを送るだけ、
見た目（表やレイアウト）の組み立ては GitHub Actions 側の Python 
デザインのテンプレがリポジトリに残る
0除算は AppSheet 側で `IF(分母=0, "—", 割り算)` とガードした。

---

## 本体：GitHub Actions のワークフロー

`repository_dispatch` を受けて、Python でファイルを更新する。

```yaml
name: study-log-append

on:
  repository_dispatch:
    types: [study-log-entry]

permissions:
  contents: write

jobs:
  append:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: build and append
        run: |
          python3 scripts/add_entry.py --kind fe_b
      - name: commit and push
        run: |
          git add -A
          git commit -m "study log" || { echo "no changes"; exit 0; }
          git push origin HEAD:main
```

> `repository_dispatch` で起動するワークフローは、**YAML がデフォルトブランチ（main）に無いと発火しない**。
> あと dispatch が成功すると返ってくるのは **204 No Content**（本文が空）。
> 「反応が無い＝失敗？」と一瞬焦ったが、空が正解だった。
> なお草については別記事で書いたが、コミットの author を bot にしておけば増えない。

---

## `runs-on` と `uses` って何

ワークフロー**呪文の2行の意味**
`runs-on: ubuntu-latest` と `uses: actions/checkout@v4`。

### `runs-on`：ジョブを「どのマシンで動かすか」

`runs-on` は、そのジョブをどの実行環境（ランナー）で走らせるか

`ubuntu-latest` は、**GitHub が用意してくれる使い捨ての Linux 仮想マシン**を使う、という意味。
GitHub 側が管理してくれる（マネージドな）環境で、ジョブが終わると消える。
毎回まっさらな Ubuntu が立ち上がって、そこで自分の処理が動くイメージ。

大事だったのは、**Ubuntu になるのは自動じゃなくて、自分でそう書いたから**という点。

- `windows-latest` と書けば Windows で動く
- `macos-latest` なら Mac
- 自分のサーバーで動かす **self-hosted runner** も指定できる

> つまり「なぜ ubuntu なのか」の答えは「YAML にそう書いたから」だった。
> マネージドの Linux を使うか、Windows/Mac を使うか、自前マシンを使うか、を選ぶ場所。
> 「latest」は最新の用意された Ubuntu バージョンを使う、の意味。

### `uses`：他人が作った部品（アクション）を呼ぶ

`uses: actions/checkout@v4` の方は、**既製の部品を呼び出す命令**だった。

Actions では、よく使う処理が「アクション」という再利用可能な部品として公開されている。
`uses` はそれを「使う」宣言。

`actions/checkout@v4` を分解する

- `actions/checkout` … リポジトリのコードをランナーに持ってくる公式アクション
- `@v4` … そのバージョン（タグ）

このアクションが無いと、まっさらな Ubuntu にはリポジトリのファイルが無いので、
`python3 scripts/add_entry.py` を実行しようとしてもスクリプトが見つからない。
**「マシンを用意（runs-on）→ コードを持ってくる（uses: checkout）→ 自分の処理を走らせる（run）」**
という順番と分かり腑に落ちた。

> `@v4` のバージョン指定も大事で、
> `@main` みたいに動くブランチを指すと、その先が更新されると挙動が変わるらしい。
> 多くの人が固定タグ（`@v4`）で参照しているらしい。

---

## 全体の流れ

```
AppSheet のアクションボタンで発火
   │  Call a webhook（POST）
   ▼
GitHub API  /repos/…/dispatches   ← 認証は PAT（ここで 401/403/404 の世界）
   │  repository_dispatch イベント
   ▼
GitHub Actions（main の YAML が受ける）
   │  runs-on: ubuntu-latest でマシンを用意
   │  uses: checkout でコードを取得
   │  Python で Markdown を組み立てて追記
   ▼
bot 名義でコミット & push
```

---

## つまずきメモ（自分用）

- **401 Bad credentials**：PAT が空だった / 二重に貼っていた。`echo "${#PAT}"` で文字数を見ると気づける。fine-grained PAT は `github_pat_` で始まって90文字前後。
- **Header の `/` がエラー**：AppSheet の Header は式評価される。値をダブルクォートで囲む。
- **204 が返る**：成功。空レスポンスが正常。
- **YAML がデフォルトブランチに無いと起動しない**：`repository_dispatch` の仕様。
- **`runs-on` は環境の選択**：ubuntu は自動じゃなく指定。Windows/Mac/self-hosted も選べる。
- **`uses` は既製アクションの呼び出し**：`checkout` が無いとコードが手元に来ない。`@v4` はバージョン固定。
- **push が rejected（non-fast-forward）**：bot が自動 push した後、手元が古くなると起きる。`git pull` してから push すれば解ける。
- **フォルダを2箇所に clone していた**：同名フォルダが2つあり「直したのに反映されない」を繰り返した。clone は1箇所に。作業前に `pwd` を見る癖。

---

# English version

## What I wanted

I'd been tracking my exam study (time spent and accuracy, per textbook) in AppSheet.
At the end of the day I press an action button, and I wanted that day's stats
— questions solved, accuracy, time, and mistakes — appended to a Markdown file on GitHub,
**without growing grass** (the green squares on my contribution graph).

- AppSheet
- a GitHub repo
- GitHub Actions
- a PAT (Personal Access Token)

---

### Changing the automation

Before, pressing the "done for today" action button in AppSheet emailed that day's solved
problems to me (the app owner), and I appended them to the repo's md file by hand.
Now, it sends them to GitHub via a webhook, and Actions updates the md file automatically.

The events that can start GitHub Actions are push / pull_request / schedule, etc.
To start it from something external, you use **`repository_dispatch`** —
it hits the GitHub API to wake Actions up from outside.

> So the flow is: "AppSheet button press hits the GitHub API → Actions fires."

AppSheet "Call a webhook" settings:

```
- HTTP Verb: POST
- URL: https://api.github.com/repos/<user>/<repo>/dispatches
- Headers:
  - Authorization: Bearer <PAT>
  - Accept: application/vnd.github+json
- Body (JSON): with event_type and client_payload
```

(The JSON body is the one shown in the Japanese section above. Right now I make a separate
bot and rewrite the template per textbook.)

> **A classic AppSheet gotcha.**
> If you type the header value plainly, AppSheet reads the `/` in `application/vnd.github+json`
> as division and errors out. The fields are evaluated as expressions, so you must
> **wrap literal strings in double quotes**: `"application/vnd.github+json"`.

---

## Building the payload

AppSheet just sends the numbers and text field by field;
the layout (the table) is assembled by Python inside GitHub Actions,
so the design template lives in the repo.
For divide-by-zero I guarded it on the AppSheet side with `IF(denominator=0, "—", division)`.

---

## The core: the Actions workflow

It receives `repository_dispatch` and updates the file with Python.
(The YAML is the one shown in the Japanese section above.)

> A workflow triggered by `repository_dispatch` **won't fire unless the YAML is on the default branch (main)**.
> Also, a successful dispatch returns **204 No Content** (empty body).
> "No response = failure?" I panicked for a second, but empty is correct.
> (I wrote about the grass part elsewhere; making the commit author a bot keeps it from growing.)

---

## What are `runs-on` and `uses`?

The meaning of the **two "spell" lines** in the workflow:
`runs-on: ubuntu-latest` and `uses: actions/checkout@v4`.

### `runs-on`: which machine the job runs on

`runs-on` picks **which runner (execution environment)** the job runs on.

`ubuntu-latest` means **use a disposable Linux VM that GitHub provides** —
a managed environment GitHub spins up and throws away when the job ends.
A fresh Ubuntu boots each time, and my steps run there.

The key point: **it's Ubuntu because I wrote it, not automatically.**

- `windows-latest` runs on Windows
- `macos-latest` on Mac
- a **self-hosted runner** lets you use your own server

> So "why Ubuntu?" answers to "because the YAML says so."
> It's where you choose managed Linux vs Windows/Mac vs your own machine.
> "latest" means the newest provided Ubuntu version.

### `uses`: calling a ready-made part (an action)

`uses: actions/checkout@v4` **calls a ready-made part**.

In Actions, common tasks are published as reusable "actions." `uses` declares you use one.

- `actions/checkout` … the official action that brings your repo's code onto the runner
- `@v4` … its version (tag)

Without it, the fresh Ubuntu has none of my files, so `python3 scripts/add_entry.py`
can't find the script. The order finally clicked:
**provision a machine (`runs-on`) → fetch the code (`uses: checkout`) → run my steps (`run`)**.

> The `@v4` pin matters too. Pointing at a moving branch like `@main` can change behavior
> when it updates, so most people reference a fixed tag (`@v4`).

---

## The whole flow

```
AppSheet action button fires
   │  Call a webhook (POST)
   ▼
GitHub API  /repos/…/dispatches   ← auth is the PAT (the 401/403/404 world)
   │  repository_dispatch event
   ▼
GitHub Actions (the YAML on main receives it)
   │  runs-on: ubuntu-latest provisions a machine
   │  uses: checkout fetches the code
   │  Python builds the Markdown and appends
   ▼
commit & push as bot
```

---

## Trap notes (for future me)

- **401 Bad credentials**: the PAT was empty / pasted twice. `echo "${#PAT}"` reveals it. A fine-grained PAT starts with `github_pat_` and is ~90 chars.
- **`/` in header errors**: AppSheet headers are evaluated as expressions. Wrap values in double quotes.
- **204 returned**: success. Empty response is normal.
- **Won't fire unless YAML is on the default branch**: `repository_dispatch` spec.
- **`runs-on` is an environment choice**: Ubuntu isn't automatic; you can pick Windows/Mac/self-hosted.
- **`uses` calls a ready-made action**: without `checkout`, your code isn't on the runner. `@v4` pins the version.
- **push rejected (non-fast-forward)**: after the bot auto-pushes, your local falls behind. `git pull` then push.
- **Cloned into two folders**: same-named folder in two places → "I fixed it but nothing changed," repeatedly. Keep one clone. Check `pwd` before working.

</details>


> [!TIP]
> **About Contribution graph**.  
> ローカルからGithub未登録メールアドレスの user でコミットするとそのリポジトリには草が生えないことを知りました。  
> Committing locally with an unregistered email address will keep your work off the
> contribution graph (no green squares / grass).

<details><summary>リポジトリの雑草除去作業メモ / Removing grass from a Markdown-only repo</summary>

 学習ログを日々 md で更新するだけで GitHub の草（contribution graph）が増えるのが嫌なので、
 ブランチを変えるなど試したがうまくいかなかった。
 過去に生えた草も消して、リポジトリを main 一本に統一した作業記録。

### 0. 前提

すでにローカルに clone 済みであること。無ければ clone する。

```bash
git clone https://github.com/wedsiamang/study_log.git
cd study_log
```

### 1. このリポジトリだけ未登録メールに設定

```bash
git config user.email "studylog@local.invalid"
git config user.name  "studylog"
git config user.email   # => studylog@local.invalid を確認
```

`--global` は付けない。付けると草を残したい他リポジトリまで無効化される。
リポジトリローカル設定は `.git/config` に保存され、このリポジトリ内でのみ有効。
`.invalid` は実在しないよう予約された TLD なので、登録済みメールと衝突する事故が起きない。

### 2.（一度きり）散らばったブランチを main に統一

ブランチにしか無いデータが無いか確認する。

```bash
git fetch --all --prune
git branch -a
git log --oneline main..origin/studyLogs   # main に無い＝救出候補
```

ブランチにしか無いファイルを main へ取り込む（今回は trace.md が1件多かった）。

```bash
git checkout origin/studyLogs -- trace.md   # "--" の後にスペース。file だけ差し替え
git add trace.md
git commit -m "recover: merge trace into main"
git show main:trace.md | grep -c '<summary>'   # 件数が揃ったか確認
```

### 3. 履歴を書き換える前にバックアップ

```bash
cd ~
cp -r study_log study_log_backup_20260802
cd ~/study_log
```

`cp -r` = copy recursively（フォルダごと複製）。`cd` と打ち間違えないこと。

### 4. 過去の草を消す：全履歴のメールを書き換え

```bash
brew install git-filter-repo   # 未インストールなら

git filter-repo --email-callback 'return b"studylog@local.invalid"'
```

全コミットの author/committer メールが未登録アドレスに置き換わり、集計から外れる。
**必ず1行で、開き `'` と閉じ `'` をペアで**打つ（閉じ忘れると `quote>` で待ち状態になる）。
コールバックに**登録メールを入れない**こと。入れると逆に全部が自分の草に塗り替わる。

### 5. remote を付け直して force-push

filter-repo は安全のため origin を外す。付け直してから main を上書きする。

```bash
git remote -v
git remote add origin https://github.com/wedsiamang/study_log.git   # origin が消えていたら
git push origin main --force
```

force-push は取り消せない上書き。他端末に clone があれば、それは clone し直しになる。
反映（草が消える）は最大24時間。

### 6. 不要ブランチを削除

```bash
git push origin --delete studyLogs
git push origin --delete test
```

### 7. 今後の更新フロー

Web エディタは使わず、ローカルで編集 → commit → push。

```bash
code .                              # VS Code で開く
# study_log.md / trace.md を編集して保存 (Cmd+S)
git add study_log.md trace.md
git commit -m "log: 2026/08/02"
git push
git log -1 --format='%an <%ae>'     # studylog <studylog@local.invalid> を確認
```

author が `studylog@local.invalid` になっていれば、そのコミットは草に載らない。

### メモ

- progress.md を自動更新する Actions は bot（actions-user）名義なので、元々あなたの草には無関係。そのまま動かしてよい。
- 「今後だけ草を止めたい／過去の緑は残したい」場合は、手順4〜5（filter-repo と force-push）を省略し、手順1と7だけ行う。

### 参考

- GitHub Docs — *Profile contributions reference* / *Troubleshooting missing contributions*（草の判定条件：default ブランチ＋メール紐づけ）
- GitHub Docs — *Viewing a project's contributors*（非デフォルトブランチ・未紐づけメールは集計外）
- RFC 2606（`.invalid` は予約 TLD で実在しない）
- `git filter-repo` 公式ドキュメント（履歴書き換え）

---

 I didn't want my contribution graph filling up just from updating a Markdown study log
 every day. I tried things like switching branches, but they didn't work out.
 This is a record of erasing the grass that had already grown and consolidating the
 repo onto a single `main` branch.

### 0. Prerequisite

The repo is already cloned locally. If not, clone it first.

```bash
git clone https://github.com/wedsiamang/study_log.git
cd study_log
```

### 1. Set an unregistered email (repo-local only)

```bash
git config user.email "studylog@local.invalid"
git config user.name  "studylog"
git config user.email   # => verify it shows studylog@local.invalid
```

Do **not** use `--global`, or you'll also kill the grass on repos you *want* green.
Repo-local config is saved in `.git/config` and applies only inside this repo.
`.invalid` is a reserved, never-real TLD, so it can never collide with a registered address.

### 2. One-time: consolidate stray branches into main

Check whether any data exists *only* on a side branch.

```bash
git fetch --all --prune
git branch -a
git log --oneline main..origin/studyLogs   # commits not on main = candidates to recover
```

Pull the branch-only file into main (here `trace.md` had one extra entry).

```bash
git checkout origin/studyLogs -- trace.md   # space after "--"; swaps only that file
git add trace.md
git commit -m "recover: merge trace into main"
git show main:trace.md | grep -c '<summary>'   # confirm the count matches
```

### 3. Back up before rewriting history

```bash
cd ~
cp -r study_log study_log_backup_20260802
cd ~/study_log
```

`cp -r` copies the folder recursively. Don't type `cd` by mistake.

### 4. Erase past grass: rewrite all commit emails

```bash
brew install git-filter-repo   # if not installed

git filter-repo --email-callback 'return b"studylog@local.invalid"'
```

Every commit's author/committer email is replaced with the unregistered one, dropping it
from the graph. Type it **on one line with matching quotes** (a missing closing `'` leaves
you stuck at `quote>`). **Never** put a *registered* email in the callback, or you'd repaint
the entire history as your own grass.

### 5. Re-add remote and force-push

filter-repo removes `origin` for safety. Re-add it, then overwrite `main`.

```bash
git remote -v
git remote add origin https://github.com/wedsiamang/study_log.git   # if origin is gone
git push origin main --force
```

Force-push is an irreversible overwrite. Any other clone must be re-cloned.
The graph can take up to 24 hours to update.

### 6. Delete unused branches

```bash
git push origin --delete studyLogs
git push origin --delete test
```

### 7. Daily workflow from now on

Stop using the web editor. Edit locally, then commit and push.

```bash
code .                              # open in VS Code
# edit and save study_log.md / trace.md (Cmd+S)
git add study_log.md trace.md
git commit -m "log: 2026/08/02"
git push
git log -1 --format='%an <%ae>'     # verify studylog <studylog@local.invalid>
```

If the author shows `studylog@local.invalid`, that commit won't appear on your graph.

### Notes

- The Action that updates `progress.md` commits as a bot (`actions-user`), so it never counted toward your grass. Leave it running.
- To stop future grass but keep past green, skip steps 4–5 (filter-repo and force-push) and do only steps 1 and 7.

### References

- GitHub Docs — *Profile contributions reference* / *Troubleshooting missing contributions* (criteria: default branch + linked email)
- GitHub Docs — *Viewing a project's contributors* (non-default branches / unlinked emails are excluded)
- RFC 2606 (`.invalid` is a reserved, non-existent TLD)
- `git filter-repo` official docs (history rewriting)

</details>



