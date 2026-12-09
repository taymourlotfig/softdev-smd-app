# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

taymourlotfi-student

## Run with Docker

Copy the example configuration:

```bash
cp .env.example .env
```

Edit `.env` and replace `change-me` with your own database password.
Do not commit `.env`.

Start the application:

```bash
docker compose up --build
```

- Web page: http://localhost:8080
- API documentation: http://localhost:8000/docs

In another terminal, import the CSV once into the empty PostgreSQL database.
Replace `YOUR_PASSWORD` below with the password from `.env`:

```bash
DATABASE_URL=postgresql://ledger:YOUR_PASSWORD@localhost:5432/ledger uv run ledger import
```

Importing again adds the transactions again.

Stop and remove the containers:

```bash
docker compose down
```

The PostgreSQL data stays in the named volume `pgdata`.
Using `docker compose down -v` deletes that data.