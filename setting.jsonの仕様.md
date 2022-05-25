デフォルトのsetting.jsonはおおよそこんな感じです

    {
        "ver":4,
        "end_aviutl":  true,
        "aviutl_path":  "..\\aviutl.exe",
        "dialog_notview":   -1,
        "wait_sec":  2,
        "temp_dir":  ".\\temp\\",
        "temp_zip":  "temp.zip"
    }

**"ver":    4**
- ファイル形式のバージョンです
- ここのverがチェックされます
- 該当しないverのjsonは使わないようにしています

**"end_aviutl":  true**
- 終了時にAviutlを起動する設定です
- trueで起動、falseで起動しない設定になります


**"aviutl_path":  "..\\\\aviutl.exe"**
- "end_aviutl"で起動する際のAviutlのパスを設定します
- 絶対パスでもいけるはずです

**"dialog_notview":   -1**
- 最後に出る「処理が終了しました」ダイアログが出るかの設定
- -1　→ 未設定
- 0 → ダイアログを出す
- 1 → ダイアログを出さない

**"wait_sec":  2**
- "end_aviutl": falseの時、終了時にかかるウエイトの設定です
- 単位は秒です

**"temp_dir":  ".\\\\temp\\\\"**
- テンポラリフォルダのパスです
- このフォルダは自動生成・削除されるためこのパスに該当するフォルダ・ファイルは作成しないでください

**"temp_zip":  "temp.zip"**
- githubからダウンロードした際の保存パスです
- このファイルは自動生成・上書き・削除されるためこのパスに該当するファイルは作成しないでください。

