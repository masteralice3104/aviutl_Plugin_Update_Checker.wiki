# check.json記載例

check.jsonをどのように記載するかの参考例にしてください。


導入難易度 | プラグイン名 | 設定例 | 詳細 | 注意
-- | -- | -- | -- | --
簡単 | patch.aul | {<br>      "name":"patch.aul",<br>      "use":true,<br>      "link":"https://github.com/ePi5131/patch.aul",<br>      "tag_name":"r25",<br>      "update_block":false,<br>      "copy_folder":"..\\\\",<br>      "copy_file":"patch.aul"      <br>} | デフォルト設定<br>     ver a0.0.10a | 将来patch.aul以外のファイルが増えた場合、その変更に対応できない設定になります
簡単 | PluginUpdateChecker | {<br>      "name":"Plugin_Update_Checker",<br>      "use":true,<br>      "link":"https://github.com/masteralice3104/aviutl_Plugin_Update_Checker",<br>      "tag_name":"a0.0.10a",<br>      "update_block":false,<br>      "copy_folder":"..\\\\",<br>      "copy_file":[      ".\\\\aviutl_Plugin_Update_Checker\\\\\*"      ],<br>      "type":"releases"      <br>} | デフォルト設定<br>     ver a0.0.10a | これが動かないと自動でアップデートされ# check.json記載例

check.jsonをどのように記載するかの参考例にしてください。


導入難易度 | プラグイン名 | 設定例 | 詳細 | 注意
-- | -- | -- | -- | --
簡単 | patch.aul | {<br>      "name":"patch.aul",<br>      "use":true,<br>      "link":"https://github.com/ePi5131/patch.aul",<br>      "tag_name":"r25",<br>      "update_block":false,<br>      "copy_folder":"..\\\\",<br>      "copy_file":"patch.aul"      <br>} | デフォルト設定<br>     ver a0.0.10a | 将来patch.aul以外のファイルが増えた場合、その変更に対応できない設定になります
簡単 | PluginUpdateChecker | {<br>      "name":"Plugin_Update_Checker",<br>      "use":true,<br>      "link":"https://github.com/masteralice3104/aviutl_Plugin_Update_Checker",<br>      "tag_name":"a0.0.10a",<br>      "update_block":false,<br>      "copy_folder":"..\\\\",<br>      "copy_file":[      ".\\\\aviutl_Plugin_Update_Checker\\\\\*"      ],<br>      "type":"releases"      <br>} | デフォルト設定<br>     ver a0.0.10a | これが動かないと自動でアップデートされません     "type":"tags"にするとpre-releases版がダウンロードできます
簡単 | x264guiEx | {<br>      "name":"x264guiEx",<br>      "use":true,<br>      "link":"https://github.com/rigaya/x264guiEx",<br>      "tag_name":"3.07",<br>      "update_block":false,<br>      "copy_folder":"..\\\\",<br>      "copy_file":[      ".\\\\plugins\\\\\*",<br>      ".\\\\exe_files\\\\\*"      ],<br>      "type":"tags"      <br>} | ver a0.0.10a |  
簡単 | 拡張編集RAMプレビュー | {<br>      "name":"拡張編集RAMプレビュー",<br>      "use":true,<br>      "link":"https://github.com/oov/aviutl_rampreview",<br>      "tag_name":"v0.3rc7",<br>      "update_block":false,<br>      "copy_folder":"..\\\\",<br>      "copy_file":[      ".\\\\ZRamPreview.exe",<br>      ".\\\\ZRamPreview.auo",<br>      ".\\\\ZRamPreview.auf",<br>      ".\\\\script\\\\\*"      ],<br>      "type":"tags"      <br>} | ver a0.0.10a | ”type":"tags"ではないとダウンロード自体ができません
注意 | L-SMASH-Works(lwinput) | {<br>      "name":"L-SMASH-Works-Auto-Builds",<br>      "use":true,<br>      "link":"https://github.com/Mr-Ojii/L-SMASH-Works-Auto-Builds",<br>      "tag_name":"build-2022-05-24-02-18-39",<br>      "update_block":false,<br>      "copy_folder":"..\\\\plugins\\\\",<br>      "copy_file":[      ".\\\\lwcolor.auc",<br>      ".\\\\lwdumper.auf",<br>      ".\\\\lwinput.aui",<br>      ".\\\\lwmuxer.auf"      ],<br>      "type":"tags"      <br>} | ver a0.0.10a | L-SMASH-Works_rev1069_HolyWu_l-smash_AviUtl.zipがダウンロードされます
難 | InputPipePlugin | {<br>      "name":"InputPipePlugin",<br>      "use":true,<br>      "link":"https://github.com/amate/InputPipePlugin",<br>      "tag_name":"v1.8",<br>      "update_block":false,<br>      "copy_folder":"..\\\\",<br>      "copy_file":[      ".\\\\InputPipePlugin\\\\\*"      ],<br>      "type":"tags"   <br>} | ver a0.0.10a | **特別な操作が必要です**<br>     シンボリックリンクを作成する必要があります<br>     <br>     aviutl.exeがあるフォルダを"C:¥Aviutl¥"として、<br>     mklink /D "C:¥Aviutl¥InputPipePlugin¥"   "C:¥Aviutl¥plugins"<br>     のようにしてシンボリックリンクを作成してください
||||||
||||||

