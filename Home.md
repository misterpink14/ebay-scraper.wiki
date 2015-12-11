<h1 style="text-align:center">eBay Tracker</h1>

<h2>Description</h2>

<h3>Purpose</h3>

eBay Tracker is a web application that allows users to track specified auction searches over a long period of time. Our intention is to create a useful application for shoppers who prefer to take time to research prices and products before making a purchase. 


<h3>Implementation</h3>

Our application allows the user create an account with which their searches can be saved. After logging in, the user can create new searches that they can then visit at a later time. The saved searches appear on the left side of the user's dashboard. After clicking on one of the search items, the main section of the page is re-rendered with fresh results from an eBay search using the saved parameters. This rendering also happens after the user creates a new Search. The main section of the page populates with results using the given parameters to be searched. The user can also click on a link to the actual eBay listing. The user has the option of logging out and then logging back in as a different user. We have kept our search parameters fairly basic, with the intention of expanding filters as we continue to add features. Our back end is RESTful, supporting various GET, PUT, POST, DELETE endpoints <br /><br />
Features that we have been exploring and attempting to implement include:

* Adding additional search parameters

* Editing a user's saved searches

* Showing a user which items they haven't read since there last visit


<h3>Screenshots</h3>

![](https://drive.google.com/uc?id=0B18HhdAN0PImUGpwa040SFhLTlU)
<p>
This is the login / launch page for our site. From here, a visitor can sign up, login, or view the about us page.
</p>
![](https://drive.google.com/uc?id=0B18HhdAN0PImaXo1YWN2UGlPMVU)
<p>
When the user clicks the button to sign up, a popup window appears to allow them to create a new username and password.
</p>
![](https://drive.google.com/uc?id=0B18HhdAN0PImbHV6Qmt0aUFSVDg)
<p>
The about us page contains images of each member of our group, as well as each member's name.
</p>
![](https://drive.google.com/uc?id=0B18HhdAN0PImMHZOVTRpaUtoaTA)
<p>
When the user first logs in, they have some basic instructions for what to do next.
</p>
![](https://drive.google.com/uc?id=0B18HhdAN0PImVXZhbFgyT0hwclE)
<p>
After clicking the new search button, a popup appears with search parameters that the user can fill in to find eBay listings.
</p>
![](https://drive.google.com/uc?id=0B18HhdAN0PIma1VkQUY2bk9kZjQ)
<p>
After creating a new search, the results appear where the instructions were previously.
</p>

The Items on the left side are your current searches and you can switch between them by clicking on the search you want to see. The auctions on the right are auctions that fit within your parameters. The names can be clicked to open the selected auction in a new page.

<h2>Database Schema</h2>

Our database is fairly simple. We used mongoose for managing our mongodb. We have a User document which contains the data for each individual that signs up.
<br />
The breakdown of this document is as follows: <br /><br />

<p>
Our Item schema contains the search paramaters and a list of Listings that have been visited. The only implemented parameters are MinPrice, MaxPrice, and SearchWord.
</p>

var Item = mongoose.Schema(<br />
    { <br />&nbsp;&nbsp;&nbsp;&nbsp;
        SearchWord: String, <br />&nbsp;&nbsp;&nbsp;&nbsp;
        MinPrice: Number, <br />&nbsp;&nbsp;&nbsp;&nbsp;
        MaxPrice: Number,<br />&nbsp;&nbsp;&nbsp;&nbsp;
        Currency: {<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            type: String,<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            default: "USD"<br />&nbsp;&nbsp;&nbsp;&nbsp;
        },<br />&nbsp;&nbsp;&nbsp;&nbsp;
        Shipping: String,<br />&nbsp;&nbsp;&nbsp;&nbsp;
        BestOfferOnly: {<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            type: Boolean,<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            default: false<br />&nbsp;&nbsp;&nbsp;&nbsp;
        },<br />&nbsp;&nbsp;&nbsp;&nbsp;
        CharityOnly: {<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            type: Boolean,<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            default: false<br />&nbsp;&nbsp;&nbsp;&nbsp;
        },<br />&nbsp;&nbsp;&nbsp;&nbsp;
        ExcludeAutoPay: {<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            type: Boolean,<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            default: false<br />&nbsp;&nbsp;&nbsp;&nbsp;
        },<br />&nbsp;&nbsp;&nbsp;&nbsp;
        ExpeditedShippingType: String,<br />&nbsp;&nbsp;&nbsp;&nbsp;
        FeaturedOnly: {<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            type: Boolean,<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            default: false<br />&nbsp;&nbsp;&nbsp;&nbsp;
        },<br />&nbsp;&nbsp;&nbsp;&nbsp;
        FreeShippingOnly: {<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            type: Boolean,<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            default: false<br />&nbsp;&nbsp;&nbsp;&nbsp;
        },<br />&nbsp;&nbsp;&nbsp;&nbsp;
        GetItFastOnly: {<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            type: Boolean,<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            default: false<br />&nbsp;&nbsp;&nbsp;&nbsp;
        },<br />&nbsp;&nbsp;&nbsp;&nbsp;
        ListingType: "String",<br />&nbsp;&nbsp;&nbsp;&nbsp;
        Listings: [{<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            itemName: String,<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
            listingURL: String<br />&nbsp;&nbsp;&nbsp;&nbsp;
        }]<br />
    });<br />
<br /><br />

<p>
The User schema defines our User model. It contains a Username, Password, and a List of items.
</p>

var UserSchema = new mongoose.Schema({<br />&nbsp;&nbsp;&nbsp;&nbsp;
    Username: String, <br />&nbsp;&nbsp;&nbsp;&nbsp;
    Password: String, <br />&nbsp;&nbsp;&nbsp;&nbsp;
    Items: [Item]<br />
});<br /><br />

<h2>Future Work</h2>

These are the changes we have planned for the future:

* Add more parameters for the user's to search with

* Use electron to convert it into a desktop app. This would make it even more convenient and useful to those who want to watch eBay items efficiently.

* Make options for sending updates to the user. We would have options such as hourly, daily, weekly, etc.

* Create an option for buying/bidding on a listing.