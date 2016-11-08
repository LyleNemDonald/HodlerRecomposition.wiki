#HodlerRecomposition
  
I propose a system that aims to achieve the strongest privacy in Bitcoin to date.  
  
## Abstract

Every so far proposed method that promises anonymity for Bitcoin users is volnurable against Blockchain analysis, they at best can achieve k-anonymity. This is because centralized/decentralized, trusted/trustless Bitcoin mixers all make Bitcoin transactions on the Bitcoin Blockchain, those are recognizable by Blockchain surveillance companies.  
If a centralized Bitcoin mixer is honest, it can provide the strongest privacy for Bitcoin users. Unfortunately there is no way to know if they are indeed honest or not. But again, centralized mixers are also volnurable against Blockchain analysis.  
Here **I propose a system where the mixer is not able to compromise the privacy of its users, the mixer does not hold private keys and the mixing technique is not volnurable to Blockchain analysis.** A disadvantage of this method is the mixer is not completely trustless, rather semi-trustless. It is trustless in a way that it cannot compromise the privacy of its users, but a malicious mixer can still steal money. Altough the system will not be as much of a target of malicious hackers, those who are looking for financial gain like centralized mixers, since this mixer does not hold any money.  

It might also be worth to note, it does work with Bitcoin, without modification of its protocol. Furthermore implementing this system is considerably easier for developers, than other methods, since it does not require much Bitcoin programming that the normal developers are not too familiar with, thus it can be rolled out even within a month by a one-man developer team.  

## Just how strong anonymity is it?  

I suspect this method practically can provide much stronger anonymity, than any of the privacy centric altcoin, since this method borrows the liquidity of Bitcoin and as far as the Blockchain is concerned HodlerRecomposition makes every transaction look like a direct person-to-person transaction.

## Currently possible/ existing alternatives

| |Centralized mixers|TumbleBit|HodlerRecomposition|CoinJoin, CoinShuffle, etc...|CoinSwap|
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

