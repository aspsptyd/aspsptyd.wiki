## Global Setup Git in Bash / Terminal
Pertama lakukan proses konfigurasi dengan command dibawah ini
```shell
$ git config --global user.email "devadiroot@gmail.com"
```
Setelah command diatas, kemudian lanjut ke command dibawah ini, pastikam email dan username akun github / gitlab atau sejenisnya sesuai untuk di setup global di komputer kita
```shell
$ git config --global user.name "aspsptyd"
```
Untuk melihat hasil konfigurasi dapat dilakukan dengan command dibawah ini
```shell
$ git config --list
diff.astextplain.textconv=astextplain
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
filter.lfs.process=git-lfs filter-process
filter.lfs.required=true
http.sslbackend=openssl
http.sslcainfo=C:/Program Files/Git/mingw64/ssl/certs/ca-bundle.crt
core.autocrlf=true
core.fscache=true
core.symlinks=false
pull.rebase=false
credential.helper=manager
credential.https://dev.azure.com.usehttppath=true
init.defaultbranch=master
user.email=devadiroot@gmail.com
user.name=aspsptyd
```
Dan berikut hasil screen shot dari proses diatas

![image](https://user-images.githubusercontent.com/98740335/209973624-d77d7011-79c9-4649-88d2-1a873f3526fa.png)
