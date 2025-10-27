### GET /api/users
- Description: Get list of users
- Query params: ?page=1&limit=20
- Response:
{
  "data": [
    { "id": 1, "name": "Alice", "email": "alice@example.com" }
  ],
  "meta": { "page": 1, "total": 10 }

}
# clone
git clone https://github.com/yourname/angularjs-sql-integration.git
cd angularjs-sql-integration

# backend
cd backend
npm install
cp .env.example .env   # set DB credentials
npm run migrate        # run SQL migrations (if included)
npm start

# frontend
cd ../frontend
npm install
# serve on port 4200 (or use simple http server)
npm start

