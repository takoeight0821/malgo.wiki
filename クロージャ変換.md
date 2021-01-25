**OUTDATED**

クロージャ変換に至るまでの処理により、中間表現は次のような性質を持つ:

- 同名の変数が2回以上宣言されていない
- 変数に型情報が付加されている
- 入れ子になった関数定義を持たない

`Language.Malgo.MiddleEnd.Closure.trans`は中間表現`Expr (ID MType)`を関数宣言の列`Program (ID MType)`に変換する。

クロージャ変換の処理は`ReaderT Env (StateT (Program (ID MType)))`として構築される。
`Env`は、クロージャ変換により型や名前が変わった変数の情報`varmap`と、
クロージャを経由せず直に呼び出せることが分かっている関数の集合`knowns`を保持する。

変換処理は主に関数`transExpr`で実行される。

`Apply f args`の変換処理は`f`が`knowns`に含まれるかどうかで分岐する。
含まれる場合、`f`および`args`を`varmap`に従って置き換える。
含まれない場合、`f`を対応するクロージャが代入された変数`f'`に置き換える（これも`varmap`に従って行われる）。
`f'`から関数本体`fn`と環境`env`を取り出すコードを挿入し、`Apply fn (env : args')`を返す。
ここで`args'`は`args`を`varmap`に従って置き換えたものである。

