# Splice

A frame-accurate stitching bench for AI-generated video clips.
Everything runs in your browser — **your video files are never uploaded anywhere.**

生成AI動画クリップを繋ぐための、フレーム単位の作業台です。
処理はすべてブラウザ内で完結し、**動画がサーバーに送られることはありません。**

---

## English

### The problem

When you chain clips with a first-and-last-frame workflow (FL2V), the last frame of
clip N and the first frame of clip N+1 are *the same image*. Concatenate them
naively and the motion stutters for one frame at every junction.

Fixing this in a normal NLE means squinting at a timeline. Splice puts the
boundary frames side by side and lets you flip between them.

### What it does

- **Junction strips** — see the last frames of clip A and the first frames of clip B
  next to each other, with the frames you're discarding struck out.
- **A/B flip** — hold `Space` (or turn on auto-flip) to alternate between the two
  boundary frames in place. Duplicate frames become obvious instantly; this is far
  more sensitive than looking at them side by side.
- **Trim by frame** — drop N frames from the end of A and M frames from the start of B.
  The window loads 8 frames per side and extends on demand.
- **Bridge PNG export** — when two clips don't connect, export the two boundary
  frames as full-resolution PNGs plus a manifest JSON. Feed those into your
  generator as first/last frame, and bring the resulting bridge clip back in.
- **Junction preview** — render just the frames around one junction and loop it,
  down to 0.1× speed.
- **Concat export** — trims every clip, re-encodes to a consistent bt709 / TV-range
  H.264, and concatenates.

### Usage

Just open the deployed page, or serve `index.html` locally:

```
npx serve
# or
python3 -m http.server 8000
```

It will not work from `file://` — ES modules and Web Workers need an HTTP origin.

On first use the page downloads ffmpeg.wasm (~30 MB) from unpkg.

### Notes

- Clips should share the same resolution and frame rate. Mismatches are flagged;
  the junction preview scales to the A side, but the final concat expects them to match.
- PNGs are exported with the standard TV-range → full-range conversion, matching how
  the source plays back. The "full range" checkbox forces an extra expansion and is
  only needed if exports look washed out.
- Frames beyond the initial 8-frame window are fetched by seeking. On unusual
  encodings the frame index could in principle be off by one.

### License

**GPL-3.0-or-later.**
This tool loads [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm)
(`@ffmpeg/core`, GPL-2.0-or-later) at runtime.

---

## 日本語

### 何のためのものか

FL2V（先頭・末尾フレーム指定）でクリップを繋いでいくと、クリップ N の最終フレームと
クリップ N+1 の先頭フレームは**同じ画**になります。そのまま連結すると、繋ぎ目ごとに
1フレーム分だけ動きが止まります。

通常の編集ソフトでこれを直すのは、タイムラインを目を凝らして見る作業になります。
Splice は境界フレームを並べ、切り替えて見比べられるようにしたものです。

### できること

- **繋ぎ目のフィルムストリップ** — A の末尾と B の先頭を並べて表示。捨てるコマは
  赤いハッチで潰れます
- **A ⇄ B の切り替え** — `Space` を押している間だけ反対側を表示。自動フリップも
  あります。同じ位置で交互に切り替えると、同じ画かどうかが一目で分かります
- **フレーム単位のトリム** — A の末尾から N コマ、B の先頭から M コマを捨てる。
  表示は片側8コマから始まり、必要に応じて広げられます
- **橋 PNG の書き出し** — 繋がらない箇所では、両端のフレームをフル解像度 PNG と
  manifest JSON で書き出せます。これを生成側に first/last frame として渡し、
  できた橋クリップを戻して繋ぎます
- **繋ぎ目プレビュー** — 繋ぎ目の前後だけを繋いでループ再生。0.1倍速まで落とせます
- **連結して書き出し** — 全クリップをトリムし、bt709 / TV レンジで揃えて連結します

### 使い方

公開ページをそのまま開くか、`index.html` をローカルサーバー経由で開いてください。

```
npx serve
# または
python3 -m http.server 8000
```

`file://` では動きません（ES modules と Web Worker に HTTP オリジンが必要です）。

初回は unpkg から ffmpeg.wasm を約 30MB 取得します。

### 注意

- クリップの解像度と fps は揃っている前提です。異なる場合は警告が出ます
- PNG は通常どおり TV レンジ → フルレンジに変換して書き出されます。
  「フルレンジ」チェックはさらに伸長する強制オプションで、書き出しが眠く見える
  ときだけ使ってください
- 最初の8コマより外はシークして取得しているため、特殊なエンコードの素材では
  フレーム番号が1コマずれる可能性があります　

### ライセンス

**GPL-3.0-or-later**
実行時に [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm)
（`@ffmpeg/core`、GPL-2.0-or-later）を読み込みます。
