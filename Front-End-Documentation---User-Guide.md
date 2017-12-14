# Welcome to our Internal Map Builder/ Venue Locator Web Application

## Signing Into the App:
### 1. Registered User Login/ Logout:
Employees can sign in using authenticated accounts in our Database by entering the correct credentials:

![](https://github.com/PrarabdhJoshi/map-builer/blob/documentation/src/assets/login_logout.gif)

### 2. Federated Sign In/ Signout:
The Employees can use their G-Suite credentials to Sign Into the App

![](https://github.com/PrarabdhJoshi/map-builer/blob/documentation/src/assets/fed_login.gif)

## Home Page:
### Enter your Search in the Search Bar provided and click on the Search Button to find information about your search Query.
### **Search Features:**
1. **AutoComplete**:
      The suggestions for the Search options will be dynamically displayed as you type
2. **Full Sub string Matching:**
      The venue names will be searched based on any part of the string that you type along
### **Navigation**
1. **Search By Name**
2. **Search By Location**
3. **Prospective Client Search**


![](https://github.com/PrarabdhJoshi/map-builer/blob/documentation/src/assets/home_page.gif)

## Search By Name Result:
### As you enter and select the venue by it's name, it results in a map UI showing the venue searched with:
1. **Dark Logo Icon**: This indicates the location of the searched Venue
2. **Light Logo Icon**: This indicates the other Venues Nearby the Searched Venue

`Clicking on either of these venues displays the name of the Venue.`

![](https://github.com/PrarabdhJoshi/map-builer/blob/documentation/src/assets/name_search.gif)

## User Interaction and Detailed Result Display:

### Clicking the Map results in a box-card view with details of the Searched Venue. The Results are displayed according to 
different Company Department Tabs and on clicking each tab, the department specific information can be revealed. 
**Special Note: The Sales Tab will list all the Venues Nearby and clicking on those venue names would result in a map with their Detailed Information**

![](https://github.com/PrarabdhJoshi/map-builer/blob/documentation/src/assets/name_search_details.gif) 

## Search By Location Result:

### As you enter and select the venue by it's Location, it results in a map UI showing all the Venues in that Location in:
**Dark Logo Icon**: This indicates all our current clients in the particular location
Clicking on either of these venues displays the name of the Venue.

![](https://github.com/PrarabdhJoshi/map-builer/blob/documentation/src/assets/location_search.gif)

## User Interaction and Detailed Result Display:

### Clicking the Map results in a box-card view with details of all the Venues. The Results are displayed according to 
different Company Department Tabs and on clicking each tab, the department specific information can be revealed. 

![](https://github.com/PrarabdhJoshi/map-builer/blob/documentation/src/assets/location_search_deatails.gif)

## Prospect Client Search:

### This Page is Specifically Targeted to the Sales Team. The following are the Features of the Prospect Client Page:
1. **Prospect Venue Autocomplete Option**: The Search Bar implements Autocomplete option to suggest partner clients dynamically as you type. 
2. **NearBy Search Result**: The Search Results in displaying the prospective client on the map and gives the information of all other of our Current Partners that are Nearby this Venue. 
3. **Paginated View**:`Clicking the Map Results in a card-box layout that shows information about all the Nearby Venues in a Paginated View`

![](https://github.com/PrarabdhJoshi/map-builer/blob/documentation/src/assets/prospect.gif)