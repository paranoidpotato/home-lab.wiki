### Disable .ds_store from being written to network shares:

* `defaults write com.apple.desktopservices DSDontWriteNetworkStores -bool true`

DS_Store holds metadata such as folder locations and 'previously sorted by' in the finder window.