# Wanderlust: Property Listing & Booking Platform

A full-stack app where customers browse and book properties and admins manage listings.

**Live:** https://airbnb2-gz7o.onrender.com/listings
> Hosted on a free tier, so the first load may take ~30 seconds.

## Demo

![Wanderlust Demo](./screenshots/demo.gif)

## Features
- Booking date-overlap detection (rejects clashing reservations)
- Role-based authorization: Admin and Customer
- Passport.js login with rate limiting (3 attempts/minute)
- Server-side pagination (9 listings per page)
- Image uploads (Cloudinary) and interactive maps (Mapbox)

## Tech Stack
Node.js, Express, MongoDB, Mongoose, Passport.js, EJS, Cloudinary, Mapbox

## How the overlap check works
A new booking is rejected if an existing booking for the same listing
starts before the new end date and ends after the new start date
(MongoDB date-range query).

## Run Locally
```bash
git clone https://github.com/Mansi-Kadam-1706/Wanderlust-
cd Wanderlust-
npm install
```
Create a `.env` file:
```
ATLASDB_URL=
SECRET=
CLOUD_NAME=
CLOUD_API_KEY=
CLOUD_API_SECRET=
MAP_TOKEN=
```
Then run `node app.js` and open http://localhost:8080

## Known Limitations / Next Steps
- No payment integration
  

## Author
Mansi Kadam · [LinkedIn](https://linkedin.com/in/mansi-kadam-597182371) 
