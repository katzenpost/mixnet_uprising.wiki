
NOTE: Some of these tasks are describe in more detail in this document:
* https://github.com/katzenpost/docs/drafts/priority_tasks.rst:


Goals and tasks for 2019
=========================

1. Write a minimal working client library with C FFI and
CBOR + HTTP over unix_domain_socket
plugin system. Our target audience is
application developers such as: CRDT application developers,
crypto currency wallet developers, encrypted chat messaging application
developers et cetera.
2. Write many features and increase flexibility of client message queues on mixnet Providers. Short term we will have a simple message spool functionality on Providers be split between two different roles; 1. local Providers clients connect directly to using our Noise based mix network "link layer" protocol 2. remote Providers clients only communicate with over the mix network using a Sphinx based mix network routing protocol. Here the longer term
goal is to have these Provider side spools be implemented with replicating CRDTs.
3. Write a demonstration encrypted chat program that uses Signal Double Ratchet (and or OTRv4) over
mix network protocols to prevent leaking metadata.
4. Increase stability and reliability of our software. This means writing lots more code: more unit tests, integration tests, conducting load testing after we write load testing tools and, collecting time series metrics with Prometheus. We should apply these kinds of work to both our mix server and our Directory Authority PKI server.
5. Mix Server un-persistent-Sphinx-keys feature addition to our mix server (via new config option)
6. Upgrade link layer protocol from New Hope Simple to Kyber
7. Key Agility
8. Rustification
  * Sphinx binary compatibility
  * Mix link layer binary compatibility
  * Client library
  * Mix server implementation
9. Misc tasks:
Write more specifications:
* client library
* group messaging design
* forward-secure end-to-end protocol
