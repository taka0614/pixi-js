V5: 全ファイルを同じディレクトリに配置。PixiJS 7.4.3 CDNが必要。
腕マスクを狭め、髪の混入を抑制。肘側の変形を固定し、手振り強度を調整可能。
character.play('wave'); character.setTalking(true); character.setTalking(false);
character.setOptions({blink:true,breath:true,hair:false}); character.stop();
表情は簡易メッシュ変形。隠れた部分の補完なし。大きな動きでは境界が見える可能性あり。
