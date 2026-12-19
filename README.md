# Temperature Converter

A JavaScript project that converts temperatures between Celsius and Fahrenheit and formats the results for display using reusable functions.

## Project Page URL
https://roadmap.sh/projects/js-temperature-converter

## Project Structure
- index.js - Main JavaScript file containing the conversion and formatting functions.
- index.html - HTML file used to run/view the project in the browser via Live Server.

## Functions Overview

### celsiusToFahrenheit(celsius)
Converts a temperature from Celsius to Fahrenheit and returns the result as a number.
- Formula: (celsius * 9) / 5 + 32

### fahrenheitToCelsius(fahrenheit)
Converts a temperature from Fahrenheit to Celsius and returns the result as a number.
- Formula: ((fahrenheit - 32) * 5) / 9

### formatTemperature(value, unit)
Formats the converted temperature into a display string (e.g., "77 F" or "20 C").

## Prerequisites
- [Node.js](https://nodejs.org/) installed on your machine (to run the script in the terminal), OR a web browser with Live Server.

## How to Run the Project

1. Clone the repository:
   `bash
   git clone https://github.com/ghazalmirzaeicreator/temperature-converter.git
