# MetaPhoto high-level system design

## Content Index

## Description
This project is a photo library app called MetaPhoto in which the backend should be able to handle API requests and retrieve enriched data to an SPA project. 

## Objectives
* Create an API for fetching photo, user and albums data, based on filters.
* The data should be consumed from an internal API, then retrieve the data enriched, paginated and filtered.
* Consume the created API from an SPA, to visualize the photos and its existing metadata, using pagination. 

## Assumptions
* The API will be created using REST
* The SPA doesn't need to be protected by credentials

## Proposal
The backend will run in a Lambda Function to consume the internal API, and the api gateway will fire the function.
The SPA, since it doesn't need SSR could be served from an S3 bucket, 

<img width="1374" alt="MetaPhoto" src="https://github.com/user-attachments/assets/7675d7df-582f-464d-8578-2c318d64bc97">
