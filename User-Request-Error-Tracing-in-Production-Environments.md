## Introduction

One of the benefits of SWODLR being asynchronous microservice based is also one of the features which may make it harder to trace down execution errors within production environments. To help with this, SWODLR has a few different ways to help operators traceback user requests in the system back to the logs that are associated with that request.

## Prerequisites

To start, a user should provide an operator with a product ID that is associated with their specific request. This ID is a UUID which can either be found within SWODLR-UI or the SWODLR API. With this ID now known, operators can now investigate CloudWatch log groups further to find where errors have occured.

Example Product ID: `2b8dc090-a4d2-4e33-9f1d-4cdbe713b878`

## Execution Flow

SWODLR's user request flow several stages detailed in the table below. Next to each step is a description of the step and the log groups which should be searched first in a tracing of a user request.

| Stage      | Explanation                                                                                                                                                                                                                | Log Groups                                                                                                                                               |
|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| NEW        | A user's request has just been received and is now being queued for execution                                                                                                                                              | service-swodlr-uat-raster-create-bootstrap                                                                                                               |
| GENERATING | A user's request is now executing on the SDS and a product is being generated                                                                                                                                              | service-swodlr-uat-raster-create-submit_evaluate<br>service-swodlr-uat-raster-create-submit_raster<br>service-swodlr-uat-raster-create-wait_for_complete |
| READY      | A user's request has finished generating and is now awaiting publishing                                                                                                                                                    | service-swodlr-uat-raster-create-wait<br>_for_complete<br>service-swodlr-uat-raster-publish_data                                                         |
| ERROR      | An error occurred during product generation; the user should be given some basic information about this error.<br>If the error was caused by the SDS, no further tracing can be performed on the SWODLR end of the system. | service-swodlr-uat-raster-create-submit_evaluate<br>service-swodlr-uat-raster-create-submit_raster<br>service-swodlr-uat-raster-create-wait_for_complete |
| AVAILABLE  | The product is now available for downloading                                                                                                                                                                               |                                                                                                                                                          |

## Efficiently Tracing Errors

SWODLR API provides timestamps at which every status within the system is updated. Combining this data with AWS's Log Group filtering allows operators to efficiently search through logs. For example, let's say that there's a user who's product has generated an error within the system 