# ゲームデータ (data/)

`index.html`（単一ファイル正本）から自動抽出したゲームデータです。
バランス確認やシミュレーションなど、ゲーム本体を開かずにデータだけを使うための置き場です。

## 注意

- これらの JSON は `tools/extract_data.py` による**生成物**です。手で編集しないでください
- 値を変えたいときは `index.html` 側を直してから、下のコマンドで再生成してください

```bash
python3 tools/extract_data.py          # data/ を再生成
python3 tools/extract_data.py --check  # 正本と data/ が一致しているか検証だけ行う
```

- 各 JSON の `_meta.source_sha256` は、生成元の `index.html` の SHA-256 です。どの版から抽出したかはこれで照合できます
- 関数で定義されている項目（強化の `desc` / `apply`、シナジーの `apply` など）は、JSON では `{"__function__": "関数のソース文字列"}` の形で保持しています

## ファイル一覧

| ファイル | 中身 |
|---|---|
| `enemies.json` | 難易度3種（DIFFS）、敵の基礎ステータス（FOE）、ボス5種（BOSS_KINDS）、中ボス3種（MIDBOSS_KINDS） |
| `upgrades.json` | 強化109種・12ツリー（UPGRADES）、シナジー10種（SYNERGIES） |
| `waves.json` | ウェーブ特性7種（WAVE_TRAITS）、分岐イベント（EVENTS） |
| `balance.json` | フィールド寸法・制限時間などの定数、ヒットストップ秒数、テレポート間隔、ダメージ式の要約、主要な計算式の関数ソース（waveEnemyCount / foeHpMul / foeDmgMul / xpRequired / waveTimeLimitFor） |
