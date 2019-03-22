### Tools
- Go to Chrome inspector and the Network tab and play with the throttling settings (next to the Offline button)
- You can also right-click a request and block the request URL and then if it times out a retry of the request will fail
- Chrome offline switcher to just shut the page offline in the middle of uploading https://chrome.google.com/webstore/detail/offline-switcher/klpkdojcmgnmoikmlacpnjkmjlfhgeje
- Install Apple's Network Link Conditioner for system-wide settings (https://stackoverflow.com/questions/9659382/installing-apples-network-link-conditioner-tool) Requires Apple ID (but just a free account). Available options are bandwidth speed, packets dropped, response delay, and DNS delay for downlink/uplink.
- Or just turn your wifi on and off.
- Remember that just cutting off the internet will mean your browser will be cut off from S3 but still hit your localhost.