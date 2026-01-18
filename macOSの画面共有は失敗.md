macOSは標準でVNCサーバの機能をもっています。
しかしながら、認証や通信方式に独自の方式を利用していることもあって利用することができません。
エラーとなります。接続時のネゴシエーションのメッセージでは
security type: 30, 33, 35, 36 をサポートしていないとあります。

これらは Apple が RFB（VNC）用に予約した独自認証方式で、公的な仕様書は公開されていません。
そのため一般的な VNC クライアント（TigerVNC, TightVNC, RealVNC Free など）は標準では扱えず、
「No matching security types / サポートされないセキュリティタイプ」エラーになります。

- [RFB Protocol Security for VNC Client Implementation](https://developer.apple.com/forums/thread/654421)

そのあと、このクライアントがサポートする VNCAuth(2) も試してみましたが、
残念ながらmacOS側から通信を切断されてしまい利用できませんでした。
