# Current status
See public [Trello board](https://trello.com/b/WfXEBUiB/hackfs-pygate).


# References
* Getting started with Filecoin: https://www.youtube.com/watch?v=SePJrCLUM0g  
  * https://gist.github.com/andrewxhill/b0010d555ca4d79d9d1e78e380ad218e#file-index-md
* Powergate docs: https://docs.textile.io/powergate/#powergate-apis
* Python gRPC tutorial: https://grpc.io/docs/languages/python/basics/

# Requirements
## version 0.1.0
* recreate the same commands/steps used in Textile's [Powergate tutorial](https://gist.github.com/andrewxhill/b0010d555ca4d79d9d1e78e380ad218e#file-index-md) using the pygate gRPC client library inside a Python script that prints to CLI:  
`pow help`  
`pow ffs create`  
`pow ffs addrs list`  
`pow ffs addToHot [filename]`  
`pow ffs push --watch [CID]`  
`pow ffs log [CID]`  
`pow ffs info [CID]`  
`pow ffs config default`  
`pow ffs push [CID] -c [custom_cidconfig.json] -o`  
`pow ffs get [CID]`  
* basic [wallet functionality](https://docs.textile.io/powergate/cli/pow_wallet/) is also critical to a minimal viable product so we should include:  
`pow wallet balance`  
`pow wallet new`  
`pow wallet switch`



