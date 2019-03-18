
NOTE: Some of these tasks are describe in more detail in this document:
* https://github.com/katzenpost/docs/drafts/priority_tasks.rst:


Goals and tasks for 2019
=========================

0. Finish implementing our CBOR HTTP Mix Server Plugin System.
1. Write simple client library without reliability. C FFI and CBOR + HTTP over unix_domain_socket plugin system.
2. Write a demonstration encrypted chat program that uses Signal Double Ratchet (and or OTRv4) over
mix network protocols to prevent leaking metadata.
3. Write more unit tests and integration tests for: client, mix server and, authority server.
4. Make mix server optional golang build tags for building with Prometheus time-series statistics aggregator module for gather internal mix statistics.
5. Write load testing client and perform load tests.
6. Mix Server un-persistent-Sphinx-keys feature addition to our mix server (via new config option)
8. Research mixnet client design and implementation: write specification documents.
9. Research mixnet CRDTs.
10 Research mixnet DHTs.
11. Upgrade link layer protocol from New Hope Simple to Kyber
12. Key Agility
13. Rustification
  * Sphinx binary compatibility
  * Mix link layer binary compatibility
  * Client library
  * Mix server implementation
14. Misc tasks:
Write more specifications:
* client library
* group messaging design
* forward-secure end-to-end protocol
