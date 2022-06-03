# Definitions
In order to find a solution for this problem under homomorphic encryption, it is essential to define some concepts:
## Client
Client is the party that holds the values and wants a solution the the problem that we have.
## Server
Server is the party that will calculate the solution to the problem. It should not be aware of the values that client has.
## Trusted Third Party
Microsoft SEAL cannot do comparisons under homomorphic encryption. In order to find a solution to most of the algorithms (including the Tug of War problem) we need to be able to do comparisons. In order to achieve that and still hide the values from the server, we have a trusted third party that can decrypt the homomorphic encryption and can do comparisons. In order to both hide the values from the trusted third party and delegate the least work, the server should done the most of the work possible.

# Algorithm
Algorithm under homomorphic encryption works with the steps below:

1. Client encrypts values and sends them to server.
2. Server chooses one subset division and calculates its sum.
3. Server calculates total sum and halves it.
4. Server calculates the difference.
5. Server sends the calculated difference and subset index to trusted third party.
6. Trusted third party decrypts the value and takes absolute value.
7. Trusted third party compares it with previous result and updates the result and index with minimum value.
8. Process continues until all subsets are considered.
9. Finally trusted third party sends back the index and server/client can regenerate subset with it.

The code itself does not clearly differentiate between client, server and trusted third party and they are considered more like a concept.