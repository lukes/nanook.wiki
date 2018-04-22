This page describes hosting a nano node is through the [Digital Ocean](https://m.do.co/c/255aedd3fb25) $5 per month droplet. 

### (Easy) nanotools

You can follow the simple tutorial on [nanotools](https://nanotools.github.io/easy-nano-node/digitalocean.html) which has one script that also installs a public-facing PHP monitoring page on the node. 

### (Harder) Doing it yourself

If you'd rather not have the PHP monitoring page installed, and feel comfortable with the steps below then do it all yourself:

* Login/sign up to [Digital Ocean](https://m.do.co/c/255aedd3fb25)
* Create a new droplet:
  * For "Choose an image", choose "One-click apps"
  * Choose the "Docker" one-click app
  * Choose the $5/month droplet (the smallest size)
  * Under "Select additional options", check "IPv6"
  * Click "Create"
* SSH to your new node (IP is on your Droplets page)
* Download and start the [Official nano docker image](https://github.com/nanocurrency/raiblocks/wiki/Docker-node):
  * `sudo docker pull nanocurrency/nano`
  * `sudo docker run -d -p 7075:7075/udp -p 7075:7075 -p [::1]:7076:7076 -v ~:/root nanocurrency/nano`

### Install ruby and nanook

Regardless of if you did it the easy or hard way, now `ssh` to your server and install ruby and nanook!

  * `apt-get update`
  * `apt install ruby`
  * `gem install nanook`

Then start a new `irb` session and check your node's progress with nanook:

```ruby
require 'nanook'
nanook = Nanook.new("http://ip6-localhost:7076")

nanook.node.sync_progress
nanook.node.block_count
```
### What happens next?

Your node will start syncing and downloading data from the nano ledger. If your node's like mine, it will probably crash once or twice during this process. You'll know it's stopped because you won't get any response when you query it with nanook. Just start it up again:

    sudo docker run -d -p 7075:7075/udp -p 7075:7075 -p [::1]:7076:7076 -v ~:/root nanocurrency/nano

### Keeping the node up to date

Whenever a new release of the node software is available you should:

Update the docker image:

    docker pull nanocurrency/nano

List the docker container IDs:

    docker ps

Stop the running docker nano node:

    sudo docker stop <container ID>

Start it up again:

    sudo docker run -d -p 7075:7075/udp -p 7075:7075 -p [::1]:7076:7076 -v ~:/root nanocurrency/nano


