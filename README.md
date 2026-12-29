# RealEstate

A full-stack real estate marketplace where sellers list properties and clients browse, filter, save and rate them.

Built with **Next.js**, **Django REST Framework**, **PostgreSQL**, **Redis** and **Celery**, and run with **Docker Compose**.

## Screenshots

| Home | Dark mode |
| --- | --- |
| ![Home page](docs/screenshots/01-home-guest.png) | ![Home page in dark mode](docs/screenshots/08-home-dark.png) |

| Property details | Seller’s properties |
| --- | --- |
| ![Property details](docs/screenshots/05-property-detail.png) | ![My properties](docs/screenshots/09-my-properties.png) |

| Add property | Mobile |
| --- | --- |
| ![Add property form](docs/screenshots/10-add-property.png) | <img src="docs/screenshots/12-mobile-home.png" alt="Mobile home page" width="300"> |

## Features

**Visitors**
- Browse properties and filter by category, city, rooms, parking and rating
- View property details, photo galleries and seller profiles
- Register and log in

**Clients**
- Save properties to favorites
- Rate properties

**Sellers**
- Create a seller profile
- Add and delete properties, with multiple images
- Receive notifications about ratings and favorites

**Under the hood**
- JWT authentication with refresh tokens
- Redis caching for property lists and details
- Background notification emails with Celery (printed to the console in development)
- Light and dark themes

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16, React 19, Tailwind CSS 4, Day.js |
| Backend | Django 6, Django REST Framework, Simple JWT |
| Database | PostgreSQL 17 |
| Cache and message broker | Redis 8 |
| Task queue | Celery 5 |
| Containers | Docker Compose |

## Getting started

You need [Docker](https://docs.docker.com/get-docker/) with Docker Compose.

```bash
git clone https://github.com/Mehrabgb/django-nextjs-real-estate.git
cd django-nextjs-real-estate
docker compose up --build
```

Database migrations and demo data are applied automatically.

| Service | URL |
| --- | --- |
| Web app | http://localhost:3000 |
| API | http://localhost:8000 |
| Django admin | http://localhost:8000/admin/ |

### Demo accounts

| Role | Usernames | Password |
| --- | --- | --- |
| Seller | `seller1`, `seller2` | `Demo12345!` |
| Client | `client1`, `client2` | `Demo12345!` |

To use the admin panel, create a superuser:

```bash
docker compose exec backend python manage.py createsuperuser
```

To stop the app, run `docker compose down`. Adding `-v` also **deletes the database and uploaded media**.

## API overview

See [API_DOCUMENTATION.md](API_DOCUMENTATION.md) for details.

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/users/register` | Create an account |
| POST | `/users/login/` | Get JWT tokens |
| POST | `/users/logout/` | Log out |
| POST | `/users/token/refresh/` | Refresh the access token |
| GET | `/users/whoami/` | Current user profile |
| PATCH | `/users/create/seller` | Create a seller profile |
| PATCH | `/users/addprofileimage/` | Update profile image |
| GET | `/users/seller/info/<id>` | Public seller profile |
| GET, POST, DELETE | `/users/favorites/` | Manage favorites |
| GET | `/users/favoritesid` | IDs of favorite properties |
| GET, PATCH | `/users/notifications/` | List notifications or mark as read |
| GET | `/users/notifications/count` | Notification count |
| GET | `/properties/` | List and filter properties |
| GET | `/properties/detail/<id>` | Property details |
| GET | `/properties/myproperty` | Current seller’s properties |
| POST | `/properties/create/property` | Create a property |
| POST | `/properties/add/images/<id>` | Add property images |
| POST | `/properties/rate/<id>/<rate>` | Rate a property |
| DELETE | `/properties/delete/<id>` | Delete a property |

## Project structure

```
.
├── backend/
│   ├── backend/       # Settings, URLs, Celery
│   ├── properties/    # Listings, images, ratings, caching
│   ├── users/         # Auth, profiles, favorites, notifications
│   └── seed_data/     # Demo images
├── frontend/
│   ├── app/           # Pages (App Router)
│   ├── components/    # UI components
│   ├── actions/       # Server actions
│   └── data/          # Data fetching
└── docker-compose.yml
```

## Note

This setup is for local development only. Before deploying, move the secret key and database credentials into environment variables, turn off `DEBUG` and use a production server.
