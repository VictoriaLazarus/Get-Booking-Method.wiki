_Learn more about the Get Booking Method -one of the Sabre Management APIs- to better understand the Sabre Booking Management scope._

# Overview
Get Booking Method is designed to provide a consolidated and standard view of Sabre reservations by gathering relevant data from **Sabre Passenger Name Records (PNRs)** and **Sabre Orders** (part of the [New Distribution Capability](https://developer.sabre.com/guides/travel-agency/services/NDC)) to form a unified response. 

It is one of the six Sabre Booking Management APIs designed that make it easy to manage reservations/bookings by offering a set of services that manage the **Sabre PNRs** and **Sabre Orders**. This streamlined approach allows developers (whether experts or beginners) to easily integrate and leverage Sabre APIs seamlessly and efficiently.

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

## Parameters

**Request**

A request with a `confirmationId` and the user `Surname`. This contains both required and optional elements:

```JSON
{
  "confirmationId": "GLEBNY",
  "bookingSource": "SABRE",
  "givenName": "John",
  "middleName": "W",
  "surname": "Smith",
  "returnOnly": [
    "FLIGHTS"
  ],
  "extraFeatures": {
    "returnFrequentRenter": false,
    "returnFiscalId": false
  },
  "unmaskPaymentCardNumbers": false
}
```
**Response**

<details>
<summary>Click me</summary>

```JSON
{
  "bookingId": "1SXXX1A2B3C4D",
  "startDate": "2019-07-09",
  "endDate": "2019-07-19",
  "isCancelable": false,
  "isTicketed": false,
  "agencyCustomerNumber": "1234567",
  "creationDetails": {
    "creationUserSine": "A12",
    "creationDate": "2021-01-09",
    "creationTime": "15:00",
    "purchaseDeadlineDate": "2023-01-09",
    "purchaseDeadlineTime": "15:00",
    "agencyIataNumber": "99119911",
    "userWorkPcc": "AB12",
    "userHomePcc": "CD34",
    "primeHostId": "1S"
  },
  "contactInfo": {
    "emails": [
      "travel@sabre.com"
    ],
    "phones": [
      "+1-555-123-4567"
    ],
    "faxes": [
      "+1-555-123-4567"
    ],
    "emergencyPhones": [
      "+1-555-123-4567"
    ]
  },
  "travelers": [
    {
      "givenName": "John",
      "middleName": "W",
      "surname": "Smith",
      "birthDate": "1970-01-23",
      "type": "ADULT",
      "passengerCode": "ADT",
      "nameAssociationId": "3",
      "nameReferenceCode": "C05",
      "isGrouped": true,
      "emails": [
        "john@smith.family.priv"
      ],
      "phones": [
        {
          "number": "+1-555-123-4567",
          "label": "M"
        }
      ],
      "remarks": [
        {
          "type": "GENERAL",
          "alphaCode": "T",
          "text": "XXATW/"
        }
      ],
      "address": {
        "street": "1230 Ellen Ave, apt 10",
        "city": "Dallas",
        "stateProvince": "TX",
        "postalCode": "75063",
        "countryCode": "US",
        "name": "John Smith",
        "freeText": "John Smith\n1230 Ellen Ave, Apt 10\nDallas, TX 75063\nUS\n"
      },
      "identityDocuments": [
        {
          "documentNumber": "0123456789",
          "documentType": "PASSPORT",
          "documentSubType": "RUC",
          "expiryDate": "2024-07-09",
          "issuingCountryCode": "US",
          "residenceCountryCode": "US",
          "placeOfIssue": "ROME",
          "placeOfBirth": "KOSZALIN",
          "hostCountryCode": "US",
          "issueDate": "2019-07-09",
          "givenName": "John",
          "middleName": "Jack",
          "surname": "Smith",
          "birthDate": "1980-12-02",
          "gender": "FEMALE",
          "isPrimaryDocumentHolder": true,
          "isLapChildDocument": true,
          "residenceDestinationAddress": {
            "street": "1230 Ellen Ave, apt 10",
            "city": "Dallas",
            "stateProvince": "TX",
            "postalCode": "75063",
            "countryCode": "US"
          },
          "flightIndices": [
            1
          ],
          "itemId": "76c2817b178cc264fa44cf85df1da5fb9e1b963006b2339aa5edc09129415bba5fcf5bf91a5f"
        }
      ],
      "loyaltyPrograms": [
        {
          "supplierCode": "AA",
          "programType": "FREQUENT_FLYER",
          "programNumber": "987654321",
          "tierLevel": 3,
          "receiverCode": "UA"
        }
      ],
      "ancillaries": [
        {
          "commercialName": "UPTO33LB 15KG BAGGAGE",
          "numberOfItems": 1,
          "reasonForIssuanceCode": "C",
          "reasonForIssuanceName": "BAGGAGE",
          "subcode": "05Z",
          "airlineCode": "EY",
          "vendorCode": "EY",
          "source": "ATPCO",
          "electronicMiscellaneousDocumentNumber": "6074333222111",
          "isRefundable": true,
          "isCommissionable": false,
          "flights": [
            {
              "itemId": "12"
            }
          ],
          "statusCode": "HD",
          "statusName": "Confirmed",
          "totals": {
            "subtotal": "100.00",
            "taxes": "8.00",
            "fees": "20.00",
            "total": "128.00",
            "currencyCode": "USD"
          }
        }
      ]
    }
  ],
  "travelersGroup": {
    "itemId": "3",
    "name": "GROUP ONE",
    "numberOfTravelers": 1,
    "numberOfTravelersRemaining": 1
  },
  "flights": [
    {
      "itemId": "12",
      "confirmationId": "NIEBNY",
      "sourceType": "NDC",
      "flightNumber": 123,
      "airlineCode": "AA",
      "airlineName": "AMERICAN AIRLINES",
      "operatingFlightNumber": 321,
      "operatingAirlineCode": "UA",
      "operatingAirlineName": "UNITED AIRLINES",
      "fromAirportCode": "DFW",
      "toAirportCode": "HNL",
      "departureDate": "2019-07-09",
      "departureTime": "09:15",
      "updatedDepartureDate": "2019-07-09",
      "updatedDepartureTime": "09:25",
      "departureTerminalName": "Terminal D",
      "departureGate": "D",
      "arrivalDate": "2019-07-09",
      "arrivalTime": "12:28",
      "updatedArrivalDate": "2019-07-09",
      "updatedArrivalTime": "12:38",
      "arrivalTerminalName": "Terminal 1",
      "arrivalGate": "1",
      "seats": [
        {
          "number": "13A",
          "characteristics": [
            "K"
          ],
          "statusCode": "AF",
          "statusName": "Confirmed"
        }
      ],
      "numberOfSeats": 1,
      "cabinTypeName": "Coach",
      "cabinTypeCode": "C",
      "aircraftTypeCode": "E90",
      "aircraftTypeName": "EMBRAER EMB E90",
      "bookingClass": "Y",
      "meals": [
        {
          "code": "H",
          "description": "Hot meal"
        }
      ],
      "flightStatusCode": "AF",
      "flightStatusName": "Confirmed",
      "durationInMinutes": 590,
      "distanceInMiles": 5143,
      "hiddenStopAircraftTypeCode": "E90",
      "hiddenStopAircraftTypeName": "EMBRAER EMB E90",
      "hiddenStopAirportCode": "HAV",
      "hiddenStopArrivalDate": "2019-07-09",
      "hiddenStopArrivalTime": "09:15",
      "hiddenStopDepartureDate": "2019-07-09",
      "hiddenStopDepartureTime": "09:15",
      "hiddenStops": [
        {
          "airportCode": "DFW",
          "departureDate": "2019-07-09",
          "departureTime": "09:15",
          "arrivalDate": "2019-07-09",
          "arrivalTime": "12:28",
          "aircraftTypeCode": "E90",
          "aircraftTypeName": "EMBRAER EMB E90",
          "durationInMinutes": 300
        }
      ],
      "travelerIndices": [
        1
      ],
      "identityDocuments": [
        {
          "itemId": "76c2817b178cc264fa44cf85df1da5fb9e1b963006b2339aa5edc09129415bba5fcf5bf91a5f",
          "status": "Confirmed"
        }
      ],
      "isPast": false
    }
  ],
  "journeys": [
    {
      "firstAirportCode": "DFW",
      "departureDate": "2019-07-09",
      "departureTime": "09:15",
      "lastAirportCode": "HNL",
      "numberOfFlights": 1
    }
  ],
  "fareRules": [
    {
      "originAirportCode": "DFW",
      "destinationAirportCode": "ATL",
      "owningAirlineCode": "AA",
      "passengerCode": "ADT",
      "isRefundable": true,
      "refundPenalties": [
        {
          "applicability": "BEFORE_DEPARTURE",
          "conditionsApply": false,
          "penalty": {
            "amount": "100.00",
            "currencyCode": "USD"
          }
        }
      ],
      "isChangeable": true,
      "exchangePenalties": [
        {
          "applicability": "BEFORE_DEPARTURE",
          "conditionsApply": false,
          "penalty": {
            "amount": "100.00",
            "currencyCode": "USD"
          }
        }
      ]
    }
  ],
  "fareOffers": [
    {
      "travelerIndices": [
        1
      ],
      "flights": [
        {
          "itemId": "12"
        }
      ],
      "cabinBaggageAllowance": {
        "maximumPieces": 1,
        "totalWeightInPounds": 50,
        "totalWeightInKilograms": 23,
        "baggagePieces": [
          {
            "maximumSizeInInches": 46,
            "maximumSizeInCentimeters": 118,
            "maximumWeightInPounds": 50,
            "maximumWeightInKilograms": 23,
            "numberOfPieces": 1,
            "specialItemDescription": "SKI EQUIPMENT",
            "isCheckInOnly": true,
            "fee": {
              "amount": "100.00",
              "currencyCode": "USD"
            }
          }
        ]
      },
      "checkedBaggageAllowance": {
        "maximumPieces": 1,
        "totalWeightInPounds": 50,
        "totalWeightInKilograms": 23,
        "baggagePieces": [
          {
            "maximumSizeInInches": 46,
            "maximumSizeInCentimeters": 118,
            "maximumWeightInPounds": 50,
            "maximumWeightInKilograms": 23,
            "numberOfPieces": 1,
            "specialItemDescription": "SKI EQUIPMENT",
            "isCheckInOnly": true,
            "fee": {
              "amount": "100.00",
              "currencyCode": "USD"
            }
          }
        ]
      },
      "cabinBaggageCharges": [
        {
          "maximumSizeInInches": 46,
          "maximumSizeInCentimeters": 118,
          "maximumWeightInPounds": 50,
          "maximumWeightInKilograms": 23,
          "numberOfPieces": 1,
          "specialItemDescription": "SKI EQUIPMENT",
          "isCheckInOnly": true,
          "fee": {
            "amount": "100.00",
            "currencyCode": "USD"
          }
        }
      ],
      "checkedBaggageCharges": [
        {
          "maximumSizeInInches": 46,
          "maximumSizeInCentimeters": 118,
          "maximumWeightInPounds": 50,
          "maximumWeightInKilograms": 23,
          "numberOfPieces": 1,
          "specialItemDescription": "SKI EQUIPMENT",
          "isCheckInOnly": true,
          "fee": {
            "amount": "100.00",
            "currencyCode": "USD"
          }
        }
      ]
    }
  ],
  "fares": [
    {
      "creationDetails": {
        "creationUserSine": "A12",
        "creationDate": "2021-01-09",
        "creationTime": "15:00",
        "purchaseDeadlineDate": "2023-01-09",
        "purchaseDeadlineTime": "15:00",
        "agencyIataNumber": "99119911",
        "userWorkPcc": "AB12",
        "userHomePcc": "CD34",
        "primeHostId": "1S"
      },
      "airlineCode": "AA",
      "fareCalculationLine": "BUE AA DFW Q430.00 5740.00NUC6170.00END ROE1.00 XT175.50TQ175.50QO315.90US96.50YC122.90XY69.50XA",
      "tourCode": "123456789ABCDE",
      "isNegotiatedFare": true,
      "travelerIndices": [
        1
      ],
      "commission": {
        "commissionAmount": "25.00",
        "currencyCode": "USD",
        "commissionPercentage": "5.00"
      },
      "fareConstruction": [
        {
          "flights": [
            {
              "itemId": "12"
            }
          ],
          "flightIndices": [
            1
          ],
          "fareBasisCode": "ABCDE10",
          "baseRate": {
            "amount": "100.00",
            "currencyCode": "USD"
          },
          "brandFareCode": "ECOFLEX",
          "brandFareName": "ECO FLEX",
          "brandProgramCode": "CFFLH",
          "brandProgramName": "LH BRANDED FARES INTERCONT",
          "brandAttributes": [
            {
              "itemId": "SABRE_NDCC_ID_1",
              "description": "Qantas Points"
            }
          ],
          "isCurrentItinerary": false,
          "checkedBaggageAllowance": {
            "maximumPieces": 1,
            "totalWeightInPounds": 50,
            "totalWeightInKilograms": 23,
            "baggagePieces": [
              {
                "maximumSizeInInches": 46,
                "maximumSizeInCentimeters": 118,
                "maximumWeightInPounds": 50,
                "maximumWeightInKilograms": 23,
                "numberOfPieces": 1,
                "specialItemDescription": "SKI EQUIPMENT",
                "isCheckInOnly": true,
                "fee": {
                  "amount": "100.00",
                  "currencyCode": "USD"
                }
              }
            ]
          }
        }
      ],
      "taxBreakdown": [
        {
          "taxCode": "XY",
          "taxAmount": {
            "amount": "100.00",
            "currencyCode": "USD"
          }
        }
      ],
      "totals": {
        "subtotal": "100.00",
        "taxes": "8.00",
        "fees": "20.00",
        "total": "128.00",
        "currencyCode": "USD"
      },
      "pricingTypeCode": "S",
      "pricingTypeName": "Manual",
      "pricingStatusCode": "A",
      "pricingStatusName": "Active",
      "hasValidPricing": false,
      "requestedTravelerType": "C08",
      "pricedTravelerType": "C08",
      "recordTypeCode": "PQ",
      "recordTypeName": "Price Quote",
      "recordId": "12"
    }
  ],
  "remarks": [
    {
      "type": "GENERAL",
      "alphaCode": "T",
      "text": "XXATW/"
    }
  ],
  "hotels": [
    {
      "itemId": "12",
      "confirmationId": "23428937429074",
      "hotelName": "Ilia Hotel and Luxury Suites",
      "address": {
        "street": "1230 Ellen Ave, apt 10",
        "city": "Dallas",
        "stateProvince": "TX",
        "postalCode": "75063",
        "countryCode": "US",
        "name": "John Smith",
        "freeText": "John Smith\n1230 Ellen Ave, Apt 10\nDallas, TX 75063\nUS\n",
        "cityCode": "DFW"
      },
      "checkInDate": "2019-07-09",
      "checkInTime": "15:00",
      "checkOutDate": "2019-07-19",
      "checkOutTime": "11:00",
      "corporateDiscountCode": 6878700,
      "leadTravelerIndex": 1,
      "room": {
        "roomType": "2 double beds",
        "quantity": 1,
        "description": "Deluxe Room, 2 Double Beds",
        "roomTypeCode": "100144834",
        "productCode": "SM3A00",
        "roomRate": {
          "amount": "100.00",
          "currencyCode": "USD"
        },
        "travelerIndices": [
          1
        ],
        "agencyCommission": {
          "commissionAmount": "25.00",
          "currencyCode": "USD",
          "commissionPercentage": "5.00"
        }
      },
      "isRefundable": false,
      "refundPenalties": [
        {
          "applicableFromDate": "2019-07-07T16:00:00Z",
          "applicableToDate": "2019-07-09T16:00:00Z",
          "penalty": {
            "amount": "100.00",
            "currencyCode": "USD"
          }
        }
      ],
      "refundPenaltyPolicyCode": "01D",
      "hotelStatusCode": "HK",
      "hotelStatusName": "Confirmed",
      "chainCode": "BY",
      "chainName": "Banyan Tree Hotels and Resorts",
      "propertyId": "100144834",
      "contactInfo": {
        "emails": [
          "travel@sabre.com"
        ],
        "phones": [
          "+1-555-123-4567"
        ],
        "faxes": [
          "+1-555-123-4567"
        ],
        "emergencyPhones": [
          "+1-555-123-4567"
        ]
      },
      "specialInstructions": "Need a wi-fi in the room.",
      "guaranteeTypeCode": 5,
      "guaranteeTypeName": "Credit card",
      "guaranteePaymentNote": "GVI4XXXXXXXXXXX1111EXP 01 25-HOTEL",
      "paymentPolicy": "DEPOSIT",
      "payment": {
        "subtotal": "100.00",
        "taxes": "8.00",
        "fees": "20.00",
        "total": "128.00",
        "currencyCode": "USD"
      },
      "numberOfGuests": 1,
      "associatedFlightDetails": {
        "arrivalAirlineCode": "AA",
        "arrivalFlightNumber": 123,
        "arrivalTime": "12:28",
        "departureAirlineCode": "AA",
        "departureFlightNumber": 123,
        "departureTime": "09:15"
      },
      "sourceTypeCode": 100,
      "sourceTypeName": "Sabre GDS"
    }
  ],
  "cars": [
    {
      "itemId": "12",
      "confirmationId": "843296421",
      "travelerIndex": 1,
      "vendorName": "National",
      "vendorCode": "ZE",
      "pickUpLocationCode": "DFW",
      "pickUpAddress": {
        "street": "1230 Ellen Ave, apt 10",
        "city": "Dallas",
        "stateProvince": "TX",
        "postalCode": "75063",
        "countryCode": "US",
        "name": "John Smith",
        "freeText": "John Smith\n1230 Ellen Ave, Apt 10\nDallas, TX 75063\nUS\n"
      },
      "pickUpDate": "2019-07-09",
      "pickUpTime": "13:00",
      "pickUpContactInfo": {
        "emails": [
          "travel@sabre.com"
        ],
        "phones": [
          "+1-555-123-4567"
        ],
        "faxes": [
          "+1-555-123-4567"
        ],
        "emergencyPhones": [
          "+1-555-123-4567"
        ]
      },
      "dropOffLocationCode": "DEN",
      "dropOffAddress": {
        "street": "1230 Ellen Ave, apt 10",
        "city": "Dallas",
        "stateProvince": "TX",
        "postalCode": "75063",
        "countryCode": "US",
        "name": "John Smith",
        "freeText": "John Smith\n1230 Ellen Ave, Apt 10\nDallas, TX 75063\nUS\n"
      },
      "dropOffDate": "2019-07-19",
      "dropOffTime": "12:00",
      "dropOffContactInfo": {
        "emails": [
          "travel@sabre.com"
        ],
        "phones": [
          "+1-555-123-4567"
        ],
        "faxes": [
          "+1-555-123-4567"
        ],
        "emergencyPhones": [
          "+1-555-123-4567"
        ]
      },
      "collectionAddress": {
        "street": "1230 Ellen Ave, apt 10",
        "city": "Dallas",
        "stateProvince": "TX",
        "postalCode": "75063",
        "countryCode": "US"
      },
      "collectionSite": {
        "id": "ABC123",
        "name": "TEST LOCATION",
        "phone": "8175551212"
      },
      "deliveryAddress": {
        "street": "1230 Ellen Ave, apt 10",
        "city": "Dallas",
        "stateProvince": "TX",
        "postalCode": "75063",
        "countryCode": "US"
      },
      "deliverySite": {
        "id": "ABC123",
        "name": "TEST LOCATION",
        "phone": "8175551212"
      },
      "isRefundable": false,
      "refundPenalties": [
        {
          "applicableFromDate": "2019-07-07T16:00:00Z",
          "applicableToDate": "2019-07-09T16:00:00Z",
          "penalty": {
            "amount": "100.00",
            "currencyCode": "USD"
          }
        }
      ],
      "carStatusCode": "HK",
      "carStatusName": "Confirmed",
      "vehicleTypeCode": "MBMR",
      "vehicleTypeName": "Two/Three Door",
      "numberOfVehicles": 1,
      "rateCode": "RCUD1",
      "distanceAllowance": "UNL",
      "guaranteePaymentNote": "GVI4XXXXXXXXXXX0008EXP 03 22-TEST CAR",
      "specialInstructions": "NON-SMOKING CAR PLEASE",
      "payment": {
        "subtotal": "100.00",
        "taxes": "8.00",
        "fees": "20.00",
        "total": "128.00",
        "currencyCode": "USD"
      }
    }
  ],
  "trains": [
    {
      "itemId": "12",
      "confirmationId": "76E220",
      "trainNumber": "822",
      "trainName": "Heartland Flyer",
      "vendorCode": "2V",
      "vendorName": "Amtrak",
      "operatingVendorCode": "2V",
      "operatingVendorName": "Amtrak",
      "fromStationCode": "FTW",
      "fromStationName": "Central Station",
      "toStationCode": "ATL",
      "toStationName": "Peachtree Station",
      "departureDate": "2019-07-10",
      "departureTime": "19:15",
      "arrivalDate": "2019-07-10",
      "arrivalTime": "23:10",
      "isRefundable": true,
      "trainStatusCode": "HK",
      "trainStatusName": "Confirmed",
      "payment": {
        "subtotal": "100.00",
        "taxes": "8.00",
        "fees": "20.00",
        "total": "128.00",
        "currencyCode": "USD"
      }
    }
  ],
  "cruises": [
    {
      "itemId": "12",
      "confirmationId": "XPCD8Q",
      "vendorCode": "PC",
      "shipCode": "RP",
      "shipName": "Royal Princess",
      "fromPortCode": "ANC",
      "toPortCode": "YVR",
      "departureDate": "2019-07-12",
      "departureTime": "16:00",
      "arrivalDate": "2019-07-15",
      "arrivalTime": "09:00",
      "numberOfGuests": 2,
      "cabinNumber": "C101",
      "cruiseStatusCode": "GK",
      "cruiseStatusName": "Confirmed"
    }
  ],
  "allSegments": [
    {
      "id": "12",
      "type": "FLIGHT",
      "text": "123",
      "vendorCode": "AA",
      "date": "2019-07-09",
      "time": "09:15",
      "locationCode": "ATL",
      "address": {
        "street": "1230 Ellen Ave, apt 10",
        "city": "Dallas",
        "stateProvince": "TX",
        "postalCode": "75063",
        "countryCode": "US",
        "name": "John Smith",
        "freeText": "John Smith\n1230 Ellen Ave, Apt 10\nDallas, TX 75063\nUS\n"
      },
      "startDate": "2019-07-09",
      "startTime": "09:15",
      "startLocationCode": "DFW",
      "startAddress": {
        "street": "1230 Ellen Ave, apt 10",
        "city": "Dallas",
        "stateProvince": "TX",
        "postalCode": "75063",
        "countryCode": "US",
        "name": "John Smith",
        "freeText": "John Smith\n1230 Ellen Ave, Apt 10\nDallas, TX 75063\nUS\n"
      },
      "endDate": "2019-07-09",
      "endTime": "12:28",
      "endLocationCode": "HNL",
      "endAddress": {
        "street": "1230 Ellen Ave, apt 10",
        "city": "Dallas",
        "stateProvince": "TX",
        "postalCode": "75063",
        "countryCode": "US",
        "name": "John Smith",
        "freeText": "John Smith\n1230 Ellen Ave, Apt 10\nDallas, TX 75063\nUS\n"
      }
    }
  ],
  "flightTickets": [
    {
      "number": "0167489825830",
      "date": "2019-07-01",
      "agencyIataNumber": "12344321",
      "airlineCode": "AA",
      "travelerIndex": 1,
      "flightCoupons": [
        {
          "itemId": "12",
          "couponStatus": "Printed",
          "couponStatusCode": "PR"
        }
      ],
      "allCoupons": [
        {
          "couponStatus": "Printed",
          "couponStatusCode": "PR",
          "itemId": "12"
        }
      ],
      "payment": {
        "subtotal": "100.00",
        "taxes": "8.00",
        "fees": "20.00",
        "total": "128.00",
        "currencyCode": "USD"
      },
      "ticketStatusName": "Issued",
      "ticketStatusCode": "TE",
      "ticketingPcc": "G7HE"
    }
  ],
  "payments": {
    "flightTotals": [
      {
        "subtotal": "100.00",
        "taxes": "8.00",
        "fees": "20.00",
        "total": "128.00",
        "currencyCode": "USD"
      }
    ],
    "flightCurrentTotals": [
      {
        "subtotal": "100.00",
        "taxes": "8.00",
        "fees": "20.00",
        "total": "128.00",
        "currencyCode": "USD"
      }
    ],
    "hotelTotals": [
      {
        "subtotal": "100.00",
        "taxes": "8.00",
        "fees": "20.00",
        "total": "128.00",
        "currencyCode": "USD"
      }
    ],
    "carTotals": [
      {
        "subtotal": "100.00",
        "taxes": "8.00",
        "fees": "20.00",
        "total": "128.00",
        "currencyCode": "USD"
      }
    ],
    "trainTotals": [
      {
        "subtotal": "100.00",
        "taxes": "8.00",
        "fees": "20.00",
        "total": "128.00",
        "currencyCode": "USD"
      }
    ],
    "formsOfPayment": [
      {
        "type": "CHECK",
        "cardTypeCode": "VI",
        "cardNumber": "4537156488578956",
        "cardSecurityCode": "123",
        "expiryDate": "2024-07",
        "cardHolder": {
          "givenName": "John",
          "surname": "Smith",
          "email": "john@smith.family.priv",
          "phone": "+1-555-123-4567",
          "address": {
            "street": "1230 Ellen Ave, apt 10",
            "city": "Dallas",
            "stateProvince": "TX",
            "postalCode": "75063",
            "countryCode": "US"
          }
        },
        "manualApproval": {
          "code": "12345",
          "requestDateTime": "2019-07-09T09:15:00Z",
          "expiryDateTime": "2019-07-09T09:15:00Z",
          "airlineCode": "AA",
          "amount": "100.00",
          "currencyCode": "USD"
        },
        "authentications": [
          {
            "secureAuthenticationValue": "ABC123455533533444455555678",
            "secureTransactionId": "ABCDEFGHI123456789012!.1234567890123",
            "issueCode": "AO",
            "resultCode": "OK",
            "cardNumberCollectionCode": "K",
            "channelCode": "MO",
            "electronicCommerceIndicator": "12",
            "exemptionTypeCode": "SC",
            "updatedDateTime": "2020-07-07T16:00:00Z",
            "mandateTypeCode": "NA",
            "merchantName": "TEST CREDIT CARD",
            "originalPaymentReference": "1234547839012345",
            "amount": "1234.56",
            "currencyCode": "USD",
            "tokenAuthenticationValue": "ABC3434334343556677487312567",
            "verificationResultCode": "PASS",
            "version": "120"
          }
        ],
        "extendedPayment": 12,
        "miscellaneousCreditCode": "PL189947",
        "numberOfInstallments": 4,
        "airlinePlanCode": "RG065",
        "installmentAmount": "100",
        "netBalance": "300.20",
        "virtualCard": {
          "customerAccountCode": "John",
          "agencyEmail": "john@smith.family.priv",
          "hotelFax": "+1-555-123-4567",
          "hotelName": "Ilia Hotel and Luxury Suites",
          "roomType": "2 double beds",
          "roomDescription": "Deluxe Room, 2 Double Beds",
          "rateAmount": {
            "amount": "100.00",
            "currencyCode": "USD"
          },
          "virtualCardCharges": [
            "Breakfast"
          ]
        },
        "agencyIataNumber": "129345738",
        "agencyAddress": {
          "street": "1230 Ellen Ave, apt 10",
          "city": "Dallas",
          "stateProvince": "TX",
          "postalCode": "75063",
          "countryCode": "US",
          "name": "John Smith",
          "freeText": "John Smith\n1230 Ellen Ave, Apt 10\nDallas, TX 75063\nUS\n"
        },
        "corporateId": "CC006",
        "companyAddress": {
          "street": "1230 Ellen Ave, apt 10",
          "city": "Dallas",
          "stateProvince": "TX",
          "postalCode": "75063",
          "countryCode": "US",
          "name": "John Smith",
          "freeText": "John Smith\n1230 Ellen Ave, Apt 10\nDallas, TX 75063\nUS\n"
        },
        "voucher": {
          "billingNumber": "1234567",
          "type": "FC"
        }
      }
    ]
  },
  "otherServices": [
    {
      "airlineCode": "AA",
      "chainCode": "BY",
      "vendorCode": "ZE",
      "travelerIndex": 1,
      "serviceMessage": "/CX-J674A0957C0"
    }
  ],
  "futureTicketingPolicy": {
    "ticketingPcc": "G7RE",
    "queueNumber": "55",
    "ticketingDate": "2019-07-09",
    "ticketingTime": "11:00",
    "comment": "TICKET BEFORE TUES"
  },
  "specialServices": [
    {
      "travelerIndices": [
        1
      ],
      "flights": [
        {
          "itemId": "12"
        }
      ],
      "code": "WCHR",
      "name": "Wheelchair/Passenger can walk up stairs",
      "message": "/PREPAID",
      "statusCode": "HK",
      "statusName": "Confirmed"
    }
  ],
  "retentionEndDate": "2024-01-30",
  "retentionLabel": "RETENTION DATE",
  "timestamp": "2020-10-28T11:11:21Z",
  "bookingSignature": "76c2817b178cc264fa44cf85df1da5fb9e1b963006b2339aa5edc09129415bba5fcf5bf91a5f",
  "request": {
    "confirmationId": "GLEBNY",
    "bookingSource": "SABRE",
    "givenName": "John",
    "middleName": "W",
    "surname": "Smith",
    "returnOnly": [
      "FLIGHTS"
    ],
    "extraFeatures": {
      "returnFrequentRenter": false,
      "returnFiscalId": false
    },
    "unmaskPaymentCardNumbers": false
  },
  "errors": [
    {
      "category": "BAD_REQUEST",
      "type": "REQUIRED_FIELD_MISSING",
      "description": "may not be null",
      "fieldPath": "someObject.someFieldName",
      "fieldName": "someName",
      "fieldValue": "field value"
    }
  ]
}
```
</details>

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










