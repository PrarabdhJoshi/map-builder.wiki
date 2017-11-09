_**Welcome to Map_Builder API v1 Documentation**_

Core API:

## SETTING UP BASIC OAuth:
  To set up basic OAuth, post your username, password and a SECRET Key to: 
  /api/login

  The end point would generate a response object containing your API Key in the format:
  **{'your_token":generated_token}**

## Making GET Req:

### [1]. GET the list of All partner venues
     /api/get_venue/getall?your_token=token

    [{
    "_id": "5a039f5c3c1b5931c4a53", 
    "accounts": {
      "stripe_account": ""
    }, 
    "company": {
      "agent": "", 
      "calendar_link": "", 
      "company_email": "", 
      "company_phone": "", 
      "wiki_link": ""
    }, 
    "lat": "", 
    "lng": "", 
    "onboarding": {
      "evp_builder": "", 
      "proposal_template_link": "", 
      "web_access": "Yes"
    }, 
    "service_type": "Standard", 
    "short_name": "", 
    "status": "active", 
    "time_zone": "Eastern", 
    "venue_meta": {
      "venue_city": "Atlanta", 
      "venue_phone": "", 
      "venue_state": "Georgia", 
      "venue_street": "", 
      "venue_website": ""
    }, 
    "venue_name": "", 
    "zip": ""
    },
    .....
    ]

### [2]. GET DETAILS FOR A PARTICULAR VENUE:
        /api/get_venue/venue_shortname?your_token=token
    {
    "_id": "5a039f5c3c1b5931c4a53", 
    "accounts": {
      "stripe_account": ""
    }, 
    "company": {
      "agent": "", 
      "calendar_link": "", 
      "company_email": "", 
      "company_phone": "", 
      "wiki_link": ""
    }, 
    "lat": "", 
    "lng": "", 
    "onboarding": {
      "evp_builder": "", 
      "proposal_template_link": "", 
      "web_access": "Yes"
    }, 
    "service_type": "Standard", 
    "short_name": "", 
    "status": "active", 
    "time_zone": "Eastern", 
    "venue_meta": {
      "venue_city": "Atlanta", 
      "venue_phone": "", 
      "venue_state": "Georgia", 
      "venue_street": "", 
      "venue_website": ""
    }, 
    "venue_name": "", 
    "zip": ""
    }

## Making POST Req:
     /api/addvenue?your_token=token

    Send JSON object through request form with authenticated request

## Making PUT Res:
    /api/put_venue?your_token=token
    coming soon(Currently not a Requirement)
