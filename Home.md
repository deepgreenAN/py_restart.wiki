# py_restart
「一時ファイル」とは，イテレーションをカウントして保存するファイルつまり進捗を保存するファイルを意味する．
「保存ファイル」とは，任意のオブジェクトをシリアライズしたものや外部関数によって一時的に保存されるファイルを意味する．
### 関数
#### py_restart.multi_counter()
複数の`CounterClosier`をまとめ，withブロック内で複数の一時ファイルを維持するようなコンテキストマネージャを返す．
- args
    なし    
- return コンテキストマネージャ―

#### py_restart.enable_counter(file_path, use_tempfile=True,each_save=False,save_span=1)
`CounterClosier`オブジェクトを返す．`CounterClosier`をwith文で展開すし，返り値でfor文のイテレーターをラップすることで，エラーによる終了時に進捗状況(一時ファイル・保存ファイル)を保存する.
with文に展開しなくても，`each_save`をTrueにすることで，指定したイテレーション回数ごとに保存することもできる．
- args
    - file_path: pathlib.Path
        保存する一時ファイルのパス
    - use_tempfile: bool
        一時ファイル・保存ファイルを利用するかどうか．つまりこれをTrueにすると，利用しないのと全く同じになる
    - each_save: bool
        指定回数ごとに保存するかどうか．
    - save_span: int
        指定回数ごとに保存する場合の指定回数

- return `CounterClosier`
コンテキストマネージャとして動作し，さらに自身によってイテレータをラップできる．

#### py_restart.simple_counter(file_path, iterable, use_tempfile=True,save_span=1)
for文に添えるジェネレータを直接返す．イテレータをラップすることで，イテレーションの指定回数ごとに一時ファイルを保存する．
- args
    - file_path: pathlib.Path
        保存する一時ファイルのパス
    - iterable: any of itrable
        イテラブルなオブジェクト
    - use_tempfile: bool
        一時ファイル・保存ファイルを利用するかどうか．つまりこれをTrueにすると，利用しないのと全く同じになる
    - save_span: int
        指定回数ごとに保存する場合の指定回数
- return ジェネレータ

### クラス
#### class py_restart.CounterClosier
- property
    - object
        保存する任意のオブジェクト．保存したいオブジェクトが更新した場合は，これに代入することで明示的に変更する．
- save_load_object(obj, obj_path)
保存するオブジェクトを登録し，すでに対応する保存ファイルが存在している場合はそれを読み込み，返り値とする．存在しない場合は引数のオブジェクトをそのまま返り値とする．
    - obj: 任意のオブジェクト
        保存したい任意のオブジェクト
    - obj_path: pathlib.Path
        保存ファイルのパス
- save_load_funcs(save_funcs, load_funcs, func_paths)
保存・ロードに利用する外部関数を登録し，すでに対応する保存ファイルが存在している場合はロードする．
    - save_funcs: list of function
        保存関数のリスト，関数の引数はパスのみである必要がある．
    - load_funcs: list of function
        ロード関数のリスト，関数の引数はパスのみである必要がある．また，関数内部で代入を行う場合はグローバル宣言を起粉う必要があることに注意
    - func_paths: list of pathlib.Path
        関数の引数とするパスのリスト