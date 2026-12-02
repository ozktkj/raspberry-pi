# ラズパイ講座 データ記録 Session 4：Djangoを常駐させる

**対象：** Stage 1・Stage 2 受講者（Session 3：Django修了者）  
**時間：** 60分  
**使用機材：** Raspberry Pi CM5 + CM5 I/O Board  
**接続方法：** RaspberryConnect でリモートターミナル接続  
**閲覧端末：** 学生用WiFiに接続したスマホまたはタブレット  
**前提：** Session 3（Django）修了・`~/rfid_site` にDjangoプロジェクトが存在すること

---

## インデックス

1. 導入・なぜ常駐が必要か
2. Step 1：Gunicornをインストールして動作確認する
3. Step 2：systemdサービスファイルを作成する
4. Step 3：自動起動を有効化する
5. Step 4：再起動して動作を確認する
6. 動作確認・発展課題

---

## 導入

### runserverとGunicornの違い

Session 3では `python manage.py runserver` でDjangoを起動した。  
このコマンドはターミナルを閉じると止まってしまう。

```
runserver の問題点：
・ターミナル（RaspberryConnect）を閉じると止まる
・ラズパイを再起動すると止まる
・開発用途向けで本番には適さない
```

Gunicorn を systemd に登録すると：

```
電源ON
 → systemd がサービスを自動起動
 → Gunicorn が Django を起動
 → ターミナル接続なしでブラウザからアクセスできる
```

---

## Step 1：Gunicornをインストールして動作確認する

### 1-1：Gunicornをインストールする

```bash
pip install gunicorn --break-system-packages
```

インストール確認：

```bash
which gunicorn
```

表示されたパスをメモする（例：`/usr/local/bin/gunicorn`）。  
このパスは Step 2 のサービスファイルで使用する。

**Q1. `which gunicorn` は何を表示するコマンドか？**

### 1-2：Gunicornで手動起動して動作を確認する

```bash
cd ~/rfid_site
gunicorn config.wsgi --bind 0.0.0.0:8000
```

スマホのブラウザで `http://<ラズパイIP>:8000` にアクセスし、ログ一覧が表示されることを確認する。

確認後、`Ctrl + C` で停止する。

**Q2. `runserver` のときと表示は同じか？　何が違うか？**

---

## Step 2：systemdサービスファイルを作成する

### 2-1：サービスファイルを作成する

```bash
sudo nano /etc/systemd/system/rfid_django.service
```

以下を記述する：

```ini
[Unit]
Description=RFID Django App
After=network.target mariadb.service

[Service]
User=pi
WorkingDirectory=/home/pi/rfid_site
ExecStart=/usr/local/bin/gunicorn config.wsgi --bind 0.0.0.0:8000
Restart=always

[Install]
WantedBy=multi-user.target
```

> `ExecStart` の `/usr/local/bin/gunicorn` は Step 1-1 でメモしたパスに合わせる。

保存して終了：`Ctrl + X` → `Y` → `Enter`

**Q3. `After=mariadb.service` はなぜ必要か？**

**Q4. `Restart=always` を設定するとどうなるか？**

---

## Step 3：自動起動を有効化する

### 3-1：systemdにサービスを登録して起動する

```bash
sudo systemctl daemon-reload
sudo systemctl enable rfid_django
sudo systemctl start rfid_django
```

### 3-2：起動状態を確認する

```bash
sudo systemctl status rfid_django
```

`active (running)` と表示されれば起動している。確認後は `q` で終了。

スマホのブラウザで `http://<ラズパイIP>:8000` にアクセスし、ログ一覧が表示されることを確認する。

---

## Step 4：再起動して動作を確認する

### 4-1：ラズパイを再起動する

```bash
sudo reboot
```

RaspberryConnectの接続が一度切れる。1〜2分待ってから再接続する。

### 4-2：スマホで確認する

ターミナルを開かずに、スマホのブラウザで直接アクセスする：

```
http://<ラズパイIP>:8000
```

ログ一覧が表示されれば**常駐化成功**。

### 4-3：サービスの状態を確認する

```bash
sudo systemctl status rfid_django
```

---

## 動作確認・発展課題

### 動作確認

- [ ] `which gunicorn` でパスが表示された
- [ ] Gunicornで手動起動してスマホから確認できた
- [ ] サービスファイルを作成できた
- [ ] `systemctl enable` で自動起動を登録できた
- [ ] 再起動後、ターミナルなしでスマホからアクセスできた

---

### 発展課題

**課題A：サービスのログを確認する**  
Gunicornのログをリアルタイムで確認してみよう：

```bash
sudo journalctl -u rfid_django -f
```

スマホでページにアクセスするたびにログが流れることを確認する。  
終了は `Ctrl + C`。

**課題B：サービスを一時停止・再開する**  
以下のコマンドを試して、サービスを止めたり再開したりしてみよう：

```bash
sudo systemctl stop rfid_django    # 停止
sudo systemctl start rfid_django   # 起動
sudo systemctl restart rfid_django # 再起動
```

**課題C：Djangoのコードを変更して反映させる**  
テンプレートを修正した後、変更をGunicornに反映させるにはどうすればよいか考えよう。

---

## 本日のまとめ

| 学んだこと | 内容 |
|-----------|------|
| Gunicorn | 本番向けWSSGIサーバー。runserverの代替 |
| systemd | Linux のサービス管理。自動起動・自動再起動を設定できる |
| After= | サービスの起動順序を制御する |
| Restart=always | 異常終了時に自動で再起動する |

---

*神戸テック ラズパイ講座 データ記録 Session 4：Djangoを常駐させる*
