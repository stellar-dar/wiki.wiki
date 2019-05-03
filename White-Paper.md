> An introductory paper to the Stellar Assets Registry. Created prior to implementation.

**Contents**

- [Abstract](#abstract)
- [Philosophy](#philosophy)

# Abstract

Since the development of Bitcoin by Satoshi Nakamoto in 2009, decentralized ledger technology has come a long way with the introduction of many decentralized networks using a variety of protocols focused on various use cases. Among the most prominent networks introduced since, is [Stellar](https://github.com/stellar). Stellar uses the [Stellar Consensus Protocol](https://www.stellar.org/developers/guides/concepts/scp.html) to enable anyone to easily tokenize arbitrary assets on a decentralized network. The Stellar public network (a.k.a Pubnet) was launched in 2015. Since the launch of Pubnet, the tokenization use-case has largely been substantiated, with tens of thousands of [assets](https://www.stellar.org/developers/guides/concepts/assets.html) having been issued on the network by a similarly large number of issuers.

With the issuance of such a large number of assets on the Stellar network, assessing the trustworthiness of the ever increasing spectrum of assets has become non-trivial. Traders and investors on the [Stellar Decentralized Exchange](https://www.stellar.org/developers/guides/concepts/exchange.html) (a.k.a SDEX) face an ever more difficult task of sorting through the multitude of assets and assessing them for their trustworthiness so as to avoid the numerous scams that have naturally arisen. As time goes on, distinguishing between honest tokens and scam tokens becomes increasingly more difficult.

The goal of the Stellar Assets Registry is to incentivize parties on the Stellar network to communicate their opinions regarding the trustworthiness of issues democratically, as votes;
Tally and store the votes trustlessly, decentrally and accessibly in real-time, so that they may be displayed to users of the SDEX universally, regardless of interface or platform.
The system uses a Stellar token ("VOTE"). Users purchase and send Votes to one of two wallets associated with issues ("Polls"), one for up-votes, the other for down-votes. Poll addresses are calculated deterministically, based on the address of the underlying issue, so that any user may create them at will.

We hope that this system will allow the ever growing user community on the Stellar network to engage in voting on the ever crowing community of assets on the network. We expect that the growth of these two communities is correlated - thus allowing the voting mechanism to scale with the number of assets in an organic and democratic fashion.

# Philosophy
