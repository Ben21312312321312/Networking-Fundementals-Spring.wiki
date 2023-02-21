IP Addresses is a 32 bit number just a string of 2 1's

typically displayed as four 8-bit numbers with dots in between

computer see's 100000000000000001001010101010011

we interpret as dotted decimal
129.170.18.220

IP Addresses includes both the network ID (zip code) and host ID(street Address)
Net ID is always at the beginning of the address

tricky bit
IP address is always 32 bit
Net ID can be different lengths anywhere from 8-30 bits
Host ID is whatever is left over Subnet Mask defines how many bits are in the Net ID

Binary IP Address
1010100100000000000111111111111111
Dotted Decimal
129.168.13.222
subnet mask
first 24 bits are the network ID
Network ID
129.170.12
host ID is 220

The subnet mask uses 1 and 0 bits o indicate that the bits are used for the network and how many for the host

Organizations a assigned a network address to use on the internet 
aka the zip code

 with /2 as the mask, each 

private ranges not routable n internet
.10.0.8.0/8

reserved ranges
127.0.0.0/8
169.254.0.0/16

