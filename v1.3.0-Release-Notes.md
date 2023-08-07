# Feature or changes:
* Created the profile section which for the moment is hidden cause we have to improve it a little bit more but you can access it if you have an ideea of it by going to /profile
* Changing the text for listing a DATA-NFT to be Access Fee (Wallet → List NFT)
* Changed the DataDex apps like playstation passport / strava etc to be unavailable in mainnet
* Created an animation on hover DATA-NFT to be more user friendly the details nft page
* Changed DATA-NFT detail drawer into a modal
* Changed the Terms of use and also added feature when this changes the user will receive and alert
* xPortal hub integration
* Added the herotag visible only on profile page for the moment and only if you log in on mainnet
* Added feature when an user is non logged in and checking an offer maybe he want to buy it now when he log in it will stay on the same page no more redirect to the dashboard page
* Changed the offer request to use our internal API
* Changed the confirm ledger modal to be more appealing
* Added the explore button for DATA-NFT’s on mainnet
* Added button for accessing the Cannary Dashboard from mobile too
# Bug fixing
* Fixing burning and listing action to appear in activity tab inside Wallet
* Fixed the routes problem when you can access a link without being logged in
* Fixed the item count inside the Marketplace tabs
* Fixed when trying to connect with web wallet and cancel redirect to /abort route
* Fixed on DATA-NFT details page didn’t show offers on every link even /tokenIdentifier and /tokerIdentifier/offer-[number]
* Fixed the Recent Claim Transaction and Recent Data NFT Interaction pages when there is no data appear nothing here yet component
* Fixed on DATA-NFT details page when offers was equal with 0 show Nothing here yet component
* Fixed on DATA-NFT details page offers section to be mobile friendly
* Fixed whitelisted addresses to show corectly inside the Canary Dashboard page
* Fixed the marketplace Paused overlay to be full height
* Fixed the UI bug inside my listed data page that wouldn’t update the price of a DATA-NFT in real time when the user updated it