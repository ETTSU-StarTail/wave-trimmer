# 音声波形トリマーアプリ設計メモ

## どんなアプリか

### アプリの目的
このアプリは、ユーザーが音声ファイルをアップロードし、その波形を視覚的に表示しながら、再生位置を操作し、指定した範囲を切り出して新しい音声ファイルとしてダウンロードすることを目的としています。主に音声編集の簡易ツールとして機能し、ブラウザ上で動作するWebアプリケーションです。

### アプリの概要
- **技術スタック**: HTML5, CSS3, JavaScript (Web Audio APIを使用)
- **主な機能**:
  - 音声ファイルのアップロード (ドラッグ&ドロップ対応)
  - 波形の描画と表示
  - 再生/停止制御
  - 切り出し開始/終了位置の設定
  - 指定範囲の音声切り出しとWAVファイルダウンロード
- **UIデザイン**: モダンでグラデーション背景、ガラスモーフィズム風のコンテナ、レスポンシブ対応
- **対応ファイル形式**: audio/* (Web Audio APIでサポートされる音声形式)

## どんな画面がある

### 目的
ユーザーが音声ファイルを簡単に操作し、波形を視覚的に確認しながら編集できるインターフェースを提供する。単一のページでファイル選択から切り出しまでを完結させる。

### 概要
アプリは1つのHTMLページで構成され、以下の要素からなる：
- ヘッダー: タイトル表示
- ファイル入力エリア: ファイル選択またはドラッグ&ドロップ
- コントロールボタン: 再生/停止、切り出し設定
- 波形表示キャンバス: 波形描画と再生位置表示
- スピナー: 処理中表示

### キャプチャ (状態別)
- **初期状態 (ファイル未選択)**: タイトルとファイル入力エリアのみ表示。キャンバスは空。スピナーは非表示。
- **ファイル選択後 (波形表示前)**: ファイル入力後にスピナーが表示され、音声ファイルのデコード中を示す。
- **波形表示後**: キャンバスに波形が描画され、コントロールボタンが有効。再生位置の線が表示可能。
- **再生中**: 波形上に青い再生位置線がリアルタイムで移動。開始/終了位置の線 (緑/赤) が設定されている場合表示。
- **切り出し後**: 切り出したWAVファイルが自動ダウンロード。

### 操作やデータ表示部
- **ファイル入力コンテナ**: ファイル選択またはドラッグ&ドロップ。accept="audio/*" で音声ファイル限定。
- **再生ボタン (▶ 再生)**: 音声再生を開始。
- **停止ボタン (⏸ 停止)**: 音声再生を一時停止。
- **切り出し開始位置設定ボタン**: 現在の再生位置を開始位置として設定。緑の縦線で表示。
- **切り出し終了位置設定ボタン**: 現在の再生位置を終了位置として設定。赤の縦線で表示。
- **切り出しボタン**: 設定された範囲を切り出してWAVファイルダウンロード。
- **波形キャンバス**: 波形描画、クリックで再生位置設定、リアルタイム再生位置表示。
- **スピナー**: ファイル処理中のローディング表示。
- **音声要素 (非表示)**: HTML5 audio要素で実際の音声再生を制御。

### どんなイベントがある
イベントは主にJavaScriptで処理され、DOM操作とWeb Audio APIを活用。

- **DOMContentLoaded (初期表示)**:
  - 処理: ページ読み込み完了時にキャンバスの高解像度設定 (devicePixelRatioを使用)。キャンバスサイズを調整し、コンテキストをスケーリング。

- **ファイル入力変更 (audioFileInput.addEventListener('change'))**:
  - 処理: 選択されたファイルをFileReaderでArrayBufferとして読み込み、AudioContextでデコード。デコード完了後、audioBufferに格納し、drawWaveform関数で波形描画。スピナーを表示/非表示。

- **ドラッグ&ドロップ (fileInputContainer dropイベント)**:
  - 処理: ドロップされたファイルをaudioFileInput.filesに設定し、changeイベントを発火。背景色を一時変更して視覚フィードバック。

- **再生ボタンクリック (playButton.addEventListener('click'))**:
  - 処理: audioElement.play() を呼び出し、音声再生を開始。再生中にstartDrawingLine関数でリアルタイム線描画を開始。

- **停止ボタンクリック (pauseButton.addEventListener('click'))**:
  - 処理: audioElement.pause() を呼び出し、音声再生を停止。stopDrawingLine関数で線描画を停止し、最終位置を表示。

- **切り出し開始位置設定ボタンクリック (setStartButton.addEventListener('click'))**:
  - 処理: 現在のaudioElement.currentTimeを開始位置 (startTime) に設定。アラートで確認表示。drawWaveformWithLine関数で緑の縦線を描画。

- **切り出し終了位置設定ボタンクリック (setEndButton.addEventListener('click'))**:
  - 処理: 現在のaudioElement.currentTimeを終了位置 (endTime) に設定。アラートで確認表示。drawWaveformWithLine関数で赤の縦線を描画。

- **切り出しボタンクリック (trimButton.addEventListener('click'))**:
  - 処理: startTimeとendTimeが設定されている場合、trimAudio関数を呼び出し。設定されていない場合、アラート表示。

- **キャンバスクリック (canvas.addEventListener('click'))**:
  - 処理: クリック位置 (x) から時間を計算: time = (x / width) * duration (widthはキャンバス幅、durationは音声総時間)。audioElement.currentTimeを設定し、drawWaveformWithLineで線を更新。

- **音声再生開始 (audioElement 'play'イベント)**:
  - 処理: startDrawingLine関数でアニメーション開始。requestAnimationFrameでリアルタイム描画。

- **音声停止/一時停止 (audioElement 'pause'/'ended'イベント)**:
  - 処理: stopDrawingLine関数でアニメーション停止。drawWaveformWithLineで最終位置の線を表示。

- **波形描画 (drawWaveform関数)**:
  - 処理: AudioBufferからチャンネルデータを取得。ステップサイズでサンプリングし、波形を線で描画。描画完了後スピナー非表示。

- **波形+線描画 (drawWaveformWithLine関数)**:
  - 処理: drawWaveformと同様に波形描画後、開始/終了/再生位置の縦線を描画。線位置計算: x = (time / duration) * width。テキスト表示 (分:秒形式)。

- **音声切り出し (trimAudio関数)**:
  - 処理: AudioBufferから指定範囲をコピー。サンプルレートとチャンネル数を維持。bufferToWaveでWAV変換し、Blobとしてダウンロードリンク生成。

- **WAV変換 (bufferToWave関数)**:
  - 処理: WAVヘッダー作成 (RIFF, fmt, dataチャンク)。16-bit PCM形式でデータを書き込み。Blob生成。
