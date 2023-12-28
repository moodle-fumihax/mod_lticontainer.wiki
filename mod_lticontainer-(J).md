## 概要
- [**mod_lticontainer**](https://github.com/moodle-fumihax/mod_autoattendmod.git) はMoodle のLTIカスタムパラメータの設定をサポートするモジュールである．
  - v1.2.0 (2022/07/10) 複数 Moodle Host のサポート
  - v1.3.0 (2022/07/19) JupyterHub API のサポート
  - **v1.4.0** (2023/08/27) REST サポート
- [**LTIContainerSpawner**](https://gitlab.nsl.tuis.ac.jp/iseki/lticontainerspawner) との組み合わせで使用する．
  - LTIContainerSpawner との組み合わせで使用しなければ意味は無い．

* 追加参照 Wiki
  * [**Moodle + JupyterHub**](https://gitlab.nsl.tuis.ac.jp/iseki/lticontainerspawner/-/wikis/Moodle-+-JupyterHub-(J))
  * [**LTIContainerSpawner**](https://gitlab.nsl.tuis.ac.jp/iseki/lticontainerspawner/-/wikis/md/LTIContainerSpawner(J))
<!--
(![](https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/4e4348d6-5145-44a0-90d1-5a6f434862fc/LTICTR_REST.png){width="30%"}
-->
<img src="https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/4e4348d6-5145-44a0-90d1-5a6f434862fc" width="65%">

- 注) Moodle 4.1.5 よりコアから **xmlrpc機能が削除**されたので，現在は ltictr_proxyから Moodleへの通信は **REST**を使用している．

## 機能
- **[LTIContainerSpawner](https://gitlab.nsl.tuis.ac.jp/iseki/lticontainerspawner/-/wikis/md/LTIContainerSpawner(J))** 用の **LTIカスタムパラメータ** の設定サポートを行う．
- Docker/Podmanホストとの通信機能を有する．(container_rsock.sh)
  - コンテナイメージの名称を取得する．
  - Volume のリモート作成（デフォルトではこの機能はOFF），リモート削除を行う．

## インストール
- Moodle ホストにログインし，root で作業．
```plaintext
# cd [Moodle Path]/mod
#  git clone https://github.com/moodle-fumihax/mod_lticontainer.git lticontainer
# chown -R [wwwサーバの実効ユーザ].[wwwサーバの実効グループ] lticontainer

adminユーザで Moodleにログインする
```

## 設定
### モジュールの設定（**"Over View"** Tab -> **Edit settings** ）
#### Settings of Container and LTI
- **JupyterHub (container host) URL**
  - JupyterHub に接続するためのURL． 例) [https://castor5.nsl.tuis.ac.jp:443](https://castor5.nsl.tuis.ac.jp)
- **Container system**
  - 使用するコンテナシステムを Docker と Podman から選択する．（Moodleのホストにインストールされている方を選ぶ）
- **Container user**
  - Docker または Podman が動くホスト上で，mod_lticontainer と通信を行うためのユーザを指定する．
  - このユーザは Docker または Podman のソケットを読み書き可能で，Moodleホストから ssh ログイン可能でなければならない．
- **Password of container user**
  - Moodleホストから ssh ログインする場合の **Container user** のパスワード．
- **JupyterHub API Token**
  - 設定ファイル (jupyterhub_lticontainer_config.py) の **api_token** と同じ値にする．少なくとも 8文字必要．
- **Show custom parameters**
  - Yes にすると，**LTI Edit** 画面の下部に現在のLTIカスタムパラメータが表示される．
- **Image name filter words**
  - **LTI Edit** 画面で **Container image** に表示されるコンテナイメージ名のフィルタリング指定．
  - 名前の一部の文字列を指定すると，それを含んだコンテナイメージ名のみ表示される（**AND選択**）．何も指定しない場合は，全てのコンテナイメージ名が表示される．
  - 文字列の先頭にマイナス（**\-**）を付けると，その文字列を含むコンテナイメージ名は表示されない（**OR選択**）．表示指定よりもこちらの指定が優先される．
- **Does mod_lticontainer create Docker volumes ?**
  - 設定を保存したタイミングで Dockerボリュームを作成するかどうかを指定する．
  - システム的には Yes/No どちらでもよい．

#### Settings of Dashboard and Charts
- **Use Dashboard function**
- **REST-RPC Token for the Web services**
  - Dashboard において，ユーザのデータを取得する（Server/Webサービスを利用する）ためトークンキー．キーの生成方法は下部を参照．  
- **Time period of Real Time Charts (s)**
- **Time period of Any Time Charts (s)**
- **Max users in Bar chart**
- **Max code cells in Bar chart**
- **Max users in Line chart** 

### Moodle(LMS) ホスト側
- WWWサーバの実効ユーザは，そのホームディレクトリについて書き込み可能でなければならない．(ssh の設定データを書き込む必要があるため)
  - 書き込可能でない場合は，"The web server process does not have write access to its own home directory. Please check the permissions" のエラーメッセージが表示される．
  - 例）Apache の場合，ユーザ apache は /var/www に書き込み権限がなければならない．
- Docker ホストを使用する場合は，Moodle ホスト側に，少なくとも docker-ce-cli/docker-cli がインストールされている必要がある．
- Podman ホストを使用する場合は，Moodle ホスト側に，少なくとも podman-remote がインストールされている必要がある．
- CentOS 7 の場合は **openssh-askpass** パッケージが必要．

### Docker/Podman ホスト側

- UNIXソケットファイルに対して，グループユーザが読み書き可能であること．
  - リモートコントロール用ユーザが UNIXソケットファイルのグループに属していること（UNIXソケットファイルにアクセスするため）．
- リモートコントロール用ユーザのログインシェルは不要．

### sh/container_rsock.sh
- Docker/Podman のリモートコントロール用シェルスクリプト．
- Moodleホストから ssh のポートフォワーディングを使って，Docker/Podman ホストに UNIXのソケットファイルを繋げる．
- Docker/Podman ホスト側に，sshでログイン可能な（ログイン）ユーザが必要．
  - そのユーザは Docker/Podman の UNIXソケットファイルを読み書き可能でなければならない．
  - 最も簡単な手法としては UNIXソケットファイルのグループに対して読み書きのパーミッションを与え，ユーザをそのグループに入れる．またはUNIXソケットファイルのオーナをユーザにしてしまう．
  - 接続確認用のスクリプト **check_rsock.sh** も用意している．
    - 例） ./check_rsock.sh docker jupyterhub.hogebar.jp docker pass_of_docker images 
- **トラブルシューティング (Podman)**
  - CentOS, Rocky Linuxでは一度設定しても元（root.root）に戻ってしまう．
  - `chown -R podman /var/run/podman/` ユーザがpodmanの場合．

### Server/Webサービスを利用するためのトークンの生成

1. 管理者IDで「サイト設定」 -\> 「一般」
   1. 「**拡張機能**」をクリック．
   2. 「**ウェブサービスを有効にする**」にチェックを入れる．
2. 「サイト設定」 -\> 「サーバ」 -\> 「ウェブサービス」 -\> 「外部サービス」
   1. 「**JupyterHub Notebook Logs**」の項目を確認．
   2. 「**JupyterHub Notebook Logs**」の 「許可ユーザ」をクリック．
2. 適当なユーザ（教師ロールのユーザ）を選択し，許可ユーザとする．
3. ウェブサービスのメニューまで戻って，「トークンを管理する」を選択．
4. 「追加」をクリック．
   1. ユーザ名に先程選択したユーザ名を入れる．
   2. サービスは「**JupyterHub Notebook Logs**」を選択
   3. 「変更を保存する」をクリック
5. 「トークンを管理する」まで戻ると，ユーザ用のトークンができているので，それをコピーする．
6. トークンを mod_lticontainer の設定画面の "**Settings of Dashboard and Charts**" / "**REST Token for Web services**" に設定する．
7. 設定が終わったら，LTI Editで一度保存を行うこと．**保存を行わないと設定が LTIに反映されない．**

### 未サポート
#### Moodle with CentOS7
- **openssh-askpass** パッケージが必要．
- podman-remote で --url オプションが使用できないので，docker をインストールする．

#### Moodle 3.9.0 以下
- Moodle 3.9.0 以下では lti プラグインのカスタムパラメータを保存するカラムが VARCHAR(255) であるため，カスタムパラメータが255バイトを超えると，データベースへの書き込みに失敗する．
- どうしても3.9.0 以下で動かしたい場合は，以下のコマンドで **instructorcustomparameters** カラムを **longtext** に変換する．
  - **`alter table mdl_lti modify column instructorcustomparameters longtext;`**

## 操作（Tab）
### Over View
- 現在の設定を表示
- **Edit settings** から設定画面に移動可能．
- 
### Dashboard
- Dashboard 機能を使用するには [**Ltictr_Proxy**](https://gitlab.nsl.tuis.ac.jp/iseki/lticontainerspawner/-/wikis/md/Ltictr_Proxy(J)) を動かさないといけない．

<img src="https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/8319005a-12ce-47c7-b179-d973a4a78b64" width="70%">

### Charts
- Charts 機能を使用するには [**Ltictr_Proxy**](https://gitlab.nsl.tuis.ac.jp/iseki/lticontainerspawner/-/wikis/md/Ltictr_Proxy(J)) を動かさないといけない．
#### 直近 Charts
- デフォルトで直近 90分間のチャートを表示．
<img src="https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/c46795b2-d5df-4473-b790-5a294cddb6fb" width="60%">

#### 任意の期間の Charts
- デフォルトで過去7日間のチャートを表示．
<img src="https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/00180b43-0553-4d93-bcd2-cbc89429e2ad" width="60%">

<img src="https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/55fecf1b-5d6d-4a19-87fd-c35e56c5082b" width="60%">

### LTI Connections
- 制御下に置く，LTIコネクション（外部ツールのインスタンス）の一覧
- **Edit settings** をクリックすると，制御から外す（表示しない）ネクションを指定する画面に移動．
- 表示されている LTI Nameをクリックするこことにより **LTI Edit** を表示．

### Docker Volumes
- JupyterHubホストで使用しているボリューム一覧（そのコースで使用しているボリュームのみ）とその削除．
- Personal volume は操作対象外．
- ここで表示されるボリューム名は，省略された名前．
  - ボリュームのフルネーム（正式名）： **lms\_\[ vol | sub | prs \]\_\[ボリューム名\]\_\[コースID\]\_\[MoodleホストのFQDN\]**
  - 例：**lms_vol_abc_98_el.mml.tuis.ac.jp**

### JupyterHub User
- もしユーザが **500:Internal Server Error** と共にJupyterHubにログインできなくなった場合，このタブで該当ユーザのエントリを削除する．なお，一般ユーザは自分自身のエントリーについては削除することができる．


### LTI Edit
- LTI（外部ツール）インスタンスのカスタムパラメータを書き換える．
  - 通常は DB上のデータを書き換えるだけ．
  - カスタムパラメータ自体は，JupyterHubに実際に接続（ログイン）した時に送られる．
  - 設定により，データを更新したタイミングで Dockerのボリュームを作成するように設定することも可能．
* LTI カスタムパラメータの設定画面 
<img src="https://github.com/moodle-fumihax/mod_lticontainer/assets/95947474/52b67680-a8b0-4f47-bc51-c8ff5fb5e77d">

#### Accessible users
- LTIカスタムパラメータ **lms_users** に対応．
- Volumeセクションで記述したボリュームをマウントできるユーザを指定する．
- ユーザはMoodleのユーザ名を，カンマ（,）または空白で区切って記述する．
- デフォルト（空欄）では全てのユーザがボリュームをマウントできない．
- アスタリスク（**\***）は全てのユーザがボリュームをマウントできることを表す．

#### Teachers
- LTIカスタムパラメータ **lms_teachers** に対応．
- コースの教師を指定する．指定の仕方は，**lms_user** と同じ．アスタリスク（**\***）も使用できるが，使う意味はない．（全員教師？）
- 途中で教師のメンバを変更した場合は，**Task volume** および **Submit volume** のオーナが教師グループから外れる可能性があるので，注意が必要．
- **教師の特権**
  - 教師はマウントの制御の影響を受けない（どのような場合でもマウント可能）
  - **Task volume**, **Submit volume** 内の読み書きが可能で，この中のファイルを削除できる．
    - 学生は **Task volume** には書き込みできない．
    - 学生は **Submit volume** 内のファイルについて，このボリューム内に自分でコピーしたもの以外にはアクセスできない．
      - 教師が Submit volume 内でコピーしたものは，学生でもアクセスできる.（提示教材扱いになる）
  - ボリュームのアクセス名の先頭に マイナス（**\-**） を付けた場合，教師に対してのみアクセス用のリンクが張られる（-が削除された名前でリンクが張られる）．
    - 学生にリンクによるアクセスをさせたくない場合に使用（セキュリティ的な意味ではなく，操作上の学生の混乱を少なくさせるためのもの）
    - **Personal volume** を使うときに，**Task volume** にマイナス付きのリンク名を指定してボリューム名を同じにすると教材配布に便利．
  - 環境変数 **GRANT_SUDO** が **no** であっても，コンテナ内で **sudo** コマンドが使用できる．

#### Container image
- LTIのカスタムパラメータ **lms_image** に対応．
- 起動するコンテイメージを指定する．デフォルトの場合は，設定ファイルで指定したイメージ．
- Jupyter Lab/Notebook 以外のイメージを選択した場合は，高い確率で起動不能となる．
  - 設定の **Image name filter words** で表示するコンテナイメージ名にフィルターを掛けることが可能．

#### Default URL
- LTIカスタムパラメータ **lms_defurl** に対応．
- Lab か Notebook のどちらにアクセスするかを指定する．デフォルトは設定ファイルで指定したURL．
- Lab を指定した場合，起動するコンテイメージが Labをサポートしていないと 404 not found になる．

#### CPU Limit
- **lms_cpulimit** に対応．
- コンテナ内での CPU数の上限．

#### Memory Limit
- **lms_memlimit** に対応．
- コンテナ内での メモリの上限．
- CPU Limit は 0.1 でも結構動くが，メモリ 120Mぐらいだと JupyterHub/singleuser のコンテナは起動しない．
  - 140M くらいだと何とかコンテナは起動するが，ほぼ使えない．
  - 180M くらいで何とか使用できるようになる．
  - mod_lticontainer では，余裕を考えてきりのいい 200M から表示．

#### Volume セクション
- **Task volume**, **Submit volume** はユーザが JupyterHub にアクセスしたときに（許可があれば）マウントされる．
  - アクセス（マウント）可能ユーザの書き方は **lms_users**（Accessible users） と同じ．ただしデフォルト（空欄）では，全てのユーザが許可される．
  - **lms_users**（Accessible users）よりも，ここで指定される個々の許可ユーザの方が優先される．
  - アスタリスク (**\***) も使用できるが使用する意味はない． 空欄にしておけば良い．
  - デフォルトでは誰かが jupyterHubにアクセスしてログインした瞬間に（ボリュームが存在しなければ）ボリュームが作成され，マウントされる．
    - 設定の **Does mod_lticontainer create Docker volumes?** でボリュームの作成タイミングを変更可能．
- **Personal volume** は実際にはボリュームはマウントされず，ユーザのホーム領域（の一部）がそのまま使用される．
  - ユーザ毎に違う自分の領域が使用できるので，個人の（コース毎の）作業場として使用する．
- マウントしたボリューム（Personal volumeも含む）には，アクセス名によるシンボリックリンクでアクセス可能．
  - ボリュームの再利用に便利．
  - コースの LTIコネクション（インスタンス）毎に，ユーザに見せるディレクトリを変更できる．
  - マウントポイントだけ存在して，実際にはマウントされてないボリュームとの識別に便利．
    - マウントポイントは，ボリュームを外した場合もそのまま残り見た目が良くない．ドット（.） ディレクトリの下に隠すと良い．（デフォルトでは .volumes）
- Volume のマウントをカスタムパラメータから削除するには，アクセス名の無いエントリを作成する．
  - Personal Volume については，カスタムパラメータから削除すると，存在自体を忘れてしまう可能性があるので注意（自分のディレクトリを見て確認可能）
- ボリューム名の指定について
  - アルファベット小文字，及び数字のみ使用可能
  - 三種類のボリューム（vol, sub, prs）について，同じボリューム名が指定できる．
- アクセス名について
  - 漢字指定可能
  - ドット（.）を指定すると，ボリュームのフルネームでリンクが作られる．（ln -s ボリューム名 . が実行されるため）
  - アクセス名の無いエントリを作成すると，カスタムパラメータから削除される．
  - ボリュームのアクセス名の先頭に マイナス（**\-**） を付けた場合，教師に対してのみアクセス用のリンクが張られる（-は削除されてリンクが張られる）

##### Task volume
- LTIカスタムパラメータの **lms_vol\_ボリューム名=アクセス名: 許可ユーザ** に対応．
- 課題提示用ボリューム．教師は書き込み可能だが，学生は読み出しのみ可能．
- Volumes タブで削除可能
- パーミッション：rwxrwsr-x, オーナ：一番最初にアクセスした教師，グループ：教師

##### Submit volume
- LTIカスタムパラメータの **lms_sub\_ボリューム名=アクセス名: 許可ユーザ** に対応．
- 課題回収用ボリューム．教師は読み出し（書き込み，削除：これはオーナのみ）が可能だが，学生は課題の提出（書き込み）と自分の提出した課題にのみアクセス（読み出し，削除）可能．
- ただし，教師が Submit volume 内でコピーしたものは，学生でもアクセスできる.
- Volumes タブで削除可能
- パーミッション：rwxrwsrwt，オーナ：一番最初にアクセスした教師，グループ：教師

##### Personal volume
- LTIカスタムパラメータの **lms_prs\_ボリューム名=アクセス名: 許可ユーザ** に対応．
- これはユーザの専用ボリュームに恒久的に作成されるディレクトリである．
- ユーザ本人しかアクセスできない．（コンテナ起動時の管理プロセスを除く）
- Task volume, Submit volume は Volumes タブで削除可能だが，これは一度作成するとシステムの管理者またはユーザ本人しか削除できない
- **Task volume と同じ名前（ボリューム名）で作成すると，コンテナ起動時に Task volume の内容がここにコピーされる．**（上書きは禁止）
  - 教材（課題）配布に使用するのが主な目的．
  - 取り扱いが面倒だが，上手く使えば強力（だと思う）．
- 許可ユーザに名前がない場合は，ディレクトリに対して何の操作も行われない．（ディレクトリ自体は存在）
  - アクセス名からのリンクは行われない．
  - Task volume と同じ名前（ボリューム名）にしても，コピーは行われない．

#### その他のカスタムパラメータ
- **lms_sessionifo**
  - このモジュールのインスタンスIDと対応する LTIコネクション（外部ツール）のインスタンスのIDが自動的に設定される．例）lms_sessionifo=6,13
  - ユーザが気にすることは何もない．このデータは実際には [**Ltictr_Proxy**](https://gitlab.nsl.tuis.ac.jp/iseki/lticontainerspawner/-/wikis/md/Ltictr_Proxy(J)) に送られる．
- **lms_iframe**
  - iframe サポート．自動的に設定される．
  - host_url を設定しなくとも動くが，デフォルト設定の host_url ではセキュリティ的には少し甘い．可能ならば実際のURLを設定する．
  - ホストの Python のバージョンが 3.7以下の場合は使用できない（jupyterhub のエラーになる）．
    - tornado が cookie の samesite を処理できないため．
      - jupyterhub のエラーメッセージ：http.cookies.CookieError: Invalid attribute 'samesite'
    - Webブラウザによっても使用できない場合がある．
  - iframe 機能を試す場合は，設定ファウルの以下の 3行のコメントを外す必要がある．

    ```python
    # if you charenge to show iframe, uncomment bellow 3 lines.
    #if sys.version_info >= (3, 8) :
    #   cookie_options = { "SameSite": "None", "Secure": True }
    #   c.JupyterHub.tornado_settings["cookie_options"] = cookie_options
    ```
- 現時点で（実装しているけど）使用していないカスタムパラメータ．
  - lms_option ：コマンドオプション．そのうち使うかも．
- このモジュールが使用するもの以外の カスタムパラメータには一切影響を及ぼさない．

#### LTIカスタムパラメータ表示
- 設定の **Show custom parameters** で Yes を選択すると，現在のLTIカスタムパラメータが表示される．

## 運用例
### 課題の作成
1. 設定
   - Accessible users : **空欄**
   - Teachers : 自分のユーザ名
   - Container image : 課題で使用するイメージ．
   - Task volume, Submit volume, Personal volume をそれぞれ一つずつ使用する．
       - **Volume Name は全て同じ名前にする．**
       - Task volume : 先頭にマイナス（**\-**）を付けたアクセス名．許可ユーザ(Accessible Users)に **自分のユーザ名**．
       - Submit volume : 課題収集用ボリューム．適切なアクセス名を付ける．許可ユーザ(Accessible Users)は **空欄**．
       - Personal volume : 学生の作業用ボリューム．適切なアクセス名を付ける．許可ユーザは(Accessible Users) **空欄**．
2. JupyterHub にログイン．
3. Task volume 内で教材を作成．
   - Task volume 内で作成した教材は学生が JupyterHub にログインした際に，自動的に Personal volume へコピーされる．

### 課題の公開
1. 設定
   - Accessible users : **\*** に変更．
   - Task volume : 許可ユーザ(Accessible Users)を **空欄に変更**．学生には Task volumeは表示されない．

### 課題の実施と提出（学生）
1. **学生は Personal volume 内にあるファイルを使って，そのまま課題を行う．**
1. 課題用ファイルが壊れた，または最初からやり直したい場合は，課題用ファイルを削除またはリネームしてログインし直す．
2. 提出は，課題ファイルを指定された提出用 Submit volume にコピーする．
   - ファイル提出の際には **submit** コマンドが使用できる．submit コマンドはファイル名にユーザ名を自動的に付け加えて，Submit volumeにコピーする．
       - 例）!submit kadai-1.ipynb

### 課題の収集
1. 課題の〆切
   - 課題を締め切る場合は，Submit volume の許可ユーザ欄に **自分のユーザ名 または採点を行う教師のユーザ名** を入れる．
      - 採点を行う教師以外は Submit volume にアクセスできなくなる．
   - 採点には，**extract**, **tocsv** コマンドが使用できる．


## 参考
### 口頭発表
- [Moodle Moot 2022](https://moodlejapan.org/course/view.php?id=89), Slide：[Moodle_JupyterHub.pdf](uploads/437b4e14fd3a3440bf4e2d9b001ce4c7/Moodle_JupyterHub.pdf) (2022/2/19)
### 論文
- "[LTI カスタムパラメータによる Moodle - JupyterHub 連携に関する研究](https://moodlejapan.org/pluginfile.php/17442/mod_resource/content/1/proceedings2022.pdf)" 井関 文一, 浦野 真典, 日本ムードル協会全国大会発表論文集 10, pp.20-25, 2022年7月22