In this category you will have an explanation of basic networking, I **HIGHLY** suggest you read it to know how the internet, routers, media converters and you computer manage networks.  
  
  
## Local Network
![](https://github.com/MissingPotato/BukkitWiki/blob/master/Internal%20Network.jpg?raw=true)
A local network is what your computer is on, the "hardware access point" refers to a "media converter", as it converts your provider's data into readable data, for your TV/Router, it depends what package you have purchased from your ISP, for this tutorial we will refer to the Hardware Access point, as a media Converter ( Where your router gets it's internet from).  

#### IP Addresses
Each device on your network gets a local ip address, these are dynamic and change with time you will have to jump through some hoops and make your local ip static, usually permanently wired devices don't change ip address.
  
#### Public Ip
Your public ip is your network's ip, if you look up on your computer "What is my ip address" it will give you your ip address, then if you take your phone ( connected to the same network via wifi or ethernet ), and look up the public ip address, it's going to be the same. You can imagine that the public ip address is your router's ip address.

#### Ports
The ports route data, you can imagine your address as an airport, and your network as the city the airport is in. Data lands in the router and then the router **routes** the data to the respective port. In our case `25565` is minecraft's default port.  
We will tell the router "the port 25565 refers to this computer" and when someone uses your public ip address they will get routed to your computer, thus connecting to the server.

#### What is my local ip? What about my routers?
1. Open up your terminal using `CTRL + R` then typing `powershell`.  
2. Type `ipconfig`  
3. Look for where you are connected ( Requires a little bit of intuiton ), in my case it's ethernet, in yours it might be wifi.  
    a. A good way to find out what network works, copy the "default gateway" ip address, and paste it in your browser if your router will pop-up, it's the correct address.
#4. Your default-gateway is your router's ip address, copy that somewhere and write it somewhere, usually it is `192.168.0.1`
5. Your ip address is your IPv4 address, in my case `192.168.0.105`
![](https://github.com/MissingPotato/BukkitWiki/blob/master/powershell_ehsTxekHpb.png?raw=true)

#### PortForwarding
Each router has a different interface and it's really too big for me to cover alone, so here's [a link to a portforwarding guide](https://portforward.com/router.htm) select your router's model, it even has default passwords. What you want is:
```
Service/external Port: 25565 ( if it has range it's still 25565-25565 )
Iternal Port: Same as Service Port
IpAddress : Your computer's local ip address
Protocol: TCP or UDP ( if you can only choose one, pick TCP )
Status: Enabled ( ofc )
```


## My public ip changes
Your ISP has something called dynamic ip addresses ( what you have ), and paid static ip addresses, generally static ip addresses are more expensive for this exact reason, but there are services out there that are free that will help you get a static ip address, [no-ip](https://www.noip.com/) is a great service for people that want a quick free domain that will always bind to their server.  
  
  
A more commercial option would be [buying a domain](https://namecheap.com) and buying a host, or you could put a computer on your network that will be a dedicated server, but that would require linux knowledge.
