PixiJS 7.4.3 / V2
HTTPサーバーで index.html を開く。例: python -m http.server 8000
CDNへの接続が必要。ゲームから character.play('talk') 等で操作可能。
モード: idle wave nod talk smile tilt stop
目・口・髪・手のPNGは矩形切り出しの編集素材であり、独立した透過リグではありません。実行時は元画像の局所メッシュ変形を使用します。まばたき・口パク・笑顔は近似変形で、閉じた目や口内の新規描画はありません。
