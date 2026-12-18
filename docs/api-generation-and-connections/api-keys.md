---
sidebar_position: 2
title: API Keys
id: api-keys
description: "Create and configure API keys in DreamFactory to authenticate requests and control access to your APIs"
keywords: [API key, authentication, app configuration, DreamFactory API, access control, API security]
difficulty: "beginner"
---

# API Keys

## Creating an API Key

Next let's create an API Key, on the left navbar select **API Keys**:

<img src="/img/database-backed-api/api-key-navbar.png" width="400" alt="Creating an App Key for your DreamFactory API" />

Click the purple + button to create a new key. You are presented with the following form:

<img src="/img/database-backed-api/api-key-overview.png" width="800" alt="App Configuration Form" />

Let's walk through each field:

* **Application Name** and **Description**: The application name and description are used purely for human consumption, so feel free to complete these as you see fit.
* **Active**: This checkbox can be used to toggle availability of the API key, which is generated and presented to you when the application is saved.
* **App Location**: This field presents four options for specifying the application's location. The majority of users choose `No Storage Required` because the API key will be used in conjunction with a mobile or web application, or via a server-side script.
* **Assign a Default Role**: Use this field to assign the newly created role to your application. Click on the select box and choose the role.

Click **Save** button and the new API key is generated.

## API keys, default roles and user roles

The API key identifies the app a request comes through. The role used for a request is:

- with no signed-in user, the app's default role;
- with a signed-in user, the role assigned to that user for this app (under **Users**, the user's **Roles** list), otherwise the app's default role. A role assigned to a user for another app does not apply to this app.

An app's default role applies to every call made with its key, including calls without a session, so give an app a default role only when everyone who has the key may use it. The built-in `admin`, `api_docs` and `file_manager` apps have the same keys on every installation. See [Roles for each app](/Security/role-based-access#roles-for-each-app).
