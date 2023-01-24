## FAQ
### How it works?
The tool makes a query to Elrond main database and retrieves the owners of the collections.
<br/><br/>
### Are the tools working on DevNet/TestNet?
No, the tools are working only on MainNet at the moment.
<br/><br/>
### Is there a limit for results received?
Unlike the 10k limit of Elrond API, we have no limit for the results. This means you can query multiple NFT/SFT collections at the same time.
<br/><br/>
## How to use

### Snapshot NFTs
1. You can insert the **NFT collections identifier**. It can be zero or multiple collections separated by comma.<br/>
(e.g. `ABC-123456, DEF-123456`)<br/>
NFT Collection identifier can be found on MultiversX marketplace, if you click on a NFT you get the collection like in the picture below<br/>
![image](https://user-images.githubusercontent.com/45915201/201471611-f13d4c6a-abe5-4177-a837-b57496bd43f7.png)

2. You can insert the **SFT collections identifier** or **SFT collections ticker**. It can be zero or multiple collections separated by comma.<br/>
(e.g. `QWE-123456, XYZ-123456` - tickers) OR (e.g. `COL-123456-01, COL-123456-02` - identifiers). Do not use (`COL-123456, COL-123456-01`)<br/>
SFT Collection identifier can also be found on MultiversX marketplace, search the SFT collection and click on a picture and copy the Ticker/Identifier. See picture above.

3. **Exclude Addresses** - wallet addresses that you don't want in the snapshot

`Result`: You can choose between multiple layouts and also copy/download the result

***

### Snapshot NFT attributes
1. You can insert the **NFT collections identifier**. It can be only one identifier. <br>
(e.g. `NFT-123456`) <br>

2. **Exclude Addresses** - wallet addresses that you don't want in the snapshot <br>

3. **Collection JSON** <br>
This file needs to be generated on website. You can find more details [here](https://github.com/RemarkableTools/remarkable.tools/wiki/Generate-collection-JSON). <br>

4. After this you can get the owners by clicking `Get Owners` <br>

5. Then a new box will appear where you can insert the attributes with the following conditions: <br>
     - one per line <br>
     - format: attribute=value <br>
![image](https://user-images.githubusercontent.com/45915201/214387027-af8c907b-2c06-4bd9-b3a0-3a0b9aeea693.png)

6. `Filter by traits` to get the trait owners <br>

`Result`: You can choose between multiple layouts and also copy/download the result

***

### Snapshot Token
1. You need to insert the **Token identifier**. It can be only one identifier.<br/>
(e.g. `TOKEN-123456`)<br/>
Token identifiers can be found on [Explorer](https://explorer.elrond.com/tokens). See picture below.<br/>
![image](https://user-images.githubusercontent.com/45915201/201471724-8001ae04-f6c1-4bd8-9814-dc4da4109ab5.png)

2. **Exclude Addresses** - wallet addresses that you don't want in the snapshot

`Result`: You can choose between multiple layouts and also copy/download the result

***

If you need help you can create an issue [here](https://github.com/RemarkableTools/remarkable.tools/issues) or ask for support in [Telegram](https://t.me/RemarkableTools) / [Discord](https://discord.io/RemarkableTools) channels.