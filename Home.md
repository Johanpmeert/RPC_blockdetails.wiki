Welcome to the RPC_blockdetails wiki!

This is a first communication test with a full (local) bitcoin node.
You must prepare your node to accept RPC calls.
The program opens a connection, when succesfull asks for a block number (and a transaction nr).
The program will then proceed to give you all the details.

Most of the data is inside the blockchain.
With transaction types "scripthash" and "pubkeyhash" the BTC address is readily available.
With transaction type "pubkey" there is some work to retrieve (and calculate) the BTC address...

At the moment this is using a lot of (far too many) repositories:
wf.bitcoin.javabitcoinrpcclient
wf.bitcoin.krotjson
org.bitcoinj.core
org.bouncycastle.util.encoders

Feel free to try and/or re-use all/part of the code
