
サードパーティJARをローカルリポジトリにインストールする。

例：
mvn install:install-file -Dfile=target/foo.jar -DgroupId=com.foo -DartifactId=foo \
-Dversion=1.0 -Dpackaging=jar -DgeneratePom=true

例えば、該当の例外にて、まず　mongo-java-driver-3.11.2.jar　をダウンロードして、次は下記のようなコマンドを実施すると、
ローカルリポジトリにインストールすることができます。

mvn install:install-file -Dfile=C:\tools\3.11.2\mongo-java-driver-3.11.2.jar -DgroupId=org.mongodb -DartifactId=mongo-java-driver -Dversion=3.11.2 -Dpackaging=jar -DgeneratePom=true

再度

mvn clean install 

を実施すると、例外はなくしました。