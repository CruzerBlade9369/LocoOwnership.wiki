## Main settings
* **Locomotives cost nothing in sandbox**  
Locomotives will not have purchase costs when purchasing in sandbox. Disabled by default.
* **Locomotives cost nothing at all**  
Locomotives will not have purchase costs regardless of gamemode. Overrides cost nothing in sandbox. Disabled by default.
* **Free locomotive requesting**  
Requesting locomotives will not have costs. Disabled by default.
* **Purchasing locomotives does not require demonstrator restoration**  
Bypasses demonstrator restoration requirement to purchase a locomotive type. Does not apply to CCL locomotives. Disabled by default.
* **The funny**  
[[REDACTED](https://discord.com/channels/332511223536943105/560262776673796157/1278018696815837235)]. Disabled by default.
* **Maximum number of owned locomotives**  
Sets the limit of how many locomotives can be owned. Ranges from 1 to 30, 16 by default.
* **Loco requesting price rate per km**  
Sets the rate for locomotive request pricing, per kilometer. Ranges from 1250 to 10000, 2500 by default.
* **Locomotive buy/sell price multiplier**  
Price multiplier/divisor for purchasing with license pricing system and legacy selling system. Ranges from 2 to 100, 2 by default.
* **Use locomotive catalog prices for purchase**  
Uses catalog prices when purchasing a locomotive. Enabled by default.
* **Dynamic resell price**  
Wear and damage affects resell price and allows locos to be sold without being serviced. Enabled by default.

## Debug functions
Debug functions are only accessible when logging is enabled.
* **Validate owned cars**  
~~Triggers owned cars validation and checks if any owned cars have disappeared.~~ Removed as of v1.7.0.
* **Print all owned cars data to console**  
Prints all owned cars data (Car GUID, car ID, initial purchase price) to console.
* **Count trainsets**  
Prints the count of purchased locomotives as sets.
* **Count individual loco units**  
Prints the count of individual loco units, not grouped as sets. This will not include tenders or any C-xxx units.