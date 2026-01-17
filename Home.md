Welcome to the vnc-client wiki!

Java実装のVNCクライアントを手元でビルドして動かしてみます。
Fork元が、JavaFXで実装されているのですが、内部に swing実装も含まれるようなので、それで動作するように調整してみます。
Java9以後は JavaFXがJDKに含まれなくなったので、JNIの関係でJAR配布で動かなくなったなのです。
（SWTと同様、プラットフォーム固有のDLLの配布も必要になった。）

