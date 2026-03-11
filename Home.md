# Swiss Rental Housing Statistics Explorer

## Project Overview

The **Swiss Rental Housing Statistics Explorer** is a web application that allows users to explore and analyze statistical data about rental apartments in Switzerland.

Instead of displaying individual apartment listings, the application visualizes **aggregated housing statistics**, such as the number of apartments in a canton with specific characteristics like number of rooms, price range, living area, and year.

The goal of the project is to provide an **interactive data exploration tool** where users can search, filter, and analyze rental housing trends across Switzerland.

---

## Authors

This project was created by:

* **myasar@online.gibz.ch**
* **nmatic@online.gibz.ch**
* **bbirrer2@online.gibz.ch**

---

## Features

### Dashboard

The dashboard provides a quick overview of the dataset including:

* Total number of apartments
* Average rent
* Average apartment size
* Price per square meter
* Apartments per canton

This allows users to quickly understand the general rental housing situation in Switzerland.

---

### Search & Filtering

Users can explore the dataset using multiple filters:

* Canton
* Number of rooms
* Price range
* Apartment size
* Year

The search system allows users to explore specific housing categories and view how many apartments exist within those statistical combinations.

---

### Statistics

The statistics section visualizes housing data in an easy-to-understand format.
Examples include:

* Apartments by canton
* Apartments by number of rooms
* Price range distribution
* Year comparison

These visualizations help users identify trends in the Swiss rental market.

---

### Apartment Finder Quiz

The quiz helps users explore the dataset in a more interactive way.

Users answer questions about:

* Preferred canton
* Budget
* Number of rooms
* Apartment size
* Year

The application then calculates how many apartments match the selected criteria and displays the result.

If no apartments match the combination, the user receives a clear message.

---

### Favorites

Users can save interesting housing categories to their **Favorites** list.

This allows them to easily return to specific statistical categories they want to analyze further.

Favorites are stored locally in the browser.

---

### Comparison

Users can compare multiple housing categories side-by-side.

The comparison table shows differences in:

* Canton
* Rooms
* Price range
* Apartment size
* Year
* Number of apartments

This feature helps identify differences between housing markets across Switzerland.

---

## Technologies Used

The project was built using the following technologies:

**Frontend**

* HTML
* CSS
* JavaScript

**Framework**

* Bootstrap 5

**Libraries**

* JSON datasets for housing statistics

**Hosting**

* GitHub Pages

---

## Data Source

The application uses statistical housing data for Switzerland.

The dataset contains aggregated information about rental apartments categorized by:

* Canton
* Number of rooms
* Price category
* Apartment size
* Year

Each dataset entry contains a **count of apartments** that match the specific combination.

Example dataset entry:

Canton: Zürich
Rooms: 1
Price Range: under 400 CHF
Apartment Size: under 30 m²
Year: 1980

Number of Apartments: 8783

This means that **8783 apartments in Zürich in 1980 match these characteristics**.

---

## Project Structure

```
src
│
├── index.html
├── search.html
├── stats.html
├── quiz.html
├── favorites.html
├── compare.html
│
├── css
│   └── style.css
│
├── js
│   ├── config.js
│   ├── data.js
│   ├── utils.js
│   ├── search.js
│   ├── stats.js
│   ├── quiz.js
│   ├── favorites.js
│   └── compare.js
│
├── data
│   └── rental_data.json
```

---

## How to Run the Project

### Local Development

1. Clone the repository
2. Open the project folder
3. Open **index.html** in a browser

### OR

Go on: https://melihyasar25.github.io/SwissMietwohnungenStatistic/

Because the application uses JSON files, it is recommended to use a **local server**.

Example using VS Code Live Server.

---

### Deployment

The application is hosted using **GitHub Pages**.

Website URL:

https://melihyasar25.github.io/

---

## Conclusion

The **Swiss Rental Housing Statistics Explorer** demonstrates how statistical housing data can be transformed into an interactive web application.

The project allows users to explore rental housing trends in Switzerland through filtering, comparisons, and interactive tools.

---
