## Zipcodes API

**https://www.zip-codes.com/zip-code-api.asp?gclid=Cj0KCQjw0PTXBRCGARIsAKNYfG0cN32Vo4tj6qb4cbPu2dngEzlbCu3b4WIeqaTsw5Q5cshBNI-qnlsaAtEHEALw_wcB**

**Introduction:**
A RESTful API implemented was a zip code api provided by www.zip-codes.com. The site features a handful of useful zip code API's to be used, but the API that our team specifically used was the "ZIP Code Radius Finder" which retrieves zip codes based on a zip code and radius input. For our needs, the API was used when requesting for tutors, allowing the student to enter a zip code and radius as part of the request process when requesting for a tutor. 

When using this zip code api, we stored the zip code and radius input in our database, as well as all the zip codes within the radius of that input. Doing so would allow for less API calls if a user was using a zip code and radius input that was already previously made by another user.

**Datasheer, LLC ZIP Code API Terms of Service Agreement**
limitations on use related to the Datasheer API:
* Caching Data. No Data is permitted to be cached.
* Secure Storage Measures. All Data should be stored and served using strong encryption.
* Delete at User Request. You must delete all Data you have collected from a Datasheer user upon request by that user, and when the Datasheer user de-authorizes your Application or closes his or her account with you. Similarly, when a team stops using your Application, you should delete all Data obtained from that team. The restrictions of this Section do not apply to Data that Datasheer users also provide directly to you and that is separately entered or uploaded to you by the user of your Application.
* Deletion at Termination. If we terminate your use of the Datasheer API for any reason, then you must permanently delete all Data and any other information that you stored pursuant to your use of the Datasheer API, except when doing so would cause you to violate any law or obligation imposed by a governmental authority. This provision does not require a Datasheer user to delete Data stored in Datasheer if the Datasheer user is prohibited from accessing the Datasheer API.
* No Other Storing. You may not copy or store any Data or capture or store any information expressed by the Data (such as hashed or transferred data), except to the extent permitted by this API TOS.

## PayPal API


**https://developer.paypal.com/docs/classic/products/adaptive-payments/**

**Introduction:**
One of the APIs was the PayPal API, specifically their Adaptive Payments API. Their Adaptive Payments API was the best solution to fit within our modeling scheme. The API can be used in many different ways, from paying one business to paying multiple businesses and splitting the payment based on a percentage. For our particular solution, Adaptive Payments API allowed us to set up a transaction for a student to pay a tutor for their service.

In order to reach this step, a student would request a tutor. Once a tutor has accepted their request, the two individuals would have a tutoring session. Once the tutoring session is over, the student can login to their account and pay the tutor for their service. When a student clicks “Pay Now”, it will generate a ‘paykey’ which is used to generate a transaction and be used to navigate to PayPal. The cost of the session will vary based on the tutor’s hourly rate and the length of the tutoring session. Once the tutoring session is paid for, the payment is stored in the database and a student and tutor can view the payment in their “My Payments” tab. Because the Adaptive Payments API is being used in a development/sandbox environment, there are no fees involved with the transactions.

The Adaptive Payments API is being used every instance a students pay a tutor. It generates a ‘paykey’ (value that is used to identify a payment) in order to redirect the user to PayPal’s website to fulfill the transaction. It also calls the API to grab the payment details (PaymentDetails is an API reference of Adaptive Payments).

**Summary of PayPal Terms:** In order to be a developer that uses PayPal’s sandbox environment, the developer must agree and follow the terms of service. Because our development team worked in the sandbox environment only, the terms of service for the team to abide by was much shorter. Since the team member, Syed, had worked on the PayPal API, he had to have a PayPal account in good standing, which is one of the major requirements. The security of the web application was important, so PayPal had the requirements which that the team could not “sell, transfer, sublicense, or disclose your App ID, API Credentials or other PayPal Account credentials to any third party” (PayPal Terms of Service). None of the data that was used in testing could be real. All data was non-live, anonymous data. In addition, no malicious bots or spiders could be used in conjunction with PayPal’s sandbox environment. Furthermore, there has been a User Agreement that users will read before registering with the web application. If the user agrees, this will ensure that the web application is allowed to make an API call or store PayPal user information with the consent of the user. In regards to the transaction between a student and tutor, the amount sent/received must “flow directly from the Buyer's PayPal Account to the Seller's PayPal Account” (PayPal Terms of Service). These were the major requirements necessary to follow in the sandbox environment of PayPal.
****