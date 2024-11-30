Welcome to the xing wiki!

[[三次元タイルのtileset.jsonのURLの一覧]]

[[ベクトルタイルのtileset.jsonのURLの一覧]]

↑
```sh
aws s3 ls s3://smartmaps/xing/ --endpoint-url=https://data.source.coop | grep mvt | ruby -ne 'puts "https://data.source.coop/smartmaps/xing/#{$_.split.last}metadata.json"'
```

[[ベクトルタイルを読むサイトの例]]