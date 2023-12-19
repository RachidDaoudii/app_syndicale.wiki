## Introduction

This documentation outlines the API endpoints and functionalities of our project, which is a system for managing the payment of syndicate dues for apartments.

# API Endpoints

## Authentication

### Register User

- **Method:** POST
- **Endpoint:** `/register`
- **Controller:** `addAuthController`
- **Description:** Register a new user.

### Login User

- **Method:** POST
- **Endpoint:** `/login`
- **Controller:** `getAuthByEmailController`
- **Description:** Log in a user using email and password.

## Client Management

### Get All Clients

- **Method:** GET
- **Endpoint:** `/clients`
- **Controller:** `getAllClientController`
- **Description:** Retrieve a list of all clients.

### Add Client

- **Method:** POST
- **Endpoint:** `/clients`
- **Controller:** `addClientController`
- **Description:** Add a new client.

### Delete Client

- **Method:** DELETE
- **Endpoint:** `/clients/:id`
- **Controller:** `deleteClientController`
- **Description:** Delete a client by ID.

### Update Client

- **Method:** PATCH
- **Endpoint:** `/clients/:id`
- **Controller:** `updateClientController`
- **Description:** Update client information by ID.

### Get Clients by Status

- **Method:** GET
- **Endpoint:** `/clients/status/:status`
- **Controller:** `getAllClientByStatusController`
- **Description:** Retrieve clients filtered by status.

### Get Client by ID

- **Method:** GET
- **Endpoint:** `/clients/:id`
- **Controller:** `getClientByIdController`
- **Description:** Retrieve client details by ID.

## Appartement Management

### Get All Appartements

- **Method:** GET
- **Endpoint:** `/appartements`
- **Controller:** `getAllAppartementController`
- **Description:** Retrieve a list of all appartements.

### Add Appartement

- **Method:** POST
- **Endpoint:** `/appartements`
- **Controller:** `addAppartementController`
- **Description:** Add a new appartement.

### Delete Appartement

- **Method:** DELETE
- **Endpoint:** `/appartements/:id`
- **Controller:** `deleteAppartementController`
- **Description:** Delete an appartement by ID.

### Update Appartement

- **Method:** PATCH
- **Endpoint:** `/appartements/:id`
- **Controller:** `updateAppartementController`
- **Description:** Update appartement information by ID.

### Get Appartements by Status

- **Method:** GET
- **Endpoint:** `/appartements/status/:status`
- **Controller:** `getAppartementByStatusController`
- **Description:** Retrieve appartements filtered by status.

### Get Appartement by ID

- **Method:** GET
- **Endpoint:** `/appartements/:id`
- **Controller:** `getAppartementController`
- **Description:** Retrieve appartement details by ID.

## Paiement Management

### Get All Paiements

- **Method:** GET
- **Endpoint:** `/paiements`
- **Controller:** `getAllPaiementController`
- **Description:** Retrieve a list of all paiements.

### Add Paiement

- **Method:** POST
- **Endpoint:** `/paiements`
- **Controller:** `addPaiementController`
- **Description:** Add a new paiement.

### Delete Paiement

- **Method:** DELETE
- **Endpoint:** `/paiements/:id`
- **Controller:** `deletePaiementController`
- **Description:** Delete a paiement by ID.

### Update Paiement

- **Method:** PATCH
- **Endpoint:** `/paiements/:id`
- **Controller:** `updatePaiementController`
- **Description:** Update paiement information by ID.

### Get Paiement by ID

- **Method:** GET
- **Endpoint:** `/paiements/:id`
- **Controller:** `getPaiementByIdController`
- **Description:** Retrieve paiement details by ID.

