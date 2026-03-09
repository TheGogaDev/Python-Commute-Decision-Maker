# Smart Commute Validator 🚗🚲

A Python-based decision engine that determines if a trip is feasible based on distance, weather conditions, and available transportation methods.

## 🚀 Key Programming Concepts
* **Chained Comparisons**: Using Python's ability to check ranges cleanly (e.g., `1 < distance <= 6`).
* **Logical Negation**: Using the `not` operator to check for zero values or inverse conditions.
* **Compound Conditionals**: Combining multiple requirements (distance, weather, and tools) to reach a single "True/False" output.
* **Prioritization Logic**: Using `elif` chains to ensure the most specific travel conditions are checked in the correct order.

## 💻 Logic Highlight: The Commute Filter
The script evaluates travel feasibility through a series of "gates":
1. **The Zero Check**: Ensures the distance isn't zero.
2. **The Walking Gate**: Short distance + good weather.
3. **The Cycling Gate**: Medium distance + bike availability + good weather.
4. **The Motorized Gate**: Long distance + car or ride-share access.

## 🛠️ How to Run
1. Clone this repository.
2. Run the script:
   ```bash
   python commute_logic.py
