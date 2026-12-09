<div align="center">

# Mali Bakery Ordering System

A Java desktop point-of-sale app for a bakery in Pekan, Pahang: pick items, calculate the bill and print a receipt.

<img src="https://skillicons.dev/icons?i=java" alt="Java" />

</div>

## Overview

Mali Bakery Ordering System is a Java Swing app built in NetBeans. Staff log in, browse the bakery's menu with photos and prices, choose quantities and get the subtotal, tax and total straight away. The order is then printed as a formatted receipt with the date and time.

## Features

- **Login screen** with show and hide password toggle.
- **Home page** introducing the bakery and its best sellers.
- **Order dashboard** with pastries and buns such as croissants, egg tarts, cinnamon rolls, macarons and Danish pastries, each with a photo and price in RM.
- **Bill calculation:** subtotal, tax and total update from the selected items and quantities.
- **Receipt:** a formatted receipt with item names, prices, quantities, date and time, printed through the system print dialog.
- **Reset** to clear the order and start again.

## Tech stack

| Area | Tools |
| :--- | :--- |
| Language | Java 17 |
| Interface | Java Swing, NetBeans GUI Builder (AbsoluteLayout) |
| IDE | Apache NetBeans |

## Getting started

> This repository holds the compiled build (`.class` files and images). The Java source files are not included.

### Prerequisites

- Java 17 or later
- `AbsoluteLayout.jar` from Apache NetBeans (used by the NetBeans GUI Builder)

### Run the app

```bash
git clone https://github.com/siddiqrossli/Mali-Bakery-Ordering-System.git
cd "Mali-Bakery-Ordering-System/MALI BAKERY/build/classes"

# Windows
java -cp ".;path/to/AbsoluteLayout.jar" cafe.Login

# macOS / Linux
java -cp ".:path/to/AbsoluteLayout.jar" cafe.Login
```

## Project structure

```text
MALI BAKERY/build/
├── built-jar.properties
└── classes/
    ├── cafe/
    │   ├── Login.class       # Login window
    │   ├── Home.class        # Welcome page and best sellers
    │   └── Dashboard.class   # Menu, bill calculation and receipt
    └── images/               # Product photos, logo and icons
```

## Author

**Muhamad Siddiq Rossli** · [Portfolio](https://siddiqrossli.vercel.app/) · [GitHub](https://github.com/siddiqrossli)
