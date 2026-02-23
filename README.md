# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## Supabase integration

This project can use Supabase for authentication and storage. Add the following variables to a `.env` file at the project root (see `.env.example`):

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

Install the JS client and run the dev server:

```bash
npm install @supabase/supabase-js
npm run dev
```

Database migrations and RPC
---------------------------

I added example SQL files under `supabase/migrations/create_tables.sql` and `supabase/functions/book_parking.sql`.

- `create_tables.sql` creates `profiles`, `parking_lots`, and `bookings` tables and useful indexes.
- `book_parking.sql` exposes an RPC `book_parking(...)` which performs an atomic availability check, decrements `available_slots`, and inserts a booking within a transaction.

To apply them:

1. Open your Supabase project -> SQL Editor.
2. Run the contents of `supabase/migrations/create_tables.sql`.
3. Run the contents of `supabase/functions/book_parking.sql` (this creates the function).

RPC usage example (from client):

```sql
SELECT * FROM book_parking('parker-uuid', 'lot-uuid', '2026-02-24 10:00:00+00', '2026-02-24 12:00:00+00', 100.00);
```

Security note: the function is created `SECURITY DEFINER` for convenience. For production, review Row Level Security (RLS) and adjust function privileges and policies so only authorized users can execute it.

Row Level Security (RLS)
-------------------------

I added an example RLS policy file at `supabase/policies/rls.sql`. It contains:

- Enabling RLS for `profiles`, `parking_lots`, and `bookings`.
- Policies that allow:
	- users to manage only their `profiles` rows,
	- owners to insert/update/delete their `parking_lots`, and public (anon) to select active lots,
	- parkers to insert/select their `bookings`, and owners to view bookings for their lots.
- A `GRANT EXECUTE` statement for the `book_parking` RPC to `authenticated` role.

To apply RLS policies:

1. Open Supabase -> SQL Editor.
2. Run the contents of `supabase/policies/rls.sql`.
3. Verify behavior with test users and adjust per your security requirements.

Important: `book_parking` is created as `SECURITY DEFINER` to allow it to modify multiple tables atomically.
Review the function owner and consider creating a dedicated function owner role, or use stricter grants for production.


