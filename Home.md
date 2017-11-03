Goal:   
Get to know the main goal of IPFS. What are the intentions of the developers?

Why?  
Protocol for storing and sharing files
Connect all the computing devices with the same system of files Distributed content delivery saves bandwidth and prevent DDoS attacks (HTTP struggles).  
IPFS has no single point of failure, and nodes do not need to trust each other, except for every node they are connected to.   
Files are identified by their hashes, so it's caching-friendly.

What?  

How?  

Further notes/credits:   
Wikipedia: https://en.wikipedia.org/wiki/InterPlanetary_File_System

Brainstorming:
Differences between BitTorrent and IPFS  (Credits: https://github.com/ipfs/notes/issues/208)  
The main distinction I'm aware of is the fact that BitTorrent relies on torrent files, each of which contains a content-addressed manifest of the blocks that make up particular content. This has some ramifications:

forces you to choose what is in each torrent file -- ie. do you create one huge torrent file for all of your datasets or do you make a torrent file per-dataset?
forces you to track the torrent files themselves with some other tool/system
requires you to create metadata about the torrent files
does not natively provide a way to identify torrent files themselves using cryptographic hashes
does not handle versioning of content
By contrast, IPFS lets you build a DAG of arbitrary size and structure.

Some advantages that occur to me:

You can track both the content and the metadata in the IPFS DAG
You can add multiple versions of a dataset to IPFS. Each version gets a unique hash and IPFS does its best to avoid storing duplicate blocks
You have complete control over which blocks are stored on which IPFS node -- this has huge advantages for distributing storage/backup (see ipfs-cluster)  

The key distinguishing factor in my mind is the fact that IPFS allows you to use any hash, of any content or any subset of content, as an identifier. You can use that hash to ask the network who has that exact content. This makes the system much more flexible than bittorrent, because you can precisely identify exactly the content you are providing or requesting, regardless of whether it's a huge set of files, a single file, a part of a file, or a single entry from some dataset. Contrast this with bittorrent's reliance on torrent files, which bundle data together according to however that torrent file was originally structured by its creator.

As far as I can tell, bittorrent v2 does not decrease this reliance on torrent files.
