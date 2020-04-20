* Disable .ds_store from being written to network shares:

`defaults write com.apple.desktopservices DSDontWriteNetworkStores -bool true`

This holds metadata like folder locations and last sorted in the finder window.