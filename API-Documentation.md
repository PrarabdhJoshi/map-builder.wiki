_**Welcome to Map_Builder API v1 Documentation**_

## User Login

### Endpoint:
     /api/login
### Method:
     POST
### Example Using CURL:
     curl -H "Content-Type: application/json" -X POST -d '{"username":"xyz","password":"xyz"}' http://localhost:5000/api/user_login

### Example Response:
    HTTP/1.1 200 OK
    Content-Type: application/json
    [{'status':False}]

## Search All Venue Partners:

###  EndPoint
     /api/get_venue/getall?your_token=token

### Method
    GET
### Example Request:
    /api/get_venue/getall?your_token=token

### Example Response:
    {
        "status":200,
        "data":
        [
            {
                  "_id": "5a1e0aa23c1b593e931", 
                   "accounts": {
                                "stripe_account": "https://dashboard.stripe.com/applications/users/*****", 
                                "stripe_activated": "Yes"
                   }, 
                   "company": {
                               "agent": "Lucy Goss", 
                               "calendar_link": "https://calendar.google.com/calendar/embed?src=calendar.google.com&ctz=America/New_York", 
                               "company_email": "101-steak@***.com", 
                               "company_phone": "770-731-####", 
                               "wiki_link": ""
                   }, 
                   "loc": {
                         "lng": -84.4784, 
                         "lt": 33.86641
                   }, 
                   "onboarding": {
                                  "evp_builder": "http://event-builder/?collector=1***&env=app&template_uuid=2*****9d93f", 
                                  "proposal_template_link": "https://****/proposals/2*****332/edit", 
                                  "web_access": "Yes"
                    }, 
                    "sales": {
                                "market_type": "target market", 
                                "types": "restaurant"
                    }, 
                    "service_type": "Standard", 
                    "short_name": "101-steak", 
                    "status": "active", 
                    "time_zone": "Eastern", 
                    "venue_meta": {
                                   "logo": "https://s3.amazonaws.com/eventplicity-booking-agreement-images/prd/venues/101-steak/101-steak-logo-final.png", 
                                   "photo": "https://s3.amazonaws.com/eventplicity-booking-agreement-images/prd/venues/101-steak/101-steak-hero-edited-1.jpg", 
                                   "venue_city": "Atlanta", 
                                   "venue_phone": "770-805-$###", 
                                   "venue_state": "Georgia", 
                                   "venue_street": "3621 Vinings Slope SE", 
                                   "venue_website": "http://www.101steakatl.com/"
                     }, 
                     "venue_name": "101 Steak", 
                     "zip": "30339"
                     },
                     ...
                     }
              ]
    }
    
## Search a Specific Venue:
### EndPoint:
    /api/get_venue/venue_shortname?your_token=token

### Method
    GET

### Example Request:
    /api/get_venue/venue_shortname?your_token=token

### Example Response:
   
    {
        "status":200,
        "data":
        [
            {
                  "_id": "5a1e0aa23c1b593e931", 
                   "accounts": {
                                "stripe_account": "https://dashboard.stripe.com/applications/users/*****", 
                                "stripe_activated": "Yes"
                   }, 
                   "company": {
                               "agent": "Lucy Goss", 
                               "calendar_link": "https://calendar.google.com/calendar/embed?src=calendar.google.com&ctz=America/New_York", 
                               "company_email": "101-steak@***.com", 
                               "company_phone": "770-731-####", 
                               "wiki_link": ""
                   }, 
                   "loc": {
                         "lng": -84.4784, 
                         "lt": 33.86641
                   }, 
                   "onboarding": {
                                  "evp_builder": "http://event-builder/?collector=1***&env=app&template_uuid=2*****9d93f", 
                                  "proposal_template_link": "https://****/proposals/2*****332/edit", 
                                  "web_access": "Yes"
                    }, 
                    "sales": {
                                "market_type": "target market", 
                                "types": "restaurant"
                    }, 
                    "service_type": "Standard", 
                    "short_name": "101-steak", 
                    "status": "active", 
                    "time_zone": "Eastern", 
                    "venue_meta": {
                                   "logo": "https://s3.amazonaws.com/eventplicity-booking-agreement-images/prd/venues/101-steak/101-steak-logo-final.png", 
                                   "photo": "https://s3.amazonaws.com/eventplicity-booking-agreement-images/prd/venues/101-steak/101-steak-hero-edited-1.jpg", 
                                   "venue_city": "Atlanta", 
                                   "venue_phone": "770-805-$###", 
                                   "venue_state": "Georgia", 
                                   "venue_street": "3621 Vinings Slope SE", 
                                   "venue_website": "http://www.101steakatl.com/"
                     }, 
                     "venue_name": "101 Steak", 
                     "zip": "30339"
                     }
        ]
    }    



   
## Add a Venue
### EndPoint:
    /api/addvenue?your_token=token

### Method:
    POST

### Example Request:
    Python
    import requests
    data = {'api_dev_key':API_KEY,
            'venue_name':'venue_name',
            ......,
           }
 
    r = requests.post(url = API_ENDPOINT, data = data)

### Example Response:
    {
      'status': 'venue added successfully'
    }   

## Edit Venue Details:

### EndPoint
    /api/update_venue/<string:short_name>

### Method:
    POST

### Example Request:
    Python
    import requests
    data = {'api_dev_key':API_KEY,
            'venue_name':'venue_name',
            ......,
           }
 
    r = requests.put(url = API_ENDPOINT, data = data)

### Example Response:
    {
      'status': 'Venue Updated Successfully'
    }   

## Search Nearby Locations:

### EndPoint:
    /api/get_nearby
    parameters: lat(latitude) and lon(longitude)

### Method:
    GET

### Example Request:
    http://localhost:5000/api/get_nearby?lat=33.8651641&lon=-84.471184

### Example Response:
    [
      "status":200,
      "data":
      {
        "_id": "5a1e0aa533840dae959", 
        "accounts": {
        "stripe_account": "slew******.net (same as Food 101)", 
        "stripe_activated": "No"
      }, 
      "company": {
          "agent": "Lucy Gosselin", 
          "calendar_link": "https://ca***************oup.calendar.google.com&ctz=America/New_York", 
          "company_email": "ci***********com", 
          "company_phone": "404-238-****", 
          "wiki_link": "https://********************ibo-E-Beve-Standard-Service-u0wizYiFFWA"
      }, 
       "loc": {
             "lng": -84.3809587, 
             "lt": 33.8899157
      }, 
       "onboarding": {
              "evp_builder": "http://******5a4********42a0455343af8", 
              "proposal_template_link": "https:********455343af8/edit", 
              "web_access": "Yes"
        }, 
         "sales": {
               "market_type": "target market", 
               "types": "restaurant"
         }, 
         "service_type": "Standard", 
          "short_name": "cibo-e-beve", 
          "status": "active", 
          "time_zone": "Eastern", 
          "venue_meta": {
               "logo": "https://s3.amazonaws.com/eventplicity-booking-agreement-images/prd/venues/cibo-e-beve/cibo-y-beve-p.jpg", 
               "photo": "https://s3.amazonaws.com/eventplicity-booking-agreement-images/prd/venues/cibo-e-beve/cibo-e-beve-hero.jpg", 
               "venue_city": "Atlanta", 
               "venue_phone": "404-250-8988", 
               "venue_state": "Georgia", 
               "venue_street": "4969 Roswell Rd", 
               "venue_website": "http://ciboatlanta.com/index.html"
           }, 
           "venue_name": "Cibo E Beve Italian Kitchen & Bar", 
           "zip": "30342"
           }, 
    ]
