> An introductory paper to Stellar Decentralized Asset Ranking (SDAR) for the Stellar network. Created prior to implementation.

**Contents**

- [Background](#background)
- [Philosophy](#philosophy)
- [VOTE Tokens](#vote-tokens)
- [Voting Addresses](#voting-addresses)
- [Finding Voting Addresses](#finding-voting-addresses)
- [Calculating The Voting Result](#calculating-the-voting-result)
- [Activating Voting](#activating-voting)
- [Conclusion](#conclusion)

## Background

Since the development of Bitcoin by Satoshi Nakamoto in 2009, decentralized ledger technology has come a long way with the introduction of many decentralized networks using a variety of protocols focused on various use cases. Among the most prominent networks introduced since, is [Stellar](https://github.com/stellar). Stellar uses the [Stellar Consensus Protocol](https://www.stellar.org/developers/guides/concepts/scp.html) to enable anyone to easily tokenize arbitrary assets on a decentralized network. The Stellar public network (Pubnet) was launched in 2015. Since the launch of Pubnet, the tokenization use-case has largely been substantiated, with tens of thousands of [assets](https://www.stellar.org/developers/guides/concepts/assets.html) to date issued on the network by a similarly large number of issuers.

With the issuance of such a large number of assets on the Stellar network, assessing the trustworthiness of the ever increasing spectrum of assets has become non-trivial. Traders and investors on the [Stellar Decentralized Exchange](https://www.stellar.org/developers/guides/concepts/exchange.html) (SDEX) face an ever more difficult task of sorting through the multitude of assets and assessing them for their trustworthiness so as to avoid the numerous scams that have naturally arisen. As time goes on, distinguishing between honest tokens and scam tokens becomes increasingly more difficult.

The goal of the Stellar Decentralized Asset Ranking (SDAR) is to incentivize parties (i.e. entities operating an account on the Stellar network) to communicate their opinions regarding the trustworthiness of assets democratically, as votes,
tally and store the votes trustlessly, decentrally and accessibly in real-time, so that they may be displayed to users of the SDEX universally, regardless of interface or platform.

The hope is that this system will allow the ever growing collection of users on the Stellar network to vote on the individual trustworthiness of the ever growing collection of assets on the network. We expect that the growth of these two collections is correlated - thus allowing the voting mechanism to scale with the number of assets in an organic and democratic fashion.

## Philosophy

The design behind SDAR is intended to optimize the following principles prioritized in order of importance:

1. **Democracy** The SDAR should operate democratically. No party on the Stellar network may have an unpredictable advantage over another due to conditions external to the Stellar network. Rather, the voting on the SDAR should be guided by transparent rules applied systematically to all.

2. **Accuracy** The SDAR should accurately reflect the trustworthiness of assets on the Stellar network. The SDAR should use an economic incentivization mechanism available on the Stellar network to ensure that all parties work together to achieve an accurate trustworthiness ranking for all assets.

3. **Simplicity** The SDAR's mechanisms should be as simple as possible, thus ensuring reliability and predictability in its results. 

4. **Availability** The SDAR should be as simple as possible to interact with and read from. Applications or users seeking to interact with it should be able to do so easily, without having to run a Stellar node of their own or any custom code. Applications or users seeking to read the state of the SDAR, should be able to find it on their favorite block explorer without the need to sum transaction results in series.

## VOTE Tokens

Central to the the SDAR is a new Stellar VOTE token. Each token represents one vote on the SDAR. Parties must use the VOTE token to vote (via a payment or path payment operation) for or against any asset on the Stellar network. 100B VOTE tokens will be created and the issuing account locked. VOTE tokens can be exchanged freely on the SDEX.

## Voting Addresses

Voting Addresses (VAs) are the ballot boxes of the SDAR. Every asset has two sets of associated voting addresses, one set for upvoting and the other set for downvoting. These are called the Associated Up Voting Address (uVAs) and the Down Voting Address (dVAs) respectively. VAs for any assets can be generated on Stellar via a known algorithm (see generation guidelines below). To calculate the total votes for any asset, one must first [find all the uVAs and dVAs](#finding-voting-addresses) and then use these addresses to [calculate the voting result for the asset](#calculating-the-voting-result).

## Finding Voting Addresses

As mentioned above, **Democracy** is the the most important principle of the SDAR. In order to ensure democratic operation of the SDAR, it is critical to ensure that no party on the Stellar network can prevent voting for any asset on the network. In other words, any party on the Stellar network should be able to upvote or downvote any asset at any time. In constructing a voting address generation algorithm, we need to consider the various methods by which parties might attempt to prevent voting, and ensure those methods are eliminated.

The first factor that would prevent voting on an asset is if the voting addresses are not predetermined. If the generation of voting addresses is relegated only to a specific party or parties (e.g. the asset issuer), then that party could prevent other parties from voting by simply failing to generate and broadcast the addresses. Therefore, the algorithm used to generate voting addresses must be public and deterministic. Should any party on the network want to vote on an asset, they must be able to find that asset's associated addresses (i.e. generate them on their own).

An additional concern arises from this public, deterministic constraint - VA hijacking. Put simply, if anyone can create the VAs for any asset, then malicious parties could potentially hijack those addresses by creating them before any other party and locking them before a VOTE trustline can be created. Therefore, any algorithm that is used to generate voting addresses must ensure that the VAs cannot be hijacked.

Finally, parties could potentially be prevented from voting by VA tampering. If any party has control of these VAs, they could potentially, undo any votes sent to these addresses, thus effectively preventing other parties from voting. Therefore, any algorithm used to generate VAs must ensure that no party has control over them.

To meet these concerns we propose the following algorithm for the generation of uVAs (dVAs use the same algorithm, described directly afterward):
1. Concatenate the asset issuing address, asset code and the string `UP`. For example, using an asset issued by `GA5XPPWXL22HFFL5K5CE37CEPUHXYGSP3NNWGM6IK6K4C3EFHZFKSAND` with code `ABCD` produces `GA5XPPWXL22HFFL5K5CE37CEPUHXYGSP3NNWGM6IK6K4C3EFHZFKSANDABCDUP`.
2. Complete the string for 64 characters as follows. In cases where there are not enough characters, repeat the appropriate number of characters at the beginning of the string to complete to 64. In our example, we get `GAGA5XPPWXL22HFFL5K5CE37CEPUHXYGSP3NNWGM6IK6K4C3EFHZFKSANDABCDUP`. In cases where there are too many characters (this is possible because Stellar assets can have codes up to 11 characters in length), remove the appropriate number of characters from the beginning of the string to get to 64. For example, if we use the same issuing address as in our example but with code `ABCDEFGHIJK`, we get `PWXL22HFFL5K5CE37CEPUHXYGSP3NNWGM6IK6K4C3EFHZFKSANDABCDEFGHIJKUP`.
3. Use the resultant 64 bytes obtained from step 2 as the entropy input in [BIP39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki#generating-the-mnemonic) to generate a mnemonic.
4. Using [SEP-0005](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0005.md), the set of addresses that span path `m/44'/148'/0'` to path `m/44'/148'/9007199254740991'` are considered the uVAs for asset `ABCD`.

Finding dVAs is done using the same algorithm as described for finding uVAs, above, except that the string `DOWN` is substituted for the string `UP`. Using our earlier example, we would use the value `GA5XPPWXL22HFFL5K5CE37CEPUHXYGSP3NNWGM6IK6K4C3EFHZFKSANDABCDDOWN` as the entropy input in step 3 above.

## Calculating The Voting Result

Once the set uVAs is known, the following algorithm is followed to tally the total number of upvotes:  
Iterate through the set of uVAs in the following fashion `m/44'/148'/0' m/44'/148'/1' m/44'/148'/2' ...` and sum the balances of VOTE for every address that satisfy the following constraints:
   * The corresponding Stellar account has a VOTE trustline
   * The corresponding Stellar account has a trustline to the asset being voted on
   * The corresponding Stellar account has no signers (other than the master signer)
   * The corresponding Stellar account has master signer's weight set to 0.

Iteration tallies all balances until encountering an account that has an `XLM` balance equal to `0` (i.e. has not been activated). Downvotes are calculated similarly using the set of dVAs found in the previous section. The total voting result is then equal to the total upvotes minus the total downvotes.

**Represented mathematically**:    
The total upvotes and the total downvotes for an asset are respectively defined as:  
![VOTE balance](https://github.com/decentralized-asset-ranking/wiki/blob/master/images/sum_vote_uva.PNG) and
![VOTE balance](https://github.com/decentralized-asset-ranking/wiki/blob/master/images/sum_vote_dva.PNG)

where  
![VOTE balance](https://github.com/decentralized-asset-ranking/wiki/blob/master/images/vote_uva.PNG) and
![VOTE balance](https://github.com/decentralized-asset-ranking/wiki/blob/master/images/vote_dva.PNG)  
are the vote balance of a qualifying uVA and dVA respectively.  

It follows then, that the voting result is equal to:  (this should be u - d)
![VOTE balance](https://github.com/decentralized-asset-ranking/wiki/blob/master/images/sum_vote_net.PNG)

Since any VOTE tokens in a valid voting address are considered votes, the act of sending a VOTE token, via payment or path payment constitutes voting on the SDAR.

## Activating Voting

In order to vote on an asset, a party must determine the voting addresses of the asset using the algorithm above. Of course, we anticipate client applications will pre-calculate these addresses for users in order to support a satisfactory user experience. However, once an asset's VAs have been found, the party may find that one or both of the corresponding Stellar accounts have not become activated yet on the Stellar network. In this case, the party must activate voting prior to casting a vote. If a party casts a vote prior to activating voting, that vote will not be registered until voting for that asset is activated.

The process of activating voting involves submitting a transaction to the Stellar network containing the following operations. In the case where upvoting is desired:
1. Create the uVA account with a balance equal to at least `4 * base reserve`.
2. Add the VOTE trustline to the uVA account.
3. Add the trustline to the uVA account for the asset being voted on.
4. Set the master threshold to zero.

If downvoting is desired, then simply proceed with the above 4 operations using a dVA account instead.

## Conclusion

The Stellar network is challenged by a dearth of reliable information regarding the trustworthiness of assets issued on it. Herein we have presented SDAR, a decentralized, democratic, accurate, simple and highly available system to enable users of the network to vote on the trustworthiness of its assets. The system uses predetermined sets of “ballot boxes” - addresses on the network associated with assets – to which users may send VOTE tokens; the greater the number of tokens sent, the greater the weight of the sentiment in favor or against the respective assets. Using two sets of addresses per asset, as opposed to a single pair of addresses, protects voting and tallying from potential malicious users who might seek to hijack or otherwise tamper with the voting. SDAR is designed to scale well with increased network usage and asset issuance, and improve SDAR’s overall accuracy.