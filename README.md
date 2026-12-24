# Budget app

A monthly budget tracker in plain JavaScript, HTML and CSS.

![Budget app screen](app-interface.png)

## Features

- Add income and expenses, each with a description and amount
- See your budget, total income and total expenses for the month
- See each expense as a percentage of income
- Delete entries

Entries are not saved, so refreshing the page clears them.

## Use it

Open `index.html` in a browser. There is nothing to install.

## Code

`app.js` has three modules:

| Module | Job |
|---|---|
| `budgetController` | Stores entries and calculates totals and percentages |
| `UIController` | Reads the form and updates the page |
| `controller` | Connects the two and handles events |
