# jest — Unit testing framework
## Overview: 
Unit testing is a software testing method by which individual units of source code, such as functions, methods, and class are tested to determine whether they are fit for use. Intuitively, one can view a unit as the smallest testable part of an application.

## Test Fixture: 
A test fixture is a fixed state of a set of objects used as a baseline for running tests. The purpose of a test fixture is to ensure that there is a well known and fixed environment in which tests are run so that results are repeatable.

## Test Case:
A test case is a set of actions performed to verify a specific feature or functionality of your software application. A test case contains test steps, test data, prerequisites, postconditions made for specific test situations to verify any requirements.

## Test Suite:
 A test suite, commonly known as a validation suite, is a collection of test cases used to test a software program to show that it contains certain behaviors.

## Test Runner:
A test runner is a component that performs tests and provides results to the user. Runner may use a graphical interface, a textual interface, or return a special value to indicate test results.
Usage:
*	Import Testing
*	Test folder start with components/button
*	Test name must start with  __test__ .
*	From terminal run command npm test.
Testing these methods:
button.test.js
import React from "react";
import reactDom from "react-dom";
import Button from "./../button";

import { getAllByTestId, render } from '@testing-library/react';
//import "jest-dom/extend-expect";
import "@testing-library/jest-dom/extend-expect";
import renderer from "react-test-renderer";

it("renders without crashing", () => {
    const div = document.createElement("div");
    ReactDOM.render(<Button></Button>, div)
})

it("renders button correctly", () => {
    const { getByTestId } = render(<Button label="click me please"></Button>)
    expect(getAllByTestId('button')).toHaveTextContent("click me please");
})

it("matches snapshot", () => {
    const tree = renderer.create(<Button label="save"></Button>).toJSON();
    expect(tree).toMatchInlineSnapshot();
})
button.js
import React from 'react';
import reactDom from "react-dom";
import './button.css';
function Button({ label }) {
    return <div data-testid="button" className="button-style">{label}</div>
}

export default Button;
app.button.js
import { render, screen } from '@testing-library/react';
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';

it('renders without crashing', () => {
  const div = document.createElement('div');
  ReactDOM.render(<App />, div);
  ReactDOM.unmountComponentAtNode(div);
})

test('renders learn react link', () => {
  render(<App />);
  const linkElement = screen.getByText(/learn react/i);
  expect(linkElement).toBeInTheDocument();
})



