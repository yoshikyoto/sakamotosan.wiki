CentOS 7 systemdでsakamotosanを動かしたい

# Try

```
[Unit]
Description=sakamotosan

[Service]
ExecStart=/home/yoshiyuki_sakamoto/sakamotosan/node_modules/yarn/bin/yarn run start
Restart=always
Type=simple

[Install]
WantedBy = multi-user.target
```

ExecStartでちゃんと動くことを確認。

```
sudo su -
/home/yoshiyuki_sakamoto/sakamotosan/node_modules/yarn/bin/yarn run start
Yarn requires Node.js 4.0 or higher to be installed.
```

rootにnodeが入ってないからダメなんかな

```
curl -sL https://rpm.nodesource.com/setup_12.x | sudo bash -
sudo yum install nodejs
```

* 参考: https://qiita.com/daskepon/items/16a77868d38f8e585840

これにさらにworkingdirectoryを入れたら動いた