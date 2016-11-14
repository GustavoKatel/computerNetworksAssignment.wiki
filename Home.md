Welcome to the computerNetworksAssigment wiki!

# Entities

## Coordinator
* Has a known IP address
* Keeps list of active channels and hosting server

## Server
* Keeps list of active channels
* Keeps list of active users in each channel

## Client
* Ask coordinator for list of active channels
* Ask server to join or leave a channel

## Channel
* When empty, it is automatically closed by the server
* Supports only broadcast messages

# Workflows
## Client creates a channel
1. Client asks for coordinator to create a channel
2. Coordinator chooses a random server and opens the channel

## Client connects to channel
1. Client asks coordinator for list of channels (/list)
2. Client asks coordinator to join a channel (/join <channel>)
3. Coordinator answers with IP address and port of server hosting the channel
4. Client automatically connects to channel in server

## Client leaves a channel
1. Client asks server to leave a channel
2. If channel is empty, server destroy channel and notify coordinator

# Messages
