#### 1.Google doc --> Save as --> odt

![](https://www.evernote.com/shard/s159/sh/976a8296-8bea-4500-a577-42e18bb0c585/d4eb79acaa61bb0e097cad26f737fa4a/res/b1ba351d-2b5f-4dd7-bccd-3b31d00d19ef/skitch.png)

#### 2.In libreoffice, take away the OSM logo, chapter name and all comments. _This makes a clean(er) html for markdown conversion._

For example: 

![](https://www.evernote.com/shard/s159/sh/14f7aa94-1206-4d6a-a6f1-c5adfe1d40a3/d0e7477ad8e6d29962598c7a5c365dcd/res/fe1b175f-37fe-4e28-bd24-d2a7a6fbfc94/skitch.png)

#### 3.In libreoffice, save the odt as html(writer). 

![](https://www.evernote.com/shard/s159/sh/faca59bd-3508-480b-8b9b-f92235812a78/13d5edd9facd2a5145591866c79feb11/res/0b764fca-5c6e-4e41-93ca-8232f6eacda8/skitch.png)

This will produce 1) YOURFILE.html and 2) all the pictures in png:

![](https://www.evernote.com/shard/s159/sh/12e24f27-5395-4781-9d75-643a08ee7d73/16a6587f37a7a84e722e4b8e81f07cd4/res/35ddfeb5-4d1f-4613-865d-9d0d832a220d/skitch.png)

#### 4.Run pandoc in commandline `pandoc -f html -t markdown YOURFILE.html -o YOURFILE.md` This will produce a markdown file in the same directory.

#### 5.Clean up according to the [MD post guidelines]() and [image naming conventions]().
