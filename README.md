# FoodLoop

FoodLoop connects food donors with organizations that can distribute surplus food.

Live demo: https://foodloop-drab.vercel.app/

## Database setup

The backend uses both databases:

- **MySQL** stores users and food requirements.
- **MongoDB** stores donations and reviews.

The API creates the `foodloop` databases and required tables/collections at startup. It seeds sample users and requirements in MySQL and donations and reviews in MongoDB. Existing MySQL records are preserved; sample MongoDB records are inserted only when their collections are empty.

### Prerequisites

- Node.js and pnpm
- A running MySQL server. The configured MySQL user must be allowed to create the database and tables.
- A running MongoDB server, or a MongoDB Atlas connection URI

### Run locally

1. Copy `.env.example` to `.env.local` and update the database credentials and URIs for your environment. Keep `.env.local` private; it is ignored by git.
2. Install dependencies:

   ```sh
   pnpm install
   ```

3. Start the API (it connects to both databases):

   ```sh
   pnpm api
   ```

4. In a second terminal, start the web app:

   ```sh
   pnpm dev
   ```

5. Open http://localhost:3000.

The API listens on `http://localhost:4000` by default. Next.js forwards `/api/*` requests to it. If you run the API elsewhere, set `FOODLOOP_API_URL` to its base URL (for example, `http://localhost:5000`) in `.env.local`.

### Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `4000` | API server port |
| `MYSQL_HOST` | `127.0.0.1` | MySQL server host |
| `MYSQL_PORT` | `3306` | MySQL server port |
| `MYSQL_USER` | `root` | MySQL username |
| `MYSQL_PASSWORD` | empty | MySQL password |
| `MYSQL_DATABASE` | `foodloop` | MySQL database name |
| `MONGODB_URI` | `mongodb://127.0.0.1:27017` | MongoDB connection URI |
| `MONGODB_DATABASE` | `foodloop` | MongoDB database name |
| `FOODLOOP_API_URL` | `http://localhost:4000` | API base URL used by the Next.js rewrite |

For MongoDB Atlas, set `MONGODB_URI` to the connection string provided by Atlas. Ensure special characters in credentials are URL-encoded.
