_Learn more about the Get Booking Method -one of the Sabre Management APIs- to better understand the Sabre Booking Management scope._

# Overview
The Get Booking Method is designed to gather relevant data from Sabre Passenger Name Records (PNRs) and Sabre Orders to provide a prompt, consolidated, and unified response to a user’s request about the Sabre reservation. Get Booking Method displays responses formed from a unified perspective based on the information collected and analysed about the user.

# Technical Overview
When a user makes a request about Sabre reservations, the Get Booking Method executes internal calls to the Sabre PNRs and Orders to collect relevant information about the user, validate the user, and display a unified response targeted at the user’s need. 

Get Booking Method adequately analyses information from a `source supplier/vendor system`. It validates the source/user identity by analysing information such as the `confirmationId` and user's `Surname` and presents a holistic view of Sabre reservations. Depending on the request the user enters, Get Booking also executes calls to other Sabre domains like Pricing, Ticketing and so on. 

For example, a user wants to perform a basic request concerning the travel ticket and enters the question “Can I change my travel ticket?” Get Booking Method executes calls to Sabre Orders, especially the Ticketing and Pricing domains to provide the user with a unified but adequate response. 

# Purpose
The purpose of this method is to streamline access to Sabre reservation details and facilitate a more efficient and travel-oriented user experience.


# Why Use Get Booking?
1. Get booking is more than just an API that gathers and analyzes information from Sabre PNRs and Orders. Its responses are not limited to information from these two. Depending on the user’s request. Get Booking calls other Sabre domains to gather and analyse information that is not stored in the Sabre PNR and provide a consolidated and adequate response to the user’s request.
2. Get Booking Method makes the booking process very easy by executing internal calls to relevant domains (such as Sabre PNRs and Orders) to gather specific information relevant to a user’s request.
3. With the Get Booking Method, there is no need for individual/granular APIs because responses are streamlined and specific.
4. Get Booking simplifies the process of getting information on Sabre reservations. It retrieves reservations in a stateless way. 

# How It Works

Here are three basic steps the Get Booking performs to generate a response to a user’s request.

![](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Flowchart.drawio#RzVZNb9swDP01wU4rZNlZk%2BOatNuhAYpmwLqjZjGxOtkyZDm29%2BtHxfJX1KDdBmzxxeIzRZHvUYRn4SqtP2mWJxvFQc4o4fUsXM8oDYIwwpdFmha5joIW2GvBndMAbMVPcCBxaCk4FBNHo5Q0Ip%2BCscoyiM0EY1qrauq2U3J6as724AHbmEkf%2FSq4SVp0MScD%2FhnEPulODoj7krLO2QFFwriqRlB4OwtXWinTrtJ6BdKS1%2FHS7rs787VPTENm3rLhvtqsn5c3PI6S%2B2bHCf3ylL53UQ5Mlq7gRzBawAE5p6QsQL%2BzC5HtlMaKhMpcMabpGMK6crs0x9dNlQgD25zFFquwKRBLTCrRCnBZGK1%2B9FRSi7Sak6tg6ZIBbaA%2BW2XQc4dNByrFfBt06TZEju6u35xZDeL1EiUj4T7MXc%2B4ftn3kQdKceFY%2FQ2GQ4%2FhFZPSkqpBwoFhWXg7VMpEVlw4t3RxYdwG1CN3g6RQ8ghFKc2l8xnRC%2BMz9JvVoxAy%2FtHOVbRiyYpCxFPStCozDvYUghbI70dXy5PAqWqhWpgn52zX346Ezp21rrud1mhGxgNogWWCdlibGXBvfp%2FQj9mrUsfw2hT0ZRrpMH9Bhg7De4yT8TBN4yVt3AkPShwvfXer5tMuCAidhmjTd7vGA%2F400OI0UHB1vViOnmlcw%2FQejBcX1WXNyC23DoXXWz1Pf9Fu0T9ot7e2yf%2BSP%2FRUI38m%2F%2Bk08QKd0ft1NdEcflNa9%2BFnL7z9BQ%3D%3D)




