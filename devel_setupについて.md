# devel/setup.bashとは

```console
$ source devel/setup.bash
```

というコマンドを投入する。

## 直接`devel/setup.sh`を叩いたらダメなのか？

特に問題は無いはずである。

`bash`は`source`や`.`といったコマンドでカレントシェルに反映できる。  
`zsh`は、`emulate`コマンドでカレントシェルに反映するようだ。

こういった、シェルの違いを吸収するだけの意味しか読み取れない。

## BASHのスクリプト例

```bash
#!/usr/bin/env bash
# generated from catkin/cmake/templates/setup.bash.in
CATKIN_SHELL=bash
# source setup.sh from same directory as this file
_CATKIN_SETUP_DIR=$(builtin cd "`dirname "${BASH_SOURCE[0]}"`" > /dev/null && pwd)
. "$_CATKIN_SETUP_DIR/setup.sh"
```

`BASH_SOURCE[0]`は、このスクリプトのパスが格納されている変数である。  
結局、`setup.bash`は`setup.sh`を叩くだけのヘルパーに過ぎない。  

## ZSHのスクリプト例

```zsh
#!/usr/bin/env zsh
# generated from catkin/cmake/templates/setup.zsh.in

CATKIN_SHELL=zsh

# source setup.sh from same directory as this file
_CATKIN_SETUP_DIR=$(builtin cd -q "`dirname "$0"`" > /dev/null && pwd)
emulate -R zsh -c 'source "$_CATKIN_SETUP_DIR/setup.sh"'
```

`bash`と少し実行方法が異なるらしい。