![](https://github.com/LyleNemDonald/HodlerRecomposition/blob/master/1BR.png)

Alice sends bitcoins to the Mixer, the Mixer sends unrelated bitcoins back to Alice, but to an other address of hers.  
  
The first problem we solve is that the transactions of the Mixer is recognizable by Blockchain surveillance companies.

### Don't tuch the Bitcoin network
- [x] Ideally provides a high degree of privacy
- [x] Blockchain analysis does not work on it
- [ ] Mixer cannot deanonymize its users
- [ ] Mixer cannot steal

One idea behind the system is that the **Mixer does not have to touch the Bitcoin network** at all. Why not let the users simply send money directly to each other?  
The reason is because it complicates the user experience and Blockchain analysis did not pose practical threats for centralized mixers in the past, however the Blockchain surveillance industry is rapidly developing. More and more ways to make educated guesses are emerging. I suspect this is the reason why we did not see similar privacy protecting methods created in the past.  
  
First let's fix an amount that can be mixed, let's say 1 Bitcoin.

![](https://github.com/LyleNemDonald/HodlerRecomposition/blob/master/2BR1.png)

1. Mixer gives an other user's address to Alice.
2. Alice sends 1 Bitcoin there.
3. Alice gives her Bitcoin address to the Mixer and waiting for someone else to fund it.  
When Alice's transaction confirmed the Mixer can give her address to another user to fund it.  
  
This is a pure peer-to-peer exchange of bitcoins that cannot be recognized from the outside.  
While it is extremely simple and could have been used almost from the beginning of Bitcoin, instead of the centralized mixers evolved in a way that they are themselves creating transactions. I suspect the reasons are:  
- You have to use fixed amounts and that loweres the user experience.
- Low user experience is not a good enough compromise for resisting a theoretical Blockchain analysis attack (what will soon become a real threat, if not already is.)  
- Resisting a Blockchain analysis attack seems to be a minor threat when the main threat is that the mixer can deanonymizing you.  

Which brings me to the next section.

####But before that, we have a problem

We don't really want to let Alice request many addresses without paying. What if Alice is a malicious actor that wants to deanonymize the mix? She can't really, but she could would be able to at least know all the addresses those are participating in the mix.  
There might be several ways to solve this. I propose a clean and a dirty way.  
##### Clean way  
If Alice gives a public key to the Mixer, instead of her address, then Mixer can create infinite amount of addresses, those are only in control of Alice. So the Mixer can give a new address every time the malicious actor requests one and if the address not have been payed, then the address isn't participating in the mix.  
In theory this is cool, but this would mean Alice would have to have a special Bitcoin wallet for that purpose.  
Writing a Bitcoin wallet is a lot of work for developers, a barrier for adoption of the whole system, because users would have to be convinced to use this wallet, instead of their own. But also making the users use this special wallet would give some starting point for Blockchain surveillance companies of who's using this software, since they might be able to recognize the transactions those are made with this wallet.  

##### Dirty way
How about making asking for Bitcoin addresses expensive? This way the Mixer can make money, too. Asking for a Bitcoin address for a small percentage of the mix would prevent most of the attacks. It adds some extra time to the mix though, since you have to wait for confirmation.  

![](https://github.com/LyleNemDonald/HodlerRecomposition/blob/master/2BR2.png)

1. First pay the fee.  
2. When confirmed get the address.  
3. Continue the initial protocol and pay the address.  

### Protect your privacy from the Mixer
- [x] Ideally provides a high degree of privacy
- [x] Blockchain analysis does not work on it
- [x] Mixer cannot deanonymize its users
- [ ] Mixer cannot steal

Let's put together the final system. Now this is where things gets complicated.  
This whole idea occured to me when I was researching [TumbleBit](https://eprint.iacr.org/2016/575.pdf) and in order to provide privacy against the Mixer we have to understand a part of it. Specifically a part of its puzzle solving protocol.  
In order to completely understand what I will talk about here you might want to review the followings:  

- [TumbleBit for the tumble-curious](https://joinmarket.me/blog/blog/tumblebit-for-the-tumble-curious/) - Blinding part  
- [TumbleBit: An Untrusted Bitcoin-Compatible Anonymous Payment Hub](https://medium.com/@ffwang2/tumblebit-an-untrusted-bitcoin-compatible-anonymous-payment-hub-f0e322a4dce1#.q0kv2e197) - The first illustration, called "Overview of RSA Puzzles"  

Alternatively you can simply believe me that it indeed works this way.

#### The final workflow

1. Alice, A requests a puzzle, z from the Mixer, M
2. A with an other IP, A' requests an address for 0.1 bitcoins from M (totally unrealistic high fee).
3. A' pays the address 1 btc, shows M she payed and gives a z' blinded z puzzle to M, too.
4. M solves z', let's call the solution e' and gives this e' back to A'
5. A unBlinds e', that is e. So A now have the solution to her originally requested z puzzle.  
6. A shows M it solved the puzzle (by sending back e) and sends her bitcoin address to the M and waiting for someone to pay her.  

The main thing to recognize M does not know whose puzzle it solved, it could be even Bob's or Satoshi's. So M has no idea A and A' are actually the same actors.

### Conclusion

The privacy, provided by HodlerRecomposition, if implemented is poised to be the strongest we know today. Its only risk is the Mixer acting maliciously, by tricking the users paying to its own addresses.  
But to put it in context:  
This risk is lower than using a centralized Bitcoin wallet or any Bitcoin exchange, where users tend to park their money for long periods of times.  
I would compare the risk to the risk of using ShapeShift. It enables you to exchange altcoins. You send bitcoin and altcoins come out. Actually the situation is even better, since HodlerRecomposition is not a target of those malicious hackers who are looking for financial gains, because it does not hold any money at any point of time, so there is nothing to steal from it.  
For this reason, ironically it might have even be able to comply with the infamous BitLicense of New York.