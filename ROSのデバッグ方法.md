# ROSのデバッグ方法

- [Configure C/C++ debugging](https://code.visualstudio.com/docs/cpp/launch-json-reference#_additionalsolibsearchpath)
- [Additional symbols](https://code.visualstudio.com/docs/cpp/cpp-debug#_additional-symbols)
## ROSパッケージをデバッグビルドする

```console
$ catkin build --cmake-args -DCMAKE_BUILD_TYPE=Debug
```

これで`gcc`コマンドに`-g`オプションが渡されてデバッグ情報が付与される。

## VSCodeの設定

VSCodeでF5デバッグする場合、実行設定に共有ライブラリの検索パスを設定する必要がある。

```json
{
    "configurations": [
        {
            "additionalSOLibSearchPath": "${workspaceFolder}/catkin_ws/install/lib",
            （省略）
        }
    ]
}
```