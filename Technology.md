Our system works using a private/public key pair for each person and our third party server.

When a user creates a SIM account, their device generates a 1024??? bit RSA private/public key pair.  They then find their contact on the app and exchange public keys.  This is only done once.

### Design options
* When initiating a conversation, the server generates its half of the key and gives it to both parties
* When anything is sent, the sender asks the server to generate a key for that item and gives it to the sender.

Once the app as the server key, the app encrypts the senders item with the server password then the receivers public key.  The item is then send to the other party where they decrypt it with their own private key and the server key.  At no time does your data reside on our systems in a state that we could open or access it.
