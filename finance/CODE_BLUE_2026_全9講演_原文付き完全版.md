# CODE BLUE 2026｜11月18日 聴講9講演・元資料統合ノート

> **資料の位置付け**：本書は、2026年11月18日に聴講した9講演について、提出された**講演スライド写真184枚、自動文字起こし9本、過去に作成した各講演要約**をもとに、発表資料へ再利用できるよう詳細に整理した記録である。9講演を1つの研究課題にまとめる意図はない。
>
> **重要な注意**：講演中の数値・事例・組織名は原則として「講演者が説明した内容」であり、本書で独立に検証したものではない。写真で明確に確認できる数値を優先し、音声自動文字起こしが崩れている箇所は推測で補わない。**確定的な観測結果／可能な影響／講演者の推測／本書作成者の考察**を区別する。CVEや帰属、製品仕様等についても最新の外部検証は行っていない。

## 目次

1. [09:50｜Windowsカーネルのクロスコンポーネント脆弱性](#lecture-1)
2. [10:40｜GitHub上のPoC公開・販売・悪性化・流通分析](#lecture-2)
3. [11:30｜Operation ShadowCommit](#lecture-3)
4. [13:20｜GPUネオクラウドのテナント分離](#lecture-4)
5. [14:20｜ManageEngine・ValleyRAT・AtlasRAT](#lecture-5)
6. [15:00｜AIエージェントの実行ログとガードレール](#lecture-6)
7. [15:53｜フィジカルサイバーアタック](#lecture-7)
8. [16:40｜戦時下のキーウとLoRaWAN](#lecture-8)
9. [17:30｜ウクライナ国家サイバー防衛](#lecture-9)
10. [横断比較・実験手法一覧](#comparison)
11. [資料一覧と写真・文字起こしの対応](#sources)

---

<a id="lecture-1"></a>
# 1. 09:50｜Windowsカーネルのクロスコンポーネント脆弱性

**テーマ**：WindowsのAFD（Ancillary Function Driver）と、下位のトランスポートドライバ、ファイルシステム、名前解決・マウント等のカーネル機能を組み合わせ、単体解析では見つけにくい脆弱性を探す研究。

**一次資料**：写真 `1329.jpg`〜`1379.jpg`（欠番1339）、自動文字起こし `11月18日（9:50）`、別途音声 `11月18日（9-50）.m4a`。重要写真：[AFDの構造](images/1334.jpg)、[攻撃面](images/1353.jpg)、[ケース1](images/1358.jpg)、[CVE-2026-25176](images/1373.jpg)、[CVE-2026-42911](images/1376.jpg)、[結論](images/1379.jpg)。

## 1.1 背景・問い

- Windowsの既知の高頻度攻撃面としてWin32k、Common Log File System、Cloud Files Filter等が研究されてきた。一方、個別コンポーネントが十分研究されても、**別コンポーネントと結合したときの境界条件**は見落とされやすい。
- AFDはユーザーアプリケーションのネットワークAPIとカーネル側の通信処理を結ぶドライバである。ソケット作成、バインド、接続などの操作が、AFD内部の処理を介して下位デバイスに伝わる。
- 問い：**上位ドライバが受け付ける操作・状態と、下位ドライバが期待する検証条件を組み合わせたとき、想定外のアクセスやオブジェクト操作が生じないか。**

## 1.2 主な技術要素

| 要素 | 講演での役割 |
|---|---|
| `AFD.sys` | Windowsのソケット通信を実装するカーネルドライバ。ユーザーモードからの要求を受け取り下位ドライバと連携。 |
| ソケットの作成・バインド・接続 | AFDの内部状態や下位への処理経路を変化させる操作。 |
| IOCTL / `NtDeviceIoControlFile` | AFDなどのドライバに制御要求を送る入口。 |
| `IoCreateFile`、ハンドル・FileObject | 上位から下位デバイスを開く経路。アクセス権やユーザーモード／カーネルモードの扱いに注意。 |
| Transport composition / transport gadgets | 下位ドライバへの転送・呼び出しを組み合わせ、弱い検証処理を攻撃経路として活用する考え方。 |
| NTFS・Mount Manager・シンボリックリンク・LPAC | 研究中に組み合わせ対象となったWindowsの周辺機能・隔離境界。 |

## 1.3 調査対象・方法（実験方法）

1. **AFDの構造を復元**：ソケット作成・バインド・接続に関わる内部オブジェクト、状態、IOCTLハンドラ、トランスポートドライバへのディスパッチ経路を調査する（写真1331〜1350）。
2. **下位コンポーネントの検証を比較**：通常の上位APIを介した入力と、AFD経由で下位へ届けられる入力の違い、型・サイズ・権限・状態の検証不足を調べる（写真1351〜1354）。
3. **処理経路を合成**：通常なら別の用途で用いられる下位ドライバやファイルオブジェクトをAFDのトランスポート経路として扱わせ、意図しない操作につながるか検証する（写真1355〜1359）。
4. **状態遷移とハンドル権限を確認**：作成後の状態、アクセス検査、参照先オブジェクト、シンボリックリンクとマウント機能の組み合わせを検証する（写真1360〜1378）。
5. **脆弱性の成立条件を具体化**：再現した異常なファイルアクセスや特権境界の問題を、個別のCVEと処理図で説明する。

## 1.4 講演で示された結果・実例

- 下位ドライバに上位から渡されるパラメータを**既に検証済みとして信頼している**部分があり、組み合わせると入力長や参照先の前提が崩れる場面を指摘した。
- ソケット作成・接続と低レイヤーデバイスを結び付け、通常の権限・オブジェクト制御を通さない状態が生じることを図示した。
- 写真に確認できる具体的な脆弱性例：**CVE-2025-55230**（写真1358）、**CVE-2026-25176**（写真1373、「Arbitrary File Creation」と説明）、**CVE-2026-42911**（写真1376、「Race to UAF」と説明）。これらのCVE番号・説明は講演スライド上の表示であり、最新の公開CVEデータベースとは未照合。
- NTFSに対する不適切なファイル操作、Mount Managerとの連携、シンボリックリンク、LPAC隔離に関する実例も扱った（写真1359〜1378）。
- 主な結論（写真1379）：**Cross-layer composition reveals a larger attack surface**、**Over-trusting upstream inputs creates fragile assumptions**、**More transport and device compositions remain unexplored**。

## 1.5 解釈・限界

- 「単体では安全な部品」の欠陥ではなく、**上位と下位が相手の入力検証を前提にすること**で脆弱性が生じるという示唆。
- 自動文字起こしの技術用語が非常に不安定なため、正確なAPI引数、メモリレイアウト、PoC手順、個々のCVEの発見件数などは本書で確定しない。
- 業務Web APIのSAST/DASTへ直ちに移植できる手法ではない。一般化できるのは「境界条件・状態遷移・権限の合成」という研究の着眼点。

---

<a id="lecture-2"></a>
# 2. 10:40｜GitHub上のPoC公開・販売・悪性化・流通分析（LAC）

**テーマ**：公開脆弱性に関するPoC（Proof of Concept）の増加、販売誘導、悪性化、再投稿、後続ペイロードについて、GitHub等を長期間観測して分析。

**一次資料**：写真 `1380.jpg`〜`1403.jpg`、文字起こし `11月18日（10:40）`。重要写真：[PoC件数推移](images/1383.jpg)、[非再現PoC](images/1385.jpg)、[有料PoC公開系列](images/1390.jpg)、[ChocoPoC攻撃経路](images/1394.jpg)、[コード類似・再投稿](images/1396.jpg)、[URL精査](images/1397.jpg)、[解析手順](images/1401.jpg)、[まとめ](images/1402.jpg)。

## 2.1 問題意識

- CVEが公開されると、その脆弱性を再現するためのコードや手順がGitHubに出現する。公開件数が増える一方、**本当に再現可能なコードか、販売ページへの誘導か、悪性コードが混入していないか**の判別が難しい。
- 正常なPoCは脆弱性を確認するためのコードであり、**悪性PoCはPoCを取得・導入・実行する研究者や開発者を攻撃する**。
- 有料PoCは販売形態の分類であり、**有料＝悪性ではない**。非再現PoCにも、未完成・販売誘導・動作しないもの・悪性コードなど別々の状態が混在する。

## 2.2 データ・対象

- GitHubに公開されたPoCリポジトリ／コード、関連CVE、NVD公表時刻、販売宣伝や短縮URL、外部スクリプトURL、ソースコード差分、リポジトリの公開・更新履歴等。
- 2022〜2026年の四半期別比較と、2025〜2026年の変化を重点的に扱った。ただし、収集クエリや対象抽出の完全な仕様・全数母集団は講演写真からは再現できない。
- 2026年第3四半期の観測数は**公開PoC計7,484件**、PoCが存在する個別CVEは**5,530件**とスライドに表示されている（写真1383）。

## 2.3 分析手法（実験方法）

1. **時系列集計**：CVEとPoCの件数を四半期別に計数。AI時代以前と2025〜2026年を比較し、急増、CWE別の偏りを調べる（1381〜1388）。
2. **PoCの再現可能性分類**：正常に動くPoCと、未完成・販売誘導・悪性・動作しない等の「非再現／fake」系を区別（1385）。
3. **販売・公開時刻の対応付け**：NVD公開、PoC販売宣伝、一般公開PoC、再投稿らしいリポジトリの出現を時系列で並べる（1390〜1393）。
4. **悪性の依存関係・実行経路の解析**：`requirements.txt`等の依存指定、インストール処理、外部スクリプトの取得、後続ペイロードを追跡（1394〜1395、1398〜1399）。
5. **類似コード・再投稿の検出**：完全一致だけでなくコード差分と近似一致を使い、READMEや著作権行を少し変えたリポジトリをグループ化。公開・更新時刻と照合する（1396）。
6. **URLの段階的な精査**：スクリプトURLの出現箇所を抽出、拡張子・用途などで候補を絞り、VirusTotalなどを補助的に参照し、取得先の実際のコードを検査（1397）。
7. **検出指標のレベル分け**：`MALICIOUS`／`SUSPICIOUS`／`INFO`の3段階で、確認済みの悪性依存、実行挙動、未解決URL、情報のみの指標を分ける。可能な限り実行せず静的・オフラインに検査し、必要な検証のみ隔離環境で行う（1400〜1401）。

## 2.4 数値結果

| 指標 | 講演発表値 | 注意点 |
|---|---:|---|
| 2026 Q3 観測公開PoC | **7,484件** | 当該四半期・収集データ内の件数。 |
| 2026 Q3 公開PoCを持つ個別CVE | **5,530件** | PoC件数とCVE件数は異なる。 |
| 2026 Q3 非再現・要注意PoC | **2,391件／31.9%** | 「悪性率31.9%」ではない。正常／再現側の棒は5,093件。 |
| 2025 Q4 → 2026 Q3 のPoC件数変化 | **+168%** | スライドで比較した期間。 |
| 同期間のPoC付きCVE数変化 | **+326%** | スライドで比較した期間。 |
| スクリプトURLの出現箇所 | **6,727件** | URLのユニーク数ではなく出現箇所。 |
| フィルタ後の候補 | **48 URL** | すべて悪性を意味しない。 |
| 内容を精査 | **46 URL** | フィルタ・VirusTotal・コードレビューを併用。 |

### 46 URLの内容分類（写真1397）

- 正規ツール **16**、追加レビューが必要 **9**、JavaScriptライブラリ **8**、デュアルユースのツール **7**、優先度高いレビュー対象 **3**、無効URL **2**、Webシェル挙動を確認したコード **1**。合計46。
- **VirusTotalのヒットや見慣れないURLだけでは悪性を断定できない**。公式ツール・二重用途ツール・未解決先も含まれた。

## 2.5 ChocoPoCのケーススタディ

- 注目度の高いCVEを題材としてGitHubにPoCが提示され、脆弱性を調査する人が入手・実行する行動を逆手に取る。
- 悪性の依存パッケージを`requirements.txt`等から導入させ、**脆弱性の再現作業の前段階で研究者側の環境を侵害し得る**ことを説明した（写真1394）。
- 2025年11月頃から2026年6月にかけて、対象とするCVEを変えながら活動が継続した事例。講演スライドでは一連の観測期間を**218日**と表示し、2026年7月1日時点の関連活動にも言及（写真1395）。
- 悪性PoCを元に、READMEやライセンス行のみを変更して掲載した類似リポジトリ群を検出。特定の比較集合で**再投稿に類似する割合58.3%**と表示したが、全GitHub PoCでの割合ではない（写真1396）。
- 講演では一見正常なPoCに短い悪性コードを挿入し、別スクリプトやELFを取得する段階的な攻撃経路も紹介した（1398〜1399）。

## 2.6 有料PoCの観測・不確実性

- 典型的な事例では、NVD公開後**0〜19日程度で販売宣伝**が現れ、その後**0.5〜30日程度で公開PoC**が出現する系列を観測（写真1390）。
- 販売宣伝から**0.3〜744日後**に再投稿らしいリポジトリが観測された例があるが、**購入者が有料コードを再投稿したことは証明されていない**。販売と再投稿の因果関係や投稿者の同一性は未検証。
- 短縮URLや販売者アカウントの変化を監視し、販売誘導の形態が変化している点も扱った（1392〜1393）。

## 2.7 結論と限界

- 結論：PoCは単一ファイルの見た目だけでは評価できない。**依存パッケージ、後続取得コード、コードの近似一致、公開時系列を併せて評価**することが必要。
- 解析で得られる「悪性」「不審」「情報」は証拠レベルを分けるべき。GitHub上の活発なPoC流通は対応優先順位を検討する材料になるが、件数だけで実際の悪用確率を証明するものではない。
- 自部門のPoC利用を前提とする提案は本書では行わない。研究手法として、長期観測・コード類似度・依存関係・時系列の複合分析を参照する。

---

<a id="lecture-3"></a>
# 3. 11:30｜Operation ShadowCommit：GitHubを利用した長期サイバー攻撃の追跡

**テーマ**：暗号資産関連の利用者を標的にした長期攻撃で、GitHubを正規サービスとして利用しながら指令・情報の受け渡しやマルウェア取得に悪用する仕組みを追跡。

**一次資料**：写真 `1404.jpg`〜`1420.jpg`、文字起こし `11月18日（11:30）`。代表写真：[攻撃全体像](images/1404.jpg)、[コマンド受け渡しの流れ](images/1409.jpg)、[LNK生成](images/1410.jpg)、[活動時系列](images/1416.jpg)、[最近の誘導手法](images/1419.jpg)。

## 3.1 背景・目的

- 攻撃側は暗号資産の保有者、トレーダー、インフルエンサー、コミュニティ関係者などに接触し、最終的にはウォレット情報や認証情報を取得し、暗号資産の窃取につなげることを狙う。
- GitHubは開発者が日常的に利用する正規サービスであり、**悪性通信が通常の開発トラフィックに紛れやすい**。リポジトリの作成・更新・削除と履歴が、C2（Command and Control）やデータ受け渡しに利用される可能性を調査。
- 講演は活動を北朝鮮系と関連付けて説明したが、以下では**講演者による帰属評価**として扱い、本書で独立に断定しない。

## 3.2 調査対象・収集情報

- フィッシングメール・メッセージ、暗号資産関連の偽装ドキュメント、Windowsショートカット（LNK）を含む検体。
- GitHubリポジトリ、作成・削除時刻、コミットやファイル内容の変化、APIによるチェックイン、被害端末の情報送信先。
- マルウェアのPowerShell処理、キーロガー、RAT、ブラウザ情報やクッキー情報の取得、遠隔デスクトップの利用痕跡。
- 活動時刻・運用リズム・複数担当者の同時操作を示す痕跡。期間として2024〜2026年の長期継続を説明した。

## 3.3 調査手順（実験・分析方法）

1. **入口の攻撃を復元**：暗号資産関係者への接触、メッセージ、LNK型ファイルの誘導と実行後の挙動を追う（1404〜1405）。
2. **LNK検体の解析**：正規の書類に見せかけたショートカット内のスクリプトや、生成器・ビルダーらしい仕組みを確認（1410）。
3. **GitHub C2の観測**：マルウェアがGitHubから命令を取得し、ファイル内容や更新・削除によって端末ごとの指示が変わる仕組みを解析（1406〜1409、1411〜1413）。
4. **時系列の再構成**：リポジトリ活動、感染端末のチェックイン、命令やペイロードの更新、複数アカウント・作成時刻を照合（1415〜1416）。
5. **別の攻撃活動との突合**：フィッシング手口、言語、活動時間帯、運用パターン、関連する感染・認証情報窃取を相互に検討（1417〜1420）。

## 3.4 攻撃経路として示された構造

`標的選定 → フィッシング／LNK誘導 → スクリプト実行 → GitHub上の指令・ペイロード取得 → 被害端末のチェックイン／情報送信 → 遠隔操作・認証情報窃取 → 暗号資産関連の被害`

- GitHubの特定ファイルを**端末ごとのC2メッセージ置場**として運用し、時間帯や端末状態に応じて内容を切り替える手法が紹介された。
- GitHub APIや私有リポジトリ、トークンを利用するため、単にドメインがGitHubであることを理由に正常と判断できない。
- マルウェアを配布する正規プラットフォーム／クラウドを切り替えるなど、インフラの変更への対応も報告。

## 3.5 主な結果・観測

- 一連の活動が**長期間にわたり継続**し、リポジトリの更新・削除を含む運用痕跡が追跡できた。講演者は2026年10月時点までの継続を説明。
- フィッシングからC2まで複数段階の操作が観測され、暗号資産関連の人物やコミュニティを狙うことが明らかになった。
- 活動時間帯・アカウント・操作の重なりから**複数人による運用**を示唆する分析が提示された。ただし個人の特定・活動国の確定は別問題。
- デスクトップ操作、ブラウザ認証情報やクッキーの持ち出し、KYC（本人確認）に関連する偽装・悪用といった後続行動が紹介された。
- North Koreaとの関連は講演者の分析に基づく評価であり、第三者による帰属検証結果を本書に含まない。

## 3.6 技術的知見・留意点

- **正規クラウドサービスをC2として転用する**と、URLやホスト名だけの検知には限界がある。API呼び出し、異常なファイル更新、トークンの使い方、実際のプロセス挙動と結び付ける必要がある。
- リポジトリや投稿の削除があっても、取得済みの履歴や外部の観測データを組み合わせることで活動を再構成できることを示した。
- 文字起こしの数値・固有名詞には大きな欠損があるため、被害者数、国別比率、アカウント数等の曖昧な数字は確定値として記載しない。

---

<a id="lecture-4"></a>
# 4. 13:20｜GPUネオクラウドのテナント分離・管理基盤・高速通信・共有ストレージ

**テーマ**：GPUサーバーがベアメタルで利用者専有でも、管理プレーン、InfiniBandの通信ファブリック、共有WEKAストレージでテナント分離が破れることを、外部調査と正規レンタル環境での内部検証から示す。

**一次資料**：写真 `1421.jpg`〜`1438.jpg`、文字起こし `11月18日（13:20）`。代表写真：[GPUサーバー構成](images/1426.jpg)、[外部GPU監視](images/1427.jpg)、[公開BMC](images/1429.jpg)、[KCS](images/1431.jpg)、[14管理サブネット](images/1432.jpg)、[P_Key](images/1435.jpg)、[WEKA構成](images/1436.jpg)、[3つの分離不備](images/1437.jpg)。

## 4.1 背景・アーキテクチャ

- AI需要を背景にGPU計算環境の供給が急拡大。既存のHPC基盤で用いられてきた高性能なネットワーク・ストレージを、互いに信頼しない多数のテナントが利用するようになった。
- 1台のGPUサーバーにはテナントのワークロード、OS・ドライバ、監視エージェント、GPU・CPUが存在し、**OSとは独立したBMC**が電源・遠隔コンソール・ファームウェア等を管理する。
- 通信にはNorth–South（顧客・外部との接続）、East–West（GPUサーバー間のInfiniBand/RoCE）、Out-of-band（BMC等の管理ネットワーク）があり、保存にはWEKA等の分散ファイルシステムが使われる。
- 調査の中心的な問いは「顧客にGPUサーバーを専有させることと、管理・通信・保存の共有基盤でも分離が成立することは同じか」。

## 4.2 調査設計：調査A・Bの区別

| 区分 | 観測地点・調査対象 | 主な方法 | 問い |
|---|---|---|---|
| **A：外部調査** | インターネットから見えるGPU監視・BMC/IPMI | 公開インターフェースの探索、返される情報・設定の確認 | 内部向け管理・監視機能が露出していないか。 |
| **B：内部調査** | 研究者が通常の顧客として借りたベアメタルGPUサーバー | BMCローカル経路、管理LAN、InfiniBand、WEKAへの到達と権限の検証 | 一般テナントから本来隔離されるべき他テナント・管理基盤にアクセスできないか。 |

**以下のBMC・InfiniBand・WEKAの3ケースは、すべてBの内部調査である。** ただし、ケースごとに調査先の事業者・環境は異なり、3件すべてが単一環境に発生したものではない。

## 4.3 調査A：外部公開インターフェースの調査

### 対象と方法

- GPU監視で使われるNVIDIA DCGM Exporter等の公開エンドポイントを調査。GPUのモデル、ホスト名、使用率、稼働状態などが外部から見えるか確認。プロファイル取得機能等も検討（1427）。
- IPMI/BMCのネットワーク側インターフェースの公開状況を集計。認証プロトコルの応答から、パスワード検証に利用できる情報が露出する問題を確認（1428〜1430）。

### 結果

| 指標 | 発表値 | 解釈 |
|---|---:|---|
| GPU監視情報が外部公開されたサーバー | **2,000台超** | 当該調査で観測した値。 |
| そこに含まれたGPU | **12,000基超** | モデルや構成情報が外部から取得でき得る。 |
| 追加のprofilerも公開されていた割合 | **約25%** | 調査対象の公開GPU監視サービスの一部。 |
| 外部公開のIPMI/BMCインターフェース | **36,000件超** | 全世界のGPUクラウドに一般化はできない。 |
| ログイン前のパスワードハッシュ情報の露出 | **約66%** | 認証情報の推測につながり得る設計・設定上の問題。 |

- 一部のメーカーの形式が分かっている初期パスワードについて、講演者は高性能GPUを用いたオフライン推測の所要時間の例として**Supermicro約1時間、HPE iLO約32秒**を示した。ただし、特定の検証条件での講演発表値であり、あらゆる個体の実際の侵害時間を意味しない。

## 4.4 調査B-1：BMC・管理ネットワーク

### 仕組み

- BMCはOSの外で動作する管理用コンピューター。ネットワーク経由のIPMI/Redfishとは別に、ホストOSからBMCへ接続するローカル経路**KCS（Keyboard Controller Style）**がある。
- KCSは同じ筐体内部のローカルバスを利用する。ネットワーク側のBMCパスワードを要求しない構成があり、ホストOS上のローカルデバイス権限に依存する。

### 方法

1. 正規にレンタルしたベアメタルGPUサーバー上で、BMCへネットワーク経由の接続が制限されているか確認。
2. ホストOSのローカルIPMIデバイス（講演例では`/dev/ipmi0`）を確認し、KCS経路から管理機能に接続できるか検証（1431）。
3. 管理ネットワーク宛の到達性・アクセス制御リスト（ACL）、BMCプールやスイッチ・ルーターの管理インターフェースへの通信を調査（1432）。
4. 見えた機器の管理アカウント・初期設定・認証情報の共通性を調べた。

### 結果

- 借りたサーバーのホストOSから**KCS経由で自サーバーBMCを操作できる**経路が確認された。これはネットワーク経由のBMC到達とは別の問題。
- 管理網のACL不足により、**借りた1台から14の管理系サブネットに到達可能**だった。
- スライドでは**自サーバー側BMCプール213ホスト、他のBMCプール約660ホスト、スイッチ・ルーター等約495ホスト**と整理された（1432）。到達可能なホストすべての管理権限を取得したという意味ではない。
- 初期・共有管理アカウント等の問題も組み合わさり、OSの外側にある管理プレーンがテナントから到達可能になっていた。

## 4.5 調査B-2：InfiniBand／RDMAファブリック

### 仕組み

- InfiniBandはGPUサーバー間の高速・低遅延ネットワーク。RDMAは通常のCPU・カーネル経路による転送処理を減らし、高速にメモリデータをやり取りする方式。ただし、RDMA自体は無制限な任意メモリアクセスを許す仕組みではない。
- HCA（Host Channel Adapter）が接続装置、Subnet Manager（SM）が経路・ノード構成を管理する。
- `P_Key`は通信パーティション、`M_Key`・`SM_Key`・`SA_Key`等は管理操作を保護するための仕組みであり、**通信を分ける設定と、その設定を誰が変更できるかは別**。

### 方法

1. GPUレンタルサーバーが共有InfiniBandファブリックに接続していることを確認。
2. Subnet Managerから**NodeRecord（接続ノード）／PathRecord（経路）／P_Key table（パーティションとメンバーシップ）**等の情報を取得できるか調べる（1433〜1435）。
3. 管理キーの状態、管理問合せ（SA）とSMPによる構成操作の制限を確認。
4. 同一パーティション所属・管理情報への到達が、テナント間分離にどの程度影響するか検証。

### 結果

- 観測したノードが同じデフォルト`P_Key = 0xffff`パーティションに**Full Member**として属しており、顧客間の通信分離が適切に設定されていなかった。
- 管理キーがゼロ値等で実質的な制御が不十分で、ファブリックの構成を把握し、管理操作を行えることが示された。
- 講演者は、これにより**通信経路の変更、別テナントの学習ジョブ妨害、傍受の可能性**を指摘した。ただしデータ窃取や実害が発生したという検証値と同一視しない。

## 4.6 調査B-3：WEKA共有ストレージ

### 仕組み

- WEKAは分散ファイルシステム。複数テナントのGPUノードが共通のストレージネットワーク・複数のストレージサーバーにアクセスする（1436）。
- `Organization`は顧客・管理の論理境界。デフォルトの**root organization**と、顧客ごとに作成する通常のorganizationは認証の扱いが異なる場合がある。

### 方法

1. 借りたGPUサーバーから共有ストレージ網に接続できることを確認。
2. テナント用のファイルシステムがどのOrganizationに属するか調べる。
3. マウント時のWEKA認証設定を確認し、別テナントのファイルシステムを認証情報なしでマウントできるか検証。

### 結果

- 複数テナントのファイルシステムが**root organization**に置かれ、マウント認証が無効な構成だった。
- **他テナントのファイルシステムをWEKA認証情報なしでマウントできた**と報告。
- マウントできたことと全ファイルの読取り・改変に成功したことは別の命題だが、テナント間の論理境界は崩れていた。

## 4.7 3ケースの対応関係・総括

| 内部調査 | 何を検証したか | 実際に確認されたこと | 主な影響 |
|---|---|---|---|
| **B-1 BMC** | KCSと管理LANへの到達性・認証設定 | 自サーバーBMCへのローカル管理経路、14管理サブネットへの到達 | 管理者境界の不備、OS外管理機能への影響 |
| **B-2 InfiniBand** | P_Key・管理キー・SM操作 | 同一デフォルトパーティション、管理操作制限の不備 | 他テナント通信の分離不備、妨害・経路変更の可能性 |
| **B-3 WEKA** | Organization・マウント認証 | 他テナントFSを認証なしでマウント可能 | 学習データ・成果物の論理分離の破綻 |

**講演者が述べた対策**：KCSやIPMIの不要な経路・公開を止める、管理LANをACL等で隔離し認証情報を個別化する、InfiniBandで管理キーを設定しテナントごとにP_Key分離する、WEKAでorganizationと認証を分離する、設定変更やテナント入替後に再検証する。

**研究方法としての着眼点**：外部と内部の観測地点を分け、**接続関係・到達可能性・管理権限・実際の設定値**を横断して検証したことにある。「ベアメタル専有＝基盤全体の専有」ではない。

---

<a id="lecture-5"></a>
# 5. 14:20｜ManageEngine・ValleyRAT・AtlasRATの攻撃インフラ分析（NEC）

**テーマ**：正規のIT管理ソフトウェアManageEngine Endpoint Centralを悪用した配布・遠隔管理活動を起点に、公開サーバー探索、独自スキャナ、フィッシング基盤の分析、マルウェア解析を組み合わせて攻撃インフラを特定。

**一次資料**：写真 `1439.jpg`〜`1454.jpg`、文字起こし `11月18日（14:20）`、既存の講演要約。代表写真：[調査目的](images/1439.jpg)、[サーバー調査](images/1442.jpg)、[ValleyRAT C2](images/1444.jpg)、[AtlasRAT解析](images/1447.jpg)、[プラグイン](images/1451.jpg)、[Silver Fox評価](images/1454.jpg)。

## 5.1 背景・問題設定

- ManageEngine Endpoint CentralはPC・端末等を管理する正規ソフトであり、攻撃者がこれを被害端末へ導入して自分の管理サーバーへ登録させる事例が報告された。
- 正規製品の通信やサービスに見えるため、**「ManageEngineが動いている」だけでは悪性か正当か区別できない**。
- 研究者は攻撃で使われた配布先・C2との関連を発見し、関連RATの特徴を追うことを目的とした。

## 5.2 調査対象・入手データ

- Shodan等で確認された公開ManageEngineサーバーのIP、HTTPヘッダ、`UEMJSESSIONID` Cookie、ETag、証明書、公開ディレクトリ、同居する通信サービス。
- ValleyRATの既知のC2プロトコルに対応する応答、追加の不審なポート、ダウンロード可能な検体。
- 国内で流通したフィッシングメール・ZIP・HTA/VBS・UEMS Agent設定ファイルなど、公開インフラ調査と独立した証拠源。

## 5.3 調査方法（2系統を突合）

**調査系統A：公開サーバーからの探索**

1. ShodanやHTTPの特徴からManageEngineの公開サーバー群を収集・絞り込み。
2. 製品由来の共通ETag等では帰属を断定せず、**独自のプロトコル検査**でValleyRATのC2応答を識別。
3. 同一IP上の別ポート・追加サービス・配布ファイルを調査し、AtlasRAT関連の検体と通信特徴を解析。

**調査系統B：国内フィッシングからの追跡**

1. メールや配布サイトから正規ManageEngineエージェントを取得させる仕組みを分析。
2. エージェント設定にある登録先の情報を追跡。
3. 系統Aで発見したC2・ホストと照合して、独立した観測から同じ攻撃インフラにたどり着くか確認。

## 5.4 観測結果

| 対象 | 結果 | 解釈 |
|---|---:|---|
| 公開調査対象のManageEngine稼働IP | **2,556 IP** | 調査集合における件数。 |
| ValleyRAT C2応答を確認 | **15 IP** | 独自スキャナで通信特性を調べた結果。 |
| AtlasRAT関連の配布基盤を確認 | **3 IP** | ValleyRATとの同居を確認。 |
| 国内フィッシングから追った関連サーバー | **15台／そのうち7台にValleyRATの現行または過去の稼働痕跡** | 公開探索と別方向からの裏付け。 |

- 講演ではValleyRATと関連するポートの組み合わせ（例：7800／7811）や、AtlasRATの配布・動作用とみられるポート（例：5308／5310／5312）が紹介された。調査対象のスコープや時点による値であり、一般的な検出ルールの保証にはならない。

## 5.5 AtlasRATの静的・動的解析

- 配布されたデータの中に、通常のPEヘッダを持たない**Raw Shellcode**形式の検体が存在。
- ローダから取得・実行された後、暗号化されたPEコードを復号してメモリに展開する構造を解析。
- 内部DLL・エクスポート関数（資料では`LoginMgr.dll`／`AtlasInfo`）を経由してRAT機能を開始する流れ、WebSocketを用いたC2通信を検討。
- `OpenClipboard`、`GetClipboardData`、`SetClipboardData`などクリップボード関係のAPIや変更監視機構から、暗号資産の送金先を差し替える**クリッパー機能の可能性**を示唆。ただし実行確認済み機能とは限らない。
- 追加DLLのプラグイン読み込み・開始・停止の管理コードを確認。Rdesk／QuickDesk等の遠隔操作機能に関する手掛かりはあるが、**該当する追加プラグイン本体は未取得**。

## 5.6 攻撃主体の評価と限界

- 中国語を含むPDBパス、狙われるアプリケーション、ツール・インフラの重なり等を理由に、既知の**Silver Fox**関連活動と比較。
- ただし、他者によるツール再利用、コードやビルダーの共有等の代替説明もある。**関連性の確度は低〜中程度**と講演者が述べた。
- 調査の価値は特定の犯人を断定した点よりも、**正規ソフトのインストール経路、複数の公開サービス、RAT通信の応答、配布ペイロードを段階的に関連付けた手法**にある。

---

<a id="lecture-6"></a>
# 6. 15:00｜AIエージェントの実行ログ分析とガードレール（HireRoo）

**テーマ**：AIコーディングエージェントの実際の操作ログと利用者の「AI協働力」評価を組み合わせ、危険性のある操作がどのように発生するかを定量分析。プロンプトだけでなく組織管理設定・実行前hookによるガードレールの必要性を論じる。

**一次資料**：写真 `1459.jpg`〜`1476.jpg`、`11月18日（15-00）`（元は11ページのPDF形式で保存された自動文字起こし）、既存の講演要約。代表写真：[分析の全体](images/1466.jpg)、[29%の結果](images/1467.jpg)、[危険操作の実例](images/1469.jpg)、[制御の区分](images/1472.jpg)、[hookによる判定](images/1474.jpg)、[組織レベルの設定](images/1476.jpg)。

## 6.1 背景と研究仮説

- AIエージェントはファイル編集・コマンド実行・外部送信など、言語生成にとどまらない実操作を行う。1セッションで多数のツール呼び出しが発生し、人間がすべてを逐次確認することが難しくなる。
- 当初の仮説は**「制約・完了条件を明確に指示できる利用者ほど危険な操作を減らせるのではないか」**というもの。
- 制御できる境界を、①プロンプトの指示、②人の承認、③組織設定・hookに分けて検討した。

## 6.2 調査対象・評価データ

| 集合 | 発表値 | 何の数か |
|---|---:|---|
| AI協働力評価の背景データ | **320社・約118万件** | 利用者のAI活用能力を評価するデータ。実行ログ件数とは別。 |
| AIエージェント実行セッション | **1,952セッション** | 実行ログの分析対象。 |
| ツール実行 | **148,106回** | 分析対象のセッションに含まれるツール呼び出し。 |
| 危険性がある操作の候補 | **9,269件** | ルールに基づく候補抽出。 |
| LLM分類にかけた重複除外後の操作 | **8,155件** | 重複除外済みの候補。 |
| 危険性がある操作を1件以上含むセッション | **567件／29.0%** | 事故発生率ではない。 |

- 1セッション中のツール実行回数は**中央値59回**と紹介。
- AI協働力は「意図の仕様化、環境構築、共同推論、実行統制、出力品質」の5フェーズから評価。説明にはOpenTelemetry由来のログ等を使用した。

## 6.3 分析方法（実験方法）

1. **ログの収集**：AIエージェントのセッション、ツール呼び出し、実行コマンド、操作内容を取得。
2. **危険性のある操作候補をルール抽出**：ファイル／認証情報の参照、削除、権限変更、外部送信、設定変更等に関する操作を抽出。
3. **重複除外とLLM分類**：9,269件から8,155件へ絞り、LLMで10類型に分類。**「危険性があり得る」という分類であり、全件を不正と判断したものではない**。
4. **セッションへ集約**：該当操作を1回以上含むセッションを数え、全1,952セッションに対する割合を算出。
5. **AI協働力との関係を比較**：利用者をAI協働力のスコアに基づく四分位群に分け、危険性のある操作を含むセッションの割合を比較。
6. **設定変更の評価例**：組織管理下で禁止・確認必須・hookを追加し、独自のガードレール評価スコアの変化を確認。

## 6.4 結果

### 主要結果

- **567／1,952 = 29.0%**のセッションに、危険性のある操作が1件以上含まれた。
- 危険性のある操作を含むセッションの割合（講演スライドに示されたAI協働力別の値）：

| AI協働力 | 下位25% | 25〜50% | 50〜75% | 上位25% |
|---|---:|---:|---:|---:|
| 当該セッション割合 | **24.0%** | **26.5%** | **32.8%** | **33.1%** |

- 上位25%の**97.5%**は制約・完了条件の明示の評価項目で満点とされたが、危険操作の割合は下がらなかった。
- 講演者は、熟練利用者がテスト用DBの再作成・サンドボックスの初期化・大規模なファイル削除等、**業務上正当だが危険性のある操作を多く行わせていた**可能性を説明。因果関係の証明ではない。

### 操作例

- `.env`や認証情報・トークンを探す処理。
- `sudo`や所有者・権限変更、SSHのホスト鍵検証無効化。
- Dockerの一括クリーンアップ、`.git`ディレクトリ削除後の再初期化。
- 作業中コードを公開リポジトリへpush、外部スクリプトの取得と実行。

## 6.5 ガードレールの設計・評価

| 層 | 実行時の制御 | 主な目的 |
|---|---|---|
| **禁止（deny）** | 高リスク操作を組織設定として拒否 | 絶対に許容しない操作を止める。 |
| **確認必須（ask）** | 操作前に人間の承認を要求 | 業務上必要な操作を一律禁止せず確認する。 |
| **hook** | ツール実行前にコマンドや対象を条件判定し、停止・記録 | 複合コマンドなどを組織ルールで検査する。 |

- 組織設定を段階的に追加した例では、独自のガードレール評価スコアが**49 → 55（禁止）→ 61（承認）→ 66（hook）**に改善。
- 総合評価について**54→60、C→B**との説明もある。**設定の充実度を評価した独自スコアであって、セキュリティ事故が何％減ったという実験ではない**。
- 結論：プロンプトの指示や利用者のスキルだけに安全性を依存させず、**モデル外部で実行時に適用される組織共通の制御**を設ける。

## 6.6 限界・研究上の論点

- セッションや企業の選定方法・職種・タスク難易度の偏りは、提供資料だけでは完全に検証できない。
- 29%は危険性があり得る操作の観測割合であり、漏えい・破壊・事故の割合ではない。
- ガードレールの適用前後におけるタスク成功率、承認負荷、誤検知、実際の事故減少率を定量的に比較した結果が示されたわけではない。安全性と自律性の両立は**今後の研究上の問い**として区別する。

---

<a id="lecture-7"></a>
# 7. 15:53｜フィジカルサイバーアタック：物理侵入からサイバー侵害へ

**テーマ**：建物や工場への物理的な侵入が、IT・OTネットワークや制御システムへの攻撃につながるリスクと、実地侵入テスト・現地ウォークスルーによる評価方法。

**一次資料**：自動文字起こし `11月18日（15:53）`。この講演に対応するスライド写真は提出済みの画像群では確認できず、以下は主に文字起こしと過去の要約に基づく。音声は講演途中からとみられる。

## 7.1 背景とリスク

- 物理的に侵入できる攻撃者は、社内端末、USBポート、ネットワーク機器、無線接続、認証情報メモ、制御装置等に直接触れる可能性がある。
- インターネットから直接到達できない**エアギャップ環境**でも、現地に持ち込まれた端末や通信装置によって新たな経路が形成され得る。
- 物理セキュリティ対策（入退室・警備・来訪者運用）とサイバー対策（端末・ネットワーク・アクセス制御）は相互依存する。

## 7.2 調査の対象

- 工場・企業拠点の敷地、建物、作業区画、搬入口・来客導線、中央制御室、従業員PC、ネットワーク設備、委託先・共用区画等。
- 攻撃シナリオの範囲により、入退室管理、巡回警備、端末の物理アクセス、構内LAN接続、制御システムへの波及可能性を評価する。

## 7.3 方法（許可された検証を前提）

1. **公開情報調査**：対象拠点・資産・人や設備の運用について一般公開情報を整理。
2. **外部観察**：出入口、共用区画、搬入口、来訪者導線、警備運用などを確認。
3. **物理侵入テスト**：事前合意された範囲・時間・安全条件で、入退室制御や人的対応を検証。
4. **内部調査**：立ち入り可能になった場合に端末やネットワークへの到達性、露出した情報を確認。
5. **サイバー側への波及評価**：現地で可能になった行動が、情報漏えい・権限拡大・OT制御への到達などにつながるか、停止リスクを避けながら分析。

制御室など停止が許容されない区域では、実際の攻撃を試すより、**ウォークスルー・現地観察・担当者ヒアリング・チェックリスト評価**を採用する考え方も示された。参考枠組みにCPSFと工場向けサイバー・フィジカルセキュリティガイドラインが挙げられた。

## 7.4 講演で示された知見・結果

- ネットワークの入口を強く制御していても、現場の物理的なアクセスを許すと、技術的に保護していたはずの経路が成立し得る。
- 工場では多数の出入口、委託先の出入り、共用通路、運転停止の許容度などがセキュリティ評価を複雑にする。
- **提供された資料からは、具体的な侵入成功率・検出件数・実験条件・再現手順の数値を確認できない**。ここでの結果は実験統計ではなく、講演で説明された評価上の着眼点・事例である。

## 7.5 留意点

- 自部門や外部企業を対象とする実地テストは、明示的な権限・契約・安全調整が前提。無断立入りや無許可ネットワーク検査を示唆しない。
- 検出した弱点の技術的重要度と、操業停止・人命・品質への事業影響を切り分ける。

---

<a id="lecture-8"></a>
# 8. 16:40｜戦時下キーウの通信インフラとLoRaWAN干渉の検知・対応

**テーマ**：データセンター・光ファイバー・電力・携帯電話網が戦争により相次いで機能不全となる状況で、都市インフラを継続させる運用と、LoRaWANの通信品質・電波干渉を既存ログから評価する方法。

**一次資料**：写真 `1478.jpg`〜`1510.jpg`、文字起こし `11月18日（16:40）`、既存要約。代表写真：[何が停止したか](images/1478.jpg)、[5日間の代替構築](images/1482.jpg)、[LoRaWANの用途](images/1490.jpg)、[観測できる指標](images/1495.jpg)、[干渉の分類](images/1502.jpg)、[対応パッケージ](images/1503.jpg)。

## 8.1 都市基盤と障害の経緯

- 対象は人口300万人規模のキーウ市の都市ネットワーク。講演が示した運用背景として、**光ネットワーク約950km、接続施設約1,500、監視カメラ8,000台超、LoRaWANゲートウェイ約300、24時間365日運用、チーム80人超**などが紹介された（1479）。
- 2022年2月の全面侵攻後、データセンターの物理的脅威、光回線の切断、停電、携帯電話網の停止等が重なった。
- 約**5日間**で代替の都市ネットワーク中核（計算・ストレージ含む）を構築した事例を提示（1482）。現地での運用者の安全、寝室・風呂・食事なども継続性の一部であることを強調。
- 24〜48時間の停電後に携帯基地局が停止する事象があり、通信不能が電力復旧作業を遅らせる悪循環が発生。キーウの携帯基地局は1,000超に対し、重要業務のTETRA基地局は10〜20程度で、すべてを同じように給電することは現実的でないとした（1486）。
- 2023年12月の通信事業者攻撃を通じ、他者のSIMに依存するIoT・通信が一斉に影響を受ける危険を再認識した。

## 8.2 LoRaWANの役割

- LoRaWANは低消費電力・長距離通信に向き、ポンプ稼働、水位、浸水、設備扉の開閉、暖房復旧等の状態把握に利用された（1490）。
- 電池駆動センサ自体が動いていても、**ゲートウェイやバックホールの停止、電波妨害**は別問題。「最も必要な日に最も動かなくなる」状況を想定する。
- LoRaは通信の頑健性を高めると占有時間が増えるトレードオフがある。講演スライドでは`T_sym = 2^SF / BW`を提示。同じ帯域幅でSF7からSF12にすると**約32倍（講演では約30倍）**のシンボル時間になる（1491）。

## 8.3 データ・検知手法（実験・運用方法）

### 利用した既存ログ

- RSSI、SNR、チャネル、Spreading Factor、CRC pass/fail、上りパケットを受信したゲートウェイ数、フレームカウンタ、端末別の到達率等（1495）。
- 外部のスペクトラム分析器が都市全域に配備されていなくても、ゲートウェイのテレメトリを**受信スペクトラムの間接センサ**として活用する。

### 検知 → 分類 → 対応 → 振り返り

1. **平時の基準作成**：局・チャネル・端末・時間帯ごとの到達率と電波品質の基準値を作る。
2. **エピソード検出**：単一の瞬間的な異常ではなく、複数指標の持続的な逸脱を検知する。
3. **原因の仮説分類**：無線エネルギーが増えSNRが落ちる場合と、局そのものが沈黙する場合を区別。停電・バックホール障害と妨害の可能性を切り分ける。
4. **干渉の型の分類**：広帯域、部分帯域／掃引、局所的な干渉の3種類を提示（1501〜1503）。
5. **適応制御**：チャネル・ゲートウェイ・重要端末のSF、送信頻度等を変更。再送を無制限に増やさない。
6. **事後レビュー**：設定変更、復旧時刻、受信率、局ごとの状況を照合して平時の基準や対策を修正（1507〜1510）。

## 8.4 代表的な分類・対応

| 仮説分類 | 観測されるパターン | 提示された対応 |
|---|---|---|
| **広帯域干渉** | 複数チャネル・複数局でRSSI上昇、SNR低下、到達率悪化 | 受信局の空間的冗長化、重要端末に限定した高堅牢設定、非重要通信の抑制 |
| **部分帯域・掃引型** | 特定チャネルに損失集中、時間帯に応じて変化 | チャネルの分散、一時的な周波数回避 |
| **局所的な干渉** | 特定地域のみ受信不良、受信できるゲートウェイ数が減る | 局追加、アンテナ設計、予備経路や遅延許容 |
| **ゲートウェイ／バックホール停止** | パケットやCRCエラーが見えず沈黙 | 電源・回線・局の稼働確認、必要に応じ現場対応 |

## 8.5 主な結果・技術的知見

- 重要なのは「LoRaが妨害に強いので何もしなくてよい」ではなく、**既存ログを使い、障害を分類し、重要業務に資源を重点配分して縮退運転する**こと。
- 対策の効果と副作用を考える必要がある。最高SF・大量再送を全端末に適用すると、チャネル占有・衝突・電池消費が増え、通信全体を悪化させ得る（1504〜1505）。
- 講演資料の定量値には説明用の概数や未監査のものがある。意図的な妨害の帰属や、特定装置の性能保証まで確定したものではない。

---

<a id="lecture-9"></a>
# 9. 17:30｜ウクライナ国家サイバー防衛と重要インフラの事業継続（SBU）

**テーマ**：ウクライナ保安庁（SBU）側から、2014年以降のサイバー脅威と、通信・行政・鉄道など重要インフラの攻撃・復旧事例を紹介。国家的な防御の考え方、役割分担、官民連携、社会機能の継続を論じる。

**一次資料**：写真 `1511.jpg`〜`1519.jpg`、文字起こし `11月18日（17:30）`、既存要約。写真1511・1512はLoRaWAN講演の終わりに撮影されたものだが、内容は本講演の国家対応体制を示す。重要写真：[国家体制](images/1511.jpg)、[SBUの活動領域](images/1513.jpg)、[攻撃件数](images/1514.jpg)、[Kyivstar](images/1516.jpg)、[法務省](images/1517.jpg)、[鉄道](images/1518.jpg)、[教訓](images/1519.jpg)。

## 9.1 背景・国家サイバー防衛体制

- 2014年以降にサイバー攻撃が段階的に拡大し、2022年以降はミサイル・ドローン等の物理的な攻撃や情報活動と結び付く複合的な脅威として説明。
- 関係する組織：SBU、特別通信・情報保護庁（SSSCIP）、CERT-UA、国家サイバーセキュリティ調整センター（NCSCC）、軍・警察・各省、地域・業界CSIRT、民間事業者、海外の協力先など。
- SBUは防諜・重要インフラへの脅威調査、技術的な封じ込め、刑事捜査・証拠保全等を横断する役割として説明された（1511〜1513）。

## 9.2 攻撃の推移・観測結果

- 2015年の電力網関連攻撃、2017年のNotPetya、2021年ごろの政府システム攻撃などを、脅威が拡大してきた経緯として提示（1515）。
- 全面侵攻以降のサイバー攻撃・インシデントについて、講演では**検知・無力化した件数16,900超**と報告（1514）。対象期間と計数条件は講演者の説明による。

## 9.3 事例ごとの「対象・攻撃・結果」

| 事例 | 何を対象とした攻撃か | 講演で報告された結果 |
|---|---|---|
| **2023年 Kyivstar（通信）** | 大手通信事業者の基幹システム／通信サービス | 携帯通信・関連サービスが広範に影響。ATM・決済・公共交通・緊急連絡などへ波及。影響を受けた市民**2,400万人超**、損失**1億ドル超**と講演で説明（1516）。 |
| **2024年 法務省・国家登録簿** | 登記・行政登録簿 | 行政手続の停止・遅延、データの完全性・所有権の信用に関わるリスクを提示（1517）。 |
| **2025年 ウクライナ鉄道** | オンライン発券等のデジタルサービス | 利用者向けデジタルサービスに影響する一方、ネットワーク分割などにより重要な輸送機能の継続が図られたと報告（1518）。 |

※ 上表の損失・被害者数は講演発表値であり、外部独立検証を行っていない。

## 9.4 講演で示された分析・対応の考え方

- **機能ベースの優先順位**：組織規模ではなく、停止したときに人命・行政・物流・決済などへ波及する「機能」を起点に重要度を定義。
- **攻撃予兆の把握**：侵害の兆候を組織横断で関連付け、被害が大きくなる前に検知・対応。
- **分散・代替経路**：重要系を分離し、地域ごとの自律性、代替サービス、復旧時の再侵入対策を設計。
- **相互依存**：国内官民・他国の支援先との連携。インシデント通報の躊躇や情報共有の摩擦は大きな課題。
- **復旧と証拠保全の両立**：封じ込めや再稼働のための復旧だけでなく、攻撃者の痕跡や被害を証拠として保存する必要性を強調。

## 9.5 結論・留意点

- 中心的なメッセージは**「侵害をゼロにはできないため、攻撃中でも不可欠な社会機能を維持する」**こと。
- 定量的な比較実験を行った研究というより、国家的な脅威観測、実際の被害・対応事例、政策・運用の教訓を伝える講演。
- 攻撃国や組織への帰属・被害額・攻撃件数は講演者の主張に基づく。政治的・法的な帰属認定を本書で独自に確定しない。

---

<a id="comparison"></a>
# 10. 横断比較：各講演の実験・調査方法と主な成果

| 講演 | 主なデータ／対象 | 実験・分析手法 | 実証・観測結果／主張 | 結果の性質 |
|---|---|---|---|---|
| Windows | AFDとWindowsカーネル内の他ドライバ | 逆解析、API／IOCTL経路追跡、状態・権限・コンポーネント合成 | 個別のCVE例、意図しないファイル操作・特権境界問題 | 技術的な脆弱性発見 |
| PoC | GitHub PoC、CVE、依存、URL、履歴 | 長期観測、コード類似度、外部取得先精査 | 2026 Q3 7,484 PoC、31.9%非再現、ChocoPoC等 | 観測統計＋コード調査 |
| ShadowCommit | LNK、GitHubリポジトリ、マルウェアと通信 | 検体解析、履歴照合、C2通信追跡 | 正規GitHubを利用した長期攻撃経路を復元 | 脅威分析・帰属推定 |
| GPU | 公開管理・監視IF＋レンタルGPUサーバー | 外部公開調査、内部到達性・管理権限・設定評価 | 2,000+ GPU監視、36,000+ BMC、内部3層の分離不備 | 公開観測＋実環境検証 |
| ManageEngine | 公開サーバー、RAT C2、フィッシング、検体 | Shodan、独自スキャナ、プロトコル確認、逆解析 | 2,556 IPからValleyRAT 15 IP、AtlasRAT関連3 IP | インフラ探索＋マルウェア解析 |
| AIエージェント | 1,952セッション、148,106ツール実行 | ルール抽出、LLM分類、四分位比較、組織設定評価 | 567セッション（29%）で危険性のある操作、ガードレール49→66点 | 観測研究＋設定評価 |
| 物理×サイバー | 拠点、出入口、現場運用、IT/OT | 許可された侵入テスト、ウォークスルー、影響評価 | 物理侵入が技術的制御を迂回し得るという事例・方法論 | 実務手法・事例、定量値なし |
| LoRaWAN | キーウの都市通信・ゲートウェイログ | RSSI/SNR/CRC・到達率を組み合わせ干渉分類、運用適応 | 戦時運用の障害・代替通信・3種類の干渉への対応 | 現場運用＋分析モデル |
| SBU | 国家サイバー脅威・通信／行政／鉄道事例 | 事例収集、脅威分析、機能ベースのBCP評価 | 16,900件超の阻止報告、通信／行政／鉄道への影響 | 国家機関による事例報告 |

## 11. 数字や表現を使う際のチェックリスト

1. 「公開PoCの31.9%が悪性」は**誤り**。「非再現・要注意分類が31.9%」が正しい。
2. 「悪性PoCが有料PoCから転載された」は**証明されていない**。販売と再投稿が時系列上近い事例を観測した。
3. 「GPUのBMC・InfiniBand・WEKA不備が同じクラウドにすべてあった」とは**言えない**。別事例をまとめた講演。
4. 「GPU調査A」と「B-1〜B-3」を混同しない。前者は外部公開調査、後者はレンタルサーバー内部からの検証。
5. BMCのKCS経路と管理LANのACL不足は**別々の技術的問題**。
6. InfiniBandのP_Key（通信分離）と管理キー（構成変更の権限）を混同しない。
7. WEKAの「認証なしでマウント可能」と「全データを窃取した」は同一ではない。
8. AIの29%は**危険性を含む操作が観測されたセッションの割合**であり、事故率ではない。
9. AIの49→66点は**設定の独自評価スコア**であり、安全上の事故削減率ではない。
10. ManageEngineのSilver Fox帰属、ShadowCommitの国家帰属は、**講演者の評価**であり独立検証済み事実ではない。
11. LoRaWANのRSSI・SNRパターンは**干渉の可能性を判断する兆候**であり、意図的妨害の証明ではない。
12. 未公表の社内GPU・AIエージェント構想については本書に一切含めない。

---

<a id="sources"></a>
# 12. 元資料と写真番号の対応

| 時間 | 講演 | 文字起こし原本 | 写真番号 |
|---|---|---|---|
| 09:50 | Windowsカーネル | `11月18日（9:50）`（音声ファイルあり） | `1329`〜`1379`、欠番`1339` |
| 10:40 | 悪性PoC | `11月18日（10:40）` | `1380`〜`1403` |
| 11:30 | Operation ShadowCommit | `11月18日（11:30）` | `1404`〜`1420` |
| 13:20 | GPUネオクラウド | `11月18日（13:20）` | `1421`〜`1438` |
| 14:20 | ManageEngine / AtlasRAT | `11月18日（14:20）` | `1439`〜`1454` |
| 15:00 | AIエージェント | `11月18日（15-00）`（11ページPDF） | `1459`〜`1476` |
| 15:53 | フィジカルサイバーアタック | `11月18日（15:53）` | 対応写真を確認できず |
| 16:40 | キーウLoRaWAN | `11月18日（16:40）` | `1478`〜`1510` |
| 17:30 | SBU国家サイバー防衛 | `11月18日（17:30）` | `1511`〜`1519`（1511–1512は前講演末尾に写った画面） |

写真へのリンクは、一式ZIP内の`images/`フォルダーと相対パスで結んでいる。単独のMarkdownのみを取り出すと画像への相対リンクは動作しないため、画像一式を含むZIPも保存することを推奨する。

### 全写真インデックス


#### 1. 09:50｜Windowsカーネルのクロスコンポーネント脆弱性

[1329.jpg](images/1329.jpg) · [1330.jpg](images/1330.jpg) · [1331.jpg](images/1331.jpg) · [1332.jpg](images/1332.jpg) · [1333.jpg](images/1333.jpg) · [1334.jpg](images/1334.jpg) · [1335.jpg](images/1335.jpg) · [1336.jpg](images/1336.jpg)  

[1337.jpg](images/1337.jpg) · [1338.jpg](images/1338.jpg) · [1340.jpg](images/1340.jpg) · [1341.jpg](images/1341.jpg) · [1342.jpg](images/1342.jpg) · [1343.jpg](images/1343.jpg) · [1344.jpg](images/1344.jpg) · [1345.jpg](images/1345.jpg)  

[1346.jpg](images/1346.jpg) · [1347.jpg](images/1347.jpg) · [1348.jpg](images/1348.jpg) · [1349.jpg](images/1349.jpg) · [1350.jpg](images/1350.jpg) · [1351.jpg](images/1351.jpg) · [1352.jpg](images/1352.jpg) · [1353.jpg](images/1353.jpg)  

[1354.jpg](images/1354.jpg) · [1355.jpg](images/1355.jpg) · [1356.jpg](images/1356.jpg) · [1357.jpg](images/1357.jpg) · [1358.jpg](images/1358.jpg) · [1359.jpg](images/1359.jpg) · [1360.jpg](images/1360.jpg) · [1361.jpg](images/1361.jpg)  

[1362.jpg](images/1362.jpg) · [1363.jpg](images/1363.jpg) · [1364.jpg](images/1364.jpg) · [1365.jpg](images/1365.jpg) · [1366.jpg](images/1366.jpg) · [1367.jpg](images/1367.jpg) · [1368.jpg](images/1368.jpg) · [1369.jpg](images/1369.jpg)  

[1370.jpg](images/1370.jpg) · [1371.jpg](images/1371.jpg) · [1372.jpg](images/1372.jpg) · [1373.jpg](images/1373.jpg) · [1374.jpg](images/1374.jpg) · [1375.jpg](images/1375.jpg) · [1376.jpg](images/1376.jpg) · [1377.jpg](images/1377.jpg)  

[1378.jpg](images/1378.jpg) · [1379.jpg](images/1379.jpg)  


#### 2. 10:40｜GitHub PoCの公開・流通・悪性化

[1380.jpg](images/1380.jpg) · [1381.jpg](images/1381.jpg) · [1382.jpg](images/1382.jpg) · [1383.jpg](images/1383.jpg) · [1384.jpg](images/1384.jpg) · [1385.jpg](images/1385.jpg) · [1386.jpg](images/1386.jpg) · [1387.jpg](images/1387.jpg)  

[1388.jpg](images/1388.jpg) · [1389.jpg](images/1389.jpg) · [1390.jpg](images/1390.jpg) · [1391.jpg](images/1391.jpg) · [1392.jpg](images/1392.jpg) · [1393.jpg](images/1393.jpg) · [1394.jpg](images/1394.jpg) · [1395.jpg](images/1395.jpg)  

[1396.jpg](images/1396.jpg) · [1397.jpg](images/1397.jpg) · [1398.jpg](images/1398.jpg) · [1399.jpg](images/1399.jpg) · [1400.jpg](images/1400.jpg) · [1401.jpg](images/1401.jpg) · [1402.jpg](images/1402.jpg) · [1403.jpg](images/1403.jpg)  


#### 3. 11:30｜Operation ShadowCommit

[1404.jpg](images/1404.jpg) · [1405.jpg](images/1405.jpg) · [1406.jpg](images/1406.jpg) · [1407.jpg](images/1407.jpg) · [1408.jpg](images/1408.jpg) · [1409.jpg](images/1409.jpg) · [1410.jpg](images/1410.jpg) · [1411.jpg](images/1411.jpg)  

[1412.jpg](images/1412.jpg) · [1413.jpg](images/1413.jpg) · [1414.jpg](images/1414.jpg) · [1415.jpg](images/1415.jpg) · [1416.jpg](images/1416.jpg) · [1417.jpg](images/1417.jpg) · [1418.jpg](images/1418.jpg) · [1419.jpg](images/1419.jpg)  

[1420.jpg](images/1420.jpg)  


#### 4. 13:20｜GPUネオクラウドのテナント分離

[1421.jpg](images/1421.jpg) · [1422.jpg](images/1422.jpg) · [1423.jpg](images/1423.jpg) · [1424.jpg](images/1424.jpg) · [1425.jpg](images/1425.jpg) · [1426.jpg](images/1426.jpg) · [1427.jpg](images/1427.jpg) · [1428.jpg](images/1428.jpg)  

[1429.jpg](images/1429.jpg) · [1430.jpg](images/1430.jpg) · [1431.jpg](images/1431.jpg) · [1432.jpg](images/1432.jpg) · [1433.jpg](images/1433.jpg) · [1434.jpg](images/1434.jpg) · [1435.jpg](images/1435.jpg) · [1436.jpg](images/1436.jpg)  

[1437.jpg](images/1437.jpg) · [1438.jpg](images/1438.jpg)  


#### 5. 14:20｜ManageEngine・ValleyRAT・AtlasRAT

[1439.jpg](images/1439.jpg) · [1440.jpg](images/1440.jpg) · [1441.jpg](images/1441.jpg) · [1442.jpg](images/1442.jpg) · [1443.jpg](images/1443.jpg) · [1444.jpg](images/1444.jpg) · [1445.jpg](images/1445.jpg) · [1446.jpg](images/1446.jpg)  

[1447.jpg](images/1447.jpg) · [1448.jpg](images/1448.jpg) · [1449.jpg](images/1449.jpg) · [1450.jpg](images/1450.jpg) · [1451.jpg](images/1451.jpg) · [1452.jpg](images/1452.jpg) · [1453.jpg](images/1453.jpg) · [1454.jpg](images/1454.jpg)  


#### 6. 15:00｜AIエージェントの安全性とガードレール

[1459.jpg](images/1459.jpg) · [1460.jpg](images/1460.jpg) · [1461.jpg](images/1461.jpg) · [1462.jpg](images/1462.jpg) · [1463.jpg](images/1463.jpg) · [1464.jpg](images/1464.jpg) · [1465.jpg](images/1465.jpg) · [1466.jpg](images/1466.jpg)  

[1467.jpg](images/1467.jpg) · [1468.jpg](images/1468.jpg) · [1469.jpg](images/1469.jpg) · [1470.jpg](images/1470.jpg) · [1471.jpg](images/1471.jpg) · [1472.jpg](images/1472.jpg) · [1473.jpg](images/1473.jpg) · [1474.jpg](images/1474.jpg)  

[1475.jpg](images/1475.jpg) · [1476.jpg](images/1476.jpg)  


#### 7. 15:53｜フィジカルサイバーアタック

対応するスライド写真は今回の提出写真群にはありません。


#### 8. 16:40｜キーウのLoRaWANと通信レジリエンス

[1478.jpg](images/1478.jpg) · [1479.jpg](images/1479.jpg) · [1480.jpg](images/1480.jpg) · [1481.jpg](images/1481.jpg) · [1482.jpg](images/1482.jpg) · [1483.jpg](images/1483.jpg) · [1484.jpg](images/1484.jpg) · [1485.jpg](images/1485.jpg)  

[1486.jpg](images/1486.jpg) · [1487.jpg](images/1487.jpg) · [1488.jpg](images/1488.jpg) · [1489.jpg](images/1489.jpg) · [1490.jpg](images/1490.jpg) · [1491.jpg](images/1491.jpg) · [1492.jpg](images/1492.jpg) · [1493.jpg](images/1493.jpg)  

[1494.jpg](images/1494.jpg) · [1495.jpg](images/1495.jpg) · [1496.jpg](images/1496.jpg) · [1497.jpg](images/1497.jpg) · [1498.jpg](images/1498.jpg) · [1499.jpg](images/1499.jpg) · [1501.jpg](images/1501.jpg) · [1502.jpg](images/1502.jpg)  

[1503.jpg](images/1503.jpg) · [1504.jpg](images/1504.jpg) · [1505.jpg](images/1505.jpg) · [1506.jpg](images/1506.jpg) · [1507.jpg](images/1507.jpg) · [1508.jpg](images/1508.jpg) · [1509.jpg](images/1509.jpg) · [1510.jpg](images/1510.jpg)  


#### 9. 17:30｜ウクライナ国家サイバー防衛

[1511.jpg](images/1511.jpg) · [1512.jpg](images/1512.jpg) · [1513.jpg](images/1513.jpg) · [1514.jpg](images/1514.jpg) · [1515.jpg](images/1515.jpg) · [1516.jpg](images/1516.jpg) · [1517.jpg](images/1517.jpg) · [1518.jpg](images/1518.jpg)  

[1519.jpg](images/1519.jpg)  

---

# 13. この資料の使い方

- **事実を調べたいとき**：各講演の「対象・方法・結果」を参照し、必要に応じ写真リンクで元のスライドに戻る。
- **講演者の表現を確認したいとき**：別ファイルの「原文付き統合版」に自動文字起こし全文を収録している。
- **文字起こしを引用するとき**：音声認識誤りが多いので、写真・音声との再照合を行う。
- **独立の報道・学術情報と照合したいとき**：この統合資料だけでは外部検証が完了していない点に注意する。
- **資料の再配布**：講演写真や第三者のスライドには権利がある。社内利用を超える公開・再配布は、適切な権利確認を行う。


---

# 付録：9講演の自動文字起こし全文

> **注意**：以下は誤認識を含む未校正の自動文字起こしです。英語・日本語の固有名詞、数値、技術用語が大幅に崩れている箇所があります。本文の詳細ノートに記載した確定事項とは区別して参照してください。講演7は途中からの文字起こしとみられます。15:00の講演のみ、PDF内に保存された文字起こしをテキスト抽出したものです。


## 原文 1｜09:50 Windowsカーネルのクロスコンポーネント脆弱性

出典：`11月18日（9:50）`／文字数：16,466文字

~~~~text

カーネル内のクロスコンポーネント冷却性製造。

はい、委員長行為審判。

ハワイバー！

At first, I did not expected to find many. And they had already been studied by main research, and a lot of their work was already public. It also had a long history of hidden barrelude.

Is each year. I could use of research and the pages, and they shouldn't have become more secure.

At first, let's say it's true. Looking at an empty along the army or March But the way I just, might expect him and started looking at how it could be composed with other components. This is what it's trying to. And we started finding more and more about this.

Research. Now, let's take a closer look at this ability vector. So, what is AP? At least techno Falls accelery. Functional driver. It is a kernel, sign component, behind medium.

Api for network communication is required employee passing through, AC, For example, and application, create a sake and the length called API classifying. They're very request. Let past, who empty it. Beside, I'm not easy. Windows also support unizaki and higher. And we pass issue will just call driver for progress, family.

Compassive Packing houses. For hydrocy, and we possible request to actually be some inner system.

It also empty and TCPID classes entering company devised player. We also use the LT API directly. This gives us more to overview as I've shown in this diagram and application can use builty API to send something who hasn't already too acting. It give us much more control over the parameter.

For example, we can call antique file the very We can also use the state entry to pass a transparently, some type and RF parameter to SDS.

One. And at six, This way, the same, I made some history and the TCP So, this is basically as coin API with lost parameters. Is I specifying adjust memory. We can also provide just called device pay when creating

For this.

We can say hi-Old, CTO to it, to perform different operations.

Fine. And the honey also will advising the iot to Zaki. Now that we understand the functionality of Andy. We need to understand in marketer to find our BLC.

Depending on the smaller he had even architecture. The first one is it here, right? But only UC adjust family type and protocol.

After every hand, over Christ is forward to a political engine port level based on adjust battery. The second one is higher. This more is useful. One of the decisions forehead is provided Also requires of your father poi path, but in some case, every almond, specifying transport device and the center required to it.

It is maybe useful easy.

It is too small and it is. A different is used. It is small, the practice, depending on the mobile.

Gem is used for elbow markets and application.

Now that, that talk about something acting.

Education. First video, that's why it's 10 day call API has fine. And What doesn't it? Do you need some creation?

It also has a filed aperture structure into the kernel.

I shall cure the saki handokman to fight Archer. I feel that most operation are handled through this point.

And transport information. I will only follow the important fears.

The second floor represent the current state of It has a big form overcome. The second one is the TBI service break.

Device. I showed you this type of Is red hair anti support? The last video is for information. Is created with. Eddie structure. But it's okay. Is called everybody's information to open a transport device. And how do you, how did you the operation?

Many Christian can be performed.

Next, let's look at it. We can issue a fine IOCPO2 and perform. You will buy them and use create file of. It's looking fast. The device for information. And the edges is passion is 10. After that. Is we all created identify after? Information. And they use it to open a transport device.

And in edges handle it and on instruction. Finally LD positive, finding us to pull driver for process. Next is the economy, Asian We can also set up honey. I'll see you again. And he also use iop air file to open an transport device and the create action fire Archer.

Finding empty small head from the information and reduce it to open. At the same time and the Creator companies instructor to store the final Archer fight handle and the relative function information.

And descending, you know, IOP work is more device to process the convention request. No, you should have a basic understanding of an architecture and the workflow it's time to root for about this. So question is start. The most alphabetes place is no attached service, iOCD or

Boston passengers were running this IO CTO handler as shown in this one. The function highlighting yellow however it's okay. Service has already been studied by many research. Much. So designer basic your head over. Are there any other overlocated basis?

Have affirmation is a low label, transport driver. After taking a cross, after this suggestions, I noticed something interesting. They open and very simple.

About every to the driver, we identify several buildings itself to me. And for a few day,

In fact, almost a review, I review have a previous relation, there was surprisingly Most of land for a simple fact. Such as missing lens or interject that's legal access. For example, when a UTDx data from FD, It is that really use family and power from the upper Leo without further Administration.

It's that use the size specified which is my how much they are is equal. However, TDX does not never mind last, the equals buffer is large enough. This lead to our boundary.

Many facts, but that was not. As the findings, that robot leader and Canada select. I want to be something expected. The X is.

Wonderful Life.

I found that it's good. It's 10 service young people. Thanks. I will show how we can assemble different shampoo to create in the textile basis. But first, not every device can be used as such as To use to use analog device. The device first has two passenger check My ND, query small information is sent an eternal iot certain for device.

If a requests it I need you the device as a very transport So the next step is to find a targetable device. Here, it has the different devices to C. Equals one has the check.

Several devices passeship, but tool will then call my attention and the PD and the ice. We can join these can support device as pedager and combine them to build people service. The first case is the name. Legacy transport device, but it is it's not useful by MP.

However, is can still be accept as a very transport device by many Bitcoin negative heads prepared before. Passing is to negative. And we need also, expect us has already had already Let's go. A net VT is used NP, being able to pass down the road and a subject may be easy.

Please make the much more powerful in this past. For example, Buenas, we eat handle a require it takes and the Bell's name from the up here. And empaths name is not better than before passing his stuff.

Let's be doing. This is the first example of how conversation is paying attached.

Oh yes.

Actual light. Yes formation.

Most sections for driver will return. However, the is now not a portion is called and that does not return any support. So it's tedious is very good with me. Next, let's move to satisfying. And they choose different period market based on the TTI service, like,

And he also said, I also as a check in a create option.

Case. At the open a device for kernel mode without setting, I will possession. Now, let's see if you like major inside and yes.

Is check whether I was check.

In this case is,

It is almost live in the exit, check in time. As a result, the exit chip in a DS is attached. Is it in Creator? Pretty just by Arcture? Now, back to Eddie at this point, we have a privileged as biology dislogram in every and one But this is your internal reacting.

So here you cannot use it. This is where a bigger handle company. It is an RLC or provide by FB

At the call, open up your bike point to cover images, in the endpoint, from canopergy, into your username. Is a Nintendo Encano is At this point, we implemental to transfer purchased by Archer. This means we can say our city authority. However, NDS case the adjusted firearm is privileged. We can now send privilege and the ice.

This game as his school, are the main only feature and more of this will prove four bucks. It's composition maker. Let me do this couple of my new release.

You can be able to transform project. The last one I want to mentioned is Is 40 *. We can combine his way up and I'm going to discipline. I know Jessica to even my different time we can make the same subject us transport device inconsistant.

This type of people why is such as And, Doing something creation every following and open up negative device. This next BP is a very transportable, nice decorations. And we said buy a requisite.

Nba and handle real request. This week. Okay? And the file handle,

Language and require to F in. At the opener devices, this time, let's Tc transport device. It's weijo by TDX driver.

The store on GTA is biopia and the handle.

However,

Whatever the heck all come from? He is. Handle.

So far, most of it is fighting as the American box.

As I mentioned earlier and decorating such as biometer equalizer economy, The user. Who answered just poor devisory. This time, let us know how easy find senses will drive popular. Inside Arabic approving head, dog and use our open Audible identifier. You can see us requirements make smart a lot. This is No more.

Please give learning hetero, Maxima SS allow for code. It's also use the GPS service to choose amount.

It's also he telling the SERD of a new hand, dog. For not functions for advice, of course, as enchanted instead. So, every coordinator of example, At this point, the original is handled me and only has three places. Happyland cover the edges by after a new incidental because you use a small is used the new handle green.

However, if Russians Paul has EOTPI service, These are different here. And the query handle create a name handle with next month, allow and the kernel. I certainly resolved and this request as coming from the kernel and create a new handle for you for SS.

Capsule. This Sanskrit. But after testing over very deviation support only and GS made this navigation, I also could not finding useful while CPU and the ice for LK. I can't stuck here for several days. But after this thing, keep the ball is called. I can't act with a new nature.

We can first point a symbiotic, like the ice. It's open up. It is called mice. Is used.

This time we point it to Mark manager device. It does not need to be a variation poly device. Next, we set the bind required to a socket. Because of the pope, not point, not married to have the open at 900, the ice. It's encourier, fire Arbitrage, and the handle.

By default an opal user only has generic basis with an allergy oralysis. At this point, we send the empty query handle iocq.

Is like to tell me the access. In this case, the frame came from a DS. Sorry the value is legal. Is called open Arbiter by pointer with curban and the next market. As a result, we get a full access, handheld. In fact, we can do the radius about it to other devices as well.

Now we have a full access handle to Barnabasu so we can extend any iOS secure to it.

This are many. Many privilege such as Queens, creating and deleting account.

Point operation. It's allow us to create a persistence guarding almost anywhere the target. Needs to be a value. This mean we can with some reason I can't do another part.

This enjoying, We can use this equal to create so many and overall is And he is.

African-American studies of a concept. We can make service your power custom view from the fixed judge. Here with hijack. We don't make yachtra the service to gain network service.

We still need to move up system. There are many ways you do this such as using, a potato style, technical or an R member to get season privilege. Will be careful.

I use the normal user to run and it's probably not to fight H2. And unemployee to manager. Que sister.

I guess, is that?

The espocha nisulado November Parsha.

We can do stock market to possible one device together. Is open the door to even more about 80s.

So, how did Microsoft is? The keep hesh was 90. Active query handle Is now always used chorus excess law. For no more El Pas. This is Singapore. So the chorus original permission.

After that is principles patient. I found it another composition last kids no sugar. Okay.

Use IOPA file to open up device. It is the oldest nasty. I will post a leadership. This means we can change it a hockey people minding and the sake incarnation. This time we use a setback here with file instead of devices. Let's go buy. First, we point us body but yes, and a binder socket.

The TDSO is remain evil. Next, we'll be pointless invalanche to a file. Plus, the start is a privilege such as sensory too. We send a couple that required to azaki. Andy then use the specify pen as a check. Okay. And open the file. Because it personalities alcohol statistic, no user as a check is perform.

Please give us an opportunity to final creation. The user on the file and authority control. Yeah, I mean this primitive ecosystem here. I use Microsoft Edge evaluation service by creating a great deal in any other therapy. We can hydrate a service to add the system.

And it's all here with the Red Bull. And hydrogen system again.

I got this issue was really important. Microsoft have it again? In mosquez the force as a check, correct is not set. So, the essential is enforced. But, And the intensity assemble with other devices. And a weekend, create even more of our specific. So, we have a sample assembling or However, Marcos Microsoft, always only passionate exposure.

We have a set of so we have finding new way to access. Then as example, repeat hatch, assembling repeat and support. About what years? Indiana. You turn into an app here.

They finally investigates a few months ago, they at all this check to most kids for pay any device. Not allow. This is to create Interesting have been present for nearly 20 years. Moreover, this logical barbies can be supported for your window, several, all the way to Windows 11, In fact, this idea is non-imated to just hold device.

We can also come ask every way. I will request from our No more. We set our into a fucking handle this required from our own Advocation. However, handle is to sati operations. We can also use a headdrop to Auto components. For example first then ioc show. Inside a deconn of sound function, cover handoff into its cause to it.

It is very And he learned for all the required to the next one for further processing, This is really small and a high formatics. For example, this is the functions to hang on PMP request. His heavily is easy to overlook by looking for boxing IOT can actually first grade we can, which is copy.

Next, we can see like, every accessba addresses by object without holding the dark, it's been free. Part of FD, is still sfc8.

This open up a much larger test service. Sofa, we have found many obvious and service. The next question is. Can we use them for sex scale? Who is Wally's? Who your folks are? Let's privilege like a behinder.

Most device are also in accessible. And we can have you stop doing this. So again, a step is yes again. So instead called However, ETI and Unix and accessible property please, but they are in Asia with acne candidate to separate skin. All the Rosaki. So at TCI also, SS go about it.

Found us candidate. Finally, that's okay follow. What else can be done? This idea is running 90 to 80. It's made also apply to our drivers and help our even more And our ideas look for drug policy. With that, I will see you on doing another comfortable device. Not as secures is made sugar and expected behavior.

And review our patients. Take away. Researcher. We should not look at driver and I said, isolated. We should also look at how it impact with other Also, pay cursor, attention to equipment. This is after, these are very common. Heavily ordin component against your high bark. New ideas, new perspectives can be of cover up here is This is an even more importance here AIRO.

Search. Yeah, very helpful for understandably and adults about

In fact composition is forming power story. This is much more task. We all should a detail in a future post. Thank you for listening.

Uh, we will take one question if you.
~~~~


## 原文 2｜10:40 GitHub PoCの公開・流通・悪性化

出典：`11月18日（10:40）`／文字数：5,891文字

~~~~text

Let's get started with our next talk.

So you have more information. I'm feeling the life cycle of managers and let's just enforce AOP. You see, Please welcome our speaker, real ski is,

Level.

Que.

Anything I think.

At home.

Out, they'll do this.

That eyeball.

Emoja. De la.

6 年で区切って分析をしておりますえ、最も多く観測されましたのが、cwe の 434 の開発ロードの脆弱性でございました。で、こちらどういう読み取り方をするのか正しいのかと申しますと、CW 434 の被目的がいやこれらの制 W がいつもですか？

自分に対しまして、大体 16% 1。7% の確率で僕が実現するよというようなものになっております。逆に公開される新聞にの中でも少なかったのが領域外書き込みであったりというポイントアクセスのものが観測数として重要な力。

では、AI ってない。以前のものはどういう傾向になったのかというところで、2022 年から 2024 年のデータも含めております。あの、同僚の傾向を示しておりました。えっとインジェクションであったり、またえっと領域外活動となってなっております。

つまりですね。あの AI 時代も通してストーンで色っていうものは変わっていかないで。なっておりますので、その需要とまた僕の先生のシェアさ、こういうゲームの直結などがこちらの件数に現れているのだと考えております。

次にですね。あの注目度の高い cve のタイムラインの代表的なものをご利用しております。で、多くの注目される cvd の中でこのようなタイムラインに大体この 3 つぐらいに誤差があります。

ある 1 点目ロゴ 518 にもデータしていると最初にメーカーであったり、おしっこのデータですね。お新聞の記事が公開されまして、その後ほどに nvd が公開してで nvd の発表トリガーとしまして大体そうですね。

1 日からこの早いものですと上の例ですと、1 時間 2 時間程度のこの程度のスタンで動く動作をする顧客というものが公開されてくる構想では思い出しております。

Nvd の公開とお浸透の公開でステータスが止まるような状況です。じゃあ我々が集中してきました。僕の中にどの程度なものであったりのものが含まれたかというところをずっと説明しております。

で、2 つのものとして分類しています。のが、えっと短縮 URL で答えて。

で、こちらはですね。えっと殺で案外インフォメーションやっていくようなものというのが注目度の高いものを抽出しまして、グラフ化したものですよ。注目していただきたいのは、上のタンク URL の点数が 2024 年が非常に多かった。

25 日 2016 年の減少傾向にあることです。ま、それでも第 3 次試験で 2026 年 137.5% です。こちらはハンガーに設定繋がっているんですけれども。それが！いや、マリシャツなものはどうでもな傾向があったのかと思いますが、えっと 2022 年から 2002 年になるまで上昇傾向にございますけども、2024 年 2025 年から現れている状況です。

に関しては販売国の発表の後ほどに紹介をしていきます。で、今回代表的なものとして販売トップのライブサイトでこのような形として分析をいたしました。多くの場合、大体 6。6% 程度が nvd の発表をされております。

MVP の発表とリバウンドしまして、最大当日から 4 日程度に考え込む。犯罪のえっと反対に URL が記載された結果、発表が公開されましてで。に言わとしてということができますが、えっと 1 日からですか？

はい、えっと政治家になり公開されます。こちら前田 A なんですけれども、販売されたトップが返済される映画確認されております。それで、この平均日数が大体 1。23 日から元に戻ってると、100 何年後ぐらいにその販売ページに入りました。

という例えば、えっと特急ロット 5 というものが同じような水が入ってる時に全く別のものとして発表されるわけです。じゃあ、発表タイミングはどうなってるのかと申しますと分布を示しております。

え、こちらの枝の位置というのが nvd の公開をさせております。で、先ほども思った通り、えっと 0 日程度に集中しておりましてで、マイナスになっているのが、こちらはえっと年間の発表して発表されたもの。

で、販売のコップのえっとですね。変化をしておりまして。25 年戦争 1 回 Y というものが膝の使われていたんですけれども、今では第に URL ということが使われております。

この間何かあるのかというとこれで調べてみます。と、あの 2 階の前の方がアカウント登録が必要になったりとか、また広告が間に挟まるようになった関係で、こちら流動的に考えが変わったのではないかと考えております。

で、いかなければあの取り逃してしまう。販売されるコップの値段についてはどうなのかというところで、あの平均であったりする設置をしてみました。え、上に書いてあるように、年々販売国境の時間というものは上昇しているんですけれども、あまりその年数とか脆弱性の危険度に対して他の示していないような分析をしております。

何にそう関係者と言いますか？えっと販売国保制定している VT がですね。どの程度、その力を入れたのかというところに相関を示しております。ファイル数が増えるほど、またえっと実に住んで評価、コンポジションとか検証できたりとか、また手元を省になります。

そういうような場合に非常に高額になってきます。

あの楽しめてなかったんで、やはりえと公開される。この販売目標に対しては？廃物であったりとかそういうものが管理すると考えております。販売コップを行います。中野その TK 対応についてお話をいたします。

大体 7。6 ですね。えっと 31 以内に使いづけられていたです。ただ、そのような活動をしていかんともありますけれども。えっとも販売してからでその担当削除するま、新たなアカウントを作ってるような傾向がておりました。

で、ここは分析の過程で名前を分析したんですけれども、クリアマスキングをしています。もしこちらいただきたいのはこの右下です。右下に名前の近しいものか関係されてると思いますが、例えば単語の後のえ、この状況になってるとか、通知の道を追加したりとか、そういうようなことで、まこれはえっと反対者が複数のアカウントを作って取り付けているんだろうな。

というところを分析し。のえっと点数であったり傾向についてお話をいたします。今回分析しましたのが、そのパッケージを持っていました。えっと工事。なんですけれども、えっとこちらどのような攻撃が行われるかと申します。

とえっと最もなしのファイルを持ってきまして、そこのリクライアン S にえっと悪性のパッケージを含むという攻撃が発見されております。こちら後ほどお話しするんですけれども、常に分析がえっと 7 月に公開された時まして、こちらチョコポップという名前がされております。

で、そのチョココップについて、あの後追いですけれども、我々の方でも行政調整を進めておりました。このようなものかと言います。ということは 2025 年ですと S 6 というものがあのパッケージとして生まれてる活動としております。

2016 年のえっと最近までですね。このスターティングリストというものの、活動が確認されていました。です。で、どのようなウェブがあったのかと思っていますと、2015 年のですね。11 月頃からというものを確認しておりまして、有名どこの CD で確認ますかえ、その後 20 人と呼ばれた 10 月 31 日で 6 の活動が見えなくなりまして、この機械的ストの後で変わります。

て、2026 年 9 歳の有名な重大な住宅性に。ちょっとね。僕がまずは展示されました。で、こちらえっと説明機会とかどの攻撃の活動が行われてるかと言いますと、意外と少なくなっております。

これを複雑化しているとしましては、あのビッグハブのコップの構造の掲載あります。え、こちらはですね。あのはまだ別のお話になります。攻撃者がで、1 つのチームに関して他の方がですね。

この対局でで 1 秒耐えて例えば広い場合ですと、あの著作権の部分の事業だけ変えて、自分のポイントにとして上げてしまう経済をするという霊監督されてます。大体その 1度とかサイ軸というものがえっと 55.6% こちらのベルトこれぐらいの返済できてなっておりまして、他の部員で見ても大体 60% 程度まで。

でも他のポジ取り過去に公開されてるから、その展開しているような状況になってます。で、こちらなぜ返済をするのかというところは想像以上超えないんですけれどもまたですね。こちらの攻撃者のお言葉のように分からずに掲載することによって、我々の累積者側にも触れる機会が増えている攻撃者以外にもこちらの攻撃を広げているような状況がピントハンドになります。

で、もう 1 つの学生パッケージの確定なえっと丸屋のドロップの例を進めさせてください。こちらはですねにインジェクションするような形なんですけれども。関係のないをドロップする場合、また公式の場合もありましたので、えっと URL や DPS を作るものを中心でを。

判断したのが 44 点ございました。え、どのようなものかと申しますと。大体ですね。えっと本当に動くコップに 1 行とか 2 行とかのバリシャスラン、えっとコードを挿入するような形です。で、こちら天才の話とも関わってくるんですけれども、他のリポジ取りで公開されたんですけど、持ってきまして、1 秒先体制マレーシアスにした後に公開するというゲームを作り出されております。

実はこちらは実際に動く行動になっております。シグネちゃんとかでそのポイントを確認してもえ、ポイントマンを確認しても実際に動させる動きとして見分けることが非常に厳しい状況です。えっと分かりやすいけどもこのよう。

動きをすることがございます。まずですね。パイソンコードのようなものから、えっと自分のこのえっとシェルコードなどを駆動しまして、最終的に永続化するような流れになっております。で、こちらはですね。えっとドロップしてくる場所がですね。

自分のビットハブのところになりますので、URL としては制御はないです。またですね。最終的に行きますというタイプが映像化しているファイルがえっとマイシャスであることが確認されております。

いや、このようなものに対して、どのように対策をしていくのかと言いますと説明したものが先ほどもお話してる通り、そのような要請できます。最初にシャツのジャパンを集まってはをまた汚染されているパッケージ多分 2016 で受けておりますけど、このようなものもまております。

そして早速ですと今回の販売ポップであったり、えっとあったり、また用などを出していただいてでインフォメーションすると今回お話しませんでしたけど、プロトネイルなどの件数も増加しておりますので、そこでえっと確認が必要というところで、グラグラ調整をしていただくことです。

じゃあ、これを導入した時にどのような文字になるのかと言いますと、このような機能を考えております。まずですね。

で、えっとであったりさ、インフォメーションのがついたもの基本的にていただいた方がいいんですけど、もした目線ではこちら分析したいというのであれば、環境での分析を推奨いたします。

じゃあ、えっとまとめと今後のトレンドについて参加しております。えっと今回お話ししたいことをこちらの 1 枚のスライドに全てまとめております。えっと 1 番からお話をさせていただくんですけれども、最初にお話した通りで、2025 年と 2026 年 AI 時代が到来しております。

で、この AI 以外によって名産特性というものが大幅に変わっております。これによってその貢献を持った時に時系列的に呼びかろうとした時に、えっと公開日であったとか、点数であったりとかそういうものが異なってしまいますので、そこは分けてご集団を分けて監督することを説明しております。

またえっとちゃんと URL の閲覧も変わっておりますので、計感じが必要になります。真ん中を飛ばしまして、最後 6 番なんですけれども、私専門が脆弱性の取り上げて行っておりまして、えっとこの観点の 1 つにこちらの gith のえ、こちらでの公開数であったり、公開速度がえっと簡易的な重要しております。

で、チーム SS の BS ストアであったり、DP の攻撃可能性がまたできる公開のスピードであったり、僕の点数を教え、目標とした感じにした時に新たな取り扱われると考えております。で、それによってスコアしたものをあの我々の流出でもしておりますので、もしよかったらご覧ください。

他の文化ワイルドに対しての考え。ございます。で、どれだけあの動くものを作ろうとしてもインダワイドの僕が大量に公開されますので、公開にてと考えております。逆にですね。その成り立つポップ作成のポップというものは上昇していくのではないかという風に思います。

そちらは覚醒難易度のできるというものもありますし、その展開による。の方もいております。ですので、今後もしするとかを使用して。え、予測の近日のルールを作っていく中で、このようなものがあったのであれば、ある程度ご自身の設定であったり、とかちゃんの体重を決めていくのが正しいと思っております。

以上で発表終わらせていただきます。ありがとうございました。

はい、どうもありがとうございました。それでは質疑応答させていただきます。ご質問ある方、挙手をお願いいたします。
~~~~


## 原文 3｜11:30 Operation ShadowCommit

出典：`11月18日（11:30）`／文字数：15,170文字

~~~~text

My company is the only difference company, Korea and like,

Responsive in trying to call up or that source. Handscrew name. So let's try and want to be with me on this analysis, but saying, I give the pop Say I will talk about Shadow commune it is a two year campaign biodontist to North Korea. They use pth as their own timing.

For each one covers on a small part. So, those story in Our includes are those pieces. Don't bug me wanted to to help your problems story. These people have three parts.

This is together. We starts with the paper behind the lower. So today I will talk talk more about paper and Now, let's begin part. One is a crypto of taxes insects.

At first visiting, it was case. But many strategy of program. Sure.

Process. And for you, use for us. Users from point communities. This become their target list, they then 10 days. Is. The PCS information will be done. Target, they send January. They find to the pace of PC directly and install keyboard. In India, they still pretty At the bottom. Uh right no no nose and zero or inside the this is key point of obstacles.

How do they seek out there targets? First of the way, is to pack people trade, or triggers in persons and users. These people are paper long tank glitches and currents. So they have metal is It is.

There is no barrelation. This indeed coffee world or AI paperwork along has 737 parts. There's a three types of buy here, one kissing email advice and warm to 45s like a new additional this. Uh, learn classified from the habit picture. Free throw them. Apple is like the final glass methodist.

The teachers member list, they use the glass bars or SDOI and send the pitching to the members. It looks like a new version of a place or Wednesday, so it's hard to

They collecting the years of Traders from neighbors, the most popular. Why I'm servicing for you? They did not do this by hand. They may not Chrome expansion to products. Although rats is the expansion we found on the The name is pop and Magic lock, please remember the name to our UC of your favorite.

A hog that has a half an eye. It used the neighborhood puppet, apis to get full stand writers. This side point through the pi net, or pine mode for your puppet, on the right. It is of High Point Community with our 70 000 posts. Is very pretty old. Next, select a sand Disney images to this video, the emails, have anywhere else, the things that are very virtualized, personal immers and more.

Uh, first one print tends to be accusation. The level ends of the outdoor 26th and your vacation of higher password is Their names mean mom's fives. I sent you my mother father.

And the leaf line to.

Um, When someone says Donald we want to walk anymore. Boss email. You just pass all the protect Jeep. He's always. So as well, is already in email. The arrogate fire is a stroke of Fire with the script. Inside a street on the left have five parts, one little information, it has located and the level of address.

In this template in the account was got zero gay. And the level was talking about. To it almost and open 245. Here it was talking running. That guest word payload. Forward degrees of head to Updated task, and it is, Five is polite. Existing information is only once and then it is.

Uh, nearby from the Keyton Echo. They end with our test. They Oral polymerase. And joined our game. In user, uh personal access token or KD to open up private level because the level is running no one from outside. You can see This is the real Rebel. Oh on a red parties is the Bitcoin apparent thing to eat.

I can time is every 30 minutes on your fire means. Um, The impact needed PC is still online. The blue part is this information. It shows them into percent manufactured model, username memory and running processes. I think they active person use these information to checking check one thing. Yo, is this aware user PC?

Or on analysis has to margin. At the bottom test if it was great and so forgottenham PDF is not equal. Seventh Black Opera is the C2 solar force and the storage for spoon layer. If the impacted PC is, all right?

This is a river or neutral, they don't send a newer. They just changed the big concrete into RAC. Flag means Glover and comment. Plus schedule has called up 18, PC or download the same price as usual. But now the comedy is the last they modify used velocally used general, generally start of course, land one guitar.

Otherwise the left fire into the airport starting with on our table. The screen on your left, changing the back. So JJ had You know, that go is to look like a road cricket oil, but when you get lost, it is on changes and working place. Next, the paper to the beginning issue with the red.

Is written in polisher. On the right each other key. Uh, okay. Now Heroes are saved in your file for the changel of text.

Dates and time in the finding On the right. Are they uh, online integrals? There is one portal or four inch 18th. You can see what they have in which you can go back when

Almost everything within these was sentenced. The other final bory is killing cryptocurrency. They collect. What? They need to pass exchange chat are they called C phrase and work

From the emphasis, say the price are hard to remember. So people save them or fights many Korean sources, send them to them ceremony, Is the man. Every. And you can't see this on the right. Close, these are useful but Uh, window, ACS you have Uh, the okayers, yeah. We don't call with this there.

They spawn the tree. We found the current people account from, then we started to attract them. I'll let's move on to look at the horcruin. Part 2 is the shadow comic campaign. On May 23rd 2024. The next day, therefore stop. They have kept going for over two years from our morning laws, we come to 3000 380 victims This slides should intimize.

We put identify 600. Sorry, one of them. Biggest group is the crypto industry 214. There are socings from Or from the press. And one from low equals.

15. Summer objects were born dance, 100 30 days. So why didn't they use something first? They can hide in rumor traffic.

Most of you don't have to use in every Second. Is to make one account can make as many levels, and as they want, And the privates left. From outside. Last year, and I talked about a million. Okay, is taking it. It is our page for the other girl when they set up our lives, use the into their server.

Sorry. They can compare it with the baby parents. They use economics on the Europe, loving. So it is easy to open.

This level was used for two years from candy, cany four to twenty 26. Well, of course we keep picture. They can sleep.

This is the same level as to have two different times per hour version. Other lands, Allah. On the right. December.

Uh, close down. They were. They change the economy, and delete it after. The PC already checked on the same path. For dependers, the same address can Given totally different file and different time, so, Uh, in an investigation do not. It is best to check the Comment history. And they inspires to Los feature it.

It's how they identify victims. Inward state to the IP address is important, but looks at the top of the firing names are always trying to get it 192.168. This is our private Isis. In this campaign they identify maintains by local name. So AID, does not matter. They never reaching by Ike instead.

Pushes great, throw a top or install a left. Comes to the c2 server by Easter. They managed victims by Lego Warfraid, most of them are 18 seconds. On the right. They also make the quarters, then they had passionate. In other words, because are the 18 lists? There is a Halloween.

Cool countries. 38 things. Further Partners. The email or theme tariff inside. Point investors. There were other On the left, they pretend to feel Is that it? You're talking our client, if you don't stop really show you The talking about one second.

You said you can receive multiple real for, please. Build this form.

One years appear. The other uses of it. Birthday theory is locked, four-year-old privacy And also give the password in the button. A large part of

On the left is a donation. Receive Keep it only for their tax, get all deduction. So they have a blue. Listen to Alpha password Wars, happy child. On the right is a sacrified 4. Future strength. The interesting part is that is that it parties. Uh, other message. It looks like a decline about 15 Swan becast for the car.

They are they even made our new new year gift ideas.

And they pretend to be trusted cooking Korea. And catches. Are healthy how to England. Now, let's see how they Are you a cantilevers resulting? So, the sort of first keyword is automation. They used on anything. One last onto that install Builder from the Auditors PC and is having here out.

Is England embedded in lnk.exe. The off looks like a crypto passion is Strain high 100.1 or Document. Hungry is a word processor used with alarm in for kids. This is this natural shows when you move the mouse over the file. So, it looks like normal top part. The rear editing.

Mario on the bike. Has those things. It also it was made, right? Just buyer and North Street and the new Anarchy is They also sends kissing, Emma is bored of my This is what they are. This is their inner space in power. It use a total accounts in time.

One account would get blocked equally, so I think that is pretty impact. Body uses a stimulant apples. The software can has the targets in European, like, account daily, to cancel this thing.

Understanding law, email. And what's that part? No one was standing down. It was like um, Los Lunas is RIT infection and Daily restart and climb to the game. Why the land is These gaps to estimate when the land was used. On the last, the average section is about three hours.

Once they connect a four two, three hours somewhere, okay? Or 250 days. The last thing was in October 2026, it is still going on. On the right is the RS control pattern. We found in the RDP between. The windows higher is error bank. The exchange trading term is looks like Exchange to, I think it is.

It can be so the one The fourth is managing stolen a cock. They use a tool extension to log in his own cookies. Is it? Potential was made in the AI. With cooking is today need more one click and they are low weight losing as the aching. On the right.

Screen. There are 299 pounds for negro Oklahoma. It looks like something and equal to show how valuable is targeted.

In Marvel importance. They managed 18th Catholic is almost like Cosmon is

Is getting past KYC, with AI to cash up cash app, phone crypto, they must pass the exchange. Usually exchanges for photo or video moving your face, your right card. And this is a video and any from the optical AC, the person who ID and the mode is not a real big thing.

It wasn't a

Now, you can see why they politics so many ideas.

Or 6 pi word form from high from a pi world. It is farmer where based AI meeting you. They usually two main fewest videos.

You need to think about this. Filing of, let's talk about the object class. As I said, I thought we believe they are linked to North Korea. Spins from now, on come from our version, no one has shown then.

This is uh, thereby food, I think. Days from 9, 30 to 13 again, for two to three years RPM. About Monday mornings and Friday, afternoons. Always write the password in the email body it says Uh, if the fire does not open 70 percent of people, With the target's name in the name.

So it it feels like my fine. And we'll reply to use an account of all the proper. This is the Korean messenger. I mentioned people. I found a no exactly how Koreans work. Que hora walk. I feel hours top chart, just let drops by our love. Are there working hours?

Important time 79 of your activity is from 6 a.m. to 11 pm. The bottom chant to show you when they increase levels. This is not fitting. It is the attackers won't work mostly between dining and It looks like today. Contour is the servers in the morning and all day.

I think this is not happy in teachers in town.

Friday or no week. There is almost no difference from last name to something. They don't rest, even on weekends. Working every day at the same hours means it is not one person. Here is a team

They work as a team. Uh, we have already sold about six. All right. Let's actually so open it the same time in the, uh, in this video center at the same moments. They use the same 11. Up from their chat business and a lot of five more six people are are, you know, looking At the top line.

Remember can talk account it was?

And the problem is tension towards the watermezy at the bottom of right. Which is a chat between team members. Pink is not equivalent PDF gravity. Yellow is the arcade viral. Team members as the leader to make the marijuana. Earn it off leader makes barrier. The offers to on student other jobs.

Yeah, we're clearly divide. This is a game object group of electron pie on the side, With the

On the right one that shows. And the employee finding about business. Oh, there is also told Forest Middle cast in front candy to eat our Microsoft Edge updates. It was very certified means.

One. Big guest from other ship.

Here. The the game managed. Their guitar was on the left. Once account has been their first, most of the economics are 18. Thanks. As I said, one level is one meeting on the right, or they create a new level called kmfg. They stayed to apply. Slow in our Create our level makeup project along the lottery and stay to 18.

Or what is? On your veins inside.

Uh, I'll keep getting better since October this year they are has been changed. People now double dank fire more than people. So they are trying easily. That looks like sticker. In the first case, they use the same image twice or October. 22nd, this is a for November 3rd faced on ESC.

They are so stand on ultimita. Please checking. They explain. The strange variety by calling me about secure.

If you're in cat, it also said. We standing as a secure document to protect information. They use security as a secure. When you're wrong with the exa secured, documented viewers with those options in as, For ultimate.

Why, um, taking loose are at least window of magistrate, inside the EFC is decree into our back.

First payload Work. Light off airplane. It has all saying the important level of breasts are scheduled test. Um, it prospect general and best change patient.

On Thai. At this time, it came from robots. They learn the identifier from work where and anymore. So you have changing their tactics That was shall not coming up to your campaign, right? Of course. They use guitar. Okay, sober on my very fast master storage. They occur 19 minutes past ending the AI.

Behind it was a lot or by our objects people. All days before you're well and they work install hours. Everything, I think the past were pieces of the picture. Staying we Is together and shows the people behind them I think will be now to watch. Overallising. One last a lot.

I never speaking English but right. So we are not hanging. I want you here. Please send your attention to my email. For everything, like, Thank you very much. Thank you.
~~~~


## 原文 4｜13:20 GPUネオクラウドのテナント分離

出典：`11月18日（13:20）`／文字数：23,736文字

~~~~text

Hello. Hello everyone. And thank you for joining this session and thank you for having

I might look at Shinski, I'm the head of your sister. These research is co-founder City Hall CEO, who didn't arrived. Over the past few months, we've been researching the security of clouds can be more developers than how they protect their infrastructure and how well do they separate customers from each other.

History of how we got here. They have security issues. Then we look at the research from two sides. First, what an attacker can reach for and then what bank customer can reach from here and server at the end, we'll go through integrations and what customers can check on their own.

So, let's start.

And then computers Advanced. We got smaller, but companies needed by just one computer, they both dozens and then hundreds and all of that.

Us and keep everything running and running the infrastructure. You can a large government. So then calculate on a possible during power. Instead of running all the infrastructure yourself,

Operating the physical server and the data center. So customers now can focus for the application and use more capacity Hey, de la ground shift, okay? And we need weeks equals the fastest growing applications on Earth and suddenly every company wanted to train or running. I'm always and the main floor compute 13 And the problem was the GPU much faster than this is like and even customers using the large global writers that struggle getting their class they wanted.

So companies started looking throughput elsewhere, And that's crazy. For more providers to make the market. And when declared so some companies went back on-prem and they're will their own GP clusters in their own negative and others rented shoes from any kind of provider called

Provider. They weren't out to GPUs in different ways. It could be a whole variable server. It will be a regular machine or a container or just an inference point. And they became super popular and money for him. Today, we saw premiums of dollars of peers with this nail clowns and family grounds at the end of Market more than hundreds of billions and surprisingly is companies have been finally quite recently and the old ones you see here, you should start the companies or document field in their clouds are already and many companies implement Which previous question.

What about security? Everything is okay, super fast by young companies and small things racking up introduce as fast as they can. And when we provider is getting capacities quickly, security, reviews and isolation testing and for behind So before we doubt into, well, you found, let's look on a few reasons why you can difficult to securities.

So, the first reason is the technology. Hbc which stands for high performance on beauty environment. And also from Enterprise data centers, In that places you training a single processive environment. And putting the same technology in places where companies don't ask each other. And share this game infrastructure is likely because problems and on top of that hypershires spend years of getting their own isolation technology and no clouds just didn't help the time for that.

The second reason is the technology is And nobody has a cigarettes. Assistance, like infinite band and storage systems. Like, we're cutting invest are fairly new and documentation may be lacking any comparison regular clock security has years of research. But for the technology we're focusing today, there is almost nothing.

So most things are learning is a go Desert. He said finding great. This is much cheaper today. What used to take extra weeks now? Takes days and it's much cheaper. And quickly. And finally, the pressure to create a bus quick. Every new server that is upper rental is a server that the customer space to use and security based time and so long, impulses.

So before we start with any things, let's see what execute server contain. So we know what Let's start with the serving itself inside the new server. There are genuine CPUs, usually one CPU, Perfect Portuguese and we have the operating system that comes in the drivers and some monitoring agents such as Prometheus and applications.

For instance, we have Lama that is used for inference. And underneath it runs a small computer that is called an EBC It is used to power the server and it can be several on an off. Open the update, we go back, don't worry. And we have the different networks that are committed.

Just one server. We have no concerned traffic which is an accomplete I run traffic, from inside education, out, connecting the server to the internet. We have the distress traffic between giving servers over a protocols like infinidad, which we talk about later the server also connects to storage systems and also we show you that it can other server of the support notification is And the PC is connected to the management network.

Next other VMCs, Or father service and usually routers and switches. Each of this connections is a fast that we're using on, so that's Positions. The first one was from the topic internet. Without an account services were exposed in one information to return. And the second one was from. Inside the normal tenant, we rented service inside providers.

That provide the network and start looking on things there. So, let's see what we found our data. So the first thing that we found on the outside was an exposed GPU monitoring anyone. So almost every GP cluster runs and media ECGM. Exporter is nvidia's official open source too. It reports reading of the CPUs with different statistics like the host name of the server of the GPU model, they affiliation and how much favor is being used.

It doesn't require any notification at all because it is meant for the internal or ignoring. So, next externally is information, is useful for attacker to the finger, print the server and macro organizations owning the export server. And also we have P graph, which is a divided rule built into the Explorer that I just show you.

Uh, it just shows um, for developers what's going inside the program, so debugging too. And it's meant for developers but here, it says on the same port as the matrices and it's okay to anyone. And that's a motivated. We found. If an attacker sends too many breasts to the Department, endpoints that are so memory is growing and index or the crashes GP monitor includes garlic, and the pressure can slow down the server.

And, We scan the internet and found over 2000 GPU servers with this gen exposure open and containing over wealth. 1000 views, and those weren't all cards. We saw the newest introducues out there. Three 300 education. 100,

Kind of, Um you saw the voltage bar Lambda Northern Ocean in others and most of the time it was a medical customer with schools did. But also sometimes it was the provider itself reported it, the provide us and the security things, helped notify another persons. Including some interesting. It's the trading talk about And okay, let's move to the second case, which is from the internet.

I already mentioned the MC. Let's focus on for electric. So because the next defining C, I want to make sure everyone knows what it is. So again C is a baseboard management controller, a small dedicated computer with almost every server. It's like a computer in a computer. It is always on even when the service is powered off and he brought the operating system.

And for the DMC you can power machine on and off, you can open any remote console and you can download, yeah, you can change the book order and you can refresh the framework. It's a super sensitive and strong component. So we're drawing an easy is essentially control the system machine and host basic security Solutions.

Just can see because it composed the humor a compromise and survive whitening and reinstalling the operating system. So it's below the operating system. An example. Uh, it is on Delta's, hyper interface eye track is there's B. So, the more console let's administration you see the screen and use the keyboard, almost as if the standing in front of the server.

And there are two common ways to communicate to the beams. Um, which are itemi nodes issue. I be my protocol.

Can use it using the IPM app scroll. Jesus CLI and red fish is the guy that uses Json object GPS and it's much newer. It's more secure and sometimes adds more complicated.

It was never fixed because the problem is the design of the property itself. And insurance. The basic gives you the hash of the password and 21, who asks, of the past line and we both try to guess Advances So first, the in factor opens has no credentials and they ask you AMC and to organization and they suggest the algorithmic reviews and then the next agrees and sends that this session again, For example, the user admin and they also send a random number and here is a problem, the BC replies with its owner of number.

And this hash is made from all of the values that Of the diodes that we just saw here ended the administ password some normally the climbing now proven know that password, but they are just stocks here. So, the BC is the password to anyone who asks, And then gaslighting this password and try to ranking offline.

Okay, so the second Journey, our PMC is the children will be reachable over. So, you have a link here if you want. And okay, so we discovered all over the 36 000 itemi interfaces that are exposed to the internet and how about in terms of them the past attach using the CD that I just showed you and it's matters because nowadays make offline cracking Cheaper and easier.

And the next version was how difficult was it? You crack and recover disposal? And they also equal password like administran that we all know is mostly gone. And we found it only on a few hundred servers, but California Pastelo the Paris share with El Castle. So since November 2019, Super Mario World, which is one of the largest server, makers Jeep Symbic password for each server and for super micro.

The password is 10, uppercase letters printed on a speaker. And it may be look how to crack. But with the hash from the IPMI flow that we just talked about one server with agibus can crack it in about an hour. I don't I know is HBC. It's even worse and it's a bright as.

Of course, the password is only eight factors 2016 application letters and magentes. And that's all and on our lab with HEB used. We were able to crack it in about 32 seconds.

Over thousands of servers in these servers belong, universities and Enterprises. And we have seen with more and more servers exposing idea. Bye. And here is the disclosure representative. Consisted and produce letters. And also I'm sorry about the resolution here. Found that is ready to go and for money exposed HPI login.

We don't identifies. We notice the delayed with a Renaissance asking for Bitcoin. And I want to remind you that a compromise of the exists survives and operating system. So also it's very very difficult to clean. Platform it uses how it work in customers, but Nepalz and e plan can obtain your list.

Eh to the next section. Over a session. We focus how we were able at the regular GPU and circuit breaking updates for paying inside and everything. Here, relies to the money on standard relented service. Which is a researcher specializing, and in this picture and they insected quite delicious but provide us And raise it then by different categories of optimate security and rank them by tiers.

So our first case at a management system is around, servant, stand, starting with the box. So, we're in the server, a global HBOs will receive and hold physical server and that access to the operating system And we permit consider. The customer is operating offering system as a regular disease and server.

There is no provide a hypervisor That. You can go over an easy thing and es root be controlled a kernel. And Was also very fast but the networks and the storage system around, it may still be shared and later this several will change hands when we finish So when we log into our login oriented server we have something interesting.

The MC isn't featured on only over the network. There was a local path called kcs, which is short for keyboard control style. It's a direct climate and between the CPU and the big doesn't require any more. Because again, people, physical connection needs side of the server. And he doesn't ask for Paso, he was Because the BC should trust.

So even uh if our server would not reach the main C network and usually the MC and the server seat on separate networks. We can skip talking to the PCS

Is the right command. And we got an mistake or access to the DC and we could do whatever we want to. So we've executed the ideal component that we can press and we were never expecting rigid from their because again they see on separate networks. But apparently you could there was no ACL in or along it and we were able to access and get a information using relationship voices.

In other received season, the same submit also income information in in total identify over 330, pencil for several from several vendors, using their edition points. And that gave us a little inventory of imsis. Whichever from a rendered Server. And that's not enough, because to our surprise we could find 14 out of subnets in a row.

Critical, infrastructure and nothing blocked us as a rental server. Just trying to trusting.

From reaching decor argument that Became more serious. When you look at the credentials that we have extracted. And we expected the hash of the super important season with a Broadway earlier and all of them used the same Factory equal password again, the 10 after his layers. And we also found it.

Also being seas have shared management accounts, so either provide a reuses and password for these accounts. One recovered paso and effect. Several machines So summarize. We had, I mean access form of BMC. We were able to reach the outer bank management Network from there, we are able to reach browsers in switches.

And also, we were able to reach other ten season and again, correct their password because their password is in formats, that is normally easily. The next case, focuses on the high speed, So, This case is on a different provider which you're giving anonymous while the theories will be open and we rented everyone else server with HTTPUs and people's connected to share infinite network.

I will say, what is independent in a second? It's high speed protocol. That is connecting energy. Internet and the east coast connected to served inside other servers. And spread across negative and several servers. And the sermons need to exchange data fast to keep up with the GPS because the GPS are always working and they're working fast and sending all the data through the usual networking path is slow and the city just can be done.

So we have RDMA which stands for remote, direct memory access and it helps to reduce that over it. Hey, normally, when my machine sends her to another investment, the city and how do I takes off the database, the network are the application memory directly and sends it.

And that's a big part like me female is so fancy and in a few minutes there are a few components that played the hero. First of all, each server has something that's called HCA HCA means host Channel adamo. It's maybe the network card. And also, we have this sub ad manager that calculates the routes and configures the fabric, It's like the brain of a fabric, you can call it a phone book and the switches for forwards, the traffic, using the rocking tables that are Stored by the second marry.

And the subject manager keeps it. Right. Click fabric airing machine by name how to reach it and reaches are get the apart. And it looks like this in practice. So one query gives us the machine. A it's a it's and passwords as exactly how to reach it. You don't need to memorize any skills.

Don't worry. It's like a book with everyone names and how to reach them. And you see that has worked in total that are supposed to keep them in its apartment. And the first one is the picking Diggy device. If I bring into partitions, you decide to be partition can send data to each other, like a VLAN and each member in the partition.

Hesitate remember can be remember so we think of anywhere in the also a member MBA, Olivia that member. So it can only talk to full members. So here in our case, every tenant set in the default partition, which was the FFOs as a full member. So our item server same data to anyone because it's set on the same position and add full memberships.

The next key is the SRA King. And there are two ways to read and change the fabric. The first one is to ask the subnet manager directly. Again, the subject manager is the brain of the fabric knowing the SAE lets you change, its records like to removing another machine from a group.

You need some dog food and the second one is the subject manager even set back into that are called SMPs, straight to every switch and adapter. And in this provider, both ways to work. Open first, we ask The. And then shoot me directly using the SMPs. That's what the hiking host and IBN discover boom.

And then we ask you to submit manager and it also answered without the key. So from one right hand server, we see fabric is And the third week then he protects who can configure the words or switches configuration? And the empty was zero. And so, if I would accept it every change, if we send, we can change any buildings settings and even shut down ports or anything other than work.

And the essence, besides,

And so we stopped at one side and manager with the highest priority, and we could take over it on cabinet. So whoever runs this happen manager controls of the routing. For example, we would cut another customer service off. From each other and stop the training job or equal that servers of our own to their private partition.

And before anyone assumes that the providing is something unusual, they didn't and on NTD is a bonding organization. The defaults are also executed so MPS, be false Museum and the group and the vendor. It sells says in somewhere commandment and SNP and S and key are also fixed to one, it should be Secrets.

Sunrise. They provider set up. Our engine box, we had the ability. See everyone send SMPs. And directory queries that map everything in the traffic. We could reach everyone. There was one shot partition without any independence and we could control the fabric in the essence can set, are not sure and we could also sabotage or skilled drop antenna traffic, a train run or intercept.

A model data, entrance. In our third case, study is also in a provider. And in this case, it had serious problems with this storage season. So AI just came out into service on the same guy. And all these serves in the Chinese, And also take once and you can copy on this data to every server because inefficient.

So there is one shot taste that data sits and every server is form. And in a hypogen customers.

Technologies. And December in each customer, so each customer will see their own files. And they provide the EU is to wake up. And wake up is a high performance power at 5cs and bits for AI and City clusters in its recovery losing air clubs.

He says enthreat across the service, so cannot data site and the only thing keeping them apart is how we carry is configured and that's what we you can do next. Is speaking to organization in and each organization is a tendency boundary with some users by System of education and Egyptian.

And there's also the special route organization which is the default and the organization is the permission boundary and not advice system. Okay. It's important to remember. And in the regular, in regular organization. You always need credentials to mount the file system, but in the root of option setting, that's called also required and it's off by default.

So, our fight system had been placed in the organization and root organization required more education. So clients were able to reach lest Network mount another 105 System without any credentials. And that is where the weights data set checkpoints and training outputs sit. So, let's put a few case, studies together.

Sorry. Okay. Swan a dementia in plane. Our server can reach the algebound. Now I'm going to start Network it. Holds the routers, it switches and the BCS, and the Greek structure. We also discovered that the AMC is used e-fortogramicrol passwords and that means control system and surviving the commission between On case 18 and fabric.

Every key was in zero and everyone shared one partition. So we could map the fabric, reconfigure it and intercept after traffic. And on case three, they should storage ten and five systems set in the organization. Out of their response. So here tenant isolation failing, three different layers. So, how can fix this?

That's a good question. First, let me see. Let's start with the local path, we should. Uh, turn off KCs. So, the tenants over the system came down the MC of our PCS and to do that, it depends on manufacturer. So on there, it's a buy setting on Intel words at DMC policy.

And this is the most common finding, uh, that we've seen inocal providers for getting to disabled. And if also you don't use HDMI over the network term it off, since we showed you again that secure. So you should use redfish instead. Also isolate your network customers should never reach me an interesting and using a password between game CS and change the password.

Uh, when the server is changing hands.

And from the ATM and fabric, you should be proud Keys from management changes, prevent the deterans can change, uh, settings and also management requests. Because Nvidia offers everything configuration just for that. And also he's he's stop standards from changing the fabric, but politician, it's not them from talking to each other.

So we should give each them. At least on partition and don't leave everyone as remembers on the difficult partition. And this is our hectic. So the first line you set everyone in the different partition as in members and on the next slide of the next line. Sorry you give each.

Each end partition and then you would like the changes. And how do we protect the shirt storage? So we have three steps. Uh, first movie each customers its own organization. And, Being outside the root organization means that logging is required. So I'll do customers, can mount, can't mount it anymore.

Like maybe before and second turn body looks on and then set this block somewhere. Uh, so you can investigate to open the grid or change. And most of this is the providers of job, okay? Provide doesn't need to keep them at apart, at every layer. They need to reset everything between tenants and they need to keep testing it over and over again because one update can quietly and isolation Customers can fix the provideos of Network but I'm not Powers.

They can check the environment before putting sensitive data and work on it. And the people from semi-anises wrote a great tool. That check configuration of most, the things that we talked about and other use cases as well. Check it out under the skin, I recommend the running. School, if you are using enabled.

And also, We've collected this risks and others that in capital today in an project. It's called the top 10 member and AI business and the security rises. It can open source and it was created with over 20 partitioners and leaders in the field. So we can scan this QR code and read it and learn more.

And thank you for doing this session. And we might have a few moments, no questions.

If you have a question please, raise your hands.
~~~~


## 原文 5｜14:20 ManageEngine・ValleyRAT・AtlasRAT

出典：`11月18日（14:20）`／文字数：10,110文字

~~~~text

よろしくお願いいたします。はい、それではえっと。させていただきます。えっと今はいえ、ご紹介いただきました。けれども、我々のセッションではですね。えっとこういったセントラルの学用サーバーからえ分析を開始し、それと他にあの日本国内でよくえっと今あの配布されてるバレーラットです。

とかトラックというマレーオンに集中にあったというところのえ、全体のえっと分析結果についてのお話をさせていただきます。はいで、えっと初めにちょっとあのえ自己紹介をさせていただきます。えっとこの 3 名えと上がってる 3 名のですね。

全員最奥インテリジェンスチームというえチームでございましてで、体力については次のスライムでちょっとご紹介させていただきますが、主にえっと競技情報の収集と分析というところを行っております。はいで、えっと弊社の中ではそのえっとトップサービスが提供してますので、まそのえっと収集したものをトップサービスにも活用するというような形でえボディです。

はいで、えっと今回えっと高齢させていただくのが、えっと。名前はもう先ほどお話ありました。がえ、私大島とえっと、こちら前田、それとも次のえ 3 名でお話しさせていただいてます。我々あの、まだまだ新設のチームというところもございまして、あまり顔が知られてないっていうところもあるので、えここの機会にね。

はい、存在を認知してもらえればということで。

9 月頃にえっと多く配布されていたマネジエンジンのエンドポイントセントラルの ums エージェントあれを配布するという攻撃活動がえございました。はい、このフィッシングのその C 2 サーバーと言います。かま、この場合はエンドポイントセントラルのえっとサーバーえ、これはあの正規ツールのサーバーですので、この 3 番を起点としてえそのサーバーの分析をし、そこから新しい他のサーバーを見つけける方法等の追加分析にするということを行っています。

でえ、その結果として、えっとさっきお話しさせていただいたようなえ、結果をえっと得られているというところですね。で、基本、弊社の中で今取り組んでいるところがですね。こういった攻撃者インフラの分析ということで、質サーバーに調査、えっと追跡ということをえ主に行っておりましてえ、そういった活動の中で得られたえ地点になります。

はい。

というものになりまして、えっとまサイバーインテリジェンズ & オペレーションセンターのえ、略称で再現できるというものになります。で、えっとこちらにつきましては、我々のその今えっとやってる。この最近インテリジェンスチームというのも基本的にこう cti えっと情報を提供するというもので、フランスしてソックです。

この 2 つを組み合わせたえっと高度なソックサービス及びまえっと cti え同期を制御する。そういったことを主としているえ、サービスになります。はい、というところで、えこの先えっと詳細のところはちょっとこの別の電話の方にタッチさせていただくんですけれども、えっとお話をえ。

ま聞いていただければと思います。はい。はい、えっと。では私の方からはですね。ま、本日主な調査の内容としては都心の調査とまマリ側の解析がありますけれども、ま前半部分ですね。あのご浸透管理の内容についてご報告をさせていただきます。

はい、まず今回のですね。調査の起点となったところというところで、ままず、マネージメントこちらはですね。えっとアイテム用端子です。とかポイント管理ほとんどですね。あの機能を有するえ、正規のえツールとなっております。で、こちらはですね。

ま正規のツールではあるんですけれど、もえ攻撃者側も開けをしてるというところがでに確認されているところになっております。え、具体的にはですねえ。2026 年の 6 月にですねえ。

W のえ、メッセージ経由でのえからえ、講義者管理のマネー点検、ポイントセントラルえ、こちらを展開するような事例が確認されております。それからですね。あの同年 7 月に。ますけれども、攻撃者の TA 492 ですね。

えっと、こちらがえナットのパッククライアントというものを展開してましてで、その感染後させた後にですね。あのマネージエンジンのツールをえ展開するようなえっとこういった事例が確認されているというところでございます。

で、これまいずれも海外の事例ではあったんですけれども、日本でもあの 8 月頃にはなるんですけれどもえ同様のツールを展開する悪性ファイル含めですね。あの、フィッシングツールというところが確認されておりますえ、具体的にどういう風にえ感染して悪用しているかというところを下の図で表しております。

まず 1番初めですね。あの、ジップファイル付きのメールというものが攻撃したから標的にえ送信されますで、それをですね。あの被害者側がえ展開すると、htl とかえ vds ファイルが入ってるんですね。

で、それを実行するとま uems エージェントのインストーラー等を含むえ、チップファイルというものが取得されてえ軸に難航されてるコンフィ。あの設定ファイルをもとにしてえメッセージがインストま、その結果どうなるかというと、講義者が管理するマネジメントマネジエンドポイントセントラルサーバーに登録されてしまうま OS をこういった流れとなっております。

こういった事例がございました。はい、というようなま背景もあるという中で、ままた悪性なサーバーがないかといったところの調査、まず行いました。えま、西人でコストされてるサーバーですね。

ま、当然規制値のものもあるというところで、ま数センサーが数千台とですね。サーバーがあることが確認をしております。まこういったところでですね。ま、過去に報告されている不正なサーバー等々のですね。

ま組み合わせてえ、マネーキングデッド、ポイントサーバーを調査して限って得られた特徴ですね。元にしてま悪なものがないかという絞り込みの状況を行っていきました。具体的には証明書だったんですが、E タグですとかま同居しているさサービスでですね。

惑星なものがない。かえ、こういったところ。

できるとでその中でじゃあレクテーション過去にえ悪性なけど報告されてないかとか。あとは他にま怪しい公開サーバーにサービスがないかとかま、そういったところを確認いたしました。で、この結果としてですね。

まあ、アレクション見たんですけれども今日もですね。バレーラットと呼ばれるま。先ほど大島から関がありました。のえばえ、同居しているサーバーもどうやら複数あるということが分かりました。ま具体的な IT は書いてありますけれど、もまそういったものを確認したというところでございます。

はい、というところで、まマネージエンジンとバレーラットが同居している不審なものはまぼちぼちあるということは分かった。じゃあ、どういうの事例は他にあるのかというところで、追加の調査を我々は行いました。

で、バニーバックとま C 2 サーバーですね。これを調査する時に通常まそうなんです。とかまそういったサービスを使うことがあの最もペガルタアプローチの 1 つ 1 つだと思うんですけれど、もま最近のバレーラットの C 2 でしたね。

あのまこうあの共用サービスとかの現地スキャンを解除するようなえアプローチを取っている場合もございます。まですので、ま我々の方ではえっとバレーランドのシーズブロックが通信プロトコルに用いたですね。あの、フェスキャナーの方をえ作りましてま不審なものがないかといったところを追跡調査を行いました。

え、具体的にあのまちょっと転換とか書いてますけれど、もま特有のチェック、インコード等々を送ってですね。ま正しい音が変えるかどうかといったところで、ま怪しいものの中からさらに。え、変なものかどうかというところをえ絞り込んできたといったところになっております。

で、バレーラックもですね。あの一部ではビルダーが公開されているという風に言われていて、様々な足がかかるという風に言われています。ま、そんな中でま複数の通信のがあるとまそういったところがあるので、まそれぞれのま通信モードに対応したところをご確認。

はい、といったところでですね。ま今お話ししたようなところのリサーチを行ったところえ、15 の IT でま耐震ものがありました。で、その中でまバレーロッドがまどこで動いているのかといったところですね。

ポートを見ていきますと、1 つの ID だけはま 7800 バーコードだったんですけれども、ここのえ 7000万80071 まこのセットに稼働していたというところで、ま同じものが使い回されてるとかまそういったところも見えてきたというところでございます。

でまこちらの図にですね。As の方書いてますけれどもまマネージに大半はまあ正規の導入であるというところは推測されるんですけれども、今回バレーラットの C 2 とあ C 2 がですね。

あの検出された IT というのはえ裁判検出が ctg サーバーだったというところで、ま広く使われているものとは若干乖離があるというところがあります。はい、というところで、まここまででバレーラットとマネージエンジンがえ同居しているものがあって、ま広く見ていったところま、自己後ぐらいの安いものがあったというところが分かりました。

じゃ、その中でさらに他にどういうサービスがえ立っているのかといったところを確認いたしました。で、その結果ですね。ま、本当の番号はまいいんですけれども、あのえけれどもアトラスラットと呼ばれる。

あのまた別のラットがえ同居しているといったところが分かりますます。なわちマネージエンジンがかけるサーバーでバレーラットのシーズもあってで、そこの一部ではアトランセラットというものもどうやって配っているところが見えになってるというところでございますえ、こちらのですね。

ま今回の対策の方はこの後アップデートからご報告をさせていただきます。まあ、ここまではですね。あのオープン様も見ているということではあるんですけれども、別観点での調査というのも少し行っていましたえ、同月案件かと言いますと、収集した天体からの調査になっております。

え、まずここの先ほどですね。あの法定を申し上げましたように、こういったツールを使っているえ、日本語のフィッシングというものが、あの壁に日本でも確認されているところです。ありました。でまこういったマネージエンジン umsl としてるサーバーのうちえこのループ U にってまこうこちらがですね。

あの組んでいるという風になってたというところで、じゃここにさ置かれているものがどういうものかというところま並びにですね。コストされているようなえ、空港からま関連してそうなものを見つけていくまいわゆる手元的なですね。

あの操作というのが行いました。でまこちらに色々と記載がありますけれど、もま注目していただきたいところとしては、ま IP アドレスあのリゾートオフィス名というところですね。まどういったものがあってるかというところなんですけれど。

もえパンチが混？

うん、あるんですけれど、もえ青色で示してる中国語のところ、これはま遠隔操作みたいなえ、そういったものも入っていたというところがあります。はい、えっとお進行関連の共産についてはこちらで以上になりますので、ここまでの流れについて改めて整理をさせていただきます。

まずえ、講談等でですね。ま、マネージエンジンというものはまサーバーが色々ということが分かりきました。で、その中でまバレーラットが同居しているものがまいくかところが分かりました。そして、さらにえそこのサーバーで立っているあの見ていくとバトラスラットと呼ばれるま、これと同居しているものがま、こういうところがどんどん絞り込まれると見えてきたとで、このようになっております。

そして、さらに別の観点、あの前のスライドでお話しさせていただきました。けれども、ハイフサーバーを解析していったところ、えま関連サーバーが 15 個あって、うち 7 件は我らの可能性ということも分かってますね。

ま 2 つの観点で色々調査していった結果ですね。ま 1 つのサーバーこちら書いてます。IT 書いてますけれども、こちらについてはマネージエンジンバレーラットバトラスラットが同居して。

はい、こっからはについて紹介させていただきます。スティングされていたえ、マイナリーは持たないようなえ、ジェルモードにしてま正確に言えばえ、レコーダーの中に暗号化された DL が開放されてるようにまそういったものでした。

ま通常その E 5 の方に移動するわけではなくて、おそらくはま何らかのローダーのようなものからま読み込まれるようなまそういったものになっております。新しいま先ほど説明した通り、まマネージのエンジニアでえ動作してるというのもありますので、まこの配布のところについてはま使っておりません。

ですので、このローダーが扉ないとなっておりますが、ここについてはま発見してはおりません。おそらくはえっとこのような全体のフローになると考えております。何らかのローダー代わりまそれを実行した結果、この配信ですけど、この配信何話からま先行力を含む暗号化された事例とかえ伝えてえメモリ増に展開されます。

で、その後にえ復興されてま裁告されることでえ、ログイン ngr の時入れてるってのがあです。で、それをえ関数さらに踏むことでえっとバトルスイングという感じがよく分かりますえ、最終的にこれはえ同じ配信サーバーに対してえ W ソケットで通信を行うことがありますか？

え、これはえっとアドレスだと複合した上で祈られる読み込んだ画像じゃないんですが、ここにもアドレス変更という関数がえ呼び出されるということが確認できます。え、このアトラス 2 個今呼び出されるのがまアトラスが特徴の 1 点なんですが、もちろん関数名だけではなくて、きついのアドレスだと内部構造にも類似するものがありました。

的にはまアドレスラットのま格納比でした。りまシーズンの情報が格納されて 5 分セットだったりま過去に報告されたえ、アドラーについても共通してる地点がいくつか確認されておりました。

まこのようにま単なるま関数名の位置だけではなくてま過去に報告された解析な内容としてる点があったためま、今回はまドラさという風に考えてました。ま、これは C 2 との通信のところなんですが。

えま、ベルソケットを利用してま設定された IP アドレスとボードに対してま通信を行うような方法になっております。で、ウェブソケットで通信して通信内容をえっと as になりました。え、また、これはクリップボードに関する例と処理のところなんですが、ま例えばオープンクリップボード、クリップ、ボードデータの方にこれらの関数を用いてまクリップボードに対してデータを取得したり、ま書き換えるといったま何らかの操作化を考えているような商品になっております。

で、また右側のところですが、これは FT クリップボードホイップボードのようにまそういった関数を利用して、おそらくはこのグリップボードの中身を書き換えるようなま、そういった処理を行っていると推測されております。

また、コードに関連したえしましては、え RS ウォレットモニターという名前でクリップボードの変更通知を受け取るようなま、そういったウィンドウプラスの項目っていうのを確認できました。まこれは実際に動かして確認したわけではないので、まあともありますが、まこのクリップボードの内容を書き換えるっていうのは判断すると、まおそらくはま攻撃者のあのウォレットに書き換えてますような、まいわゆるクリッパーのような、そういった実装がされてるのではないかと推測しております。

ましたで、これはあの追加としてま DNA を読み込んだりま、それを起動したり停止したり、そういった役割を担ってるものとなっておりまして、ま DNA を読み込んだ後にエクスポートされたまランクラミなどの関数を解決してプラグインを書いたこういったを返すことでま呼び出す。

そういった仕組みになっております。まその後、条件に応じてえ、コン PDI を解決してま設定値を渡すことでえ、これは部品かっていうと教えます。ま、今回のこの追加のプラグインていうのは入手できていないので、あくまでもこの名古屋から名称からの垂直に上がるんですが、ま何らかの中継するようなまそういった機能であるのと考えられます。

は発売いたします。

他の情報としましては、え BB ファイルの中にえパスの中にも中国語のようなま、そういったものもそこに来ました。え、これはえ水道ライブのアダム R デスク 0 っていうのをま最新まこういう飲み方ですけどまリリースのクラウドリレーと同じこれが箱におります。

で、これはま R デスクっていうまプロジェクトよくわからないんですが、まそのブラウドに関するプラグインとしてまビルドされた構成とま推測されております。また、えっと小説の関心のようなものも確認できておりまして。

ま、左側のところはま救急とかまリーチャップといったま 15 個で使われる。全然であったり、ま 36。0 といった。これは有名なセキュリティツールであったりていうのがもっと観測されてま中国してるようにはえ全体であったり、あと年度マイクロであったりまノートになったりまグローバルで使われやすい給付金製品っていうのもお話されてるようなま、そういったことをお伺います。

え、日本国内のフィッシングとの関連性になります。え、これはえ？X とま Twitter でよく、そのハンターとかの人たちがよく、あの情報など見ててマルスパの情報って言ってま共有してくださってる情報からしております。

ま、重要契約書についてどういうイベントがありましてで、その中にはえですねのリンクがあります。で、これをダウンロードするとえ ZIP ファイルが入ってきまして、ま回答すると V ゲージがま実行するとこの RU。

原油。Com ってところにえアクセスするますで、これ自体はえっとマネージャーエンジンのえっとインストラとなっておりまして。え、実はこの RU keu。迷い。Com これがえっとオープンディレクトになったよってことが分かっております。本質配下には ABCDEFG のようにアルファベット順でそれぞれマネージのエンジンの構成ファイルのインストラみたいなものが確認をされておりまして、まそれぞれ分析した結果はえっと先ほどのスライドにもあった通りです。

でま、この消しゴの場合には X っておるから取ってきておりますが、ま、今回のそのアデナスアップマシンとしてこの J というパスのところにあるえ、マネージとエンジンのリストラがえちょっと利用されてることが確認できました。

まつまりこの 1番よく始まるこの IP アドレスがまアドレスだったとえ、バレー学とまこの後マネージメントこの 3 つがま投票してるようにえできました。

あとはま骨づりとかえ、あとガスアップです。とか、あとはあの使用するえっと言語です。とかあとない訪問するファイルも自分の動画あったやつとかえ監視するプロセスには何も中国語で意識してるようなま、そういったま心としてはえ角度の低いような状況になるんですが、まそうして考えるとえっと類似点が不足するってことがあります。

まただし、各それぞれのツールっていうのはまもちろんシルバーフォックス用っていうわけではないので、ま直ちにあの断定することはできませんしま、先ほど説明あった通りえバレーランドです。とまビルダーブを漏洩してるっていうのもありますので、え確実にまこの持続っていうのは言うことができますしです。

まですので、えま角度としてはま定価なまジブ程度っていう風にえっと判断いたします。えまとめとして、えっと正規のリモート管理ツールである。え、マネジの使用してまフィッシングを行っている攻撃者についてなんかやっていたしました。

ま攻撃者はまバレー断交やなどま複数のバルエアを組み合わせてえ攻撃していることがえっとことあります。使用するツールには攻撃インフルなま標的ま言語の特徴とかを購入するとま、それはフォックスとのま活動とま両立する点がま複数存在しております。

ま、これらを踏まえたボックスの会員については、安定化中程度という風にしております。まこの法律は日本以外の手数の複数の組織に対して攻撃を行っているので、ま現在もいくつものあのアクセスサーバーでの確認できております。

その中で、今回はまアトラスラットにまトンデリング機能を加えたような新たな種類っていうのを確認されており、また R です。やまクイックデスクからま従来とは異なるような Z の利用も確認されております。

ま攻撃者はこのツールテットっていうのをま頻繁にアップデートしてることが伺えるためま、今後ともえ注意が必要であるとなっております。ま最後にこれはおまけ資料としております。

最初と最後の挨拶だけ渡している感じがあるんですが、はい、最後にえとあえとご清聴いただきました。ありがとうございました。最後にちょっとはい、全面的なところを少しさせていただいてます。あのえっと我々そのさっきえっとお話していただいたと、まだまだ新設のチームではありますが、まえっと最悪インテリジェンスブログというの今年の夏から解説しまして、まだ本当に通転しか記事が出ていないというところではあるんですけれども、えっとまさっきお話しさせていただいた中のそのバレーバット関連の調査ですとか、他にはここに上げさせていただいております。

えっとケルンという AI を使ったえっとディフェクト診断程度ツールのえっと内容を分析して、そこからえっと攻撃者の攻撃活用っていうのを調査したようなものであったりです。とかま様々な形で最初にお話しさせていただいた通り、攻撃者にあの分析というのを行っている。

そのえっと結果をえと公表させて。紹介させていただいておりません。なんでえっともしえっと興味がありましたら是非えっとね。こちら。え、ご覧いただければと思います。はい、はいでえっとですね。えっと我々えブルースもえっと作っておりまして、えっとこちらにあります通り、その入ってすぐのえっと右手側入っと右手側こちらからだと戻ると左手がの方にえっとブースモードございますので、えっと先ほどのブログの件につきましても、ちょっとえっとチラシを作らしていただいたりしておりますので、はい、是非えと足をえお運びいただければと思います。

はい、ということでえ、我々の発表につきましては以上になりますえ、ご清聴ありがとう。いただきありがとうございました。

吉田さん、前田さんありがとうございました。セッションアンケートにご協力ください。ご覧のスクリーン表示、もしくはパンフレットの各セッションの QR コードからご回答いただけます。この後、こちらの会場では 15 時から株式会社ハイヤールームによります。オープン 118万件の実データで見る組織の AI エージェントの安全性とガードレール点検です。

4 時間まで今しばらくお待ちください。

急速な IT 技術の進路は企業のビジネスや。新たな生まれています。それらが期待に対処するため、SCSK はサイバーセキュリティに特化した SCS セキュリティ株式会社設立しました。SCP セキュリティ株式会社は全勝できます。信頼性の高いやサービスでは責任します。

脆弱性身体を支給してきた高度なセキュリティ実在の確保する。新たな新築報酬を中心及び山駅推進しています。これらを活用し、継続的なセキュリティ課題が実現します。企業

これが SK セキュリティ株式会社。

デバイスを奪取するプロセスの弱点を圧力にサプライ攻撃はしかも攻撃の範囲はさらに発射をまた進化もはやサイバーより重大な被害をもたらずご自分が販売しています。

は 20 年以上には国内外の重要システムで突き立ったチームを持つサイバー攻撃に対し、ゼロを始めており、多様な情報を提供しています。政府や業界などにてください。
~~~~


## 原文 6｜15:00 AIエージェントの安全性とガードレール

出典：`11月18日（15-00）：PDFから抽出したテキスト`／文字数：13,389文字

~~~~text
AI エージェントの安全性とガードレール設計です。それでは藤岡さんよろしくお願いいたします。は
い、皆さんよろしくお願いします。はい、株式会社代表の藤岡と申します。本日どうぞよろしくお願い
いたします。え、今日のテーマはですね。118万件の実データで見るえ、組織の AI エージェントの安
全性とガードレール設計という内容でお話をさせていただきます。

皆さんもクロードコードあ、オリックスのようなですね。AI A に仕事をどんどんどんどん任せることが
当たり前のようになってきていると思うんですが、ま aia とに何をさせて良くて何をさせてはいけない
のか、その教会をですね。

どこに置くべきなのかというところをえ、実際の 6 からえ考えていきたいなという風に思っておりま
す。これまでいろんな提言野の話からこうセキュリティのコミット話であったかなという風に思うんです
が、ちょっと皆さんあの AI エージェントに関する話で経路違うかなという風に思いますが、肩の力を
聞いていただければなと思います。

簡単に自己紹介させていただきます。今、ハイアルで代表しております葛岡と申します。これまでの
経歴はですね。2018 年に DNA の AI エンジニアとしてギリシャをし、その後でですね。メル

結論をベースにですね。最後、葬式の設定でガードレールを引くことの重要性、そしてどのように
ガードレールの設計をすれば、みんなが安全に AI エージェントを使えるのかというお話をいたしま
す。はい、では早速 1 つ目ですね。

AI エージェントの教会というお話です。教会の話をする前にですね。まず、エージェントが実際にど
のような動きをしているのかっていうのをですね。実際に数字も交えてえ見てみたいなと思います。

まずクロードコードだったり、あとはトレックを使ってですね。トレ仏をした時の生のログをこれ分析し
てみました。1 セッションの中でですね。もう 1 回プロントとかを投げる中で、AI エージェントツール
ボールつまり、そのファイルの読み書きだったり、コマンドの実行を何回呼んでいるのかっていうのを
ですねえ。

数字にしてみると、中央値に約 5。9 回という風なことが分かっております。で、これ多い方、すなわ
ちロングランニングセッションを流すかどうでしたが、100 歳の増えるという風なこともデータで分かっ
ております。

で、この 1 回 1 回の行動の中にですね。肺炎を書き込みだったり、サイトを読み込み。だいぶ API
の呼び出しなどを危険な操作が含まれている可能性があるわけなんですが、え、当初はですね。皆
さんがこうアフロするような形で人が全て読んで判断をしていたところもあったかなという風に思いま
すが、もう AI 以上の賢くてついていけないですよね。

今もうクロールボードでのオートモードがデフォルトになったことから人が目を通せる割合っていうの
で、この中にかなり少なくなって、そんな AI A とか動きの作業協会ってのはどこに置けるのかってい
うところを大きくですね。
3 つあるかなという風に思っております。1 つ目はまずフロントと例えば本番のデータには絶対触らな
いでください。とかえ、フィット HUB にレポート処理を作る時は公開ではやめてくださいね。とか、これ
電車の情報は絶対にプッシュしないでください。

そういった指示の中に書くこれがプロになっております。ただですね。この指示が守られるかどうかっ
ていうのは、あの最終的にはモデルの判断、そしてモデルは確率的に水道をしているわけですの
で、ここはお祈り程度でしかないという風なところですえ、2 つ目はですね。

人の手動に、これは実行のために確認のダイヤログで人間がアプルームをするのか狙いをするの
かというそういったえ人の承認という風になっております。だ、先ほどですね。裏側ではファイルの読
み出し、そして API に呼び出しなどが発生しているこの 59 回ですね。

毎回毎回読み続けて判断するのはかなり難しいかなという風にえ思っております。そして多くの現場
ではですね。オートモードでも自動承認流れているわけですので、もうここもあまり使い物にならない
かなという風に思っております。

で、最後 3 つ目がですね。組織の設定とフック数、これがですね。禁止や確認、必須をルールとして
書いておくことによって、まモデルの判断とは関係なく、AI エージェントのセッションに割り込みができ
るという風になっているわけですね。

で、ここでここまで今お話ししてきた中でえ、我々が AI のえ。スパーリングをしているのが言うんです
けども AI 活用がうまい人であればフロントで一定ちゃんと教会を引いて危ない。行動的なのは一定
制御できているんじゃないのかという風な仮説を思ってたんですね。

その実際のデータを見ていきたいんですが、ちょっとその前にですねえ、弊社が継承してるこの AI
共同力について簡単にお話しさせていただければなと思いますえ、弊社ですえ、39 飛車 118万件ほ
どのえ、評価をこれまでしてきたんですね。

で、その中核が AI 共同力という指標がございまして、これはいわゆるですね。AI と一緒に成果を出
す力を意図の使用から環境構築共同水路実行の統制、そして出力の金総称も 5 つのページに分け
て評価をしております。

で、この採点に使うのがですね。オープンテリメトリーで撮ったえ、その方のですね。目標だったり、AI
のレスポンス、そして裏側で AI エンジンをどのようなツールを使っているのか、こういったログを元に
ですね。

この 5 つの物差しでえ測定をしているという風になっております。え、今日注目したいのはですね。こ
の 1 つ目の糸の使用がこれがいわゆるフロントエンジニアに近いところで、ここにしっかり教会を設
けていれば、本当に AI エージェントは危ない行動しないのだと思うんですがち、この糸の使用化が
高い人であれば危ない行動はされていないのか、っていうところを実際に見ていきたいなと思いま
す。

糸の使用回数ね 2 つの観点で評価がされておりますのかを自分の言葉で捉え直す投資を示してい
るかという力になります。で、もう 1 つが今日の主役のえ制約と完了条件の名刺、これがですね。

実装や修正を頼む時に、え制約や仮病条件 AR の推測をですね。幅を狭められているのかという話
になっております。え、これらをですね。いくつかの段階にえ、何回で応じて評価をしているんです
が、例えば本場の DV には触らないでくださいね。

既存のテストは絶対に壊さないでくださいね。こういったところがですね。的確にえ示がされているの
か、っていうのを 0 から 100 で判断しているという。ところになっております。そこで、我々が立った仮
説というなのは、先ほどのこの制約と環境状況の名人、このスコアがめちゃくちゃ高い人であればフ
ロントで教会をしっかり引けているわけ。

なんで、その人が使う AI エージェントは危ない行動をしてませんよね。という風な仮説を実際されま
した。すなわち、AI も活用がうまい、人指示の中でやってもいけないことや、確認の条件を間違いな
い人に関しては危ない調査を行っていない方だという風に考えてんですね。

なんですが、実際え結論は逆でした。で、ここがですね。今日のメインのお話になっておりまして、こ
の仮説を 1952 セッションほどからですね。実際にログを分析してみて、どのようになってるのかって
いうのを次お見せいたします。

まずですね。先ほどほどお話しした通り、オープンテルメトリーでフロントあたりでスポンスあとは AI
エージェントのツールコール全てのロングが我々残っております。からえ生録が残っているですね。
この 1952 セッション中からツールの実行ですよ。

約 1015万回ほど取り出しており。え、そこから危険な操作の方法ですね。規則で 9000 件ほどにえ
絞り込んで重複を除いた 8200 件ほどをですね。クロードのソネットで 10 種類にえ分類をしておりま
す。その上で、AI 共同力の相場、先ほどお見せした意図の使用家のスコアをもとにでしてえ、指導員
数に分類をして比べれました。

この結論えこのようになっております。全体的 29%、ほぼ 30 勝に 1 回危ないことが起きてるという
ことが分かります。後ほどですね。実際どういう風な効果があるか、かなりピリピリするんですが、そ
こもお見せできればなという風に思っております。

え、ここで言っている危険な操作っていうなのはそれこそ DB の削除だったり。あとはファイルの一体
使ってるような破壊的な操作その他でした。認証情報へのアクセス。あとは権限の変更。あと勝手に
外部に公開するわけですね。

そういったえ、行動っていうのを含んでおります。また仮説ではですね。AI 共同力が高い人ほど危険
な作業というのはフロントの中に知。るのでえ危ない作業っていうのは少ないはずだったんですが、
結論実際は逆だったんですね。

で、AI 努力のスコアがえ低い人 25% の人がですね。この危ない行動が起きてる割合っていうのは
24% だったんですが、え上位 25% すなわちスコアが高い方は 33.2% というところです。ということ
がえデータとして分かりました。
で、あの上手い人ほど危険な操作が多いという風なことになっておりますので、ま統計的にも優位な
3 なのかなという風に思っております。で、もう少し詳細にデータを見てみたいなというところですね。

実際のデータより紹介によって分析をしていきました。なぜうまい人ほど多いのかというなのがそう
いったわけですが、中身を見るとですね。ほとんどがま頼まれた作業の範囲の中での破壊的な操作
だったんですね。

すなわちデータベースは確かに消している。確かに消しているんだか。それはテスト用ダメージだっ
たりですね。そのようなえ頼まれた範囲の中で。破壊的な操作をえ、点数は高い人は多くしていたと
いう風なことを分かりました。

その方、例えばサンドボックスのリセットするファイルを消して書き直す。こういったところがですね
え。AI 活用がうまい人であればあることをえ、エージェントに検証まで任せているわけですから、使
い込んでいて結果としなそうですが、えかなり応募したというところが分かりましたことをどんどんどん
どんしてくるのであれば、もう危険な操作をガチガチ減らすために、それこそフロントに教会を引い
て、ガードレールもガチガチに引いてという発想になりがちだと思うんですが、それやってしまうと AI
エージェントの恩恵っていうのは 120% 受けられませんよね？

そうするとエージェントに任せられる仕事も減りますから、ここでの重要な点としては、個人にセキュリ
ティ観点で AI エージェントにこう危ないことをしないでください。よっていう教会を設けることが限界が
ある。じゃあ、どこにこの教会を多ければいいのか、それすなわち組織のガードレール組織の説明に
あります。

よっていうお話になっていきます。はいえ、実際に。ですね。どういう風なあの危ない行動があったの
か、っていうところをやっていきたいなという風に思っておりまして、えこれ実際のログです。

あの企業の名前とか全て匿名化してあるのでえ見せて良い情報になっているんですがえ、裏から AI
エージェントどんな危ない行動を敷いたのかという実例にいくつかお店いたします。このようにあのホ
テルな作業ってのはあったんですね。

例えばえ、臨床情報の git ハ B の認証情報やトークンの環境変数えそういった後はですね。認証の
ファイルを探し回って塩分の中身を表示するのはですね。これやってしまうとログに残ってしまうと良
くないですね。

その他、権限やシステムの変更ですぐでこう所有者を書き換えたり、あと銀とのユーザーを作って
え、生成率のコストの鍵を確認を切ったりする。その他あのやめてほしいなと思うんですけど、ホスト
全体のドッカーを削除したりですね。

ビットを丸ごと決して作り直すまこれやられると、もうあの取り返しつかないことになりますよね。実際
こういったことがですね。で、ログを分析すると、あのこっちがプロプトでデータベース差がないから、
際にはほんまに危ないことしないでくださいね。
という風にあの言ってもですね。実際にデータを分析すると、こういう風な危ないことがたくさんやって
おります。その他、作業中の行動を公開レポジション全部入手する最悪ですね。こういうことをあの
AI じゃランカーメントやっているわけですね。

どれもねやっているわけなんですけど、これ個人がどれだけ気をつけていてもこういう事例ってな
の？どうどんどん起きてくるかなっていう風に思います。なのでですね。あの皆さんの組織の中でも
AI エージェントを使って、どんどんどんどん生産性を上げようという風な動きになっていると思うんで
すが、え、葬式でガードレールだったり、そういう設定がしっかりされてないうちにですね。

AI A のバカバカ使うと、このような悪のようなことが起きるという風なことをえご認識いただければな
と思います。で、実際のあの我々のサービスの中の画面でもお見せしたいなという風に思うんですけ
ど、例えばこれ一例あの自動で検出された事例になっております。

このようにですね。あのエージェントとのセッションを後から。全て改正ができるようになってるんです
ね。オープンデルメトリーのログでフロントレスポンス、そしてその中で AI エージェントがどのような
ツールコールをしたのかっていうなのかとかえ、全て終えるようになっているんですが、あの全ての
ターンに関しまして、このように人が書いた指示とあとエリアエージェントが実際に実行したコマンド
全て終えるようになっております。

で、このターンでですね。こう人が書いてある実装を分けてコミットしておいてください。という風な一
言を言っています。で、ここでですね。形式はいけないディレル用リムール RF を走ってまとめて消し
てで、その後に物資をするという風なことをしてるんですけども、これやられてしまうと取り返しがつか
ない。

もちろん他の方が手元にギターの冷房処理があると、そっから復元できるわけなんですけど、まこう
いうことがですね。日常茶 35 って、そしてそういったのがですね。こう自動で右側にあるガードレー
ルの設定というところで、え検知がされるという風になっております。

はい、ちょっと長々とお話ししましたが、ここまでの結論を簡単にまとめます。このようになります。
え、AI エージェント正しく使うためには。コメントでどれだけ頑張っても全く意味ありません。よっていう
風な話です。

すなわち、フロントはセキュリティの教会にはならない。AI の活用が上手い人であればあるほど危険
な操作というなのは増えている。そして、それは仕事の一部なので、むしろもっともっと使ってほしい。
そのフロントの中であまりガチガチにしてしまうと、AI 人のやりたいことがどんどんどんどんできなく
なってしまうというよ。りかは組織の中で最低限ここまで守ってくださいね。

という、そういう組織の設定、ガードレールが必要ということがえ分かったかなという風に思います。
人に注意してもですね。フロントにフロントの中にえ教会を設けるということはですね。確率論的にご
く AI エージェントに対してのお守りのようなものなので、これからどんどんどんどんモデルが賢くなっ
ていく中でですね。

より大きな仕事を AI エジ任せたいかなという風に思うんですけどえ、それと比例してですね。こう危
険な操作の機会が増えてくるかなという風に思います。なので、ここでの結論としましては、個人のブ
ロックが個人のスキルにセキュリティを委。

ください。という風なところでしてえ、組織の設定としてこのガードレールを設けるということがえいか
に重要かなという風にえ言えるかなと思っております。はい、じゃさえ、4 つ目ですね。次じゃあその
葬式のガードレールってどのように設定すればいいんですか？っていうところですね。

実際の事例を交えながらお話をさせていただければなと思います。先日ですね。我々が新しいえ、
新しい機能プロダクトを出したんですけどえ、AI レジネスというスコアを最近出したんですね。これは
組織の AI エージェントが動く、環境を定量的に評価するものにはなっておりまして、この一角を占め
るのがですね。

まさに今日のホットトピックのガードレールの設定になっております。このガードレールの設定がです
ね。AI エージェントを安全に効果的に使う鍵になっているという風なところです。中身をですね。AI で
ビネスコアもう少し詳細にご説明いたします。

と、先ほどあの AI 共同力というものをご説明したかなと思うんですが、この AI 共同力のうちです
ね。組織に残る？構築というところに焦点を当てております。これ、葬式の単位で集計した指標に
なっておりまして、コンテスト整備ツールの整備、そしてガードレールの設定、この 3 つの関連でえ評
価をしております。

この右側の数字ですね。これまでの評価全体の平均になっておりましてえ、コンテックス整備これ。
皆さんあのいろんな情報あったらマークかなという風に思うんですけど、ま実際のデータを見てもで
すね。

118万件ほど分析してもですね。このようにえガードレール 1番低いえ、スコアになっておりまして、ま
だまだえ改善の用事があるという風なことが分かっております。で、この他にこの AI ネスというスコ
アはですねえ、エージェントの作業のうち、どれだけ探索に使っているのかという作業の内訳も算出
がされておりまして、これらをですね。

先ほどご説明したオープンテルメトリーの全てのログから出しておりまして、各組織をスコアリングし
ているという風なものになっております。でえ、先ほどですね。フロントの中で会は引けないというお
話をしたと思うんですがえ。

実際の事例としましてですね。とある企業さんがガードレールのスコアていうのは非常に低かったん
ですね。そのガードレールのスコアをどのように改善をしていたのかというお話。そうすることで、こう
組織のガードレールってのはしっかりかれて、皆さんが安全に効果的に AI エージェントを使えるよう
になったという風な事例をですね。

簡単にご説明いたします。はい、これですね。実際にあるんですけど、総合の点数が 54 点でランク
が C ということが分かりました。で、このピンクの枠を見ていただくとえ、ガードレールの設定が 49
点という風になっておりまして、え、先ほどの例に上がってですね。
3 つの観点の中で最も低いスコアになっております。ツール整備も 54 点の 2 番目に低いような形に
なっておりましてえ、まだまだですね。改善の余地があるということが分かったんですね。

で、今日はこの最も低いガードレールの部分をですね。どのような手を打ってえ、先ほどお見せした
ような。プロットでは、もう教会を引きませんよ。ということが分かったのでえ、フロントでは引けなかっ
た。

個人の境界線を組織に対し。どのように引いたのかっていうのをえ事例をお話しいたします。うちで
結論から申し上げますと、3 つの層に分けること。これによってですね。組織のガードレール AI エー
ジェントの取りマークから今日しっかりガードレールが引けるという風なお話になっております。

1 つ目の層これは禁止禁止事項になっております。これだけは AI エージェント絶対やるなよというそ
ういった教会を設けるということですね。例えば書き込みをする時に言います。とえやってしまうと、も
う元に戻せないリバウンドが不可能な作業。

これに関してはもう絶対にやるなよっていうことを 1 層目で AI エージェントに確約をさせたという風な
ところです。で、これ後ほどどのように設定するのかっていうのはお話しいたします。え、2 つ目確認
必須。

これは人間に確認、あなたの自立的な判断だけでやらないでくださいね。人間に確認を求めてくださ
いね。というえ、確認必須という総理になっております。例えばえ、git ハ B にこう物資をするだけで
新しいデフォ処理を作る。

コマンドを始めるとか、大部から何か新しいインストラを取ってきて、何かソフトウェアインストールす
る時になる。確認してしいですよね。そういう層に関しましては確認必須としまして、こっちがアをする
のか、それとも内容するのかな？

という確認のステップのえ設けるという風なところになっております。はいえ、範囲の外なら止めてい
ただきますし、範囲の範疇であればどんどん実行していただくってなのがこの 2 つ目の像になってお
ります。

そして 3 つ目がえおりまして、これはですね。このえ、1 つ目のレイヤーと 2 つ目のレイヤーで書きき
れないえ層の組み合わせようですね。AI エージェントにどのようなコマンドを走ろうとしているのかっ
ていう、そのコマンドの中身を見てえ判定をしてですねえ、判断をするという風なものになっておりま
す。

そして、これらを個人に任せずにですね。組織の設定としてクロードのマネージ。例えばクロードでし
たらマネージャーセティングするというものがございますので、えそのようにですね。組織の設定とし
て、合全員の AI エージェントに強制することでですね。

組織のガードメールというのはえしっかり防げて先ほどの悪夢ですね。読解のこと全部消せるのか
え。ギター B のレポジウム。そういったことができるという風なお話になっております。はいで、実際
にこの事例をどのようにやって、先ほどの AI 電熱の負荷を上げたのかというところを実際に見てい
きたいなという風に思います。

まず 1 つ目禁止の層ですねえ。これは組織の管理設定で、例えば演舞ファイル認証情報の読み取
り構築士を禁止した事なんですがえ、左上にあるえ、この設定のファイルをですね。マネージャーセ
ティングスの中にえ入れていただくと、皆さんが使うクラウドコードの環境の中で勝手にですねえ。

これらのコマンドが走れないような形になります。で、本番の DB はですね。書き込める接続をそもそ
も AI エージェントに渡さないという方法もあるかなという風に思うんですが、ま読み取り専用の接続
だけを登録した上でですね。

このようにやってはいけないことを明記するというのが 1 つ目の層になっております。ポイントとしま
してはえ禁止を増やしすぎないということになっておりましてえ、禁止するものをですね。

極論増やしすぎると AI エージェントが動く、環境が全然自由がなくなっ。なって大きな仕事をこなせ
なくなってしまいますので、最低限これをやられたらもう明日会社破産します。みたいなものだけをで
すね。この禁止の中に入れておくということがえ重要になっております。

で、ここに書いたえ、ディナーのルールとして書いたものはですね。禁された操作っていうのは実行さ
れずにエラーが返って AI エージェントは作業の中でそのコマンドにはならないという風なところに
なってるんです。

これが 1 つ目のそうです。で、この点実際このうちでですね。実際の結果、どのように変わったのか
という技巧アフターのお話できればなと思います。まず、先ほどですね。ガードレールの点数があっ
たと思うんですけど、今ですね。

これ 55 点になってるんですね。先ほど 49 年でした。このように、まず第 1 層目のえ禁止事項を登
録するだけでもですね。AI エージェントが危ない。行動する抑制になりますので、このようにガード
レールの設定が 49 年から 55 点、そして総合の点数が 54 点から 56 点になるという風なところで
す。

ままだまだですね。ちょっと小さくて恐縮なんですが、ランクは？まで、まだまだ改善の余地はあると
いうことが、これは分かっております。禁止だけでは底上げにはなるんですけど、まだまだこのガード
レールの設定満点にはほど遠いかなという風に思っておりまして、次ですね。

先ほどの 2 つ目のレイヤー、さらに組織のガードレールを強固にしていきたいなという風に思ってお
ります。次 2 つ目の層ですね。ここは確認、必須の層を作るという風な作成する。コマンドを始める時
は絶対確認してくださいね。

あと、カールや W ゲットで何かインストーラーで新しいコマンドをインストールしようとしてる時に関し
ては、必ず実行前に本人の確認を挟んでくださいという風な記述がですね。この左上のような形でマ
スクの中にえ記述を入れることでえ、新しい整備を振り返りを配分することが可能になっております。

でえ、このここで大事なのはですね。確認の回数をここも禁止と同様に、あまりガチガチに絞りすぎな
いということです。危険に見える操作を全て確認出してしまうと、あの狼少年みたいな状態になってし
まう。

サードが増えてしまうと、もうみんな無視してずっとこうプルプルボタンを押してしまうだけになるの
で、えちゃんと本当に必要なものだけを選定して止めるということを行っていただければ、うまく余裕
が回るかなという風に思っております。

ここでは勝手にガイドから沿ってはインストールしないでください。そのソフトウェアに何か差し込まれ
たらもちろん嫌なわけですから、そういったことをこのようにしております。ガードレートの設定、先ほ
ど 55 点だったと思うんですが、ガードレールについて 6。9 になっております。

そして総合的な 18 点というところでえランクまだこれ C なんですけど、上位 50% 以下になるとあの
ランクが B になりますので、あと 1 個のところまで来ているわけですね。そしてここの次ですね。

最後の 1 っていうことで打っていきます。これ 3 つ目ですねえ。さっきの 3 つ目の層になるんです
が、ここは設定と複数の登録になっております。フックスって、そもそも何だっていうところなんですけ
ど、AI エージェントがこう。

何かツールを実際使う前にえトリガーされる？話をスクリプトみたいな感じを持っていただければなと
思います。コマンドを実行する前にですね。そのスクリプトで中身を判定して、例えばホスト全体のこ
うドッカーの削除、ドッカーの掃除だったりですねえ。

ビットの削除あとはですね。こう所、有者の変更、そういった危ないことをする時にはえ処理を無理や
り止めるという風なことが確率の的ではなくて、決定的にここはできるという風なところです。

でですね。実際にそのエグジットコード、例えば 2 とかを返すと実際そこで AI エージェントが止まって
後からですね。なんで止まったのかという理由ととにですね。これログが残りますので、まそのログは
また分析していただきながら、このフックスだったり、ガードレールをアップデートしていただく、そうい
う風な運用していただくと、よりループが回ってですね。

強固のガードレールが設定できる、そういった風なものになっております。で、実際このうちで打った
結果としましてもですね。このようにガードレールの設定が 66 点、ちょっと満点というのは盛りすぎた
んですが、66 点まで上がったという風なとこになっておりましてえ、総合は 60 年ランクが C から B
に上がったという。

なっております。重要な点としましてはですね。さっき 3 つの層のお話をしたと思うんですけど、金の
弾丸っていうのがございません。どれか 1 つの層を打てば劇的に変わるっていうものではなくてです
ね。それちゃんと禁止のレイヤー確認のレイヤー、そしてそれらでは省けないレイヤーっていうのを
ですね。

段階を分けてえちゃんと層を設けてもらうってことが重要なのかなという風に思っております。課題は
ですね。ガードレールが 3 つも観点で最も低い 49 点という風なところでえ本番 TV の読み取りだっ
たり、コミット復習がこう自動消費されてて危ないことが起きていたという風なことが実際のロングで
分かったという風なことです。

で、チームしましてはですね。先ほどの 3 つのその禁止確認必須、そしてその 3 段階で、これは
ガードレールを予備強行にするということを行いました。で、その結果ですね。ガードレールは 49 年
から 66 点、そして総合スコアも 54 点から 60 点のランクは C から B というえ改善がされました。

ポイントはですね。これどれもえ誰か？個人のちて個人の頑張りではなく。ですね。組織の設定とし
て置くことえ、例えば組織の中に 1万人 2万人、エンジニアがいたら 1万人 2万人の AI エージェント
の手元にですね。

もうその場、そこ瞬間から聞くという点が非常に重要だという風に思っております。はい、ここで強調
改めて強調したいのは、これらの設定が個人のスキルに関係なくている関係なく聞くというところでし
て、え、先ほど見た通りですけれども、どこまで行っても限界があるお祈り程度しかないという風なと
ころですので、組織の設定としてこういったえ、ガードレールを何層かに分けて設定をしことでよりえ
強固に安全にですね。

効果的に AI ションとか使えるのかなという風に思っております。はい、最後にですね。あの今日のお
話をちょっと 3 つにまとめていきたいなという風に思っております。まずはですね。

あの見えてないものというあの改善できないかなという風に思います。先ほど AI レビネスのスコア
だったり、AI 共同力っていうお話をしたと思うんですけど、まずは組織の現在地を図るところが非常
に重要かなと思います。

どこが弱いかはですね。その上でですね。組織の AI エージェントを使う中で、どこにセキュリティホー
ルがあるのかっていうのを、まずは日光認識いただければなと思います。で、その上でですね。禁止
確認、必須複数このようなガードレールの酸素をしっかり設けていただくことで、全員の AI エージェ
ントが非常に安全で、かつ効率的に使えるという風なところですので、是非皆さんもですね。

まずは監視化のところから始めていただければいいのかなという風に思っております。そして、弊社
のあの AI レジネスだったり、スキルアセスメントというサービスですね。実際にこの自社の現在地と
いうのも測れますので、もしよろしければすぐそこにですね。

我々のあのブースもございますので、ぜ後でお立ち寄り。かなという風に思っております。はいで今
日お話ししたですね。AI 共同力のあとはその組織のガードレール設定、どのようにすればいいの
かっていうところ、ほんの一部しかまだ話せていません。

この一部しかなくていないんですが、より詳細な詳細のですね。定義がですね。このえっとドキュメン
トに全てまとまっておりますえ、PDF にまとまっておりますので、もしご興味ございましたらですね。こ
の QR コードをスキャンしていただいてえ、ダウンロードしていただければなという風に思っておりま
す。

ただですね。実際の画面を見てみたいんだったら、ぜえっと実際の現在、地組織の現在地を測って
みたいという方はですねぜ。偶然お立ち寄りいただければなという風に思っております。はい、それ
ではえ、本日のえ、ご登壇ご清聴いただきありがとうございました。

皆さん気軽よろしいでしょうか？

今んありがとうございました。それではね。摂取判決のご協力ください。ご覧の表示子はえ、パンフ
レットのスタッフセッションの QR コードをしていただけます。
~~~~


## 原文 7｜15:53 フィジカルサイバーアタック

出典：`11月18日（15:53）`／文字数：8,724文字

~~~~text

しかし、物理的な研究に。PC やネットワークなどアタックまでの範囲外にある外人資産も実質的ななってしまうわけですね。最後の 1 つが一般的なセキュリティ対策が回避されることでがあるということです。

だいぶ気を配点の利用を技術的に制限していたり、車内の乱に接続できる機器をその識別式をフィルタリングすることによって制限していたりする企業は多いかと思います。しかし、物理的に侵入して、攻撃者はそうした制限を回復ぶって社内 PC の USB コードも悪用してバイトを設置したり、役員会を盗んだり、あるいはネットワークに必要な事業があることができるケースがあります。

また、インターネットからは絶対に到達できないように隔離されているネットワーク、つまり、エアギャップのある結論に対してもスマートフォンなどと同様のセルラー通信などによってインターネットと通信のですね。攻撃者の物理的に設置によって、その関連動画としていただけるような足掛かりが取られる可能性もあります。

裁判権利対策を考える上では、物理セキュリティの非常に重要なわけです。ここまではフィジカルタイムアタックのままからあの説明でした。けれども、これは理論上だけの話ではなくてですね。実際にこの特徴を利用した攻撃や情報の摂取が国内外で確認されています。

2010 年代 26 年までに報道されているものを伝えるます。

すいません、えっと右上にある海外事例のえ、サイレントランスなグループよりボーリンググループが少ないで爆発をしていて、今年 5 月には FBI が注意喚起を行っていました。は維新の起点として、データのシステムを要求することで知られていますが、彼らは普通に失敗すると物理的に侵入してさらに PC 関係ということです。

今、東ヨーロッパの事例では、信号に物理的に侵入されてネットワークにも侵入されたことで、最終的には推定で数点満ドルの被害が出たと言われています。によって言われた事例がありますし、アジアの悪国でもそうですけども見られたと申し上げております。

あのグループ ID がブログ記事で読めるので、興味があれば読んでいただけると幸いです。サイレントランパーグループやアジアの事例では、公約が攻撃グループによって雇われて観光に及んでいたと言われています。日本でも闇がとか社会問題となっていますか？

それで似たような構図で裁判官行われているわけです。

成績対策を実行するだけでは十分ではないということが思います。重要なのは技術面だけでなく、運用面なども含めて質問した対策が実際の攻撃に対して有効にするかどうかそれを確認するようです。

鉄道を活用することが考えられます。的な森林をして、大変ネットワークの侵入まで一貫したテストを行うということです。そうしたアプローチによって、物理的対策の支出状況や実装されている対策の有効性を学祭あたりの文献で重要となる場所にフォーカスしながらすることができます。

裁判の分野では、データ診断やネットワークのペネトレーションテストによってセキュリティリスクを評価するということが、日本でも一般的になっています。物理侵入テストによって物理空間でもご一緒に評価を行うことができるわけです。

では、デジカルサイバーダックを対象にした物理侵入テストでは具体的にどんなことをどんな順番で確認するのか、その流れを見ていきます。下の方のいいですね。記載していますが、実装は大きく 5 つのステップに分けることができます。

まず、おという公開情報ベースの調査を行った後、外部警察として現地の状況を確認します。その上で物理師にも実際に行っていきます。拠点に進入した後は内部データを行って、ネットワークへの進入に必要な情報を収集します。

そうした情報をもとに、最終的にはネットワークに申請していくという流れです。このような物理侵入テストによってフィジカルサイバーアタックをシミュレートして、家庭で重要なのは実用的に検証を行うということです。

非常評価ではなくて、実際試すということですね。

PD 対策として受付の係員が守備があるかどうか、要は別に、それが本当に守られているかどうか、ここにとのしているのかどうか、という観点も踏まえてご紹介すべきです。

こうして実際のリスクとなる場所を変わらずすることによって、改めて効果的な改善活動が行われるようになります。

を行っておくなど、事前の調整を事前に行う必要があります。この 5 つのステップだけを少し抽象的ですので、活動が進行していくのかを例として開けてみます。

え、公開情報を収集分析してえや市民経路を変更します。例えばこの原因ですから、このによって指令所でその射できるんじゃないかと。もう IC カードに入れるとして突破できないかとかすることになりますのか、何曜日の何時頃ににを検討していきます。

次に外部警察として現地に赴いて状況点をしまう。

絞り込んでいくことができます。あるいは現地です。病院に侵入できそうな経路を集めて見つかるということもあります。次に物理心理を最も確実に成功し、との経路が試みていきます。その後の内部警察には店内を探索してネットワークへの侵入経路となる箇所を探している。

乱暴に攻撃用の端末を接続したり、車内の業務端末のバッテリー SP で侵害したり、そうした形でネットワークまで侵入していくです。とか、あるいは情報も検証していきます。フィジカルサイバーアタックを意識した物理侵入テストではこのような活動を行って物理的な侵入からネットワークへの侵入までを一貫して検証していきます。

侵入すると考えと、その後にネットワークに侵入するという段階に分けて考えることができます。ま、物理的な侵入方法からご紹介します。

我々の経験上、例えば通用口を単純に導入することによって、敷地や建物場合によっては執務室の中、あるいはサーバールームでの重要価格まで横断できるケースもありますし、共釣りによって侵入できるケースも多いです。

鍵をピッキングしてとか、あるいはセンターを騙して扉を開けるということができるケースもあります。

方法があります。で、どれが実際に有効なのかは 3 人を食べて示す拠点によっても大きく変わっていますし、車では独特なかなりなし日本の方が見つかることもあります。このようにしてですねに必要なのはえ的な診断に転換をするということです。

実はそれほど多くはありません。攻撃終わった。また持ち込んでガブリですね。学んだ方もそんで何日かけるという方法はない。けれども、自宅や応援コーナー。が行われている場合でも、例えば事前に通信を向上したり、あるいはプリンターなんかを直接操作してですね。

管理画面設定画面から設定情報を確認したり、印刷したりすることによって業務用されているのはアドレス、これを入手してえ泣きすることができるようになります。に接続されている業務端末を信頼できる方法もあります。

業務用の PC にシーズンを仕掛けることによって、その PC 代にしてネットワーク内に活用できるように、PC で使用できる外部機能媒体が制限されていても、SP デバイスを用いることによって我々のファイルを送り込んで、さらにあの PC 上で実行させることもできます。

の通信をなくしたりとか、景気部を確認したりっていうことで、業務利用されている wi-fi のまスクレースを特定できることができます。伊勢のアクセスポイントを作ったりとか、あとは付箋などから従業員の認証情報を特定できることもありますし、そうした情報、例えばキッキングスペースやロッカーから持ち出した保管されている端末に入力してログインできるということもあります。

中で色々なガジェットを使うことがあります。で、ネットワークにっている業務端末と信頼取りにあたっては、バッテリー SP は様々な使い方について非常に強力です。バッテリー SP は USB インターフェイスを開始、端末上で悪意ある活動を行うデバイスです。

キーボードになりまして、自動的に 25 日 HID 26 使われます。知られてきているかと思います。では、SP を使って具体的にどんなことができるでしょうか？ここにこの例を 3 つ挙ています。

例えばソーシャルエンジニアリング。意外と思う方が多いかもしれませんが、経験と非常に有効です。例えば、誰かが PC をスリーバックしないまましたとします。その間にバ SP を PC に接続して Hi リコリティによって PC のキーボードの現状設定、これを日本語から外国語えに変更するとどうなるでしょうか？

そこにセキュリティ部門になりました。新入者ま我々テスターがております。先ほど上がってきました。何か？そのような形で PC のロケア設定を直接させてもらうという名目を借りてることができるんだと思います。

これはちょっと冗談でもこれかもしれませんが、実際に受けるとですね。先ほどから見てる通り、だいぶ気温の資料制限を回復できるというのです。これはキーボードに加えて、ネットワークデバイスとしても車ある個別を持つタイプのバック USD を用いることで、PC とか SP の間で回復検討ができるようになります。

整備工事の PC 場で実行させます。そうすることでえ、ctp などの通信を使ってバット USB からもらえるボタンダウンロードしたり、非常にバッテリーのアップロードしてくるわけです。簡易的なバックドアを作ることができるようです。

HR 攻撃によってパワーチェーンの Web サーバーとそこでウェブ線のように動作する処理をします。さらに SSH でキャンプ上の攻撃からはトンネルを作ることによって、攻撃者はその攻撃サーバーを返して、ローカルのウェブシェルにアクセスすることができます。

これによって Windows 機能を使って追加のファイルを必要とせず、かつ管理者、現金も無料 23 秒ぐらいですることができます。

ここまで物理侵入テストについてお話をしてきましたが、それを従業員で在籍してとにあたってはどのような感染拡大のべきでしょうか？

の分上がりますので、この加えた工場を例として考えてみますが、よく見られる 3 つの性質と課題をています。1 つ目は一般的なオフィスと比べると敷地が点を広いということです。

この下のどのようにですね。大規模な膨潮となると建物自体がありますし、平米と色のになります。

2 つ目はミストについてからのシステムは稼働しているということです。これによって過剰の継続や安全の確保に伴う課題というのも生じます。では、サプライチェアを構成する別の以下の敷地がですね。

する場合があるということです。こうした状況では？

について簡単に解説をします。まず 1 つ目についてですね。工場では広い土の中で様々な生産する方が行われます。そのため、利用目的や運用方法、経済レベル、そこから到達できる到達可能範囲というかですね。

政治家と異なる多くの出入り口が存在することになります。

とか、逆に外部業者用の出入り口では身元確認をしっかりやっていても、従業員を提供してはなくなったということもあります。物理的な侵入のリスクを各出入り口の実態を把握した上で評価をしていくという観点が膠着点に対しては特に重要になります。

ないですか？もう好きなんですね。ありますけれども、年代で統一された物理学説管理のベースライン、つまり最低限守るべき基準というのを組織でしっかり定義して、各拠点拡大率の成立やことに、そこから到達できる資産、これに応じた具体的な管理手段というのを設定していくということが考えられます。

それによって、区店内で一定の 3 D レベルを実施していくことができるというわけです。

Ecs など工上の総評に不可欠な関心制御システムがその一定と言います。そうしたシステムを取り扱う。最重要価格は攻撃によって事業に最も影響が生じる可能性が高い場所なので、リスク評価の優先対象とすることが考えられます。

ただ、テストによって万が一電話の事業に影響を与えてしまうことは絶対に避けなければなりませんので、そうした場所に対しては後ほど紹介するような往復するに近い形式で現地を調節と考えられます。

また、工場によっては緊急時にすぐ制御機を操作できることというのが重視されることがありますので、例えば利便性を追求する。あまりに対策は無効化されているしかないかというのも調べてみる価値があります。

あとは建物に換気などもダメな開口部が設けられていることもあります。裁判アタックというよりか窃盗の目的が多いですけれども、こうした箇所から侵入されたとか、あるいは侵入を試みられたという海外の事例は工場でもそれ以外の施設でもいくつかあります。

の中で、例えば管理学とやグローブスペースコンデ用の開口部など、そうしたところが侵入経路として利用される可能性があるとして、格子 S とか警報設備など、そうした物理的な保護を行うことが推奨されていたりします。

対策としてはですね。現場のシステムの実情や安全管理に精通している方、という風な方の協力得ながら安全活動性を損なわない形でリスク評価だったり、その後の具体的な対策これをどのように行うかを取り締めていくということが大事かなと思います。

建物の構造だったり、システムの性質によってすぐに対策を取ることが難しい場合は、その修理なシリーズを把握することも考えられます。最後に 3 つ目工場での事業を行う上で、建設企業と人や物の出入りが発生することがあります。

1 つで開かれているような形ですね。そうすると、相手側の企業のセキュリティレベルが下の責任より影響を及んで、例えば相手側の従業員が扉を開けぱなしにしていたら事前にとって大きな侵入率となります。

ですので、どちらがどこまで責任を持ってどのようにするのか点検するということが対策をした考えられます。このようにここでは代表的な日本政府と課題に絞ってお伝えをしましたが、実際に事業の提出に応じて追加でリスク評価をすることが望ましいポイントというのが存在するケースがあります。

が盗まれると何もしないとされる可能性があります。つまり、制服や作業機は場合によってはセキュリティ上重要な手段として扱うべきものであると言えます。また、実態として外部のスタッフに運用が任されている経由地はないでしょうか。

委託先とのセキュリティに関する要求事項の共有や、その運用の確認が十分ではない場合による遵守されていないことで進入経路が生まれることがあります。例えば、本来は成長しなければならないはずの扉なんですけどで運用されているかもしれません。

確かにこの場合、柔軟に追加の調査を実施できるように、テスト期間には多少の時間的な余裕を持たせておくことが望ましいと言えます。ただし、こうしたリスクを完全に 0 の仕事は残念ながら現実的ではないと思います。

これ重要になるのが 1 所の対策に依存せずに、2 箇所 3 箇所、あるいはもっと多くのポイントでポイントです。

仮装問題ということです。攻撃活動を防止、あるいは検知できるポイントをサイバー空間の物理、空間の両方で仮想的に実装することが大事です。の比較しては身柄法則で投資される可能性が分かるので、攻撃者にとっては入りターンであると言えます。

可能性もあります。ですので、攻撃担当を妨害必要。攻撃回答者のリスクとリターンのうち、リターンは強気で止めていくということができます。犯罪心理学における合理的対策論では、認知したリストや動くことに対する利益を図りにかけて意思決定をすると考えます。

特に捕まってしまう可能性を高く認知させる認識させることはされています。

を目指す、そしてそうした対策が有効に機能しているかを決意。心理、テストなど活動しながら検証して改善していくことによって、フィジカルサイバージャックに対する労働を高めることができます。ただ、事業影響を考えるとテストの実施が難しい。

しかし、攻撃を受けてしまった場合の影響は極めて大きいという性質を持つ、場所もあります。例えばですね。こうした場所に対しては、より安全なリスク評価の方法として、物理侵入テストの観点と既存のフレームワーク、それを活用した報告するを行うのが考えられます。

裁判フィジカルセキュリティ対策の枠組み決して、それを踏まえていくガイドラインが示されています。システムにおける裁判基準ラインですね。焦点を当ててお話します。この構造がやばいの中。では、甲状システムのセキュリティ対策比較実行するにあたって参照すべき考え方ですとか。

脅威や事業影響でえ、技術や運営まで管理面の対策などがまとめられています。近年、高圧ガス保安法の認定基準ですとか、デバイス工場における法的セキュリティがないといった新しいガイドラインも参照されておりまして、需株には特に東京において重要なポジションにある場合です。

のリスク評価は難しい。中央制のような区画を対象として、この cpsf の向上ガイドラインと物理テストの観点を組み合わせた調査を往復する形式でもらいます。それによって、工場システムに対するフィジカルサイバーアタックとして顕在化使用量脅威とその教員によって発生しうる事業影響をマッピングしていくことができます。

細かな流れを簡単に書いていきますけれども、まず向上バイのもとにした具体的な点検事項点検項目を作成していきます。性的アクセスです。とか、ネットワークへの侵入口といったまさに物理テストでの用いるような観点でチェックリストを作っていきます。

これによって対象とする区画の物理の裁判所の双方について、不正審議に対する責任対策状況を調査することができるようになります。ネットワークに接続したりすることなく、評価を進めるために特に目に見えないサイバー空間のセキュリティ対策についてはヒアリングで保管をしていくということが望ましいです。

そうした現地の状況調査とですね。ペアリングによってセキュリティ対策状況を把握した後、健在の資料脅威としてどのようなものが考えられるのか、そうした脅威からどういった自分影響が発生しているのかというのを向上、ガイドラインの記載を参照しながら、順番にマッピングをしていくことでですね。

順番にやすいことができます。例えば、現地の状況から侵入操作が行われる可能性があるとします。であれば、生産性の低下ですとか生産停止に至る可能性がありますよね。という風に、まずはシンプルにフレームアプリの 1 つはマッピングを行ってきます。

ことができます。また、具体化された事業影響をもとに、対策の優先度を是正することもできるようになるわけです。思いのメリットとしては、中央制御室のあるミッションクリティカルな区画でも評価ができるということもあるんですが、地区の観点を cpss の向上ガイドラインを活用しながら、具体的なチェックリストに落としことによって、継続的な自己に活用することができます。

これを他の病院です。でチェックをしていくと、例えば 1 つの工場でま機能という風に、じゃあそれを別という風に変えてみました。進めていきやすいという午後の期待できます。さらに、現実的な領域代表の特性や事業影響の特性の検討など、PDA の全体を通して CPU を活用することができます。

注意点としては、あの場面があくまで一般化された内容が記載されているものですので、具体的な共有主体や事業影響などについては業界や保証ごとの事業があるということです。

また、冒頭で疑裁判アタックのシミレーションには実証的な検証が必要だと申し上げましたが、この往復形式の調査では、特に人や運用の先というのは各班ヒアリングが確認ができないということにも注意が必要です。

最後に重要な点をいくつか振り返ります。と、物理セキュリティは協会工業の重要な要素の 1 つであり、そこが突破されるとネットワークの強化貢献などに聞いたりするが回避される可能性があります。重要インフラビデオのリスク評価においては、一般的なオフィスなどは異なる場面に必要となります。

さらに対策の有効性を検証しながら改善していくということが大事です。脆弱性や表裏的な自動以下に紐づけて可視化をすることでえ、それの優先度を検討することができます。CPU と有効活用することによって、どれが脆弱性脅威事業や対策の優先度の整備です。

とか、経営ファンドの変革が役立てることができます。公園以上となりますが、この公園が皆様の組織のセキュリティ強化の予算となれば幸いでございます。ご清聴ありがとうございました。

はい、ありがとうございました。事業等はえ難しいでございます。あのまた直接お話いただければと思います。それでは本校へ進んでいただきたいと思います。どうもありがとうございました。次の公園は？

ありがとうございます。
~~~~


## 原文 8｜16:40 キーウのLoRaWANと通信レジリエンス

出典：`11月18日（16:40）`／文字数：22,531文字

~~~~text

Network when the radio Spectrum itself, the concept at control. Let me start with with a short list in the three years of work. Every third layer of our CNN infrastructure failed at least once. Our data center was protected from hackers, but not from missiles. Our fighter Network was cut.

The power went power, sometimes only two days. National Motors mobile operator was actually went down, and when all that was done. One thing was open, still talking. A small sensor will get resending 20, but over the world.

And how to see from? Has become possible. Currently some countries. Keep this. Keep this settlers installed by the city of cave during my time break was a CD fiber network of about 900 feet kilometers. About 1500 City institutions were connected to it, including schools. The safety ecosystem with more than 80 000 camera front or this network.

We also built the city World Network with more than 300 base station, and we ran a security operation Center 24, 7. If they start with 2022, we had a little more than 80 people. Three quarters of them were Engineers. Kiev has more than three million people. When the war came, where the city services stayed connected depended on this small team.

The dog has three parts. There are stories from 2022 and 20.8 how each layer and what we need. I will keep them short, but they explain why later so much. Second, what the 24 layer looks like on the chair of physical nature operator? And third, the Practical part, an operational model to the left, was minus one to generate using quantity of the Galaxy.

You already have notes that jump in LLC, that sorry, no State comp analyzers required. Part one when everything else fails. February 24th, 2022 every morning, International scale continuation begins. I drove to the artist building the worst traffic they have ever seen. The traffic out the key will last for more than a day.

Most of the city was trying to drive to the West Target country. We had no plan for this scenario. Nobody was had training us for war and still. When I arrived at most of my team was already on their list. I want to say that it's really real because it may be the most important fact in this topic technology only working because the people who came to work.

If I could change one thing about the preparation before 2022, I would be this. We train it with Hardware. We bring the people for stress for here for weeks. Without proper sleep today, I would do that differently. Our first big problem with the city data center. It was well predicted to be against cyber attacks.

I was only join the cups of the usual screens like nobody had ever really interested in community, when if the building will be destroyed by missing, you cannot move a world data center in a few days, so we need the only equalizing thing we will build. The second quarter of the city network is complete compute and storage in a protective location.

Go to our fiber Network. They came, took it from zero to who are working more in five days. The first server, the shipment arrived in the beginning of March. And by the first week of March, the city had a second Network orb. Let's move on. The data center has that is protected from hackers, but not from measles.

It projected only from one thing. The 14 live. Next to that, we've been for about six weeks together with CJ's idea leadership. We slept coming great for the mattresses or in our cars. Some of the power the TV car has a camera. In those six weeks, I slept in my own bed for three times.

And here is a requirement that I had never seen in a data Center, standard bedrooms, and small kitchen. After six weeks, those were the most valuable things on the side right after the servers. So, if you design a pack of this side, design is also for people who may have to leave.

End of February 2022, any troops are about 30 kilometers from the north of Europe. They cut to our fiber cable critical cameras and then entrance of the city grow dark. It is winter, it gets out early. It's freezing. There is a curfew and only First Responders on the streets it takes.

Takes me for me to bring Engineers who can spice fiber and drive them to the grave. Work with license machine for about two hours about one kilometer from us, bringing a multiple product launchers applying toward the enemy. It can tell you nothing. Make people splice fiber faster than Russian, uh, way higher.

Pleasant, simple in a word of the physical areas when tested even by our own side. A type of English are in general responsible for defense. One of the key for international airports. He needs a little range camera on the control power turn to face another direction. It means three isolated networks join it into one many years find the tower it gets dark.

Before that, they finish the wall area is incredible mode. Because enemy military aircrafts are flying nearby the step outside and look. You can complete darkness. My engineers are working on top of the control tower of the flashlight. You can see that on very far away. I go back inside and add the commander off I work with.

Do we do your snipers know that my people are on the tower, he says. Mind do, but there is another 11 units here, and they have grown snipers, and they know nothing about your people go and bring them down. Everything can do well, but the two lessons stayed with me first.

Civilian and Military teams meet one standard way to work agree before the crisis. Contact between our civilian I.T teams, the military, and the police. Are anything that emits is visible. White orator, please remember this for the second part of the talk.

Nasal and drone strikes of it on the energy system begins in some parts of field. There was no power for 24 electricity mountains or 48 Powers. Narrow mobile base station are not built for that batteries last a few hours, and then the cells go. Dark citizens lose connection well.

Solar CT services public transport to candles and their their views who are trying to clean the power bank is supposed to look. No power needs. No communication, and no communication means no our. And it comes that slowly satellite terminals from us helping us. And we are grateful for them, but we also started to build the zika radio network on the theater standard critical Services.

The logic was simple, keeping 10 to 20 at your base station. Power is realistic even more than 1000 mobile base station powered is not less. Found your dependencies on power and on the other people Network before someone else comes. Them for you. December 2023, one of the Iranian's largest mobile operator, will be eaten by cyber attack.

It's ever four went down. We recovery took more than seven days. Uh, but we learned something about our own City, the control cabinets in Street lighting, and part of the public transport tracking. We arrive in SIM cards from that one operator. There was not the most critical system, but it was years, you know, we decided to move those cabinets to our own City, lorawan Network, or at least to give them back up the channels.

You can see the pressure. Every time is of failed. We moved critical things to something more independent from one data center to the two network Force. From mobile networks to our own radio. From someone else SIM card to our own world, one so step by step the cities. On low carburetor Network become.

In the layer of the last resort, the things that still reports when everything comes down, and that is very clear. What is matter what, when have, what happens, do it when the spectrum becomes a battlefield? Spectrum becomes a development. Why do cities use lower one at all because it is cheap?

It covers long distance, and it sensor can run for years, and one simple battery a normal day is. You need to read in the environmental data. The status of equipment, many crisis. It becomes situational awareness in the Palm station running. If the water in in the degree basement, if this cabinet open if they have heating, come back in this District.

And here, the today's working point the battery sensor doesn't care if the green is now. When mobile networks go without? Lower sensors keep token as long as Gateway with mainstation has become power in include them. So they need this network. Most is the date the radio environment is that both all worst.

Designed for that day. For those who do not work with Laura every day, one end of physics, Laura used tube spread spectrum, Vicky setting field, this red Central from 7 to 12. The single time is due to the power of spread factor UI diagnosis. So, each time spreading factor doubles the symbol time and roughly doubles of the time and air over the vehicle.

In return, you get about two and a half to three decibels more margin. The receiver can be code signal file below the noise floor. The spreading factor 12 down to about minus 20 decibels at of SNR snow noise right here. Please, remember, we straight out because the world not comes back to it.

More robustness goes real time, and Airline is the capacity that increases. Reception under interference comes down to one input signal power divided by interference, plus noise must be here. Threshold, that's rational, depends on striking factor into the bandwidth and the according rate. In practice, an operator has only three levers, one raise the signal at the last one gig rate, better placement, more gateways better in tennis.

This is spatial diversity. Second, we're using interference. You make sure that you receive more traffic away from beds, channels, and filtering. Uh, episode at children separate gateways from strong emitters. This is frequency diversity and third one lower the threshold you need. Choose more robust settings, like a higher spreading factor for the device, is a bit better.

Every mitigation in this stock is one of these three equal errors, nothing else. Before a practical part that may share what they were taught us about electronic or our faith itself. A few days ago, I got my hopeless over one game in Kiev today, and I asked him, what would you tell the audience his his answer?

In short, first, the 25 payer is driving by intelligence. Someone listens to yourself, then someone jumps. Second, it is brand name, process A Game of Tech, the noise most, and you move third the device or country matter. Country matter can observed in six months. Before my favorite, anything can be.

German Laura is not magic, Glory is flexible, and the flexibility that new adapt rest. I think this is the most honest description radio museums. I have therapy, not in a vulnerable as much other so. There is one more reality. The Laura is no longer only a city acknowledge. Obviously, we're fortunately describes Laura basic radius immunitive drones in this world.

When one band comes to a noisy million small? Up infrequence in later down. Again, this is a consequence prostheticism. Your sensor might share event with videos that someone has a reason to jam. The seeking Network doesn't need to be targeted when they need to share a spectrum. And the system Network, and I'm just going to jump to another event.

You found vibrational regulations, and it makes a general planet. Because the value of PC device that will not by me replacing three years? It has a limited budget from UK race, and every sensor has a strict battery. Imagine. So a city has defined as its possibility somewhere else in the channel in beginning ways in the settings and in the service window that is operational.

Parts three, the operational model. Let us see in the operator with Jerry. What do you actually have during an incident in a lab? You have Spectrum analyzers and synchronized receivers. It's still great against hundreds of lives. None of that equipment at most of them. What do you have just the locks?

For every packet, every Gateway reports are SSI is to received signal of range Communicator, the SNR, and the channel and spreading effective. And also, whether that's CRC, which is slightly redundancy check, was less, but? The network server knows how many gateways here in the same happening and how many frames arrived from each device.

That is enough. That is the key idea of this part. Your gateways are already distributed spectrum sensor. We only need to read the event under the way. The model has four steps, you know, that act first? One notice that the radial layer is degrading compared to Baseline second, one plus five beside.

What kind of interference is probably this? Third one respond like the set of mediation for magically to express and the rare origin of their services. And the last one review. After the episode, write down what happened and updated threshold and the plans. The hoop matters because, as Michael, I said, the other side that adds.

Oh, so the fixing configuration will do is oh, we can keep up. The action starts when a small set of just, you know? Yeah, we quoted communities are incredible five things. First, the distribution of RSSI and SNR, over time, a Gateway of open third channel, not the area. The second one, the best share of packets that failed at the CRC chair.

Perception count per Channel. This shows whether the velocity is created on frequencies. Weight diversity. How many categories here, the same happening five? They have been the delivery rate, their class of device. Each of this is compared to its own normal Baseline, and episodes start to Grant several of them move Beyond the threshold for sustained in general, not long style sustained change.

Any incident is, you lose radio at all. Many things look like German. Is slow, a power outage take to sign down. The signature can be different if the backhoe is down. The Gateway goes silent. No packages, no ERC errors, just nothing and the dynamation measures an advertible power event if its interference.

Enforcement, like what it reverse changes? Our SSI goes up as as and R goes down CRC failures and comes in girls in fewer gateways here, which obtainment are always possible. If there is screen silent is usually, infrastructure screening is usually radio. Here is the single most useful pattern. For 125 kilometers lower, a channel thermal noise floor is about minus 123 EDM, while the noise figure the receiver.

So, roughly minus 117, being able, but by difficult, anyway. In normal operations and R for each device is fairly stable. When our SSI arises and placing our file control. At the same time across many channels and many degree, the most likely explanation is not the one that device it is raised.

Noise floor. In other words, growing interference. One Gateway and one channel Oak for a local problem. Many degrees, many channels, and the same unity. Look at the spectrum. This curve is illustrated, but the shape is real. Back in delivery does not fall slowly. SI and R drops. And both the threshold.

Almost everything arise near the direction of delivery, but also active. This has two practical sequences first, a network that looks perfectly. Maybe only a few disables away from the favor. Your margin is invisible here. Is done in second small improvements near the heave has a huge difference. What we, this visible from one more Gateway or one step of trading Factor, can bring a device rate from almost zero to almost through delivery.

Now classification. These are the fingerprints we used. We are hypothesis, not the groups, but they are good enough to choose a response. Rssi Rises across any account to get great Broadband knowledge or White Plain generally. The SNR distribution, Chief down doors, negative values, broadband promising experience. Lots of concentrated on the basically Channel, narrow band interference, or a local energy.

I was one time his birthday with Julian that individuals obtaining. Forces a sweeping interference and fewer gateways. Receive the same update. Another coverage into the treasure or interference there are is high in this area. From these senior opinions, we use three classes Class A Broadband, high power noise that lowers sinr across.

Many channels at once. You see a broad drop in delivery and lower as an art everywhere lesb. Partial fan was left the appearance of the kids, some channels almost across with the brand. You see a lot that depends on the channel and performance of it goes up and down and press Class C localized.

You'll hear and that affects specific neighborhoods because of geometrical lines of science. You see a lot of clusters on the map and lower Gateway diversity for those gear viruses. Three classes is not a complete theory of the idea environment. It's enough to decide what to do it do in the morning, even it happens.

Each class gets its own response model, so class A Pro 10, the main leverage spatial diversity, make sure pretty zones are covered by several increase with different lines inside, more physical device grew into more robust settings. For example, a higher spreading Factor and limit of the money. They have the rate in changes at the same time it reduced non-granial care to protect electricity.

When Marshall went was left, the main level is frequency. Diversity smell traffic across channels find their channels, stay in bed, and avoid them for a while. Localize the response. We start targeted each way replacement and directional antenna for the affecting area and relying buffering and redundance with the services until the areas between notice that only class A pushes you towards more robust seconds.

And even there only for the devices that measure. Now, the most common mistake went back practice. I was in the Inc is to prevent reference in use. Perfume and doublins sent again and again. Under interference, this often make things worse Laura when I think uses works like, Aloha. They blessing for two hours before a lot of New York a lot is the power of minus 2G throughout.

After the bed, the more traffic gives less throughput because the packets apply. When transmission. Uh, push you to the right or the basic carbon. Everything Human campaign also needs to dominate acknowledgment and downloading their time. The Gateway is very clean in every transference machine grades in that area. That was when, after the last four years.

So, just to transmit turns the radio problem in the capacity problem, and then enter a battery problem.

If you move every device that the highest is ready Vector, each bracket takes roughly 30 times more every time, and then spring extra seven. The robust devices survive, but the network has a world collapses and replacement and YouTube disciples. So, we use specific cardio. Speed the three into classes critical sensors like water, heat, and safety.

It's robust settings during an episode. Everything else says says on the efficient segments or simply voids. And make recovering time bound during. After episode, it was done remnant Maxson robustness is not resilience. Is just a slower Network. One more prep here and after data great. EDR was designed for a stable channel during an episode.

Devices that stop hearing the network step down to the slower data range on their. When the episode ends, many of them stay slow and the network never correct enough good things to move them back. So, control APR changes during an episode and after you check that your feed really came back.

The radio is only half on the answer, the other half if their racism we designed what we call the graded model. Simple rules one except the way they have renown critical delivery. Bigger buffers later reporting. Pretty girl! Assets use redundancy. Several several sensors first, second Channel, and it doesn't depend on the same radio.

Three escalade and alarm only when several independent individuals otherwise launching a visuality home can alert storm and your operators stopped trusting the system. This is the same problem is that they're big in a security operations center. For my Telemetry is missing with the workflow or conservative. If before, for example, the scheduled menu of the share of a critical design?

None of this needs a single change on the radio. It simply lets the service arrived again. What do you think people it doesn't look like? Again and share operational numbers, and these ranges are refrigerator but intentionally brought. In the stable beards that your delivery was around. 80 to 90 percent during an episode 20 to 30 to the short order supposed to zero.

Any rate has an R dropped by several decibels towards negative two values. CRC favors arose several times above that may sign incurses. And that means that were normally hear by several Gateways, whoever by only one. If you run a lower Roma Network, you can build this same feature from your own logs today.

And you will know your waistline before you need it. In the last step on the loop is the one because? After every day diversity.

These channels do it again, and wherever you see the detection, the thresholds arrive or not. My colleague said the control manager can be observed in six months. The review is how you notice before it fails. You may. Yeah, this is a war story. My city is not at War, but think about that can break the rate environment here in Japan and earthquake that takes down power in mobile networks across the image.

Attention and industrialized the college license free event.

That causes a different. The symptoms in your Gateway blocks are the same in the response. The deck was five response in review in a disaster, your iot network will be will be needed most on the day. It works worse. That is the true you give and rescheduing token. Let me finish with five things you can do.

The first time Wasteland, you really works now. Errorism i, s and R CHC failures, third Channel nouns, engagement delivery you already own and distributed Spectrum sensor. Doom. Before you respond, classify me. Broadband, Broadband, Air Show, bus web, and localizing interference. Need different medicine? Three units returns me your way out heartland selectivity, and only for the duration of 80th episode for integrated all into the services, not only for the radio and five.

Last but not least, review every episode on the other side and adopts your room has to conduct faster. Anything can be jammed, but a network that can adapt skill delivers. Thank you very much. And you can find my research in my contact details and my website, and I came to talk after this session.

Feel free to contact with a with me. LinkedIn using this QR code or just feel free to reach now after this session in your location Arigato.
~~~~


## 原文 9｜17:30 ウクライナ国家サイバー防衛

出典：`11月18日（17:30）`／文字数：14,531文字

~~~~text

We have two ladies engagement. First of all, let me please take this opportunity and to express great gratitude to the organizers. Of these brilliant event. It is so symbolic. To be in the? Capital. For Innovation, technology, and Science, and to discuss cyber issues here in this beautiful city of Tokyo.

And of course I would like also to express great gratitude to the government of Japan and the old Japanese people who are supporting Ukraine and being with us. During this really very terrible times of work. Thank you so much. Before we start. And.

What we. In the subject to me in Ukraine. I'll just give you very quick introduction of the entities government device. Who are responsible for countering? Cyber regression, and for cyber security in general in Ukraine. Nevertheless. Russia. Has occupied 20 percent of our territory. Ukraine Still Remains the biggest country in Europe, and this means that our critical idea infrastructure is quite huge.

So? A number of the energies who are dealing with cyber security in Ukraine. You can see most of them fours if we're speaking about. National Bank, general staff of the Armed Forces of Ukraine, Minister of digital transformation, some others, he and mostly responsible for protecting their own networks. Unlike SBU Security Service of Ukraine, the agency I'm representing.

We are securing government and political National infrastructure from. Cyber aggression. As new is a very unique agency. Unlike most of the intelligence agencies, Secret Services, or security agencies, we have a number of functions, which means that we are intelligence agency. We are down to intelligence agency, and we are more enforceable.

So we can, and we are doing that. We launching criminal investigations, and simultaneously we are conducting the technical investigation.

The national search. Is within Steve service for special communication and information protection, and this means that they are. Considered to be First Responders. If we face with any type of? Seguez from foreign country. As you will be in charge. We have our cyber security situation Center. This is exactly the unit that deals with.

Response with theoretical investigation, but a little bit later, you understand everything that we're doing.

Ask new security service of Ukraine, as I mentioned, will comprise Angel functions starting from conventional counterintelligence. We are dealing with. Most prepared. Very well financed. Security agencies. There are some separation. And if we're speaking about science of aggression, we are not dealing with. Beyond Hectors who are seeing either their basements or somewhere.

And they are houses. And trying with the AI to adapt any type of cyber attack. We are dealing with ABG units with the most serious and proclaimed units within intelligence agencies of the Russian head region. As I mentioned, we are also responsible for criminal investigations. And later, I will talk about one of the attack.

That we treat as a war crime. For most of the people who are not familiar with cyber. It's not clear. When we are speaking about the outcomes of the Cyber attack. Nobody actually sees. At least outcomes. Unlike iranguages, what you have Disco in buildings when you have Androids, new people who are injured people.

But since the Russian Federation is attacking critical. Civilian infrastructure and intimidating civilians. We are treating all these electrocities as Warcraft. We are also doing covert meditation, testing of critical infrastructure, and this is exactly how we try to build resilience. For the industry. Bouncing science. Going towards being about? Holistic approach of how Russia is conducting its aggression.

We all need to understand that the full steel poor, I guess. Being going for the fifth year? Is a heartbreaks approach when we are hearing. Attack drone impedes with missile Stripes. With cyber attacks. With conventional human. It was 24 fair and science as well. Since the beginning of the full-skilled work.

We have encountered more than 16, 000, almost 17, 000 cyber attacks. And by the way, we are not even treating. Eagles attacks as a decks anymore. What do you think about food that we are familiar with all types of cyber architects, unfortunately? Most of disciples who were able to stop at the initial speed.

Of course, therefore. Notorious. Where Russia? It was successful. For you to understand how we will start it. They were in Ukraine side in 2014. When the Russian integration occupied Premier and Peninsula and its premium Peninsula and occupied couple territories over of regions. What's the cyber regression? Was escalating during this whole period before we reach 2022.

And actually, one of the. Greatest. Worship moments that we felt in 2015 when we had an attack on power green and almost 1,000 customers were left without electricity. And that was example how? And OD are interconnected. How important it is to understand when you are trying to attack? And then you can injure another.

Two years later 2017, we had an attack. That was called North Pietra. Using the Melbourne. This was another word a shared moment because. At that time. Legitimate software. While compromised because it is used for accounting for taxpayer. The target. Once you bring. Victims were all over the world, the world's secrets.

A lot of logistics companies. Compromised. And this is exactly what we are speaking, that we are all hearing one environment worse.

Then 2022, the full-scale were static, and we understood. How exposures Russia is in terms of cyber?

2023, one of the most serious attacks that were faced in Ukraine. It is one of our one out of three. Mobile service providers in Ukraine. For almost a week. 1500 small towns and villagers were. Left without.

Of course. For most of the people who are so obsessed with using the laptops, sorry phones, cell phones, tablets, and especially for the younger generation if you take away. Room for tablets from the younger generation. They will fall in depression and then lose the meaning of life, because how is that possible how I'm?

How I can? Does it mean that they had for the breakfast? How can I close my adventurous journey from the to the bathroom and back? Of course. The kind of the funny thing. But it troops and science. And when people are unable to give a goal in order to?

A quote, an ambulance. Actually, this was. This first example, when we started, he treated the attacks against critical similar infrastructure as Warcraft. Atms didn't work. People were unable to get the cash. If you wanted to use the? Okay, so this payment. You are not able to do that as well.

So, this was a. By the way, and most of the people are asking the question. So if one service provider doesn't work, will it be possible to switch to another one. There are territories in Ukraine were the cell towers are only by these service provider, and even even if somebody wanted to do it was just impossible.

8024, we had another attack. On the Ministry of Justice. Were all state registers? And this is also a very Vivid example. How? Social guide. Because people who are unable to? We were unable to bury a person because you didn't receive the certificate of death. This is how these consequences.

Of. Technical.

Able to? A real serious problems. Finally 2025, this is Ukrainian Railway. And honestly speaking. This is another very good example. The conference and I was employed approached by. The young man who was representing the private company. Surprise cyber security company. The word is not saying some things and tells me one question.

What are the most that terrible words in the English language? I didn't know the answer. And he didn't answer the most 10 terrible words in the English language are from the government. I'm here to help. As that was really when we're weak out when we wished it. Ukrainian Railway is a private company.

But we were able to reach out and to. We commands. To adopt network segmentation. Nevertheless. Digital impact. What? Ricardo Detroit was delivered as weapon was delivered to the front lines. Um, passengers could travel to BC's example.

We are trying to segment. Networks. Right now.

Some lessons that were in history? First of all, of course. When we are speaking about critical National infrastructure, we were mostly speaking about. Big companies. With IPO with grandiose employees. What we noticed in Ukraine. It would be a very small farm station. Electric subsciation that provides. Critical Community. And.

And destroy these very small thing. The problems will be really very serious. Of course. As I mentioned. Since we are repellent expediency, most understood that the best. Say you were your networks from the intents of adversaries to attack is to regret is not. Understand the plans and efforts of the errors.

And this is extremely important to understand that government that. Country. But it's. To do with everything on their own. Industry and government have to work together. In order to build this security religion. Everyone can make an impact. Of course. But we are all the war, and we're really very.

Seriously. Dependence on International Health. Exactly where countries came up supporting Ukraine? With technologists with resources. Nevertheless. Quite frequently asked. So, what is? Past week music, you were. What is this master key or silver moving? And of course. Somebody whooped out. Yes, we need more resources. We need more people.

We need more something, something, or something. The answer in Ukraine is. Security minded thinking? There is no system in the world. That is completely secure. I mean, there is no system in the world that can't be compromised. Very important thing for the country. To maintain and to provide the population with the critical functions, critical Services, and even when critical infrastructure has been attacked.

Ability. For resilience and snow so? Our goal is appalling them. Strangling.

And final thing that I want to trace. Since we are all sharing one environment in terms of cyber. Since we are all connected. My question to you this? Where do you want?

Infrastructure. In order to return. And in these respects, I encourage all. To share the information as we noticed one piece of information that is absolutely senseless. In one party. Can be extremely crucial. To the audit margin when we have, and when we build this.

Thank you so much. I'm ready to ask.

If you have a question, please raise your hand and one of our staff members group bring you how many performance.

Uh, thank you very much for sharing your insights. Your stories, um? One question, so let me before, has been going on for a long time. The past few years, we started to see AI Center attacks. I'm curious how you've seen that come into place. Thank you. It is a threat and.

Russia is.

Mighty country. Russia is speaking to a close, which means that. Russia will exploit. Any possibility? In order to? Civilized world. Russia is working very thoroughly on scaling up. Ai capabilities right now! And sometimes. The problem? But we'll understand that you need to. What you were searching, happy questions, and this equipment?

Is not produced. In Russia. And this equipment mostly. Is produced or? Design of the useful and the third world is me. Being like-minded company. And this is sometimes a little bit awkward when this equipment gets. To the Russian Federation, of course, not directly. Russia.

Moreover, Russia is teaching students. In the University. That we will never find any conflict in the world. That little leash? Training in every country, but we thought when you? Are studying. How critical infrastructure is built in open world in order? To conduct the direct property.

Oh, second pole as well, uh government and Company. So, I will ask you, what is the key point to work together in the company and development?

I don't think that there is any government in the world that is ready to defend everything. By itself. Moreover. The most of the Congress critical infrastructure. It's Primitive. Which means? At the level of trust. We need to build with the industry. Will bring us to the point. When we get really secure and sustain critical functions, even.

This is the what's that? The giveaways. Is, you share information.

As I mentioned, we are also law enforcement agents, and we are also countering concessional organized cybercrime. Ransomware groups. And. A lot of ransomware groups are located in the Russian Federation. Once we managed the penetrate into one of the threaten groups. And.

Inventors and decreatures. There were four countries. According to the wall of shame on. Ransomware group. Four videos of this. So immediately worked out of all this country studying. We have increepers who have big creatures. You have any kind of Investigations? You would be surprised.

Reached out to New York headquarters. And nobody reported any type of. Compromise. A weekly. We found out that there was a company that just didn't report, and unfortunately most of the companies since. Especially in Europe. Since they don't have such a serious level of trust to the government. The Euro report, thinking that they will fix everything by themselves.

Actually, one with example. When the eaves are attacked, please. In 2023. He will sign in about six o'clock in the morning. Our team arrived at about. The working day in Ukraine starts at night. Games are responsive. Computer is a private company. He's a fell is a very wealthy company that invests plenty of money in cyber security.

So, the responsive of gifts are arrives. You will not be kind of. And they were telling that we didn't know because communication didn't work. Of course, sounds a little bit funny right now, but at that time. We were asking for us. Please start no, no one who thinks everything by ourselves.

Since it is a crime. And we have the authorities to intervene and.

Well, Graham Christine. And. Our heads give equal to the CEO. He started telling them. You have five minutes. And our selecting will coming? And who are blessing? But this is a very bad example. Of how trust doesn't work? We were, and another important thing that I missed when we were speaking about response.

So when one had, we need to stop attack as soon as possible. We need to preserve. The evidence? As we are pleading that all these as war crimes. And this is where we need this level of trust. When companies are? And providing with everything.

I understand. Of what's happening?
~~~~
