# Definitions
In order to find a solution for this problem under homomorphic encryption, it is essential to define some concepts:
## Client
Client is the party that holds the values and wants a solution the the problem that we have.
## Server
Server is the party that will calculate the solution to the problem. It should not be aware of the values that client has.
## Trusted Third Party
Microsoft SEAL cannot do comparisons under homomorphic encryption. In order to find a solution to most of the algorithms (including the Tug of War problem) we need to be able to do comparisons. In order to achieve that and still hide the values from the server, we have a trusted third party that can decrypt the homomorphic encryption and can do comparisons. In order to both hide the values from the trusted third party and delegate the least work, the server should done the most of the work possible.

# Algorithm
