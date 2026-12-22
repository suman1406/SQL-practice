# SQL and Node.js Practice

A collection of MySQL and Express exercises centered on relational data and rendering database-backed user views.

## Repository layout

- Root `index.js` and `schema.sql`: main Express/MySQL exercise and schema.
- `views/`: EJS templates for listing, creating, editing and deleting users.
- `NodeSQL/`: an additional practice implementation with its own manifest, schema and views.

Both examples use Express, EJS, MySQL2, Faker and method-override. The root and nested app are separate examples; run only one at a time.

## Local development

Use an empty disposable MySQL instance. Review the corresponding `schema.sql`, create the database it expects and configure the connection in that example's `index.js` with your own credentials before running:

```bash
npm install
node index.js
```

For the nested example, first enter `NodeSQL/` and follow the same process. Setup was reviewed from source, not executed.

## Limitations

This is a learning exercise, not a secure user-management product. Avoid real user data. Before using it in any other setting, replace inline database credentials with environment-based configuration, parameterize database queries, and add authentication, authorization, validation and automated tests.
