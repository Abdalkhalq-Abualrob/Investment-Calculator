nvestment Calculator (Signals Based) 💰
A modern, high-performance investment calculator built with Angular using Signals for reactive state management. This application allows users to project their financial growth through compound interest with a real-time, year-by-year data breakdown.

🚀 Features
Signals-Driven Reactivity: Leverages Angular Signals for efficient, fine-grained state updates and optimized change detection.

Real-time Calculations: Instantaneous investment projections as data changes.

Detailed Financial Table: Displays annual investment value, yearly interest, total interest, and total capital.

Modern UI: Clean, dark-themed interface with responsive input fields.

🛠️ Built With
Framework: Angular (Latest Version)

State Management: Angular Signals (signal, computed)

Language: TypeScript

Styling: CSS3 (Scoped components)

💡 Technical Highlights
Unlike traditional change detection, this project utilizes Angular Signals to:

Manage Inputs: Store user data in writable signals.

Derived State: Use computed signals to automatically recalculate the investment table whenever the input signals change.

Performance: Minimize unnecessary re-renders by notifying Angular exactly which parts of the UI need updating.

💻 Getting Started
Prerequisites
Node.js (LTS version)

Angular CLI (npm install -g @angular/cli)

Installation & Setup
Clone the repository:

Bash
git clone https://github.com/your-username/investment-calculator.git
Install dependencies:

Bash
npm install
Run the application:

Bash
ng serve
Open http://localhost:4200/ in your browser.

📊 Calculation Logic
The app processes the following variables to generate the report:

Initial Investment: The starting capital.

Annual Investment: Fixed yearly contribution.

Expected Return: Annual interest rate (%).

Duration: Investment period in years.
