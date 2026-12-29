# Stayora — Hotel Booking Website

Responsive hotel discovery and booking-request demo using HTML, CSS, and JavaScript.

## Run with Docker

1. Start Docker Desktop.
2. Open a terminal in this folder.
3. Build:

   `docker build -t stayora-hotel .`

4. Run:

   `docker run -d -p 8082:80 --name stayora-container stayora-hotel`

5. Open http://localhost:8082

If the container name is already in use, run `docker rm -f stayora-container` first.

## Included
- Responsive hotel discovery homepage
- Destination search and hotel-type filters
- Sample property cards, amenities, ratings, and nightly rates
- Booking request modal with guest details and date validation
- Demo confirmation

## Important
This is a front-end demo. Hotels, rates, ratings, and availability are sample data. Booking requests are not sent to hotels or saved to a server. It does not process payments or create real reservations. A production system needs a secure backend, database, verified inventory, booking management, and payment integration.
