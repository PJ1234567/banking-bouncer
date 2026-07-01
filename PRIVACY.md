# Privacy notice

This is a **personal-use application** operated by Pieter-Jan Coppejans (`p.j.coppejans@gmail.com`) for read-only aggregation of his own Belgian bank accounts.

## What data is processed

- Account metadata (IBAN, owner name, product type, currency) from banks the account owner has explicitly consented to via PSD2.
- Balance snapshots and transaction records from the same accounts.

## Where the data is stored

Locally, on the account owner's personal computer, in an offline SQLite database. **No data is transmitted to any third party** other than Enable Banking (as the licensed PSD2 aggregator) and the bank itself.

## The bouncer page

The static HTML page hosted at [pj1234567.github.io/banking-bouncer](https://pj1234567.github.io/banking-bouncer/) performs a purely client-side redirect from the bank's OAuth callback (`https://.../?code=...&state=...`) to the local Python listener at `http://127.0.0.1:8765/callback`. It **does not read, store, log, or transmit** any part of the query string. Full source: [index.html](./index.html) - three lines of JavaScript.

## Data subjects

The only data subject is the operator (Pieter-Jan Coppejans). No other individuals' data is processed.

## Data retention

Data is retained locally until manually deleted by the operator.

## Contact

`p.j.coppejans@gmail.com`
