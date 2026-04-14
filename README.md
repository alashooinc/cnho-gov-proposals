# cnho-gov-proposals

Proposal records for CNHO Stables governance.

 ./cnho_stables tx gov submit-proposal proposal.json --from alice --chain-id cnho_stables  --gas auto --fees 1000stake -y --home=. --keyring-backend test --broadcast-mode block

 ./cnho_stables tx gov submit-proposal proposal.json --from alice --chain-id cnho_stables --gas auto --fees 1000stake -y --home=. --keyring-backend test


 ./cnho_stables tx gov vote 1 yes  --from alice --chain-id cnho_stables --fees 1000stake -y --home=. --keyring-backend test


 ./cnho_stables q gov votes 1 --home=.   

 ./cnho_stables q gov proposals --home=.   


 ./cnho_stables q gov params --home=.

