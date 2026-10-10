# FAQ

### Can I buy CCL locos?
You can buy any CCL locos provided they're configured correctly. Contact the respective mod creator if you find any issues with ownership of CCL locos.

### Can I paint my owned loco?
Owned locos are paintable with any compatible paint by default.

### I can't clear my owned locos
Vanilla owned rolling stock have a garage track to return to, which is hardcoded in the game. Owned locos don't have garage tracks, thus they have nowhere to go to when cleared.

### My game reset and my owned locos are gone
Same issue, during a game reset vanilla owned rolling stock have garage tracks to return to, and owned locos don't. However, you will be fully reimbursed for any owned locos that disappear in any possible way.

### I can't buy a loco spawned from the comms radio
~~Radio-spawned locos don't have debt data, thus they can't be handled by the ownership system.~~  
As of v1.7.0, radio-spawned locos can now be purchased. They will have their radio-spawned flags removed and given debt data, even if the purchase fails.

### I can't buy slugs
Slugs spawned from radio or from mods to allow natural slug spawning are not yet purchasable. Loco Ownership filters valid rolling stock using the `IsLoco` tag, which are `false` on slugs.