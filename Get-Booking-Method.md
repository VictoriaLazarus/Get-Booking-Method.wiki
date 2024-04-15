_Learn more about the Get Booking Method -one of the Sabre Management APIs- to better understand the Sabre Booking Management scope._

# Overview
Get Booking Method is designed to gather relevant data from Sabre Passenger Name Records (PNRs) and Sabre Orders (part of the [New Distribution Capability](https://developer.sabre.com/guides/travel-agency/services/NDC)) to provide a prompt, consolidated, and unified response to a user’s request about the Sabre reservation. 

# Technical Overview
When a user makes a request about Sabre reservations, Get Booking Method executes internal calls to the Sabre PNRs and Orders to collect relevant information about the user, validate the user, and display a unified response targeted at the user’s need. 

Get Booking Method adequately analyses information from a `source supplier/vendor system`. It validates the source/user identity by analysing information such as the `confirmationId` and user's `Surname` and presents a holistic view of Sabre reservations. Depending on the request the user enters, Get Booking also executes calls to other Sabre domains like Pricing, Ticketing and so on. 

**Example**: a user wants to perform a basic request concerning the travel ticket and enters the question “Can I change my travel ticket?” Get Booking Method executes calls to Sabre Orders, especially the Ticketing and Pricing domains to provide the user with a unified but adequate response. 

# Purpose
The purpose of this method is to streamline access to Sabre reservation details and facilitate a more efficient and travel-oriented user experience.

# Prerequisite

A valid access token is important to make a request on Get Booking. Tokens can be created in two ways:

1. For scenarios with a stateless token (ATK), use the [Create Access Token API](https://developer.sabre.com/docs/soap_apis/session_management/create_access_token). Once you get a successful response, locate the `BinarySecurityToken` element. This contains an ATK token.
2. For scenarios with a stateful token (ATH), use the [Create Session](https://developer.sabre.com/docs/soap_apis/session_management/create_session). Once you get a successful response, locate the `BinarySecurityToken` element. This contains an authorization token.

# Why Use Get Booking?
1. Get booking is more than just an API that gathers and analyzes information from Sabre PNRs and Orders. Its responses are not limited to information from these two. Depending on the user’s request. Get Booking calls other Sabre domains to gather and analyse information that is not stored in the Sabre PNR and provide a consolidated and adequate response to the user’s request.
2. Get Booking Method makes the booking process very easy by executing internal calls to relevant domains (such as Sabre PNRs and Orders) to gather specific information relevant to a user’s request.
3. With the Get Booking Method, there is no need for individual/granular APIs because responses are streamlined and specific.
4. Get Booking simplifies the process of getting information on Sabre reservations. It retrieves reservations in a stateless way. 

# How It Works

Here are three basic steps the Get Booking performs to generate a response to a user’s request.

<img width="381" alt="image" src="https://github.com/VictoriaLazarus/Get-Booking-Method/assets/102685942/f01532a9-ea33-4025-8b79-62825fee6fb7">


**Step 1**: Retrieves user’s information 
When a user initiates a reservation request, Get Booking retrieves information on the PNR Record Locator (RECLOC) value or Sabre Order ID to validate the user or vendor supplier ID.

**Step 2**: Call relevant domains
Depending on the user’s request, Get Booking can call other Sabre domains like Ticketing to retrieve relevant data about the user’s request.

**Step 3**: Map results
Once user information is retrieved, analysed and confirmed from relevant domains,  Get Booking maps data to a normalized data model.


# Basic Request and Response on Get Booking

## Display Booking

This request is initiated to get information on booking retrieval. To ensure the request is successful, add `confirmationId` (PNR Locator or Order ID) in the Get Booking Request:

```
{
  "confirmationId": "XXXXXX"
}
```


## Display Booking and Validate Surname

This request retrieves bookings and confirms if the surname provided during the request matches the one on the reservation data. To initiate, the request should contain:

* `confirmationId` (PNR Locator or Order Id).
* `Surname` of the lead/first traveller.

```
{
  "confirmationId": "XXXXXX",
  "surname": "Lazarus"
}
```
_Note: API confirms surname before retrieving bookings._


## Display Selected Elements of the Booking

This request is initiated to retrieve bookings with selected elements of the bookings. To initiate this, ensure you enter the following correctly:
* `confirmationId` (PNR Locator or Order Id).
* `returnOnly` element with a list of parameters you want to be included in the booking retrieval.

``` 
{
  "confirmationId": "XXXXXX",
  "returnOnly":[
    "TRAVELERS", "FLIGHTS"
  ]
} 
```


# Examples of Request and Response Parameters on Get Booking

## Request
Get Booking can be used to initiate different requests on the Sabre reservations. One of which is to retrieve previous reservations. To initiate this, ensure you include the following elements: 

* The `unique id` of the reservation you want to retrieve.

_Note: the `unique id` is the only compulsory element to retrieve previous bookings or reservations._

Other optional elements to include in this request are:
* `confirmationId`
* `bookingSource`
* `givenName`
* `middleName`
* `Surname.`

_Note: these optional elements enable the API to have a more granular control of the response._ 

For more information on the example of request parameter on Get Booking, go to [Get Booking request structure](https://developer.sabre.com/get-booking#get-booking-request-structure).


## Response
As mentioned earlier, Get Booking collects and analyses information from Sabre PNRs, Sabre Orders, and other relevant domains to provide a consolidated and unified response.

However, all APIs are not called upon at every request. Rather, Get Booking uses internal logic to streamline its call to relevant domains/APIs. For instance, when a request doesn't need information from the Sabre Orders, Get Booking does not call the Order Management API.

Also, when two or more requests reference the same data APIs, there is a pre-defined priority level that places the Sabre Order information first before the Sabre PNRs. In this case, Get Booking doesn't call the two APIs when one can provide the necessary information. A good example of data in this category is a user phone number which would be entered as part of the details in both the PNRs and Orders. 


For more information on the example response parameter on Get Booking, go to [Get Booking response structure.](https://developer.sabre.com/get-booking#get-booking-response-structure)

## Example Query

**Request**
```SQL
GET /api/get-booking?reservation_id=123456 
```

**Response**
```JSON
{
  "reservation_id": "123456",
  "booking_details": {
    "passenger_info": {
      "name": "Lazarus Victoria",
      "ticket_status": "Confirmed"
    },
    "itinerary": {
      "origin": "JFK",
      "destination": "LHR",
      "departure_date": "2024-05-15",
      "return_date": "2024-05-20"
    },
    "additional_info": {
      "can_modify_ticket": true,
      "pricing_details": {
        "fare": "$500",
        "taxes": "$100",
        "total_price": "$600"
      }
    }
  }
}
```
# Possible Errors
Although Get Booking is designed to cater for all users' requests and provide adequate information on Sabre reservations, some requests might get an error response. When you get an error response, Get Booking includes details of the error like the type, category and description. Below are some possible errors you can get on Get Booking:

Error type | Error Category | Description
-- | -- | --
INVALID_MESSAGE | APPLICATION_ERROR | Incorrect booking request.
UNAUTHORIZED_ACCESS | UNAUTHORIZED | Cannot retrieve FareOffers. The serviceGetAncillaryOffersRQ returned an authorization failure. Please confirm your used credentials with your account manager.
UNAUTHORIZED_ACCESS | UNAUTHORIZED | Cannot retrieve FareRules.The service PO_PNRPricingRQ returned an authorization failure. Please confirm your used credentials with your account manager.
UNAUTHORIZED_ACCESS | UNAUTHORIZED | Cannot retrieve electronic document details. The service Get Electronic Document API (TKT_ElectronicDocumentServicesRQ) is available to Sabre travel agency subscribers only. Please confirm your used credentials with your account manager.
UNAUTHORIZED_ACCESS | UNAUTHORIZED | Expired or invalid security token.

For more information on possible errors returned by Get Booking, go to [Get Booking - Error List](https://developer.sabre.com/docs/rest_apis/trip/orders/booking_management/help_doc?page=get-booking-error-list) section.

# Conclusion 
The Get Booking method enhances the Sabre Management API by offering a consolidated and unified view of reservations. This empowers developers to build robust applications that cater to traveler needs.











