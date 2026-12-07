# Ex04 Simple Calculator - React Project
## Date: 07.12.2026
## Name: Ahil Santo A
## Reg No: 212224040018

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM

### App.jsx
```jsx

import { useState } from 'react'
import './App.css'

function App() {
  const [display, setDisplay] = useState('0')
  const [previous, setPrevious] = useState(null)
  const [operator, setOperator] = useState(null)
  const [waitingForOperand, setWaitingForOperand] = useState(false)

  const handleNumber = (number) => {
    if (waitingForOperand) {
      setDisplay(number)
      setWaitingForOperand(false)
    } else {
      setDisplay(display === '0' ? number : display + number)
    }
  }

  const handleDecimal = () => {
    if (waitingForOperand) {
      setDisplay('0.')
      setWaitingForOperand(false)
    } else if (!display.includes('.')) {
      setDisplay(display + '.')
    }
  }

  const calculate = (first, second, op) => {
    switch (op) {
      case '+':
        return first + second
      case '-':
        return first - second
      case '*':
        return first * second
      case '/':
        return second === 0 ? 'Error' : first / second
      default:
        return second
    }
  }

  const handleOperator = (nextOperator) => {
    const inputValue = parseFloat(display)

    if (operator && !waitingForOperand) {
      const result = calculate(previous, inputValue, operator)

      if (result === 'Error') {
        setDisplay('Error')
        setPrevious(null)
        setOperator(null)
        setWaitingForOperand(true)
        return
      }

      setDisplay(String(Number(result.toPrecision(12))))
      setPrevious(result)
    } else {
      setPrevious(inputValue)
    }

    setOperator(nextOperator)
    setWaitingForOperand(true)
  }

  const handleEqual = () => {
    if (operator === null || previous === null) return

    const result = calculate(previous, parseFloat(display), operator)

    setDisplay(
      result === 'Error'
        ? 'Error'
        : String(Number(result.toPrecision(12)))
    )

    setPrevious(null)
    setOperator(null)
    setWaitingForOperand(true)
  }

  const handleClear = () => {
    setDisplay('0')
    setPrevious(null)
    setOperator(null)
    setWaitingForOperand(false)
  }

  const handleDelete = () => {
    if (display === 'Error' || waitingForOperand) {
      setDisplay('0')
      setWaitingForOperand(false)
    } else {
      setDisplay(display.length > 1 ? display.slice(0, -1) : '0')
    }
  }

  const buttons = [
    { label: 'C', type: 'clear', action: handleClear },
    { label: 'DEL', type: 'special', action: handleDelete },
    { label: '/', type: 'operator', action: () => handleOperator('/') },
    { label: '*', type: 'operator', action: () => handleOperator('*') },

    { label: '7', type: 'number', action: () => handleNumber('7') },
    { label: '8', type: 'number', action: () => handleNumber('8') },
    { label: '9', type: 'number', action: () => handleNumber('9') },
    { label: '-', type: 'operator', action: () => handleOperator('-') },

    { label: '4', type: 'number', action: () => handleNumber('4') },
    { label: '5', type: 'number', action: () => handleNumber('5') },
    { label: '6', type: 'number', action: () => handleNumber('6') },
    { label: '+', type: 'operator', action: () => handleOperator('+') },

    { label: '1', type: 'number', action: () => handleNumber('1') },
    { label: '2', type: 'number', action: () => handleNumber('2') },
    { label: '3', type: 'number', action: () => handleNumber('3') },
    { label: '0', type: 'number zero', action: () => handleNumber('0') },

    { label: '.', type: 'number', action: handleDecimal },
    { label: '=', type: 'equal', action: handleEqual },
  ]

  return (
    <main className="calculator-page">
      <div className="calculator">
        <div className="calculator-heading">
          <h1>Calculator</h1>
          <p>Simple React Calculator</p>
        </div>

        <div className="display" aria-live="polite">
          <span className="display-label">DISPLAY</span>
          <div className="display-value">{display}</div>
        </div>

        <div className="buttons">
          {buttons.map((button, index) => (
            <button
              key={index}
              type="button"
              className={`btn ${button.type}`}
              onClick={button.action}
            >
              {button.label}
            </button>
          ))}
        </div>

        <div className="calculator-footer">
          Built by Ahil Santo
        </div>
      </div>
    </main>
  )
}

export default App

```

### App.css

```css

.calculator-page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 25px;
  box-sizing: border-box;
  background: linear-gradient(135deg, #dbeafe, #ede9fe);
}

.calculator {
  width: 100%;
  max-width: 360px;
  padding: 25px;
  background: #ffffff;
  border-radius: 22px;
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
}

.calculator-heading {
  text-align: center;
  margin-bottom: 22px;
}

.calculator-heading h1 {
  font-size: 28px;
  margin: 0 0 5px;
  color: #1e293b;
  letter-spacing: 0;
  font-weight: 700;
}

.calculator-heading p {
  font-size: 14px;
  color: #64748b;
}

.display {
  background: #172033;
  padding: 18px;
  border-radius: 14px;
  margin-bottom: 20px;
  text-align: right;
  min-height: 75px;
  overflow: hidden;
}

.display-label {
  color: #94a3b8;
  font-size: 11px;
  letter-spacing: 2px;
}

.display-value {
  color: #ffffff;
  font-size: 34px;
  font-weight: 600;
  margin-top: 8px;
  overflow-wrap: anywhere;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}

.btn {
  min-height: 58px;
  border: none;
  border-radius: 12px;
  font-size: 21px;
  font-weight: 600;
  cursor: pointer;
  transition: 0.2s;
  background: #f1f5f9;
  color: #1e293b;
}

.btn:hover {
  filter: brightness(0.94);
  transform: translateY(-2px);
}

.btn:active {
  transform: scale(0.96);
}

.btn.operator {
  background: #dbeafe;
  color: #2563eb;
}

.btn.clear {
  background: #fee2e2;
  color: #dc2626;
}

.btn.special {
  background: #fef3c7;
  color: #b45309;
  font-size: 16px;
}

.btn.equal {
  grid-column: span 2;
  background: #2563eb;
  color: #ffffff;
}

.btn.zero {
  grid-column: span 2;
}

.calculator-footer {
  text-align: center;
  color: #94a3b8;
  font-size: 12px;
  margin-top: 20px;
}

@media (max-width: 400px) {
  .calculator {
    padding: 18px;
  }

  .btn {
    min-height: 52px;
  }

  .display-value {
    font-size: 28px;
  }
}

```
## OUTPUT

![alt text](outputnew.png)

## RESULT
The program for developing a simple calculator in React.js is executed successfully.