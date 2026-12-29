---
title: "Claude Code に「音楽作れたらいいんだけど」と言ったら、Node.js で作曲してくれた"
emoji: "🎵"
type: "tech"
topics:
  - claudecode
  - javascript
  - nodejs
  - ffmpeg
published: true
---

## はじめに

個人開発しているアプリの紹介動画に、音がありませんでした。Instagram の Web の投稿画面では曲を付けられず、フリー素材を探すと利用条件の確認が要ります。

そこで Claude Code に、明るくて著作権を気にしなくていい曲が1つ欲しいこと、そして「あなたが音楽を作れたらいいんだけど」と伝えました。返ってきたのは **267行の JavaScript** です（調整後の行数）。音楽ライブラリも、音の素材も、音楽生成 AI も使わず、音の波を計算して WAV ファイルを書き出します。

聴いてみると、イメージぴったりでした。この記事では、その仕組みと、AI に曲を作ってもらって分かったことを書きます。

![8小節の楽譜。上から旋律、和音、低音、リズム](/images/claude-code-synthesize-bgm-nodejs/score.png)
*できた曲の8小節。上から旋律・和音・低音・リズムです*

この曲を付けた動画です。

https://youtu.be/slUjC0Ww4wc

## 約40行で「ドミソド」を鳴らす

音は、1秒に44,100個並んだ数の列です。だから曲作りは「長い配列に波を足していく」作業になります。仕組みだけを取り出すと、これで動きます。

```js:mini.mjs
import { writeFileSync } from "node:fs";

const RATE = 44100;
const total = RATE * 3; // 3秒
const out = new Float32Array(total);

// 鍵盤の番号（ラ = 69）を、1秒にゆれる回数へ。右隣の鍵盤は2の12分の1乗倍
const hz = (midi) => 440 * 2 ** ((midi - 69) / 12);

const marimba = (at, midi) => {
  const from = Math.round(at * RATE);
  for (let i = 0; i < RATE && from + i < total; i++) {
    const t = i / RATE;
    const wave = 2 * Math.PI * hz(midi) * t;
    // 4倍の高さの波を、叩いた瞬間だけ混ぜると木琴らしくなる
    const v = Math.sin(wave) * Math.exp(-6 * t) + 0.35 * Math.sin(wave * 4) * Math.exp(-18 * t);
    out[from + i] += v * 0.3; // 代入ではなく足す。重なった音が和音になる
  }
};
[60, 64, 67, 72].forEach((midi, i) => marimba(i * 0.4, midi));

// WAV は、先頭の44バイトに形式を書いて、あとは数を並べるだけ
const wav = Buffer.alloc(44 + total * 2);
wav.write("RIFF", 0);
wav.writeUInt32LE(36 + total * 2, 4);
wav.write("WAVEfmt ", 8);
wav.writeUInt32LE(16, 16);
wav.writeUInt16LE(1, 20); // 圧縮なし
wav.writeUInt16LE(1, 22); // モノラル
wav.writeUInt32LE(RATE, 24);
wav.writeUInt32LE(RATE * 2, 28);
wav.writeUInt16LE(2, 32);
wav.writeUInt16LE(16, 34); // 16ビット
wav.write("data", 36);
wav.writeUInt32LE(total * 2, 40);
out.forEach((v, i) => wav.writeInt16LE(Math.round(Math.max(-1, Math.min(1, v)) * 32767), 44 + i * 2));
writeFileSync("mini.wav", wav);
```

`node mini.mjs` で `mini.wav` ができます。

## 弦の音は、でたらめな数から作る

ウクレレ風の伴奏には、Karplus-Strong という方法が使われていました。でたらめな数を短い輪に入れ、隣と平均しながらぐるぐる読みます。

```js
const size = Math.round(RATE / hz(midi)); // 輪の長さが、音の高さになる
const string = Float32Array.from({ length: size }, noise);
let i = 0;
const next = () => {
  const v = string[i];
  const j = (i + 1) % size;
  // 平均するたびに角が取れる。0.5 より少し小さいので、弦のように消えていく
  string[i] = 0.4965 * (v + string[j]);
  i = j;
  return v;
};
```

