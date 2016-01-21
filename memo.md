### install to ec2
```
$ sudo yum -y install git
```

### develop ブランチの開発運用の際、謝って、masterにmergeしてしまい、かつrevertブランチをmasterにプッシュした場合の対処方
この場合、develop ブランチが```Can’t automatically merge```
となるので、<br>
このミスマッチを解消するために、<br>
* developブランチを元に、復旧用のbranchを作成
* 復旧用のbranchにmasterブランチをマージ
* 復旧用のbranchをコミット
* 復旧用のbranchのソースを最新のdevelopブランチのソースで上書き
* 復旧用のbranchをコミット
