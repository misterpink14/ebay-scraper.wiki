<h1 style="text-align:center">eBay Tracker</h1>

<h2>Description</h2>

<h3>Purpose</h3>

eBay Tracker is a web application that allows users to track specified auction searches over a long period of time. Our intention is to create a useful application for shoppers who prefer to take time to research prices and products before making a purchase. 


<h3>Implementation</h3>

Our application allows the user create an account with which their searches can be saved. After logging in, the user can create new searches that they can then visit at a later time. The saved searches appear on the left side of the user's dashboard. After clicking on one of the search items, the main section of the page is re-rendered with fresh results from an eBay search using the saved parameters. This rendering also happens after the user creates a new Search. The main section of the page populates with results using the given parameters to be searched. The user can also click on a link to the actual eBay listing. The user has the option of logging out and then logging back in as a different user. We have kept our search parameters fairly basic, with the intention of expanding filters as we continue to add features. <br /><br />
Features that we have been exploring and attempting to implement include:

* Adding additional search parameters

* Editing a user's saved searches

* Showing a user which items they haven't read since there last visit


<h3>Screenshots</h3>
<<<<< add more
![](https://drive.google.com/uc?id=0B3FRdfhZHdSCQmRzc21UUnB4Ync)

The Items on the left side are your current searches and you can switch between them by clicking on the search you want to see. The auctions on the right are auctions that fit within your parameters. The names can be clicked to open the selected auction in a new page.

<h2>Database Schema</h2>
<<<<< update
Our database is fairly simple. We used mongoose for managing our mongodb. We have a User document which contains the data for each individual that signs up.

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

* Add more parameters for the user's to search with

* Use electron to convert it into a desktop app. This would make it even more convenient and useful to those who want to watch ebay items efficiently.

* Make options for sending updates to the user. We would have options such as hourly, daily, weekly, etc.

* Create an option for buying/bidding on a listing.
