デフォルトのcheck.jsonを簡略化したものは以下のとおりです

    {
        "ver":4,
        "plugin":  [
                    {
                        "name":  "patch.aul",
                        "use":  true,
                        "link":  "https://github.com/ePi5131/patch.aul",
                        "tag_name":  null,
                        "update_block":  false,
                        "copy_folder":  "..\\",
                        "copy_file":  "patch.aul"
                    },
                    {
                        "name":  "Plugin_Update_Checker",
                        "use":  true,
                        "link":"https://github.com/masteralice3104/aviutl_Plugin_Update_Checker",
                        "tag_name":  null,
                        "update_block":  false,
                        "copy_folder":  "..\\",
                        "copy_file":  [
                                            ".\\aviutl_Plugin_Update_Checker\\*"
                                        ],
                            "type":"releases"
                    }
                ]
    }
    



**"ver":    4**
- ファイル形式のバージョンです
- ここのverがチェックされます
- 該当しないverのjsonは使わないようにしています

**"plugin":**
- プラグインに関する配列型です
- patch.aulの想定しかしていませんが、他のプラグインでも以下の条件に当てはまれば同様に設定することで自動アップデート可能となります
    - Github
    - release/latestの公開をしている
        - デフォルトはこちらの設定です
        - "type":"tags"を指定した場合に限り、最新のtagsがついたreleaseを見に行くことができます
    - Assetsが以下の条件
        - 一番上のファイルをダウンロードする場合
        - Source codeではない場合
            - ~~プラグインをSource codeで広めようとするな~~
            - zip内のフォルダ名の固定ができないので自動でアップデートできない

**"name":  "patch.aul"**
- 表示名です
- 様々な表示の際に使われます
- 読みやすい名前にするもよし、プロジェクトページからコピペしてくるのもよしです

**"use":   true**
- 使っているというフラグです
- trueでなければ更新のチェックすらされません

**"link":  "https://github.com/masteralice3104/aviutl_Plugin_Update_Checker"**
- 更新を確認するべきプラグインのGithubのURLです
- 最後に"/"、"/tags"、"/releases/latest"などを入れないでください

**"tag_name":  "r20"**
- タグ名です
- 一致するかどうかだけ判別しています
- アップデート後、この項目は自動で書き換えられます

**"update_block":  false**
- アップデートをブロックする際にtrueにしてください
- 不具合が発生した際などにtrueにすると良いです
    - 不具合が直った後falseに戻すのを忘れないようにしましょう

**"copy_folder":  "..\\"**
- スクリプトのインストール先のパスです。
- 必ず最後に"\\"(バックスラッシュ2コ)を入れてください
    - 入れないと大変なことになります
- patch.aulはaviutl.exeと同じパスに置くべきらしいので、このパスになっています
- 普通のプラグインとかは"../plugins/"とかがいいんじゃないでしょうか

**"copy_file":  ["patch.aul"]**
- コピーするべきスクリプトのファイル自体のパスです
- 配列型扱いです
- zipの中身をそのまま"temp_dir"にぶちまけるので、そこからコピーするべきファイルを指定してください
- "copy_folder"で指定された先にコピーされます
- 2つ以上のファイルを指定する際には[]で配列にするのを忘れないでください
    - ファイルが1つだけだと、起動時にカッコを取られる編集をされてしまいます(動作には支障ありません)
- ".\\\\aviutl_Plugin_Update_Checker\\\\*"みたいにするとフォルダごとコピーできます
    - フォルダごとコピーする機能は以前不具合が多発していた(特にver0.5.0)ので自己責任において使用してください

**"type":   "releases"**
- 更新確認の際にどこを見に行くかを指定できます
- 必須ではありません
    - releases  : デフォルト動作、releases/latestを見に行きます
    - tags      : tagsページの一番上に表示されるバージョンを見に行きます

**"format":   "direct"**
- ダウンロードするファイルのフォーマットの指定です
- 必須ではありません
    - (未記載)  : デフォルト動作、zipだと思ってダウンロード後展開します
    - direct    : .aufなどを直接ダウンロードする際に使います
        - 圧縮かけずにダウンロードさせるプラグイン向け
        - このモードではplugin1つあたりファイルは1つのみダウンロードできます
        - "copy_file"の配列の先頭にあるファイル名でtempフォルダ内に保存します
        - tempフォルダ内に保存した後"copy_folder"にコピーする流れは通常と同じです
                  


# 廃止されたもの
**"tags":"https://github.com/masteralice3104/aviutl_Plugin_Update_Checker/tags"**
- json ver 4で廃止されました
- "link"で代替しています

**"releases":  "https://github.com/ePi5131/patch.aul/releases/latest"**
- json ver 4で廃止されました
- "link"で代替しています
