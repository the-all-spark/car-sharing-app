# Car Sharing API

## Description

A lightweight RESTful API built with Node.js, Express, and MongoDB (Mongoose) to manage a car sharing park.

## Getting Started (Docker)

### Prerequisites
Make sure you have [Docker Desktop](https://docs.docker.com/get-docker/) installed on your computer.
Launch Docker Desktop before running the application.

### Installation & Running

1. Clone the repository and navigate to the project root:
   
    `git clone https://github.com/the-all-spark/car-sharing-app.git`

    `cd car-sharing-app`  
   
2. Create `.env` file in the root of project and fill it with data (according to `.env.example` file)
   
3. Start the application using Docker Compose:
   
    `docker compose up -d --build`  
    
    This command spins up the Node.js application server and a MongoDB instance automatically.

4. Stop the application:
   
    `docker compose down`

To check logs use the following command:  
`docker compose logs -f api`

## Swagger

Swagger UI by default is available on http://localhost:3000/api-docs
   
## API Endpoints

### Cars

* `GET /api/cars`  
Get all cars.

* `GET /api/cars/in-use/low-fuel`  
Retrieves a list of all cars currently marked as 'In use' with a fuel level less than 1/4 of full tank.

* `GET /api/cars/reserved/unauthorized-card`    
Retrieves all cars that are 'Reserved' but the driver's credit/debit card hasn't been authorized.  
Returns: VIN, location, driver's first/last name, and driver's license number.

* `POST /api/cars/add`  
Adds a new car to the car sharing park.
Request body includes required fields: vin, registrationNumber, productionInfo.

* `PATCH /api/cars/update/:vin`  
Update a car by its VIN number.

* `PUT /api/cars/service-old-or-high-mileage`  
Set status to 'In Service' for any vehicle that meets _one of_ condition:
  * produced before 01/01/2017
  * or mileage is greater than 100000 km

* `PUT /api/cars/relocate-frequent`  
Updates the location of vehicles that meet _both_ condition:
  * have been booked more than 2 times 
  * and are neither 'In use' nor 'Reserved'.  
Sets location coordinates to: { longitude: 27.5442615, latitude: 53.8882836 }

* `DELETE /api/cars/delete/:vin`   
Removes a specific car from the database using its VIN (Vehicle Identification Number).

### Drivers

* `GET /api/drivers`  
Get all drivers.

* `POST /api/drivers/add`  
Add a new driver.

* `PATCH /api/update/:licenseNumber`  
Update a driver by licenseNumber.

* `DELETE /api/cars/delete/:licenseNumber`   
Remove a driver by license number.

### Bookings

* `GET /api/bookings`  
Get all bookings.

* `POST /api/bookings/book/:vin`  
Book the car by its VIN (create booking).

* `POST /api/bookings/unbook/:vin`  
Unbook the car by its VIN (finish the trip).

## Screenshots

Endpoints for `/api/drivers`
![screenshot](./src/assets/api_1_drivers.jpg "Endpoints for /api/drivers")

Endpoints for `/api/cars` and `/api/bookings`
![screenshot](./src/assets/api_2_cars_bookings.jpg "Endpoints for /api/cars and /api/bookings")

Schemas
![screenshot](./src/assets/api_3_schemas.jpg "Schemas")

Examples of request and responses' docs
![screenshot](./src/assets/api_ex_update-driver_request.jpg "Update a driver")
![screenshot](./src/assets/api_ex_update-driver_responses.jpg "Update a driver. Responses.")
