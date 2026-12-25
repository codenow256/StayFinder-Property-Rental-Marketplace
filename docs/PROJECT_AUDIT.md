# StayFinder — Day 1 Repository Audit

## 1. Project Baseline
- Repository: StayFinder-Property-Rental-Marketplace
- Existing stack: Node.js, Express, EJS, MongoDB, Mongoose
- Authentication: Passport Local
- Image storage: Cloudinary
- Current architecture: Express application with routes, controllers and models

## 2. Existing Features
- [x] User registration and login
- [ ] Property listing CRUD (Read works; Create fails on geocoding)
- [ ] Listing image uploads (Blocked by listing creation failure)
- [x] Reviews
- [ ] Owner authorization (Unable to verify owner edit/delete due to creation failure)
- [x] Session management

## 3. Issues Identified
- [ ] package.json scripts reference index.js instead of app.js
- [ ] Review createdAt uses Date.now() instead of Date.now
- [ ] Authorization middleware needs null checks
- [ ] Controllers need consistent not-found handling
- [ ] Database connection and server startup need improvement
- [ ] Session configuration needs security review
- [ ] Missing image upload handling needs improvement
- [ ] Geocoding fetch in listing creation returns `"Access denied"` plain text, causing `res.json()` to throw `SyntaxError`
- [ ] User signup logs full user document (including password `salt` and `hash`) to console

## 4. Architecture Observations
- Routes handle incoming requests.
- Controllers coordinate request handling.
- Models define MongoDB schemas.
- Middleware handles authentication and validation.
- Business logic is not yet consistently separated into services.


## 5. Day 1 Test Results
- [x] Home page loads (`GET /` works)
- [x] Listings are displayed (`GET /listings` and category filters work)
- [x] Registration works (`POST /signup` creates user and logs in)
- [x] Login and logout work (`POST /login` and `GET /logout` work)
- [x] Listing details page opens (`GET /listings/:id` renders details, map, and reviews)
- [ ] Create listing works (Fails on `POST /listings` with `SyntaxError: Unexpected token 'A', "Access den"... is not valid JSON`)
- [ ] Edit listing works for owner (Not tested — blocked by listing creation failure)
- [ ] Delete listing works for owner (Not tested — blocked by listing creation failure)
- [ ] Image upload works (Not tested — blocked by listing creation failure)
- [x] Reviews work (`POST` and `DELETE` review routes work)
- [ ] Unauthorized listing modifications are blocked (Not tested — blocked by listing creation failure)


## 6. Tomorrow's Priorities
- Fix startup scripts (`package.json` pointing to `app.js`).
- Fix geocoding API request (`User-Agent` header / error handling) so listing creation works.
- Improve database connection handling.
- Fix controller and middleware bugs.
- Harden authentication and authorization (and remove sensitive console logs).
- Establish consistent error handling.

## 7. Baseline
- Application starts locally: Yes (`node app.js` on port 3000)
- MongoDB connection: Connected
- Main workflows tested: Completed (6/11 working; listing creation fails on geocoding)
- Baseline Git commit: 2dbe14b

Decided the final objective and aims for the project ad shipping to manager vijyashree A 
