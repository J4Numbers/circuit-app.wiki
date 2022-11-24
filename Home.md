# Circuit Application - Application

This is the application side of the circuit application (so called because this app is one half of a circuit which allows for a dev/test cycle between development and confirming that changes to the application do not negatively impact any existing functionality of the application).

The circuit app is a simple (ish) application which acts as an exemplar for how NodeJS web applications hang together - specifically a rather opinionated primer in how applications are structured within the Integration PDU for DWP.

The idea is that users should be able to study this application in their own time, and refer to it when looking at more complicated applications, as the general principals behind it are similar in other applications.

## How do I use this project?

The simplest way to use this project would be to split your journey into three phases:

1. Learn
2. Fix
3. Extend

A number of issues and larger feature ideas will be provided with this project that can be forked away for developers to try their hands against. They will vary from simple typos to more extensive changes such as adding a new subsystem or adding an alternative method for loading data into the web app.

The repository is very bare-bones by deliberate intention. The idea is to follow the TDD cycle where any changes you make should not impact the service from the point of view of the user (except in the case where brand new functionality is added). The preference for users should be to attempt to look up knowledge before asking for help from the designer.