# CommonBike - Open source bike sharing

We are on a mission to create open bike sharing. CommonBike is able to connect to electronic (bluetooth) bike locks so people can unlock bikes with their phone. CommonBike can also be used in a staffed situation where an employee hands over the bike (or bike key).

Go to [common.bike](https://common.bike) for a live demo and click "Hoe werkt dit" to reach our [Project website](http://commonbike.com) mainly in Dutch unfortunately. [E-mail news letter December 2016](http://eepurl.com/cl8DQL)

We currently work on an MVP (Minimal loveable product). We will start to try and use CommonBike with 100 users at a [few location in Leiden and The Hague](https://drive.google.com/open?id=1nfszOoBFlvrjoZUPaJHJ1Durnsk&usp=sharing) soon. You can sign up for this trial now on [common.bike](https://common.bike).
 
We also develop [open source bike-lockers](Bike-locker) to park your bike securely.

We hope you will help you us with the development. We use [GitHub issue tracker](https://github.com/CommonBike/commonbike-site/issues), Slack and Trello, 

## Contents

- [Road map](#1-road-map)
- [Architecture](#2-architecture)
- [How Common.Bike works] (#3-how-commonbike-works)
- [Development](#4-development)
- [How to contribute](#5-how-to-contribute)
- [Future plans](#5-future-plans)



## 1. Road map

1. Create an MVP for the staffed situation (to be finished December 2016)
2. Try-out with 100 people (you can sign up) (December 2016 - February 2017)
3. Add a connection for the AXA e-lock so people can unlock the bike with their phone
4. Improve and add functionality with the community

### Flow + design

**Main flow for MVP**
* Person signs up with Google-, Twitter- or Github account. Or signs up with e-mail + password.
* Administrator authorizes Person to use the service
* Person chooses a location "Waar wil je fietsen?"
* Person picks a bike from the list available bikes on that location.
* Person confirms he wants to book the bike now.
* The bike is waiting for him. He shows his digital reservation to the employee at the bike location and he is ready to go.

The design of this main flow can be viewed in [design pdf](https://github.com/CommonBike/wiki/blob/master/images/COM.001_app_commonbike_01%20(1).pdf)

More information about the design: [CommonBike Design style guide](Design-style-guide)

## 2. Architecture

### Software
Backend: NodeJS, ...
Frontend: JavaSript, React, ... 

### Data structure - main objects
* **Person**: Natural persons and legal persons (organizations)  who want to use bike sharing. A person has a status: [new] [active] [ended] [blocked]. Status [active] is required to use the full service.
* **Contract:** A person needs a contract to use bikes. The contract defines the relationship between the person and the (membership)provider. Each contract has a ContractOwner (a Person) wich is responsible for all users on his contract. He is responsible for the payment. A contractOwner can invite other persons on his contract to use the service. For example a company who allows staff to use the bikes or family members biking together on one contract. A contract has an ContractType.
* **ContractType** defines the  fleets of resources [fleets] Persons may use. ContractType also defines the rates (price of bike use).
* **Fleet** is a collection of resources (bikes). A resource is in (exactly) one fleet.
* **Resource** is an item that is for rent (bike).
* **Location** is a spot where bikes can be.
![structure](https://github.com/CommonBike/wiki/blob/master/images/Commonbike%20data%20structuur.jpg)

### Roles
* member
* admin
* provider 

## 3. How Common.Bike works

### Introduction

The CommonBike app is easy to use for every user. If you want a bike you just open the app and check in on the nearest one. If you want to rent or share your bike you simply add your bike and people will start to use it.

### User App

### Admin App 

The admin app makes it possible to manage bikes and provider locations. If you are logged in, you can:

- Go to common.bike/admin
- Place `admin/` before your path to edit a page. Examples:
  - common.bike/**admin/**location
  - common.bike/**admin/**location/:locationId
  - common.bike/**admin/**bike/:bikeId

## 4. Development

see [CommonBike site readme](https://github.com/CommonBike/commonbike-site/blob/develop/README.md)
Read [deployment instructions](https://github.com/CommonBike/commonbike-site/blob/develop/DEPLOY.md)

### Setting up the development environment
Get the code. Clone the git repository and check out the latest release  to be continued .. ...



## 5. How to contribute
CommonBike is 100 % open source. Everything is owned and maintained by the CommonBike community.
You are welcome to join and we hope you can contribute.

We use several channels to communicate about the development:

- Github is where we keep all our results
- Trello is our scrum board
- We use Slack for project communication

We organize hackatons en meetups for community members to meet each other in real live and to party. We organise this with [permanent future lab](https://permanentfuturelab.wiki/wiki/Permanent_Future_Lab_Wiki), [Seats2meet](https://seats2meet.com) and [Permanent beta](http://www.permanentbeta.nl).

See **[How to participate](How-to-participate)** for all information about the ways you can participate.

## 6. Future plans


Play video to see an example:
[![Video of open](http://payload303.cargocollective.com/1/16/517149/8369462/open-bike-press_670.jpg)](https://youtu.be/0ZEWwDPVnrg)
