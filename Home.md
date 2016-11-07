#Blockchain Recomposition
  
I propose a system to achieve the strongest privacy in Bitcoin to date.  
  
## Abstract

Every so far proposed method that promises anonymity for Bitcoin users is volnurable against Blockchain analysis, they at best can achieve k-anonymity. This is because centralized/decentralized, trusted/trustless Bitcoin mixers all made Bitcoin transactions on the Bitcoin Blockchain, those are recognizable by Blockchain surveillance companies.  
If a centralized Bitcoin mixers is honest, it can provide the strongest privacy for Bitcoin users. Unfortunately there is no way to know if they are indeed honest or not. But again, centralized mixers are also volnurable against Blockchain analysis.  
Here **I propose a system where the mixer is not able to compromise the privacy of its users, the mixer does not hold private keys and the mixing technique is not volnurable to Blockchain analysis.** A disadvantage of this method is the mixer is not completely trustless, rather semi-trustless. It is trustless in a way that it cannot compromise the privacy of its users, but a malicious mixer can still steal money, while these losses can be minimized. The system will not be a target of malicious hackers, those who are looking for financial gain, since the mixer does not hold funds.  

It might also be worth to note, it does work with Bitcoin, without modification of its protocol. Furthermore implementing this system is considerably easier for developers, than other methods, since it does not requires much Bitcoin programming that the normal developers are not too familiar with, thus it can be rolled out even within a month by a one-man developer team.

## Currently possible/ existing alternatives

| |Centralized mixers|TumbleBit|BlockchainRecomposition|CoinJoin, CoinShuffle, etc...|CoinSwap|
|---|---|---|---|---|---|
|Mixer cannot deanonymize its users| |[x]|[x]|[x]| |
|Mixer cannot steal| |[x]| |[x]|[x]|
|Ideally provides a high degree of privacy|[x]|[x]|[x]| |[x]|
|Blockchain analysis does not work on it| | |[x]| | |

## Design

### Centalized mixers
- [x] Ideally provides a high degree of privacy
- [ ] Blockchain analysis does not work on it
- [ ] Mixer cannot deanonymize its users
- [ ] Mixer cannot steal

Alice sends bitcoins to the Mixer, the Mixer sends unrelated bitcoins back to Alice, but to an other address of hers.  
  
The first problem we solve is that the transactions of the Mixer is recognizable by Blockchain surveillance companies.

### Don't tuch the Bitcoin network
- [x] Ideally provides a high degree of privacy
- [x] Blockchain analysis does not work on it
- [ ] Mixer cannot deanonymize its users
- [ ] Mixer cannot steal

One idea behind the system is that the **Mixer does not have to touch the Bitcoin network** at all. Why not let the users simply send money directly to each other?  
For that we have to have a fix amount that can be mixed, let's say 1 Bitcoin.

1. Mixer gives an other user's address to Alice.
2. If Alice sent 0.1 Bitcoins