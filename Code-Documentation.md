# Code Documentation
## MWApiWrapper Documentation

### Class Methods

#### `baseEndpoint`
Returns the base URL for the OpenMensa API.

#### `mealsPostfix`
Returns the postfix URL for fetching meals, with placeholders for canteen ID and date.

### Instance Methods

#### `getMealsFrom:on:`
Fetches the meals from `openmensa.org` for a specified canteen on a specified date. Both parameters should be strings, and the date needs to be formatted as 'YYYY-MM-DD'. The return type is a JSON string.

### Tests

#### `testApiCallWithInvalidUrl`
Tests the API call with an invalid URL. Asserts that the response is empty or an network error occurred.

#### `testApiCallWithValidUrl`
Tests the API call with a valid URL. Asserts that the response from 'MWApiWrapper' matches the expected content from the unwrapped call or an network error occurred.
## MWApiWrapper Documentation

### Class Methods

#### `baseEndpoint`
Returns the base URL for the OpenMensa API.

#### `mealsPostfix`
Returns the postfix URL for fetching meals, with placeholders for canteen ID and date.

### Instance Methods

#### `getMealsFrom:on:`
Fetches the meals from `openmensa.org` for a specified canteen on a specified date. Both parameters should be strings, and the date needs to be formatted as 'YYYY-MM-DD'. The return type is a JSON string.

### Tests

#### `testApiCallWithInvalidUrl`
Tests the API call with an invalid URL. Asserts that the response is empty or an network error occurred.

#### `testApiCallWithValidUrl`
Tests the API call with a valid URL. Asserts that the response from 'MWApiWrapper' matches the expected content from the unwrapped call or an network error occurred.
## MWApiWrapper Documentation

### Class Methods

#### `baseEndpoint`
Returns the base URL for the OpenMensa API.

#### `mealsPostfix`
Returns the postfix URL for fetching meals, with placeholders for canteen ID and date.

### Instance Methods

#### `getMealsFrom:on:`
Fetches the meals from `openmensa.org` for a specified canteen on a specified date. Both parameters should be strings, and the date needs to be formatted as 'YYYY-MM-DD'. The return type is a JSON string.

### Tests

#### `testApiCallWithInvalidUrl`
Tests the API call with an invalid URL. Asserts that the response is empty or an network error occurred.

#### `testApiCallWithValidUrl`
Tests the API call with a valid URL. Asserts that the response from 'MWApiWrapper' matches the expected content from the unwrapped call or an network error occurred.