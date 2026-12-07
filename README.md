# Dhaga – Full Stack E-Commerce Platform

Dhaga is a full-stack e-commerce web application built to provide a smooth online shopping experience. Users can browse products, view product details, add items to their cart, place orders, and complete payments using Razorpay.

The project uses **React** for the frontend, **Django REST Framework** for the backend, and **TiDB Cloud (MySQL-compatible)** for database management.

## Live Demo

- **Live Website:** https://dhaga-frontend.vercel.app/
- **Backend API:** https://dhaga.onrender.com/
- **Products API:** https://dhaga.onrender.com/api/products/

> **Note:** Razorpay is integrated in test mode. No real payments are processed. The backend is hosted on Render's free tier, so the first request after inactivity may take some time to respond.

## Features

- User registration and login
- JWT-based authentication
- Browse and view products
- Product categories and product details
- Product sizes and stock availability
- Add products to shopping cart
- Update cart quantities and remove items
- Checkout and order placement
- Razorpay test payment integration
- Payment verification
- Order history
- Order cancellation and stock restoration
- Django Admin dashboard
- Responsive user interface
- Product images and database integration

## Screenshots

### 1. Home Page

![Dhaga Home Page](docs/screenshots/home.png)

### 2. Product Details

![Dhaga Product Page](docs/screenshots/product.png)

### 3. Shopping Cart

![Dhaga Shopping Cart](docs/screenshots/cart.png)

### 4. Payment

![Dhaga Razorpay Payment](docs/screenshots/payments.png)

### 5. Orders

![Dhaga Orders Page](docs/screenshots/orders.png)

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| UI Framework | React-Bootstrap, Bootstrap |
| Routing | React Router |
| API Requests | Axios |
| Backend | Python, Django |
| API Development | Django REST Framework |
| Database | TiDB Cloud (MySQL-compatible) |
| Database Connectivity | PyMySQL |
| Authentication | JWT, SimpleJWT |
| Payment Gateway | Razorpay (Test Mode) |
| Frontend Hosting | Vercel |
| Backend Hosting | Render |
| Static Files | WhiteNoise |
| Production Server | Gunicorn |

## System Architecture

```text
          Customer
              |
              v
       React Frontend
          (Vercel)
              |
              | REST API Requests
              v
       Django REST API
           (Render)
              |
       +------+------+
       |             |
       v             v
   TiDB Cloud     Razorpay
   (Database)   (Test Payment)
```

## Deployment

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | TiDB Cloud |
| Payment Gateway | Razorpay Test Mode |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products/` | Retrieve all products |
| GET | `/api/categories/` | Retrieve product categories |
| POST | `/api/token/` | User login and JWT token |
| POST | `/api/token/refresh/` | Refresh JWT token |
| POST | `/api/orders/` | Create an order |
| GET | `/api/orders/` | Retrieve user orders |

*Note: Authentication and other endpoints may require valid JWT tokens.*

## Payment Integration

Dhaga integrates Razorpay in test mode for payment processing.

Payment flow:

1. Customer adds products to the cart.
2. Customer proceeds to checkout.
3. Backend creates a Razorpay order.
4. Customer completes the test payment.
5. Backend verifies the payment signature.
6. Order details are saved in the database.

> This application uses Razorpay test credentials. No real money is transferred.

## Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/Gauravprivate/dhaga.git
cd dhaga
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure your environment variables in a `.env` file.

Run migrations:

```bash
python manage.py migrate
```

Start the Django development server:

```bash
python manage.py runserver
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend will run on the local Vite development server.

## Environment Variables

Configure the required environment variables for the backend and frontend.

Example backend `.env` configuration:

```env
SECRET_KEY=your_django_secret_key
DEBUG=True

DB_NAME=dhaga
DB_USER=your_database_username
DB_PASSWORD=your_database_password
DB_HOST=your_database_host
DB_PORT=4000
DB_SSL_CA=path_to_your_ca_certificate

RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

Example frontend environment variable:

```env
VITE_API_URL=http://127.0.0.1:8000
```

**Important:** Never commit your actual `.env` file, database password, Django secret key, or Razorpay secret to GitHub.

## Project Structure

```text
dhaga/
│
├── backend/
│   ├── products/
│   ├── orders/
│   ├── users/
│   ├── media/
│   ├── certs/
│   ├── manage.py
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   └── assets/
│   ├── package.json
│   └── vite.config.js
│
├── docs/
│   └── screenshots/
│       ├── home.png
│       ├── product.png
│       ├── cart.png
│       ├── payments.png
│       └── orders.png
│
└── README.md
```

*The structure above highlights the main project folders.*

## What I Learned

While developing Dhaga, I gained practical experience in:

- Building a full-stack application using React and Django REST Framework
- Developing REST APIs
- Implementing JWT authentication
- Connecting Django with a cloud-hosted MySQL-compatible database
- Performing database operations and managing product data
- Integrating a payment gateway using Razorpay
- Handling orders, cart operations, and payment verification
- Deploying frontend and backend applications
- Debugging deployment, database, and API integration issues
- Using Git and GitHub for version control

## Future Improvements

- Product search and advanced filtering
- Wishlist functionality
- Product reviews and ratings
- Improved order tracking
- Admin analytics dashboard
- Email notifications
- Enhanced product recommendations

## Author

**Gaurav Sonawane**

- GitHub: https://github.com/Gauravprivate
- LinkedIn: https://www.linkedin.com/in/gauravsonwane21

---

**Dhaga – Full Stack E-Commerce Platform**

Built with React, Django REST Framework, and TiDB Cloud.