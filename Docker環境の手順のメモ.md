
opencv入りのimage落としてくる
```
docker pull moremagic/jupyter:opencv
```
コンテナの名前つけて起動
```
docker run -d -p 8888:8888 --name my_container moremagic/jupyter:opencv
```
起動したコンテナに入る
```
docker exec -it my_container /bin/bash
```
おもむろにインストール（一応Python2と3入ってるので両方でインスコ）
```
pip install --upgrade tensorflow keras sklearn
pip2 install --upgrade tensorflow keras sklearn
```

[Jupyterのアドレス](http://localhost:8888/)

やっぱりホストとファイル共有したいので  
いったんここまでやったコンテナをイメージにして
```
docker commit my_container mycontainer_image
```
共有するパス指定（コンテナの中のJupyterは/rootをカレントにしている）
```
docker run -d -p 8888:8888 -v /Path/to/no_free_lunch:/root --name my_container2 mycontainer_image
```

