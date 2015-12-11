<h1 style="text-align:center">eBay Tracker</h1>

<h2>Description</h2>

eBay Tracker is an application that allows users to track specified items over a long period of time. It takes parameters from users to make an ebay search, then keeps the users updated as to what is available within those parameters. Thus far, our parameters include only price range. This allows the user to see the items he/she wants without having to constantly visit ebay and type in the same search over and over.

![](https://drive.google.com/uc?id=0B3FRdfhZHdSCQmRzc21UUnB4Ync)

The Items on the left side are your current searches and you can switch between them by clicking on the search you want to see. The auctions on the right are auctions that fit within your parameters. The names can be clicked to open the selected auction in a new page.

<h2>Database Schema</h2>

Our database is very simple. It is a mongo database and we use mongoose to control it. We have a User document which contain the data for all the clients who sign up.

User {
    Username: String, 
    Password: String, 
    Items: [Item]
}

The Item document contains the data for a search the user currently has saved.

Item {
     SearchWord: String, 
     MinPrice: Number, 
     MaxPrice: Number,
     Listings: [Listing]
}

<h2>Future Work</h2>

These are the changes we have planned for the future:

* Add more parameters to limit the auctions returned by.

* Use electron to convert it into a desktop app. This would make it even more convenient and useful to those who want to watch ebay items efficiently.

* Make options for how often the user gets updates. We would have options such as hourly, daily, weekly...

 