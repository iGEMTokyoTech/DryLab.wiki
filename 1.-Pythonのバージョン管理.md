Pythonは様々なversionがあり、2系(version 2.x.x)と3系(version 3.x.x)があります。

2系のサポートは2020年に終了するとアナウンスされているので、今回は3.5.xで統一していきましょう。

まずターミナルorコマンドプロンプトにて

`python --version`で現在のversionを確認してください。

これで3.x.xが表示されれば大丈夫です。

これで2.xxと表示される人は3.x.xを単純にそのままインストールすればいいのかと思いきやそういうわけでもではありません。

何も表示されなかった、もしくは2系だった人は以下を読んで下さい。

[リンク](https://qiita.com/1000ch/items/93841f76ea52551b6a97)

を参考に、リンク先のコマンド
```
pyenv install 3.4.3
pyenv install 2.7.9
pyenv rehash
pyenv global 3.4.3
```
を
```
pyenv install 3.5.2
pyenv rehash
pyenv global 3.5.2
```
に変更すれば大丈夫です。3.5.0とか3.5.1でも3.5.xであればOK.

基本的にpyenvでのversion管理をおすすめします。

最新のものをインストールしても良いですが、安定性が確立されていないため若干だけ古いのをインストールすることをおすすめします。
最後に

`python --version`

で再度確認を忘れずに。