# Overview

The following images describe the fail flow for creating and updating digital specimens in the processing service. There are three external services that can fail:

1. Handle Creation/Update
2. ElasticSearch indexing (partial or complete failure)
3. Kafka event publishing

In the event of a failure, the previous steps are rolled back, and the failed specimens are pushed to the Dead Letter Queue (DLQ). If a rollback fails, or if the DLQ fails, the specimen is logged and the errors should be addressed manually. 

ElasticSearch can either fail partially or completely. In the event of a partial failure, the failed specimens are rolled back, and the successful specimens are pushed forward through the workflow. 

# Creating Resources

[[https://github.com/DiSSCo/dissco-developers-documentation/blob/main/images/processingServiceErrorFlow-Create.png|Error flow for creating resources]]

# Updating Resources 

[[https://github.com/DiSSCo/dissco-developers-documentation/blob/main/images/processingServiceErrorFlow-Update.png|Error flow for updating resources]]

