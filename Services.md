Besides the router itself, there are a few supporting services needed, mainly an RPKI cache server and a BGP Looking Glass. The former keeps an updated cache of RPKI public keys which can be used to verify ROA signatures, while the latter tracks BGP session information to provide a look into the status of BGP and all reachable neighbors. There aren't too many options in this area, but those that exist are relatively easy to use.

# RPKI Cache Server

There are a couple good options for RPKI cache servers. First, Cloudflare's [GoRTR](https://github.com/cloudflare/gortr) is based on Go and is extremely lightweight, supporting large amounts of request, and it's very easy to configure. Another option is NLnet Labs' [Routinator](https://github.com/NLnetLabs/routinator), which is also easy to set up and is written in Rust, making it similarly lightweight and fast.

# BGP Looking Glass

A popular and easy-to-use BGP looking glass is the [Looking Glass](https://github.com/gmazoyer/looking-glass) project. This PHP-based web app uses SSH to log into the router and fetch BGP information. It can be set up in Docker and uses modern technologies like AJAX to remain responsive. Another option is the Python-based [Hyperglass](https://hyperglass.dev/), which has better documentation and is slightly more actively maintained.