※追記していただける方へ


ません     "type":"tags"にするとpre-releases版がダウンロードできます
簡単 | x264guiEx | {<br>      "name":"x264guiEx",<br>      "use":true,<br>      "link":"https://github.com/rigaya/x264guiEx",<br>      "tag_name":"3.07",<br>      "update_block":false,<br>      "copy_folder":"..\\\\",<br>      "copy_file":[      ".\\\\plugins\\\\\*",<br>      ".\\\\exe_files\\\\\*"      ],<br>      "type":"tags"      <br>} | ver a0.0.10a |  
簡単 | 拡張編集RAMプレビュー | {<br>      "name":"拡張編集RAMプレビュー",<br>      "use":true,<br>      "link":"https://github.com/oov/aviutl_rampreview",<br>      "tag_name":"v0.3rc7",<br>      "update_block":false,<br>      "copy_folder":"..\\\\",<br>      "copy_file":[      ".\\\\ZRamPreview.exe",<br>      ".\\\\ZRamPreview.auo",<br>      ".\\\\ZRamPreview.auf",<br>      ".\\\\script\\\\\*"      ],<br>      "type":"tags"      <br>} | ver a0.0.10a | ”type":"tags"ではないとダウンロード自体ができません
注意 | L-SMASH-Works(lwinput) | {<br>      "name":"L-SMASH-Works-Auto-Builds",<br>      "use":true,<br>      "link":"https://github.com/Mr-Ojii/L-SMASH-Works-Auto-Builds",<br>      "tag_name":"build-2022-05-24-02-18-39",<br>      "update_block":false,<br>      "copy_folder":"..\\\\plugins\\\\",<br>      "copy_file":[      ".\\\\lwcolor.auc",<br>      ".\\\\lwdumper.auf",<br>      ".\\\\lwinput.aui",<br>      ".\\\\lwmuxer.auf"      ],<br>      "type":"tags"      <br>} | ver a0.0.10a | L-SMASH-Works_rev1069_HolyWu_l-smash_AviUtl.zipがダウンロードされます
難 | InputPipePlugin | {<br>      "name":"InputPipePlugin",<br>      "use":true,<br>      "link":"https://github.com/amate/InputPipePlugin",<br>      "tag_name":"v1.8",<br>      "update_block":false,<br>      "copy_folder":"..\\\\",<br>      "copy_file":[      ".\\\\InputPipePlugin\\\\\*"      ],<br>      "type":"tags"   <br>} | ver a0.0.10a | **特別な操作が必要です**<br>     シンボリックリンクを作成する必要があります<br>     <br>     aviutl.exeがあるフォルダを"C:¥Aviutl¥"として、<br>     mklink /D "C:¥Aviutl¥InputPipePlugin¥"   "C:¥Aviutl¥plugins"<br>     のようにしてシンボリックリンクを作成してください
||||||
||||||

※追記していただける方へ
必ずソフトウェアのバージョンもしくはjsonverを記載してください。設定項目が変わり適用できない場合があります。