低音は正弦波、リズムは雑音をすぐ消したものです。どの楽器も数行で書けます。

![楽器ごとの波の形](/images/claude-code-synthesize-bgm-nodejs/waves.png)
*楽器ごとの、出だし0.25秒の波*

## 曲はただの配列

和音は8小節で1まわり、旋律は「何拍目に、鍵盤の何番」の組です。

```js
const PROGRESSION = ["C", "G", "Am", "F", "C", "Am", "F", "G"];
const MELODY = [
  [[0, 76], [0.5, 79], [1.5, 84], [2.5, 83], [3, 79]], // 1小節目
  // …8小節ぶん
];
```

コードで作る良さを一番感じたのは、**動画の長さにぴったり合わせられる**ことです。小節の数を先に決め、1拍の長さを少しだけ伸び縮みさせます。

```js
const BAR = 2.07; // 1小節の目安。だいたい 116 BPM
const TAIL = 1.6; // 終わりの和音のための時間
const bars = Math.max(2, Math.round((seconds - TAIL) / BAR));
// 余った時間は拍に配る。途中で切れず、最後の和音で終わる
const beat = (seconds - TAIL) / bars / 4;
```

16秒のショートでも2分の解説動画でも、最後は和音で終わります。動画に付けるのは ffmpeg です。映像は作り直さず、音量だけそろえます。

```bash
ffmpeg -i silent.mp4 -i song.wav -map 0:v -map 1:a -c:v copy \
  -af loudnorm=I=-16:TP=-1.5:LRA=11 -ar 48000 -c:a aac -b:a 192k out.mp4
```

57本の動画に、この1曲を付けました。

## Claude は音を聴けない

Claude Code は、作った曲を聴けません。本人もそう断ったうえで、確かめられることと、確かめられないことを分けていました。

| 見たいこと | 確かめ方 |
| --- | --- |
| 長さが動画と合うか | `ffprobe` で測る（ずれは0.1秒以内） |
| 音が割れていないか | ffmpeg の `volumedetect` で最大の音量を見る |
| 音の重なり方 | スペクトログラム（音を絵にしたもの）を見る |
| いい曲か | **人が聴く** |

最後の1行だけは、人の仕事です。

## 直したつもりが、直っていなかった

スペクトログラムを見た Claude は「低音が少し強いので抑えます」と言い、`sed` で音量を 0.3 から 0.22 に書き換えました。ところが、書き換わっていませんでした。

```bash
# 1行に並んだ形を探したが、直前に整形ツールが引数ごとに改行していた
sed -i '' 's/add(at, length, 0.3, 0,/add(at, length, 0.22, 0,/' make-bgm.mjs
```

`sed` は、一致する所が無くてもエラーになりません。気づいたのは、曲を採用したあと、解説を書くためにコードを読み直したときです。私も聴いて「ぴったり」と言っていたので、耳でも気づけませんでした。

直し直すときは、結果を数で確かめました。150Hz より低い音の平均が -21.7 dB から -22.8 dB に下がっています。

```bash
ffmpeg -i song.wav -af lowpass=f=150,volumedetect -f null -
```

「直しました」ではなく「直した結果、この数がこう変わりました」まで求める。音に限らず、AI に頼むときに効く確かめ方だと思います。

## まとめ

- 短い BGM なら、ライブラリ無しの Node.js で作れる
- 曲がコードなので、長さ・速さ・楽器の釣り合いを数字で変えられる
- AI は音を聴けない。測れることは測らせて、良し悪しは人が決める
- `sed` の置き換えは黙って空振りする。変わったことを測って確かめる

なお、素材は使っていませんが、旋律が既存の曲と似ていないかまでは調べていません。大きな作品に使うなら、そこも確かめたほうが安心です。

曲を付けた動画で紹介しているのは、在庫が少ない商品に「残り○点」を出す無料の Shopify アプリ「[在庫わずかバッジ](https://apps.shopify.com/shopify-application-568?utm_source=zenn&utm_medium=article&utm_campaign=original-bgm)」です。
