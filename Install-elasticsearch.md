```
brew install elasticsearch

echo 'discovery.zen.ping.multicast.enabled: false' >> $(brew --prefix)/etc/elasticsearch/elasticsearch.yml

brew services start elasticsearch
```