## Local Env Setup

##### check python version

| Lib    | Version |
|--------|---------|
| MySql  | 5.7     |
| Python | 2.7.9   |
| Django | 1.10.*  |


```
$ python -V
```

If python version is more than 3 or less than 2.7.9, install 2.7.9 or higher.

##### Install and Initialize the Google Cloud Platform SDK

- https://cloud.google.com/sdk/
  - Project select `zaptvtest`
  - Default Compute Engine zone select `asia-northeast1`

If you want to use cloud storage or datastore from the local

```
gcloud auth application-default login
```

##### Setup the Mysql and Databases

```
mysql -u root
CREATE USER 'zaptv'@'127.0.0.1';
GRANT ALL PRIVILEGES ON *.* TO 'zaptv'@'127.0.0.1' WITH GRANT OPTION;
FLUSH PRIVILEGES;
//logout
mysql -u zaptv
CREATE DATABASE zaptv CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

##### Install the virtualenv

```
sudo pip install virtualenv
```

##### Run the app on your local computer
[参照](#pip-installでエラーが出た場合macosの場合)
```
cd zaptv
virtualenv env
source env/bin/activate
pip install -r requirements.txt   # ここでエラーが出た場合[参照](#pip-installでエラーが出た場合(macOSの場合))
python manage.py migrate
python manage.py runserver
```
pip-installでエラーが出た場合[参照](#pip-installでエラーが出た場合macosの場合)

For ssl

```
python manage.py runsslserver 127.0.0.1:9999
```

GCP on local

```
Cltr + C to get OUT of (env) virtual
dev_appserver.py app.yaml --port=9999
```

All done: [http://localhost:8000](http://localhost:8000)


If `pip install` fails, do the following command.

```
$ xcode-select --install
```

## Add library

If you want to add more libraries, add it to `requirements-vendor.txt`.

However, if you use it only in the local environment, add it to `requirements.txt`.
## Deploy

Automatic deploy and migrate with [wercker](http://www.wercker.com/)

### For dev

```
git push origin release
```
- root: [https://dev.agaru.tv/](https://dev.agaru.tv)
- api: [https://dev-api.uranaitv.jp/](https://dev-api.uranaitv.jp/)
- playlist: [https://video-dot-zaptvtest.appspot.com/](https://video-dot-zaptvtest.appspot.com/)
- live: [https://live-dot-zaptvtest.appspot.com/](https://live-dot-zaptvtest.appspot.com/)
- linear: [https://linear-dot-zaptvtest.appspot.com/](https://linear-dot-zaptvtest.appspot.com/)
- Django Admin: [https://admin-dot-zaptvtest.appspot.com/admin/](https://admin-dot-zaptvtest.appspot.com/admin/)

### For production

```
git push origin master
```

## pip installでエラーが出た場合(macOSの場合)

macOS(ver 10.14.*)を使用している場合、デフォルトでインストールされているpythonだとインストールに失敗する場合がある。
pyenvをbrewでインストールしてpythonの2.7系をインストールすると解決した。

```
git clone git://github.com/yyuu/pyenv.git ~/.pyenv
brew install pyenv
```

パスを通すため~./bash_profileに記述
```
export PYENV_ROOT="$HOME/.pyenv"'
export PATH="$PYENV_ROOT/bin:$PATH"'
eval "$(pyenv init -)"'
```

設定の適用
```
source ~/.bash_profile
```

```
pyenv install 2.7.11  # build faildになった場合[参照](#build-faildになった場合)
pyenv global 2.7.11

python --version
```

pythonのバージョンが2.7.11になっていればOK

### build faildになった場合

SDK headerをインストールするとうまくいった

[参考資料](https://github.com/pyenv/pyenv/wiki/Common-build-problems#prerequisites)

```
sudo installer -pkg /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg -target /
```