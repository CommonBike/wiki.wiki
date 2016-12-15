# Bike coin ledger

_preliminary version - please help to improve_

People need (or can use) bikeCoins to book and ride a CommonBike.

CommonBike has to have an administration: the bike coin ledger.
It would be great to move this ledger to the blockchain in the (near) future, but for now we use the commonbike (foundation) as a trusted party. So the ledger is on the common.bike server.

We need one table to store the transactions:
* from_userID
* done_by (is the person who is logged in: the from_userID or a admin)
* to_userID
* amount (# bike coins)
* timestamp
* description (optional)

The balance of a user account can always be calculated from the ledger.
It is a zero-sum-game. The sum of all accounts is always zero.
Only funding-contract(s) can be negative. The commonbike foundation account (account 0 ?) is a funding account.

We need a few API calls:
* send_bike_coins (from, to, amount,description). A user can transfer bike_coins from his own account.
* Admin can transfer from any account.
* get_saldo (user)

## Booking transaction
Booking and riding a bike has a price (usually 3 coins for up to 24 hours).
When you book the amount (always 3 coins in the pilot) is transferred from user tot bike provider by creating an extra record in the ledger (a transaction).

## Funding transaction
Foundation transfers coins to user
Administration including the bank account of the foundation will be transparent so people can know foundation has enough money to back the coins. 

--

Latere uitbreidingen:
Pre-autorization: Er kunnen tijdelijk bike-coins gelockt worden op een account bij wijze van borg als je een fiets hebt gehuurd. Dit betreft een tijdelijke lock tot de fiets terug is. Leuke variant is dat je ook voor andere mensen garant kan staan als zij een fiets huren. Dan hoeft niet iedereen borg te betalen, als er maar mensen zijn die je vertrouwen, dan kun je fietsen.


