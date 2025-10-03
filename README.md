\# Assignment 4 — Minimal ERC-20 DApp (Team 06)



\## Team \& Network Details

\- \*\*Team:\*\* 06  

\- \*\*RPC URL:\*\* https://hh-06.didlab.org  

\- \*\*Chain ID:\*\* 31342 (0x7a6e)  

\- \*\*Token Address:\*\* 0x5FbDB2315678afecb367f032d93F642f64180aa3  



---



\## What I Built

I created a small DApp that connects to MetaMask on our DIDLab chain, loads my ERC-20 token, shows my balance, and lets me transfer tokens. It also allows me to add my token to MetaMask directly.  



\### Features I implemented:

\- \*\*Connect Wallet:\*\* MetaMask connection with automatic add/switch to Team 06 network.  

\- \*\*Token Load:\*\* Entered my token address and retrieved token metadata (name, symbol, decimals).  

\- \*\*Balance View:\*\* Displayed my token balance in human units.  

\- \*\*Transfer:\*\* Sent tokens by entering recipient address + amount. Showed tx hash, block number, and gas used.  

\- \*\*Updates:\*\* Balance updated automatically after transfers, with manual Refresh button also available.  

\- \*\*Wallet Integration:\*\* Added my token into MetaMask assets using `wallet\_watchAsset`.  



---



\## What I Got

\- Successfully connected to \*\*DIDLab 06 (0x7a6e)\*\* with my MetaMask wallet.  

\- Loaded my token →  

&nbsp; - \*\*Name:\*\* Team06Token  

&nbsp; - \*\*Symbol:\*\* T06  

&nbsp; - \*\*Decimals:\*\* 18  

\- Checked my balance: \*\*988999.0 T06\*\*.  

\- Made a transfer of \*\*1 token\*\* →  

&nbsp; - Transaction mined successfully  

&nbsp; - Got \*\*Tx Hash, Block Number, and Gas Used (52210)\*\*.  

\- Token was added to MetaMask and displayed in Assets.  



---



\## How to Run

1\. Clone this repo or unzip files.  

2\. Install a simple server (either works):  

&nbsp;  ```bash

&nbsp;  python3 -m http.server 8000

&nbsp;  # OR

&nbsp;  npx http-server -p 8000


## Open in browser:



http://localhost:8000





\## Steps:



Click Connect \& Switch Network → approve in MetaMask.



Paste token address → click Load Token.



Click Refresh to see balance.



To send → enter recipient + amount → Send.



Click Add Token to MetaMask to show it in your wallet.

