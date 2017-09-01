# Introduction
All data exchanged between the user, the simulation models and databases are mediated by a web API. Communication with the API occurs over standard HTTP methods and uses JSON as the message exchange format.  The web API uses basic authentication over a Secure Socket Layer (SSL), so each request requires user login information to be specified in the HTTP header.  The base Uniform Resource Locator (URL) of the web API is https://ofoot.wsu.edu/api/ and utilizes an internet media type of “application/json”.  All processes required to generate a farm’s carbon footprint can be accomplished using the web API.

# Getting started
Using the API requires a user account and a method to send and receive HTTP calls.  Create an account here: https://ofoot.wsu.edu/

