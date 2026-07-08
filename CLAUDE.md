# CLAUDE.md

## プロジェクト概要

MIDI機器の入力確認と音出しテストができる日本語UIのWebアプリ。
「初心者が機器を繋いだら、マニュアルなしで音が鳴るところまで行ける」ことを最優先にしている。

## 構成方針（重要）

- **`index.html` 1ファイル完結**。HTML/CSS/JSをすべてインライン。ビルドツール・フレームワーク・外部依存・音源ファイルは使わない
- `file://` で直接開いて動くことを維持する（`fetch` や ES modules など `file://` で動かないものを導入しない）
- 対象ブラウザは Chrome / Edge（Web MIDI API必須）
- UIテキスト・コードコメントは日本語

## アーキテクチャ

`index.html` 内のscriptはセクションコメント（`// ---------- 名前 ----------`）で区切られている:

- **音（Web Audio）**: AudioContextの初期化と有効化。自動再生制限対策として、オーバーレイ＋任意のクリック/キー入力で `ensureAudio()` を呼ぶ。ヘッダーのバッジ（`#audioStatus`）に有効/無効を常時表示
- **シンセ**: `playSynth`/`stopSynthVoice`。`activeVoices` Mapでノートごとに管理
- **ドラム音源**: すべてWeb Audioで合成（ノイズバッファ＋フィルタ、周波数スイープ）。`SOUNDS` が選択可能な音の一覧、`GM_DEFAULT` がノート→音IDの初期割り当て
- **ノート入口**: `noteOn(note, velocity, ch)` が全入力（MIDI・画面クリック）の共通入口。`isDrumRoute(ch)` でドラム/シンセを振り分け（デフォルト: ch10=ドラム）
- **ドラムパッドUI**: 動的生成。ドラッグ並べ替え（HTML5 DnD、⠿ハンドル起点）、×削除、未知ノートの自動追加（`addPadIfMissing`）
- **シーケンサー**: `<details>` で折りたたみのおまけ機能。16ステップ、`setInterval` 駆動。行はパッドと連動し `seqRebuild()` で再構築。⏺録音中は `seqRecordHit()` が最近傍ステップに量子化して配置
- **ログ / デコード**: `decodeMessage()` がMIDIバイト列を日本語テキスト化。クロック系はデフォルト非表示
- **Web MIDI**: `requestMIDIAccess` → 全inputに `onmidimessage`、`onstatechange` で抜き挿し検知

## 永続化（localStorage）

| キー | 内容 |
|---|---|
| `midi-rakuraku-drummap` | ノート→音IDの割り当て |
| `midi-rakuraku-padlayout` | パッドの並び順 `{ order: [...] }` |
| `midi-rakuraku-seq` | シーケンサーの `{ bpm, pattern }` |

## 検証方法

実機MIDI機器がないと完全な動作確認はできないが、構文チェックは以下で行う:

```powershell
node -e "const fs=require('fs');const html=fs.readFileSync('index.html','utf8');const js=html.substring(html.indexOf('<script>')+8,html.indexOf('</'+'script>'));try{new Function(js);console.log('Syntax OK')}catch(e){console.error(e.message)}"
```

（PowerShellの `Get-Content` はエンコーディングを壊すことがあるため、Node側でUTF-8として読むこと）

## 設計上の約束事

- 新しい操作UIを足すときは「なにも知らない初心者が説明なしで使えるか」を基準にする
- パッド/鍵盤のクリック＝発音。並べ替え・削除・設定変更のUIは発音と混ざらないよう `stopPropagation` する
- ユーザーが変更した状態（音割り当て・並び・パターン）は必ずlocalStorageに自動保存する
- ドラムはワンショット（noteOffで止めない）、シンセはnoteOffで止める
