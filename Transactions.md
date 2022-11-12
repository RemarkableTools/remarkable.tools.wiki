## FAQ
### How it works?
The tool makes a query to Elrond API and retrieves the transactions based on the filters you choose.
<br/><br/>
### Are the tools working on DevNet/TestNet?
No, the tools are working only on MainNet at the moment.
<br/><br/>
### Is there a limit for results received?
Yes, the limit is 10k results. If you need more you need to set the `From` and `To` parameters and run the tool multiple times.
<br/><br/>
## How to use

### Transactions filter
1. `From` parameter - get all transactions from that DateTime
2. `To` parameter - get all transactions until that DateTime
3. `Sender` parameter - sender bech32 address
4. `Receiver` parameter - receiver bech32 address
5. `Token` parameter - only one collection/nft/sft/token/metaEsdt identifier (e.g. `WEGLD-bd4d79` or `LKMEX-adcdef-123456` or `NEONCYBERS-1442a8` or `NEONCYBERS-1442a8-01`) Read [here](https://github.com/RemarkableTools/remarkable.tools/wiki/Snapshot#snapshot-nfts) how to find the identifiers.
6. `Status` parameter - status of the transactions
7. `Order` parameter - order newest/oldest (most recent first/least recent first)
8. `Function` parameter - function called inside the transaction (e.g. `ClaimRewards`)

`Result`: You get up to 10k transactions and you can copy hash or download the results

***

If you need help you can create an issue [here](https://github.com/RemarkableTools/remarkable.tools/issues) or ask for support in [Telegram](https://t.me/RemarkableTools) / [Discord](https://discord.io/RemarkableTools) channels.